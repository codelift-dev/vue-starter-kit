# Laravel + Vue Starter Kit

> **CodeLift production-hardened fork.** This branch carries Docker-verified
> production-hardening improvements on top of the official starter kit. The
> full verification log, the rationale for every commit, and the before/after
> diff are documented at:
>
> **https://codelift.lb-product.com/en/articles/laravel-inertia-starter-kit-hardening**
> （日本語: https://codelift.lb-product.com/ja/articles/laravel-inertia-starter-kit-hardening ）
>
> CodeLift verifies official sample code in Docker and publishes the improved
> forks — see [codelift.lb-product.com](https://codelift.lb-product.com).

## Introduction

Our Vue starter kit provides a robust, modern starting point for building Laravel applications with a Vue frontend using [Inertia](https://inertiajs.com).

Inertia allows you to build modern, single-page Vue applications using classic server-side routing and controllers. This lets you enjoy the frontend power of Vue combined with the incredible backend productivity of Laravel and lightning-fast Vite compilation.

This Vue starter kit utilizes Vue 3 and the Composition API, TypeScript, Tailwind, and the [shadcn-vue](https://www.shadcn-vue.com) component library.

## Setup

On a fresh clone, run Composer **before** Node:

```
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm install
npm run build
php artisan test
```

The Vite build relies on `@laravel/vite-plugin-wayfinder`, which shells out to
`php artisan wayfinder:generate` to regenerate route types. Running `npm run build`
before `composer install` fails with an opaque
`require(vendor/autoload.php): Failed to open stream` error from the Artisan bootstrap,
because `artisan` cannot boot without Composer dependencies in place.

## Official Documentation

Documentation for all Laravel starter kits can be found on the [Laravel website](https://laravel.com/docs/starter-kits).

## Contributing

Thank you for considering contributing to our starter kit! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

All contributions to the Starter Kits from now on should be made through [Maestro](https://github.com/laravel/maestro).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## License

The Laravel + Vue starter kit is open-sourced software licensed under the MIT license.
