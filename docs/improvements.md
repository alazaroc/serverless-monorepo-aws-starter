# Mejoras detectadas

Fruto de la revisión del código y de la documentación. Solo lo pendiente: cuando una mejora se aplica, se borra de la lista.
Última revisión: 2026-12-11 (commit `aa82963`)

## Prioridad alta

## Prioridad media

- **Tests casi inexistentes.** Solo hay un fichero que prueba esquemas zod; ni handlers, ni `checkItemAccess` (permisos owner/read/write), ni el frontend tienen test, y los scripts usan `--passWithNoTests`, así que CI queda verde sin ejecutar nada en el frontend. El README presenta «tests» y el patrón de ownership y compartición como listo para copiar. Evidencia: `backend/src/__tests__/schemas.test.ts:1`, `frontend/package.json:9`, `backend/package.json:9`, `.github/workflows/pipeline.yml:50-53`.
- **Revocar un acceso tarda hasta 30 s en aplicarse.** `checkItemAccess` cachea el resultado por instancia de Lambda sin invalidarlo al borrar un share o un item, así que un usuario revocado sigue leyendo y escribiendo durante el TTL. Evidencia: `backend/src/lib/auth.ts:39-40`, `backend/src/handlers/shares.ts:65-72`.
- **Borrado en cascada incompleto.** `deleteItem` consulta los shares sin paginar (máx. 1 MB por consulta) y los borra uno a uno sin transacción; si falla a medias o hay más de una página, quedan shares huérfanos que `byUser` seguirá devolviendo. Evidencia: `backend/src/handlers/items.ts:144-163`.
- **Tabla `users` sin uso.** Se crea con su GSI `byEmail` (con PITR y `RETAIN`), pero ningún handler la lee ni la escribe (el CDK tampoco le da permisos) y solo aparece en `TABLE_NAMES`; el README la cuenta entre las 3 tablas. Eliminarla o usarla. Evidencia: `infra/cdk/lib/storage-stack.ts:46-50`, `shared/src/constants.ts:29`, `README.md:46`.

## Prioridad baja

- **Listado de usuarios sin paginar.** `ListUsers` con `Limit: 60` y sin `PaginationToken`: con más de 60 usuarios el panel de administración no los muestra. Evidencia: `backend/src/handlers/users.ts:74`.
- **Compartir sin validar el destinatario.** `addShare` acepta cualquier `userId`: no comprueba que exista ni que no sea el propio dueño. Evidencia: `backend/src/handlers/shares.ts:43-59`.
- **El admin puede degradarse, deshabilitarse o borrarse a sí mismo.** No hay guarda y se puede dejar la app sin administradores. Evidencia: `backend/src/handlers/users.ts:98-127`.
- **CORS abierto a cualquier origen.** `allowOrigins: ['*']` en la API; el frontend tiene un dominio conocido en CloudFront (la API exige JWT, el riesgo es bajo). Evidencia: `infra/cdk/lib/api-stack.ts:76`.
