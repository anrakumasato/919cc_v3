FROM php:8.5.13-fpm AS base
RUN apt-get update && apt-get install -y \
    git curl zip unzip \
    libpng-dev libonig-dev libxml2-dev \
    && docker-php-ext-install pdo_mysql mbstring xml bcmath \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer
WORKDIR /var/www/html

# ローカル開発（アプリ未初期化時はコンテナを待機、初期化後はartisan serve起動）
FROM base AS development
# 警告をレスポンスに出さずログへ（Deprecated等がJSONに混ざるのを防ぐ）
RUN printf 'display_errors=Off\nlog_errors=On\n' > "$PHP_INI_DIR/conf.d/dev.ini"
EXPOSE 8000
CMD ["sh", "-c", "if [ -f artisan ]; then php artisan serve --host=0.0.0.0 --port=8000; else tail -f /dev/null; fi"]

# 本番（php-fpm）
FROM base AS production
# 本番はエラーをレスポンスに出さない（Deprecated等がJSONに混ざるのを防ぐ）
RUN cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
COPY . .
RUN composer install --no-dev --optimize-autoloader \
    && php artisan config:cache \
    && php artisan route:cache \
    && php artisan view:cache
EXPOSE 9000
CMD ["php-fpm"]
