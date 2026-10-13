
El Front-end (Vue.js) usa **oxlint + ESLint** como linters y **Prettier** para formato. Los linters cubren formato y errores comunes; las reglas de la tabla complementan lo que no obligan. Todo código debe pasar el linter sin errores antes de hacer push.

## Reglas de estilo

| Categoría | Regla |
|---|---|
| Idioma | Todo el código en inglés: identificadores, textos de UI, strings y comentarios. No mezclar idiomas. |
| Imports | Agrupados en `// external imports` y `// internal imports`, ordenados alfabéticamente por el primer identificador importado (el nombre después de `import`, no la ruta). |
| Comentarios | Solo donde el lector no entendería el código por sí solo. No comentar lo obvio. |
| Nombres | Componentes y clases en PascalCase; variables y funciones en camelCase. |
| Utilidades (`utils`) | Cada utilidad es una clase PascalCase con métodos estáticos; el archivo se llama igual que la clase. |
| Vistas (SFC) | `<script setup>` antes del `<template>`. Orden interno: imports → tipos → estado → computed → métodos → watch → lifecycle, con separadores `// --- Section ---`. |
| Templates | Sin lógica de formato en el template; moverla a un `computed` o util. |
| DTOs | Se consolidan por módulo en un solo archivo (p. ej. `PlayerDTOS.ts` con `CreatePlayerDTO` y `UpdatePlayerDTO`). |
| Servicios | Métodos sin repetir el nombre de la entidad (`getAll`, `getById`, `create`, `update`, `delete`). Toda llamada HTTP pasa por el cliente compartido `ApiClient`, nunca por `axios` directo. |

## Comandos (`/frontend`)

| Acción | Comando |
|---|---|
| Ejecutar el linter (oxlint + eslint) | `npm run lint` |
| Formatear el código | `npm run format` |
| Verificar tipos | `npm run type-check` |

Un push es válido solo si `npm run lint` termina sin errores.
