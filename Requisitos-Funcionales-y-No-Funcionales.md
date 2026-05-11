# REQUISITOS FUNCIONALES
## Login y manejo de usuarios
* RF01. El sistema debe permitir el registro de nuevos usuarios mediante formulario de alta.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: El usuario queda registrado si los datos son válidos y únicos.
* RF02. El sistema debe validar obligatoriedad, formato y unicidad de datos de usuario durante el registro.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: El sistema informa errores y bloquea registros inválidos.
* RF03. El sistema debe permitir el inicio de sesión mediante credenciales válidas.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: El acceso se concede únicamente con credenciales correctas.
* RF04. El sistema debe impedir el acceso de usuarios deshabilitados.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Usuarios deshabilitados no pueden autenticarse.
* RF05. El sistema debe mantener sesiones autenticadas para acceder a funcionalidades restringidas.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: El usuario autenticado puede acceder a recursos protegidos.
* RF06. El sistema debe permitir que un usuario edite su información personal.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: Los cambios válidos se almacenan correctamente.
* RF07. El sistema debe validar datos ingresados durante la edición de usuario.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: No se permiten datos inválidos o duplicados.
* RF08. El sistema debe permitir que administradores modifiquen roles de usuarios.
Prioridad: Must.
Actor: Administrador.
Criterio de aceptación: El rol seleccionado se actualiza correctamente.
* RF09. El sistema debe restringir la modificación de roles únicamente a administradores.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Usuarios sin permisos no acceden a dicha operación.
* RF10. El sistema debe permitir la deshabilitación lógica de usuarios.
Prioridad: Must.
Actor: Administrador.
Criterio de aceptación: El usuario queda marcado como deshabilitado.
* RF11. El sistema debe impedir el acceso de usuarios eliminados lógicamente.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Usuarios deshabilitados no pueden iniciar sesión.
* RF12. El sistema debe permitir a administradores visualizar el listado completo de usuarios.
Prioridad: Should.
Actor: Administrador.
Criterio de aceptación: Se muestran correctamente los usuarios registrados.
* RF13. El sistema debe soportar paginación en listados extensos de usuarios.
Prioridad: Should.
Actor: Sistema.
Criterio de aceptación: La navegación entre páginas funciona correctamente.
* RF14. El sistema debe permitir visualizar el detalle de un usuario específico.
Prioridad: Should.
Actor: Administrador.
Criterio de aceptación: El sistema muestra información detallada del usuario solicitado.
* RF15. El sistema debe informar cuando un usuario solicitado no exista.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Se devuelve mensaje de recurso inexistente.

## Manejo de Clientes.
* RF16. El sistema debe permitir crear clientes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: El cliente se registra correctamente con datos válidos.
* RF17. El sistema debe validar datos obligatorios y formatos durante la creación de clientes.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: No se registran clientes con datos inválidos.
* RF18. El sistema debe permitir editar información de clientes existentes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: Los cambios válidos quedan persistidos.
* RF19. El sistema debe permitir eliminar lógicamente clientes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: El cliente queda deshabilitado y no disponible.
* RF20. El sistema debe preservar integridad referencial al eliminar clientes.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Las relaciones asociadas permanecen consistentes.
* RF21. El sistema debe permitir visualizar el listado completo de clientes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: Los clientes registrados se muestran correctamente.
* RF22. El sistema debe soportar paginación en listados extensos de clientes.
Prioridad: Should.
Actor: Sistema.
Criterio de aceptación: La navegación paginada mantiene consistencia de datos.
* RF23. El sistema debe permitir filtrar clientes por distintos criterios.
Prioridad: Should.
Actor: Usuario.
Criterio de aceptación: El listado refleja únicamente coincidencias válidas.
* RF24. El sistema debe permitir combinar múltiples filtros de clientes.
Prioridad: Could.
Actor: Usuario.
Criterio de aceptación: El sistema mantiene simultáneamente las condiciones aplicadas.
* RF25. El sistema debe permitir asignar un responsable a un cliente.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: La relación responsable-cliente queda almacenada correctamente.
* RF26. El sistema debe permitir visualizar el detalle completo de un cliente.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: El detalle incluye información y relaciones asociadas.

## Manejo de Empresas.
* RF27. El sistema debe permitir crear empresas.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: La empresa queda registrada correctamente.
* RF28. El sistema debe permitir editar información de empresas.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: Los cambios válidos se guardan correctamente.
* RF29. El sistema debe permitir eliminar lógicamente empresas.
Prioridad: Should.
Actor: Usuario.
Criterio de aceptación: La empresa queda deshabilitada sin afectar integridad.
* RF30. El sistema debe preservar relaciones entre empresas y clientes.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Los datos relacionados permanecen consistentes.
* RF31. El sistema debe permitir asociar empresas a clientes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: La relación empresa-cliente se registra correctamente.
* RF32. El sistema debe permitir visualizar el detalle de una empresa y sus clientes asociados.
Prioridad: Should.
Actor: Usuario.
Criterio de aceptación: El sistema muestra información y relaciones correspondientes.

