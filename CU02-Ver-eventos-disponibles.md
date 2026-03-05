## Información General

| Campo | Descripción |
|-------|-------------|
| **Código** | CU02 |
| **Nombre** | Ver eventos disponibles |
| **Actor Principal** | Comprador / Organizador |
| **Prioridad** | Alta |
| **Iteración** | Sprint 1 |

## Descripción
Permite visualizar todos los eventos disponibles en el sistema, mostrando información relevante como fechas y disponibilidad por zona.

## Flujo Básico

| Paso | Acción |
|------|--------|
| 1 | El usuario ingresa al sistema |
| 2 | El usuario selecciona "Ver eventos disponibles" |
| 3 | El sistema muestra la lista de eventos ordenados por fecha (más próximos primero) |
| 4 | Para cada evento, el sistema muestra: |
|    | - Nombre del evento |
|    | - Fecha y hora |
|    | - Lugar |
|    | - Boletas disponibles por zona (Zona A, B, C) |
| 5 | El sistema ofrece la opción "Reservar boletas" para cada evento |

## Flujos Alternativos

| Paso | Situación | Acción del Sistema |
|------|-----------|-------------------|
| 3a | No hay eventos disponibles | Muestra mensaje: "No hay eventos disponibles en este momento" |

## Pantallas Relacionadas
- [CU03 - Comprar boletas](CU03-Comprar-boletas)