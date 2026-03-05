| Identificador | HU04 |
|---------------|------|
| **Nombre** | Reportar pago |
| **Descripción** | Como comprador, quiero ingresar mi número de identificación y registrar el número de comprobante de pago de mis boletas reservadas, para que el sistema valide el pago y confirme mi compra. |
| **Criterios de aceptación** | * Al ingresar la identificación, mostrar las reservas en estado RESERVADA del comprador |
| | * Mostrar para cada reserva: evento, zona, cantidad, total a pagar y tiempo restante para pagar |
| | * Permitir seleccionar una reserva e ingresar número de comprobante |
| | * Validar que el valor pagado sea exactamente igual al total de la reserva |
| | * Si el pago es exitoso, cambiar estado a PAGADA |
| | * Si la reserva tiene más de 24 horas, mostrar mensaje "Reserva expirada" |
| | * Mostrar mensaje de confirmación del pago |
| **Mockup / Interfaz** | ![Pantalla de pago](imagenes/reportar-pago-mockup.png) |
| | *Imagen referente: Pantalla con campo de identificación, listado de reservas y campo para número de comprobante* |
| **Autor** | Desarrollador |