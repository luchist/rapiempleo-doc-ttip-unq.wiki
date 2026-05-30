## Nuevas funcionalidades de este sprint
Tras discutir sobre el tiempo que se tendría durante este sprint se optó por centrarse en aplicar de forma inmediata el feedback recibido en la 'Entrega 1' lo cual redujo el resto de posibles funcionalidades a implementar en el reducido tiempo del sprint.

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

### Caso de uso 3 - Página de registro
**Como:** usuario en busca de trabajo <br/>
**Quiero:** realizar un registro con mis datos básicos <br/>
**Para:** tener un perfil y acceso a la página para postularme a las ofertas disponibles

**Criterios de aceptación**
- Debe haber 3 campos a rellenar para el usuario: Nombre, email y contraseña.
- Debe haber una validación indicando que debe rellenarse los tres campos para completar el registro
- Debe haber una validación que indique cuando se considere al mail ingresado como inválido que será cuando:
 No posea el símbolo de '@', o que el símoblo '@' sea el carácter con el que inicie o finalice el mail
- Debe haber una validación indicando cuando la contraseña ingresada no cumple un mínimo de 8 carácteres
- Debe haber una validación que indique cuando la contraseña ingresada no cumple con la regla de contener al menos una minúscula, una mayúscula y un número
- Debe haber un mensaje de error visible al usuario cuando intenta registrarse con un email ya utilizado por un usuario anteriormente
- Debe haber un botón de 'Registrar' para finalizar el registro
- Debe haber un mensaje tras finalizar el registro que indique al usuario que se registró exitosamente.
***

### Caso de uso 4 - Página de Registro ofertante
**Como:** usuario que ofrece puestos de trabajo <br/>
**Quiero:** realizar un registro con los datos de mi emrpesa asociada <br/>
**Para:** acceder a la página web, poder publicar ofertas de empleo y recibir postulantes

**Criterios de aceptación**
- El registro se debe dividir en dos instancias, una para los datos de la empresa asociada y otra para los datos básicos del usuario
- La primera instancia se compone de 3 campos a rellenar que son: Empresa, cuit y ubicación
- Debe haber una validación indicando que debe rellenarse los tres campos antes de poder realizar la verificación de la empresa.
- Debe haber un botón tras los 3 campos a rellenar para realizar la verificación
- Debe haber un mensaje de error para el usuario en el caso de que los datos no pertenezcan a una empresa válida
- Se debe mostrar al usuario por mensaje que la validación exitosa y a su vez inhabilitar el botón de verificación y la edición de los campos: empresa, cuit y ubicación

- Como segunda instancia del registro debe 3 campos a rellenar para el usuario: Nombre, email y contraseña.
- Debe haber una validación indicando que debe rellenarse los tres campos para completar el registro
- Debe haber una validación que indique cuando se considere al mail ingresado como inválido que será cuando:
  No posea el símbolo de '@', o que el símoblo '@' sea el carácter con el que inicie o finalice el mail
- Debe haber una validación indicando cuando la contraseña ingresada no cumple un mínimo de 8 carácteres
- Debe haber una validación que indique cuando la contraseña ingresada no cumple con la regla de contener al menos una minúscula, una mayúscula y un número
- Debe haber una validación indicando que no se puede realizar un registro si no se verifico anteriormente el negocio asociado al usuario a registrarse 
- Debe haber un mensaje de error visible al usuario cuando intenta registrarse con un email ya utilizado por un usuario anteriormente
- Debe haber un mensaje tras finalizar el registro que indique al usuario que se registró exitosamente.

***

### Caso de uso 5 - Aceptar o rechazar postulantes
**Como:** usuario a revisar CVs en mis ofertas<br/>
**Quiero:** poder marcar los CVs recibidos según mi opinión br/>
**Para:** saber en futuras sesiones mi consideración previa sobre cada CV

