# ADR-008: Definición de Bounded Contexts con DDD

**Estado:** Aceptado

## Contexto
El dominio logístico es complejo y debía dividirse para evitar ambigüedad.

## Decisión
Separar el dominio en BCs: Auth, Users, Roles, Drivers, Vehicles, Routes.

## Consecuencias
**Pros:**
- Modelos claros
- Escalabilidad modular

**Contras:**
- Disciplina estricta en límites semánticos
