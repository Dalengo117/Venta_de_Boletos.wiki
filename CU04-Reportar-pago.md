## Información General

| Campo | Descripción |
|-------|-------------|
| **Código** | CU04 |
| **Nombre** | Reportar pago |
| **Actor Principal** | Comprador |
| **Prioridad** | Media |
| **Iteración** | Sprint 2 |

## Descripción
Permite al comprador registrar el pago de una reserva existente, utilizando un número de comprobante y validando que el monto pagado sea el correcto.

## Flujo Básico

| Paso | Acción |
|------|--------|
| 1 | El comprador selecciona "Reportar pago" |
| 2 | El sistema solicita el número de identificación |
| 3 | El comprador ingresa su identificación |
| 4 | El sistema busca y muestra las reservas en estado "RESERVADA" |
| 5 | El comprador selecciona la reserva a pagar |
| 6 | El sistema muestra el valor total a pagar |
| 7 | El comprador ingresa el número de comprobante de pago |
| 8 | El sistema valida que el monto pagado sea correcto |
| 9 | El sistema cambia el estado a "PAGADA" |
| 10 | El sistema confirma el pago exitoso |

## Flujos Alternativos

| Paso | Situación | Acción del Sistema |
|------|-----------|-------------------|
| 4a | No hay reservas para el ID | Muestra mensaje: "No se encontraron reservas" |
| 8a | Monto incorrecto | Muestra error: "El valor pagado no coincide con el total" |
| 8b | Reserva expirada (>24h) | Muestra error: "La reserva ha expirado" |

## Pantallas Relacionadas
- [CU03 - Comprar boletas](CU03-Comprar-boletas)
- [CU05 - Ver mis compras](CU05-Ver-mis-compras)