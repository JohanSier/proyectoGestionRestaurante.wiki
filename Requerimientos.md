### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Johan Steven Sierra Cortes|Hernan David Rodriguez Blanco|NO|00/00/0000|

| Nro. | Descripción |
|-|-|
| RF - 0 | El sistema deberá permitir registrar, visualizar y administrar las mesas del restaurante dentro de la plataforma, permitiendo crear nuevas mesas con un identificador único, número o nombre y capacidad de personas, así como consultar en tiempo real el estado de cada mesa (disponible, ocupada o fuera de servicio). Además, el sistema deberá actualizar automáticamente el estado de la mesa cuando se cree o finalice un pedido asociado, permitir modificar la información de la mesa cuando sea necesario y evitar su eliminación si existe un pedido activo relacionado, garantizando la consistencia y organización del flujo de atención dentro del restaurante.
| RF - 1 | El sistema deberá permitir crear y gestionar pedidos asociados a una mesa específica del restaurante, registrando automáticamente la fecha, hora y usuario que genera el pedido, y permitiendo agregar productos del menú indicando cantidad y observaciones si aplica. Asimismo, el sistema deberá calcular y mostrar el total del pedido en tiempo real, permitir actualizar el pedido mientras se encuentre abierto (agregar, modificar o eliminar productos) y, finalmente, permitir cerrar el pedido para generar el total final y cambiar el estado de la mesa a disponible. |

|RF - 2 |El sistema deberá permitir la gestión completa del menú del restaurante dentro de la plataforma, permitiendo registrar nuevos productos con información detallada como nombre del producto, categoría, precio, descripción y estado de disponibilidad, con el objetivo de mantener un catálogo organizado que pueda ser utilizado al momento de crear pedidos. Asimismo, el sistema deberá permitir visualizar la lista de todos los productos registrados en el menú, facilitando su consulta por parte del personal del restaurante, así como actualizar la información de los productos cuando sea necesario, por ejemplo, al modificar el precio, la categoría o la disponibilidad del producto. Además, el sistema deberá permitir eliminar productos del menú siempre que estos no se encuentren asociados a pedidos activos, garantizando la consistencia de la información dentro del sistema y asegurando que únicamente los productos disponibles puedan ser seleccionados al momento de agregar elementos a un pedido.
|