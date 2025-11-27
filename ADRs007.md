# ADR-007: Anti-Corruption Layer para Proveedor de Mapas

**Estado:** Aceptado

## Contexto
Los proveedores externos no debían contaminar el dominio.

## Decisión
Implementar un ACL en Routes BC.

## Consecuencias
**Pros:**
- Desacoplamiento total

**Contras:**
- Requiere lógica de traducción adicional
