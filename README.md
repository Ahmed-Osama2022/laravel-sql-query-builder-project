Project

A Laravel project for practicing CRUD operations with controllers and a Blade UI.

[![Build Status](https://img.shields.io/travis/Ahmed-Osama2022/laravel-sql-query-builder-project.svg?style=flat-square)](https://travis-ci.org/Ahmed-Osama2022/laravel-sql-query-builder-project)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This project serves as a hands-on exercise for developers to solidify their understanding of resource control in Laravel and implement full CRUD (Create, Read, Update, Delete) operations. It utilizes controllers for logic and Blade templating for the user interface, providing a practical environment for skill development.

Features

*   Implement CRUD operations for resources.
*   Manage resource logic through dedicated controllers.
*   Build user interfaces using Laravel's Blade templating engine.
*   Practice working with resource routing.

Installation

```bash
git clone https://github.com/Ahmed-Osama2022/laravel-sql-query-builder-project.git
cd laravel-sql-query-builder-project
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

Usage

To start the development server:

```bash
php artisan serve
```

Access the application in your browser at `http://127.0.0.1:8000`.

Contributing

Contributions are welcome! Please read our CONTRIBUTING.md for more information on how to contribute.

License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
