# Blog (Laravel 5.2)

My first Laravel project: a small **Laravel 5.2** blog/notes application where pages contain notes, with full create/edit/delete flows for both.

## What's included

- **Pages** — list pages, open a page with its notes, create a page, edit/update, and delete.
- **Notes** — create notes under a page, edit/update, and delete notes.
- Classic Laravel 5.2 structure: routes in `app/Http/routes.php`, `page` and `note` Eloquent models, and Blade views.
- **Asset pipeline** — Gulp with Laravel Elixir 5 and Bootstrap Sass.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 5.5.9+, Laravel 5.2 |
| Frontend | Blade, Bootstrap 3 (Sass), Gulp / Laravel Elixir |
| Database | MySQL (via Eloquent migrations) |

## Data model

Pages and notes (a page has many notes), plus the default users table.

## Getting started

### Requirements

- PHP 5.5.9 or higher (a PHP 5.6/7.0-era runtime suits Laravel 5.2 best)
- Composer
- MySQL
- Node.js and npm (for Gulp/Elixir assets)

### Installation

```bash
git clone https://github.com/mohamedelfert/blog-laravel-5.2.git
cd blog-laravel-5.2

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate
npm install
php artisan serve
```

Open `http://127.0.0.1:8000/pages` to browse pages and notes.

## Testing

```bash
vendor/bin/phpunit
```
