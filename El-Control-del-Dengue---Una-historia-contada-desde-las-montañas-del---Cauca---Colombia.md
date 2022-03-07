### Preparación de los Datos: 

los datos fueron obtenidos mediante encuesta simple aleatoria en el municipio de Patía ubicado en el departamento del Cauca, esta información hace parte de una investigación científica realizada por un integrante del equipo.


### Descripción general de las variables.

| Variable Original                                 | Nombre de la variable usada en el Modelado | Tipo de Variable |
| ------------------------------------------------- | ------------------------------------------ | ---------------- |
| ¿Alguna vez un médico le ha diagnosticado Dengue? | Tuvo\_Dengue                               | Texto            |
| Numero de Vivienda                                | Num\_Vivienda                              | Numerica         |
| Barrio                                            | Barrio                                     | Texto            |
| ¿Qué hace para evitar que los Zancudos lo piquen? | Metodo\_Prevencion                         | Texto            |
| Latitud (Diligenciada por el encuestador) | Latitud                                    | Coordenada        |
| Longitud (Diligenciada por el encuestador) | Longitud                                   | Coordenada        |

## Limpieza de Datos

Los datos fueron digitados manual y posteriormente mediante el lenguaje de programación Python se procedió a limpiarlos mediante la estandarización de las respuestas, la eliminación de datos atípicos y espacios en blanco, por último, realizamos una unión de bases de datos de los distintos encuestadores. para esto usamos la librería de Pandas y Numpy.

## Modelado

Para el modelo de los datos se encontró el valor nominal de viviendas ya que en la fuente original los datos se encontraban especificados por porcentaje para cada una de las manzanas de la cabecera municipal (El Bordo) del municipio de Patía ubicado en el departamento del Cauca.

Una vez hallados los datos nominales se procedió a:
* Encontrar la proporción de métodos de prevención usados para todo el municipio.
* se crea una nueva variable especificando el uso de más de un método de prevención.
* Se estandarizaron los nombres de todas las variables con el fin de tener una medida uniforme de todos los registros.

## Montaje Web

El Power Bi fue publicado en la web en el siguiente enlace:

https://app.powerbi.com/view?r=eyJrIjoiNDQ5MDU3ZmYtZGViZS00ZDUwLTkzMDAtNjM5MTVhOWQ5ZGY5IiwidCI6IjVmMjg4MWE3LTViYmYtNDgyNy05NDMyLWRlNDAyZGU0NjRjMCJ9&pageName=ReportSection



