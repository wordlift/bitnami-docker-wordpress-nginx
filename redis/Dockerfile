# Adds the phpredis extension on top of an unmodified Bitnami wordpress-nginx image.
# BASE_IMAGE is built from Bitnami's own Dockerfile in the same CI job (see .github/workflows/daily.yaml).
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

ARG PHPREDIS_VERSION=6.3.0
ARG PHPREDIS_SHA256=0d5141f634bd1db6c1ddcda053d25ecf2c4fc1c395430d534fd3f8d51dd7f0b5

USER 0

# Build tools and curl are installed only for this step and removed again,
# leaving the system packages exactly as Bitnami ships them.
RUN set -eux; \
    savedAptMark="$(apt-mark showmanual)"; \
    apt-get update; \
    apt-get install -y --no-install-recommends autoconf build-essential pkg-config curl; \
    cd /tmp; \
    curl -fsSLo redis.tgz "https://pecl.php.net/get/redis-${PHPREDIS_VERSION}.tgz"; \
    echo "${PHPREDIS_SHA256}  redis.tgz" | sha256sum -c -; \
    tar xzf redis.tgz; \
    cd "redis-${PHPREDIS_VERSION}"; \
    phpize; \
    ./configure; \
    make -j"$(nproc)"; \
    make install; \
    cd /; \
    rm -rf /tmp/redis.tgz "/tmp/redis-${PHPREDIS_VERSION}"; \
    apt-mark auto '.*' > /dev/null; \
    apt-mark manual $savedAptMark > /dev/null; \
    apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*

# A redis.ini mounted at this same path replaces this one instead of loading the extension twice.
RUN echo "extension=redis.so" > /opt/bitnami/php/etc/conf.d/redis.ini \
 && php -m | grep -Fx redis

USER 1001
