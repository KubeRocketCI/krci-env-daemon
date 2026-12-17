<a name="unreleased"></a>
## [Unreleased]


<a name="v0.2.0"></a>
## v0.2.0 - 2026-12-17
### Features

- Wake on pipelines and skip targets without a Deployment
- add krci-env-daemon to wake scaled-to-zero environments

### Bug Fixes

- Retry signature and Rekor lookups in the release workflow
- Release aborted gRPC streams and tighten the wake rules

### Code Refactoring

- Keep tick and advance below the complexity limit
- Split Build, Export and Snapshot for the quality gate

### Routine

- Update current development version
- Bump Go to 1.27.3


[Unreleased]: https://github.com/KubeRocketCI/krci-env-daemon/compare/v0.2.0...HEAD
