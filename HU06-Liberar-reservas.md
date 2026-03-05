| Identificador | HU06 |
|---------------|------|
| **Nombre** | Liberar reservas vencidas |
| **Descripción** | Como sistema, quiero ejecutar un proceso automático que revise las reservas con estado RESERVADA que tengan más de 24 horas de antigüedad, para cancelarlas y liberar las boletas nuevamente para la venta. |
| **Criterios de aceptación** | * El proceso debe ejecutarse automáticamente (cada hora o diariamente según configuración) |
| | * Identificar todas las reservas con estado RESERVADA y fecha de creación > 24 horas |
| | * Cambiar el estado de esas reservas a CANCELADA |
| | * Liberar las boletas asociadas (incrementar disponibilidad en las zonas correspondientes) |
| | * Registrar en un log las reservas canceladas para auditoría |
| | * El tiempo de expiración (24 horas) debe ser configurable en archivo de propiedades |
| **Mockup / Interfaz** | *No aplica - Proceso automático de sistema* |
| **Autor** | Desarrollador |