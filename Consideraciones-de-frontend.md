Actualización a final del sprint 2.

En el momento actual del desarrollo, todas las vistas son accesibles desde el flujo de usuario pero -como se indica en readme.md- todavía es necesario que se levante el servidor backend local, ya que no se encuentra desplegado. La conexión a los endpoints funciona exitosamente, por lo que hay persistencia en los datos ingresados y posibilidad de consulta en tiempo real.

Partiendo de la URL raíz "http://localhost:4200/", pueden verse sin haber ingresado al sistema las páginas de **Landing** (http://localhost:4200/#inicio o simplemente "http://localhost:4200/"), **Register** y **Login**, así como Nuestro equipo (http://localhost:4200/about) e **integrantes individuales** (http://localhost:4200/about/:id , donde id es de 1 a 5 o haciendo click, ya que el flujo funciona correctamente).

Las otras vistas requieren de autenticación en el sistema. **Dashboard de Usuario** posee **vistas de clientes** (http://localhost:4200/dashboard/clientes), **tareas** y **empresas**, mientras que **Dashboard de administrador** posee, además de las anteriores, **vista de usuarios** (http://localhost:4200/dashboard/usuarios).

Se han implementado Forms reactivos para crear/editar un cliente (http://localhost:4200/dashboard/clientes-form/juan1@gmail.com), así como usuarios, tareas y empresas. Fue decisión del equipo de desarrollo que dichos formularios y la lectura del detalle de los registros se realizara en todos los casos a través de modals, para mantener mayor claridad en contexto visual y por la percepción general UX de que éstos son menos disruptivos para acciones cortas (revisión datos de rutina, completar formularios breves).
