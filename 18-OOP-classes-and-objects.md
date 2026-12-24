<h1 align="center">18 POO - Clases y Objetos en C++</h1>

<p align="justify">En esta unidad se estudian los fundamentos de la programación orientada a objetos (POO) en C++, mediante el uso de clases y objetos para representar entidades y organizar sus características y funcionalidades. Se aprenderá a definir clases como estructuras que agrupan atributos y métodos, establecer controles de acceso a sus miembros y aplicar el concepto de encapsulación de datos. A través de los ejercicios, se trabajará con la creación de clases para representar fechas, figuras geométricas, posiciones dentro de un tablero, vehículos y atletas. También se utilizarán constructores, métodos para consultar y modificar información, objetos mediante punteros, arreglos de objetos y métodos estáticos para realizar operaciones sobre conjuntos de instancias. Además, se abordará el concepto de tipos abstractos de datos (TAD) y su relación con las clases.
</p>

## Conceptos principales
- **Clases:** definición de estructuras que agrupan atributos y métodos para representar entidades.
- **Objetos:** instancias de una clase que contienen sus propios atributos y permiten utilizar sus métodos.
- **Atributos:** variables miembro que representan las características o el estado de un objeto.
- **Métodos:** funciones miembro que definen las operaciones y funcionalidades de los objetos.
- **Encapsulación de datos:** agrupación y protección de los atributos y métodos dentro de una clase.
- **Especificadores de acceso:** utilización de private y public para controlar el acceso a los miembros de una clase.
- **Constructores:** métodos especiales utilizados para inicializar los atributos al crear objetos.
- **Sobrecarga de constructores:** definición de varios constructores con diferentes parámetros para permitir distintas formas de inicializar objetos.
- **Punteros a objetos:** utilización de punteros para crear y acceder a objetos mediante direcciones de memoria.
- **Asignación dinámica de memoria:** utilización de new y delete para reservar y liberar memoria de objetos y arreglos de objetos.
- **Arreglos de objetos:** almacenamiento y procesamiento de múltiples objetos pertenecientes a una misma clase.
- **Métodos estáticos:** funciones miembro que pertenecen a la clase y permiten realizar operaciones sin depender de un objeto específico.
- **Tipos abstractos de datos (TAD):** representación de datos mediante una estructura que define sus características y operaciones.

## Objetivos 
- Entender el concepto de encapsulación de datos a través de las clases.
- Definir clases como una estructura que encierra atributos y métodos.
- Especificar tipos abstractos de datos a través de una clases. 
- Establecer controles de acceso a los miembros de una clase.
- Identificar los métodos de una clase con el comportamiento o funcionalidad de los objetos.

## Apuntes
- **Clases y Objetos en C++ (POO)** → [Ver apunte](/notes/18.%20OOP-classes-and-objects.md) 
- **Tipos Abstractos de Datos en C++ (TAD)** → [Ver apunte](/notes/18.%20abstract-data-types.md) 

## Ejercicios

##### 1. Definir una clase DiaAnio con los atributos mes y día, los métodos igual() y visualizar(). El mes se registra como un valor entero (1, Enero, 2, Febrero, etc.). El día del mes se registra en otra variable entera día. Escribir un programa que compruebe si una fecha es su cumpleaños.

<details>
<summary>DiaAnio.cpp</summary>

```c++
#include<iostream>
#include "DiaAnio.h"

using namespace std; 

//Comprobamos la igualdad en las fechas
bool DiaAnio::igual(DiaAnio& d){
	if(dia==d.dia && mes==d.mes){
		return true;
	}
	else{
		return false;
	}
}

void DiaAnio::visualizar(){
	cout<<"Mostrando los datos: "<<endl;
	cout<<"Mes: "<<mes<<"\nDia: "<<dia<<endl;
}
```
</details>

<details>
<summary>DiaAnio.h</summary>

