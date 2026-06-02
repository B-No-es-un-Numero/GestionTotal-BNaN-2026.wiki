# Sprint 2 Retrospective - 01/06/2026 - Equipo completo

## Logros del equipo:
Durante el Sprint 2 se logró cumplir con los principales objetivos definidos para la iteración. Se completó la integración entre frontend y backend para todos los endpoints desarrollados, permitiendo el funcionamiento en tiempo real de la aplicación. Asimismo, se implementó correctamente el sistema de autenticación mediante JWT, incluyendo registro de usuarios, login y protección básica de recursos.

También se finalizaron los módulos de Empresas y Tareas, incorporando sus correspondientes vistas, formularios reactivos y validaciones básicas. Se consolidó además una estrategia de interfaz basada en modals para operaciones de alta, baja, modificación y visualización de detalles, mejorando la experiencia de usuario y manteniendo una navegación más fluida.

Por último, se actualizó la documentación técnica y funcional del proyecto, manteniendo alineados los artefactos con el estado actual del desarrollo.

## Dificultades y Aprendizajes:
El principal inconveniente técnico se presentó al finalizar el Sprint 1, durante el proceso de integración y despliegue. Un error humano en el último merge provocó que una rama de trabajo que no debía incorporarse llegara a las ramas compartidas del proyecto. Como consecuencia, se generaron conflictos y duplicación de archivos que afectaron el correcto funcionamiento del backend.

Una vez detectado el problema, se realizó un análisis de la situación y se aplicó un hotfix correctivo para restaurar el comportamiento esperado del sistema. Posteriormente se llevó a cabo una reunión interna para identificar las causas del incidente y establecer acuerdos de trabajo más estrictos respecto al proceso de revisión e integración de código, con especial énfasis en respeto de los criterios de aceptación y fechas de entrega, para evitar la demora del equipo todo.

Otra dificultad surgió durante la documentación y modelado del sistema. Se detectó una diferencia entre el modelo relacional diseñado para la entidad Usuario y la implementación real utilizada en Django REST Framework. El uso de la clase AbstractUser incorpora atributos adicionales que no forman parte de los requerimientos funcionales ni del modelo de negocio, generando discrepancias entre el diagrama relacional y la estructura física de la base de datos. Se corrigieron los modelos para mantenerse fieles a la lógica de negocio y la estructura esperada en el código.

## Oportunidades de mejora:
* Fortalecer la producción de código autónomo, cumpliendo con las condiciones pautadas de entrega (tanto criterios de aceptación, como criterios de legibilidad del código -no excederse en comments, llamar apropiadamente las funciones y clases-), como la gestión de tiempos (cumplir las deadlines acordadas). 
* Desarrollar en modo oportuno y no bloqueante las funcionalidades críticas y que requieran de mayor integración.
* Continuar evaluando la migración desde AbstractUser hacia AbstractBaseUser para reducir atributos innecesarios y lograr una implementación más alineada con los requerimientos del sistema.
* Avanzar durante el próximo sprint sobre las relaciones pendientes entre clientes, responsables, empresas y tareas.
* Analizar técnicamente la incorporación de notificaciones por correo electrónico, notificaciones push y un esquema ampliado de roles y permisos solicitado por el stakeholder.

## Compromisos:
El equipo acuerda enfocar la siguiente iteración en completar las funcionalidades pendientes asociadas a la gestión de clientes, consolidar las relaciones entre entidades principales y evaluar la viabilidad técnica de los nuevos requerimientos incorporados al Product Backlog. Asimismo, se buscará fortalecer los mecanismos de seguridad y control de acceso para acompañar la futura expansión del sistema de roles.
