# IT0049 TFA7 Cayabyab

Laravel 12 POS account manager with validated create/edit forms and prepared avatar uploads for IT0049 TFA7.

## Features

- Validated create and edit forms for customers and users
- Unique usernames and required full names
- Avatar image validation (image type, maximum 2MB) and 256px prepared thumbnails
- Intervention Image preparation plus Laravel public-disk storage
- SQLite migration and seeded customer/user records

## Requirements

- PHP 8.2 or newer
- Composer
- PHP GD or Imagick extension for avatar thumbnail processing

## Setup

1. Clone or download this repository.
2. Run `composer install`.
3. Copy `.env.example` to `.env` if needed.
4. Run `npm install` and `npm run build`.
5. Start the application with `php artisan serve`.
6. Open `http://127.0.0.1:8000/`.

Run `php artisan migrate:fresh --seed` to create the database and demo data. Register a user or use the seeded account `inafrancinecayabyab@gmail.com` with password `password123`.
