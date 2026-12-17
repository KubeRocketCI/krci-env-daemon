<a name="unreleased"></a>
## [Unreleased]

### Routine

- Update current development version


<a name="v0.2.0"></a>
## [v0.2.0] - 2026-12-17
### Bug Fixes

- Retry signature and Rekor lookups in the release workflow

### Routine

- Update current development version
- Bump Go to 1.27.3


<a name="v0.1.0"></a>
## v0.1.0 - 2026-10-20
### Features

- Wake on pipelines and skip targets without a Deployment
- add krci-env-daemon to wake scaled-to-zero environments

### Bug Fixes

- Release aborted gRPC streams and tighten the wake rules

### Code Refactoring

- Keep tick and advance below the complexity limit
- Split Build, Export and Snapshot for the quality gate


[Unreleased]: https://github.com/KubeRocketCI/krci-env-daemon/compare/v0.2.0...HEAD
[v0.2.0]: https://github.com/KubeRocketCI/krci-env-daemon/compare/v0.1.0...v0.2.0
