# ADR-006: Uso de Redis para Tracking GPS

**Estado:** Aceptado

## Contexto
El tracking generaba demasiadas operaciones por minuto.

## Decisión
Utilizar Redis para caching temporal.

## Consecuencias
**Pros:**
- Baja latencia

**Contras:**
- Memoria volátil que requiere sincronización
