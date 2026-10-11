El proyecto usa **oxlint** como linter (y **ESLint + Prettier** en el frontend). El linter cubre formato y errores comunes; las reglas de la tabla complementan lo que el linter no obliga. Todo código enviado debe pasar el linter sin errores antes de hacer push.

## Reglas de estilo

| Categoría | Regla |
|---|---|
| Idioma | Todo el código en inglés: identificadores, textos de UI, strings y comentarios. No mezclar idiomas. |
| Imports | Agrupados en `// external imports` y `// internal imports`, ordenados alfabéticamente por el primer identificador importado (el nombre después de `import`, no la ruta). |
| Comentarios | Solo donde el lector no entendería el código por sí solo. No comentar lo obvio. |
| Nombres | Clases y componentes en PascalCase; variables y funciones en camelCase. |
| Utilidades (`utils`) | Cada utilidad es una clase PascalCase con métodos estáticos; el archivo se llama igual que la clase. |
| Vistas (Vue) | `<script setup>` antes del `<template>`. Orden interno: imports → tipos → estado → computed → métodos → watch → lifecycle, con separadores `// --- Section ---`. |
| Templates | Sin lógica de formato en el template; moverla a un `computed` o util. |
| Servicios | Métodos sin repetir el nombre de la entidad (`getAll`, `getById`, `create`, `update`, `delete`). Toda llamada HTTP vive en el service. |
| Variables de entorno | Toda configuración variable (URLs, secretos) se define en `.env`, nunca hardcodeada. |
| Backend (ESM) | Los imports relativos terminan en `.js` (p. ej. `./player.entity.js`). |

## Comandos

### Backend (`/backend`)

| Acción | Comando |
|---|---|
| Ejecutar el linter | `npm run lint` |
| Formatear el código | `npm run format` |
| Compilar | `npm run build` |

### Frontend (`/frontend`)

| Acción | Comando |
|---|---|
| Ejecutar el linter (oxlint + eslint) | `npm run lint` |
| Formatear el código | `npm run format` |
| Verificar tipos | `npm run type-check` |

Un push se considera válido solo si `npm run lint` termina sin errores en el proyecto correspondiente.
