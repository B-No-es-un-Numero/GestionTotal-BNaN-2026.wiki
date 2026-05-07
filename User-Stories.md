```md
## US-02. Login de usuario. 
“Como Usuario, quiero iniciar sesión en el sistema, para acceder a mi información y funcionalidades correspondientes.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso credenciales válidas, cuando confirmo el inicio de sesión, entonces el sistema permite el acceso correctamente.
* Dado que ingreso credenciales inválidas, cuando confirmo el inicio de sesión, entonces el sistema rechaza el acceso e informa el error.
* Dado que el usuario se encuentra deshabilitado, cuando intenta iniciar sesión, entonces el sistema no permite el acceso.
* Dado que ingreso exitosamente al sistema, cuando accedo a funcionalidades restringidas, entonces el sistema reconoce mi sesión activa.
Prioridad: Alta.
Story points: 3.


## US-03. Editar usuario. 
“Como Usuario, quiero editar mi información personal, para mantener actualizados mis datos.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo a mi perfil, cuando modifico datos válidos y confirmo, entonces el sistema guarda exitosamente la información.
* Dado que ingreso información inválida o incompleta, cuando confirmo la edición, entonces el sistema rechaza la operación e informa los errores encontrados.
* Dado que modifico mi email por uno ya registrado, cuando confirmo la edición, entonces el sistema no permite guardar los cambios.
* Dado que realizo cambios válidos, cuando regreso a visualizar mi perfil, entonces observo la información actualizada.
Prioridad: Alta.
Story points: 3.


## US-04. Cambiar rol de usuario.
“Como Administrador, quiero modificar el rol de un usuario, para administrar permisos y accesos dentro del sistema.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de usuarios como administrador, cuando selecciono un usuario y modifico su rol, entonces el sistema guarda exitosamente el cambio.
* Dado que intento asignar un rol inválido, cuando confirmo la modificación, entonces el sistema rechaza la operación e informa el error.
* Dado que el rol fue actualizado correctamente, cuando el usuario inicia sesión nuevamente, entonces accede según sus nuevos permisos.
* Dado que no poseo permisos de administrador, cuando intento cambiar el rol de otro usuario, entonces el sistema no muestra dicha operación.
Prioridad: Alta.
Story points: 5.


## US-05. Eliminar usuario. 
“Como Administrador, quiero eliminar usuarios, para impedir accesos innecesarios o inválidos al sistema.”

Criterios de aceptación (Gherkin / BDD):
* Dado que accedo al listado de usuarios como administrador, cuando selecciono eliminar un usuario y confirmo la acción, entonces el sistema deshabilita dicho usuario exitosamente.
* Dado que el usuario fue deshabilitado, cuando intenta iniciar sesión, entonces el sistema rechaza el acceso.
* Dado que cancelo la operación de eliminación, cuando regreso al listado, entonces el usuario permanece sin modificaciones.
* Dado que no poseo permisos de administrador, cuando intento eliminar un usuario, entonces el sistema no muestra la operación.
Prioridad: Alta.
Story points: 3.


## US-06. Ver todos los usuarios. 
“Como Administrador, quiero visualizar todos los usuarios registrados, para administrar y supervisar el acceso al sistema.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente como administrador, cuando accedo al listado de usuarios, entonces el sistema muestra todos los usuarios registrados.
* Dado que existen múltiples usuarios registrados, cuando visualizo el listado, entonces se observan correctamente sus datos principales.
* Dado que no poseo permisos de administrador, cuando intento acceder al listado de usuarios, entonces el sistema deniega el acceso.
* Dado que el listado contiene numerosos registros, cuando navego entre páginas, entonces el sistema mantiene correctamente la paginación.
Prioridad: Media-Alta.
Story points: 3.


## US-07. Ver usuario específico. 
“Como Administrador, quiero visualizar la información de un usuario específico, para consultar sus clientes y tareas a cargo.”

Criterios de aceptación (Gherkin / BDD):
* Dado que ingreso exitosamente al sistema como administrador, cuando accedo al detalle de un usuario válido, entonces el sistema muestra su información correspondiente.
* Dado que el usuario solicitado no existe, cuando intento visualizarlo, entonces el sistema informa que no fue encontrado.
* Dado que no tengo rol de administrador para visualizar determinado usuario, cuando intento acceder a su detalle, entonces el sistema deniega el acceso.
* Dado que visualizo un usuario existente, cuando regreso al listado o navegación previa, entonces el sistema mantiene la sesión activa correctamente.
Prioridad: Media.
Story points: 2.
```
