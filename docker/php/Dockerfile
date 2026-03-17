# Use the official PHP-FPM image
FROM php:8.4-fpm

# Install necessary PHP extensions
RUN apt-get update && apt-get install -y \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    libwebp-dev \
    libzip-dev \
    libonig-dev \
    zip \
    unzip \
    git \
    mariadb-client \ 
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j$(nproc) gd pdo_mysql mysqli \
    && docker-php-ext-install zip mbstring bcmath opcache

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set the working directory
WORKDIR /var/www/html

# Copy existing application directory contents to the working directory
COPY . /var/www/html

# Install Drush
RUN curl -OL https://github.com/drush-ops/drush-launcher/releases/latest/download/drush.phar && \
    chmod +x drush.phar && \
    mv drush.phar /usr/local/bin/drush

# Set up Drush alias
RUN echo "alias drush='/var/www/html/vendor/bin/drush'" >> /root/.bashrc

# Set permissions
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html

# Ensure the directory exists before setting permissions
RUN mkdir -p /var/www/html/web/sites/default/files/ \
    && chown -R www-data:www-data /var/www/html/web/sites/default/files/

# Expose port 9000
EXPOSE 9000

CMD ["php-fpm"]
