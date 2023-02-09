# Manejo de la columna CREW

La columna CREW, es una columna de tipo JSON. La dificulta de la misma yace en la forma en que se encuentra construida. A continuación, se presenta un extracto del JSON Crew de la película "My Date with Drew" con ID 25975.


     [{'name':'Clark Peterson',

      'gender':2,

      'department':'Production',

      'job':'Executive Producer',

      'credit_id':'58ce021b9251415a390165d9',

      'id':6888 }]

Si se mira con precaución, el JSON contiene comillas simples en vez de comillas dobles. El formato de un JSON es claro, se deben emplear comillas simples en vez de dobles.
En un principio se planteo la solución empleando la función ".replace()". Sin embargo, esta solución fue errónea. Imagínese, que dentro del JSON existe un nombre como 'Shack O'Neal', reemplazando obtendríamos "Shack O"Neal", lo cual es incorrecto. No obstante, existían patrones para hacer el cambio de comillas dentro del JSON, por eso que se aplico el tema de expresiones regulares. 

## Expresiones regulares 
De forma resumida, se puede decir que las expresiones regulares son patrones empleados para reconocer combinaciones de caracteres en cadenas. Para trabajar dentro de Scala con estas expresiones, se debe importar la librería: "scala.util.matcing".
Si se visualiza el código denominado (Inserta el nombre del archivo existen tres patrones. 
### Pattern 1 
> val pattern1: Regex = "(\\s\"(.*?)\",)".r

Primeramente se declara el patrón denominado _pattern1_, que es del tipo _Regex_. Posteriormente, se otorga el valor la expresión regular = 
> "(\\s\"(.*?)\",)"
Donde:
- \\s: Representa un espacio en blanco
- ": Carácter de escape que indica que la cadena literal, debe estar entre ". 
- (.?) : Busca un grupo de caracteres de cualquier tipo (.) y lo hace de manera no greedy (?). Una búsqueda greedy, trata de encontrar el máximo posible de patrones en lo que se cumple el patrón. Por ende, una búsqueda no greedy intenta coincidir con el mínimo número de caracteres. 
- ",)" : Representa el valor literal de una coma seguida de un paréntesis. Este es el delimitador  del patrón. 

Por ende, lo que hace esta función regular es buscar una cadena que comience con un espacio en blanco seguido de una cadena literal que se encuentra entre comillas. 
A continuación se muestra un ejemplo de este patrón: 

> _"Josué Piedra", cómo estas

Se esta empleando un underscore para hacer referencia al espacio. Si se introduce está cadena dentro del patrón, lo que nos devolviera es lo siguiente: 

> _"Josué Piedra"

### Pattern 2
> val pattern2: Regex = "([a-z]\\s\"(.*?)\"\\s*[A-Z])"
Donde: 
- "([a-z]" : Esta sentencia captura cualquier carácter de la "a" a la "z".

- "\s" : Representa un espacio en blanco.

- (.?) : Cómo se mencionó anteriormente, busca un grupo de caracteres de cualquier tipo (.) y lo hace de manera no greedy (?).

- "\s*" : Representa de 0 a más espacios en blanco.

"[A-Z])" - Esta sentencia captura cualquier carácter de la "A" a la "Z", sin embargo, debe estar en mayúscula.

En resumen, el patrón busca una cadena que comience con un carácter en minúscula [a - z], seguido de un espacio en blanco, una cadena literal entre comillas, cero o más espacios en blanco, y finalice con un carácter en mayúscula [A - Z]. 

A continuación se presenta un ejemplo: 
> hola "Alberto Nazaret" ID

Si se introduce está cadena dentro del patrón, los grupos de captura obtendrían: 

> "hola" y "Alberto Nazaret"

### Pattern 3

> val pattern3 : Regex = "(:\\s'\"(.*?)',)"

- : Representa dos puntos
- \\s Representa un espacio en blanco.
- ' Representa con una comilla simple.
- \" Representa con una comilla doble.
- (.*?) Como se mencionó anteriormente, busca un grupo de caracteres de cualquier tipo (.) y lo hace de manera no greedy (?).
- , Representa con una comilla doble.

El último patron busca aquellas cadena que comienza con dos puntos (:) seguido de un espacio en blanco y una cadena entre comillas que contiene cualquier carácter, seguido de una coma (','). Por ejemplo: 
> : '"ID",

Una vez identificados los diferentes patrones, se los debe aplicar al JSON Crew. Para esto se empleó la función ".replaceAllIn", de la siguiente forma:
 
<img width="813" alt="Captura de Pantalla 2023-02-08 a la(s) 12 40 11" src="https://user-images.githubusercontent.com/92841886/217609103-e1287ba0-08e6-4b61-ad77-ee05b6a9bc6a.png">

La función ".replaceAllIn" se la emplea a los diferentes patrones, para encontrarlos dentro de la variable que almacene la columna _Crew_. Como primer argumento de la función se otorga el valor en donde se buscará el patrón y, como segundo argumento, el valor por el que se reemplazará la cadena que coincida con el patrón. En este caso, según el patrón de búsqueda, se le aplicará un reemplazó. 

Cuando se capturé caracteres que coincidan con el primer y tercer patrón se reemplazará dentro del grupo de captura las comillas simples por "-u0022". Mientras que, cuando se aplica al segundo patrón de búsqueda, se reemplazará en el grupo de captura las comillas simples por "u0027".

Finalmente, para trabajarlos se debe realizar nuevamente los replace previamente realizados. Y castear la columna a JSON, así el json _Crew_ estaría listo a trabajarse. 

<img width="547" alt="Captura de Pantalla 2023-02-08 a la(s) 13 29 05" src="https://user-images.githubusercontent.com/92841886/217619839-e3f8b90c-bf65-4ef1-bb0b-ee02c4e67be9.png">



