# rust-dynamic-version

Composite action that sets the `[package]` version in `Cargo.toml` from a Git tag. Use it for [maturin](https://www.maturin.rs/) builds, which take the Python package version from Cargo.

## Usage

```yaml
on:
  push:
    tags: ["v*"]

jobs:
  build:
    steps:
      - uses: actions/checkout@<commit-sha>  # vX.Y.Z
        with:
          persist-credentials: false

      - uses: uktrade/actions-data-matching/rust-dynamic-version@<commit-sha>  # vX.Y.Z
```

The `[package]` section of `Cargo.toml` must contain a placeholder version, for example:

```toml
[package]
version = "0.0.0"  # dynamic version via CD
```

## Versions

The action strips an optional `v` or `V` prefix and then requires `X.Y.Z`, `X.Y.ZrcN` or `X.Y.Z.devN`. Python-style pre-releases become SemVer for Cargo:

| Input        | Cargo version |
| ------------ | ------------- |
| `v1.2.3`     | `1.2.3`       |
| `v1.2.3rc4`  | `1.2.3-rc.4`  |
| `1.2.3.dev5` | `1.2.3-dev.5` |

Tag names aren't code-reviewed, so the action refuses any other version before using it. It also fails if the rewritten `Cargo.toml` doesn't contain the expected version.

## Inputs

| Name            | Description          | Default            |
| --------------- | -------------------- | ------------------ |
| `version`       | Version to use       | `$GITHUB_REF_NAME` |
| `manifest-path` | Path to `Cargo.toml` | `Cargo.toml`       |
