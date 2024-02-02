# Trabajo consulta
Estudiante: Jean Daniel Villavicencio
## Programación Reactiva

La programación reactiva es un paradigma de programación orientado en el flujo de datos infinitos o finitos, de manera asíncrona[5]. Este enfoque se centra en los datos y la ejecución asíncrona de las operaciones que se realizan sobre ellos[1]. Algunas características principales de la programación reactiva incluyen:

- **Ejecución asíncrona**: Los programas reactivos ejecutan operaciones de manera asíncrona, lo que permite una mejor experiencia de usuario y un mejor rendimiento del código[1].

- **Responsividad**: Los sistemas reactivos son altamente tolerantes a los fallos y pueden expandirse de acuerdo con su utilización, gracias a la elasticidad que les permite añadir o eliminar nodos según sea necesario[2].

- **Reactividad**: Los sistemas reactivos pueden reaccionar a variaciones en la carga de trabajo y a cambios en la condición de los sistemas, lo que les permite adaptarse a diferentes situaciones y mantener una calidad consistente en el servicio[2].

Algunos ejemplos de plataformas y lenguajes que permiten desarrollar aplicaciones reactivas incluyen React, Angular, Vue, Spring Webflux y Spring Data R2DBC[1][4]. Estas herramientas proporcionan mecanismos para manejar la programación reactiva y facilitar la construcción de aplicaciones que se adaptan a las necesidades cambiantes y los cambios en los sistemas.

La programación reactiva se basa en el patrón Observer, que permite a los objetos observar y responder a los cambios en otros objetos[3]. Este patrón se utiliza para crear flujos de datos que pueden ser observados y manipulados de manera asíncrona. Los flujos de datos se pueden transformar y combinar para crear flujos más complejos, lo que permite a los desarrolladores crear aplicaciones reactivas más sofisticadas.

En resumen, la programación reactiva es un enfoque innovador que ha transformado la forma en que se desarrollan aplicaciones móviles y web. Este enfoque se centra en los datos y la ejecución asíncrona de las operaciones que se realizan sobre ellos, lo que permite una mejor experiencia de usuario y un mejor rendimiento del código. Además, los sistemas reactivos son altamente tolerantes a los fallos y pueden adaptarse a diferentes situaciones, lo que les permite mantener una calidad consistente en el servicio.

Bibliograafía:
 
[1] https://github.com/javiervelezreyes/charlas.html5-spain.arquitecturas-reactivas

[2] https://github.com/codeandcoke/java-reactiva

[3] https://www.paradigmadigital.com/dev/programacion-reactiva-spring-webflux-spring-data/

[4] https://www.3androides.com/actualidad/281-que-es-la-programacion-reactiva



## Manifiesto Reactivo 

El Manifiesto Reactivo es un documento que establece los principios fundamentales para el desarrollo de sistemas reactivos. Se centra en la construcción de aplicaciones que sean resilientes, escalables y orientadas a mensajes. Estos principios incluyen la capacidad de responder a cambios en las condiciones del sistema, la elasticidad para manejar cargas de trabajo variables y la tolerancia a fallos. El Manifiesto Reactivo aboga por un enfoque basado en el intercambio de mensajes asíncronos y la gestión de la concurrencia. Además, promueve la transparencia en la comunicación entre los componentes del sistema y la capacidad de recuperación ante fallos. Este enfoque es especialmente relevante en el desarrollo de aplicaciones modernas, donde la reactividad y la capacidad de escalar son fundamentales para proporcionar una experiencia de usuario óptima.

El Manifiesto Reactivo se originó en el contexto de la programación reactiva, un paradigma de programación que se enfoca en la propagación de cambios y la gestión de flujos de datos. Este enfoque es ampliamente utilizado en el desarrollo de aplicaciones web, sistemas de tiempo real y entornos de procesamiento de eventos. Algunas de las tecnologías asociadas con la programación reactiva incluyen ReactiveX, Akka, Vert.x y Spring Reactor. Estas tecnologías proporcionan herramientas y marcos de trabajo para implementar los principios del Manifiesto Reactivo en aplicaciones reales.