```c++
//Implementacion de la clase DiaAnio

class DiaAnio{
	//Atributos
	private: 
		int dia,mes; 
		
	//Métodos
	public: 
		DiaAnio(int _dia,int _mes){ //Constructor
			dia = _dia;
			mes = _mes; 
		}
		
		bool igual(DiaAnio& d);
		void visualizar();
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include <stdlib.h>
#include "DiaAnio.h"

using namespace std; 

int main(int argc, char** argv) {
	DiaAnio* hoy;
	DiaAnio* cumple; 
	int d,m;
	
	cout<<"Introduzca la fecha de hoy, dia: ";
	cin>>d;
	cout<<"Introduzca el numero de mes: ";
	cin>>m;
	hoy = new DiaAnio(d,m);
	
	cout<<"\nIntroduza la fecha de su cumpleaños, dia: ";
	cin>>d;
	cout<<"Introduzca el numero de mes: ";
	cin>>m;
	cumple = new DiaAnio(d,m);
	
	//mostramos las fecha
	hoy->visualizar();
	cout<<endl;
	cumple->visualizar();
	
	if(hoy->igual(*cumple)){
		cout<<"\nFeliz Cumpleaños!!!"<<endl;
	}
	else{
		cout<<"\nQue tenga un buen dia"<<endl;
	}
	
	system("pause");
	return 0;
}
```
</details>

##### 2. Construir un programa que calcule el área y el perímetro de un cuadrilátero dada la longitud de sus dos lados. Los valores de la longitud deberán introducirse por línea de ordenes. Si es un cuadrado, sólo se proporcionará la longitud de uno de los lados al constructor.
<details>
<summary>Cuadrilatero.cpp</summary>

```c++
#include<iostream>
#include "Cuadrilatero.h"
using namespace std;

float Cuadrilatero::obtenerPerimetro(){
	float perimetro = 2*(lado1+lado2);
	return perimetro;
}

float Cuadrilatero::obtenerArea(){
	float area = (lado1*lado2);
	return area;
}
```
</details>

<details>
<summary>Cuadrilatero.h</summary>

```c++
#include<iostream>
using namespace std;

class Cuadrilatero{
	//Atributos
	private: 
		float lado1,lado2;
	
	//Métodos
	public:
		Cuadrilatero(float lado1,float lado2){ //Constructor1
			this->lado1 = lado1;
			this->lado2 = lado2;
		}
		
		Cuadrilatero(float lado){ //Constructor2
			this->lado1 = this->lado2 = lado;
		}
		
		float obtenerPerimetro();
		float obtenerArea();
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Cuadrilatero.h"
using namespace std;

int main(int argc, char** argv) {
	Cuadrilatero* c1;
	float lado1,lado2;
	
	cout<<"Digite el lado1: ";
	cin>>lado1;
	cout<<"Digite el lado2: ";
	cin>>lado2;
	
	if(lado1==lado2){ //Es un cuadrado
		c1 = new Cuadrilatero(lado1);
	}
	else{
		c1 = new Cuadrilatero(lado1,lado2);
	}
	
	cout<<"El perimetro es: "<<c1->obtenerPerimetro()<<endl;
	cout<<"El area es: "<<c1->obtenerArea()<<endl;
	
	return 0;
}
```
</details>

##### 3. Construir un programa que permita dirigir el movimiento de un objeto dentro de un tablero y actualice su posición dentro del mismo. Los movimientos posibles son ARRIBA, ABAJO, IZQUIERDA y DERECHA. Tras cada movimiento el programa mostrará la nueva dirección elegida y las coordenadas de situación del objeto dentro del tablero.

<details>
<summary>Tablero.cpp</summary>

```c++
#include<iostream>
#include "Tablero.h"
using namespace std;

void Tablero::moverArriba(int n){
	y += n;
}

void Tablero::moverAbajo(int n){
	y -= n;
}

void Tablero::moverDerecha(int n){
	x += n;
}

void Tablero::moverIzquierda(int n){
	x -= n;
}

int Tablero::getX(){
	return x;
}

int Tablero::getY(){
	return y;
}
```
</details>

