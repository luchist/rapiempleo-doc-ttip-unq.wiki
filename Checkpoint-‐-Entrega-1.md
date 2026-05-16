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

### Caso de uso 4 -

## Decisiones tomadas durante el sprint