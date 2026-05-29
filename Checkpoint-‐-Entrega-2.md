## Nuevas funcionalidades de este sprint
Tras  varias discusiones sobre el tiempo que se tendría durante este sprint se optó por centrarse en aplicar de forma inmediata el feedback recibido en la 'Entrega 1' lo cual redujo el resto de posibles funcionalidades a implementar en el reducido tiempo del sprint.

Por tanto, las funcionalidades que se abordaron en este caso con un impacto visual en el proyecto fueron, la modificación de la página de login y la incorporación de una página de registro para los dos tipos de usuario, el poder agregar una foto de perfil en la página del postulante, el movimiento libre de las tarjetas de postulaciones del usuario postulante y la acción de marcar los CVs recibidos del lado del ofertante para generar nuevas notificaciones a su vez.

Como foco secundario, se decidió abordar dos tareas a implementar que solo afectarían al desarrollo a futuro como es incorporar tests de funcionalidades nuevas y pasadas a forma de no descuidar dicho aspecto, y por otro lado, la implementación de 'Roles' para incorporar una capa de seguridad para los accesos a los archivos de cada usuario.


## Casos de uso abordados

### Caso de uso 1 - Mover Postulaciones entre Estados en la vista de Tablero
**Como:** usuario en busca de empleo <br/>
**Quiero:** poder mover cards en la vista de tablero<br/>
**Para:** organizar mis postulaciones

**Criterios de aceptación**
- Se pueden mover las postulaciones a traves de las 5 columnas, que representan los distintos estados
- Se utiliza la funcionalidad drag and drop para mover las cards individuales
- Se muestra el total de postulaciones para ese estado junto al nombre de la columna
 
*** 

### Caso de uso 2 - Subir una imagen de perfil
**Como:** usuario de la aplicacion<br/>
**Quiero:** tener una imagen de perfil<br/>
**Para:** tener un identificador para mi cuenta

**Criterios de aceptación**
- Se agrega un icono de camara fotografica centrado en el espacio de perfil de usuario
- Se muestra una leyenda “Subir imagen de perfil (JPG, JPEG, PNG)“ al hacer hover sobre el icono
- Se abre una ventana de seleccion de archivos que permite tipos JPG, JPEG y PNG como de maximo 5 MB
- Se debe informar los tipos de archivo permitidos y el tamaño permitido al usuario
- Al hacer clic en un archivo valido y darle al boton de Aceptar la imagen se setea como imagen de perfil
- Si el usuario ya tenia una imagen de perfil, la nueva imagen reemplaza la anterior

***

### Caso de uso 3 -
**Como:** <br/>
**Quiero:** <br/>
**Para:**

**Criterios de aceptación**

***

### Caso de uso 4 -
**Como:** <br/>
**Quiero:** <br/>
**Para:**

**Criterios de aceptación**

***
## Decisiones tomadas durante el sprint