# ADR-011: Migración completa a Microservicios desde el inicio del proyecto

**Estado:** Rechazado

## Contexto
Se evaluó la posibilidad de implementar FeltFlow desde el inicio bajo una arquitectura de microservicios para separar módulos críticos como Rutas, Conductores, Vehículos, Usuarios, Roles y Autenticación. Esta aproximación permitiría escalabilidad independiente y despliegues desacoplados, características importantes en soluciones distribuidas de alto tráfico.

Sin embargo, el equipo de desarrollo estaba compuesto únicamente por cuatro integrantes y el proyecto debía mantenerse en un presupuesto limitado. La adopción anticipada de microservicios implicaba incorporar orquestación, monitoreo distribuido, comunicación basada en colas, gateways, despliegues automatizados y mayor complejidad operativa.

## Decisión
Rechazar la implementación temprana de microservicios y optar por un monolito modular.

## Consecuencias

**Pros del rechazo:**
- Reducción significativa en complejidad y costo
- Evita una arquitectura sobredimensionada para la etapa actual
- Permite concentrar esfuerzos en el dominio antes que en infraestructura

**Contras del rechazo:**
- La migración futura podría exigir refactorización y reorganización del dominio
