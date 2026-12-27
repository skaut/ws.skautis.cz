FROM php:8.6-apache

RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libxml2-dev \
    libzip-dev \
    libonig-dev \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    && docker-php-ext-configure gd \
    --with-freetype --with-jpeg \
    && docker-php-ext-install \
    soap mysqli pdo_mysql zip mbstring gd \
    && rm -rf /var/lib/apt/lists/*

RUN a2enmod rewrite

RUN sed -ri \
    's#DocumentRoot /var/www/html#DocumentRoot /var/www/html/www#' \
    /etc/apache2/sites-available/000-default.conf

RUN printf '%s\n' \
    '<Directory /var/www/html/www>' \
    'AllowOverride All' \
    'Require all granted' \
    '</Directory>' \
    > /etc/apache2/conf-available/ws-local.conf \
    && a2enconf ws-local

COPY --from=composer:2 \
    /usr/bin/composer /usr/local/bin/composer

WORKDIR /var/www/html