<details>
<summary>Tablero.h</summary>

```c++
#include<iostream>
using namespace std;

class Tablero{
	private:
		int x,y;
	
	public:
		Tablero(int x,int y){ //Constructor
			this->x = x;
			this->y = y;
		}
		
		void moverArriba(int);
		void moverAbajo(int);
		void moverDerecha(int);
		void moverIzquierda(int);
		int getX();
		int getY();
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Tablero.h"
using namespace std;

int main(int argc, char** argv) {
	Tablero* ob1;
	int x,y,opcion,n;
	
	cout<<"Digite la posicion inicial del objeto: "<<endl;
	cout<<"Posicion X: "; cin>>x;
	cout<<"Posicion Y: "; cin>>y;
	
	ob1 = new Tablero(x,y);
	
	do{
		cout<<"\n\t.:MENU:."<<endl;
		cout<<"1. Mover Arriba"<<endl;
		cout<<"2. Mover Abajo"<<endl;
		cout<<"3. Mover Derecha"<<endl;
		cout<<"4. Mover Izquierda"<<endl;
		cout<<"5. Salir"<<endl;
		cout<<"Digite una opcion: ";
		cin>>opcion;
		
		if(opcion>=1 && opcion<=4){
			cout<<"\nDigite cuantas posiciones desea mover: ";
			cin>>n;
		}
		
		switch(opcion){
			case 1: ob1->moverArriba(n); break;
			case 2: ob1->moverAbajo(n); break;
			case 3: ob1->moverDerecha(n); break;
			case 4: ob1->moverIzquierda(n); break;
			case 5: break;
			default: cout<<"\nSe equivoco de opcion de menu"<<endl;
		}
		
		cout<<"\nPosicion Actual (X,Y): ("<<ob1->getX()<<","<<ob1->getY()<<")"<<endl;
		
			
	}while(opcion != 5);
	return 0;
}
```
</details>

##### 4. Construir un programa que dada una serie de vehículos caracterizados por su marca, modelo y precio, imprima las propiedades del vehículo más barato. Para ello, se deberán leer por teclado las características de cada vehículo y crear un clase que represente a cada uno de ellos.

<details>
<summary>Vehiculo.cpp</summary>

```c++
#include<iostream>
#include "Vehiculo.h"
using namespace std;

float Vehiculo::getPrecio(){
	return precio;
}

void Vehiculo::mostrarDatos(){
	cout<<"Marca: "<<marca<<endl;
	cout<<"Modelo: "<<modelo<<endl;
	cout<<"Precio: "<<precio<<endl;
}

int Vehiculo::indiceMBarato(Vehiculo coches[],int n){
	int indice = 0;
	float precio;
	
	precio = coches[0].getPrecio();
	for(int i=1;i<n;i++){
		if(coches[i].getPrecio() < precio){
			precio = coches[i].getPrecio();
			indice = i;
		}
	}
	
	return indice;
}
```
</details>

<details>
<summary>Vehiculo.h</summary>

