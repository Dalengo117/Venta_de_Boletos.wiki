## Información General

| Campo | Descripción |
|-------|-------------|
| **Código** | CU05 |
| **Nombre** | Ver mis compras |
| **Actor Principal** | Comprador |
| **Prioridad** | Media |
| **Iteración** | Sprint 3 |

## Descripción
Permite al comprador consultar el historial de todas sus compras realizadas, con sus respectivos estados y detalles.

## Flujo Básico

| Paso | Acción |
|------|--------|
| 1 | El comprador selecciona "Ver mis compras" |
| 2 | El sistema solicita el número de identificación |
| 3 | El comprador ingresa su identificación |
| 4 | El sistema busca todas las compras asociadas a esa identificación |
| 5 | El sistema muestra la lista ordenada por fecha (más reciente primero) |
| 6 | Para cada compra, el sistema muestra: |
|    | - Nombre del evento |
|    | - Fecha del evento |
|    | - Número de boletas |
|    | - Ubicaciones (ej: Zona A: 2, Zona B: 1) |
|    | - Valor total a pagar |
|    | - Estado: RESERVADA / PAGADA / CANCELADA |

## Flujos Alternativos

| Paso | Situación | Acción del Sistema |
|------|-----------|-------------------|
| 4a | No hay compras para el ID | Muestra mensaje: "No se encontraron compras registradas" |

## Pantallas Relacionadas
- [CU03 - Comprar boletas](CU03-Comprar-boletas)
- [CU04 - Reportar pago](CU04-Reportar-pago)