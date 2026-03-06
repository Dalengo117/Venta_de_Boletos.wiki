| Identificador | HU03 |
|---------------|------|
| **Nombre** | Comprar boletas |
| **Descripción** | Como usuario, quiero seleccionar un evento, elegir la zona y cantidad de boletas (máximo 10 por zona), ingresar mi nombre e identificación, seleccionar método de pago (tarjeta crédito, débito o PSE), para poder reservar mis boletas y asegurar mi asistencia al evento. |
| **Criterios de aceptación** | * Validar que la cantidad solicitada no exceda las boletas disponibles en la zona |
| | * Validar que la cantidad por zona sea entre 1 y 10 boletas |
| | * Permitir agregar múltiples zonas a la misma compra |
| | * Calcular el total a pagar (suma de cantidad * precio por zona) |
| | * Al confirmar, las boletas se apartan por 24 horas (estado RESERVADA) |
| | * Mostrar mensaje de confirmación con el número de reserva y tiempo límite de pago |
| | * Si no hay disponibilidad, mostrar mensaje de error |
| **Mockup / Interfaz** |<img width="732" height="820" alt="image" src="https://github.com/user-attachments/assets/327c5cec-3b38-4e84-a798-4d482e82e937" />|
| | <img width="753" height="830" alt="image" src="https://github.com/user-attachments/assets/058abafd-dc95-4276-a02e-0f515c0c7ea0" />|
||<img width="569" height="807" alt="image" src="https://github.com/user-attachments/assets/9c69195c-3925-421f-a9b1-bfd715a138a6" />|
| **Autor** | Desarrollador |