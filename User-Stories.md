```md
## US-01. Registro de usuario.
“Como Usuario, quiero registrarme en el sistema, para acceder a las funcionalidades disponibles.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso datos válidos y completos, cuando confirmo el registro, entonces el sistema crea exitosamente el nuevo usuario.
* Dado que ingreso datos incompletos o inválidos, cuando confirmo el registro, entonces el sistema no permite continuar y comunica los errores encontrados.
* Dado que ingreso un email ya registrado, cuando confirmo el registro, entonces el sistema rechaza la operación e informa que el usuario ya existe.
* Dado que el registro fue exitoso, cuando finaliza la operación, entonces el usuario puede iniciar sesión en el sistema.

Prioridad: Alta.  
Story points: 5.

---

## US-02. Login de usuario.
“Como Usuario, quiero iniciar sesión en el sistema, para acceder a mi información y funcionalidades correspondientes.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso credenciales válidas, cuando confirmo el inicio de sesión, entonces el sistema permite el acceso correctamente.
* Dado que ingreso credenciales inválidas, cuando confirmo el inicio de sesión, entonces el sistema rechaza el acceso e informa el error.
* Dado que el usuario se encuentra deshabilitado, cuando intenta iniciar sesión, entonces el sistema no permite el acceso.
* Dado que ingreso exitosamente al sistema, cuando accedo a funcionalidades restringidas, entonces el sistema reconoce mi sesión activa.

Prioridad: Alta.  
Story points: 3.

---

## US-03. Editar usuario.
“Como Usuario, quiero editar mi información personal, para mantener actualizados mis datos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo a mi perfil, cuando modifico datos válidos y confirmo, entonces el sistema guarda exitosamente la información.
* Dado que ingreso información inválida o incompleta, cuando confirmo la edición, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que modifico mi email por uno ya registrado, cuando confirmo la edición, entonces el sistema no permite guardar los cambios.
* Dado que realizo cambios válidos, cuando regreso a visualizar mi perfil, entonces observo la información actualizada.

Prioridad: Alta.  
Story points: 3.

---

## US-04. Cambiar rol de usuario.
“Como Administrador, quiero modificar el rol de un usuario, para administrar permisos y accesos dentro del sistema.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de usuarios como administrador, cuando selecciono un usuario y modifico su rol, entonces el sistema guarda exitosamente el cambio.
* Dado que intento asignar un rol inválido, cuando confirmo la modificación, entonces el sistema rechaza la operación e informa el error.
* Dado que el rol fue actualizado correctamente, cuando el usuario inicia sesión nuevamente, entonces accede según sus nuevos permisos.
* Dado que no poseo permisos de administrador, cuando intento cambiar el rol de otro usuario, entonces el sistema no muestra dicha operación.

Prioridad: Alta.  
Story points: 5.

---

## US-05. Eliminar usuario.
“Como Administrador, quiero eliminar usuarios, para impedir accesos innecesarios o inválidos al sistema.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de usuarios como administrador, cuando selecciono eliminar un usuario y confirmo la acción, entonces el sistema deshabilita dicho usuario exitosamente.
* Dado que el usuario fue deshabilitado, cuando intenta iniciar sesión, entonces el sistema rechaza el acceso.
* Dado que cancelo la operación de eliminación, cuando regreso al listado, entonces el usuario permanece sin modificaciones.
* Dado que no poseo permisos de administrador, cuando intento eliminar un usuario, entonces el sistema no muestra la operación.

Prioridad: Alta.  
Story points: 3.

---

## US-06. Ver todos los usuarios.
“Como Administrador, quiero visualizar todos los usuarios registrados, para administrar y supervisar el acceso al sistema.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente como administrador, cuando accedo al listado de usuarios, entonces el sistema muestra todos los usuarios registrados.
* Dado que existen múltiples usuarios registrados, cuando visualizo el listado, entonces se observan correctamente sus datos principales.
* Dado que no poseo permisos de administrador, cuando intento acceder al listado de usuarios, entonces el sistema deniega el acceso.
* Dado que el listado contiene numerosos registros, cuando navego entre páginas, entonces el sistema mantiene correctamente la paginación.

Prioridad: Media-Alta.  
Story points: 3.

---

## US-07. Ver usuario específico.
“Como Administrador, quiero visualizar la información de un usuario específico, para consultar sus clientes y tareas a cargo.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente al sistema como administrador, cuando accedo al detalle de un usuario válido, entonces el sistema muestra su información correspondiente.
* Dado que el usuario solicitado no existe, cuando intento visualizarlo, entonces el sistema informa que no fue encontrado.
* Dado que no tengo rol de administrador para visualizar determinado usuario, cuando intento acceder a su detalle, entonces el sistema deniega el acceso.
* Dado que visualizo un usuario existente, cuando regreso al listado o navegación previa, entonces el sistema mantiene la sesión activa correctamente.

Prioridad: Media.  
Story points: 2.

---

## US-08. Crear cliente.
“Como Usuario, quiero crear un cliente, para registrar y gestionar información comercial relevante.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente al sistema, cuando accedo a la opción de crear cliente, entonces el sistema muestra el formulario correspondiente.
* Dado que ingreso información válida y completa, cuando confirmo la creación, entonces el sistema registra exitosamente el nuevo cliente.
* Dado que ingreso información inválida o incompleta, cuando confirmo la creación, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que el cliente fue creado exitosamente, cuando regreso al listado, entonces el nuevo cliente aparece registrado.

Prioridad: Alta.  
Story points: 5.

---

## US-09. Editar cliente.
“Como Usuario, quiero editar la información de un cliente, para mantener actualizados sus datos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al detalle de un cliente existente, cuando selecciono editar, entonces el sistema muestra el formulario con la información actual.
* Dado que modifico datos válidos, cuando confirmo la edición, entonces el sistema guarda correctamente los cambios.
* Dado que ingreso información inválida o incompleta, cuando confirmo la edición, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que la edición fue exitosa, cuando visualizo nuevamente el cliente, entonces observo la información actualizada.

Prioridad: Alta.  
Story points: 3.

---

## US-10. Eliminar cliente.
“Como Usuario, quiero eliminar un cliente, para evitar mantener registros innecesarios o inválidos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de clientes, cuando selecciono eliminar un cliente y confirmo la acción, entonces el sistema deshabilita dicho cliente exitosamente.
* Dado que cancelo la operación de eliminación, cuando regreso al listado, entonces el cliente permanece sin modificaciones.
* Dado que el cliente fue eliminado, cuando intento acceder nuevamente a su detalle, entonces el sistema informa que no se encuentra disponible.
* Dado que el cliente posee información asociada, cuando confirmo la eliminación, entonces el sistema mantiene la integridad de los datos relacionados.

Prioridad: Alta.  
Story points: 3.

---

## US-11. Ver todos los clientes.
“Como Usuario, quiero visualizar todos los clientes registrados, para consultar y gestionar la información comercial.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente al sistema, cuando accedo al listado de clientes, entonces el sistema muestra todos los clientes registrados.
* Dado que existen múltiples clientes registrados, cuando visualizo el listado, entonces observo correctamente la información principal de cada uno.
* Dado que el listado contiene numerosos registros, cuando navego entre páginas, entonces el sistema mantiene correctamente la paginación.
* Dado que accedo al listado de clientes, cuando selecciono un cliente puntual, entonces puedo acceder a su detalle correspondiente.

Prioridad: Alta.  
Story points: 3.

---

## US-12. Filtrar clientes.
“Como Usuario, quiero filtrar clientes según distintos criterios, para localizar rápidamente información relevante.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de clientes, cuando aplico filtros válidos (nombre, estado, responsable u otros atributos), entonces el sistema muestra únicamente los resultados coincidentes.
* Dado que no existen coincidencias para el filtro aplicado, cuando ejecuto la búsqueda, entonces el sistema informa que no se encontraron resultados.
* Dado que retiro los filtros aplicados, cuando actualizo el listado, entonces el sistema vuelve a mostrar todos los clientes registrados.
* Dado que existen múltiples filtros disponibles, cuando combino criterios de búsqueda, entonces el sistema mantiene correctamente las condiciones seleccionadas.

Prioridad: Media.  
Story points: 5.

---

## US-13. Asignar responsable a cliente.
“Como Usuario, quiero asignar un responsable a un cliente, para identificar claramente quién debe gestionar su seguimiento.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo a la creación o edición de un cliente, cuando selecciono un responsable válido, entonces el sistema guarda correctamente la asignación.
* Dado que no selecciono un responsable válido, cuando confirmo la operación, entonces el sistema rechaza la acción e informa el error correspondiente.
* Dado que el cliente posee un responsable asignado, cuando visualizo el detalle del cliente, entonces puedo observar dicha información correctamente.
* Dado que modifico el responsable de un cliente, cuando confirmo la edición, entonces el sistema actualiza correctamente la asignación.

Prioridad: Alta.  
Story points: 3.

---

## US-14. Ver detalle cliente.
“Como Usuario, quiero visualizar el detalle completo de un cliente, para consultar toda su información e historial asociado.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de clientes, cuando selecciono un cliente existente, entonces el sistema muestra toda la información detallada correspondiente.
* Dado que el cliente posee historial o información relacionada, cuando visualizo el detalle, entonces el sistema presenta correctamente dichos datos asociados.
* Dado que el cliente solicitado no existe o fue eliminado, cuando intento acceder al detalle, entonces el sistema informa que no se encuentra disponible.
* Dado que finalizo la consulta del detalle, cuando regreso al listado, entonces el sistema mantiene correctamente la navegación y sesión activa.

Prioridad: Alta.  
Story points: 3.

---

## US-15. Crear empresa.
“Como Usuario, quiero crear una empresa, para asociarla posteriormente a clientes y mantener organizada la información comercial.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente al sistema, cuando accedo a la opción de crear empresa, entonces el sistema muestra el formulario correspondiente.
* Dado que ingreso información válida y completa, cuando confirmo la creación, entonces el sistema registra exitosamente la nueva empresa.
* Dado que ingreso información inválida o incompleta, cuando confirmo la creación, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que la empresa fue creada exitosamente, cuando regreso al listado correspondiente, entonces la empresa aparece registrada.

Prioridad: Alta.  
Story points: 5.

---

## US-16. Editar empresa.
“Como Usuario, quiero editar la información de una empresa, para mantener actualizados sus datos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al detalle de una empresa existente, cuando selecciono editar, entonces el sistema muestra el formulario con la información actual.
* Dado que modifico datos válidos, cuando confirmo la edición, entonces el sistema guarda correctamente los cambios.
* Dado que ingreso información inválida o incompleta, cuando confirmo la edición, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que la edición fue exitosa, cuando visualizo nuevamente la empresa, entonces observo la información actualizada.

Prioridad: Alta.  
Story points: 3.

---

```md id="icjlwm"
## US-17. Eliminar empresa.
“Como Usuario, quiero eliminar una empresa, para evitar mantener registros innecesarios o inválidos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de empresas, cuando selecciono eliminar una empresa y confirmo la acción, entonces el sistema deshabilita dicha empresa exitosamente.
* Dado que cancelo la operación de eliminación, cuando regreso al listado, entonces la empresa permanece sin modificaciones.
* Dado que la empresa fue eliminada, cuando intento acceder nuevamente a su detalle, entonces el sistema informa que no se encuentra disponible.
* Dado que la empresa posee clientes asociados, cuando confirmo la eliminación, entonces el sistema mantiene la integridad de los datos relacionados.

