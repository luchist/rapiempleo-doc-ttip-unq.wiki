## Nuevas funcionalidades planteadas
Para el primer sprint tras la prueba de concepto se priorizo la separación de los perfiles de los dos tipos de usuario de nuestra aplicación, a la vez de implementar las acciones iniciales a realizar por los mismos. Se concluyo que las principales actividades a realizar por el usuario Postulante es acceder a su perfil, guardar sus curriculums, y realizar postulaciones en las ofertas con dichos CVs, y por parte del usuario Ofertante sus acciones serían acceder a su perfil y visualizar los CVs de los usuarios que realizaron a sus ofertas ya creadas.

Como una funcionalidad adicional se incorporó las notificaciones para ambos tipos de usuarios:
* En Ofertante: Recibe una notificación cada vez que se realiza una postulación en una oferta propia
* En Postulante: Recibe una notificación cuando su CV es visto por primera vez por parte del usuario que creo la oferta en la cual se postulo
Por último se añadió la pestaña de tablero para el usuario Postulante en la cual visualizar el estado de las ofertas en las que realizó una postulación.

## Casos de uso

### Caso de uso 1 - Perfil de usuario postulante
**Como:** usuario en busca de empleo <br/>
**Quiero:** un perfil propio <br/>
**Para:** guardar mis curriculums a usar en postulaciones y visualizar mis ofertas favoritas

**Criterios de aceptación**
* En la cabecera debe haber un apartado para un icono de usuario junto a su nombre
* Debe haber una sección dedicada a mis preferencias donde estará descrito el tipo de trabajo en búsqueda
* Debe haber una sección dedicada al guardado de mis CVs en la parte superior del perfil 
* Debe haber una sección dedicada a las ofertas a guardar como favoritas en la parte inferior del perfil

**Mock-up**

<img width="987" height="524" alt="Perfil postulante" src="https://github.com/user-attachments/assets/63d0b0db-b400-4487-971c-75bd4bebb8b9" />

***

### Caso de uso 2 - Guardar un CV en perfil de usuario
**Como:** usuario en busca de empleo <br/>
**Quiero:** guardar mi cv en formato de pdf <br/>
**Para:** enviar mis cvs guardados a las ofertas a postularme

**Criterios de aceptación**
* Debe poder guardarse hasta 4 curriculums en el perfil del usuario
* Al hacer click en la sección dedica a los cvs, se debe abrir una ventana de subida de archivos para seleccionar el CV en formato pdf a subir
* Al hacer click sobre un CV guardado se debe poder visualizar el archivo mediante un modal

***

### Caso de uso 3 - Seleccionar un CV por defecto
**Como:** usuario en busca de empleo <br/>
**Quiero:** seleccionar uno de mis CVs guardados como por defecto <br/>
**Para:** que solo el cv seleccionado sea usado en mis postulaciones futuras

**Criterios de aceptación**
* Cada CV guardado en la sección correspondiente debe poseer un botón con una estrella que al presionarse convierte al CV seleccionado
como por defecto
* Se debe indicar cual es el CV por defecto con un boton con un icono de estrella iluminado
* En caso de solo guardar un CV, el mismo se marcará como por defecto en el perfil del usuario

***

### Caso de uso 4 - Login de usuario
**Como:** usuario de la aplicación <br/>
**Quiero:** realizar un logueo a mi cuenta en la página <br/>
**Para:** acceder a mi perfil propio y a las acciones correspondientes al usuario

**Criterios de aceptación**
* Debe haber una página de Login con un formulario a rellenar de email y contraseña
* Los campos deben dar un aviso al usuario en caso de dejarlos en blanco
* Debe indicar un mensaje de error en caso de que el email ingresado no corresponda a una cuenta ya registrada
* Debe indicar un mensaje de error en caso de que la contraseña ingresada no corresponda con el email ingresado

***

### Caso de uso 5 - Visualizar las postulaciones realizadas 
**Como:** usuario ofertante <br/>
**Quiero:** revisar los CV de los usuarios que se postularon a mis ofertas <br/>
**Para:** informarme de los postulantes interesados en mi oferta de trabajo

