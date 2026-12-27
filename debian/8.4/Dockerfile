#
# Based on the official docker-library/php template (generated via "apply-templates.sh"),
# Restructured as a multi-stage build: PHP is compiled in the "builder" stage, build-only
# artifacts (headers, pear/pecl, phpize, source tarball) are pruned, and the final image
# ships only /usr/local plus the runtime libraries the binaries actually link against.
#

ARG DEBIAN_VERSION=trixie-20261123-slim
ARG PHP_VERSION=8.4.29
ARG PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
ARG NGINX_VERSION=1.30.9-1~trixie
ARG COMPOSER_VERSION=2.11.4
ARG REDIS_VERSION=6.4.0
ARG NODE_VERSION=24.24.0
ARG NODE_SHA256_ARM64=1d72b6c0f94bed300f455af7a57c373b1b899cf6768c51176b336a200db5de31
ARG NODE_SHA256_X64=e18f625c59096773a08eabc889e41a9b44a265478ca3ad36441b66f8216dde17
ARG NPM_VERSION=11.21.3
ARG NPM_SHA256=ee5fc68e724c4bdba38db9d96d9c661d4e736e4be7001ae44d2fbbaa52159514
ARG REGISTRY=docker.io
ARG INCLUDE_BUILD_TOOLS=false

FROM ${REGISTRY}/debian:${DEBIAN_VERSION} AS builder

# prevent Debian's PHP packages from being installed
# https://github.com/docker-library/php/pull/542
RUN set -eux; \
	{ \
		echo 'Package: php*'; \
		echo 'Pin: release *'; \
		echo 'Pin-Priority: -1'; \
	} > /etc/apt/preferences.d/no-debian-php

# dependencies required for running "phpize"
# (see persistent deps below)
ENV PHPIZE_DEPS="\
		autoconf \
		dpkg-dev \
		file \
		g++ \
		gcc \
		libc-dev \
		make \
		pkg-config \
		re2c"

# persistent / runtime deps
RUN set -eux; \
	apt-get update; \
	apt-get install -y --no-install-recommends \
		$PHPIZE_DEPS \
		ca-certificates \
		curl \
		xz-utils \
	; \
	apt-get dist-clean

ENV PHP_INI_DIR=/usr/local/etc/php
RUN set -eux; \
	mkdir -p "$PHP_INI_DIR/conf.d"

# Apply stack smash protection to functions using local buffers and alloca()
# Make PHP's main executable position-independent (improves ASLR security mechanism, and has no performance impact on x86_64)
# Enable optimization (-O2)
# Enable linker optimization (this sorts the hash buckets to improve cache locality, and is non-default)
# https://github.com/docker-library/php/issues/272
# -D_LARGEFILE_SOURCE and -D_FILE_OFFSET_BITS=64 (https://www.php.net/manual/en/intro.filesystem.php)
ENV PHP_CFLAGS="-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64"
ENV PHP_CPPFLAGS="$PHP_CFLAGS"
ENV PHP_LDFLAGS="-Wl,-O1 -pie"

ENV GPG_KEYS="AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD"

ARG PHP_VERSION
ARG PHP_SHA256

ENV PHP_VERSION=${PHP_VERSION}
ENV PHP_URL="https://www.php.net/distributions/php-${PHP_VERSION}.tar.xz" PHP_ASC_URL="https://www.php.net/distributions/php-${PHP_VERSION}.tar.xz.asc"
ENV PHP_SHA256=${PHP_SHA256}

RUN set -eux; \
	\
	savedAptMark="$(apt-mark showmanual)"; \
	apt-get update; \
	apt-get install -y --no-install-recommends gnupg; \
	apt-get dist-clean; \
	\
	mkdir -p /usr/src; \
	cd /usr/src; \
	\
	curl -fsSL -o php.tar.xz "$PHP_URL"; \
	\
	if [ -n "$PHP_SHA256" ]; then \
		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; \
	fi; \
	\
	curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; \
	export GNUPGHOME="$(mktemp -d)"; \
	for key in $GPG_KEYS; do \
		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; \
	done; \
	gpg --batch --verify php.tar.xz.asc php.tar.xz; \
	gpgconf --kill all; \
	rm -rf "$GNUPGHOME"; \
	\
	apt-mark auto '.*' > /dev/null; \
	apt-mark manual $savedAptMark > /dev/null; \
	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false

COPY docker-php-source /usr/local/bin/

