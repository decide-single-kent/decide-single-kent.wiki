# Gestión de Incidencias

Se entiende como incidencia cualquier desviación o problema que afecte el funcionamiento normal del software o impiden que se cumplan los requisitos establecidos. En nuestro proyecto las incidencias que encontraremos serán funcionalidades nuevas o funcionalidades que necesiten de una modificación. 


# Procedimiento
## Registro de incidencia

Hemos seguido un formato de incidencias en el proyecto, de forma que, si la incidencia está directamente relacionada con una rama, la issue contendrá el formato siguiente:

## **title/#-name**

En donde:

**title:** 
* **feat:** Si se añade una funcionalidad.
* **hotfix:** Si soluciona un error existente.
* **add:** Si añade código que no sea una funcionalidad concreta.

**Número(#):** Número de la rama a la que está asociada esa incidencia, si no estuviese asociada a ninguna rama, se obviaría el número.

**name:** Nombre de la incidencia, en inglés. debe de ser descriptivo e intuitivo.

### **Ejemplos:**

feat/44-Added_authentication_funcionality

hotfix/45-Fixed_slow_loading_bug_on_home_page

A continuación, se asignará un encargado de la incidencia, y se pasará a añadirle una etiqueta a la misma:

## **Etiquetas:**

### Prioridad
Las etiquetas se clasifican por intensidad de colores según su prioridad.
* Verde: Prioridad baja, se tratan generalmente de añadir documentación y tareas menores.
* Amarillo: Prioridad media, suelen tratarse de incidencias en el código, como warnings o mejoras del código o de las propias funcionalidades
* Naranja: Prioridad media-alta, suelen ser de funcionalidad a implementar. 
* Naranja intenso: Prioridad alta, el proyecto presenta errores al ser desplegado y debe ser corregido cuanto antes.
* Rojo: Prioridad extrema, el proyecto desplegado no funciona y debe ser corregido cuanto antes.

### Nombres
Los nombres de las etiquetas serán los siguientes:
* documentation(verde): Mejoras o adiciones a la documentación del proyecto.
* improvement(amarillo): Mejoras o adiciones al código que ya está funcionando.
* functionality(naranja): Funcionalidad a ser implementada.
* hotfix(naranja fuerte): Algo falla en el proyecto, presenta errores en el código.
* bug(rojo): Error grave, que imposibilita el despliegue del proyecto o deja sin funcionar subsistemas del mismo.


## Resolución de incidencia
Un miembro del equipo distinto al que ha abierto la issue deberá comprobar que la incidencia se ha resuelto y está preparada para ser subida a la rama principal.
En caso de que el creador de la incidencia haya asignado a un reviewer específico, tendrá que ser estrictamente ese el que tenga que revisarla.