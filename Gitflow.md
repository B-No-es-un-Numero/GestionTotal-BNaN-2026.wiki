## Definición operativa de Gitflow para el proyecto.

Se adopta un flujo simplificado basado en ramas principales y ramas de trabajo. El objetivo es mantener main estable, develop como integración continua y ramas periféricas por funcionalidad.

### Ramas principales
main: código productivo. Solo recibe merges desde develop mediante pull request aprobado. Debe estar siempre deployable.
develop: rama de integración. Acumula funcionalidades terminadas y validadas. Base para crear ramas de trabajo.

### Ramas de trabajo
Se crean desde develop y vuelven a develop mediante pull request. 

### Tipos y convención de nombres
Formato general: tipo/scope-id:detalle_breve
- Tipos admitidos:
"feature" (nuevas funcionalidades), "fix" (corrección de bugs), "hotfix" (correcciones urgentes en producción, nacen de main), "refactor" (cambios internos sin alterar comportamiento), "chore" (tareas técnicas, configuración, tooling), "docs" (documentación).
- Scope: backend | frontend | docs (según aplique)
- Id: Número identificador de la US o ticket.
- Detalle: descripción corta, separada por guiones o guion bajo.
- Ejemplo adoptado:
--- feature/backend-HU-23:crear_cliente 
--- fix/frontend-HU-12:error_login
--- refactor/fullstack-T-8:optimizar_queries


## Flujo de trabajo
1. Creación de rama desde develop:
git checkout develop
git pull
git checkout -b feature/backend-23:crear_cliente

2. Desarrollo
Commits pequeños y descriptivos. Referenciar ID de US si aplica.

3. Sincronización
Merge frecuente contra develop para evitar divergencias.

4. Pull Request hacia develop
Condiciones: 1° Cumple criterios de aceptación de la US y 2° Sin conflictos.

5. Merge


## Flujo hacia producción
1. develop → main mediante PR cuando se decide release
2. Validación previa (revisión funcional completa)