```c++
#include<iostream>
using namespace std;

class Vehiculo{
	private:
		string marca,modelo;
		float precio;
	
	public: 
		Vehiculo(string marca,string modelo,float precio){ //Constructor1
			this->marca = marca;
			this->modelo = modelo;
			this->precio = precio;
		}
		
		Vehiculo(){ //Constructor por Defecto
			
		}
		
		~Vehiculo(){
			
		}
		
		float getPrecio();
		void mostrarDatos();
		static int indiceMBarato(Vehiculo coches[],int n);				
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Vehiculo.h"
using namespace std;

int main(int argc, char** argv) {
	Vehiculo* coches;
	int numeroVehiculos,indiceBarato;
	string marca,modelo;
	float precio;
	
	cout<<"Digite el numero de vehiculos: ";
	cin>>numeroVehiculos;
	
	coches = new Vehiculo[numeroVehiculos]; //Arreglo de objetos
	
	for(int i=0;i<numeroVehiculos;i++){
		cout<<"\nDigite los datos del Vehiculo "<<(i+1)<<": "<<endl;
		cin.ignore();
		cout<<"Digite la marca: ";
		getline(cin,marca);
		cout<<"Digite el modelo: ";
		getline(cin,modelo);
		cout<<"Digite el precio: ";
		cin>>precio;
		
		coches[i] = Vehiculo(marca,modelo,precio);
	}
	
	indiceBarato = Vehiculo::indiceMBarato(coches,numeroVehiculos);
	
	cout<<"\nEl Vehiculo mas barato es: "<<endl;
	(coches+indiceBarato)->mostrarDatos();
	//coches[indiceBarato].mostrarDatos();
	
	delete[] coches;	
	return 0;
}
```
</details>

##### 5. Construir un programa para una competencia de atletismo, el programa debe gestionar una serie de atletas caracterizados por su número de atleta, nombre y tiempo de carrera, al final el programa debe mostrar los datos del atleta ganador de la carrera.

<details>
<summary>Atleta.cpp</summary>

```c++
#include <iostream>
#include "Atleta.h"
using namespace std;

float Atleta::getTiempoCarrera(){
	return tiempoCarrera;
}

void Atleta::mostrarDatos(){
	cout<<"Numero de Atleta: "<<numeroAtleta<<endl;
	cout<<"Nombre: "<<nombre<<endl;
	cout<<"Tiempo de Carrera: "<<tiempoCarrera<<endl;
}

int Atleta::indiceGanador(Atleta atletas[],int n){
	float tiempoCarrera;
	int indice = 0;
	
	tiempoCarrera = atletas[0].getTiempoCarrera();
	for(int i=1;i<n;i++){
		if(atletas[i].getTiempoCarrera() < tiempoCarrera){
			tiempoCarrera = atletas[i].getTiempoCarrera();
			indice = i;
		}
	}
	
	return indice;
}
```
</details>

<details>
<summary>Atleta.h</summary>

```c++
#include <iostream>
using namespace std;

class Atleta{
	private: 
		int numeroAtleta;
		string nombre;
		float tiempoCarrera;
	
	public:
		Atleta(int numeroAtleta,string nombre,float tiempoCarrera){
			this->numeroAtleta = numeroAtleta;
			this->nombre = nombre;
			this->tiempoCarrera = tiempoCarrera;
		}
		
		Atleta(){
			
		}
		
		~Atleta(){
			
		}
		
		float getTiempoCarrera();
		void mostrarDatos();
		static int indiceGanador(Atleta atletas[],int n);
};
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Atleta.h"
using namespace std;

int main(int argc, char** argv) {
	Atleta* atletas;
	int numeroAtletas,indiceAtleta;
	int numeroAtleta;
	string nombre;
	float tiempoCarrera;
	
	cout<<"Digite el numero de atletas a competir: ";
	cin>>numeroAtletas;
	
	atletas = new Atleta[numeroAtletas];
	
	for(int i=0;i<numeroAtletas;i++){
		cout<<"\nDigite los atributos del Atleta "<<(i+1)<<": "<<endl;
		
		cout<<"Digite el numero de atleta: ";
		cin>>numeroAtleta;
		cin.ignore();
		cout<<"Digite el nombre del atleta: ";
		getline(cin,nombre);
		cout<<"Digite el tiempo de carrera: ";
		cin>>tiempoCarrera;
		
		atletas[i] = Atleta(numeroAtleta,nombre,tiempoCarrera);
	}
	
	indiceAtleta = Atleta::indiceGanador(atletas,numeroAtletas);
	
	cout<<"\nEl atleta ganador de la carrera es: "<<endl;
	(atletas+indiceAtleta)->mostrarDatos();
	
	return 0;
}
```
</details>