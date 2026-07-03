## Nuevas funcionalidades de este sprint

Para este sprint decidimos incluir el desarrollo de una funcionalidad que si bien se consideraba fundamental para la aplicación, no planteamos incluirla hasta llegado a este punto ya habiendo investigado todo lo que contendría dicho elemento, siendo esta la 'Creación de una nueva oferta'.

Debido a la extensión de dicha funcionalidad, se planteo repartir el desarrollo de forma que uno de los integrantes se pueda centrar únicamente en la función previamente dicha mientras el otro intergrante se enfoca en funcionalidades de una prioridad menor pero importantes para el usuario.

Por tanto, en el desarrollo de este sprint se incluyo a su vez la posibilidad del usuario postulante de agregar o quitar ofertas favoritas que se pueden visualizar desde su perfil, el borrado de CVs subidos del postulante a forma de permitir liberar un spot para los curriculums y subir uno nuevo. Como añadido se decidió incorporar como tarea mejoras de UXs comentadas durante el feedback para la página del perfil del ofertante a modo de obtener una mayor cohesión entre todos los elementos.

Por último, para ambos repositorios se planteó incorporar el CI automático.



## Casos de uso abordados

### Caso de uso 1 - Página de Creación de Oferta
**Como:** Usuario Ofertante <br/>
**Quiero:** Tener una pantalla de creacion de Oferta <br/>
**Para:** informar y ofrecer un nuevo puesto de trabajo abierto en la empresa asociada a mi

**Criterios de aceptación**
- Se accede a la pantalla de creacion de Oferta desde un botón en el perfil de Ofertante
- Campos de titulo, empresa, rango salarial, modalidad, ubicacion, descripcion
- Empresa se deriva de la empresa asociada al Ofertante y no puede cambiarse
- Modalidad ofrece un dropdown de los valores: Presencial, Remoto, Hibrido
- Descripcion tiene un maximo de 5000 caracteres y acepta formato markdown (.md)
- Se debe ofrecer un editor de markdown para el campo Descripcion
- Se valida el input del usuario ante SQL injection y similares
- Se valida campos no son nulos y el rango salarial es permitido (sueldo minimo <= sueldo maximo)
- Se valida el usuario Ofertante tiene los niveles de acceso necesarios
- Unit test de la feature implementada
 
*** 

### Caso de uso 2 - Subir un archivo markdown al editar una Oferta
**Como:** Usuario Ofertante <br/>
**Quiero:** Tener la posibilidad de subir un archivo markdown al crear una Oferta <br/>
**Para:** agilizar el proceso de creacion de Ofertas

**Criterios de aceptación**
- Se agrega un boton en el toolbar del editor markdown con un icono de “subir archivo”
- El boton debe tener un tooltip y aria-label “Cargar archivo .md“
- Al hacer clic sobre el boton se abre una pantalla de seleccion de archivos con un filtro para archivos markdown (.md)
- Al seleccionar un archivo markdown, este se muestra automaticamente sobre el editor, reemplazando el contenido previo
- Se puede proceder a editar el contenido mostrado en el editor normalmente, o hacer vista previa del mismo
- Si se selecciona un archivo que no es markdown, se muestra un mensaje de error “Solo se permiten archivos .md“
- Se debe sanitizar el input ante posible SQL injection o similares

***

### Caso de uso 3 - Agregar y quitar favoritos
**Como:** usuario postulante<br/>
**Quiero:** marcar ofertas vistas como favoritas<br/>
**Para:** tener una marca distintiva sobre las ofertas interesantes para mi y visualizarlas en otra sección

**Criterios de aceptación**
- En la página principal de la aplicación, en cada tarjeta de oferta a visualizar debe haber un botón en la esquina inferior con forma de corazón que indica si es una oferta favorita o no
- El botón con icono de corazón será visible con solo el contorno si no esta marcado como favorito, y se verá el corazón relleno del color escogido cuando la oferta este marcada como favorita.
- Los usuarios ofertantes no serán capaces de ver el ícono para marcar como favorito ni marcar las ofertas como favoritas

***

### Caso de uso 4 - Ver ofertas favoritas en perfil
**Como:** usuario postulante<br/>
**Quiero:** visualizar todas mis ofertas favoritas<br/>
**Para:** tener todas las ofertas marcadas en un solo punto y poder revisarlas

**Criterios de aceptación**
- Debe haber una sección de visualización de ofertas favoritas en la parte inferior del perfil de postulante
- Cuando no hay ofertas marcadas como favoritas se debe ver un mock-up en dicho sector enseñando como se visualizarán las ofertas favoritas de forma horizontal
- Las ofertas marcadas como favoritas se verán con un formato de carta resumida en el sector de favoritos incluyendo los siguientes datos a visualizar: título, compañía, modalidad de trabajo, salario mínimo, salario máximo y el ícono de favorito
- Al hacer click en una de las cartas el usuario entra a la página de la oferta seleccionada en detalle
- El ícono de favorito en la carta es un botón que al ser presionado elimina la oferta como favorita eliminandola a su vez de su lista de favoritos.
- Por debajo de las ofertas favoritas debe haber dos flechas, una en el extremo izquierdo y otra en el extremo derecho permitiendo al usuario mover el slide de ofertas a la izquierda y derecha respectivamente

***

### Caso de uso 5 - Mejoras de UX en perfil de ofertante
**Como:** usuario ofertante<br/>
**Quiero:** <br/>
**Para:** tener una mayor cohesión entre todos los elementos de mi perfil

**Criterios de aceptación**
- Imagen de perfil alineada con el nombre de usuario y la empresa
- Debe reemplazarse la representación de un CV en el visor del Ofertante por un SVG correspondiente 
- Botones de aceptar y rechazar CV deben seguir el mismo estilo visual que la página del ofertante

***

### Caso de uso 6 - Eliminar CV 
**Como:** usuario postulante<br/>
**Quiero:** eliminar mis cvs subidos a mi perfil<br/>
**Para:** liberar uno de los slots para CVs y subir uno nuevo

**Criterios de aceptación**
- En cada slot con un cv asociado debe haber un botón en la esquina con un ícono de una cruz
- Al presionar el botón el slot debe liberarse automáticamente y eliminar el CV del secotr de slots.
- Si el CV eliminado era el marcado como favorito, queda como favorito el primer CV disponible de los restantes.
- En caso de solo haber un CV al momento de eliminarlo, no queda ningún CV como favorito para el usuario


## Decisiones tomadas durante el sprint

- Como parte de la creacion de Ofertas, se agrego un editor de markdown a traves de la libreria [react-md-editor](https://github.com/uiwjs/react-md-editor). Se optó por esta solucion al tener minimas dependencias, ser estable y estar en desarrollo activo. La libreria ofrece cierto grado de customizacion de la toolbar, modo preview y sanitizacion de inputs a traves de [rehype-sanitize](https://github.com/rehypejs/rehype-sanitize)

- Como parte del setup de CI para los repositorio frontend se agregaron pasos de build, audit y lint.

- Como parte del setup de CI para el repositorio backend, se agregaron pasos de build, test y chequeos de Kotlin con [Detekt](https://detekt.dev/)