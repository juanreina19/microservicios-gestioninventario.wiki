## Atributos de Calidad

| Atributo de Calidad    | Descripción                                                                 |
|------------------------|-----------------------------------------------------------------------------|
| **Modularidad**        | Capacidad de dividir el sistema en componentes con responsabilidades claras. |
| **Mantenibilidad**     | Facilidad para modificar y extender el sistema en el tiempo.                |
| **Escalabilidad**      | Capacidad de manejar el crecimiento de carga o datos sin pérdida de rendimiento. |
| **Desplegabilidad**    | Facilidad para implementar o actualizar componentes del sistema.            |
| **Disponibilidad**     | Capacidad del sistema de estar accesible y operativo cuando se necesite.    |
| **Rendimiento**        | Tiempo que tarda el sistema en responder a una solicitud o completar una tarea. |
| **Interoperabilidad**  | Capacidad de los servicios de comunicarse y trabajar correctamente entre ellos. |

---

## 🛠️ ASR (Architecturally Significant Requirements)

| ID    | ASR (Requerimiento Arquitectónicamente Significativo)                                                            | Atributo(s) Afectado(s)              |
|-------|------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| ASR1  | El sistema debe estar dividido en microservicios con responsabilidades bien definidas (productos y cálculo).    | Modularidad, Mantenibilidad          |
| ASR2  | El cálculo del valor total debe realizarse en un microservicio separado del de productos.                       | Modularidad, Interoperabilidad       |
| ASR3  | Los servicios deben comunicarse entre sí mediante peticiones HTTP.                                               | Interoperabilidad                    |
| ASR4  | El entorno debe ser contenerizado con Docker y orquestado con Docker Compose.                                    | Desplegabilidad, Disponibilidad      |
| ASR5  | La arquitectura debe utilizar archivos JSON como persistencia simulada.                                          | Mantenibilidad                       |
| ASR6  | El sistema debe estar diseñado para poder escalar añadiendo servicios sin modificar la lógica central.          | Escalabilidad, Modularidad           |
| ASR7  | El cálculo del valor total debe responder rápidamente al recibir datos de productos.                            | Rendimiento, Disponibilidad          |
