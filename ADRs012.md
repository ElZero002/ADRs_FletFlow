# ADR-012: Uso de PostgreSQL en lugar de MySQL para almacenamiento principal

**Estado:** Rechazado

## Contexto
PostgreSQL ofrece capacidades avanzadas para manejo de datos geoespaciales (PostGIS), transacciones complejas y tipos de datos modernos. Dado que el sistema incluye tracking, rutas y posiciones, se consideró su uso para el almacenamiento principal.

Sin embargo, los requerimientos operativos de FeltFlow no demandaban funcionalidades geoespaciales profundas; el tracking en tiempo real se manejaba vía Redis, y las rutas se obtenían mediante proveedores externos (Google Maps u OSM). Además, MySQL generaba menor costo operativo, mayor simplicidad y mejor compatibilidad con el despliegue previsto.

## Decisión
Rechazar PostgreSQL como base de datos principal y mantener MySQL.

## Consecuencias

**Pros del rechazo:**
- Simplifica despliegue y administración
- Reduce carga operativa y costo de hosting
- Mantiene compatibilidad directa con los ORM seleccionados

**Contras del rechazo:**
- Se renuncia a funciones geoespaciales avanzadas que podrían ser útiles en una futura evolución
