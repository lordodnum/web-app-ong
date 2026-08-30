# Web App ONG — Programa de Apoyo Comunitario

Aplicación web full stack de una **organización sin fines de lucro** para la
asignatura **Programación Web II (IACC)**. Este repositorio reúne, bajo control
de versiones Git y hospedado en GitHub, las funcionalidades desarrolladas a lo
largo de las semanas de la asignatura.

## Funcionalidades del sitio

- **Página informativa** (misión y valores de la organización).
- **Donaciones en línea** (página de donación y carrito basado en sesiones).
- **Registro y gestión de voluntarios**.
- **Publicación de eventos, campañas y noticias**.
- **Base de datos MySQL** para proyectos, donantes y donaciones.

## Stack

| Capa      | Tecnología                |
| --------- | ------------------------- |
| Frontend  | HTML5, CSS3, JavaScript   |
| Backend   | PHP (MySQLi / PDO)        |
| Base datos | MySQL / MariaDB          |
| Control de versiones | Git / GitHub      |

## Estructura de ramas

- `main` — rama principal, código revisado y estable.
- `feature/*` — ramas para nuevas funcionalidades (ej. `feature/donaciones`,
  `feature/voluntarios`). Se integran a `main` mediante *pull requests*.

## Flujo de trabajo colaborativo

1. Bifurcar/clonar el repositorio.
2. Crear una rama `feature/*` desde `main`.
3. Realizar commits con mensajes descriptivos por funcionalidad.
4. Abrir una *pull request* y solicitar revisión del equipo.
5. Discutir posibles conflictos y fusionar (merge) tras la revisión.
6. Seguimiento de tareas y problemas mediante *issues*.

## Cómo ejecutar en local

```bash
php -S localhost:8000
```

Requisitos: PHP 8+, MySQL/MariaDB y el esquema `ORGANIZACION` (tablas
`PROYECTO`, `DONANTE` y `DONACION`) cargado en `sql/esquema.sql`.