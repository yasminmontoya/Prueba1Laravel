# Prueba 1 Laravel: registro de trámites

Prueba técnica en Laravel: una aplicación web para registrar trámites y consultarlos por número de radicado.

## Funcionalidades

- Registro e inicio de sesión de usuarios.
- Crear, listar, editar y eliminar trámites (número de radicado, fecha, título, temas y usuario).
- Catálogo de temas para clasificar los trámites.
- Consulta de un trámite por su número de radicado.

## Tecnologías

PHP 7 · Laravel 7 · MySQL · Blade · Bootstrap

## Cómo ejecutarlo

Requisitos: PHP, Composer, Node.js y MySQL (por ejemplo con XAMPP).

```bash
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
```

Configura la base de datos en `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) y luego:

```bash
php artisan migrate
php artisan serve
```

Abre `http://localhost:8000/`.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
