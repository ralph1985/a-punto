<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Datos de A Punto

- La aplicación usa PostgreSQL gestionado con Prisma 7. Consulta `prisma/schema.prisma` y `src/app/actions.ts` para reproducir el comportamiento de los formularios al actualizar datos.
- Identifica el vehículo por `slug` y revisa sus intervenciones, la última lectura por `recordedAt` y todas sus reglas activas. Una regla importada con otro título puede duplicar un aviso. Comprueba qué representa antes de desactivarla.
- Guarda la intervención de taller en `MaintenanceEvent`. Si incluye kilometraje, registra también la lectura asociada en `OdometerReading` con la fecha del servicio, en la misma transacción. Conserva en las notas las mediciones del taller y la referencia de factura que ayuden en la siguiente revisión.
- Guardar una intervención deja las reglas tal como estaban. Si la intervención inicia un nuevo ciclo, actualiza la fecha y el kilometraje base de la regla correspondiente. Si el taller indica una fecha límite concreta, `fixedDueDate` tiene prioridad para el vencimiento por fecha. El kilometraje de vencimiento se calcula sumando el intervalo al kilometraje base.
- La ITV se guarda en `ItvInspection`. Sus acciones sincronizan el vencimiento del vehículo y la lectura de odómetro asociada, si consta.

## Verificación de cambios de datos

- Antes de escribir en producción, prepara una copia o un plan de reversión. Tras guardar, vuelve a leer las filas afectadas y comprueba el resultado en el cálculo que consume la aplicación. Para los avisos, usa `getDashboard()` de `src/lib/dashboard.ts` y comprueba la fecha, los kilómetros y la lista de reglas activas.
- Un aviso vigente pasa a «Próximo» cuando quedan 90 días o menos, o 1.000 km o menos. La fecha y el kilometraje de vencimiento se calculan en `src/lib/maintenance.ts`.
