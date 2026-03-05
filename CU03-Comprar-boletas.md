## Información General

| Campo | Descripción |
|-------|-------------|
| **Código** | CU03 |
| **Nombre** | Comprar boletas |
| **Actor Principal** | Comprador |
| **Prioridad** | Alta |
| **Iteración** | Sprint 2 |

## Descripción
Permite a un comprador reservar boletas para un evento específico, seleccionando zonas y cantidades, con un límite máximo de 10 boletas.

## Flujo Básico

| Paso | Acción |
|------|--------|
| 1 | El comprador selecciona un evento desde [CU02](CU02-Ver-eventos-disponibles) |
| 2 | El sistema muestra el detalle del evento y las zonas disponibles |
| 3 | El comprador ingresa sus datos: nombre y número de identificación |
| 4 | El comprador selecciona una zona y la cantidad de boletas (máx. 10) |
| 5 | El comprador puede agregar más zonas a la misma compra |
| 6 | El comprador selecciona método de pago: |
|    | - Tarjeta de crédito |
|    | - Tarjeta débito |
|    | - PSE |
| 7 | El sistema valida disponibilidad |
| 8 | El sistema crea la reserva con estado "RESERVADA" |
| 9 | El sistema asigna fecha de expiración: 24 horas |
| 10 | El sistema muestra resumen y confirma la reserva |

## Flujos Alternativos

| Paso | Situación | Acción del Sistema |
|------|-----------|-------------------|
| 4a | Cantidad > 10 | Muestra error: "Máximo 10 boletas por zona" |
| 7a | Disponibilidad insuficiente | Muestra error: "No hay suficientes boletas disponibles" |

## Pantallas Relacionadas
- [CU04 - Reportar pago](CU04-Reportar-pago)
- [CU05 - Ver mis compras](CU05-Ver-mis-compras)