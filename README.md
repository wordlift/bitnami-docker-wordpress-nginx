![Daily Builds](https://github.com/wordlift/bitnami-docker-wordpress-nginx/actions/workflows/daily.yaml/badge.svg)

# WordPress NGINX + php-redis

The aim of this repo is to create a [bitnami/wordpress-nginx](https://github.com/bitnami/containers/tree/main/bitnami/wordpress-nginx) docker image extended with the php-redis extension.

Every night, [a GitHub action](.github/workflows/daily.yaml) looks for Bitnami releases from the last 30 days that are not on Docker Hub yet. For each one it:

1. builds Bitnami's Dockerfile, unchanged, from the release commit;
2. adds php-redis on top of it with [redis/Dockerfile](redis/Dockerfile), which also enables it in `/opt/bitnami/php/etc/conf.d/redis.ini`;
3. checks that redis is the only extension added and that PHP-FPM's configuration is valid;
4. publishes `<version>-<os>-r<n>` (e.g. `7.1.5-debian-12-r4`). The newest release also moves `<version>`, `<major>` and `<major>-<os>`.

Pull requests that touch the build only build and check the newest release, without publishing.

To build an image locally:

```sh
docker build -t bitnami-base <bitnami/containers checkout>/bitnami/wordpress-nginx/7/debian-12
docker build redis --build-arg BASE_IMAGE=bitnami-base -t wordlift/wordpress-nginx:local
```

The images are published to the Docker Hub at [wordlift/wordpress-nginx](https://hub.docker.com/r/wordlift/wordpress-nginx/tags) and to `ghcr.io/wordlift/wordpress-nginx`.

GitHub disables the nightly workflow after 60 days without commits to this repo. When that happens, turn it back on and run it once to catch up:

```sh
gh workflow enable daily.yaml
gh workflow run daily.yaml
```

On catch-up, releases older than 30 days are skipped, except the newest one, so the moving tags always end up on it.

[php-patch/](php-patch/) is separate: it swaps PHP 8.2.35 into the WordPress 6.x images still in use.

This repo is sponsored by WordLift.


