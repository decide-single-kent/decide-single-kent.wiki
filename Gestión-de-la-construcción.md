## Índice
[1. Gestión de dependencias](#1)  
[2. Empaquetado](#2)    
[3. Proceso de integración utilizado](#3)  
[4. Herramientas utilizadas](#4)  
[5. Indicadores de calidad](#5)


Para asegurar una eficiente administración de las dependencias en el [proyecto Decide](https://github.com/decide-single-kent/decide-single-kent) y prevenir complicaciones en el envasado del software entregado, se deben seguir las sugerencias que se presentan en los siguientes apartados. 

### 1. Gestión de dependencias <a name="1"></a>

La **gestión de las dependencias** y sus **versiones** es uno de los problemas de la entrega del código fuente.

Por esta razón, se hace necesario recopilar las directrices a seguir para obtener y mantener los paquetes de código fuente en las diversas iteraciones funcionales que se llevarán a cabo durante este proyecto.

Se pueden identificar dos categorías de dependencias, las propias del proyecto y las externas por uso de librerías externas.

**requirements.txt**  
Como medida principal, las dependencias del proyecto se detallarán en el archivo requirements.txt.

**Librerías externas**
Se ha hecho uso de bibliotecas de CSS para varios módulos.
   
Para poder incluir dependencias en el requirements.txt e incluir CSS en la aplicación, se ha debido seguir una gestión de incidencias.
Como se indica en la parte de [Gestión de incidencias](https://github.com/decide-single-kent/decide-single-kent/wiki/Gesti%C3%B3n-de-incidencias).

### 2. Empaquetado <a name="2"></a>
A través del workflow release creamos directamente las entregas y el empaquetado.

### 3. Proceso de integración utilizado <a name="4"></a>

**Uso de ramas**  
La descripción de las ramas del sistema se detalla [Gestión del código](https://github.com/decide-single-kent/decide-single-kent/wiki/Gesti%C3%B3n-del-c%C3%B3digo).

**Merge de ramas**  
Cada  miembro tendrá su rama personal y se harán pull-requests sobre la rama principal develop.


### 4. Herramientas utilizadas <a name="5"></a>

## Visual Studio Code

Para el desarrollo del código, el equipo utiliza Visual Studio Code, un editor de código fuente.


## Discord

CDiscord se emplea como plataforma para las reuniones y la comunicación en tiempo real del equipo.


## Google Drive

Google Drive es la herramienta principal para la documentación del proyecto. Permite la creación, edición y almacenamiento de documentos en la nube.


## Docker

Docker se utiliza para facilitar la implementación y la ejecución de aplicaciones en entornos contenerizados.
Con Docker, el equipo puede gestionar eficientemente las dependencias y configuraciones del entorno, optimizando el proceso de desarrollo y despliegue.


### 6. Indicadores de calidad <a name="6"></a>

* **Eliminación de métodos no utilizados:**
Se deben eliminar del código fuente los métodos que no tienen utilidad.

* **Eliminación de variables no utilizadas:**
Se deben eliminar del código fuente las variables que no se utilizan.

* **Eliminación de importaciones no utilizadas:**
Es necesario eliminar del código fuente las importaciones que no se están utilizando.

* **Pruebas de nuevas funcionalidades:**
Los nuevos incrementos funcionales deben tener al menos una prueba creada para obtener una buena cobertura de tests.

* **Revisión de redundancias en código:**
Buscar y eliminar cualquier redundancia en el código que pueda afectar la eficiencia y legibilidad del mismo.