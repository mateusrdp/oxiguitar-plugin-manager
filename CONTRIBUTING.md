# Contributing to oxiguitar-plugin-manager

Thank you for helping. Pull requests are welcome from anyone; the maintainer,
Mateus Rocha de Paula ([@mateusrdp](https://github.com/mateusrdp)), reviews them.
This repository is part of OxiGuitar and follows
[its contributing guide](https://github.com/mateusrdp/oxiguitar/blob/develop/CONTRIBUTING.md)
(code standards, file headers, test files, design principles). What follows
is the part every pull request meets first.

## Branches and pull requests

- `develop` is where work lands. Branch from it and open your pull request
  against it.
- `main` holds released work. Only the maintainer merges into it and tags
  releases.
- Feature branches are squash-merged into `develop`; `develop` is merged
  into `main` with a merge commit.
- CI must be green. The `ci-success` check sums up every other job.
- CI tests pull requests on Linux, and doesn't test changes to documents.
  Windows and macOS are tested before each release, or when the maintainer
  asks for them ([what CI tests, and when](https://github.com/mateusrdp/oxiguitar-packages/blob/main/docs/manual/src/how-it-works.md#what-ci-tests-and-when)).

You keep the copyright on what you contribute.