RUN set -eux; \
	\
	apt-get update; \
	apt-get install -y --no-install-recommends \
		libargon2-dev \
		libcurl4-openssl-dev \
		libonig-dev \
		libreadline-dev \
		libsodium-dev \
		libsqlite3-dev \
		libssl-dev \
		libxml2-dev \
		zlib1g-dev \
	; \
	\
	export \
		CFLAGS="$PHP_CFLAGS" \
		CPPFLAGS="$PHP_CPPFLAGS" \
		LDFLAGS="$PHP_LDFLAGS" \
# https://github.com/php/php-src/blob/d6299206dd828382753453befd1b915491b741c6/configure.ac#L1496-L1511
		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' \
		PHP_UNAME='Linux - Docker' \
	; \
	docker-php-source extract; \
	cd /usr/src/php; \
	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; \
	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; \
# https://bugs.php.net/bug.php?id=74125
	if [ ! -d /usr/include/curl ]; then \
		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; \
	fi; \
	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; \
	./configure \
		--build="$gnuArch" \
		--sysconfdir="${PHP_INI_DIR%/php}" \
		--with-config-file-path="$PHP_INI_DIR" \
		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" \
		\
# make sure invalid --configure-flags are fatal errors instead of just warnings
		--enable-option-checking=fatal \
		\
# https://github.com/docker-library/php/issues/439
		--with-mhash \
		\
# https://github.com/docker-library/php/issues/822
		--with-pic \
		\
# --enable-mbstring is included here because otherwise there's no way to get pecl to use it properly (see https://github.com/docker-library/php/issues/195)
		--enable-mbstring \
# --enable-mysqlnd is included here because it's harder to compile after the fact than extensions are (since it's a plugin for several extensions, not an extension in itself)
		--enable-mysqlnd \
# https://wiki.php.net/rfc/argon2_password_hash
		--with-password-argon2 \
# https://wiki.php.net/rfc/libsodium
		--with-sodium=shared \
# always build against system sqlite3 (https://github.com/php/php-src/commit/6083a387a81dbbd66d6316a3a12a63f06d5f7109)
		--with-pdo-sqlite=/usr \
		--with-sqlite3=/usr \
		\
		--with-curl \
		--with-iconv \
		--with-openssl \
		--with-readline \
		--with-zlib \
		\
# https://github.com/bwoebi/phpdbg-docs/issues/1#issuecomment-163872806 ("phpdbg is primarily a CLI debugger, and is not suitable for debugging an fpm stack.")
		--disable-phpdbg \
		\
# in PHP 7.4+, the pecl/pear installers are officially deprecated (requiring an explicit "--with-pear")
		--with-pear \
		\
		--with-libdir="lib/$debMultiarch" \
		\
		--disable-cgi \
		\
		--enable-fpm \
		--with-fpm-user=www-data \
		--with-fpm-group=www-data \
	; \
	make -j "$(nproc)"; \
	find -type f -name '*.a' -delete; \
	make install; \
	find \
		/usr/local \
		-type f \
		-perm '/0111' \
		-exec sh -euxc ' \
			strip --strip-all "$@" || : \
		' -- '{}' + \
	; \
	make clean; \
	\
# https://github.com/docker-library/php/issues/692 (copy default example "php.ini" files somewhere easily discoverable)
	cp -v php.ini-* "$PHP_INI_DIR/"; \
	\
	cd /; \
	docker-php-source delete; \
	\
# record the distro packages that provide the shared libraries PHP links against;
# the final stage installs exactly this list (same technique the official image uses
# to decide which packages survive "apt-get purge --auto-remove")
	find /usr/local -type f -executable -exec ldd '{}' ';' \
		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
		| sort -u \
		| xargs -rt dpkg-query --search \
# https://manpages.debian.org/trixie/dpkg/dpkg-query.1.en.html#S (we ignore diversions and it'll be really unusual for more than one package to provide any given .so file)
		| awk 'sub(":$", "", $1) { print $1 }' \
		| sort -u \
		| tee /usr/src/php-runtime-deps.txt \
	; \
	\
# update pecl channel definitions https://github.com/docker-library/php/issues/443
	pecl update-channels; \
	rm -rf /tmp/pear ~/.pearrc; \
	\
# smoke test
	php --version

COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/

# sodium was built as a shared module (so that it can be replaced later if so desired), so let's enable it too (https://github.com/docker-library/php/issues/598)
RUN docker-php-ext-enable sodium

# enable OPcache by default (https://wiki.php.net/rfc/make_opcache_required)
RUN docker-php-ext-enable opcache

