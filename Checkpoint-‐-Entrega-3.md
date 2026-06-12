## Nuevas funcionalidades de este sprint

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

### Caso de uso 3 -
**Como:** <br/>
**Quiero:** <br/>
**Para:** 

**Criterios de aceptación**
- 
- 
- 

***

### Caso de uso 4 -
**Como:** <br/>
**Quiero:** <br/>
**Para:** 

**Criterios de aceptación**
- 
- 
- 


## Decisiones tomadas durante el sprint

- Como parte de la creacion de Ofertas, se agrego un editor de markdown a traves de la libreria [react-md-editor](https://github.com/uiwjs/react-md-editor). Se optó por esta solucion al tener minimas dependencias, ser estable y estar en desarrollo activo. La libreria ofrece cierto grado de customizacion de la toolbar, modo preview y sanitizacion de inputs a traves de [rehype-sanitize](https://github.com/rehypejs/rehype-sanitize)

- Como parte del setup de CI para los repositorio frontend se agregaron pasos de build, audit y lint.

- Como parte del setup de CI para el repositorio backend, se agregaron pasos de build, test y chequeos de Kotlin con [Detekt](https://detekt.dev/)