### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Johan Steven Sierra Cortes|Hernan David Rodriguez Blanco|NO|00/00/0000|

| Nro. | Descripción |
|-|-|
| RF - 0 | El sistema deberá permitir registrar, visualizar y administrar las mesas del restaurante de forma centralizada. Al iniciar el sistema por primera vez, el panel de visualización se encontrará vacío (0 mesas), siendo responsabilidad del administrador realizar el registro manual de cada una. Para crear una mesa, el administrador deberá completar obligatoriamente los campos solicitados, los cuales incluyen el nombre o número identificador de la mesa y la capacidad máxima de personas; una vez registrada, estos datos no podrán ser modificados. Tras su creación, la mesa se añadirá automáticamente al panel principal. El sistema permitirá consultar en tiempo real el estado de cada mesa, definiéndose los siguientes estados: Libre, cuando la mesa se encuentre disponible para recibir clientes, estado que el sistema asignará automáticamente al cerrar el pedido asociado; Ocupada, cuando exista un pedido activo, actualizándose este estado de forma automática en el momento de crear dicho pedido; y Fuera de servicio, cuando la mesa no esté disponible temporalmente (por ejemplo, por limpieza o mantenimiento), estado que deberá ser desactivado manualmente por un usuario autorizado.