# Vista funcional
![vista funcional 2 drawio](https://github.com/user-attachments/assets/562fc8d5-bd48-4677-ab43-2235bdafeb4d)

![funcional ordenes drawio](https://github.com/user-attachments/assets/65cf1750-2b8a-40c4-8c6c-202da82d4993)


| Tácticas y patrones aplicados                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | ASRs Relacionados   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Se aplica la táctica de múltiples copias de procesamiento, buscando favorecer las escalabilidad y a su vez la latencia. Cada componente puede escalar de forma independiente para atender incrementos en la demanda sin afectar el tiempo de procesamiento. Para el componente de órdenes se propone la utilización del patrón CQRS, de forma que sea posible mantener instancias independientes para la creación y consulta de órdenes donde cada una puede escalar también de forma independiente. | ASR15, ASR37, ASR05 |
| Se establecen también múltiples copias de datos, buscamos que especialmente mediante el uso de caché se pueda favorecer la latencia.                                                                                                                                                                                                                                                                                                                                                                 | ASR02, ASR03, ASR05 |
| Se aplican las tácticas de seguridad para resistir a los ataques, especialmente mediante el uso de autenticación y autorización. De esta forma, solo usuarios identificados puede acceder a la plataforma y las acciones que pueden realizar estarán atadas a su rol correspondiente                                                                                                                                                                                                                 | ASR16, ASR20        |
| Se aplica la táctica de seguridad para detección de ataques de verificación de integridad de los mensajes. Eso se aplicaría a los registros de inventario. Se introduce un componente de monitoreo y alertas para este propósito                                                                                                                                                                                                                                                                     | ASR11, ASR18        |


# Vista de despliegue 
![despliegue drawio](https://github.com/user-attachments/assets/4a15cdc1-f977-4481-8790-972a03f2bf7b)
![despliegue-ordenes drawio](https://github.com/user-attachments/assets/791bdcbd-5a21-44e0-975b-795902f9c389)

## Decisiones de Arquitectura
* Usar Kubernetes (GKE) con Autoescalado (HPA) como respuesta directa a la Escalabilidad (ASR15 y ASR37). El Horizontal Pod Autoscaler (HPA) es el mecanismo que permitirá que el subsistema de Órdenes aumente sus réplicas (pods) para manejar el pico de 100 a 400 pedidos por minuto. Sin esta táctica, el sistema colapsaría bajo esa carga.

* Implementar una Caché (Redis), implementado como táctica principal para atacar la Latencia. Es la solución directa para cumplir con ASR02 (consulta de inventario en < 2s) y ASR03 (localización de producto en < 1s). Al colocar una caché frente al servicio de Inventario, las consultas frecuentes se resuelven en milisegundos evitando el costo de ir a la base de datos principal.

* Separar las Bases de Datos para CQRS en Órdenes (Réplicas de Lectura), esta decisión de despliegue soporta el patrón CQRS y ataca tanto la Escalabilidad como la Latencia de los ASR ASR15 y ASR37. Al tener una base de datos de lectura separada, el alto volumen de consultas de estado de pedidos no interfiere ni ralentiza el alto volumen de creación de nuevos pedidos, permitiendo que ambas operaciones escalen de forma independiente.

* Usar Servicios Gestionados (Cloud SQL, Pub/Sub), esta es una decisión fundamental que soporta la Disponibilidad (≥99.95%) requerida por el proyecto.

# Vista de información
![información drawio](https://github.com/user-attachments/assets/e5946d5b-94e7-431c-b012-5a775bc2f010)

## Tácticas de Arquitectura Utilizadas

* Se realizó un desacoplamiento de datos en el modelo de información, se muestra descompuesto en entidades con límites claros y cohesivos (Pedido, Inventario, Producto) permitiendo que cada microservicio sea dueño de sus propios datos favoreciendo la escalabilidad y mantenibilidad
* La Estructura está optimizada para consultas, el modelo define atributos específicos en las entidades que son candidatos directos para la creación de índices en la base de datos (ubicaciónEnBodega en LoteDeInventario) favoreciendo la latencia. 
* Se utiliza un modelo de herencia de entidades con la clase base Usuario para centralizar los atributos comunes de autenticación y rol para todos los actores que inician sesión, favoreciendo la seguridad y mantenibilidad
* El modelo incluye atributos específicos en entidades críticas (usuarioModificacion en LoteDeInventario), información que contribuye para la habilitación de auditoria y así crear un rastro de las operaciones favoreciendo la seguridad


## Razonamiento sobre las Decisiones de Arquitectura
Las principales decisiones en el diseño del modelo de información teniendo en cuenta los ASRs priorizados para el proyecto son
* Separar el Dominio en Entidades Cohesivas (Desacoplamiento de Datos), esta decisión es fundamental para cumplir con la Escalabilidad (ASR15). 
* Al separar conceptualmente los datos de Pedidode los de Inventario y Producto permite que sus respectivos microservicios y bases de datos escalen de forma independiente. Esto es crucial para poder manejar el pico de 400 pedidos por minuto sin que la base de datos se convierta en un cuello de botella monolítico.
* Estructurar las Entidades para Búsquedas Rápidas, para cumplir con los ASRs de Latencia, el modelo fue diseñado pensando en la optimización de consultas. Por ejemplo, para satisfacer el ASR03 (localizar un producto en bodega en < 1s), la entidad LoteDeInventario incluye el atributo ubicaciónEnBodega, que será un campo indexado en la base de datos para garantizar búsquedas casi instantáneas.
* Utilizar un Modelo de Herencia para los Usuarios. El uso de una entidad Usuario abstracta de la cual heredan Vendedor, ContactoCliente y GestorInventario ataca directamente al ASR16 (Limitar permisos del usuario a su rol), ya que permite que el servicio de autenticación gestione la autorización basándose en un atributo rol común a todos los actores del sistema, simplificando la aplicación de políticas de seguridad.
* La inclusión de campos de auditoría en LoteDeInventario es la base para poder detectar las anomalías y generar las alertas que exige el ASR18.