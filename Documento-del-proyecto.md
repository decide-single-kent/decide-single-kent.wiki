# Documento del proyecto
* Grupo: 1
* Curso escolar: 2023/24
* Asignatura: Evolución y Gestión de la Configuración

**ÍNDICE**

1. [Resumen ejecutivo](#id1)
2. [Indicadores del proyecto](#id2)
3. [Descripción del sistema](#id3)
4. [Entorno de desarrollo](#id4)
5. [Conclusiones](#id5)

## Resumen ejecutivo<a name="id1"> 
</a>Los nuevas funcionalidades que hemos decido implementar hacen que el sistema sea más fácil de comprender para las personas que hablan diferentes idiomas, además les permite visualizar con detalle los avances de las votaciones mediante las gráfiacas implementadas.

## Indicadores del proyecto<a name="id2"></a> 

| Miembro del equipo        | Horas       | Commits       | LoC          | Tests | Issues | Incremento |
|---------------------------|-------------|---------------|--------------|-------|--------|------------|
| [ABULATIFA, MOHANAD JD ](https://github.com/mohanadabulatifa)    | -  | - | - | - | - | - |
| [CASTELLANO ALONSO, ÁLVARO](https://github.com/alvarocastellano) | -  | - | - | - | - | - |
| [DEL RÍO PÉREZ, CARLOS](https://github.com/carlosdelrioperez)    | -  | - | - | - | - | - |
| [MONTOYA ALBITRES, RONALD ALEXANDER](https://github.com/Ronald752) | -  | - | - | - | - | - |
| [VIDAL TÉVAR, GABRIEL](https://github.com/gabvidtev)               | -  | - | - | - | - | - |
| TOTAL  | -  | - | - | - | - | - |


## Descripción del sistema<a name="id3"></a>
Decide es una plataforma de voto electrónico seguro, que cumple una serie de garantías básicas, como la anonimidad y el secreto del voto. Está formado por varios módulos o subsistemas independientes conectados mediante API, simplificando los problemas y permitiendo la extensión en cualquier tecnología. Además, es un sistema de software libre con el código en GitHub (https://github.com/decide-single-kent/decide-single-kent.git).

Cada subsistema se encarga de una tarea concreta en el sistema de voto, aunque puede haber tareas que impliquen la coordinación entre dos o más subsistemas. Estos subsistemas son:
* **Base:** Es el encargado de las funcionalidades comunes, teniendo un comportamiento similar al de una librería.
* **Autenticación:** Es el encargado de autenticar a los votantes, de manera que no vote más de una vez o de que el votante puede votar en esa votación.
* **comentarios:** Es el encargado de las funcionalidades relacionadas con el sistema de comentarios
* **core:** Es el encargado de las funcionalidades como login , registro de usuario, iniciar sesión con google ,la página base y las votaciónes asignadas
* **Censo:** Es el encargado de controlar quién puede votar y quién no y quien lo ha hecho o no. Está relacionado con la autenticación, pero no es lo mismo, el censo es la autorización para votar en una votación en concreto, es decir, puede estar autorizado a entrar en el sistema a través de la autenticación, pero puede que no tengas autorización para votar en una determinada votación.
* **Votación:** Es el encargado de definir las preguntas y sus opciones.
* **Cabina de votación:** Es el encargado de la interfaz para votar, permitiendo al votante votar de la forma más sencilla posible.
* **Almacenamiento de votos:** Es el encargado de almacenar los votos cifrados en una base de datos, donde tenemos la relación directa de votante y voto. No se puede saber la intención de voto porque el voto estará cifrado en la base de datos, pero sí tendremos la información de quién ha votado y quién no.
* **Recuento:** Es el encargado de la parte criptográfica de una votación, de forma que no se pueda saber qué ha votado cada uno.
* **Post-procesado:** Es el encargado de traducir los datos tras el recuento a un resultado coherente con la votación.
* **Visualización de resultados:** Es el encargado de traducir los datos tras el post procesado a información más entendible.

A continuación, se muestra un esquema con la relación simplificada de cada subsistema: 
 

### Cambios desarrollados para el proyecto:  

Con decide-single-kent hemos llevado a cabo una evolución del proyecto Decide descrito anteriormente. Los cambios han sido realizados en los módulos de core, voting , comentarios , booth, census y visualizer, desarrollando las siguientes funcionalidades:  

1. **Autenticación y registro a través de htmls.** Se han creado vistas estáticas con las que te puedes logar y registrar, de forma que se validan distintas restricciones en estos formularios.

2. **Autenticación a través de htmls usando Google.** Se han creado vistas estáticas con las que te puedes logar usando tu correo electrónico de google , de forma que se validan distintas restricciones en estos formularios.

3. **Pagina base.** Se ha desarrollado una página base para la web donde se visualizan botones que dirigen a otras funcionalidades disponibles.

4. **Vista de votaciones asignadas a los usuarios.** Se ha implementado una vista que muestra las votaciones asignadas a los usuarios, permitiéndoles acceder fácilmente a esta información.

5. **Notificación mediante correo electrónico** al asignar una votación Se ha configurado un sistema automático de notificación por correo electrónico que informa a los usuarios cuando se les asigna una votación.

6. **Comentarios con sistema de detección de palabras inapropiadas** Se ha integrado un sistema de comentarios como forma para los usuarios para opinar sobre los resultados de las votaciónes y intercambiar ideas y se ha integrado un sisteama de reportar y de detección de palabras inapropiadas en los comentarios, permitiendo la identificación y posible eliminación de comentarios ofensivos.

7. **Vista de votaciones finalizadas** Se ha creado una vista dedicada para visualizar las votaciones que han finalizado, ofreciendo un resumen de los resultados obtenidos.

8. **Traducción de la interfaz a inglés, francés y español** Se ha implementado la funcionalidad de traducción de la interfaz a tres idiomas: inglés, francés y español, proporcionando una experiencia multilingüe.

9. **Modificación en la visualización de resultados con gráfica de barras.** Se ha mejorado la visualización de los resultados mediante la adición de una gráfica de barras, ofreciendo una representación gráfica más intuitiva.

10. **Vista para crear una votación.** Se ha desarrollado una vista dedicada para facilitar la creación de nuevas votaciones, simplificando el proceso para los usuarios.

11. **Implementación de tests para varias funcionalidades.** Se han creado tests para evaluar y garantizar el correcto funcionamiento de diversas funcionalidades implementadas en el sistema.

Para trabajar de manera conjunta, hemos usado las siguientes herramientas:

* **WhatsApp:** Mediante un grupo formado por todos los integrantes del equipo, se he llevado a cabo el seguimiento y control del proyecto. 
 
* **Discord:** A través de un servidor de esta herramienta, hemos realizado una serie de llamadas para solucionar las incidencias que nos han surgido durante el desarrollo del proyecto, consultar dudas al resto del equipo o intercambiar cualquier información relacionada con el proyecto.

* **Issues:** Una vez definida la gestión de incidencias, se empezó a usar las propias herramientas que proporciona Github.

* **Tablero:** Además de las issues, se empezó a usar el tablero.

Además de emplear las herramientas hasta ahora nombradas, también hemos trabajado con:

* **GitHub Actions:** Para la integración continua (ver sección Gestión de la construcción e integración continua).
* **Codacy:** Para la gestión de la calidad. 
* **Docker:** Para el despliegue de contenedores.
* **Vagrant:** Para el despliegue en máquina virtuales.

Para terminar, exponemos un ejemplo de un cambio propuesto para el sistema y cómo hemos abordado todo el ciclo hasta tener ese cambio en producción:

1. Lo primero es asignar esta tarea a un miembro del equipo, y para ello se echa a suertes como se explicó anteriormente o se autoasigna si no es una de las funcionalidades pensadas inicialmente.
2. Una vez que está asignada a un miembro, se crea una issue en el tablero de GitHub a la persona a la que está asignada.
3. A continuación, se desarrolla dicha tarea y pasa a la parte de “In progress”.
4. Una vez desarrollada esta tarea, se realiza un commit con el formato acordado (ver sección “Gestión del código fuente”).
5. Después, se hace push a la rama correspondiente (la del miembro que ha desarrollado la funcionalidad) y se pasa esta issue a “Done”.
6. A continuación, se siguen los pasos para integrar los cambios según la sección "Gestión del código fuente".

## Entorno de desarrollo<a name="id4">
</a>Todos los miembros de decide-single-kent han usado el mismo entorno de desarrollo con algunas variaciones. 3 de los integrante tiene como sistema operativo Ubuntu 20.04 instalado en una partición aparte de su ordenador. y el último miembro usa codespace que ofrece github para gestión de codigo en la nube. Todos los integrantes tiene instalado Git en sus dispositivos con el fin de poder trabajar en conjunto. El IDE usado por todos los miembros ha sido Visual Studio Code.

Para disponer de un entorno de desarrollo desde cero hay que realizar los siguientes pasos:
* Tener un sistema operativo Ubuntu, a ser posible en su versión 20.04 e instalado en el disco duro de nuestro ordenador
* Tener git instalado y habernos clonado el repositorio
* Disponer de un editor de código, en nuestro caso Visual Studio Code
* Tener instalado python y disponer de un entorno virtual creado
* Cargar el entorno virtual de python para usarlo en el desarrollo
* Instalar todos los requisitos del sistema mediante pip install -r y el fichero requirements.txt
* Crear la base de datos y el usuario gestor de la base de datos
* Crear la base de datos postgres y el usuario gestor de la base de datos
* Configurar el local_settings de nuestro proyecto clonado con los datos de la base de datos creada
* Aplicar las migraciones
* Ejecutar el proyecto

Las herramientas usadas han sido:
* Ubuntu 20.04: como sistema operativo
* codespace: como tecnología de virtualización en la nube
* Git: como gestor del código
* GitHub: como gestor del código en remoto
* Visual Studio Code: como IDE
* Docker y vagrant: como herramientas de despliegue
* Pip: como gestor de paquetes Python
* Postgres: como base de datos
* Locust: como entorno de desarrollo de tests de carga
* Selenium: como entorno de desarrollo de tests de vistas
* Selenium IDE: como extensión para grabar los pasos de los tests de vistas

## Conclusiones <a name="id5">
En conclusión, el sistema ha experimentado un significativo desarrollo y expansión para mejorar la experiencia del usuario y ofrecer nuevas funcionalidades. A continuación, se resumen algunas conclusiones clave:

Ampliación de Funcionalidades: La adición de nuevas funcionalidades, como la detección de palabras inapropiadas, notificaciones por correo electrónico y mejoras en la visualización de resultados, ha enriquecido la plataforma y proporcionado a los usuarios herramientas más efectivas.

Multilingüismo: La capacidad de traducir la interfaz a múltiples idiomas (inglés, francés y español) ha contribuido a la accesibilidad global de la plataforma, permitiendo a los usuarios interactuar en su idioma preferido.

Facilidad de Uso: La creación de vistas dedicadas, como la vista de votaciones asignadas y la vista para crear una votación, ha mejorado la usabilidad, haciendo que las acciones específicas sean más accesibles para los usuarios.

Integración de Pruebas: La implementación de tests ha fortalecido la estabilidad y fiabilidad del sistema, asegurando que las nuevas funcionalidades y modificaciones no introduzcan errores inesperados.


Estas mejoras representan un compromiso continuo con la calidad y la satisfacción del usuario en el sistema, estableciendo una base sólida para futuras expansiones y optimizaciones.







</a>