RUN set -eux; \
	cd "${PHP_INI_DIR%/php}"; \
	\
	cp -v php-fpm.conf.default php-fpm.conf; \
	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; \
	\
	# comment out localhost-only listen address
	grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; \
	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; \
	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; \
	\
	{ \
		echo '[global]'; \
		echo 'error_log = /proc/self/fd/2'; \
		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; \
		echo; \
		echo '[www]'; \
		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; \
		echo '; https://bugs.php.net/bug.php?id=73886'; \
		echo 'access.log = /proc/self/fd/2'; \
		echo; \
		echo 'clear_env = no'; \
		echo; \
		echo '; Ensure worker stdout and stderr are sent to the main error log.'; \
		echo 'catch_workers_output = yes'; \
		echo 'decorate_workers_output = no'; \
		echo; \
		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; \
		echo 'listen = 9000'; \
	} | tee php-fpm.d/docker.conf; \
	{ \
		echo '[global]'; \
		echo 'daemonize = no'; \
		echo; \
		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; \
		echo '[www]'; \
	} | tee php-fpm.d/zz-docker.conf; \
	mkdir -p "$PHP_INI_DIR/conf.d"; \
	{ \
		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; \
		echo 'fastcgi.logging = Off'; \
	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini"

#
# extension build stage: compiles the extra extensions shipped in the final image
# (the builder still has all -dev packages from the PHP build itself installed)
#

FROM builder AS extensions

ARG REDIS_VERSION

RUN set -eux; \
	apt-get update; \
	apt-get install -y --no-install-recommends \
		libbz2-dev \
		libfreetype-dev \
		libicu-dev \
		libjpeg-dev \
		libpng-dev \
		libpq-dev \
		libzip-dev \
	; \
	\
	docker-php-ext-configure gd --with-freetype --with-jpeg; \
	docker-php-ext-install -j "$(nproc)" \
		bcmath \
		bz2 \
		exif \
		gd \
		intl \
		mysqli \
		pcntl \
		pdo_mysql \
		pdo_pgsql \
		pgsql \
		sockets \
		zip \
	; \
	\
	pecl install -o -f "redis-$REDIS_VERSION"; \
	docker-php-ext-enable redis; \
	rm -rf /tmp/pear ~/.pearrc; \
# pecl doesn't strip its build (docker-php-ext-install does)
	find "$(php -r 'echo ini_get("extension_dir");')" \
		-type f \
		-name '*.so' \
		-exec sh -euxc 'strip --strip-all "$@" || :' -- '{}' + \
	; \
	\
# regenerate the runtime package list now that the extensions link against more libraries
	find /usr/local -type f -executable -exec ldd '{}' ';' \
		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
		| sort -u \
		| xargs -rt dpkg-query --search \
		| awk 'sub(":$", "", $1) { print $1 }' \
		| sort -u \
		| tee /usr/src/php-runtime-deps.txt \
	; \
	\
# smoke test
	php --version; \
	php -m

#
# prune build-only artifacts before shipping /usr/local; kept out of "builder"/"extensions"
# so `--target builder` still has the full toolchain (headers, phpize, pecl) for
# images that need to compile extensions
#

FROM extensions AS pruned

RUN set -eux; \
# PEAR/PECL runtime, phpize build files, docs — keep only the extensions dir
	find /usr/local/lib/php -mindepth 1 -maxdepth 1 ! -name extensions -exec rm -rf '{}' +; \
# C headers (only needed to compile extensions)
	rm -rf /usr/local/include/php; \
# man pages
	rm -rf /usr/local/php; \
# build/install tooling ("docker-php-ext-enable" needs readelf/binutils, absent at runtime anyway)
	rm -f \
		/usr/local/bin/pear \
		/usr/local/bin/peardev \
		/usr/local/bin/pecl \
		/usr/local/bin/phar \
		/usr/local/bin/phar.phar \
		/usr/local/bin/phpize \
		/usr/local/bin/php-config \
		/usr/local/bin/docker-php-source \
		/usr/local/bin/docker-php-ext-configure \
		/usr/local/bin/docker-php-ext-install \
		/usr/local/bin/docker-php-ext-enable \
	; \
	rm -f /usr/local/etc/pear.conf; \
	php --version

#
# runtime image: fresh base + compiled PHP + only the shared libraries it needs;
# static by design — no extension compiling in derived images (use `--target builder` for that)
#

FROM ${REGISTRY}/debian:${DEBIAN_VERSION}

ENV TZ="Europe/Bucharest" \
    \
    LARAVEL_SCHEDULER_ENABLE="1" \
    LARAVEL_HORIZON_ENABLE="0" \
    \
    PHP_MAX_EXECUTION_TIME="60" \
    PHP_MEMORY_LIMIT="128M" \
    PHP_UPLOAD_MAX_FILESIZE="50M" \
    PHP_POST_MAX_SIZE="50M" \
    \
    PHP_OPCACHE_ENABLE="1" \
    PHP_OPCACHE_ENABLE_CLI="1" \
    PHP_OPCACHE_MEMORY_CONSUMPTION="512" \
    PHP_OPCACHE_INTERNED_STRINGS_BUFFER="128" \
    PHP_OPCACHE_MAX_ACCELERATED_FILES="65406" \
    PHP_OPCACHE_MAX_WASTED_PERCENTAGE="15" \
    PHP_OPCACHE_VALIDATE_TIMESTAMPS="0" \
    PHP_OPCACHE_SAVE_COMMENTS="1" \
    \
    PHP_FPM_PM_MAX_CHILDREN="50" \
    PHP_FPM_PM_START_SERVERS="20" \
    PHP_FPM_PM_MIN_SPARE_SERVER="10" \
    PHP_FPM_PM_MAX_SPARE_SERVERS="30" \
    \
    NGINX_FASTCGI_READ_TIMEOUT="60s" \
    NGINX_CLIENT_MAX_BODY_SIZE="50m" \
    NGINX_SET_REAL_IP_FROM="127.0.0.1" \
    NGINX_WORKER_RLIMIT_NOFILE="65535" \
    NGINX_WORKER_CONNECTIONS="4096"

ARG NGINX_VERSION

ENV NGINX_VERSION=${NGINX_VERSION}

# prevent Debian's PHP packages from being installed
# https://github.com/docker-library/php/pull/542
RUN set -eux; \
	{ \
		echo 'Package: php*'; \
		echo 'Pin: release *'; \
		echo 'Pin-Priority: -1'; \
	} > /etc/apt/preferences.d/no-debian-php

ENV PHP_INI_DIR=/usr/local/etc/php

# compiled PHP + entrypoint + fpm config (all live under /usr/local)
COPY --from=pruned /usr/local /usr/local

RUN --mount=type=bind,from=extensions,source=/usr/src/php-runtime-deps.txt,target=/tmp/php-runtime-deps.txt \
	set -eux; \
	apt-get update; \
	apt-get install -y --no-install-recommends \
		ca-certificates \
		curl \
		$(cat /tmp/php-runtime-deps.txt) \
	; \
	apt-get dist-clean; \
	\
# allow running as an arbitrary user (https://github.com/docker-library/php/issues/743)
	[ ! -d /var/www/html ]; \
	mkdir -p /var/www/html; \
	chown www-data:www-data /var/www/html; \
	chmod 1777 /var/www/html; \
	\
# smoke test: fails if any shared library dependency is missing
# (extension load failures only warn on stderr, so assert stderr is empty)
	err="$(php --version 3>&1 1>&2 2>&3)"; \
	[ -z "$err" ]; \
	for ext in \
		bcmath bz2 curl exif gd intl mbstring mysqli pcntl \
		pdo_mysql pdo_pgsql pgsql redis sockets sodium zip \
	; do \
		php -r 'extension_loaded($argv[1]) or exit(1);' "$ext"; \
	done; \
# OPcache is a shared extension before PHP 8.5, enabled by the ini file docker-php-ext-enable wrote in the builder
	php -r 'extension_loaded("Zend OPcache") or exit(1);'; \
	php -m

RUN set -eux; \
	savedAptMark="$(apt-mark showmanual)"; \
	apt-get update; \
	apt-get install -y --no-install-recommends gnupg; \
	\
	curl -fsSL https://nginx.org/keys/nginx_signing.key \
		| gpg --dearmor -o /usr/share/keyrings/nginx-archive-keyring.gpg; \
	export GNUPGHOME="$(mktemp -d)"; \
	keys="$(gpg --dry-run --quiet --no-keyring --import --import-options import-show /usr/share/keyrings/nginx-archive-keyring.gpg)"; \
	rm -rf "$GNUPGHOME"; unset GNUPGHOME; \
	for fpr in \
		573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 \
		8540A6F18833A80E9C1653A42FD21310B49F6B46 \
		9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3 \
	; do \
		echo "$keys" | grep -q "$fpr"; \
	done; \
	echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] https://nginx.org/packages/debian/ trixie nginx" \
		> /etc/apt/sources.list.d/nginx.list; \
	{ \
		echo 'Package: *'; \
		echo 'Pin: origin nginx.org'; \
		echo 'Pin: release o=nginx'; \
		echo 'Pin-Priority: 900'; \
	} > /etc/apt/preferences.d/99nginx; \
	\
