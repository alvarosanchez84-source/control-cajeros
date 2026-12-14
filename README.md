# Control de cajeros

Control de instalaciones de elementos de seguridad en cajeros:

- Cajeros con su kit según entidad y tipo, y estado de cada elemento (pendiente, instalado, incidencia).
- Stock calculado a partir de movimientos, con punto de pedido automático: consumo diario × (plazo real de reposición + margen).
- Solicitudes de reposición a almacén (solicitada → pedida → recibida) que suman stock al recibirse y miden el plazo real.
- Panel ejecutivo con gráficos y exportación a Excel (CSV) y PDF.
- Roles: administrador, cliente (solo su entidad) y consulta.

Estado: prototipo con datos de ejemplo guardados en el navegador. Siguiente paso: conectar Supabase (login y base de datos compartida).