En resumen, el Manifiesto Reactivo es un documento fundamental que establece los principios esenciales para el desarrollo de sistemas reactivos, los cuales son críticos en el contexto de las aplicaciones modernas que requieren reactividad, escalabilidad y resiliencia.

Bibliografía:

[1] https://www.semanticscholar.org/paper/54d062e73b6e2d4f60d1c61e1b16956dbb4e2355

[2] https://www.semanticscholar.org/paper/a8101d1bbe78811352bb0ff3fca115df46b2cf11

[3] https://www.semanticscholar.org/paper/79a4867da9690b4fb902df594739b746fbd629a8

[4] https://www.semanticscholar.org/paper/1de379f99b2a08487e01e69cc69ba13693f55549

[5] https://www.semanticscholar.org/paper/6c493dd19a6668d9c239484707bdf0394fa75cbe

El patrón Observer en la programación reactiva es un concepto fundamental en la arquitectura de sistemas reactivos. A continuación, se ampliará la información sobre el patrón Observer y su aplicación en la programación reactiva en un formato Wiki en GitHub:

## Patrón Observer

El patrón Observer es un patrón de diseño que se utiliza para establecer una relación de dependencia entre un sujeto (o "observable") y uno o varios observadores. Cuando el sujeto cambia, notifica a sus observadores, permitiéndoles así reaccionar a los cambios. En el contexto de la programación reactiva, este patrón es esencial para la propagación de cambios y la actualización de las interfaces de usuario en respuesta a eventos. Se implementa en numerosas marcos y bibliotecas de programación reactiva, como RxJava, Reactor y RxJS.

### Conceptos clave

- **Sujeto (Observable)**: Es la entidad que tiene datos y puede tener múltiples observadores. El sujeto se encarga de notificar a sus observadores cuando ocurre un cambio en sus datos.
- **Observador**: Es la entidad que se suscribe a un sujeto y recibe notificaciones cuando se producen cambios en los datos del sujeto. Los observadores pueden ser humanos (por ejemplo, usuarios de una interfaz de usuario) o sistemas (por ejemplo, componentes de un sistema de información).
- **Notificación**: Es el evento que el sujeto genera para informar a sus observadores sobre un cambio en sus datos.
- **Suscribir**: Es la acción que realiza un observador para indicar que desea recibir notificaciones del sujeto.
- **Desuscribir**: Es la acción que realiza un observador para indicar que ya no desea recibir notificaciones del sujeto.

### Implementación en la programación reactiva

En la programación reactiva, el patrón Observer se implementa a través de diferentes mecanismos y bibliotecas, dependiendo del lenguaje de programación y el enfoque adoptado. Algunos ejemplos de implementaciones incluyen:

1. **RxJava**: Es una biblioteca para la programación reactiva en Java que permite crear flujos de datos y propagar cambios utilizando el patrón Observer. Los observadores se suscriben a los flujos de datos y reciben notificaciones cuando ocurren cambios.

2. **Reactor**: Es un lenguaje de programación funcional para la programación reactiva que utiliza el patrón Observer para manejar la propagación de eventos y la actualización de las interfaces de usuario. Reactor se basa en la arquitectura de streams de funciones, lo que permite una expresión simple y concisa de flujos de datos y reacciones a eventos.

3. **RxJS**: Es una biblioteca de JavaScript para la programación reactiva que implementa el patrón Observer en el navegador. RxJS permite crear flujos de datos en JavaScript y propagar cambios utilizando observadores, suscribers y operadores.
Entonces podemos decir que el patrón Observer en la programación reactiva sirve y se utiliza para manejar flujos de datos, propagar cambios y reaccionar a eventos de manera eficiente y desacoplada.

