<h1 align="center">20. Genericidad Plantillas (template)</h1>


## Conceptos principales


## Objetivos
- Conocer el concepto de Genericidad.
- Definir plantillas para usar la Genericidad en C++.
- Diferenciar las plantillas del polimorfismo.
- Manejar las plantillas de funciones.
- Usar y definir plantillas de clases.

## Apuntes
- **Genericidad - Plantillas (templates)** → [Ver apunte](/notes/20.%20templates.md) 

## Ejercicios

##### 1. Definir una plantilla dentro de un archivo de cabecera llamado "intercambio.h" que pueda intercambiar el valor de dos elementos del mismo tipo.



##### 2. Definir dos plantillas de funciones dentro de un archivo de cabecera llamado “ordenar.h” que puedan ordenar tanto ascendentemente como descendentemente un arreglo de N elementos, recuerde que puede utilizar la plantilla intercambiar del ejercicio anterior.



##### 3. Defina una plantilla para la clase Materia, de tal manera que el tipo de dato del atributo calificación sea del tipo T. Esto permitirá crear objetos de tipo materia que tengan calificaciones que sean: números enteros, números decimales y letras. 
- **Cree un objeto de tipo Materia usando el tipo int. Imprima los valores de los atributos del objeto creado.**
- **Cree un objeto de tipo Materia usando el tipo float.**
- **Cree un objeto de tipo Materia usando el tipo char.**
- **Incluya un método en la clase que permita modificar la calificación de una materia.**


##### 4. Defina una plantilla para la clase Arreglo, la cuál podrá definir valores de distinto tipo, el cuál se definirá en el momento de la instancia, el programa deberá tener un menú con las siguientes opciones: 
- **Agregar un nuevo elemento al arreglo**
- **Comprobar el espacio en el arreglo**
- **Ver arreglo**
- **Vaciar arreglo**
- **Salir**