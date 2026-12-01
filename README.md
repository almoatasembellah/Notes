English | [العربية](README.ar.md)

# Notes

A simple personal notes app. Each user signs up, signs in and manages their own notes (create, view, edit, delete). Built as a Laravel 11 practice project with Laravel Breeze.

## Features

- Sign up, sign in, email verification and password reset (Laravel Breeze).
- Notes CRUD at `/note` (only for signed-in, verified users); `/` redirects there.
- Each note belongs to its user (`notes.user_id`).
- Profile page: edit your details, change your password or delete your account.

## Tech stack

- **Stack:** Laravel 11 · PHP 8.2 · Blade · Tailwind CSS · Alpine.js · Vite · MySQL
- **Pattern:** MVC (Laravel controllers + Blade views)
- **Main tables:** `users`, `notes`

## Run locally

Requirements: PHP, Composer, MySQL, Node.js.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and put its name and login in the `DB_*` keys of `.env`, then:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

Then open http://127.0.0.1:8000.
