# setup-toolchain

Composite action that checks out the repository and installs [uv](https://docs.astral.sh/uv/) with Python, plus optionally [`just`](https://just.systems/man/en/) and [`bun`](https://bun.sh/).

## Usage

```yaml
- uses: uktrade/actions-data-matching/setup-toolchain@<commit-sha>  # vX.Y.Z
  with:
    python-version: "3.12"
    install-bun: "true"
```

### In CD and release workflows

Turn off the uv cache so a release can't restore a cache that an earlier, less trusted run created. Credentials aren't saved unless you ask for them.

```yaml
- uses: uktrade/actions-data-matching/setup-toolchain@<commit-sha>  # vX.Y.Z
  with:
    enable-cache: "false"
```

### Pushing from later steps

The GitHub token isn't saved in the local Git config by default. If a later step runs `git push`, opt in:

```yaml
- uses: uktrade/actions-data-matching/setup-toolchain@<commit-sha>  # vX.Y.Z
  with:
    persist-credentials: "true"
```

## Inputs

| Name                  | Description                                                                 | Default |
| --------------------- | --------------------------------------------------------------------------- | ------- |
| `fetch-depth`         | Number of commits to fetch (`0` for full history)                           | `1`     |
| `python-version`      | Python version to install                                                   | `3.13`  |
| `install-just`        | Whether to install `just`                                                   | `true`  |
| `install-bun`         | Whether to install `bun`                                                    | `false` |
| `persist-credentials` | Whether to leave the GitHub token in the local Git config for later steps   | `false` |
| `enable-cache`        | Whether to use the GitHub Actions cache for uv: `true`, `false` or `auto`¹  | `true`  |

¹ `auto` is [setup-uv's own default](https://github.com/astral-sh/setup-uv#enable-caching). It turns the cache on for GitHub-hosted runners, except for release, tag push, `pull_request_target` and `workflow_run` events.

The cache key is based on `uv.lock`. The `just` and `bun` versions are pinned in the action and can't be set by the caller.

## Outputs

| Name        | Description                                                         |
| ----------- | ------------------------------------------------------------------- |
| `cache-hit` | Whether the uv cache was restored. Empty when caching is disabled. |
