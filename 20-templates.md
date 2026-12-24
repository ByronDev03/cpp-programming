<h1 align="center">20. Genericidad Plantillas (template)</h1>

<p align="justify">En esta unidad se estudia el concepto de genericidad en C++, mediante el uso de plantillas (templates) que permiten definir funciones y clases capaces de trabajar con distintos tipos de datos. Se aprenderá a crear plantillas de funciones y clases, especificando el tipo de dato que se utilizará al momento de invocarlas o crear sus objetos. A través de los ejercicios, se aplicarán las plantillas de funciones para intercambiar valores y ordenar arreglos de forma ascendente y descendente. También se implementarán plantillas de clases para representar materias con diferentes tipos de calificaciones y administrar arreglos cuyos elementos pueden ser de distintos tipos de datos.
</p>

## Conceptos principales
- **Genericidad:** capacidad de crear funciones y clases que pueden trabajar con diferentes tipos de datos.
- **Plantillas (templates):** mecanismo de C++ que permite definir código genérico mediante parámetros de tipo.
- **Plantillas de funciones:** definición de funciones que pueden operar con distintos tipos de datos, como intercambiar valores y ordenar arreglos.
- **Parámetros de tipo (typename y class):** palabras clave utilizadas para declarar los tipos de datos que recibirán las plantillas.
- **Plantillas de clases:** definición de clases que permiten utilizar distintos tipos de datos en sus atributos y métodos.
- **Instanciación de plantillas:** creación de funciones u objetos indicando el tipo de dato con el que trabajarán.
- **Diferencia entre genericidad y polimorfismo:** distinción entre el uso de plantillas para trabajar con diferentes tipos de datos y el polimorfismo de la programación orientada a objetos.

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

<details>
<summary>Intercambio.h</summary>

```c++
#include<iostream>
using namespace std;

//Plantilla de Función
template <typename T>
void intercambiar(T &dato1,T &dato2){
	T aux;
	
	aux = dato1;
	dato1 = dato2;
	dato2 = aux;
}
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Intercambio.h"
using namespace std;

int main(int argc, char** argv) {
	string dato1,dato2;
	
	cout<<"Digite el valor de dato1: ";
	cin>>dato1;
	cout<<"Digite el valor de dato2: ";
	cin>>dato2;
	
	//Intercambiar el valor de las 2 variables
	intercambiar(dato1,dato2);
	
	cout<<"\nLos nuevos valores son: "<<endl;
	cout<<"Dato1 = "<<dato1<<endl;
	cout<<"Dato2 = "<<dato2<<endl;
	
	
	return 0;
}
```
</details>

##### 2. Definir dos plantillas de funciones dentro de un archivo de cabecera llamado “ordenar.h” que puedan ordenar tanto ascendentemente como descendentemente un arreglo de N elementos, recuerde que puede utilizar la plantilla intercambiar del ejercicio anterior.

<details>
<summary>Intercambio.h</summary>

```c++
#include<iostream>
using namespace std;

//Plantilla de Función
template <typename T>
void intercambiar(T &dato1,T &dato2){
	T aux;
	
	aux = dato1;
	dato1 = dato2;
	dato2 = aux;
}
```
</details>

<details>
<summary>Ordenar.h</summary>

```c++
#include<iostream>
#include "Intercambio.h"
using namespace std;

template <typename T>
void ordenarAscendente(T *arreglo,int n){
	for(int i=0;i<n;i++){
		for(int j=0;j<(n-1);j++){
			if(arreglo[j] > arreglo[j+1]){
				intercambiar(arreglo[j],arreglo[j+1]);
			}
		}
	}
}

template <typename T>
void ordenarDescendente(T *arreglo,int n){
	for(int i=0;i<n;i++){
		for(int j=0;j<(n-1);j++){
			if(arreglo[j] < arreglo[j+1]){
				intercambiar(arreglo[j],arreglo[j+1]);
			}
		}
	}
}
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Ordenar.h"
using namespace std;

template <typename T>
void pedirDatos(T *arreglo,int n){
	for(int i=0;i<n;i++){
		cout<<"Digite un elemento["<<i<<"]: ";
		cin>>arreglo[i];
	}
}

template <typename T>
void mostrarArreglo(T *arreglo,int n){
	for(int i=0;i<n;i++){
		cout<<"Elemento["<<i<<"]: "<<arreglo[i]<<endl;
	}
}

int main(int argc, char** argv) {
	int nElementos;
	
	cout<<"Digite la cantidad de elementos del arreglo: ";
	cin>>nElementos;
	
	char *elementos = new char[nElementos];
	
	cout<<"\nPidiendo los elementos del arreglo:"<<endl;
	pedirDatos(elementos,nElementos);
	
	//Ordenamos los elementos del arreglo Ascendentemente
	ordenarAscendente(elementos,nElementos);
	
	cout<<"\nArreglo ordenado Ascendentemente: "<<endl;
	mostrarArreglo(elementos,nElementos);
	
	//Ordenamos los elementos del arreglo Descendentemente
	ordenarDescendente(elementos,nElementos);
	
	cout<<"\nArreglo ordenado Descendentemente: "<<endl;
	mostrarArreglo(elementos,nElementos);
	
	
	delete[] elementos;
	return 0;
}
```
</details>

