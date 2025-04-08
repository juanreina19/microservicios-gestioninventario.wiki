### Requerimientos no funcionales
***
| ID    | Requerimiento No Funcional                                                                 |
|-|-|
| RNF1  | El cálculo del valor total no debe realizarse en el mismo servicio que administra los productos. Debe delegarse a un microservicio independiente. |
| RNF2  | Los servicios deben comunicarse entre sí únicamente mediante peticiones HTTP.              |
| RNF3  | El sistema debe estar contenerizado utilizando Docker para facilitar su despliegue.        |
| RNF4  | El entorno completo debe ser orquestado mediante Docker Compose para garantizar ejecución conjunta. |
| RNF5  | La persistencia de los datos debe simularse utilizando archivos JSON en lugar de bases de datos reales. |
| RNF6  | El código fuente debe excluir archivos innecesarios del repositorio mediante un archivo `.gitignore`. |
| RNF7  | La arquitectura debe respetar una separación clara de responsabilidades entre los servicios. |
