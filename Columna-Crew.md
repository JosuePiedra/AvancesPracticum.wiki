# Manejo de la columna CREW

La columna CREW, es una columna de tipo JSON. La dificulta de la misma yace en la forma en que se encuentra construida. A continuación, se presenta unn extracto del JSON Crew de la película "My Date with Drew" con ID 25975.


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
### Pattern1 
> val pattern1: Regex = "(\\s\"(.*?)\",)".r

Primeramente se declara el patrón denominado _pattern1_, que es del tipo _Regex_. Posteriormente, se otorga el valor la expresión regular = 
> "(\\s\"(.*?)\",)"
Donde:
- \\s: representa un espacio en blanco
- ": Carácter de escape que indica que la cadena literal, debe estar entre ". 
- (.?) : Busca un grupo de caracteres de cualquier tipo (.) y lo hace de manera no greedy (?). Una búsqueda greedy, trata de encontrar el máximo posible de patrones en lo que se cumple el patrón. Por ende, una búsqueda no greedy intenta coincidir con el mínimo número de caracteres. 
- ",)" - Representa el valor literal de una coma seguida de un paréntesis. Este es el delimitador  del patrón. 

Por ende, lo que hace esta función regular es buscar una cadena que comience con un espacio en blanco seguido de una cadena literal que se encuentra entre comillas. 
A continuación se muestra un ejemplo de este patrón: 





