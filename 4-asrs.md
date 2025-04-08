## Atributos de Calidad

### 🧩 Relación entre Atributos de Calidad y Requerimientos No Funcionales

| Atributo de Calidad    | Requerimiento No Funcional Relacionado                                                                              |
|------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Modularidad**        | RNF1: El cálculo del valor total no debe realizarse en el mismo servicio que administra los productos.               |
|                        | RNF7: La arquitectura debe respetar una separación clara de responsabilidades entre los servicios.                  |
| **Interoperabilidad**  | RNF2: Los servicios deben comunicarse entre sí únicamente mediante peticiones HTTP.                                 |
| **Desplegabilidad**    | RNF3: El sistema debe estar contenerizado utilizando Docker para facilitar su despliegue.                            |
| **Disponibilidad**     | RNF4: El entorno completo debe ser orquestado mediante Docker Compose para garantizar ejecución conjunta.            |
| **Mantenibilidad**     | RNF5: La persistencia de los datos debe simularse utilizando archivos JSON en lugar de bases de datos reales.        |
|                        | RNF6: El código fuente debe excluir archivos innecesarios del repositorio mediante un archivo `.gitignore`.          |


---

## ASR (Architecturally Significant Requirements)

| ID    | ASR (Requerimiento Arquitectónicamente Significativo)                                                            | Atributo(s) Afectado(s)              |
|-------|------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| ASR1  | El sistema debe estar dividido en microservicios con responsabilidades bien definidas (productos y cálculo).    | Modularidad, Mantenibilidad          |
| ASR2  | El cálculo del valor total debe realizarse en un microservicio separado del de productos.                       | Modularidad, Interoperabilidad       |
| ASR3  | Los servicios deben comunicarse entre sí mediante peticiones HTTP.                                               | Interoperabilidad                    |
| ASR4  | El entorno debe ser contenerizado con Docker y orquestado con Docker Compose.                                    | Desplegabilidad, Disponibilidad      |
| ASR5  | La arquitectura debe utilizar archivos JSON como persistencia simulada.                                          | Mantenibilidad                       |
| ASR6  | El sistema debe estar diseñado para poder escalar añadiendo servicios sin modificar la lógica central.          | Escalabilidad, Modularidad           |
| ASR7  | El cálculo del valor total debe responder rápidamente al recibir datos de productos.                            | Rendimiento, Disponibilidad          |