Prioridad: Media-Alta.  
Story points: 3.

---

## US-18. Asignar empresa a cliente.
“Como Usuario, quiero asociar una empresa a un cliente, para mantener contexto organizacional y comercial sobre la cuenta.”

Criterios de aceptación (Gherkin / BDD):
* Dado que existen un cliente y una empresa registrados, cuando selecciono asociarlos, entonces el sistema guarda correctamente la relación.
* Dado que intento asociar una empresa inexistente, cuando confirmo la operación, entonces el sistema rechaza la acción e informa el error correspondiente.
* Dado que un cliente posee una empresa asociada, cuando visualizo el detalle del cliente, entonces observo correctamente dicha información.
* Dado que modifico la empresa asociada a un cliente, cuando confirmo la edición, entonces el sistema actualiza correctamente la relación.

Prioridad: Alta.  
Story points: 5.

---

## US-19. Ver detalle empresa.
“Como Usuario, quiero visualizar el detalle completo de una empresa, para consultar su información y clientes asociados.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de empresas, cuando selecciono una empresa existente, entonces el sistema muestra toda la información detallada correspondiente.
* Dado que la empresa posee clientes asociados, cuando visualizo el detalle, entonces el sistema presenta correctamente dicha información relacionada.
* Dado que la empresa solicitada no existe o fue eliminada, cuando intento acceder al detalle, entonces el sistema informa que no se encuentra disponible.
* Dado que finalizo la consulta del detalle, cuando regreso al listado, entonces el sistema mantiene correctamente la navegación y sesión activa.

