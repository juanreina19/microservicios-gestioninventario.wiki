### Requerimientos funcionales

***
| ID   | Requerimiento Funcional                                                                 |
|------|-------------------------------------------------------------------------------------------|
| RF1  | El sistema debe permitir registrar nuevos productos con nombre, código único, precio unitario y cantidad disponible. |
| RF2  | El sistema debe permitir consultar la información de los productos registrados.          |
| RF3  | El sistema debe permitir actualizar la información de los productos. |
| RF4  | El sistema debe calcular automáticamente el valor total del inventario de un producto cada vez que se actualicen sus datos. |
| RF5  | El cálculo del valor total debe ser realizado por un servicio independiente desarrollado en Python. |
| RF6  | El servicio de productos debe comunicarse con el servicio de cálculo mediante peticiones HTTP. |
| RF7  | El sistema debe simular la persistencia de datos utilizando archivos JSON.               |
| RF8  | El sistema debe exponer al menos una ruta de prueba por cada servicio para validar su funcionamiento (por ejemplo, mediante Postman). |
