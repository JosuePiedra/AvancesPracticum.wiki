# Lectura del CSV 
## Leer el archivo CSV 

Dentro del código siempre observará las siguientes lineas de código:

<img width="477" alt="Captura de Pantalla 2023-02-09 a la(s) 00 08 26" src="https://user-images.githubusercontent.com/92841886/217723291-ab95c95c-3ba9-47be-b426-6b488b7e3b59.png">

Para esto se necesita importar las siguientes librerías: 

<img width="282" alt="Captura de Pantalla 2023-02-09 a la(s) 00 10 10" src="https://user-images.githubusercontent.com/92841886/217723488-68a5de2b-f1f3-426f-b6ed-a4727086e35e.png">

El valor reader es de tipo CSVReader. Para esto se utiliza la función CSVReader la cual abre un archivo con la librería java.io.File. Para especificar que documento CSV abrir, se debe especificar la ruta del archivo. 

En el valor data, se le especifica que se debe tomar en cuenta que el CSV se encuentra con una fila que será el encabezado de cada una de las columnas. Y finalmente se lo cierra. 

## Leer una columna del CSV

 