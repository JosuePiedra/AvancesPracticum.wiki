# Limpieza de la columna CREW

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

Por ende, lo que hace esta función regular es buscar una cadena que comience con un espacio en blanco seguido de una cadena literal que se encuentra entre comillas y finalicé en coma. 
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

# Limpieza de la columna CAST

Cast es uno de las columnas que presenta mayor reto para la manipulación de datos. Esto es debido a la forma en la que los datos están almacenados. Como su nombre lo dice, se tiene información del reparto de la película pero esta almacenada en forma de un string, sin ningún separador. Entonces, el problema yace cuando existen nombres que están conformados por 1 solo nombre (Pelé) u otros nombres que están conformados por más de dos nombres. 

No existe una forma en la que se pueda aplicar un algoritmo para saber esto. Sin embargo, a continuación se presenta dos soluciones que se emplearon: 

## WebService 

### ¿Qué es un WebService?

Un WebService es una aplicación o recurso informático que se encuentra en la web y que se puede acceder a través de un protocolo estándar como HTTP. Para este caso se utilizará un WebService para consultar actores en una aplicación en línea que permite acceder y obtener información sobre actores de manera programática a través de una API. El WebService escogido se llama MeaningCloud.

### ¿MeaningCloud? 

MeaningCloud es una plataforma de procesamiento de lenguaje natural que ofrece una amplia gama de soluciones basadas en la nube para el análisis de texto y el tratamiento del lenguaje natural.

### Procedimiento

Para tener una respuesta las consultas hacia el MeaningCloud se debe exportar la siguiente librería:

<img width="214" alt="Captura de Pantalla 2023-02-09 a la(s) 01 24 40" src="https://user-images.githubusercontent.com/92841886/217734459-faa62888-5b54-4134-bb79-a03872b2b2f8.png">

Y el código es el siguiente: 

```Scala
  def actorsNames(dataRaw: String): Option[String] = {
    val response: Response = requests
      .post("http://api.meaningcloud.com/topics-2.0",
        data = Map("key" -> "Key",
          "lang" -> "en",
          "txt" -> dataRaw,
          "tt" -> "e"),
        headers = Map("content-type" -> "application/x-www-form-urlencoded"))
    Thread.sleep(1000)
    if (response.statusCode == 200) {
      Option(response.text)
    } else
      Option.empty
  }
```

Este es un método en Scala que hace una solicitud POST a un API de MeaningCloud y devuelve una respuesta. Para que la API funciones correctamente se debe otorgar un valor a los siguientes parámetros:

> Key = El API necesita una llave para acceder al servicio, la llave se la encuentra dentro de la página de Meaning Club.

>lang = Se debe especificar un idioma con el que el API trabajará. Existen algunos además del Inglés

>txt = Es el parámetro que recibirá el API, en este caso, se le pasara cada fila de cast.
  
>tt = Es un parámetro que indica el tipo de texto que se está enviando. "e" significa "expansión de entidades". 

Posteriormente, Thread.sleep(1000) produce una pausa de 1 segundo en el método antes de continuar, esto lo hace para lo que procede en el código. Si el estado del código de la respuesta es 200 (que significa éxito), devuelve la respuesta como una "Option" que contiene el texto de la respuesta, de lo contrario devuelve una "Option.empty", lo que significa que no se recibió una respuesta válida. Esta es la razón para que se hace que el método descanse 1 segundo, para que pueda verificar que la respuesta recibida es correcta o no. 

Esta es la forma en la que el API trabaja, ahora se debe aplicar la función hacía la columna Cast. A continuación se muestra el código: 

<img width="649" alt="Captura de Pantalla 2023-02-09 a la(s) 01 46 58" src="https://user-images.githubusercontent.com/92841886/217738207-62f17b01-d87c-43cf-a3de-6ee1b3cf6dab.png">

Se aplica lo que se presento anteriormente. Se extrae la columna _Cast_, después se filtra aquellas columnas que se encuentran vacías y se les aplica una herramienta que se llama _StringContext.processEscapes_ esto debido a que hay carácteres que se encuentra en forma de unicode por ejemplo en vez de "á" se tendría "\\u00e1" esta función los convierte a carácteres normales. Una vez hecha esta transformación mapeamos nuestra lista y enviamos a cada uno de los valores a la función que hace todo el procesa de conexión del API. 

Ahora bien, lo que la API hace es encontrar los nombres de actores dentro de las cadena de texto enviado, por ejemplo: Pasamos de (Tim Roth Antonio Banderas Jennifer Beals Madonna Marisa Tomei), a: Tim Roth, Antonio Banderas, Jennifer Beals, Madonna, Marisa Tomei. Sin embargo, dentro del parámetro tt, se colocó la función "e" que significa "expansión de entidades". Lo que realmente devuelve es un Json que contiene el nombre del actor y más información del mismo. Es por eso que se debe realizar lo siguiente: 

Se mapea los valores a JsonValues, se coloca la herramienta _Try_ para que capturé, en caso de existir, excepciones. Se filtra aquellos que han logrado convertirse y finalmente con el .get se los obtiene. Después se debe especificar que valor del JSON se va a extraer, en este caso, "entity_list". Finalmente, donde se encuentra el nombre, en este caso "form".

## Reemplazo de carácteres

Otra forma, mucho más lenta y rudimentaria es la búsqueda y reemplazo de carácteres. Básicamente lo que se busca obtener con esta solución es que todos las listas terminen con un número par de nombres. Para posteriormente, utilizar una función que agrupe los nombres de dos en dos. Por ejemplo: 