Prioridad: Media.  
Story points: 3.

---

## US-20. Crear tarea.
“Como Usuario, quiero crear una tarea, para organizar actividades y realizar seguimiento operativo.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente al sistema, cuando accedo a la opción de crear tarea, entonces el sistema muestra el formulario correspondiente.
* Dado que ingreso información válida y completa, cuando confirmo la creación, entonces el sistema registra exitosamente la nueva tarea.
* Dado que ingreso información inválida o incompleta, cuando confirmo la creación, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que la tarea fue creada exitosamente, cuando regreso al listado correspondiente, entonces la tarea aparece registrada.

Prioridad: Alta.  
Story points: 5.

---

## US-21. Editar tarea.
“Como Usuario, quiero editar una tarea, para actualizar su información o estado.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al detalle de una tarea existente, cuando selecciono editar, entonces el sistema muestra el formulario con la información actual.
* Dado que modifico datos válidos, cuando confirmo la edición, entonces el sistema guarda correctamente los cambios.
* Dado que ingreso información inválida o incompleta, cuando confirmo la edición, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que la edición fue exitosa, cuando visualizo nuevamente la tarea, entonces observo la información actualizada.

Prioridad: Alta.  
Story points: 3.

---

## US-22. Eliminar tarea.
“Como Usuario, quiero eliminar una tarea, para evitar mantener registros innecesarios o inválidos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de tareas, cuando selecciono eliminar una tarea y confirmo la acción, entonces el sistema deshabilita dicha tarea exitosamente.
* Dado que cancelo la operación de eliminación, cuando regreso al listado, entonces la tarea permanece sin modificaciones.
* Dado que la tarea fue deshabilitada, cuando intento acceder nuevamente a su detalle, entonces el sistema informa que no se encuentra disponible.
* Dado que la tarea posee relaciones asociadas, cuando confirmo la eliminación, entonces el sistema mantiene la integridad de los datos relacionados.

