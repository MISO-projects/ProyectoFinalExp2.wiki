## Priorización de escenarios de calidad
A partir de las historias de usuario consideradas para la construcción del prototipo, se hizo el filtrado de la lista de requisitos de calidad identificados previamente. 

Para la priorización de los escenarios de calidad se tuvieron en cuenta dos criterios:
1. Importancia para el cliente del cumplimiento del escenario 
2. Impacto sobre la arquitectura para el cumplimiento del escenario

Se estableció la siguiente escala de 1 a 5 para puntuar cada escenario según cada criterio
1. Crítico
2. Alto
3. Medio
4. Bajo
5. Muy bajo

Una vez establecida la puntuación de cada escenario, se sumaron los puntajes y se organizaron de forma descendente, priorizando la importancia para el cliente del escenario sobre el impacto sobre la arquitectura en los casos donde la suma de los puntajes fuera la misma. Con esto, se obtuvo la siguiente organización en orden de prioridad:


| Atributo de calidad | Código | Importancia Cliente | Impacto Arquitectura | Total |
| ------------------- | ------ | ------------------- | -------------------- | ----- |
| Escalabilidad       | ASR15  | 5                   | 5                    | 10    |
| Escalabilidad       | ASR37  | 5                   | 5                    | 10    |
| Latencia            | ASR02  | 5                   | 4                    | 9     |
| Latencia            | ASR03  | 5                   | 4                    | 9     |
| Latencia            | ASR04  | 4                   | 5                    | 9     |
| Latencia            | ASR11  | 4                   | 4                    | 8     |
| Latencia            | ASR05  | 4                   | 3                    | 7     |
| Latencia            | ASR13  | 4                   | 3                    | 7     |
| Seguridad           | ASR18  | 3                   | 4                    | 7     |
| Latencia            | ASR06  | 3                   | 4                    | 7     |
| Latencia            | ASR08  | 3                   | 4                    | 7     |
| Seguridad           | ASR16  | 4                   | 2                    | 6     |
| Seguridad           | ASR20  | 4                   | 2                    | 6     |
| Latencia            | ASR01  | 3                   | 2                    | 5     |
| Latencia            | ASR09  | 2                   | 3                    | 5     |

## Escenarios detallado
A continuación se muestra cada escenario completo en orden de prioridad

| Atributo de calidad | Código | Fuente                        | Estímulo                                                                                                                                                         | Artefacto                            | Ambiente         | Respuesta                                                               | Medida de la respuesta                                                                                                 |
| ------------------- | ------ | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ---------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Escalabilidad       | ASR15  | Cliente institucional         | Solicitud de creación de pedidos                                                                                                                                 | Componente de órdenes                | Operación normal | Creación efectiva de pedidos                                            | Aumento temporal de la capacidad de procesamiento de pedidos de 100 pedidos/minuto a 400 pedidos/minuto durante 1 hora |
| Escalabilidad       | ASR37  | Cliente institucional         | Solicitud de consulta de estado de pedido                                                                                                                        | Componente de órdenes                | Operación normal | Información de estado del pedido                                        | Aumento temporal de la capacidad de procesamiento de pedidos de 100 pedidos/minuto a 400 pedidos/minuto durante 1 hora |
| Latencia            | ASR02  | Analista de logística         | Consulta de productos del inventario desde la aplicación móvil o web                                                                                             | Componente de inventario             | Operación normal | Resultados de la consulta                                               | en menos de 2 segundos                                                                                                 |
| Latencia            | ASR03  | Operario de bodega            | Localización de un producto en bodega                                                                                                                            | Componente de inventario             | Operación normal | Resultados de la búsqueda con información sobre su condición            | en menos de 1 segundo                                                                                                  |
| Latencia            | ASR04  | Analista de logística         | Solicitud de rutas logísticas para hasta 20 camiones                                                                                                             | Componente de planificación de rutas | Operación normal | Generación de rutas                                                     | en menos de 5 segundos                                                                                                 |
| Latencia            | ASR11  | Intruso                       | Realización de acciones sospechosas en el sistema (accesos desde ubicaciones no permitidas, duplicación de pedidos, acceso a productos restringidos sin permiso) | Componente de inventarios            | Operación normal | Generar alertas automáticas sobre las acciones sospechosas              | En menos de 2 segundos                                                                                                 |
| Latencia            | ASR05  | Cliente institucional         | Consulta de estado de un pedido                                                                                                                                  | Componente de seguimiento logístico  | Operación normal | Resultado de consulta de pedido                                         | En menos de 1 segundo                                                                                                  |
| Latencia            | ASR13  | Cliente institucional         | Registro y carga inicial de datos en el módulo de clientes institucionales                                                                                       | Componente de Autenticación          | Operación normal | Creación del registro y carga de datos                                  | En menos de 1 segundo                                                                                                  |
| Seguridad           | ASR18  | Analista de logística         | Realización de acciones acciones de alteración o falseamiento de inventario                                                                                      | Componente de inventario             | Operación normal | Generar alertas automáticas sobre las acciones sospechosas              | El 100% de las veces                                                                                                   |
| Latencia            | ASR06  | Analista de logística         | Solicitud de generación de rutas óptimas para los vehículos de entrega                                                                                           | Componente de planificación de rutas | Operación normal | Generación de rutas óptimas                                             | En menos de 3 segundos                                                                                                 |
| Latencia            | ASR08  | Analista de logística         | Solicitud de solución óptima de cumplimiento de una orden de compra                                                                                              | Componente de planificación de rutas | Operación normal | Entrega de la solución                                                  | En menos de 2 segundos                                                                                                 |
| Seguridad           | ASR16  | Usuario                       | Solicitud de ingreso a los módulos de la plataforma                                                                                                              | Componente de Autenticación          | Operación normal | Limitar los permisos del usuario a las funciones necesarias para su rol | El 100% de las veces                                                                                                   |
| Seguridad           | ASR20  | Clientes institucionales      | Creación de pedidos                                                                                                                                              | Componente de órdenes                | Operación normal | Permitir la creación solo a clientes autorizados                        | El 100% de las veces                                                                                                   |
| Latencia            | ASR01  | Usuario Cliente institucional | Un cliente nuevo realiza el registro en la aplicación                                                                                                            | Componente de Autenticación          | Operación normal | Registro y activación del cliente                                       | en menos de 1 minuto                                                                                                   |
| Latencia            | ASR09  | Directora de compras          | Carga de información de catálogos externos                                                                                                                       | Componente de Productos              | Operación normal | Carga exitosa de la información                                         | En menos de 3 segundos                                                                                                 |


## Arbol de utilidad

El siguiente árbol de utilidad permite observar la categorización de los atributos de calidad priorizados

![Arbol de utilidad](https://github.com/user-attachments/assets/18fff62b-9599-45c9-a802-e591bf680c66)

