# Reglas de programación (Front-end)

Reglas esenciales del proyecto Vue.js, divididas por categorías.

## Rutas
- Toda ruta está asociada a una vista.
- Las vistas de administrador están protegidas por un guard que valida el rol.

## Vistas y componentes
- Toda vista es un Single File Component (SFC) con `<script setup>` antes del `<template>`.
- Hay tres vistas por entidad: listar (Index), crear/editar (Form), ver (Show).
- La lógica de formato no va en el template; se mueve a un `computed` o util.
- Los elementos repetidos (tabla, gráfico, selector) se extraen a componentes reutilizables.

## Servicios y datos
- Toda llamada HTTP vive en un service; las vistas no usan axios directamente.
- Los servicios usan el cliente compartido `ApiClient` (que inyecta el token y maneja el 401), nunca `axios` directo.
- Métodos del service sin repetir el nombre de la entidad: `getAll`, `getById`, `create`, `update`, `delete`.
- Los datos se obtienen del Back-end, no de seeders ni del store (salvo el estado de sesión).

## Tipos
- Las interfaces de dominio van en `interfaces/`; los DTOs en `dtos/` (consolidados por módulo, p. ej. `PlayerDTOS.ts`).
- Toda función define el tipo de sus parámetros y de su retorno.

## Configuración y calidad
- Toda variable de entorno (como la URL del API) se define en un archivo `.env`.
- Todo código debe pasar `npm run lint` sin errores antes de un push.
