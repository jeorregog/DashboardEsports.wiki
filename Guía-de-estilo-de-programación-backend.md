
El Back-end (Nest.js) usa **oxlint** como linter. El linter cubre formato y errores comunes; las reglas de la tabla complementan lo que el linter no obliga. Todo código debe pasar el linter sin errores antes de hacer push.

## Reglas de estilo

| Categoría | Regla |
|---|---|
| Idioma | Todo el código en inglés: identificadores, mensajes, strings y comentarios. No mezclar idiomas. |
| Imports | Agrupados en `// external imports` y `// internal imports`, ordenados alfabéticamente por el primer identificador importado (el nombre después de `import`, no la ruta). |
| Comentarios | Solo donde el lector no entendería el código por sí solo. No comentar lo obvio. |
| Nombres | Clases en PascalCase; variables y funciones en camelCase. |
| Servicios | Métodos sin repetir el nombre de la entidad (p. ej. `findAll`/`getAll`, `create`, `update`, `remove`/`delete`). |
| DTOs | Un archivo por operación: `create-<entidad>.dto.ts` y `update-<entidad>.dto.ts` (no se consolidan en el back-end). |
| Módulos (ESM) | Los imports relativos terminan en `.js` (p. ej. `./player.entity.js`). |
| Variables de entorno | Secretos y configuración (JWT, puerto, CORS) se leen de `.env`, nunca hardcodeados. |

## Comandos (`/backend`)

| Acción | Comando |
|---|---|
| Ejecutar el linter | `npm run lint` |
| Formatear el código | `npm run format` |
| Compilar | `npm run build` |

Un push es válido solo si `npm run lint` termina sin errores.
