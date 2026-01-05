# Use Composer as a base for copying the binary later
ARG PHP_VERSION=8.2
ARG COMPOSER_VERSION=2.5.5

FROM composer:${COMPOSER_VERSION} AS composer_base

# Main PHP-FPM image
FROM php:${PHP_VERSION}-fpm

# Arguments
ARG TIMEZONE="Asia/Jakarta"
ARG COMPOSER_HOME="/var/cache/composer"

ARG PHPCSFIXER_INSTALL=true
ARG PHPCSFIXER_VERSION=3.46.0

ARG PHPCBF_INSTALL=true
ARG PHPCBF_VERSION=3.7.2

ARG OS_USERNAME=vscode
ARG OS_USERID=1000
ARG OS_USERGID=1000

# Set timezone
ENV TZ=${TIMEZONE}

# Install php-cs-fixer if enabled
RUN set -eux \
    && if [ "$PHPCSFIXER_INSTALL" = "true" ]; then \
        curl -L https://github.com/PHP-CS-Fixer/PHP-CS-Fixer/releases/download/v${PHPCSFIXER_VERSION}/php-cs-fixer.phar -o /usr/local/bin/php-cs-fixer \
        && chmod +x /usr/local/bin/php-cs-fixer ; \
    fi

# Install phpcbf/phpcs if enabled
RUN set -eux \
    && if [ "$PHPCBF_INSTALL" = "true" ]; then \
        curl -L https://github.com/squizlabs/PHP_CodeSniffer/releases/download/${PHPCBF_VERSION}/phpcbf.phar -o /usr/local/bin/phpcbf \
        && chmod +x /usr/local/bin/phpcbf \
        && curl -L https://github.com/squizlabs/PHP_CodeSniffer/releases/download/${PHPCBF_VERSION}/phpcs.phar -o /usr/local/bin/phpcs \
        && chmod +x /usr/local/bin/phpcs ; \
    fi

# Composer cache setup
ENV COMPOSER_HOME=${COMPOSER_HOME}
RUN mkdir -p "${COMPOSER_HOME}/cache/files" \
    && mkdir -p "${COMPOSER_HOME}/cache/vcs" \
    && chmod -R 777 "${COMPOSER_HOME}"

# Copy Composer binary
COPY --from=composer_base /usr/bin/composer /usr/bin/composer

# Install required dependencies
RUN apt-get update && apt-get install -y \
    libzip-dev \
    unzip \
    wget \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    mariadb-client \
    git \
    sudo \
    procps \
    nodejs \
    && docker-php-ext-configure gd --with-jpeg --with-freetype \
    && docker-php-ext-install gd zip mysqli pdo_mysql \
    && docker-php-source delete \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/*

# Create matching user/group for Fedora host (UID/GID 1000)
RUN groupadd --gid ${OS_USERGID} ${OS_USERNAME} \
    && useradd --uid ${OS_USERID} --gid ${OS_USERGID} -m ${OS_USERNAME}

# Switch to working directory
WORKDIR /var/www

RUN chown -R ${OS_USERNAME}:${OS_USERNAME} /var/www

# Default user
USER ${OS_USERNAME}