Bibliografía:

[1] https://www.semanticscholar.org/paper/f31ba29967111c04d817ccce204cc5e01bcebd5f

[2] https://www.semanticscholar.org/paper/8f63df7c5a9581988278c5c49d0a34c98c1a90df

[3] https://www.semanticscholar.org/paper/cc3dd81d51eff36762ec5a828472e2e5494a6e04

[4] https://www.semanticscholar.org/paper/c68fff949ed74d697d8c8773f55c87a77812621e

[5] https://www.semanticscholar.org/paper/1598ea6141410c982cc81a9f5a6717c022b30ae7


## Ventajas Y Desventajas de la programación reactiva

La programación reactiva es un paradigma de programación que se centra en la propagación eficiente de cambios y la gestión de flujos de datos. A continuación, se amplía la información sobre las ventajas y desventajas de la programación reactiva:

## Ventajas

1. **Capacidad de manejar grandes cantidades de datos:**
   - La programación reactiva es especialmente eficiente para gestionar flujos de datos en tiempo real y grandes conjuntos de datos. Proporciona mecanismos para manejar de manera eficiente la información en constante cambio.

2. **Escalabilidad:**
   - La arquitectura reactiva está diseñada para escalar fácilmente, permitiendo que las aplicaciones gestionen un aumento en la carga de trabajo de manera eficiente. Esto es esencial en entornos donde se espera un crecimiento significativo.

3. **Capacidad de respuesta:**
   - Al permitir la gestión asincrónica de eventos, la programación reactiva puede mejorar la capacidad de respuesta de las aplicaciones, asegurando una experiencia de usuario más fluida y rápida.

4. **Capacidad de manejar eventos asincrónicos:**
   - La programación reactiva es especialmente útil para manejar eventos asincrónicos, como clics de usuarios, solicitudes de red y actualizaciones de bases de datos, facilitando la creación de sistemas altamente reactivos.

5. **Mejora de la eficiencia y calidad del código:**
   - La programación reactiva fomenta la creación de código más modular, mantenible y fácil de entender. Al adoptar patrones reactivos, los desarrolladores pueden escribir código más limpio y eficiente.

## Desventajas

1. **Complejidad de la programación reactiva:**
   - Implementar la programación reactiva puede ser complejo, especialmente para desarrolladores que no están familiarizados con los conceptos y patrones asociados. La adopción de nuevas técnicas y la comprensión de los flujos de datos reactivos pueden requerir tiempo y esfuerzo.

2. **Curva de aprendizaje empinada para algunos desarrolladores:**
   - Algunos desarrolladores pueden encontrar que la transición a la programación reactiva implica una curva de aprendizaje empinada, ya que implica un cambio en la forma de pensar y abordar el desarrollo de software. Esto puede afectar inicialmente la productividad del equipo.

La programación reactiva puede ser utilizada en diversos proyectos de software, como aplicaciones web y móviles, y puede mejorar la eficiencia y la calidad del código. Sin embargo, también es importante tener en cuenta las desventajas, como la complejidad y la curva de aprendizaje, para determinar si la programación reactiva es adecuada para un proyecto específico.

Bibliografía:
[1] https://www.semanticscholar.org/paper/ec93587e19d5f070872e2666aae4567fe8b26c3a
[2] https://www.semanticscholar.org/paper/3001d179d6259c905770ef4b8cc3933d13ea3d8a
[3] https://www.semanticscholar.org/paper/d3064bb5dfdde74329bea62458cb3048c69717bb
[4] https://www.semanticscholar.org/paper/e7ccc5b65d853f24277205ad569828b290f80a87
[5] https://www.semanticscholar.org/paper/4ef455dfae10b4bcc724d37cada66d593bf2768b


## Frameworks 

