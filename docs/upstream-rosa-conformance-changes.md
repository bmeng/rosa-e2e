# Making Upstream Changes for ROSA Conformance

ROSA conformance jobs run tests from upstream OpenShift payloads. When one of
these jobs exposes a problem in a test, make the lasting change in
[openshift/origin](https://github.com/openshift/origin). Use
[openshift/release](https://github.com/openshift/release) only for job
configuration and temporary workarounds while the Origin change moves into the
OCP releases tested by ROSA.

## 1. Identify the upstream change needed

The starting point is usually a failed ROSA HCP or ROSA Classic conformance
job. Use the Prow build and its artifacts to identify:

- the exact failing test or monitor name;
- the failure message and relevant log or JUnit output;
- the OCP payload and tests image used by the job;
- whether the failure affects ROSA HCP, ROSA Classic, or both; and
- whether the same test passes on non-ROSA OCP or an earlier OCP payload.

Before changing the test, rule out a flake, CI infrastructure problem, cluster
capacity problem, or product defect. A product defect should be fixed in the
component that owns the behavior. A test change is appropriate when the test
has an incorrect assumption, needs to account for supported ROSA behavior, or
tests behavior that is permanently not applicable to ROSA.

Define the expected result before implementing the change. At minimum, state
what should happen on ROSA HCP, ROSA Classic, and non-ROSA OCP. This prevents a
fix for one topology from accidentally removing coverage from another.

## 2. Locate the test definition

The test is usually defined in Origin. Search using the complete name from the
JUnit result, then use a distinctive fragment if the generated name does not
appear literally:

```bash
rg -n -F 'EXACT TEST NAME' pkg test cmd
rg -n 'DISTINCTIVE_TEST_NAME_FRAGMENT' pkg test cmd
```

For monitor tests, also search under `pkg/monitortests`. Follow test
registration through to the assertion, setup, environment selector, or JUnit
result construction. Changing only a displayed name or downstream skip
regular expression can hide the failure without fixing its cause.

Confirm which Origin revision supplied the failing job. Test definitions can
change between OCP releases:

```bash
oc adm release info RELEASE_PULLSPEC --commits \
  | rg 'openshift/origin'

oc adm release info RELEASE_PULLSPEC --image-for=tests
```

Inspect both Origin `main` and the release branch used to build the affected
payload. Their test APIs and registration mechanisms may differ.

## 3. Perform the fix

Choose between two outcomes:

1. **Fix the test.** Correct its setup, assertion, environment detection, or
   result handling so it validates the intended behavior on ROSA and other OCP
   platforms.
2. **Skip the test for ROSA.** Use this only when the tested behavior is
   permanently not applicable to ROSA. Continue with the skip flow in the next
   section.

Keep the change at the layer that owns the incorrect behavior and follow the
patterns already used on the target Origin branch. Add focused unit coverage
for the affected ROSA topology and for the environments that must remain
unchanged.

Develop the forward fix against Origin `main` unless the problem exists only
on a release branch:

```bash
git fetch upstream
git switch FEATURE_BRANCH
git rebase upstream/main
```

Format the changed files and run the smallest relevant unit test packages:

```bash
gofmt -w PATH_TO_CHANGED_GO_FILES
git diff --check
go test ./PATH_TO_CHANGED_PACKAGE
```

The Origin pull request should include the failed Prow job, affected payloads,
root cause, expected behavior on each topology, focused test results, and the
release branches that will need the change.

## 4. Follow the skip flow when the test is not applicable

ROSA conformance jobs should use `TEST_SKIPS` only as a temporary workaround.
If a test is permanently incompatible with ROSA, encode that restriction in
Origin so the test suite understands the product and topology scope.

### Identify the existing job-level skip

Find `TEST_SKIPS` definitions in `openshift/release`:

```bash
rg -n 'TEST_SKIPS' ci-operator/step-registry ci-operator/config
```

Do not copy a regular expression directly into Origin. Resolve each pattern to
the complete test names used by the affected OCP payload. The ROSA Classic
conformance step prints a `Tests to be skipped` section in its Prow log. You
can also list the suite against a representative cluster:

```bash
export KUBECONFIG=/path/to/rosa-kubeconfig
export TEST_PROVIDER='{"type":"aws","region":"REGION","zone":"ZONE","multizone":true,"multimaster":true}'

openshift-tests run --dry-run \
  --provider "${TEST_PROVIDER}" \
  openshift/conformance/parallel > /tmp/rosa-tests.txt

rg -n 'distinctive test-name fragment' /tmp/rosa-tests.txt
```

Confirm that the test is permanently inapplicable rather than failing because
of an OCP defect, flake, capacity issue, or CI setup problem. Temporary defects
should retain a narrow `TEST_SKIPS` entry linked to a tracked OCPBUGS issue
until the fix reaches the job's payload.

### Add the skip to Origin

For normal conformance tests, current Origin keeps ROSA exclusions in
`pkg/test/extensions/environment_selectors.go`:

- `rosaExclusions`: excluded on both ROSA Classic and HCP;
- `rosaClassicExclusions`: excluded only when topology is `HighlyAvailable`;
  and
- `rosaHCPExclusions`: excluded only when topology is `External`.

Origin detects ROSA through the `red-hat-clustertype=rosa` AWS infrastructure
tag and adds the `product=ROSA` environment fact. Add the smallest set of
stable, literal test-name fragments to the appropriate list. Multiple
fragments require all of them to be present in the test name:

```go
var rosaHCPExclusions = [][]string{
    // Existing entries omitted.
    {
        "Deployment should not disrupt a cloud load-balancer",
        "connectivity during rollout",
    },
}
```

The selector applies one of these labels in the matching environment:

- `[Skipped:ROSA]`
- `[Skipped:ROSA-Classic]`
- `[Skipped:ROSA-HCP]`

Do not add a second filtering mechanism. Older Origin branches may use
`IsTestExcludedByROSA` and `filterDiscoveredSpecsByROSA`; follow the existing
implementation on each target branch.

Add focused tests proving that:

- the skip applies to the intended ROSA topology;
- the other ROSA topology continues running the test when applicable;
- non-ROSA OCP continues running the test;
- unrelated test names do not match; and
- the expected skip label is attached.

Selector tests belong in
`pkg/test/extensions/environment_selectors_test.go`.

### Handle monitor tests explicitly

Monitor tests can be created after suite selection, so an environment selector
may not reach them. Detect the unsupported environment during monitor setup
and return an explicit skipped JUnit result:

```go
return []*junitapi.JUnitTestCase{{
    Name: testName,
    SkipMessage: &junitapi.SkipMessage{
        Message: "not applicable to ROSA",
    },
}}
```

For an entirely unsupported monitor, use
`monitortestframework.NotSupportedError` where appropriate. Do not silently
return success or omit the result. Place focused tests beside the changed
monitor package and assert the skip reason.

The skip flow was used for
[ROSAENG-64885](https://redhat.atlassian.net/browse/ROSAENG-64885) and
[openshift/origin#31672](https://github.com/openshift/origin/pull/31672).

## 5. Backport the change to the releases tested by ROSA

After the Origin `main` pull request merges, identify the oldest OCP release in
which the affected ROSA conformance job runs the test. Backport the fix through
every required Origin release branch, including the release currently used by
the ROSA job.

For each release branch, create a separate backport from that branch and apply
the merged change:

```bash
git fetch upstream
git switch -c BACKPORT_BRANCH upstream/release-X.Y
git cherry-pick ORIGIN_MAIN_COMMIT
```

Resolve conflicts using the APIs and test registration already present on
that release branch. Do not assume the patch from `main` applies unchanged.
Run the focused unit tests for every backport and record the results in its
pull request.

The upstream change is not available to ROSA merely because it merged into
Origin `main`. All required backports must merge and then enter an OCP payload
consumed by the ROSA conformance jobs.

## 6. Validate in a conformance job using an OCP build with the fix

Wait until the merged Origin commit is included in the OCP payload that will
be used for validation:

```bash
oc adm release info RELEASE_PULLSPEC --commits \
  | rg 'openshift/origin|ORIGIN_SHORT_SHA'

oc adm release info RELEASE_PULLSPEC --image-for=tests
```

Run the affected ROSA conformance job with that payload. Validate the original
failure, not only the job's overall result:

- a fixed test runs and passes;
- an inapplicable test is reported with the expected ROSA skip label or JUnit
  skip reason;
- the unaffected ROSA topology still runs the test when applicable; and
- unrelated tests continue to run.

If `openshift/release` contains a temporary `TEST_SKIPS` entry, keep it until
the job uses a payload containing the Origin fix. Then remove only the covered
pattern, run the ROSA rehearsals suggested by the Rehearsal Notifier, and
inspect the build log and JUnit artifacts again.

The skip cleanup from the reference change was completed in
[openshift/release#88434](https://github.com/openshift/release/pull/88434) for
ROSA HCP and
[openshift/release#89479](https://github.com/openshift/release/pull/89479) for
ROSA Classic.
