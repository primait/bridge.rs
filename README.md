# ⚠️ This library has moved

**Development continues at [primait/prima-bridge-rs](https://github.com/primait/prima-bridge-rs).**
New releases are published to Prima's internal `developer-platform-crates`
Artifactory registry. Please migrate from the crates.io `prima_bridge` package.

**[Follow the migration instructions](#migrating-to-artifactory)** |
[Migration announcement](https://prima.slack.com/archives/C010MP6FATE/p1796902356594489)

[![Build Status](https://github.com/primait/bridge.rs/actions/workflows/ci.yml/badge.svg)](https://github.com/primait/bridge.rs)

# bridge.rs

Prima bridge pattern implementation for rust

[Api documentation](https://docs.rs/prima_bridge)

## Migrating to Artifactory

1. Follow the [new library's installation instructions](https://github.com/primait/prima-bridge-rs#installation)
   and [local token guide](https://backstage.helloprima.com/docs/default/Component/alexandria/operational-guides/developer-experience/artifactory-local-development-token/).
2. Replace the crates.io dependency with the Artifactory package. For example:

   ```toml
   prima-bridge = { version = "0.33.1", registry = "developer-platform-crates" }
   ```

   The Rust import remains `prima_bridge`. Preserve any features and other
   dependency options, and check the new library for newer published versions
   and compatibility changes.
3. Update the lockfile and configure registry credentials for CI, deployment
   builds, and local development. Follow the
   [Dependabot guide](https://backstage.helloprima.com/docs/default/Component/alexandria/operational-guides/developer-experience/github/dependabot-configuration/)
   for its separate authentication requirements. Check transitive dependencies
   for both registry sources and run the relevant tests.

### Optional prompt for a coding assistant

```text
Migrate this project from crates.io prima_bridge to prima-bridge from the
developer-platform-crates Artifactory registry. Use the installation guide at
https://github.com/primait/prima-bridge-rs#installation and the Prima local
token and Dependabot guides linked from the old README. Preserve Rust imports,
dependency features, and behavior; check versions, transitive dependencies,
lockfiles, CI, deployment builds, and local setup. Never commit real tokens.
Run relevant checks and report anything you cannot verify.
```

## Examples

You can find all the examples in [examples](./examples) directory.

## Legacy release process

This project uses **[release-plz](https://release-plz.dev/)** for versioning and
publishing to crates.io.

Upon push to `master`, the [CD Workflow](./.github/workflows/cd.yml) is
triggered, which:

- creates or updates a release Pull Request using `release-plz release-pr`
- automatically releases any unpublished packages using `release-plz release`

This means that to release a new version, you just need to merge the release PR
created by `release-plz` and the rest of the process will be handled
automatically.

### Conventional Commits

To ensure the correct version bumping, use
[conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) when
squash-merging to `master`. This is not yet enforced by any tool, so it's up to
you to follow the convention.

For breaking changes, it can be useful to include a `BREAKING CHANGE:` section
in the commit body, which will trigger a major version bump. This is especially
important if the breaking change is not obvious from the commit message itself.