**Criterios de aceptación**
- En el visor de curriculums de la página de perfil del ofertante debajo de cada CV expuesto debe haber dos botones posibles a presionar
- El botón de la derecha debe ser para indicar que el CV correspondiente se encuentra en consideración para el puesto
- El botón izquierdo debe ser para indicar que el CV correspondiente ya no se tendrá en cuenta para el puesto sobre el que fue postulado.
- Solo debe ser posible presionar uno de los botones, y tras presionar cualquiera de los dos botones ambos deben quedar inhabilitados
- Tras ser presionado cualquiera de los dos botones el reborde del CV asociado debe cambiar de color acorde a la acción realizada, verde si se tendrá en cuenta en el futuro y rojo en el caso contrario
- Tras presionarse uno de los botones el usuario que realizó la postulación con dicho CV debe recibir una notificación, indicando si lo tendrán en cuenta para la oferta o si en caso contrario ya no se tendrá en cuenta su postulación

**Mock-up**

<img width="684" height="480" alt="cv aceptado, rechazado" src="https://github.com/user-attachments/assets/3250b0d3-b7fa-4d54-96e4-25c3188a4dd0" />


***

### Caso de uso 6 - Mejoras de UX en página de Login
**Como:** usuario nuevo de la página<br/>
**Quiero:** una página inicial informativa sobre la aplicación<br/>
**Para:** saber con la información proporcionada de que se trata la página

**Criterios de aceptación**
- Debe encontrarse en logo y nombre de la aplicación en la parte superior de la página
- Debe poder accederse al formulario de registro como postulante desde la página de login
- Debe haber un acceso al formulario de registro como ofertante desde la página de login
- Debe incluirse un sector adicional informativo sobre las posibles acciones a realizar en la aplicación
***

### Caso de uso 7 - Mejoras de UX para la gestión de CVs
**Como: usuario de la aplicación** <br/>
**Quiero:** visualizar el nombre de un CV y si este es mi favorito en el modal de visualización<br/>
**Para:** tener mas facilidades a la hora de administrar y visualizar los CV

**Criterios de aceptación**
- En el modal de visualización de CV se muestra el nombre del archivo en la parte superior
- En el modal de visualización de CV se muestra si el mismo esta seteado como favorito o no
- En el modal de visualización de CV se puede setear el mismo como favorito haciendo clic sobre el icono, si este no es favorito
- Se agregan leyendas al hacer hover sobre todos los botones del modal de visualización de CV
- Al hacer hover sobre el icono de carga, se muestra una leyenda que aclare que solo pueden subirse archivos PDF
- Para el modal de visualización de CV desde el perfil del Ofertante, se omite el botón de favorito

***
## Decisiones tomadas durante el sprint

* Como primera iteración y un poco con dudas entre una página de registro aparte del login y una versión con ambos formularios visibles al usuario en una página, se optó por la segunda opción. Tras el feedback recibido durante el primer checkpoint del sprint se comprendió que no fue una decisión acertada y con fundamentos, por lo que se tomó la decisión de añadir una solapa en la página de login para intercambiar entre el formulario de login y de registro.

* Otra de los puntos destacados durante la checkpoint fue el registro del ofertante y que debido a sus caracteristicas y por una cuestión de seguridad debería poseer un registro más especifico y por tanto no podría compartir el mismo espacio que el registro convencional. Por ende se realizo una separación entre ambos registros, con un formulario y una página especifica para el registro que puede accederse desde la página de login inicial.

* Debido al imprevisto de la nueva funcionalidad para el registro del ofertante, se optó por solo implementar las bases para lo que podría ser una futura validación de empresas en un futuro sprint debido a la dificultades que podian recaer sin una mejor consideración de las posibles implementaciones.

* Debido a la cantidad de ataques supply-chain en npm, decidimos manejar las librerias de Node utilizando pnpm para tener una capa adicional de seguridad. Este reemplaza a npm como manejador de paquetes y agrega opciones por defecto que impiden la ejecucion de codigo arbitrario durante preinstall o postinstall de librerias
