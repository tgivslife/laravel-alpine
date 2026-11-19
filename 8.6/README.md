# 8.6

Alpine image based on the official `php:8.6-fpm-alpine` image, with nginx from the nginx.org stable repository. Released by [GitHub Actions](../README.md#by-github-actions).

Differences from 8.5, which follow the official 8.6 image:

- PHP is thread-safe (ZTS): from 8.6 every official image is built with `--enable-zts`.
- The image has no PEAR/PECL, and with them the official image no longer compiles in `mbstring`. This image builds
  `mbstring` as an extension, without mbregex (`mb_ereg*`, deprecated in 8.6), so without the Oniguruma library.
- The `redis` extension is built from its PECL release, pinned by `REDIS_VERSION` and checked against `REDIS_SHA256`.
- Laravel 13 or later is needed: Laravel 12 supports PHP up to 8.5 and does not run on this image (among others, it calls
  `mb_split()`, which is part of mbregex).

How to build, configure (environment variables), publish and deploy is documented in the [main README](../README.md).

### What's included

The version being built is set by the `ARG`s at the top of the [Dockerfile](./Dockerfile). The exact package versions of each
published tag (PHP-FPM, Alpine, Nginx, Supervisor and, in the `-build` image, Composer, NodeJs, Npm, Git) are listed in its
[GitHub release](https://github.com/tgivslife/laravel-alpine/releases), read from the published image.

_Php Modules_

```
[PHP Modules]
bcmath
bz2
Core
ctype
curl
date
dom
exif
fileinfo
filter
gd
hash
iconv
intl
json
lexbor
libxml
mbstring
mysqli
mysqlnd
openssl
pcntl
pcre
PDO
pdo_mysql
pdo_pgsql
pdo_sqlite
pgsql
Phar
posix
random
readline
redis
Reflection
session
SimpleXML
sockets
sodium
SPL
sqlite3
standard
tokenizer
uri
xml
xmlreader
xmlwriter
Zend OPcache
zip
zlib

[Zend Modules]
Zend OPcache
```

### Build arguments

Version arguments, with their defaults set at the top of the [Dockerfile](./Dockerfile):

- `ALPINE_VERSION` - Alpine version of the base image
- `PHP_VERSION` - PHP version of the base image
- `NGINX_VERSION` - version of the `nginx` package from the nginx.org stable repository (e.g. `1.30.6-r1`)
- `COMPOSER_VERSION` - Composer version installed in the `-build` image
- `REDIS_VERSION` - version of the [phpredis](https://pecl.php.net/package/redis) extension
- `REDIS_SHA256` - SHA-256 checksum of its PECL release archive

Plus the [common build arguments](../README.md#build-image) (`INCLUDE_BUILD_TOOLS`, `REGISTRY`).
