## Nuevas funcionalidades de este sprint
Para el último sprint del proyecto y para cerrar la aplicación se decidió que el enfoque fueran funcionalidades que terminen de complementar las acciones del usuario que fueron implementadas anteriormente en sprints previos. De tal forma, para el usuario ofertante se agrega la posibilidad de eliminar CVs recibidos en sus ofertas, de guardar CVs recibidos de forma que posea una sección con los CVs guardados independientemente de la oferta, y por último la capacidad de cerrar ofertas creadas por el mismo, deshabilitandolas de futuras búsquedas de otros usuarios.
En cuanto a la apariencia del perfil del usuario ofertante, se realizaron los siguientes cambios para que posea una vista mas acorde al resto de páginas: 
- Agregar paginación para las ofertas creatas por el usuario
- Eliminar los colores saturados muy predominantes de la cabecera del perfil
- Incorporar una sección para los CVs guardados y otra sección para los CVs ya procesados por el usuario

Por el lado del usuario postulante, se incorporó la posible edición del campo de 'Mis preferencias' de su perfil a forma de indicar el trabajo deseado a la aplicación y realizar una búsqueda por IA con dicha descripción.

Otra incorporación a la aplicación fue el agregado de alerta de errores en diversas páginas a forma de informar al usuario si hubo un error al ingresar a una página o su acción realizada es inválida. También se planteó agregar alertas de confirmación para determinadas acciones del usuario de modo que tenga que realizar una segunda confirmación de la misma debido al peso de la acción como puede ser el borrado de un CV o la creación de una oferta.

Por último, se decidió incorporar al sprint funcionalidades/carácteristicas a la aplicación que fueron remarcadas como feedback durante su desarrollo y que consideramos de gran importancia:
- Testeo end to end desde del lado front-end de la aplicación
- Modo de visualización claro para la aplicación
- Incorporación de tecnología elastic-search para las búsquedas de ofertas en la página principal

## Casos de uso abordados

### Caso de uso 1 - Alertas de error
**Como:** usuario de la aplicación<br/>
**Quiero:** estar informado de cuando ocurre un error<br/>
**Para:** conocer si es un error debido a mis acciones

**Criterios de aceptación**
- Las alertas se muestran en la esquina superior derecha siguiendo el estilo visual de la pagina en caso de errores dentro de los perfiles de usuarios o creación de ofertas
- Se muestra una alerta si se encuentra un error al postularme a una oferta
- Se muestra una alerta al recibir un error al subir un CV
- Se muestra una alerta al recibir un error al abrir un CV
- Se muestra una alerta si se encuentra un error al subir una imagen de perfil
- Se muestra una alerta si se encuentra un error al setear un Cv como favorito
- Se muestra una alerta si se intenta guardar un CV repetido como ofertante
- Se muestra una alerta si hay un error al eliminar un CV 
- Se muestra una alerta si no pudo actualizarse las preferencias como postulante
- En la creación de una oferta, se muestra un error correspondiente si se sube un archivo distinto a md o un md inválido
- Se muestra una alerta en el centro superior si se encuentra un error al abrir el detalle de una oferta
 
*** 

### Caso de uso 2 - Alertas de confirmación
**Como:** usuario de la aplicación<br/>
**Quiero:** <br/>
**Para:** 

**Criterios de aceptación**
- 
- 
- 

***

### Caso de uso 3 - 
**Como:** <br/>
**Quiero:** <br/>
**Para:** 

**Criterios de aceptación**
- 

***



## Decisiones tomadas durante el sprint

- 