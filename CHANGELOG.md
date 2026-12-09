# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a ClusterRole that aggregates to `admin`, so namespace admins such as `jenkins-deployer` can manage namespaced Infisical resources ([DEVSECOPS-196](https://raulstechtips.atlassian.net/browse/DEVSECOPS-196)).
- Add `activeProfile` (default `prod`, `global.activeProfile` wins). With `prod`, the NetworkPolicy `<release>` denies all traffic to and from the operator pods, then allows egress to DNS, the API server, Traefik (the Infisical API) and `networkPolicy.extraEgress` ([DEVSECOPS-235](https://raulstechtips.atlassian.net/browse/DEVSECOPS-235)).

### Changed

- Set `argo-deploy-targets` and `argo-release-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a `main` build updates `argo/dev/infisical-secrets-operator.yaml` in `cluster-config`; a release opens a `cluster-config` pull request for `argo/prod/infisical-secrets-operator.yaml`. The library no longer uses `project-name` as a default target ([DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)).

### Fixed

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/infisical-secrets-operator/compare/0.1.0...HEAD
[0.1.0]: https://github.com/raulstechtips/infisical-secrets-operator/releases/tag/0.1.0