Los frameworks en la programación reactiva son herramientas que permiten a los programadores desarrollar aplicaciones event-driven de forma declarativa. Estos frameworks son utilizados tanto en el ámbito de lenguajes de programación reactiva como en sistemas distribuidos. Sin embargo, se ha argumentado que los enfoques actuales no son adecuados para implementar sistemas distribuidos reactivos, ya que dependen de puntos de coordinación centralizados y asumen la ausencia de fallos parciales en los sistemas que soportan[1].

Además, se ha investigado sobre los requisitos de los lenguajes de programación de agentes para la programación de robots autónomos, donde se menciona la necesidad de reactividad en tiempo real a eventos como uno de los requisitos clave[3].

En resumen, los frameworks en la programación reactiva son fundamentales para el desarrollo de aplicaciones event-driven, tanto en entornos de programación como en sistemas distribuidos. Sin embargo, es importante considerar los desafíos específicos que surgen al implementar sistemas distribuidos reactivos y asegurar que los frameworks utilizados sean adecuados para estas aplicaciones.

### Unipept Visualizations

El Unipept Visualizations es un paquete JavaScript que genera visualizaciones interactivas de datos cuantitativos tanto jerárquicos como no jerárquicos[1]. Este paquete proporciona cuatro visualizaciones diferentes: un sunburst, un treemap, un treeview y un heatmap. Cada visualización es completamente configurable, admite TypeScript y utiliza la excelente biblioteca D3.js[1].

El Unipept Visualizations está disponible para descargar en NPM: <https://npmjs.com/unipept-visualizations> y todos los códigos fuente están disponibles en GitHub bajo la licencia MIT: <https://github.com/unipept/unipept-visualizations>[1].

### QWiki

QWiki es una aproximación novedosa para integrar un portal wiki-like y un foro de preguntas y respuestas (QnA) en un único sitio web, buscando la unión de las prácticas de construcción colaborativa de conocimiento independientes[2]. La investigación experimental demuestra que QWiki ayuda en el proceso de adquisición y construcción de conocimiento[2]. El modelo propuesto resalta la importancia de la interacción entre un portal wiki-like y un foro de preguntas y respuestas[2].

### Agent Programming Languages

La investigación sobre los lenguajes de programación de agentes para la programación de robots autónomos ha identificado la necesidad de reactividad en tiempo real a eventos como uno de los requisitos clave[3].

### Sol Genomics Network

El Sol Genomics Network (SGN) es un proyecto de software abierto que desarrolla y mejora un complejo sistema para almacenar, integrar y analizar datos biológicos[4]. El SGN es una base de datos clade-orientada que contiene datos biológicos para especies en la Solanaceae y sus parientes cercanos, con tipos de datos que van desde cromosomas y genes a fenotipos y accesiones[4]. El SGN alberga varios mapas genómicos y secuencias, incluyendo un pre-lanzamiento del genoma de tomate (Solanum lycopersicum cv Heinz 1706)[4]. Un nuevo componente de transcriptoma ha sido agregado para almacenar datos de RNA-seq y microarray[4].

