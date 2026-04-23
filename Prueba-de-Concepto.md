## Nuevas funcionalidades

Durante el desarrollo de este sprint se planteo incorporar las que serían las funcionalidades principales que los usuario tendrían en una primera instancia al acceder a la página principal

1. Búsqueda avanzada sobre las ofertas disponibles
1. Postulación de un usario a una oferta
1. Visitar perfil de usuario ofertante

***
### Caso de uso 1

Como: usuario en busca de trabajo <br/>
Quiero: realizar búsquedas avanzadas sobre las ofertas de trabajo <br/>
Para: solo visualizar las ofertas que sean acorde a mis preferencias

**Criterios de Aceptación:**
* Realizar búsquedas por cualquiera de los siguientes parámetros: Ubicación, Modadalidad, Título o Empresa
* Se pueden realizar búsquedas utilizando cualquier combinación posible de los parámetros
* La forma de ralizar búsquedas avanzadas será mediante el uso de palabras claves seguidas del texto correspondiente a la búsqueda.
* Deberá haber una guía de como se debe redactar una búsqueda avanzada
* Debe ser posible solo usar una parte del texto para la búsqueda para los parámetros Ubicación, Título y Empresa
* Debe indicarse cuando no hay ofertas disponibles tras la búsqueda
***

### Caso de uso 2

Como: usuario en busca de trabajo <br/>
Quiero: realizar una postulación en la oferta deseada <br/>
Para: indicar al creador de la oferta que estoy interesado y que obtenga mi CV

**Criterios de Aceptación:**
* Dentro de cada vista en detalle de una oferta debe haber un botón para realizar la postulación a la oferta
* Una vez realizada una postulación con el botón, este debe quedar inhabilitado informando que no es posible volver a postularse en la misma oferta
* Tras la postulación, el usuario que creo la oferta debe recibir una notificación en su perfil indicando que hay una nueva postulación en su oferta
* Por otro lado, debe quedar constancia de la relación entre la oferta y el postulado para que dicho usuario pueda consultar las ofertas en que se postulo y organizarlas en un futuro.
***

### Caso de uso 3

Como: usuario en busca de contratar <br/>
Quiero: acceder a un perfil propio <br/>
Para: revisar en cualquier momento mis ofertas creadas y si hubo alguna nueva postulación en dicho perfil

**Criterios de Aceptación:**
* En el perfil del ofertante es donde será posible visualizar las ofertas creadas por el mismo en forma resumida y en lista
* Tras acceder al perfil habrá una sección donde se encontrarán las notificaciones de nuevas postulaciones sobre las ofertas
* En el mismo perfil y junto a la sección de ofertas creadas debe haber un botón para optar por crear una nueva oferta
***

## Diagrama de arquitectura

Para el diagrama se optó por enseñar la funcionalidad que involucra mas movimiento entre las tres capas (FrontEnd, BackEnd y Base de datos) al incluir las tres entidades mas importantes en el proyecto las cuales son el usuario ofertante, una oferta creada por ese mismo usuario y el usuario que se postula en la oferta.

<img width="2010" height="2130" alt="Diagrama de clases bastante final" src="https://github.com/user-attachments/assets/67c84775-8e0a-4116-916b-7a4e66f752ac" />
