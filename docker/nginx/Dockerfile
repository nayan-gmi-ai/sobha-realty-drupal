FROM nginx:latest

COPY default.conf /etc/nginx/conf.d/default.conf

WORKDIR /var/www/html

# Adjust permissions if needed
RUN chown -R www-data:www-data /var/www/html