##### 3. Defina una plantilla para la clase Materia, de tal manera que el tipo de dato del atributo calificación sea del tipo T. Esto permitirá crear objetos de tipo materia que tengan calificaciones que sean: números enteros, números decimales y letras. 
- **Cree un objeto de tipo Materia usando el tipo int. Imprima los valores de los atributos del objeto creado.**
- **Cree un objeto de tipo Materia usando el tipo float.**
- **Cree un objeto de tipo Materia usando el tipo char.**
- **Incluya un método en la clase que permita modificar la calificación de una materia.**

<details>
<summary>Materia.h</summary>

```c++
#include<iostream>
using namespace std;

template <class T>
class Materia{
	private:
		string nombreMateria;
		int clave;
		T calificacion;
	
	public:
		Materia(string nombreMateria,int clave,T calificacion){
			this->nombreMateria = nombreMateria;
			this->clave = clave;
			this->calificacion = calificacion;
		}
		
		void mostrarDatos(){
			cout<<"Nombre Materia: "<<nombreMateria<<endl;
			cout<<"Clave: "<<clave<<endl;
			cout<<"Calificacion: "<<calificacion<<endl;
		}
		
		void setCalificacion(T calificacion){
			this->calificacion = calificacion;
		}
		
		T getCalificacion(){
			return calificacion;
		}
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Materia.h"
using namespace std;

int main(int argc, char** argv) {
	Materia <int> curso1("Algoritmos",1,15);
	Materia <float> curso2("Matematicas",2,18.89);
	Materia <char> curso3("Lenguaje",3,'A');
	
	cout<<"Mostrando datos del curso 1: "<<endl;
	curso1.mostrarDatos();
	
	cout<<"\nMostrando datos del curso 2: "<<endl;
	curso2.mostrarDatos();
	
	cout<<"\nMostrando datos del curso 3: "<<endl;
	curso3.mostrarDatos();
	
	curso1.setCalificacion(19);
	cout<<"\nLa nueva calificacion de curso 1 es: "<<curso1.getCalificacion()<<endl;


	return 0;
}
```
</details>

##### 4. Defina una plantilla para la clase Arreglo, la cuál podrá definir valores de distinto tipo, el cuál se definirá en el momento de la instancia, el programa deberá tener un menú con las siguientes opciones: 
- **Agregar un nuevo elemento al arreglo**
- **Comprobar el espacio en el arreglo**
- **Ver arreglo**
- **Vaciar arreglo**
- **Salir**

<details>
<summary>Arreglo.h</summary>

```c++
#include<iostream>
using namespace std;

template <class T>
class Arreglo{
	private:
		T* arreglo;
		int indice;
		int nElementos;
	
	public:
		Arreglo(int n){
			arreglo = new T[n];
			indice = 0;
			nElementos = n;
		}
		
		~Arreglo(){
			delete[] arreglo;
		}
		
		void agregar(T elemento){
			arreglo[indice++] = elemento;
		}
		
		bool arregloLleno(){
			if(indice>=nElementos){
				return true;
			}
			else{
				return false;
			}
		}
		
		void mostrarArreglo(){
			for(int i=0;i<indice;i++){
				cout<<"Elemento["<<i<<"]: "<<arreglo[i]<<endl;
			}
		}
		
		void vaciarArreglo(){
			for(int i=0;i<indice;i++){
				arreglo[i] = NULL;
			}
			indice=0;
		}
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include <stdlib.h>
#include "Arreglo.h"
using namespace std;

void opciones(){
	cout<<"\t.:MENU:."<<endl;
	cout<<"1. Agregar un nuevo elemento al arreglo"<<endl;
	cout<<"2. Comprobar el espacio en el arreglo"<<endl;
	cout<<"3. Ver arreglo"<<endl;
	cout<<"4. Vaciar arreglo"<<endl;
	cout<<"5. Salir"<<endl;
	cout<<"Digite una opcion de menu: ";
}

int main(int argc, char** argv) {
	Arreglo <char> arreglo1(5);
	int opcion;
	char elemento;
	
	do{
		opciones();
		cin>>opcion;
		
		switch(opcion){
			case 1: 
					if(arreglo1.arregloLleno()){
						cout<<"\nEl arreglo esta lleno, no puede agregar mas elementos"<<endl;
					}
					else{
						cout<<"\nDigite un elemento a agregar: ";
						cin>>elemento;
						arreglo1.agregar(elemento);
					}
					break;
			case 2: 
					if(arreglo1.arregloLleno()){
						cout<<"\nEl arreglo esta lleno"<<endl;
					}
					else{
						cout<<"El arreglo aun no esta lleno"<<endl;
					}
					break;
			case 3: 
					cout<<"\nLos elementos del arreglo son: "<<endl;
					arreglo1.mostrarArreglo();
					break;
			case 4: 
					cout<<"Vaciando el arreglo"<<endl;
					arreglo1.vaciarArreglo();
					break;
			case 5: break;
			default: cout<<"Se equivoco de opcion de menu"<<endl;
		}
		
		cout<<endl;
		system("pause");
		system("cls");
	}while(opcion!=5);
	
	return 0;
}
```
</details>