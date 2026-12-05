# syntax=docker/dockerfile:1
#
# Self-contained demo image for the Emagma Sylius Order Withdrawal plugin.
#
# Boots a complete Sylius shop with this plugin mounted, so anyone can try the withdrawal
# feature end to end without installing PHP, Node or a database:
#
#   FrankenPHP (serves the Sylius test application that mounts this plugin)
#   + Mailpit   (captures every outgoing email — web UI on :8025)
#   + SQLite    (file-backed DB baked into the image — no external service)
#   + fixtures  (the default Sylius sample data, loaded at build time)
#
# Dependencies are resolved at build time for the Sylius line given by SYLIUS_VERSION
# (default ~2.2.0) and the Symfony line given by SYMFONY_VERSION (Flex reads it from
# extra.symfony.require), so the same Dockerfile produces one image per supported
# Sylius/Symfony pair (Sylius 2.x core requires ^6.4 || ^7.4). Build context is
# the repo root; vendor/ is resolved fresh (it is excluded via .dockerignore).
#
# Build (from a clone of this repository):
#   docker build -f docker/demo/Dockerfile \
#     --build-arg SYLIUS_VERSION="~2.2.0" --build-arg SYMFONY_VERSION="7.4.*" \
#     -t emagma/owp-demo .
#
# Run:
#   docker run --rm -p 8080:80 -p 8025:8025 emagma/owp-demo
#   → shop at http://localhost:8080  ·  Mailpit at http://localhost:8025
#
# Any argument is exec'd instead of the server, against the provisioned database:
#   docker run --rm emagma/owp-demo vendor/bin/phpunit
#
# This image is for evaluation and development only — it is not a production artifact.
ARG PHP_VERSION=8.3
ARG FRANKENPHP_VERSION=1.12.4
ARG COMPOSER_VERSION=2
ARG NODEJS_VERSION=20
ARG MAILPIT_VERSION=v1.30.1
ARG PHP_EXTENSION_INSTALLER_VERSION=2

FROM composer/composer:${COMPOSER_VERSION} AS composer
FROM mlocati/php-extension-installer:${PHP_EXTENSION_INSTALLER_VERSION} AS php_extension_installer
FROM node:${NODEJS_VERSION}-slim AS node
FROM axllent/mailpit:${MAILPIT_VERSION} AS mailpit

FROM dunglas/frankenphp:${FRANKENPHP_VERSION}-php${PHP_VERSION}

# Which Symfony line to resolve. Sylius 2.x allows ^6.4 || ^7.4; Flex pins the rest.
ARG SYMFONY_VERSION=7.4.*
ENV SYMFONY_VERSION=${SYMFONY_VERSION}

# Which Sylius line to resolve (a Composer constraint). See the RUN step below for why 2.2.
ARG SYLIUS_VERSION=~2.2.0
ENV SYLIUS_VERSION=${SYLIUS_VERSION}

# SQLite driver + the extensions Sylius needs.
COPY --from=php_extension_installer /usr/bin/install-php-extensions /usr/local/bin/
RUN install-php-extensions intl pdo_sqlite gd zip bcmath exif opcache

