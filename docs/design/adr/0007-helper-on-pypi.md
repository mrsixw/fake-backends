# ADR 0007: Publish the test helper to PyPI

- **Status:** Accepted
- **Date:** 2027-01-02
- **Issue:** [issue 23](https://github.com/mrsixw/fake-backends/issues/23)

## Context

Consumers installed `fake-backends-testing` from a git tag of this repository. That needs git, is awkward for update tools, and reads as if the tests depended on this repository's source, when they need only a small package and an image.

## Decision

- **Every release publishes the helper to PyPI**, at the same version as the images. Consumers pin both to one version.
- **PyPI trusts this repository's `ci.yml` workflow and its `pypi` environment**, through Trusted Publishing. No token is stored, as in [ADR 0005](0005-release-from-tags.md).
- **PyPI comes last.** The `release` job builds and checks the helper, then creates the tag and GitHub release. A separate `pypi` job uploads what was built. A version on PyPI can never be replaced, so the step that can't be undone goes last.
- **The servers stay off PyPI.** They are published only as images.

## Consequences

- Renaming the workflow file or the environment breaks publishing until PyPI's settings match.
- A release can exist without its helper on PyPI if the upload fails. Re-running the failed job finishes it.
- A release that changes only the servers still publishes a new helper, so that the versions always match.
- Releases up to 0.3.1 are not on PyPI. They can still be installed from their git tags.