# gnupg was only needed to dearmor the signing key
	apt-mark auto '.*' > /dev/null; \
	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; \
	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
	\
	apt-get update; \
	apt-get install -y --no-install-recommends \
		nginx="$NGINX_VERSION" \
		supervisor \
		tzdata; \
	apt-get dist-clean; \
# drop the nginx.org package's default vhost (it lives in conf.d, unlike Debian's);
# our vhost lives in http.d to keep the same layout (and entrypoint scripts) as the alpine image
	rm -f /etc/nginx/conf.d/default.conf; \
	mkdir -p /etc/nginx/http.d; \
	nginx -v

# Declared here, not after FROM, so the -build variant reuses the layers above from cache.
ARG INCLUDE_BUILD_TOOLS
ARG COMPOSER_VERSION
ARG NODE_VERSION
ARG NODE_SHA256_ARM64
ARG NODE_SHA256_X64
ARG NPM_VERSION
ARG NPM_SHA256

RUN set -eux; \
	if [ "$INCLUDE_BUILD_TOOLS" = 'true' ]; then \
		php -r "readfile('https://getcomposer.org/installer');" | php -- --install-dir=/usr/bin --filename=composer --version="$COMPOSER_VERSION"; \
		\
		savedAptMark="$(apt-mark showmanual)"; \
		apt-get update; \
		apt-get install -y --no-install-recommends git make binutils xz-utils; \
		\
		case "$(dpkg --print-architecture)" in \
			arm64) nodeArch='arm64'; nodeSha256="$NODE_SHA256_ARM64" ;; \
			amd64) nodeArch='x64'; nodeSha256="$NODE_SHA256_X64" ;; \
			*) echo >&2 "error: unsupported architecture"; exit 1 ;; \
		esac; \
		curl -fsSL -o /tmp/node.tar.xz "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$nodeArch.tar.xz"; \
		echo "$nodeSha256 */tmp/node.tar.xz" | sha256sum -c -; \
		tar -xJf /tmp/node.tar.xz -C /usr/local/bin --strip-components=2 --no-same-owner \
			"node-v$NODE_VERSION-linux-$nodeArch/bin/node"; \
		rm /tmp/node.tar.xz; \
		strip --strip-all /usr/local/bin/node; \
		\
		curl -fsSL -o /tmp/npm.tgz "https://registry.npmjs.org/npm/-/npm-$NPM_VERSION.tgz"; \
		echo "$NPM_SHA256 */tmp/npm.tgz" | sha256sum -c -; \
		mkdir -p /usr/local/lib/node_modules; \
		tar -xzf /tmp/npm.tgz -C /usr/local/lib/node_modules --no-same-owner; \
		rm /tmp/npm.tgz; \
		mv /usr/local/lib/node_modules/package /usr/local/lib/node_modules/npm; \
		ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm; \
		ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx; \
		\
		apt-mark auto '.*' > /dev/null; \
		[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; \
		apt-mark manual git make > /dev/null; \
		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
		apt-get dist-clean; \
		\
		composer --version; \
		git --version; \
		[ "$(node --version)" = "v$NODE_VERSION" ]; \
		[ "$(npm --version)" = "$NPM_VERSION" ]; \
	fi

# Configure php/php-fpm
COPY conf/php/php.ini $PHP_INI_DIR/
COPY conf/php/opcache.ini $PHP_INI_DIR/conf.d/
COPY conf/php-fpm/www.conf /usr/local/etc/php-fpm.d/

# Configure nginx
COPY conf/nginx/nginx.conf /etc/nginx/nginx.conf
COPY conf/nginx/default.conf /etc/nginx/http.d/default.conf

# Configure supervisor
COPY conf/supervisor/supervisord.conf /etc/supervisord.conf
COPY conf/supervisor/supervisor.d /etc/supervisor.d

# Configure entrypoint
COPY --chmod=755 conf/docker-entrypoint.d /docker-entrypoint.d/
COPY --chmod=755 docker-entrypoint.sh /

WORKDIR /var/www/html

EXPOSE 80

# Probes nginx -> unix socket -> php-fpm in one request, so it fails if any link in the chain is down.
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
    CMD curl -fsS http://127.0.0.1/ping || exit 1

# supervisord shuts down gracefully on SIGQUIT, stopping each program with its
# own configured stopsignal (QUIT for nginx so in-flight requests finish)
STOPSIGNAL SIGQUIT

ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["supervisord", "-c", "/etc/supervisord.conf"]
