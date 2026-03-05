## Información General

| Campo | Descripción |
|-------|-------------|
| **Código** | CU06 |
| **Nombre** | Liberar reservas vencidas |
| **Actor Principal** | Sistema (Automático) / Administrador |
| **Prioridad** | Baja |
| **Iteración** | Sprint 3 |

## Descripción
Proceso automático que revisa las reservas con más de 24 horas de antigüedad en estado "RESERVADA" y las cancela, liberando las boletas nuevamente para la venta.

## Flujo Básico

| Paso | Acción |
|------|--------|
| 1 | El sistema ejecuta el proceso de limpieza (cada hora / diariamente) |
| 2 | El sistema busca todas las reservas con estado "RESERVADA" |
| 3 | Para cada reserva, calcula las horas transcurridas desde su creación |
| 4 | Si una reserva tiene >24 horas, cambia estado a "CANCELADA" |
| 5 | El sistema libera las boletas asociadas a la reserva cancelada |
| 6 | El sistema registra la cancelación en un log |

## Flujos Alternativos

| Paso | Situación | Acción del Sistema |
|------|-----------|-------------------|
| 3a | No hay reservas vencidas | Termina el proceso sin cambios |