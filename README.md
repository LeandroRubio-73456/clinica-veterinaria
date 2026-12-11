# Clínica Veterinaria

Sistema web para coordinar las cirugías, el personal, los quirófanos y el seguimiento de cada paciente.

[Visitar la demo](https://clinica-veterinaria-demo.onrender.com) · [Portafolio](https://leandrorubio-73456.github.io/portafolio/proyectos/clinica-veterinaria.html)

![Panel de control de la clínica](docs/screenshots/dashboard.png)

## Funciones principales

- Agenda de cirugías con validación de cruces de horario.
- Seguimiento por estados y portal para propietarios.
- Roles para administración, personal, veterinarios y propietarios.
- Indicadores operativos y reportes exportables a CSV y PDF.
- Avisos por correo y recordatorios programados.

## Tecnologías

Laravel 13 · PHP 8.4 · MySQL · Blade · Tailwind CSS · Alpine.js · Pest · Docker Sail.

## Desarrollo local

Requiere Docker Desktop, PHP 8.4 y Composer. Después de clonar el repositorio:

```bash
cp .env.example .env
composer install
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail npm install
./vendor/bin/sail npm run build
```

Abre `http://localhost`. La instalación alternativa, correo local y configuración están en [docs/instalacion.md](docs/instalacion.md).

## Datos de demostración

Contraseña para las cuentas: `password`.

- Administración: `admin@clinica.gob.ec`
- Veterinario: `ejemplo.veterinario@clinica.local`
- Propietario: `ejemplo.propietario.01@clinica.local`

Pruebas: `./vendor/bin/sail artisan test`.
