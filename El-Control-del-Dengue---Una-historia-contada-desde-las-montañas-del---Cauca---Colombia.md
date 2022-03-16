### Preparación de los Datos: 

los datos fueron obtenidos mediante encuesta simple aleatoria en el municipio de Patía ubicado en el departamento del Cauca, esta información hace parte de una investigación científica realizada por un integrante del equipo.


### Descripción general de las variables.

| Variable Original                                 | Nombre de la variable usada en el Modelado | Tipo de Variable |
| ------------------------------------------------- | ------------------------------------------ | ---------------- |
| ¿Alguna vez un médico le ha diagnosticado Dengue? | Tuvo\_Dengue                               | Texto            |
| Numero de Vivienda                                | Num\_Vivienda                              | Numerica         |
| Barrio                                            | Barrio                                     | Texto            |
| ¿Qué hace para evitar que los Zancudos lo piquen? | Metodo\_Prevención                         | Texto            |
| Latitud (Diligenciada por el encuestador) | Latitud                                    | Coordenada        |
| Longitud (Diligenciada por el encuestador) | Longitud                                   | Coordenada        |

## Modelado

Los datos fueron digitados manual y posteriormente mediante el lenguaje de programación Python se procedió a limpiarlos mediante la estandarización de las respuestas, la eliminación de datos atípicos y espacios en blanco, por último, realizamos una unión de bases de datos de los distintos encuestadores. para esto usamos la librería de Pandas y Numpy.

Posteriormente se encontró el valor nominal de viviendas ya que en la fuente original los datos se encontraban especificados por porcentaje para cada una de las manzanas de la cabecera municipal (El Bordo) del municipio de Patía ubicado en el departamento del Cauca.

Una vez hallados los datos nominales se procedió a:
* Encontrar la proporción de métodos de prevención usados para todo el municipio.
* se crea una nueva variable especificando el uso de más de un método de prevención.
* Se estandarizaron los nombres de todas las variables con el fin de tener una medida uniforme de todos los registros.

Si se desea replicar o leer el código usado en la limpieza de datos puede descargar el código aquí [haga clic aquí](https://github.com/JCvalenciab/Visualizacion/blob/main/Caso_dengue.py) en donde se detalla con comentarios el paso a paso para su replica


Una vez limpios los datos se procedió a modelar mediante la aplicación Power Bi en donde con ayuda de Power Query creamos relaciones entre las distintas bases de datos, posteriormente bajo el líder de visualización y modelado se determinaron las gráficas que mejor representaban los datos (Grafico de barras, gráficos de pastel y gráficos de línea), adicionalmente se crearon imágenes a lápiz para ilustrar mejor el aspecto del mosquito y los tipos de métodos de prevención evitando así usar imágenes sin derecho de autor.

Se adjuntan las ilustraciones creadas por un miembro del equipo para este proyecto:
![](https://user-images.githubusercontent.com/89995160/158499485-232c526a-648d-4701-bbee-3be6a1851e4b.png)



En esta ilustración es posible detallar de manera precisa el sancudo trasmisor del Dengue Aedes aegypti.

Adicionalmente se crearon ilustraciones sobre los métodos de prevención:

![](https://user-images.githubusercontent.com/89995160/158499814-3428a7b6-dfd9-44ba-8955-27db626295d0.png)

Finalmente, el Power Bi fue publicado en la web en el siguiente enlace:

https://app.powerbi.com/view?r=eyJrIjoiNDNmZWYwNDEtNjlmYy00ZTYzLTg4MjItOWQxMzE2MGEwZGFiIiwidCI6IjVmMjg4MWE3LTViYmYtNDgyNy05NDMyLWRlNDAyZGU0NjRjMCJ9
