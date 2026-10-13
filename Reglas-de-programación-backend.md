# Reglas de programación (Back-end)

Reglas esenciales del proyecto Nest.js, divididas por categorías.

## Estructura
- Cada entidad del dominio tiene su propio módulo en `src/<modulo>/`.
- Un módulo agrupa: `entity`, `dto/`, `service`, `controller`, `module`.
- El controller expone rutas, el service contiene la lógica; nunca al revés.

## Entidades
- Toda entidad lleva `id`, `createdAt` (`@CreateDateColumn`) y `updatedAt` (`@UpdateDateColumn`).
- Las relaciones se declaran con decoradores de TypeORM (`@OneToMany`, `@ManyToOne`).
- La contraseña se guarda siempre hasheada, nunca en texto plano.

## DTOs
- Un archivo por operación: `create-*.dto.ts` y `update-*.dto.ts` (no se consolidan en el back-end).
- El DTO de update tiene todos los campos opcionales.
- Las rutas reciben datos solo a través de DTOs, no de la entidad directa.

## Servicios y controladores
- El service expone los métodos del CRUD sin repetir el nombre de la entidad (listar, obtener por id, crear, actualizar, eliminar).
- Lanzar `NotFoundException` cuando un recurso no existe.
- Un `@Controller('<recurso>')` por entidad, en plural, con rutas REST (`GET /`, `GET /:id`, `POST /`, `PATCH /:id`, `DELETE /:id`).
- El controller usa el service; nunca accede al repositorio directamente.

## Seguridad
- Lecturas (`GET`) requieren usuario autenticado (`JwtAuthGuard`).
- Escrituras y el módulo de usuarios requieren admin (`AdminGuard`).
- Ninguna respuesta expone la contraseña; el registro crea usuarios con `isAdmin = false`.

## Configuración y calidad
- Secretos y variables (JWT, puerto, CORS) se leen de variables de entorno, nunca hardcodeados.
- Los imports relativos terminan en `.js` (ESM), agrupados y ordenados alfabéticamente.
- Todo código debe pasar `npm run lint` sin errores antes de un push.