> (Tim Roth Antonio Banderas Jennifer Beals Madonna Marisa Tomei)

Y, obtener: 

> (Tim Roth Antonio Banderas Jennifer Beals Madonna ^ Marisa Tomei)

Dentro de Madonna, reemplazo un espacio en blanco (" ") por un espacio en blanco seguido del carácteres potencia seguido de un espacio en blanco (" ^ "). Si a esta lista reemplazada le aplicamos la función de agrupar de dos en dos, obtenemos lo siguiente: 

> (Tim Roth), (Antonio Banderas), (Jennifer Beals), (Madonna ^), (Marisa Tomei)

Obteniendo de está forma una separación de los nombres. Existían tres casos diferentes: 

### Patrones

Existen patrones dentro de los nombres, por ejemplo, cuándo se utiliza _Jr._ la gran mayoría de casos es un nombre que contiene dos nombres previos. Este es el caso de Robert Downeey Jr. o Cuba Gooding Jr. Algunos otros casos de subfijos o prefijos son 

> _de_ : Guillermo De Toro, Maria de Cisne, etc. 
> Van : Jean-Claude Van Damme 

Por ende, dependiendo del patrón encontrado se colocaba un reemplazo. A continuación se presenta un ejemplo: 

<img width="229" alt="Captura de Pantalla 2023-02-09 a la(s) 04 39 47" src="https://user-images.githubusercontent.com/92841886/217775343-5a1e03c9-b2eb-4791-b712-d8ab6898babc.png">

### Un solo nombre

Es igual a la función que se acaba de mostrar. Cuándo existían personas con un solo nombre, lo que se hacía ere un _.Replace_, se ponía el nombre único como primer argumento, y como segundo cambiar el espacio en blanco en " ^ ". 

Por ejemplo: 

<img width="316" alt="Captura de Pantalla 2023-02-09 a la(s) 04 40 24" src="https://user-images.githubusercontent.com/92841886/217775508-e7c98bdb-8286-4538-996e-2c56f3192df0.png">


### Nombre de tres cadenas

Finalmente, existen nombres que manualmente es imposible el encontrarle patrones. Pues, esto entra dentro del campo de procesamiento de lenguaje natural (cosa que emplea el WebService previamente mencionado). La única solución es ir encontrando cada uno de los nombres que contengan tres cadenas e ir reemplazándoos manualmente.

<img width="636" alt="Captura de Pantalla 2023-02-09 a la(s) 04 44 27" src="https://user-images.githubusercontent.com/92841886/217776568-2ba7fa3b-99f9-4b8f-9b95-b746c7c43612.png">

Para ir encontrando que nombres faltaban por unir, lo que se hacía era lo siguiente: 

<img width="625" alt="Captura de Pantalla 2023-02-09 a la(s) 04 47 08" src="https://user-images.githubusercontent.com/92841886/217777301-c7b87438-c287-4ab7-9311-909e39ed8882.png">

Dentro de tempCast se tenía es la columna de datos de la columna Cast. Lo que se hacia era dividir la cadena de texto por cada espacio en blanco. Si se tenía: 

> (Tim Roth Antonio Banderas Jennifer Beals Madonna Marisa Tomei)

Se convertía en: 

> (Timm, Roth, Antonio, Banderas, Jennifer, Beals, Madonna, Marisa, Tomei)

Posteriormente, se obtenía el tamaño de esta lista y se imprimía solo aquellas lista en la que el tamaño era impar. Lo que significa que había un nombre que no podía separarse en dos nombres. En el ejemplo propuesto, se observa que el tamaño es de impar (9) lo que se realiza es la búsqueda manual del nombre a ser modificado y se aplica el replace necesario:

> (Timm, Roth, Antonio, Banderas, Jennifer, Beals, Madonna, ^ ,Marisa, Tomei)

Obteniendo de esta forma un número par del tamaño del mismo.


## Limitaciones 

En el caso del WebService, él conectarse y pedir la transformación de datos es demasiado lenta. Esto genera que en muchos de los casos el tiempo de corrida del programa falle y sea imposible finalizar con la conversión de todos los nombres. También, existían ocaciones en las que extraía nombres tipo: De, la o los, cosa que no es correcta. 

Por otro lado, la conversión manual es mucho más laboriosa, además, no es del todo perfecta. Si dentro de una lista se tiene dos nombres conformados por cuatro palabras y dos con una sola la búsqueda de nombres erróneos no lo encontraría. Existe una gran diferencia de la cantidad de cast que se obtiene con estas dos búsquedas. 


# Limpieza de la columna Genre

Finalmente, se tenía una situación parecida a la de _Cast_ en la columna _Genre_ solo que en una menor escala. Se intenta extraer cada uno de los genres, solo que estos se encuentran en forma de String. Sin embargo, el único género que esta conformado por dos palabras es Science Fiction: 

<img width="877" alt="Captura de Pantalla 2023-02-09 a la(s) 05 03 00" src="https://user-images.githubusercontent.com/92841886/217781172-a18cb222-d150-46a0-bd6b-751e2cb70735.png">

Lo que se hace es separar en cada espacio en blanco el nombre de un género. Posteriormente, se filtra aquellos que no sean 'Science' y se agrupan a todos por identidad, en ese momento se hace un _.Replace_ y ser intercambia "Fiction" por "Science".