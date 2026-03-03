El representante de una reconocida productora de eventos musicales ha identificado la necesidad de digitalizar el proceso de creación de eventos y venta de boletas para sus conciertos. Actualmente, la productora maneja este proceso de manera manual, lo que ha generado inconvenientes como la sobreventa de boletas, la pérdida de registros de compras y la dificultad para que los asistentes puedan consultar el estado de sus reservas. Para solucionar estos problemas, se ha propuesto desarrollar un sistema que permita gestionar de manera eficiente todo el ciclo de vida de un evento y la venta de sus boletas.

El sistema debe permitir a los administradores de la productora crear nuevos eventos musicales especificando para cada uno la fecha, hora, lugar, el número total de boletas disponibles y su distribución por zonas o localidades. Cada zona debe tener un precio específico dentro del catálogo establecido de 50, 100 o 200 unidades monetarias. La idea es que el sistema permita adicionar eventos en cualquier momento, y también modificar sus datos si es necesario, aunque los eventos con boletas vendidas no deberían poder eliminarse para mantener la integridad de las compras realizadas.

Cuando un comprador accede al sistema, debe poder ver la lista de eventos disponibles con información clara sobre la fecha, nombre del evento y la cantidad de boletas disponibles por cada zona. Desde este listado, el comprador debe poder seleccionar un evento e iniciar el proceso de compra de boletas. Para la compra, el sistema debe solicitar el nombre y número de identificación del comprador, permitirle seleccionar la zona deseada y la cantidad de boletas a adquirir, con un límite máximo de 10 boletas por zona. El comprador puede adquirir boletas de diferentes zonas en una misma transacción. Una vez confirmada la selección, el sistema debe solicitar el método de pago y registrar la compra en estado de reservada, quedando las boletas apartadas por un periodo de 24 horas.

Para el proceso de pago, el comprador debe poder reportar el pago de sus boletas reservadas ingresando su número de identificación. El sistema debe mostrar las compras pendientes y solicitar un código de pago con el monto correspondiente. Si el valor del código de pago es igual o superior al precio total de las boletas reservadas, el sistema debe cambiar el estado de la compra a pagada y asignar definitivamente las boletas al comprador. En caso de que no se presente un código de pago válido dentro de las 24 horas posteriores a la reserva, las boletas deben liberarse automáticamente y estar nuevamente disponibles para otros compradores.

El sistema también debe permitir a los compradores consultar el historial de todas sus compras realizadas, pudiendo visualizar para cada una el nombre del evento, número de boletas adquiridas, las ubicaciones (zonas) de las boletas, el valor total que se debe pagar o se pagó, y el estado actual de la compra, que puede ser reservada, pagada o cancelada por falta de pago. Esta información debe presentarse ordenada por la fecha más reciente de la compra, mostrando también la fecha del evento.

Con toda esta información, el sistema debe permitir a los usuarios hacer las siguientes consultas y operaciones:

* Crear nuevos eventos con su información completa y distribución de boletas por zonas

* Ver la lista de eventos disponibles con su disponibilidad de boletas por localidad

* Comprar boletas para un evento seleccionado, con validación de disponibilidad y límite por compra

* Reportar el pago de boletas reservadas mediante código de pago

* Consultar el historial de compras realizadas por un comprador, con sus detalles y estados

* Liberar automáticamente las boletas de reservas no pagadas después de 24 horas

El sistema debe garantizar la integridad de los datos, evitando la sobreventa de boletas y manteniendo un registro histórico confiable de todas las transacciones realizadas.