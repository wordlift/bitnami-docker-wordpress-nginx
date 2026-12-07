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

## WordPress 6 images

The nightly workflow only builds what Bitnami still releases. Bitnami's last WordPress 6 release was `6.9.4-debian-12-r12` (21 May 2026); after that it removed the `6/` folder, so no new WordPress 6 images are built.

The WordPress 6 tags on Docker Hub (up to `6.8.x`) were built by the previous version of the nightly workflow, which patched Bitnami's `6/debian-12/Dockerfile` with [a gist](https://gist.github.com/ziodave/20ab49f5ea2e6e500255c7e5ff1fd5e2). They are kept as they are and cannot be rebuilt.

[php-patch/](php-patch/) replaces PHP in some of these images:

| Base tag | Patched tag |
| --- | --- |
| `6.8.3` | `6.8.3-php8.2.35` |
| `6.5.3` | `6.5.3-php8.2.35` |
| `6.2.2` | `6.2.2-php8.2.35` |

[php-patch/Dockerfile](php-patch/Dockerfile) compiles PHP from php.net inside a copy of the existing image, with Bitnami's configure options, and copies only PHP's files back. WordPress, nginx, the Debian packages and the PECL extensions (redis included) stay as they are.

To move to a new PHP 8.2 patch release:

1. In [php-patch/Dockerfile](php-patch/Dockerfile), update the version and the sha256 from php.net.
2. In [php-patch.yaml](.github/workflows/php-patch.yaml), update every occurrence of the version: the workflow name, the `PATCHED` tag suffix and the version check.
3. Open a pull request: it builds each image and checks the PHP version, that the same extensions load and that the PHP-FPM configuration is valid.
4. Merge: it publishes `<base tag>-php<version>` to Docker Hub and ghcr.io. A tag that already exists is never overwritten.
5. Update the deployments that use these images to the new tag.

PHP 8.2 gets security fixes only until 31 December 2026. After that this route has nothing left to patch in, and sites still on these images need to move to WordPress 7 images.

This repo is sponsored by WordLift.


