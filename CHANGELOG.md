# Changelog

## [1.2.1](https://github.com/davereid/github-action-cache-ddev/compare/v1.2.0...v1.2.1) (2026-12-11)


### Bug Fixes

* include DDEV config, Node.js version files and package.json in the cache key ([#22](https://github.com/davereid/github-action-cache-ddev/issues/22)) ([acaeb2f](https://github.com/davereid/github-action-cache-ddev/commit/acaeb2fec2ccf7fbdfe54a44a6890d7f0f699b9e))

## [1.2.0](https://github.com/davereid/github-action-cache-ddev/compare/v1.1.0...v1.2.0) (2026-11-29)


### Features

* include patches.lock.json in the cache key ([#17](https://github.com/davereid/github-action-cache-ddev/issues/17)) ([4623d55](https://github.com/davereid/github-action-cache-ddev/commit/4623d551614ca772c3d256bccba21f712e2fd3c5))

## [1.1.0](https://github.com/davereid/github-action-cache-ddev/compare/v1.0.0...v1.1.0) (2026-11-25)


### Features

* support nested lock files and require DDEV v1.23.0 ([#12](https://github.com/davereid/github-action-cache-ddev/issues/12)) ([af9c9d1](https://github.com/davereid/github-action-cache-ddev/commit/af9c9d14e859567e957415eca3a7313d8704833f))

## 1.0.0 (2026-11-20)


### Features

* cache DDEV's package downloads between workflow runs ([d895221](https://github.com/davereid/github-action-cache-ddev/commit/d8952219583cbd1f4d14162926f80520ebcb6d18))
* warn when the project's config overrides a cache path ([bfff861](https://github.com/davereid/github-action-cache-ddev/commit/bfff8615aa4fe6cc192d8c965488cd403c9ae702))
