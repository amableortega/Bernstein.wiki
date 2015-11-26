Welcome to the Bernstein wiki!

***
## ¿Que es el algoritmo de Bernstein?
***
**Algoritmo de bernstein** es un método por descomposición. Que comienza con una relación existente, investiga su forma normal y la descompone hasta el esquema relacional adquiera el grado de norma deseado 
 **Algoritmo de bernstein** es un método de diseño por síntesis la cual comienza con un conjunto de dependencia no redundantes y combina los atributos involucrados en esas dependencia, en una forma normal (usualmente la tercera forma normal) 

Aplicando lo explicado en clase y teniendo como Guía: [Algoritmo de Bernstein](https://www.youtube.com/watch?v=sOqdRcr4YoE)

### Pasos de algoritmo - Explicados en el vídeo.
1.	Definir U =   [{ai} , {dfk}]
2.	Lado  Derecho Simple  para toda las dependencias funcionales 
A>b,c  <>    a > b & a > c 

3.	Encontrar Mínima Cobertura No Redundante. MCNR.
Aplicar X_Clousure 
4.	Lado izquierdo mínimo  (Reglas  Armstrong de  descomposición )
i.e 
a,x > y       => a  > y      a > x
a > x

5.	Encontrar llave de U  (Candidatas)
6.	Reunir FDs con mismo lado izquierdo  (Reglas de Armstrong de Reunión)
7.	Crear Tablas  con cada FD
8.	Si ninguna llave de U en tablas agregar una tabla con alguna llave candidata de U  (descomposición )  
Cuando se calcula en le punto 5 es para poder en e punto 8 , preguntar si en alguna tabla 
  


### Ventajas y Desventajas
1. El número de esquema que genera en mínimo 
2. El esquema que se genera está en tercera forma normal 
3. No hay pérdida de dependencia 
4. Puede fallar al detectar esquema en tercera forma normal 
5. Aunque unas de las fortalezas del algoritmo es que genera un número reducido de esquemas que en muchos casos no garantiza un conjunto mínimo de esquemas en tercera forma normal 
6. Hay casos en los que genera diseño que no satisfacen la propiedad loss-less-join 



 