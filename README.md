<div align="center">

# Laravel 11 with a Docker PHP Image

**Deploying a Laravel 11 application with Docker and PostgreSQL on Render.**

[![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?style=flat-square&logo=laravel&logoColor=white)](https://laravel.com/)
[![Docker](https://img.shields.io/badge/Docker-PHP_Image-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://render.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
![Fork](https://img.shields.io/badge/Repository-Fork-6E7781?style=flat-square&logo=github&logoColor=white)

</div>

> **Fork note:** This repository is a fork of [render-examples/php-laravel-docker](https://github.com/render-examples/php-laravel-docker). It is kept as a deployment reference for Laravel 11 with Docker and PostgreSQL on Render. The upstream tutorial instructions are preserved below.

## About this fork

This fork is used as a working reference for containerized Laravel deployment patterns, including:

- Building a Laravel 11 application on a Docker PHP image
- Connecting to a Render PostgreSQL database with `DATABASE_URL`
- Configuring `APP_KEY` and `DB_CONNECTION` for production
- Using the pattern as a reference for larger Laravel projects such as SwiftRide ERP

## Upstream tutorial

The original tutorial is available at [Render's Laravel 11 Docker guide](https://render.com/docs/deploy-php-laravel-docker).

### Deployment

1. [Create](https://dashboard.render.com/new/database) a new PostgreSQL database on Render and copy the internal database URL to use below.

2. Fork this repository to your own GitHub account.

3. Create a new **Web Service** on Render, and give Render's GitHub app permission to access your new repository.

4. Select `Docker` for the environment, and add the following environment variables under the **Advanced** section:

   | Key | Value |
   | --- | --- |
   | `APP_KEY` | Output of `php artisan key:generate --show` |
   | `DATABASE_URL` | The **internal database URL** for the database created above |
   | `DB_CONNECTION` | `pgsql` |

5. Deploy the service. Render builds the Docker image and serves the Laravel application at the generated `onrender.com` URL. Register and log in to verify the deployment.

## Repository contents

```text
.
├── app/                 # Laravel application code
├── bootstrap/           # Framework bootstrap and cache
├── config/              # Laravel configuration
├── database/            # Migrations, seeders and factories
├── public/              # Web root
├── resources/           # Views and frontend resources
├── routes/              # Web and console routes
├── scripts/             # Deployment and container scripts
├── tests/               # PHPUnit tests
├── Dockerfile           # Docker PHP image
├── composer.json        # PHP dependencies
├── package.json         # Frontend dependencies
└── README.md
```

## Attribution

Based on [render-examples/php-laravel-docker](https://github.com/render-examples/php-laravel-docker). See the upstream repository for the original instructions and updates.
