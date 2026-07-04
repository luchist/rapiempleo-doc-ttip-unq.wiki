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
**Quiero:** una confirmación para acciones sin deshacer<br/>
**Para:** evitar posibles acciones a realizar por accidente

**Criterios de aceptación**
- Alertas se muestran en el centro de la pantalla siguiendo el estilo visual de la pagina
- Debe aparacer un cartel indicando la acción que esta a punto de realizar y dos botones para indicar si se acepta la acción o se decide cancelar
- Se muestra una alerta de confirmacion al realizar una postulacion
- Se muestra una alerta de confirmacion al intentar eliminar un CV
- Se muestra un mensaje de confirmacion al crear una oferta nueva

***

### Caso de uso 3 - Edición de preferencias
**Como:** usuario postulante<br/>
**Quiero:** editar la sección de 'Mis preferencias' de mi perfil<br/>
**Para:** cambiar los parámetros de búsqueda al realizar futuras búsquedas por IA

**Criterios de aceptación**
- Debe haber un botón en la esquina superior del campo de 'Mis preferencias' que active la edición del campo de preferencias
- El botón debe cambiar de texto para indicar que con dicho botón se debe guiardar los cambios realizados al campo de mis preferencias
- El campo solo admite una capacidad máxima de 255 carácteres.

***

### Caso de uso 4 - Cerrar ofertas
**Como:** usuario ofertante<br/>
**Quiero:** dar por finalizada momentáneamente una oferta creada por mi<br/>
**Para:** que la oferta no sea visible para nuevos usuarios y no recibir nuevas postulaciones

**Criterios de aceptación**
- Debe haber un botón en cada oferta creada que cambie el estado de la oferta a cerrado con un ícono representativo de la acción
- Debe haber una etiqueta de 'Cerrada' en dicha oferta cerrada para distinguirla del resto de ofertas creadas
- Las ofertas cerradas no serán visibles en las búsquedas de ofertas para todos los usuarios 
- La oferta cerrada puede volver a abrirse presionando el mismo botón de nuevo
- Si un usuario pone de favorita una oferta que es cerrada posteriormente, debe haber una etiqueta indicando que esta cerrada y no podrá realizarse una postulación en la misma

***

### Caso de uso 5 - Sección de CVs procesados
**Como:** usuario ofertante<br/>
**Quiero:** una sección dedicada a los CVs recien recibidos y los CVs procesados<br/>
**Para:** que ambos tipos de CVs esten separados y sea mas simple visualizarlos

**Criterios de aceptación**
- Para acceder a la sección de pendientes a ver o a los CVs procesados se debe utilizar una solapa en la parte superior del visor de CVs para cada sección
- La sección de pendientes a ver solo contiene a los CVs que todavía no han pasado por la acción de rechazar postulación o considerar postulación
- La sección de ya procesados contendrá los CVs que hayan pasado por la selección de una de las acciones posibles

***

### Caso de uso 6 - Guardar y eliminar CVs de postulaciones
**Como:** usuario ofertante<br/>
**Quiero:** poder eliminar CVs recibidos o resguardarlos en un sector aparte<br/>
**Para:** tener un registro aparte de los cv que me interesen y descartar los que no me interese mantener

**Criterios de aceptación**
- Debe haber un botón con un ícono representativo para eliminar el CV deseado
- La oferta debe dejar de aparecer en la oferta asociada pero puede aparecer en ofertas distintas donde se realizó la postulación
- Debe haber un botón con el ícono representativo para guardar el CV deseado
- Los dos botones deben aparecer cuando se realizó la primera acción de aceptar o rechazar el CV en la postulación realizada
- Al guardar los CVs deben ser visibles para el ofertante en otra sección que no este atada a ninguna oferta
- Los CVs guardados en la sección aparte pueden ser abiertos o ser eliminados sin importar si fue eliminado de la oferta asociada o no

***

### Caso de uso 7 - Testeo e2e para la postulación
**Como:** desarrollador<br/>
**Quiero:** comprobar la funcionalidad de postulación del lado del frontend<br/>
**Para:** tener una mayor seguridad al implementar futuras features

**Criterios de aceptación**
- El test debe interactuar con los elementos de la UI de la app
- El test debe ser repetible
- Se debe loguear con un usuario Postulante, ir a la Home y realizar varias postulaciones

***

### Caso de uso 8 - Modo claro para la aplicación
**Como:** usuario de la aplicación<br/>
**Quiero:** una vista de la aplicación con colores claros<br/>
**Para:** poder cambiar los colores de la aplicación según mi preferencia

**Criterios de aceptación**
- Debe haber una botonera que permita al usuario el cambio entre modo claro y oscuro
- El fondo deberá ser de color blanco
- Los usos de color naranja en la página se reemplazan por el color azul
- Los usos de color aquamarine en la página se reemplazan por el color celeste

***

### Caso de uso 9 - Búsqueda de ofertas agilizada
**Como:** usuario postulante<br/>
**Quiero:** realizar búsquedas sin hacer uso de palabras claves para cada campo<br/>
**Para:** poder realizar busquedas de ofertas de manera sencilla

**Criterios de aceptación**
- No se muestran las keywords debajo de la barra
- La busqueda se hace utilizando busqueda de texto (sin keywords) incluyendo las descripciones
- Los resultados se ordenan de acuerdo a la relevancia de busqueda
- La busqueda se realiza en un tiempo acorde

***

## Decisiones tomadas durante el sprint

- Para incorporar los dos tipos de alertas a la aplicación buscamos posibles librerias que ofrezcan una alerta de fácil modificación e implementación, por lo que optamos por utilizar la libreria de '/material/Alert' por parte de '@mui', o sin abreviar 'Material UI'

- Para el testeo end to end, utilizamos Playwright con la integracion a agentes de Playwright MCP. Esto permitio definir rapidamente multiple escenarios de testeo basados en las funcionalidades implementadas, como asi tambien permitio actualizar rapidamente los tests luego de hacer cambios como incluir alertas de confirmacion, entre otras cosas, pudiendo aprovechar el framework.