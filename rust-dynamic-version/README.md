# rust-dynamic-version

Composite action that sets the `[package]` version in `Cargo.toml` from a Git tag, for [maturin](https://www.maturin.rs/) builds that take their Python package version from Cargo.

The version is validated before use and must be `X.Y.Z`, `X.Y.ZrcN` or `X.Y.Z.devN`, optionally prefixed with `v`/`V`. Python-style pre-releases are converted to SemVer for Cargo:

| Tag          | Cargo version |
| ------------ | ------------- |
| `v1.2.3`     | `1.2.3`       |
| `v1.2.3rc4`  | `1.2.3-rc.4`  |
| `1.2.3.dev5` | `1.2.3-dev.5` |

The action fails if the version is invalid or the rewritten `Cargo.toml` doesn't contain the expected version.

## Usage

```yaml
- uses: uktrade/actions-data-matching/rust-dynamic-version@<commit-sha>
```

`Cargo.toml` must contain a placeholder version line in its `[package]` section, e.g.

```toml
[package]
version = "0.0.0"  # dynamic version via CD
```

## Inputs

| Name            | Description                                     | Default                |
| --------------- | ----------------------------------------------- | ---------------------- |
| `version`       | Version to use                                  | `$GITHUB_REF_NAME`     |
| `manifest-path` | Path to `Cargo.toml`                            | `Cargo.toml`           |
