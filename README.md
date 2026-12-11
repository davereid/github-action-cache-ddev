# Cache DDEV dependencies action

Caches the package downloads [DDEV](https://ddev.com) already keeps, so GitHub workflows don't download every Composer, npm and Yarn package on each run.

## Usage

It needs DDEV v1.23.0 or later, and fails on older versions: DDEV v1.21 and earlier can't start any more, and v1.22 has no Corepack support for Yarn 2 and later.

Run it after DDEV is installed and before the project starts:

```yaml
on:
  pull_request:
  push:
    # Pull requests can only restore caches saved on their own branch or the default branch.
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ddev/github-action-setup-ddev@v1
        with:
          autostart: false
      - uses: davereid/github-action-cache-ddev@v1
      - run: ddev start
      - run: ddev composer install
      - run: ddev npm ci
```

If DDEV is already running, the action restarts the project so it uses the caches.

## Options

### ddevDir

Path to your DDEV project, the directory that contains `.ddev/`.

default: `.`

### restart

Whether to restart the project when DDEV is already running. With `false`, the caches only apply from the next `ddev restart`.

default: `true`

## Outputs

### cache-hit

`true` when the cache was restored from an exact match for the [cache key](#cache-key).

## How it works

DDEV keeps package caches in a Docker volume: `ddev-global-cache` up to v1.25, and a per-project volume after that. `actions/cache` can't reach a Docker volume, so the action writes `.ddev/docker-compose.cache-ddev.yaml`, which mounts directories on the runner over the cache directories in the `web` container. DDEV's own settings then write to the runner, and `actions/cache` saves those directories at the end of the job.

| Directory | Contents |
| --- | --- |
| `composer` | Composer cache |
| `corepack` | Package managers installed by Corepack |
| `n_prefix` | Node.js versions downloaded by `n` |
| `npm` | npm cache |
| `pip` | pip cache, if pip is installed |
| `yarn` | Yarn 1 and Yarn 4 caches |

Shell history and the Terminus cache, which holds a login session, aren't cached.

### Cache key

The cache key is made of the runner's OS and architecture, the DDEV version, and a hash of these files. When any of them changes, the newest older cache is restored, and a new one is saved at the end of the job.

| Files | Where | Why |
| --- | --- | --- |
| `composer.lock`, `patches.lock.json` | Anywhere in the project | Composer packages and patches |
| `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock` | Anywhere in the project | npm and Yarn packages |
| `package.json` | Anywhere in the project | `packageManager`, the Yarn or pnpm version Corepack downloads, and `engines.node` |
| `.n-node-version`, `.node-version`, `.nvmrc` | Anywhere in the project | The Node.js version, with `nodejs_version: auto` (in the project root or [`nodejs_root`](https://docs.ddev.com/en/stable/users/configuration/config/#nodejs_root)) |
| `config.yaml`, `config.*.yaml`, `config.*.yml` | `.ddev/` | DDEV settings such as `php_version` and `nodejs_version`, including the files DDEV merges over `config.yaml` |

"Anywhere in the project" includes subdirectories, such as a theme's, but not `node_modules` or `vendor`.

## Composer patches

[composer-patches](https://github.com/cweagans/composer-patches) 2 keeps downloaded patches in Composer's cache, which this action saves, but only reuses them when it knows their hashes from `patches.lock.json`. Commit `patches.lock.json`, or every run downloads every patch again. composer-patches 1.x doesn't cache patches at all.

Caching DDEV's Docker images doesn't help: restoring them takes longer than pulling them ([ddev/github-action-setup-ddev#15](https://github.com/ddev/github-action-setup-ddev/issues/15)). To skip the whole DDEV setup instead, including images and add-ons, use runners that start from a snapshot, as in [Using WarpBuild to speed up DDEV in CI](https://ddev.com/blog/ddev-ci-warpbuild/). Then this action isn't needed.

## Benchmarks

On GitHub-hosted runners, the cache saves little: downloads are fast, so restoring the cache costs about as much as it saves. Medians of 5 runs per project, timing the cache restore, `ddev start`, `composer install` and `yarn install` ([run of 2026-11-28](https://github.com/davereid/github-action-cache-ddev/actions/runs/46192401349)):

| Project | Packages | No cache | Warm cache | Change |
| --- | --- | --- | --- | --- |
| Drupal core (`drupal/recommended-project`) | 68 Composer | 36s | 36s | 0s |
| Drupal CMS 2.2.10 | 112 Composer | 35s | 36s | +1s |
| Open Social | 240 Composer, 51 patches | 42s | 50s | +8s |
| Varbase | 461 Composer, 73 patches, 804 npm (Yarn 4) | 62s | 59s | -3s |

It helps more on self-hosted runners with slower downloads. On a large Drupal site's CI there, `yarn install` (Yarn 1) went from 54s to 9s, and `composer install` from 21s to 17s, while restoring its 598 MB cache took 17s.

To run the benchmark again, start the `Benchmark` workflow (`.github/workflows/benchmark.yml`). It writes the median timings to the run summary.

## Drainpipe

[Drainpipe](https://github.com/Lullabot/drainpipe)'s `ddev` action points Composer at `.ddev/.drainpipe-composer-cache` by default, which this action doesn't cache. Turn that off so Composer uses DDEV's cache:

```yaml
      - uses: ./.github/actions/drainpipe/ddev
        with:
          composer-cache-dir: false
      - uses: davereid/github-action-cache-ddev@v1
```

Drainpipe's action starts DDEV, so this action restarts it.

The action warns when `.ddev/config*.yaml`, `.ddev/config*.yml` or a `.ddev/.env*` file sets `COMPOSER_CACHE_DIR`, `npm_config_cache`, `YARN_CACHE_FOLDER`, `YARN_GLOBAL_FOLDER` or `COREPACK_HOME`, since those paths bypass the cache.
