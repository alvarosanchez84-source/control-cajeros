# Control de cajeros

Control de instalaciones de elementos de seguridad en cajeros (Zona Centro):

- Cajeros por cliente y tipo (kits del glosario de materiales), con estado de cada elemento e incidencias con motivo.
- Solicitudes agrupadas a almacén: varios cajeros de un cliente en una solicitud que genera el Excel "Gestión de Material - Solicitud Almacén ZC" (Materiales varios, Cámaras 180, Báculos). Al marcarla como enviada se descuenta el stock.
- Stock por cliente y código de almacén, con mínimo/máximo, necesidad de los cajeros pendientes y saldo.
- Pedidos de reposición con PR, PO, ubicación y plazo real.
- Informe ejecutivo por cliente (PDF) y exportación a Excel (CSV).
- Roles: administrador, técnico y cliente (solo lectura).

Plantillas del Excel: `plantilla_MV.xlsx`, `plantilla_C180.xlsx`, `plantilla_BAC.xlsx`.

Estado: prototipo con datos guardados en el navegador. Siguiente paso: Supabase (login y base de datos compartida).
