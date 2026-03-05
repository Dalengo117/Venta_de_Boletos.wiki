| Identificador | HU03 |
|---------------|------|
| **Nombre** | Comprar boletas |
| **Descripción** | Como comprador, quiero seleccionar un evento, elegir la zona y cantidad de boletas (máximo 10 por zona), ingresar mi nombre e identificación, seleccionar método de pago (tarjeta crédito, débito o PSE), para poder reservar mis boletas y asegurar mi asistencia al evento. |
| **Criterios de aceptación** | * Validar que la cantidad solicitada no exceda las boletas disponibles en la zona |
| | * Validar que la cantidad por zona sea entre 1 y 10 boletas |
| | * Permitir agregar múltiples zonas a la misma compra |
| | * Calcular el total a pagar (suma de cantidad * precio por zona) |
| | * Al confirmar, las boletas se apartan por 24 horas (estado RESERVADA) |
| | * Mostrar mensaje de confirmación con el número de reserva y tiempo límite de pago |
| | * Si no hay disponibilidad, mostrar mensaje de error |
| **Mockup / Interfaz** | ![Pantalla de compra](imagenes/comprar-boletas-mockup.png) |
| | *Imagen referente: Pantalla con selección de evento, zonas, cantidades, datos del comprador y métodos de pago* |
| **Autor** | Desarrollador |