**Criterios de aceptación**
* Debe haber una sección dedicada a la revisión de los CVs de postulantes indicando al usuario como acceder los Curriculums
correspondientes a cada oferta
* Debe haber una sección dedicada a las ofertas creadas por el usuario ofertante
* Al colocar el mouse sobre una oferta se abre un panel con varios botones a disposición del usuario : 
Uno de los botones permite al usuario revisar la oferta seleccionada en detalle
Y Otro botón abre la sección de visualización de CVs de la oferta seleccionada
* Al seleccionar una postulación en la sección correspondientes a los curriculums se abre un modal con el CV utilizado al realizar al postulación

**Mock-Up**
Primera iteración de la página del ofertante, durante el sprint se tomo la decisión de desplazar las notificaciones del perfil dejando solo el visor de postulaciones en la sector izquierdo de la página.

<img width="631" height="429" alt="OfertantePagina" src="https://github.com/user-attachments/assets/c5e11679-3f98-468b-9ab6-23722b9df1af" />

***

### Caso de uso 6 - Vista de Board con estados de Postulaciones

**Como:** usuario en busca de empleo <br/>
**Quiero:** tener acceso a una vista de tablero <br/>
**Para:** ver el estado de mis postulaciones realizadas

**Criterios de aceptación**
* Se muestran 5 columnas con diferentes estados de Ofertas
* Las ofertas se agrupan segun su estado
* Se muestran cards para cada oferta mostrando el titulo, empresa, modalidad y rango de salario ofrecido

***

### Caso de uso 7 - Notificaciones a usuario Ofertante

**Como:** usuario ofertante <br />
**Quiero:** tener una sección dedicada para mis notificaciones <br/>
**Para:** tener una seccion centralizada y fácil de ubicar para revisar las últimas notificaciones disponibles

**Criterios de aceptación**
* Dicho sector debe tener un scroll para subir y bajar viendo todas las notificaciones
* Cada notificación se puede eliminar de la lista por parte del usuario
* Las notificaciones a recibir son de postulaciones hechas a mis ofertas

***

### Caso de uso 8 - Notificaciones a usuario Postulante

**Como:** usuario en busca de trabajo <br />
**Quiero:** ver una notificacion cuando un Ofertante revisa mi CV <br/>
**Para:** tener avances de mi postulacion

**Criterios de aceptación**
* Se muestra una notificacion cuando el dueño de la Oferta ve el CV asociado a mi Postulacion
* Las notificaciones se muestran en un panel abierto en el sidebar
* Cada notificación se puede eliminar de la lista por parte del usuario

***
## Decisiones tomadas durante el sprint

- Pasamos por varias iteraciones para el perfil del Ofertante, como se puede ver en el mockup, pero al final optamos por separar las Notificaciones
del perfil y mostrarlas directamente en el sidebar. Esto nos ayudo tambien al implementar las notificaciones para el Postulante reutilizando el mismo
componente.

- En un principio pensamos almacenar los archivos PDF directamente en nuestra base de datos MySQL, pero al experimentar problemas en la implementacion optamos
por almacenarlos en el filesystem y en nuestra base de datos guardar los paths a los mismos.
Esto ultimo llevo a que realizaramos mas chequeos y validaciones sobre el acceso a los archivos, que agrego algo de complejidad.

- De momento, decidimos bloquear el acceso de archivos para Postulantes que no sean el mismo que subio el archivo y permitimos el acceso para Ofertantes, ya que
este necesita acceder a la lista de CVs de las Ofertas.

- Para visualizar los curriculum, solo estamos tomando como validos archivos PDF que podemos mostrar en un modal usando la libreria react-pdf.
Agregamos varios tipos de validaciones para garantizar que no se puedan subir otros tipos de archivos.

- Para la nueva vista de Tablero, durante la planning optamos por realizar una implementacion basica mostrando las columnas de estado y que al postularse, estas se agreguen
con estado "Aceptado", sin posibilidad de cambiar los estados de postulaciones para este sprint.
Para poder visualizar algunas postulaciones con diferentes estados, estamos cargando postulaciones usando un initializer.

- Por ultimo, tomamos como regla de negocio que un usuario solo puede tener uno de los dos roles con su email registrado.