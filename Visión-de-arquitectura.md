# Visión de arquitectura
## Problema de negocio a resolver
El problema central de MediSupply es la falta de una plataforma tecnológica integrada que unifique sus procesos de compras, inventarios, ventas y logística a través de sus operaciones en cuatro países. Esta fragmentación genera ineficiencias significativas que se manifiestan en áreas críticas como:
- **Pérdidas Financieras:** La compañía sufre pérdidas anuales superiores a $1 millón de dólares anuales, compuestas por aproximadamente $650,000 USD por vencimiento de productos, más de $400,000 USD por fallas en la cadena de frío debido a productos vencidos y una gestión de compras descoordinada que lleva a sobreabastecimiento o desabastecimiento de productos.

- **Ineficiencia Operativa:** La falta de visibilidad del inventario en tiempo real y la planificación de rutas ineficiente causan sobrecostos y errores en la entrega. A nivel comercial, solo el 35% de los vendedores tiene acceso a datos de inventario actualizados, lo que resulta en promesas de venta incumplidas y un 25% de pedidos reprogramados. Adicional, el 8% de entregas deben repetirse a causa de errores en la planeación, documentación incompleta o indisponibilidad del cliente(falta de visibilidad en tiempo real).

- **Experiencia del Cliente Deficiente:** La falta de herramientas de autogestión y la poca confiabilidad en las fechas de entrega afectan la confianza y satisfacción de los clientes institucionales, limitando el crecimiento y la lealtad.

## Objetivos de stakeholders

| Stakeholder | Objetivo |
| --- | --- |
| Dirección General e Inversionistas | Validar la viabilidad de la solución para asegurar una ronda de inversión de riesgo.<br>Crear las bases para alcanzar un crecimiento de ingresos del 10% anual.|
| Directora de Compras | Reducir las pérdidas por vencimiento (meta de -60%) mediante una mejor visibilidad del inventario y la demanda.<br>Centralizar la gestión de proveedores y productos para optimizar las negociaciones y evitar compras duplicadas.|
| Director de Logística | Disminuir las pérdidas por fallas en la cadena de frío.<br>Optimizar las rutas de entrega para reducir costos y mejorar los tiempos de entrega a menos de 24 horas para clientes críticos.<br>Tener visibilidad completa y en tiempo real de la ubicación de la flota y el estado del inventario en las bodegas.|
| Gerente Comercial y Vendedores | Aumentar la eficiencia y confianza del equipo de ventas dándoles acceso a información de inventario en tiempo real.<br>Sistematizar la información capturada en campo para mejorar la toma de decisiones y las recomendaciones de productos.<br>Incrementar el número de pedidos mensuales en un 12% anual.|
| Cliente Institucional | Tener autonomía para gestionar sus propios pedidos a través de una aplicación móvil.<br>Obtener total transparencia sobre el estado de sus pedidos y la trazabilidad de las entregas en tiempo real.<br>Reducir el tiempo de registro como nuevo cliente a menos de 1 minuto |

## Riesgos
| Riesgo | Restricción |
| --- | --- |
|Riesgo de Alcance| Dado el cronograma fijo de 16 semanas, cualquier adición, cambio o mala planeación en las funcionalidades del prototipo podría causar retrasos que impidan llegar a la fecha de presentación.|
|Riesgo de Adopción| Existe la posibilidad de que los usuarios finales (vendedores o clientes) muestren resistencia al cambio o encuentren las nuevas aplicaciones poco intuitivas lo que limitaría la validación del concepto.|
|Riesgo de Rendimiento| Si el prototipo no cumple con los estrictos requisitos de latencia (ej. consultas en menos de 2 segundos ), la experiencia de usuario será deficiente y la solución podría ser percibida como inviable.|
|Riesgo de Seguridad| El manejo de información sensible de productos y clientes expone al proyecto a posibles vulnerabilidades si no se implementan controles de seguridad robustos desde el inicio.|

## Restricciones:
### [Restricciones de negocio.](https://medisupply-miso.atlassian.net/jira/software/projects/MEDSUP/boards/1/backlog?epics=visible&issueParent=10176&selectedIssue=MEDSUP-101)
### [Restricciones de tecnología.](https://github.com/MISO-projects/ProyectoFinal/wiki/Hoja-de-trabajo#restricciones-de-tecnolog%C3%ADa)

## Decisiones de tecnología.
- Se utilizará Google Cloud Platform (GCP) para el despliegue y la operación de toda la infraestructura.
- El lenguaje de programación seleccionado para la implementación de todos los microservicios será python
- Se empleará postgreSQL como el sistema de gestión de bases de datos para la persistencia de datos de los servicios.
- Todos los servicios del backend se implementarán como contenedores Docker, orquestados a través de Google Kubernetes Engine (GKE) para garantizar la escalabilidad y alta disponibilidad requeridas.
- El proceso de integración y despliegue continuo (CI/CD) se automatizará utilizando Cloud Build para la construcción de los contenedores.
- Se desarrollará como una Single-Page Application (SPA) utilizando el framework Angular
- Se desarrollará utilizando el framework multiplataforma Kotlin para dar soporte a dispositivos Android de manera eficiente.

## Esfuerzo estimado para construir la aplicación 
### Fase I - Diseño de arquitectura:
**Actividades:** Esto cubre las primeras 8 semanas del proyecto, donde el equipo se enfoca en definir la arquitectura, seleccionar tecnologías, crear los modelos de componentes y despliegue, y dejar todo listo para una construcción eficiente.
<br>**Duración:** 8 semanas
<br>**Equipo:** 4 arquitectos.
<br>**Disponibilidad:** 8 horas productivas por semana. 

`4 arquitectos x 8 semanas(8 horas productivas/semana) = 32 semanas/persona ≈ 256 horas productivas/persona`

### Fase II - Desarrollo:
**Duración:** 8 semanas
**Equipo:** 4 desarrolladores.
**Disponibilidad:** 8 horas productivas por semana. 

`4 desarrolladores x 8 semanas(8 horas productivas/semana) = 32 semanas/persona ≈ 256 horas productivas/persona`

## Diagrama de contexto
[Diagrama](https://github.com/MISO-projects/ProyectoFinal/blob/main/docs/context_diagram.md)

<img width="922" height="563" alt="image" src="https://github.com/user-attachments/assets/381a0b36-70be-416f-97c1-f971e73c574e" />

## Diagrama de dominio 
[Diagrama](https://github.com/MISO-projects/ProyectoFinal/blob/main/docs/domain_diagram.md)

<img width="995" height="713" alt="image" src="https://github.com/user-attachments/assets/1c439276-c7a9-4c75-8ee0-d0e7c9c62178" />


## Diagrama de componentes
[Diagrama](https://uniandes-my.sharepoint.com/:i:/g/personal/af_villamizarr1_uniandes_edu_co/EQrlw2ckuHlBjF0dKAlpTkEBjYnkmbke323JiGwGzRnKkw?e=0qaI1v)
<img width="2054" height="953" alt="image" src="https://github.com/user-attachments/assets/bfc238d1-bf92-4dc7-87b7-4ec6ed9cfda5" />

## Diagrama de despliegue
[Diagrama](https://uniandes-my.sharepoint.com/:i:/g/personal/af_villamizarr1_uniandes_edu_co/Ef6p59RhL75Bhrba_HIM7IgBgDcO_fWHX7APIqf4odAg1A?e=QqPfmH)
<img width="1171" height="1016" alt="image" src="https://github.com/user-attachments/assets/4948bc5c-4f5d-4b6f-913c-febf4cf613e9" />

