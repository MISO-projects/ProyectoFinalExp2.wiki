**Nota:** [Enlace a Draw.io](https://drive.google.com/file/d/1N0isQioIxRi-Meci0b-pbMaKNSLyXgIW/view?usp=sharing) para ver diagramas en mayor detalle

# Vista Funcional
![ProyectoI-DiagramasDetallados-Componentes drawio](https://github.com/user-attachments/assets/e4304dd2-43b1-4e99-bb75-361d116e0b74)

### Sub-sistemas
![ProyectoI-DiagramasDetallados-Subsystem Ordenes drawio](https://github.com/user-attachments/assets/78e56d3b-90d1-4bcd-bf0a-bbaf04b6fa42)



![ProyectoI-DiagramasDetallados-Subsystem Inventario drawio](https://github.com/user-attachments/assets/7d5968e0-2c82-43e5-b1fe-1392831a7333)
![ProyectoI-DiagramasDetallados-Subsystem Logística drawio](https://github.com/user-attachments/assets/7fabaa42-e7a7-4ed7-b6e6-ea115fd19e59)

### Módulos Front
![ProyectoI-DiagramasDetallados-Módulos Front drawio](https://github.com/user-attachments/assets/1d05b9fa-5bd7-4901-b3bb-6265846da3a2)

| Tácticas y patrones aplicados                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | ASRs Relacionados   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Se aplica la táctica de **múltiples copias de procesamiento**, buscando favorecer las escalabilidad y a su vez la latencia. Cada componente puede escalar de forma independiente para atender incrementos en la demanda sin afectar el tiempo de procesamiento. Para el componente de órdenes se propone la utilización del patrón CQRS, de forma que sea posible mantener instancias independientes para la creación y consulta de órdenes donde cada una puede escalar también de forma independiente. | ASR15, ASR37, ASR05 |
| Se establecen también **múltiples copias de datos**, buscamos que especialmente mediante el uso de caché se pueda favorecer la latencia.                                                                                                                                                                                                                                                                                                                                                                 | ASR02, ASR03, ASR04, ASR05 |
| Se aplican las **tácticas de seguridad para resistir a los ataques**, especialmente mediante el uso de autenticación y autorización. De esta forma, solo usuarios identificados puede acceder a la plataforma y las acciones que pueden realizar estarán atadas a su rol correspondiente                                                                                                                                                                                                                 | ASR16, ASR20        |
| Se aplica la **táctica de seguridad para detección de ataques** de verificación de integridad de los mensajes. Eso se aplicaría a los registros de inventario. Se introduce un componente de monitoreo y alertas para este propósito                                                                                                                                                                                                                                                                     | ASR11, ASR18        |


# Vista de Despliegue 
![ProyectoI-DiagramasDetallados-Despliegue drawio](https://github.com/user-attachments/assets/2d380ddc-2827-4665-8632-f718ee253019)
![ProyectoI-DiagramasDetallados-Subsystem Ordenes2 drawio](https://github.com/user-attachments/assets/dbd467a0-3e61-4a90-9be1-d2adef095f04)

## Decisiones de Arquitectura
La arquitectura de despliegue propuesta para el proyecto está diseñada para implementar los requisitos no funcionales del proyecto. Cada decisión sobre la infraestructura en **Google Cloud Platform (GCP)** es una respuesta directa a los ASRs priorizados de escalabilidad, latencia y seguridad.

* **Uso de Kubernetes para orquestación de contenedores (GKE) con Autoescalado (HPA)**: La decisión de desplegar los microservicios en un clúster regional de GKE con Horizontal Pod Autoscaler es la táctica principal para atacar la Escalabilidad. En particular, cumple con los ASR15 y ASR37, que requieren manejar el pico de 100 a 400 pedidos por minuto. El HPA permitirá que servicios críticos como Órdenes e Inventario incrementen automáticamente sus réplicas (pods) cuando la carga lo demande. Sin esta táctica, el sistema colapsaría bajo ese nivel de concurrencia.

* **Implementación de una Capa de Caché Distribuida (Redis)**: El uso de Redis (Memorystore) como caché en memoria es la respuesta directa a los ASR de Latencia. Específicamente, permite cumplir con ASR02 (consulta de inventario en <2s) y ASR03 (localización de producto en <1s). Al colocar la caché frente al servicio de Inventario, las consultas más frecuentes se resuelven en milisegundos, evitando el acceso costoso a la base de datos principal y garantizando tiempos de respuesta consistentes incluso bajo alta demanda.

* **Separación de Bases de Datos con CQRS en Órdenes (Réplicas de Lectura)**: El subsistema de Órdenes implementará el patrón CQRS con réplicas de lectura dedicadas. Esta decisión de despliegue es clave para atacar simultáneamente la Escalabilidad y la Latencia (ASR15 y ASR37). Al separar las operaciones de lectura y escritura, el alto volumen de consultas de estado de pedidos no interfiere con la creación de nuevos pedidos, lo que permite que ambas operaciones escalen de manera independiente sin degradación de rendimiento

* **Uso de Servicios Gestionados para Datos y Mensajería (Cloud SQL, Pub/Sub)**: La adopción de servicios gestionados de GCP responde directamente a la necesidad de Disponibilidad (≥99.95%) y mantenibilidad del sistema. Cloud SQL, configurado en modo de Alta Disponibilidad, asegura replicación, failover y respaldos automáticos, reforzando la resiliencia de la capa de persistencia. Por su parte, Cloud Pub/Sub funciona como bus de eventos y buffer ante picos de tráfico, soportando la Escalabilidad (ASR15) y habilitando capacidades de monitoreo y generación de alertas automáticas para cumplir con ASRs de Seguridad como ASR11 y ASR18

* **Diseño de Red Seguro con Subredes Aisladas**: La arquitectura de red, con una Subred Pública para el GKE Ingress/Cloud Load Balancer y una Subred Privada para el clúster de GKE y los servicios de datos, es una táctica fundamental de Seguridad. Este diseño aísla la lógica de negocio y las bases de datos del acceso directo a internet. Todo el tráfico es forzado a pasar a través del balanceador de carga y el Ingress, que actúa como el único punto de control de entrada, ayudando a cumplir con ASRs como ASR16 (limitar permisos de acceso) y ASR20 (restringir la creación de pedidos a clientes autorizados).

# Vista de Información
![ProyectoI-DiagramasDetallados-Información drawio](https://github.com/user-attachments/assets/47387141-4c5c-46eb-978d-278fa1f32723)

## Tácticas de Arquitectura Utilizadas
* Se realizó un desacoplamiento de datos en el modelo de información, se muestra descompuesto en entidades con límites claros y cohesivos (Pedido, Inventario, Producto) permitiendo que cada microservicio sea dueño de sus propios datos favoreciendo la escalabilidad y mantenibilidad.
* La Estructura está optimizada para consultas, el modelo define atributos específicos en las entidades que son candidatos directos para la creación de índices en la base de datos (ubicaciónEnBodega en LoteDeInventario) favoreciendo la latencia. 
* Se utiliza un modelo de herencia de entidades con la clase base Usuario para centralizar los atributos comunes de autenticación y rol para todos los actores que inician sesión, favoreciendo la seguridad y mantenibilidad.
* El modelo incluye atributos específicos en entidades críticas (usuarioModificacion en LoteDeInventario), información que contribuye para la habilitación de auditoria y así crear un rastro de las operaciones favoreciendo la seguridad.


## Razonamiento sobre las Decisiones de Arquitectura
Las principales decisiones en el diseño del modelo de información teniendo en cuenta los ASRs priorizados para el proyecto son
* Separar el Dominio en Entidades Cohesivas (Desacoplamiento de Datos), esta decisión es fundamental para cumplir con la Escalabilidad (ASR15). 
* Al separar conceptualmente los datos de Pedido de los de Inventario y Producto permite que sus respectivos microservicios y bases de datos escalen de forma independiente. Esto es crucial para poder manejar el pico de 400 pedidos por minuto sin que la base de datos se convierta en un cuello de botella monolítico.
* Estructurar las Entidades para Búsquedas Rápidas, para cumplir con los ASRs de Latencia, el modelo fue diseñado pensando en la optimización de consultas. Por ejemplo, para satisfacer el ASR03 (localizar un producto en bodega en < 1s), la entidad LoteDeInventario incluye el atributo ubicaciónEnBodega, que será un campo indexado en la base de datos para garantizar búsquedas casi instantáneas.
* Utilizar un Modelo de Herencia para los Usuarios. El uso de una entidad Usuario abstracta de la cual heredan Vendedor, ContactoCliente y GestorInventario ataca directamente al ASR16 (Limitar permisos del usuario a su rol), ya que permite que el servicio de autenticación gestione la autorización basándose en un atributo rol común a todos los actores del sistema, simplificando la aplicación de políticas de seguridad.
* La inclusión de campos de auditoría en LoteDeInventario es la base para poder detectar las anomalías y generar las alertas que exige el ASR18.

# Vista de Concurrencia
![ProyectoI-DiagramasDetallados-Concurrencia drawio](https://github.com/user-attachments/assets/322cb850-9fc8-40ad-adbc-13c5ff83546c)

Esta vista de concurrencia ilustra la estructura de ejecución de la plataforma, mostrando cómo el sistema se descompone en procesos independientes que operan en paralelo para manejar múltiples solicitudes de usuario simultáneamente. El diagrama se enfoca en las decisiones de arquitectura tomadas para garantizar la escalabilidad y el rendimiento del sistema bajo alta carga.

Este diagrama simplifica la vista al no mostrar todos los microservicios, enfocándose en los más relevantes para los escenarios de concurrencia y escalabilidad (Ordenes e inventario).

La caja "Base de datos" representa conceptualmente la capa de persistencia en la arquitectura real, cada servicio tiene su propia base de datos, como se detalla en el diagrama de despliegue.

**Escalado Horizontal (Replicación de Procesos)**: La táctica principal que se evidencia es el escalado horizontal. Como se observa, los servicios más críticos, órdenes e inventario, no son un único proceso, sino un "pool" de múltiples procesos idénticos que pueden ejecutar solicitudes en paralelo.Esta decisión es la respuesta directa a los ASRs de Escalabilidad (ASR15, ASR37). Permite que un balanceador de carga (representado por la entrada HTTPS) distribuya las ~400 solicitudes de pedidos por minuto entre las diferentes réplicas, evitando cuellos de botella y asegurando que la creación y consulta de pedidos sea efectiva durante picos de demanda.

**Comunicación Asíncrona (Bus de Eventos)**: El diagrama muestra explícitamente el uso de un bus de eventos como mecanismo de comunicación desacoplado tal como se muestra en los diversos diagramas. Un proceso (como órdenes) puede publicar un evento sin esperar a que otros procesos (como inventario) lo consuman. Táctica que soporta la Escalabilidad (ASR15) al mejorar la capacidad de respuesta del servicio de ordenes, ya que puede delegar tareas secundarias al bus y liberarse para procesar la siguiente solicitud. 

**Comunicación Síncrona (RPC)**: Las flechas etiquetadas como RPC representan llamadas directas entre procesos que requieren una respuesta inmediata para continuar. Esta necesaria esta comunicación para garantizar la consistencia de los datos en tiempo real, lo cual es un prerrequisito para cumplir con los ASRs de Latencia. Por ejemplo, la consulta de stock que realiza Órdenes a Inventario debe ser síncrona para asegurar que un producto esté disponible antes de confirmar la venta (ASR02, ASR03).