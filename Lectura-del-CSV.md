# Lectura del CSV 
## Leer el archivo CSV 

Dentro del código siempre observará las siguientes lineas de código:

<img width="477" alt="Captura de Pantalla 2023-02-09 a la(s) 00 08 26" src="https://user-images.githubusercontent.com/92841886/217723291-ab95c95c-3ba9-47be-b426-6b488b7e3b59.png">

Para esto se necesita importar las siguientes librerías: 

<img width="282" alt="Captura de Pantalla 2023-02-09 a la(s) 00 10 10" src="https://user-images.githubusercontent.com/92841886/217723488-68a5de2b-f1f3-426f-b6ed-a4727086e35e.png">

El valor reader es de tipo CSVReader. Para esto se utiliza la función CSVReader la cual abre un archivo con la librería java.io.File. Para especificar que documento CSV abrir, se debe especificar la ruta del archivo. 

En el valor data, se le especifica que se debe tomar en cuenta que el CSV se encuentra con una fila que será el encabezado de cada una de las columnas. Y finalmente se lo cierra. 

## Leer una columna del CSV
Como se identificó que el CSV leído tiene los encabezados de sus columnas, lo qué se puede realizar para leer una o varias columnas es lo siguiente: 
<img width="281" alt="Captura de Pantalla 2023-02-09 a la(s) 00 27 40" src="https://user-images.githubusercontent.com/92841886/217725964-dc5f5122-a289-44f7-a98b-81407e0284cc.png">

En este caso, declaramos un valor denominado _Genre_, posteriormente llamamos al valor que tiene todas la información (data). Si es que a este valor se le aplica un Map obtendremos una List[Option[String]], por ende, aplicamos la función FlatMap para aplanar la estructura obteniendo: List[String]. Se debe aplicar una función anónima dentro de flatMap, en este caso, (data => data.get("genres") lo cual le indica que se obtenga toda la columna genres. 
 