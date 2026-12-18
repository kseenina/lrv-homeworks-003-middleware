# Домашнее задание к занятию «1.3. Laravel. Middleware. Авторизация.»

## Используемые компоненты
- PHP 8.3 и выше
- Laravel 13
- Laravel UI
- Bootstrap
- Vite 8 и выше
- SQLite
- Blade
- Node.js 24 и выше
- npm 11 и выше

## Правила запуска проекта
1. Клонировать репозиторий
2. Установить зависимости через composer install и npm install
3. Собрать стили и скрипты через npm run build
4. Создать файл настроек и ключ приложения через cp .env.example .env и php artisan key:generate
5. Убедиться, что файл базы данных database/database.sqlite создан
6. Выполнить миграции через php artisan migrate
7. Запустить сервер через php artisan serve
Приложение будет доступно по адресу [http://localhost:8000/login](http://localhost:8000/login)

## Структура проекта
- [Защищенный контроллер](app/Http/Controllers/ProfileController.php)
- [Страница профиля](resources/views/profile.blade.php)
- [Маршрутизация](routes/web.php)