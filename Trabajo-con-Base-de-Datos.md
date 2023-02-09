# Conexión a la Base de datos 
 
Se debe primeramente conectarse a la base de datos para lograr manipular el esquema. Se debe importar el driver con el que se conectará a DB MyS1ql, en este caso está es la librería a importarse: 

<img width="180" alt="Captura de Pantalla 2023-02-09 a la(s) 05 10 23" src="https://user-images.githubusercontent.com/92841886/217782857-111d1256-d068-4131-99f6-d864fc43d06f.png">

La conexión es muy simple, se debe realizar de la siguiente forma: 

<img width="857" alt="Captura de Pantalla 2023-02-09 a la(s) 05 11 26" src="https://user-images.githubusercontent.com/92841886/217783147-c588cce2-c5df-4f5a-aa6c-9788a50ccc8d.png">

Primeramente, debemos declarar el tipo de Driver que vamos a emplear para la conexión, en este caso usaremos el driver de Java (JDBC). Este proporciona una interfaz para enviar y recibir consultas y actualizaciones a una base de datos utilizando SQL. 

Como segundo paso, se debe hacer la conexión a la base de datos mediante _ConnectionPool.singleton_ tenemos que pasar la dirección de la base de datos, su usuario y la contraseña para conectarse. 

Finalmente, se inicializa una sesión implícita automática. Una sesión automática se encarga de iniciar y cerrar la sesión de forma automática para cada operación en la base de datos.

# Insert, Select, Create, Drop

Una vez creada la conexión a la base de datos se puede hacer modificaciones a las tables o al esquema. Por ejemplo: 

<img width="834" alt="Captura de Pantalla 2023-02-09 a la(s) 05 20 08" src="https://user-images.githubusercontent.com/92841886/217785110-3a1e40c6-5b66-45b6-8b84-161c3418dff8.png">

Se extrae los valores _iso-3166-1_ y _name_ de la columna JSON _production_countries_ dentro de _ProductionCountry_. Eso nos devuelva una List[(String, String)]. Para insertar los valores, llamamos a la variable _ProductionCountry_ y le decimos que para cada uno de sus elementos (_foreach_) ejecute la sentencia SQL "INSERT INTO production_countries(iso3166, name) VALUES ($id, $name)". La cual es una sentencia SQL completamente normal, su único cambio es en el momento de otorgar los valores, se usa $ para hacer referencia a que esta deben ir tomando cada uno de los valores de la tupla _ProductionCountry_. Finalmente, se debe aplicar un update y un apply, para que realmente se ejecute la sentencia. 

# Scripts SQL

El crear una conexión directa a la base de datos no es la única forma en la que se puede hacer inserts, también existen los scripts. Un script SQL es un archivo de texto que contiene un conjunto de comandos SQL que se ejecutan secuencialmente para realizar una tarea específica.

Si bien, el proceso final de la creación del SQL es la misma existe una diferencia para obtener los datos que se insertarán: 

## Obtención de información para Scripts de Tablas Aisladas 

Se nombra como tabla Aislada aquella que no tiene ninguna clave foránea. Este es el caso de las tablas crewer, director, spoken_languages, genre, jobs, production_companies y production_countries.

Para la obtención de la data de este tipo tabla no tiene una mayor complicación, de lo que se ha revisado previamente. A continuación, se muestra un código que obtiene los valores _iso-639-1_ y _name_ de la columna Json _spoken_languages_

<img width="564" alt="Captura de Pantalla 2023-02-09 a la(s) 05 41 00" src="https://user-images.githubusercontent.com/92841886/217789941-ba4d97ed-45a0-4f2a-a074-734a527fc541.png">


## Obtención de información para Scripts de Tablas Hijas 

Se denomina tablas Hijas a aquellas que dependen de otras tablas para su creación, es decir, tiene claves foráneas. Dentro del modelo estas son algunas de las tablas hijas: produced_movies,  movie_producer, movie_actors, movies_languages, crewer_job, director_movies. 

Cuando son Tablas dependientes, la obtención de data es diferente. Este es el código que se explicará: 

<img width="876" alt="Captura de Pantalla 2023-02-09 a la(s) 05 48 16" src="https://user-images.githubusercontent.com/92841886/217791574-3c311cf3-bdc7-4174-9cb0-e7f2ce7a02fa.png">

Si bien, la obtención de la fila es la misma el cambió se encuentra en la cuarta linea de código. Comúnmente se castea a un Json Array, pero, en este caso se convierte a una Lista de Json Value. Es decir, normalmente se obtiene un dato de este tipo List[JsValue] pero para esta extracción de data se obtiene List[List[JsValue]]. Como ejemplo:

> En un caso "normal" se obtendría:
> [US, EN, ES, AE, AF]

> Mientras que, ahora se obtiene:
> [(US, EN), (ES), (AE, AF)]

Una vez se obtiene la información, se debe sacar la data de la otra clave foránea, en este caso el ID de la película. 

<img width="272" alt="Captura de Pantalla 2023-02-09 a la(s) 05 56 21" src="https://user-images.githubusercontent.com/92841886/217793639-c74e6c5d-f581-48f0-9acd-22f5aad0f7e1.png">

Ahora se presenta porque es importante tener el dato de tipo: List[List[JsValue]]. Se esta trabajando en filas, por eso al momento de aplicar la función _Zip_ obtenemos un dato del tipo List[(String, List[JsValue])]. Que por un lado tenemos, el ID de la película y en el otro lado tenemos la lista del ID de todos los países en los que se produjo la película. 

<img width="442" alt="Captura de Pantalla 2023-02-09 a la(s) 05 57 08" src="https://user-images.githubusercontent.com/92841886/217793821-de66648f-a947-4ccd-9f16-1958f68908b9.png">

> Obtendríamos lo siguiente: 
> [(324,(US, EN)), (5343,(ES)), (9953,(AE, AF))]

Ahora bien, se necesita tener cada uno de los valores del ID del country y el ID del movie, para esto se realiza la siguiente línea de código: 

<img width="928" alt="Captura de Pantalla 2023-02-09 a la(s) 06 03 34" src="https://user-images.githubusercontent.com/92841886/217795238-d18bfb04-3d53-496e-846e-09da0338c77a.png">

Empleamos un Flat Map para tener un secuencia plana, en el caso de que se tenga un (id, companies) lo que se hace es mapear cada una de las compañías con el id de la película, obteniendo: 

> [(324,US),(324,EN), (5343,ES), (9953,AE), (9953,AF)]

De esta forma se obtiene la data para procesar tablas dependientes. 

## Proceso creación de scripts

Independientemente del proceso que se realiza para la obtención de data se deben realizar el mismo proceso. Primeramente, se debe crear una clase, esta debe tener los mismos atributos que la tabla que se piensa poblar con el Script.

<img width="363" alt="Captura de Pantalla 2023-02-09 a la(s) 06 09 02" src="https://user-images.githubusercontent.com/92841886/217796439-ae955313-d0cd-41eb-9e89-2ade135187a1.png">

También, se debe crear una consulta SQL. La distinción de este patrón es que dentro de Values se utiliza la notación '%s', '%d' especificando que estos valores van hacer tomados por una variable. 

<img width="469" alt="Captura de Pantalla 2023-02-09 a la(s) 06 10 53" src="https://user-images.githubusercontent.com/92841886/217796847-8cd64511-18fe-4d9f-b8e9-8aed7a338f50.png">

Ahora se debe hacer uso de la clase, para esto. Esta es la forma de llenarla: 

<img width="271" alt="Captura de Pantalla 2023-02-09 a la(s) 06 12 59" src="https://user-images.githubusercontent.com/92841886/217797323-8533f6bf-eba6-4c52-becf-b3f230df22e1.png">

Se mapea la variable que contiene la información y lo que se hace es llamar a la clase creada, en este caso, MovieProduced y decirle que creará objetos a partir de los datos que se encuentran en la variable mapeada.

A continuación, se mapea para crear una nueva lista, donde cada elemento es una sentencia SQL INSERT generada a partir de cada objeto en result2. Ahora bien, es necesario formatear el SQL_Insert empleando el Locale US puesto a que esto influye en los placeHolders ("{ }").

<img width="626" alt="Captura de Pantalla 2023-02-09 a la(s) 06 19 42" src="https://user-images.githubusercontent.com/92841886/217798701-610393f9-85dc-42e4-8767-0a9bdc1fc305.png">

Finalmente, se crea un archivo (en el caso de que el archivo esté creado lo elimina) y se escribe dentro del mismo todos los scripts generados. 

<img width="893" alt="Captura de Pantalla 2023-02-09 a la(s) 06 23 28" src="https://user-images.githubusercontent.com/92841886/217799463-a60e92e7-afad-44f4-8e77-ef6af58bd08a.png">

Se especifican algunos valores como, 

> StandardCharsets.UTF_8 es una clase de Java que representa la codificación UTF-8

> StandardOpenOption.CREATE indica que el archivo se creará si no existe y si existe se sobrescribirá su contenido.

> StandardOpenOption.APPEND indica que los datos se agregarán al final del archivo existente.