# Composer, Node + classic yarn (assets are built here), Mailpit, and git/unzip for Composer.
COPY --from=composer /usr/bin/composer /usr/bin/composer
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
COPY --from=node /usr/local/bin /usr/local/bin
COPY --from=node /opt /opt
COPY --from=mailpit /mailpit /usr/local/bin/mailpit
RUN apt-get update \
    && apt-get install -y --no-install-recommends git unzip \
    && rm -rf /var/lib/apt/lists/*

COPY docker/demo/php.ini ${PHP_INI_DIR}/conf.d/zz-demo.ini

# Served kernel configuration: the test-application kernel reads these to mount THIS plugin
# (paths resolve against the plugin root, i.e. /app). Mirrors the dev stack's env.
ENV APP_ENV=dev \
    APP_DEBUG=0 \
    APP_SECRET=demo_secret \
    DATABASE_URL="sqlite:////app/var/withdrawal.sqlite" \
    MAILER_DSN="smtp://127.0.0.1:1025" \
    SYLIUS_FIXTURES_HOSTNAME=localhost \
    COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_MEMORY_LIMIT=-1 \
    SYLIUS_TEST_APP_BUNDLES_PATH=tests/TestApplication/bundles.php \
    SYLIUS_TEST_APP_CONFIGS_TO_IMPORT=@EmagmaSyliusOrderWithdrawalPlugin/tests/TestApplication/config/config.yaml \
    SYLIUS_TEST_APP_ROUTES_TO_IMPORT=@EmagmaSyliusOrderWithdrawalPlugin/tests/TestApplication/config/routes.yaml

WORKDIR /app
COPY . /app

# Resolve deps for the requested Symfony line → build front-end assets → provision the baked
# SQLite database. The schema is created from ORM metadata (doctrine:schema:create) because the
# core + plugin migrations target MySQL/MariaDB and PostgreSQL, and each skips on any other
# platform — so on SQLite a migrate run would succeed and create nothing. There is no
# doctrine:database:create step: SQLite has no CREATE DATABASE (DBAL 4 throws on it), and the
# file is created on first connection by schema:create. node_modules + caches are dropped after.
#
# doctrine/orm is capped below 3.6.8 for the demo build only: 3.6.8 added
# GenerateSchemaEventArgs::setSchema(), which throws unless doctrine/dbal ^4.5 is installed —
# and Sylius 2.x pins DBAL to ^3.9, so we cannot bump DBAL. Symfony's doctrine-bridge schema
# listeners (messenger, remember-me, lock, pdo-session, dbal-cache) guard the call with
# method_exists($event, 'setSchema'), so pinning ORM to <3.6.8 makes the guard false and the
# listener falls back to its DBAL 3-compatible schema backfill. Scoped to the demo Dockerfile
# to keep the plugin's public composer.json unchanged.
#
# sylius/sylius is pinned to SYLIUS_VERSION (default ~2.2.0), also only in the demo build: left free,
# Composer picks the newest line the plugin allows. Sylius 2.3's @sylius-ui/admin requires
# Node ^22.13.0 || >=24.0, which the NODEJS_VERSION default (20) does not meet, so
# `yarn install --frozen-lockfile` fails. 2.2 is the line the e2e bridge targets. A 2.3 image
# needs both --build-arg SYLIUS_VERSION="~2.3.0" and --build-arg NODEJS_VERSION=24.
RUN set -eux; \
    rm -rf vendor var/cache/* var/log/*; \
    composer config extra.symfony.require "${SYMFONY_VERSION}"; \
    composer require --dev --no-update 'doctrine/orm:>=3.6,<3.6.8'; \
    composer require --no-update "sylius/sylius:${SYLIUS_VERSION}"; \
    composer update --no-interaction --no-progress --prefer-dist --no-scripts --no-security-blocking; \
    APP=vendor/sylius/test-application; \
    yarn --cwd "$APP" install --frozen-lockfile; \
    yarn --cwd "$APP" encore production; \
    vendor/bin/console cache:clear --no-interaction; \
    vendor/bin/console assets:install "$APP/public" --no-interaction; \
    vendor/bin/console doctrine:schema:create --no-interaction; \
    vendor/bin/console sylius:fixtures:load default --no-interaction; \
    composer clear-cache; \
    rm -rf "$APP/node_modules" /root/.cache/yarn

COPY docker/demo/Caddyfile /etc/caddy/Caddyfile
COPY docker/demo/entrypoint.sh /usr/local/bin/entrypoint
RUN chmod +x /usr/local/bin/entrypoint

EXPOSE 80 8025

ENTRYPOINT ["entrypoint"]
