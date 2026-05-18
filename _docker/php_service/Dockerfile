FROM php:8.4-fpm

RUN apt-get update && apt-get install -y \
      apt-utils \
      libpq-dev \
      libpng-dev \
      libzip-dev \
      zip unzip \
      git \
      curl \
      libonig-dev \
      libxml2-dev && \
      docker-php-ext-install pdo_mysql bcmath gd zip mysqli mbstring xml && \
      apt-get clean && \
      rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

COPY ./_docker/php_service/php.ini /usr/local/etc/php/conf.d/php.ini

WORKDIR /var/www

