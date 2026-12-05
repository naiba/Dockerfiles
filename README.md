# Dockerfiles

**WARN!!** *amd64 & arm64 only*

- [beanstalkd](https://github.com/users/naiba/packages/container/package/beanstalkd) ![Build Status](https://github.com/naiba/Dockerfiles/actions/workflows/beanstalkd.yml/badge.svg) is a lightweight message queue commonly used in PHP.
- [PHP-FPM](https://github.com/users/naiba/packages/container/package/php-fpm) ![Build Status](https://github.com/naiba/Dockerfiles/actions/workflows/php8-fpm.yml/badge.svg) is a PHP-FPM docker with integrated ioncube.
- [akshare](https://github.com/users/naiba/packages/container/package/akshare) ![Build Status](https://github.com/naiba/Dockerfiles/actions/workflows/akshare.yml/badge.svg) AKShare docker.
- [cliproxyapiplus](https://github.com/users/naiba/packages/container/package/cliproxyapiplus) ![Build Status](https://github.com/naiba/Dockerfiles/actions/workflows/cliproxyapi.yml/badge.svg) CLIProxyAPI and CPA Usage Keeper images; `latest` builds CLIProxyAPI [v8.1.15](https://github.com/router-for-me/CLIProxyAPI/commit/720de54a1f26acd9dc50b08ae7132ba5ba2fbc80), with [source review](cliproxyapi/upstream-release-review.md) (CGO on Debian with built-in, source-reviewed [plugins](cliproxyapi/plugins-review.md) antigravity-priority and cpa-workbuddy); the `keeper` tag builds CPA Usage Keeper v2.2.1 from pinned audited commit `ee142df20b04b90d5acf7749e1eff02f932e1113`.
- [watchtower](https://github.com/orgs/naiba-forks/packages/container/package/watchtower) ![Build Status](https://github.com/naiba/Dockerfiles/actions/workflows/watchtower.yml/badge.svg) automatically updates Docker containers; public image `ghcr.io/naiba-forks/watchtower` for amd64 and arm64, built from pinned, audited upstream [v1.24.3](https://github.com/nicholas-fedor/watchtower/commit/eefdc7a89a54d678e81ba472e92fd0796dfd3230). See [build and review details](watchtower/README.md).
- [PHP docker all-in-one](php-docker-allinone) is a PHP development environment with Nginx, MySQL, Adminer, File Manager.
