En el momento actual del desarrollo, no todas las vistas son accesibles desde el flujo de usuario. Por ello, brindamos en este documento las urls desde las cuales se puede acceder, una vez el proyecto esté siendo ejecutado localmente.
Asimismo, al no haberse consolidado aún la conexión a backend, los datos presentados están fijos en capa ts de los componentes.

Partiendo de la URL raíz "http://localhost:4200/", pueden verse:
* Landing page: http://localhost:4200/#inicio o simplemente "http://localhost:4200/".
* Login: http://localhost:4200/iniciar-sesion
* Nuestro equipo: http://localhost:4200/about
* Integrantes individuales del equipo: http://localhost:4200/about/{id} , donde id es de 1 a 5 (el flujo está funcionando correctamente).
* Dashboard de Usuario, con vista de clientes: http://localhost:4200/dashboard/clientes
* Detalle de un cliente específico: http://localhost:4200/dashboard/clientes-detalle/juan1@gmail.com (el flujo está funcionando correctamente, siempre al mismo cliente).
* Form reactivo para crear/editar cliente: http://localhost:4200/dashboard/clientes-form/juan1@gmail.com
* Dashboard de administrador, con vista de usuarios: http://localhost:4200/dashboard/usuarios
* Tanto detalle del usuario como form de creación y edición fueron generados como modals. En el futuro, esto aplicará a todo proceso de creación/edición.

Para visualizar ambos dashboard, se puede ingresar con los siguientes correos, con cualquier contraseña:
- admin@test.com
- user@test.com
