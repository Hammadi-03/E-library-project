[E-LIBRARY-README.md](https://github.com/user-attachments/files/36496714/E-LIBRARY-README.md)
# 📚 E-Library

A web-based library management system for browsing, borrowing and returning books.

## Features

- Book catalogue with search and pagination
- Borrowing and returns, with automatic overdue flags
- Notifications that refresh every 10 seconds
- Admin dashboard with book, return and overdue statistics
- English, Indonesian and Arabic (right-to-left) interface

## Tech stack

Laravel, Livewire, React, Tailwind CSS, Vite

## Getting started

Requires PHP, Composer, Node.js and a database.

```bash
git clone https://github.com/Hammadi-03/E-library-project.git
cd E-library-project
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run dev
```

In a second terminal, run `php artisan serve`.
