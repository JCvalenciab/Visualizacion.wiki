### Limpieza de Datos,

La limpieza de los datos se realizo de manera manual con ayuda de Excel, posteriormente los datos fueron modelados en Power Bi.


### Variables en base de datos original.

| Variable                                 | Tipo     |
| ---------------------------------------- | -------- |
| Timestamp                                | Fecha    |
| How old are you?                         | TEXTO    |
| Industry                                 | TEXTO    |
| Job title                                | TEXTO    |
| Additional context on job title          | TEXTO    |
| Annual salary                            | NUMERICA |
| Other monetary comp                      | NUMERICA |
| Currency                                 | TEXTO    |
| Currency - other                         | TEXTO    |
| Additional context on income             | TEXTO    |
| Country                                  | TEXTO    |
| State                                    | TEXTO    |
| City                                     | TEXTO    |
| Overall years of professional experience | TEXTO    |
| Years of experience in field             | TEXTO    |
| Highest level of education completed     | TEXTO    |
| Gender                                   | TEXTO    |
| Race                                     | TEXTO    |

### Variables luego de modeladas.

las variables luego de modeladas mantuvieron su formato en inglés y adicionaron dos variables nuevas que incluían la conversión a pesos de las distintas monedas.

| Variable                                 | Tipo     | Definicion                                     |
| ---------------------------------------- | -------- | ---------------------------------------------- |
| Timestamp                                | Fecha    | marca de tiempo                                |
| How old are you?                         | TEXTO    | ¿Cuántos años tienes?                          |
| Industry                                 | TEXTO    | Industria                                      |
| Job title                                | TEXTO    | Título profesional                             |
| Additional context on job title          | TEXTO    | Contexto adicional sobre el título del trabajo |
| Annual salary                            | NUMERICA | Salario anual                                  |
| Other monetary comp                      | NUMERICA | Otra compensación monetaria                    |
| Currency                                 | TEXTO    | Divisa                                         |
| Currency - other                         | TEXTO    | Moneda - otra                                  |
| Additional context on income             | TEXTO    | Contexto adicional sobre los ingresos          |
| Country                                  | TEXTO    | País                                           |
| State                                    | TEXTO    | Expresar                                       |
| City                                     | TEXTO    | Ciudad                                         |
| Overall years of professional experience | TEXTO    | Años totales de experiencia profesional        |
| Years of experience in field             | TEXTO    | Años de experiencia en el campo                |
| Highest level of education completed     | TEXTO    | Mayor Nivel de Educación Completado            |
| Gender                                   | TEXTO    | Género                                         |
| Race                                     | TEXTO    | Raza                                           |
| salario\_anual                           | NUMERICA | Salario Anual en pesos                         |
| compensaciones                           | NUMERICA | Compensados en pesos                           |
| Total                                    | NUMERICA | Total ( salario anual + compensados) en pesos  |

### Describir paso a paso lo que una persona debería hacer para actualizar los datos y aplicar el modelado que han diseñado

Tras limpiar nuevamente la base de datos, bastaría con guardar el archivo Excel en la misma ruta y posteriormente actualizar el archivo de Power Bi, con esta simple acción el Dashboard se actualizará solo, también es posible programar el Power Bi para que realice una actualización automática a una hora determinada, con esto bastaría que los datos actualizados estuvieran listos en la ruta antes de la hora en mención.

### 

Imagenes del Power Bi:

![image](https://user-images.githubusercontent.com/89995160/153808910-aaacaa80-34ef-4e9e-894d-b3ed986373aa.png)

Es posible descargar y explorar el Power Bi del siguiente link: https://github.com/JCvalenciab/Visualizacion/blob/main/Tarea%202.pbix?raw=true