El SGN es un proyecto de software abierto, donde todos los códigos y trabajos de desarrollo están públicamente visibles en GitHub[4]. La arquitectura del SGN combina esquemas específicos de SGN y el esquema comunitario desarrollado Chado (<http://gmod.org/wiki/Chado>) para compatibilidad con otros sistemas de bases de datos genómicas[4]. El modelo de curación del SGN es comunidad-conduce, permitiendo a los investigadores agregar y editar información utilizando herramientas web sencillas[4]. Actualmente, más de cien anotadores de la comunidad ayudan a curar la base de datos[4]. El SGN puede accederse en <http://solgenomics.net/>[4].

Bibliografía:
[1] https://pubmed.ncbi.nlm.nih.gov/34390575/
[2] https://www.semanticscholar.org/paper/4ef455dfae10b4bcc724d37cada66d593bf2768b
[3] https://www.semanticscholar.org/paper/7bec4fe28e8ec8be4b9d73529d4cad96fc3180d0
[4] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3013765/

# Programación Reactiva

La **programación reactiva** es un paradigma de programación que se centra en la propagación automática de cambios y la gestión eficiente de eventos sobre un conjunto de datos, utilizando flujos de datos finitos o infinitos de manera asíncrona. Este enfoque es fundamental en el desarrollo de sistemas responsivos, resilientes y elásticos.

## Principios y características

La programación reactiva se basa en el **Reactive Manifesto**, que establece que los sistemas reactivos deben ser:

- **Responsivos**: proporcionar respuestas rápidas y consistentes ante las solicitudes de los usuarios.
- **Resilientes**: capaces de recuperarse automáticamente de fallos y errores sin comprometer la integridad del sistema.
- **Elásticos**: escalables y capaces de adaptarse dinámicamente a cambios en la carga de trabajo.

## Operadores y flujos de datos

En la programación reactiva, los operadores son funciones que permiten trabajar con flujos de datos de manera eficiente. Estos operadores incluyen:

- Operadores de **creación**: para generar flujos de datos.
- Operadores de **transformación**: para modificar o transformar los elementos de los flujos.
- Operadores de **filtrado**: para seleccionar elementos específicos de los flujos.
- Operadores de **combinación**: para combinar múltiples flujos en uno solo.
- Operadores de **multicast**: para compartir un flujo de datos entre múltiples suscriptores.
- Operadores de **manejo de errores**: para gestionar errores de manera eficiente.
- Operadores de **utilidad, condicionales y booleanos**: para realizar operaciones útiles y lógicas.
- Operadores **matemáticos**: para realizar operaciones matemáticas en los flujos de datos.

Algunos ejemplos de operadores comunes son `map()`, que transforma cada elemento de la secuencia observable, y `filter()`, que filtra los elementos de la colección. Estos operadores son fundamentales para manipular y transformar flujos de datos de manera declarativa y componer operaciones de forma sencilla y legible.

## Herramientas y librerías

Existen varias librerías populares que brindan soporte para la programación reactiva en diferentes lenguajes de programación. Algunas de estas librerías son:

- **RxJava**: una librería para programación reactiva en Java.
- **Project Reactor**: un framework para programación reactiva en Java y Kotlin.

## Desafíos y consideraciones

Aunque la programación reactiva ofrece beneficios significativos en términos de calidad del servicio, rendimiento y escalabilidad, también plantea desafíos importantes, como:

- Modificación del estilo de programación: requerimiento de un cambio de paradigma en la forma de pensar y diseñar el código.
- Dificultad en el diagnóstico de errores: la naturaleza asíncrona de la programación reactiva puede dificultar la detección y corrección de errores.
- Complejidad en el razonamiento del código: la composición de operadores y la manipulación de flujos de datos pueden aumentar la complejidad del código y dificultar su comprensión.

## Bibliografía

1. [Curso de programación reactiva en Java - FormadoresIT](https://formadoresit.es/formacion-en-empresas/formacion/cursos-java-madrid/cursos-servicios-web/curso-programacion-reactiva-java/)
2. [El paradigma de la programación reactiva: claves para entenderla - Blog de GFT](https://blog.gft.com/es/2018/03/06/el-paradigma-de-la-programacion-reactiva-claves-para-entenderla/)
3. [Programación reactiva - DannyelOj/CONSULTA2BIM_PROG_REAC Wiki](https://github-wiki-see.page/m/DannyelOj/CONSULTA2BIM_PROG_REAC/wiki/Programaci%C3%B3n-Reactiva)
4. [Programación reactiva - DevExpert](https://devexpert.io/programacion-reactiva/)
5. [Programación reactiva: uso de la librería RxJS - Adictos al Trabajo](https://www.adictosaltrabajo.com/2017/11/14/programacion-reactiva-uso-de-la-libreria-rxjs/)

