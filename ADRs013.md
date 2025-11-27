# ADR-013: Uso de Firebase o Supabase para el seguimiento GPS

**Estado:** Rechazado

## Contexto
Se consideró almacenar el tracking GPS en servicios gestionados como Firebase o Supabase, dada su baja latencia y sincronización en tiempo real. Sin embargo, integrar estos servicios implicaba pérdida de control sobre la infraestructura, dependencia de un tercero para un proceso crítico y mayor costo a medida que creciera el número de conductores.

## Decisión
Rechazar el uso de servicios externos de sincronización y optar por una combinación MySQL + Redis.

## Consecuencias

**Pros del rechazo:**
- Mantiene independencia tecnológica
- Permite optimizar el tracking según necesidades específicas
- Reduce costos por conductor y evita tarifas variables

**Contras del rechazo:**
- Requiere gestionar internamente lógica de sincronización y almacenamiento temporal
