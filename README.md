# Shared GitHub Workflows

These are shared GitHub workflows used by my open source Python repositories.  The workflows rely on my standard build process, which is implemented in the [run-script-framework](https://github.com/pronovic/run-script-framework) repository.

## Previous Standards

Currently, the build process relies on the [UV](https://docs.astral.sh/uv/) build tool.  I migrated to UV starting in mid-2025. If you began using the run script framework prior to then, your repository probably relies on different standards, and the latest version of the workflows won't work for you.  Use `@v9` of the workflows instead of the latest version.

## PyPI Trusted Publishers

As of this writing (in late 2026), the recommended best practice for publishing to PyPI is to use so-called [Trusted Publishers](https://docs.pypi.org/trusted-publishers/), also discussed in the [Python Packaging User Guide](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/) and in this [postmortem of the Ultralytics supply chain attack](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/).  The Trusted Publishers mechanism allows the publishing process to use short-lived identity tokens, which are more secure than maintaining a long-lived PyPI API key in your GitHub repository secrets.

GitHub Actions is a supported publisher.  Unfortunately, as discussed on the [Troubleshooting](https://docs.pypi.org/trusted-publishers/troubleshooting/) page and detailed in [pypi/warehouse issue #11096](https://github.com/pypi/warehouse/issues/11096), the trusted publishing mechanism does not yet support reusable GitHub Actions.  Starting with `@v7` of the release workflow, I do rely on the official [PyPI Publish](https://github.com/pypa/gh-action-pypi-publish) shared action to publish artifacts.  However, there's no way to support Trusted Publishing with full attestations for the time being.

## uv-build-and-test

This workflow implements the standard build and test process for my Python libraries and utilities.

The following input parameters are accepted:

|Input|Type|Required|Default|Description|
|-----|----|--------|-------|-----------|
|`matrix-os-version`|String|Yes||JSON array as a string, a list of operating systems for the matrix build|
|`matrix-python-version`|String|Yes||JSON array as a string, a list of Python versions for the matrix build|
|`test-suite-command`|String|No|_see below_|Shell command used to execute the test suite|
|`timeout-minutes`|Number|No|`30`|Job timeout in minutes|
|`enable-coveralls`|Boolean|No|`false`|Whether to enable coverage reporting to coveralls.io|
|`persist-python-version`|String|No|_none_|Which matrix Python version to persist artifacts for, if any|
|`ignore-runner-unavailable`|Boolean|No|`false`|Whether to treat matrix builds that never acquire a runner as skipped rather than failed|

> **Note:** the version of UV is controlled by `pyproject.toml`.  Set `required-version` in the `[tool.uv]` section.

In order to run the release workflow (discussed below), you must set `persist-python-version` to persist build artifacts from at _exactly one_ matrix build.  Normally, I do this for the oldest supported Python version on the Linux platform, which is what the example below shows.

Starting with `v2` of the shared workflow, the default test suite command is:

```
./run suite
```

If you need a different command, and it's more complicated than a single line like this, you should extract a script to somewhere in the repository and invoke that script in the `test-suite-command`.  However, in any repo that follows the standard `run` script convention, it's best just to adjust the `suite` task to do what you need.

GitHub's hosted runners for some platforms (particularly MacOS) are sometimes unavailable for long periods, and a job that cannot acquire a runner fails with _"The job was not acquired by Runner of type hosted even after multiple attempts"_.  Set `ignore-runner-unavailable` to `true` for platforms where you would rather skip the build than fail it in this situation.  When this is enabled, each matrix build records a marker artifact when it starts and another when it passes, and a final Verify job checks the markers.  A matrix build that started but did not pass fails the workflow, just like normal.  A matrix build that never started (because it never acquired a runner) is reported as a warning and does not fail the workflow.  The individual matrix build still shows as failed in the list of checks, so if you use required status checks, require the Verify job rather than the individual builds.  The marker artifacts are named by OS and Python version, so do not enable this option in two jobs in the same workflow that build the same OS and Python version.

> _Note:_ The matrix versions are passed in as JSON strings because GitHub Actions does not support workflow inputs of type array.  See [this discussion](https://github.com/community/community/discussions/11692?sort=top#discussioncomment-3541856).

## release

This workflow implements the standard release process for my Python libraries and utilities.  It is designed to be triggered by pushing a new tag to GitHub, as shown in the example workflow below.  It uses the [GH Release](https://github.com/marketplace/actions/gh-release) action to create a new GitHub release, and can optionally publish to PyPI via the official [PyPI Publish](https://github.com/pypa/gh-action-pypi-publish) action.

The workflow relies on build artifacts published by the build process.  In your build workflow (discussed above), you must set `persist-python-version` to persist build artifacts from at _exactly one_ matrix build.  Normally, I do this for the oldest supported Python version on the Linux platform, which is what the example below shows.

The following input parameters are accepted:

|Input|Type|Required|Default|Description|
|-----|----|--------|-------|-----------|
|`timeout-minutes`|Number|No|`30`|Job timeout in minutes|
|`publish-pypi`|Boolean|No|`false`|Whether to publish artifacts to PyPI|

## Example Workflow

```yaml
# On GHA, the Linux runners are *much* faster and more reliable, so we only run the full matrix build there
name: Test Suite
on:
  push:
    branches:
      - main
    tags:
      - "v*"
  pull_request:
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  linux-build-and-test:
    name: "Linux"
    uses: pronovic/gha-shared-workflows/.github/workflows/uv-build-and-test.yml@v10
    secrets: inherit
    with:
      matrix-os-version: "[ 'ubuntu-latest' ]"
      matrix-python-version: "[ '3.12', '3.13', '3.14', '3.14t', '3.15', '3.15t' ]"  # run Linux tests on all supported Python versions
      enable-coveralls: true  # only report to coveralls.io for tests that run on Linux
      persist-python-version: "3.12"  # persist artifacts for the oldest supported Python version
  macos-build-and-test:
    name: "MacOS"
    uses: pronovic/gha-shared-workflows/.github/workflows/uv-build-and-test.yml@v10
    secrets: inherit
    with:
      matrix-os-version: "[ 'macos-latest' ]"
      matrix-python-version: "[ '3.15', '3.15t' ]"  # only run MacOS tests on latest Python
      ignore-runner-unavailable: true  # MacOS runner capacity is limited, so skip the build if no runner is available
  windows-build-and-test:
    name: "Windows"
    uses: pronovic/gha-shared-workflows/.github/workflows/uv-build-and-test.yml@v10
    secrets: inherit
    with:
      matrix-os-version: "[ 'windows-latest' ]"
      matrix-python-version: "[ '3.15', '3.15t' ]"  # only run Windows tests on latest Python
  release:
    name: "Release"
    if: github.ref_type == 'tag'
    uses: pronovic/gha-shared-workflows/.github/workflows/release.yml@v10
    needs: [ linux-build-and-test, macos-build-and-test, windows-build-and-test ]
    secrets: inherit
    with:
      publish-pypi: true
```
