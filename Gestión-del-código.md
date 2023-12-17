# Gestión del código
## Gestión del código fuente
La estructura del repositorio será la siguiente:<br>
![image](https://github.com/decide-single-kent/decide-single-kent/blob/epic/resources/branch_structure.drawio.png?raw=true)

**RAMAS**<br>
Las ramas estarán en ingles, siguiendo uma estructura que ahora detallaremos:

* **Una rama epic:** Con nombre de rama -> epic <br>En la que estarán todos los incrementos funcionales de las ramas de cada funcionalidad con algunos tests. Finalmente, esta rama se mergeará con la rama develop, en la que se volcará el proyecto con todas sus funcioanlidades operativas. esta rama recibirá merges únicamente desde las ramas de las funcionalidades. 

* **Una rama develop:** Con nombre de rama -> develop <br>En la que estarán todos los incrementos funcionales de las ramas de cada funcionalidad ya terminados con todos los tests implementados como una versión estable del codigo. Finalmente, esta rama se mergeará con la rama master, en la que se volcará el proyecto con todas sus funcioanlidades operativas. esta rama recibirá merges únicamente desde las epic. En caso de encontrar algún error de última hora, deberá ser reportado mediante una creación de incidencia y resuelto en una rama feature desde develop, antes de mergear el producto final a master.

* **Una rama master:** Con nombre de rama -> master <br>En la cual está la versión estable de la aplicación y únicamente recibirá merges desde la rama develop.

* **Ramas de las funcionalidades:** Ramas que siguen la estructura -> feature/#issue-nombre_de_la_issue. <br>Cada miembro creará su rama correspondiente a su issue, de forma que cada issue trenga una rama distinta. Finalmente, una vez resuelta esa issue, la rama será mergeada a epic tras una pull request. Ejemplo: feature/2-Achievements_module_implementations




## Plantilla para los commits, pull requests
`<title>`<br>
 <br>
`<body>`<br>

`add, feat, fix, test`<br>
`title: #issue-titulo_isssue`<br>
 
* Title: Se presentará el mismo título a su issue correspondiente en el tablero del proyecto de Github, pero en inglés, ya que las issues las redactamos en español.
* Body: Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender los cambios realizados. Es opcional, en caso de ser un cambio en el que leyendo el `<title> ` quede claro, no será necesario agregar un `<body> ` al commit.

Para todos los commits se seguirá este esquema, exceptuando los commits de merge, que se dejarán por defecto.

## Estándares de codificación
* Sangría y formato de código: Se requiere una sangría adecuada del código para facilitar la lectura y comprensión. El código sin sangría puede dificultar la colaboración. La sangría también ayuda a los desarrolladores a ver el contexto de cada línea. 
* Nombrado de funciones y variables: Los nombres de funciones y variables deben ser significativos y descriptivos de la acción o el valor que representan. El formato de nombrado sigue la convención de inicial en minúscula y palabras internas en mayúscula. 

* Espaciado entre operadores: Cada operador binario debe tener un espacio entre los valores que opera (por ejemplo, "value1 < value2"). 
Código repetido: Se debe evitar escribir código duplicado y, en su lugar, se debe buscar refactorizar, modularizar o agrupar en clases cuando sea relevante. 

 