## Manejo de Tareas.
* RF33. El sistema debe permitir crear tareas.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: La tarea se registra correctamente.
* RF34. El sistema debe validar información ingresada durante creación y edición de tareas.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: El sistema rechaza datos inválidos o incompletos.
* RF35. El sistema debe permitir editar tareas existentes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: Los cambios válidos se actualizan correctamente.
* RF36. El sistema debe permitir eliminar lógicamente tareas.
Prioridad: Should.
Actor: Usuario.
Criterio de aceptación: La tarea queda deshabilitada correctamente.
* RF37. El sistema debe preservar integridad de relaciones asociadas a tareas.
Prioridad: Must.
Actor: Sistema.
Criterio de aceptación: Las referencias relacionadas permanecen válidas.
* RF38. El sistema debe permitir visualizar tareas filtradas por cliente, usuario o estado.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: El listado muestra únicamente tareas coincidentes.
* RF39. El sistema debe permitir combinar múltiples filtros de tareas.
Prioridad: Could.
Actor: Usuario.
Criterio de aceptación: El sistema mantiene todos los criterios aplicados.
* RF40. El sistema debe permitir asociar tareas a clientes.
Prioridad: Must.
Actor: Usuario.
Criterio de aceptación: La relación tarea-cliente queda almacenada correctamente.
* RF41. El sistema debe permitir visualizar el detalle completo de tareas.
Prioridad: Should.
Actor: Usuario.
Criterio de aceptación: Se muestran datos y relaciones asociadas.

## Otros requerimientos.
* RF42. El sistema debe mostrar una landing page accesible desde la URL principal.
Prioridad: Should.
Actor: Usuario.
Criterio de aceptación: La página inicial carga correctamente.
* RF43. El sistema debe mostrar información general y navegación en la landing page.
Prioridad: Could.
Actor: Usuario.
Criterio de aceptación: Los enlaces redirigen correctamente a las secciones correspondientes.
* RF44. El sistema debe adaptar la interfaz a distintos dispositivos compatibles.
Prioridad: Should.
Actor: Sistema.
Criterio de aceptación: El contenido mantiene usabilidad y visualización correcta.
* RF45. El sistema debe permitir acceder a la sección “Quiénes somos”.
Prioridad: Could.
Actor: Usuario.
Criterio de aceptación: La sección se visualiza correctamente desde la navegación.


# REQUISITOS NO FUNCIONALES
* RNF-01 | Rendimiento de tiempo de respuesta | Rendimiento (ISO 25010) |
Descripción: El sistema debe responder a las solicitudes de consulta en un tiempo menor o igual a 2 segundos en el 90% de los casos, bajo una carga de hasta 20 usuarios concurrentes en condiciones normales de operación. |
Métrica: Porcentaje de solicitudes con tiempo de respuesta ≤ 2s medido sobre el total de requests en un test de carga. |
Prioridad: Alta. |
Método de verificación: Pruebas de rendimiento mediante herramientas de stress/load testing, midiendo latencia p95/p90. |
* RNF-02 | Disponibilidad del sistema | Disponibilidad (ISO 25010) |
Descripción: El sistema debe garantizar una disponibilidad mínima del 99% durante el horario laboral definido (lunes a viernes de 08:00 a 20:00), excluyendo ventanas de mantenimiento programadas. |
Métrica: Porcentaje de uptime mensual dentro del horario laboral. |
Prioridad: Alta. |
Método de verificación: Monitoreo continuo con herramientas de observabilidad (uptime monitoring, logging de disponibilidad), con auditoría de registros. |
* RNF-03 | Autenticación y autorización de usuarios | Seguridad (ISO 25010) |
Descripción: El sistema debe permitir acceso únicamente a usuarios autenticados pertenecientes a la organización, implementando autenticación con hashing de contraseñas y control de acceso basado en roles. |
Métrica: 0 accesos no autorizados detectados en pruebas; cumplimiento de hashing. |
Prioridad: Alta. |
Método de verificación: Auditoría de seguridad, revisión de implementación de autenticación y pruebas de penetración basadas en OWASP Top 10. |
* RNF-04 | Compatibilidad de navegadores | Compatibilidad (ISO 25010) |
Descripción: El sistema debe funcionar correctamente en las versiones especificadas de navegadores objetivo: Google Chrome v147 o superior y Mozilla Firefox v150 o superior, sin pérdida de funcionalidad crítica. |
Métrica: Porcentaje de casos de uso críticos ejecutables correctamente (100% en navegadores soportados). |
Prioridad: Media. |
Método de verificación: Pruebas manuales y automatizadas de compatibilidad en los navegadores definidos. |
* RNF-05 | Responsividad de la interfaz | Usabilidad (ISO 25010) |
Descripción: La interfaz debe adaptarse correctamente a resoluciones de dispositivos móviles y de escritorio, garantizando usabilidad conforme a principios de diseño responsive. |
Métrica: Cumplimiento del 100% de los puntos de quiebre definidos (breakpoints) sin desbordes ni pérdida de funcionalidad. |
Prioridad: Alta. |
Método de verificación: Pruebas de interfaz en distintos dispositivos físicos y emuladores, incluyendo validación con herramientas de inspección responsiva (DevTools). |
