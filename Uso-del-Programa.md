##  Funcionalidad
1.   Encontrar los hechos acerca del mundo real. Análisis del sistema. Entidades y Relaciones. 
2.   Reducir la lista de dependencias funcionales (DFs). Mínima cobertura no redundante. 
3.   Encontrar las llaves de la relación universal U y no de la relación en 3FN que se genera. 
4.  Combinar DFs con el mismo lado izquierdo 


##El entorno de desarrollo
***
###Requerimientos
1. Java 7  -  [Pagina oficial - descargar Java](https://www.java.com/es/download/)
2. Eclipse -  [Pagina oficial - descargar Eclipse](https://eclipse.org/downloads/)

### Instalando la aplicación 
Para tenemos 3  opciones:
1. Mediante la descarga y descompresión del archivo Zip  [Enlace a Zip ](https://codeload.github.com/amableortega/Bernstein/zip/master)

2. Mediante Subversion atraves de la url de GitHub [Enlace a Subversion ](https://github.com/amableortega/Ber stein)

3. Clonando el proyecto por medio de HTTPS [Enlace mediante HTTPS](https://github.com/amableortega/Bernstein.git)

En esta Guía se utilizara la primera opción en donde ya descargado el proyecto debemos : 
1. Iniciar el IDE Eclipse 
 

2.Ir a la opción de file - Importar
 
![Importar proyecto](http://s20.postimg.org/y9kn5t7ot/Eclipse_importar.jpg)
 

3.Ir a General -> Importar 

![Importar proyecto](http://s20.postimg.org/r7mpjm431/importando_incluyendo_workspace.jpg)
 
4.Luego dar click en el boton Browser...  y buscar la carpeta descomprimida de proyecto 

 
![Buscando la carpeta del proyecto](http://s20.postimg.org/bop9mhvsd/2015_11_26_21_11_47_Java_Eclipse.jpg)


5.Luego seleccionar el proyecto a importar, le dan clic en el botón Finalizar


6.Para llevar acabo la ejecucion de la aplicacion se debera dar clic en el boton ejecutar de eclipse


**Nota:** El archivo debe contener el formato siguiente para el conjunto de dependencias 

    7.1. Dicho archivo debe contener los lo atibutos separados por comasm en donde el símbolo de > (mayo que),
      indica para la primera dependencia que A determina a B y  C 

    7.2 El Archivo creado debe ser guardado con extensión de archivos (.dep)


`A>B,C`

`C>B`

`B>D`




7.  En el proyecto se ha incluido un conjunto de dependencias de ejemplo (fdep.dep) en la carpeta gestión (package).


![Archivo de ejemplo](http://s20.postimg.org/xgcmqxr1p/conjunto_de_dependecias.jpg)


8. Luego de esto se mostrar la interfaz gráfica desarrollada para el proyecto el cual permite buscar el archivo de dependencias.

9. Ir a a la opción  **Cargar dependencia funcionales *.dep** del Menú Archivo
![Abrir Archivo de dependecias](http://s20.postimg.org/m59z2kk6l/2015_11_26_21_30_26_Java_Eclipse.jpg)


9. Dar clic en la opción   **Generar 3FN..** del Menú Archivo y colocar el nombre , carpeta donde se guardara el archivo resultante de la ejecución de los pasos del algoritmo de Bernstein 

![Generando 3FN](http://s20.postimg.org/vec5cot2l/generar_3_FN.jpg)

 