Prioridad: Media-Alta.  
Story points: 3.

---

## US-23. Ver todas las tareas según cliente/usuario/estado.
“Como Usuario, quiero visualizar tareas filtradas por cliente, usuario o estado, para localizar rápidamente actividades relevantes.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de tareas, cuando aplico filtros válidos por cliente, usuario o estado, entonces el sistema muestra únicamente las tareas coincidentes.
* Dado que no existen coincidencias para el filtro aplicado, cuando ejecuto la búsqueda, entonces el sistema informa que no se encontraron resultados.
* Dado que retiro los filtros aplicados, cuando actualizo el listado, entonces el sistema vuelve a mostrar todas las tareas registradas.
* Dado que existen múltiples criterios de filtrado, cuando combino filtros, entonces el sistema mantiene correctamente las condiciones seleccionadas.

Prioridad: Alta.  
Story points: 5.

---

## US-24. Asignar tarea a cliente.
“Como Usuario, quiero asociar una tarea a un cliente, para mantener seguimiento organizado de actividades relacionadas.”

Criterios de aceptación (Gherkin / BDD):
* Dado que existen un cliente y una tarea registrados, cuando selecciono asociarlos, entonces el sistema guarda correctamente la relación.
* Dado que intento asociar una tarea inexistente o inválida, cuando confirmo la operación, entonces el sistema rechaza la acción e informa el error correspondiente.
* Dado que un cliente posee tareas asociadas, cuando visualizo el detalle del cliente, entonces observo correctamente dichas tareas.
* Dado que modifico la asignación de una tarea, cuando confirmo la edición, entonces el sistema actualiza correctamente la relación.

Prioridad: Alta.  
Story points: 5.

---

## US-25. Ver detalle tarea.
“Como Usuario, quiero visualizar el detalle completo de una tarea, para consultar su información y seguimiento asociado.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de tareas, cuando selecciono una tarea existente, entonces el sistema muestra toda la información detallada correspondiente.
* Dado que la tarea posee relaciones asociadas, cuando visualizo el detalle, entonces el sistema presenta correctamente dicha información relacionada.
* Dado que la tarea solicitada no existe o fue eliminada, cuando intento acceder al detalle, entonces el sistema informa que no se encuentra disponible.
* Dado que finalizo la consulta del detalle, cuando regreso al listado, entonces el sistema mantiene correctamente la navegación y sesión activa.

Prioridad: Media-Alta.  
Story points: 3.

---

## US-26. Acceder a la landing page.
“Como Usuario, quiero acceder a la landing page del sistema, para conocer la plataforma y sus funcionalidades principales.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso a la URL principal del sistema, cuando carga la aplicación, entonces el sistema muestra correctamente la landing page.
* Dado que accedo a la landing page, cuando visualizo su contenido, entonces observo información básica sobre el sistema y sus funcionalidades.
* Dado que la landing page contiene enlaces de navegación, cuando selecciono una opción válida, entonces el sistema redirige correctamente.
* Dado que accedo desde distintos dispositivos compatibles, cuando visualizo la landing page, entonces el contenido se adapta correctamente.

Prioridad: Media.  
Story points: 2.

---

## US-27. Acceder al “Quiénes somos”.
“Como Usuario, quiero acceder a la sección ‘Quiénes somos’, para conocer información sobre el equipo o la organización.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso al sistema o landing page, cuando selecciono la opción “Quiénes somos”, entonces el sistema muestra correctamente dicha sección.
* Dado que visualizo la sección “Quiénes somos”, cuando consulto el contenido, entonces observo información del equipo, organización o proyecto.
* Dado que la sección contiene elementos de navegación, cuando selecciono una opción válida, entonces el sistema redirige correctamente.
* Dado que accedo desde distintos dispositivos compatibles, cuando visualizo la sección, entonces el contenido se adapta correctamente.

Prioridad: Baja.  
Story points: 1.
```
