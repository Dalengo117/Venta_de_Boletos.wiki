## Información General

| Campo | Descripción |
|-------|-------------|
| **Código** | CU01 |
| **Nombre** | Crear evento |
| **Actor Principal** | Organizador |
| **Prioridad** | Alta |
| **Iteración** | Sprint 1 |

## Descripción
Permite al organizador crear un nuevo evento en el sistema con toda la información necesaria incluyendo zonas y precios.

## Flujo Básico

| Paso | Acción |
|------|--------|
| 1 | El organizador selecciona la opción "Crear nuevo evento" |
| 2 | El sistema solicita los datos del evento |
| 3 | El organizador ingresa: nombre, fecha, hora, lugar y patrocinador |
| 4 | El sistema solicita el número total de boletas |
| 5 | El organizador ingresa el total de boletas |
| 6 | El sistema solicita la distribución por zonas |
| 7 | El organizador ingresa para cada zona: |
|    | - Zona A: cantidad y precio ($200,000) |
|    | - Zona B: cantidad y precio ($100,000) |
|    | - Zona C: cantidad y precio ($50,000) |
| 8 | El sistema valida que la suma por zona no exceda el total |
| 9 | El sistema guarda el evento y confirma la creación |

## Flujos Alternativos

| Paso | Situación | Acción del Sistema |
|------|-----------|-------------------|
| 8a | Suma de boletas por zona > total | Muestra error: "La suma de boletas por zona excede el total" |

## Precondiciones
- El organizador debe estar autenticado en el sistema

## Postcondiciones
- Se crea un nuevo evento con sus zonas y disponibilidad inicial
- El evento queda disponible para consulta y compra

## Reglas de Negocio
- Las zonas son exactamente 3: A, B y C
- Precios fijos: Zona A = $200,000, Zona B = $100,000, Zona C = $50,000
- La suma de boletas por zona debe ser igual al total del evento

## Pantallas Relacionadas
- Formulario de creación de evento
- Confirmación de creación