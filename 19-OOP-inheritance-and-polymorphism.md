<h1 align="center">19. POO - Clases Derivadas - Herencia y Polimorfismo en C++</h1>

<p align="justify">En esta unidad se estudian las clases derivadas, la herencia y el polimorfismo en C++, conceptos fundamentales de la programación orientada a objetos que permiten extender las funcionalidades de una clase y establecer relaciones entre diferentes tipos de objetos. Se aprenderá a crear clases derivadas a partir de clases base, reutilizar sus atributos y métodos, y aplicar distintos tipos de herencia para organizar las características y comportamientos de las clases. A través de los ejercicios, se trabajará con herencia simple y múltiple mediante la creación de jerarquías de clases que representan mamíferos, alumnos, deportistas y miembros de un equipo de fútbol. También se abordarán las clases abstractas, las funciones virtuales y la ligadura para implementar el polimorfismo, permitiendo que diferentes objetos respondan de manera distinta a una misma operación.
</p>

## Conceptos principales
- **Clases derivadas:** creación de clases a partir de otras clases para heredar y ampliar sus atributos y métodos.
- **Clases base:** definición de clases que proporcionan atributos y métodos a las clases derivadas.
- **Herencia simple:** mecanismo mediante el cual una clase deriva de una única clase base.
- **Herencia múltiple:** mecanismo que permite que una clase herede características de dos o más clases base.
- **Constructores en clases derivadas:** inicialización de los atributos heredados y propios mediante constructores de las clases base y derivadas.
- **Clases abstractas:** definición de clases que contienen funciones virtuales puras y no pueden instanciarse directamente.
- **Funciones virtuales:** utilización de virtual para permitir que las clases derivadas redefinan el comportamiento de los métodos heredados.
- **Funciones virtuales puras:** declaración de métodos mediante = 0 para establecer operaciones que deben implementarse en las clases derivadas.
- **Ligadura dinámica:** asociación de una llamada a un método con su implementación correspondiente durante la ejecución del programa.
- **Polimorfismo:** capacidad de diferentes objetos de responder de distintas maneras a una misma llamada de método.
- **Punteros a la clase base:** utilización de punteros de una clase base para acceder a objetos de sus clases derivadas y aplicar el polimorfismo.

## Objetivos 
- Conocer el concepto de clases derivadas.
- Aprender a realizar herencia simple y múltiple.
- Conocer el concepto de ligadura y funciones virtuales.
- Manejar el conepto de polimorfismo.

## Apuntes
- **Clases Derivadas** → [Ver apunte](/notes/19.%20derived-classes.md) 
- **Tipos de Herencia** → [Ver apunte](/notes/19.%20inheritance-types.md) 
- **Herencia Múltiple** → [Ver apunte](/notes/19.%20multiple-inheritance.md)
- **Clases Abstractas** → [Ver apunte](/notes/19.%20abstract-classes.md)  
- **Polimorfismo** → [Ver apunte](/notes/19.%20polymorphism-cpp.md) 

## Ejercicios

##### 1. Considere la siguiente relación de herencia. Defina las clases Mamífero, Felino y GatoDomestico. Decida que atributos y métodos incluir de tal manera que su programa pueda: 
- **Declarar un objeto llamado minino de tipo GatoDomestico y otro llamado estrellaCirco de tipo Felino.**
- **Imprimir la dieta de minino y de estrellaCirco.**
- **Imprimir el año y lugar de nacimiento de minino y de estrellaCirco.**
- **Cambiar el nombre del dueño de minino.**
- **Imprimir la raza de minino y de estrellaCirco.**
- **Cambiar el nombre del circo en el que actúa estrellaCirco.**

<details>
<summary>Felino.h</summary>

```c++
#ifndef FELINO_H
#define FELINO_H

#include<iostream>
#include "Mamifero.h"
using namespace std;

class Felino : public Mamifero{
	private:
		string nombreCirco;
	
	public:
		Felino(int anioNacimiento,string lugarNacimiento,string raza,string nombreCirco) : Mamifero(anioNacimiento,lugarNacimiento,raza){
			this->nombreCirco = nombreCirco;
		}
		
		Felino(int anioNacimiento,string lugarNacimiento,string raza) : Mamifero(anioNacimiento,lugarNacimiento,raza){
			
		}
		
		~Felino(){
			
		}
		
		string imprimirDieta(){
			return "La dieta del felino es a base de carne";
		}
		
		void setNombreCirco(string nuevoNombre){
			this->nombreCirco = nuevoNombre;
		}
		
		string getNombreCirco(){
			return nombreCirco;
		}
};

#endif
```
</details>

<details>
<summary>GatoDomestico.h</summary>

```c++
#include<iostream>
#include "Felino.h"
using namespace std;

class GatoDomestico : public Felino{
	private:
		string nombreDuenio;
	
	public:
		GatoDomestico(int anioNacimiento,string lugarNacimiento,string raza,string nombreDuenio) : Felino(anioNacimiento,lugarNacimiento,raza){
			this->nombreDuenio = nombreDuenio;
		}
		
		~GatoDomestico(){
			
		}
		
		string imprimirDieta(){
			return "La dieta del gato es con Whiskas";
		}
		
		void setNombreDuenio(string nuevoNombre){
			this->nombreDuenio = nuevoNombre;
		}
		
		string getNombreDuenio(){
			return nombreDuenio;
		}
};
```
</details>

<details>
<summary>Mamifero.h</summary>

```c++
#ifndef MAMIFERO_H
#define MAMIFERO_H

#include<iostream>
using namespace std;

class Mamifero{
	private:
		int anioNacimiento;
		string lugarNacimiento,raza;
	
	public:
		Mamifero(int anioNacimiento,string lugarNacimiento,string raza){
			this->anioNacimiento = anioNacimiento;
			this->lugarNacimiento = lugarNacimiento;
			this->raza = raza;
		}
		
		~Mamifero(){
			
		}
		
		virtual string imprimirDieta()=0;
		
		int getAnioNacimiento(){
			return anioNacimiento;
		}
		
		string getLugarNacimiento(){
			return lugarNacimiento;
		}
		
		string getRaza(){
			return raza;
		}
};

#endif
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "GatoDomestico.h"
#include "Felino.h"
using namespace std;

int main(int argc, char** argv) {
	GatoDomestico* minino = new GatoDomestico(2015,"Trujillo","Gato persa","Alejandro Taboada");
	Felino* estrellaCirco = new Felino(2014,"La india","Tigre de Bengala","Espectacular");
	
	cout<<"Dietas: "<<endl;
	cout<<"Gato: "<<minino->imprimirDieta()<<endl;
	cout<<"Felino: "<<estrellaCirco->imprimirDieta()<<endl;
	
	cout<<"\nAnio Nacimiento - Lugar Nacimiento: "<<endl;
	cout<<"Gato: "<<minino->getAnioNacimiento()<<" - "<<minino->getLugarNacimiento()<<endl;
	cout<<"Felino: "<<estrellaCirco->getAnioNacimiento()<<" - "<<estrellaCirco->getLugarNacimiento()<<endl;
	
	cout<<"\nCambiar el nombre del dueño de Gato:"<<endl;
	string nuevoDuenio;
	cout<<"Digite el nombre del nuevo duenio: ";
	getline(cin,nuevoDuenio);
	minino->setNombreDuenio(nuevoDuenio);
	cout<<"El nuevo duenio es: "<<minino->getNombreDuenio()<<endl;
	
	cout<<"\nRaza:"<<endl;
	cout<<"Gato: "<<minino->getRaza()<<endl;
	cout<<"Felino: "<<estrellaCirco->getRaza()<<endl;
	
	cout<<"\nCambiar el nombre del circo:"<<endl;
	string nuevoCirco;
	cout<<"Digite el nombre del nuevo circo: ";
	getline(cin,nuevoCirco);
	estrellaCirco->setNombreCirco(nuevoCirco);
	cout<<"El nuevo circo es: "<<estrellaCirco->getNombreCirco()<<endl;
	
	delete minino;
	delete estrellaCirco;
	return 0;
}
```
</details>

##### 2. Considere la siguiente relación de herencia, la cual involucra tres clases: Alumno, Deportista y BecadoDeporte. Esta última representa a aquellos alumnos que son deportistas y que por esa razón han recibido una beca especial del gobierno para premiar sus esfuerzos. Decida qué atributos y métodos incluir de tal manera que su programa pueda: 

- **Declarar dos objetos llamados alumnoJuan y alumnoPedro de tipo Alumno.**
- **Declarar un objeto llamado deporLuis de tipo Deportista.**
- **Declarar dos objetos llamados bdAna y bdCarmen de tipo BecadoDeporte.**
- **Imprimir los datos de todos los objetos declarados.**
- **Actualizar el nombre de la carrera que están estudiando alumnoJuan y bdAna. El dato dado por el usuario será  el nombre de la nueva carrera.**
- **Actualizar el nombre del entrenador deporLuis y bdCarmen. El dato dado por el usuario será el nombre del nuevo entrenador.**
- **Actualizar el monto de la beca de bdAna y bdCarmen. El dato dado por el usuario será el porcentaje de incremento de la beca actual.**

<details>
<summary>Alumno.h</summary>

```c++
#ifndef ALUMNO_H
#define ALUMNO_H

#include<iostream>
using namespace std;

class Alumno{
	private:
		string nombreCarrera;
	
	public:
		Alumno(string nombreCarrera){
			this->nombreCarrera = nombreCarrera;
		}
		
		~Alumno(){
			
		}
		
		void mostrarDatos(){
			cout<<"Nombre Carrera: "<<nombreCarrera<<endl;
		}
		
		void setNombreCarrera(string nuevoNombre){
			this->nombreCarrera = nuevoNombre;
		}
		
		string getNombreCarrera(){
			return nombreCarrera;
		}
};

#endif
```
</details>

<details>
<summary>BecadoDeporte.h</summary>

```c++
#include<iostream>
#include "Alumno.h"
#include "Deportista.h"
using namespace std;

class BecadoDeporte : public Alumno, public Deportista{
	private:
		float montoBeca;
	
	public: 
		BecadoDeporte(string nombreCarrera,string nombreEntrenador,float montoBeca) : Alumno(nombreCarrera) , Deportista(nombreEntrenador){
			this->montoBeca = montoBeca;
		} 
		
		~BecadoDeporte(){
			
		}
		
		void mostrarDatos(){
			Alumno::mostrarDatos();
			Deportista::mostrarDatos();
			cout<<"Monto Beca: "<<montoBeca<<endl;
		}
		
		void setMontoBeca(float n){
			float incremento = (montoBeca*n)/100;
			this->montoBeca += incremento;
		}
		
		float getMontoBeca(){
			return montoBeca;
		}
};
```
</details>

<details>
<summary>Deportista.h</summary>

```c++
#ifndef DEPORTISTA_H
#define DEPORTISTA_H

#include<iostream>
using namespace std;

class Deportista{
	private:
		string nombreEntrenador;
	
	public:
		Deportista(string nombreEntrenador){
			this->nombreEntrenador = nombreEntrenador;
		}
		
		~Deportista(){
			
		}
		
		void mostrarDatos(){
			cout<<"Nombre Entrenador: "<<nombreEntrenador<<endl;
		}
		
		void setNombreEntrenador(string nuevoNombre){
			this->nombreEntrenador = nuevoNombre;
		}
		
		string getNombreEntrenador(){
			return nombreEntrenador;
		}
};

#endif
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include "Alumno.h"
#include "Deportista.h"
#include "BecadoDeporte.h"
using namespace std;

int main(int argc, char** argv) {
	Alumno* alumnoJuan = new Alumno("Informatica");
	Alumno* alumnoPedro = new Alumno("Sistemas");
	Deportista* deporLuis = new Deportista("Popeye");
	BecadoDeporte* bdAna = new BecadoDeporte("Administracion","Luis",1200);
	BecadoDeporte* bdCarmen = new BecadoDeporte("Contabilidad","La roca",1350);
	
	cout<<"Mostrando Datos: "<<endl;
	cout<<"Mostrando Datos de alumnoJuan: "<<endl;
	alumnoJuan->mostrarDatos();
	cout<<"Mostrando Datos de alumnoPedro"<<endl;
	alumnoPedro->mostrarDatos();
	cout<<"Mostrando Datos de deporLuis"<<endl;
	deporLuis->mostrarDatos();
	cout<<"Mostrando Datos de bdAna"<<endl;
	bdAna->mostrarDatos();
	cout<<"Mostrando Datos de bdCarmen"<<endl;
	bdCarmen->mostrarDatos();
	
	string nuevaCarrera;
	cout<<"\nDigite la nueva carrera de alumnoJuan: ";
	getline(cin,nuevaCarrera);
	alumnoJuan->setNombreCarrera(nuevaCarrera);
	cout<<"Digite la nueva carrera de bdAna: ";
	getline(cin,nuevaCarrera);
	bdAna->setNombreCarrera(nuevaCarrera);
	cout<<"\nLa nueva carrera de alumnoJuan es: "<<alumnoJuan->getNombreCarrera()<<endl;
	cout<<"La nueva carrera de bdAna es: "<<bdAna->getNombreCarrera()<<endl;
	
	string nuevoEntrenador;
	cout<<"\nDigite el nuevo Entrenador de deporLuis: ";
	getline(cin,nuevoEntrenador);
	deporLuis->setNombreEntrenador(nuevoEntrenador);
	cout<<"Digite el nuevo Entrenador de bdCarmen: ";
	getline(cin,nuevoEntrenador);
	bdCarmen->setNombreEntrenador(nuevoEntrenador);
	cout<<"\nEl nuevo entrenador de deporLuis es: "<<deporLuis->getNombreEntrenador()<<endl;
	cout<<"El nuevo entrenador de bdCarmen es: "<<bdCarmen->getNombreEntrenador()<<endl;

	float incremento;
	cout<<"\nDigite el incremento de bdAna: ";
	cin>>incremento;
	bdAna->setMontoBeca(incremento);
	cout<<"Digite el incremento de bdCarmen: ";
	cin>>incremento;
	bdCarmen->setMontoBeca(incremento);
	cout<<"\nEl nuevo monto Beca de bdAna es: "<<bdAna->getMontoBeca()<<endl;
	cout<<"El nuevo monto Beca de bdCarmen es: "<<bdCarmen->getMontoBeca()<<endl;
	
	delete alumnoJuan;
	delete alumnoPedro;
	delete deporLuis;
	delete bdAna;
	delete bdCarmen;
	return 0;
}
```
</details>

##### 3. Crear un programa para simular un equipo de futbol (futbolista, entrenador y doctor), para lo cual tendremos lo siguiente: Una clase base Persona, que tendrá los siguientes datos: nombre, apellido, edad. La clase derivada Futbolista tendrá los siguientes datos: dorsal y posición. La clase derivada Entrenador tendrá de dato la estrategia que utiliza. La clase derivada Medico, la titulación y los años de experiencia. Hacer un menú donde se tengan las siguientes opciones:

1. **Viaje en equipo**
2. **Entrenamiento**
3. **Partido de futbol**
4. **Planificar entrenamiento**
5. **Entrevista**
6. **Curar lesión** 

<details>
<summary>Entrenador.h</summary>

```c++
#include<iostream>
#include "Persona.h"
using namespace std;

class Entrenador : public Persona{
	private:
		string estrategia;
	
	public:
		Entrenador(string nombre,string apellido,int edad,string estrategia) : Persona(nombre,apellido,edad){
			this->estrategia = estrategia;
		}
		
		~Entrenador(){
			
		}
		
		void partidoFutbol(){
			cout<<"Dirige el partido de futbol"<<endl;
		}
		
		void entrenamiento(){
			cout<<"Dirige el entrenamiento"<<endl;
		}
		
		void planificarEntrenamiento(){
			cout<<"Planifica el entrenamiento"<<endl;
		}
};
```
</details>

<details>
<summary>Futbolista.h</summary>

```c++
#include<iostream>
#include "Persona.h"
using namespace std;

class Futbolista : public Persona{
	private:
		int dorsal;
		string posicion;
	
	public:
		Futbolista(string nombre,string apellido,int edad,int dorsal,string posicion) : Persona(nombre,apellido,edad){
			this->dorsal = dorsal;
			this->posicion = posicion;
		}
		
		~Futbolista(){
			
		}
		
		void partidoFutbol(){
			cout<<"Juega el partido de futbol"<<endl;
		}
		
		void entrenamiento(){
			cout<<"Entrena"<<endl;
		}
		
		void entrevista(){
			cout<<"Da una entrevista"<<endl;
		}
};
```
</details>

<details>
<summary>Medico.h</summary>

```c++
#include<iostream>
#include "Persona.h"
using namespace std;

class Medico : public Persona{
	private:
		string titulacion;
		int aniosExperiencia;
	
	public:
		Medico(string nombre,string apellido,int edad,string titulacion,int aniosExperiencia) : Persona(nombre,apellido,edad){
			this->titulacion = titulacion;
			this->aniosExperiencia = aniosExperiencia;
		}
		
		~Medico(){
			
		}
		
		void partidoFutbol(){
			cout<<"Da asistencia en el partido de futbol"<<endl;
		}
		
		void entrenamiento(){
			cout<<"Da asistencia en el entrenamiento"<<endl;
		}
		
		void curarLesion(){
			cout<<"Curar Lesion"<<endl;
		}
};
```
</details>

<details>
<summary>Persona.h</summary>

```c++
#ifndef PERSONA_H
#define PERSONA_H

#include<iostream>
using namespace std;

class Persona{
	protected:
		string nombre;
		string apellido;
		int edad;
	
	public:
		Persona(string nombre,string apellido,int edad){
			this->nombre = nombre;
			this->apellido = apellido;
			this->edad = edad;
		}
		
		~Persona(){
			
		}
		
		string getNombre(){
			return nombre;
		}
		
		string getApellido(){
			return apellido;
		}
		
		int getEdad(){
			return edad;
		}
		
		void viajar(){
			cout<<"Viajar"<<endl;
		}
		
		virtual void partidoFutbol()=0;
		virtual void entrenamiento()=0;
};

#endif
```
</details>

<details>
<summary>main.cpp</summary>

```c++
#include <iostream>
#include <stdlib.h>
#include "Persona.h"
#include "Futbolista.h"
#include "Entrenador.h"
#include "Medico.h"
using namespace std;

Persona* equipo[4];

void viajarE(){
	for(int i=0;i<4;i++){
		cout<<equipo[i]->getNombre()<<" "<<equipo[i]->getApellido()<<" -> ";
		equipo[i]->viajar();
	}
}

void entrenamientoE(){
	for(int i=0;i<4;i++){
		cout<<equipo[i]->getNombre()<<" "<<equipo[i]->getApellido()<<" -> ";
		equipo[i]->entrenamiento();
	}
}

void partidoFutbolE(){
	for(int i=0;i<4;i++){
		cout<<equipo[i]->getNombre()<<" "<<equipo[i]->getApellido()<<" -> ";
		equipo[i]->partidoFutbol();
	}
}

void planificarEntrenamientoE(){
	cout<<equipo[2]->getNombre()<<" "<<equipo[2]->getApellido()<<" -> ";
	((Entrenador *)equipo[2])->planificarEntrenamiento();
}

void entrevistaE(){
	cout<<equipo[0]->getNombre()<<" "<<equipo[0]->getApellido()<<" -> ";
	((Futbolista *)equipo[0])->entrevista();
	
	cout<<equipo[1]->getNombre()<<" "<<equipo[1]->getApellido()<<" -> ";
	((Futbolista *)equipo[1])->entrevista();
}

void curarLesionE(){
	cout<<equipo[3]->getNombre()<<" "<<equipo[3]->getApellido()<<" -> ";
	((Medico *)equipo[3])->curarLesion();
}

void menu(){
	int opcion;
	
	do{
		cout<<"\t.:MENU:."<<endl;
		cout<<"1. Viaje en equipo"<<endl;
		cout<<"2. Entrenamiento"<<endl;
		cout<<"3. Partido de futbol"<<endl;
		cout<<"4. Planificar entrenamiento"<<endl;
		cout<<"5. Entrevista"<<endl;
		cout<<"6. Curar lesion"<<endl;
		cout<<"7. Salir"<<endl;
		cout<<"Digite una opcion: ";
		cin>>opcion;
		cout<<endl;
		
		switch(opcion){
			case 1: //Viaje en equipo
					viajarE();
					break;
			case 2: //Entrenamiento
					entrenamientoE();
					break;
			case 3: //Partido de futbol
					partidoFutbolE();
					break;
			case 4: //Planificar entrenamiento
					planificarEntrenamientoE();
					break;
			case 5: //Entrevista
					entrevistaE();
					break;
			case 6: //Curar lesion
					curarLesionE();
					break;
			case 7: break;
			default: cout<<"\nSe equivoco de opcion de menu"<<endl;
		}
		cout<<endl;
		system("pause");
		system("cls");
	}while(opcion!=7);
}

int main(int argc, char** argv) {
	equipo[0] = new Futbolista("Gonzalo","Higuain",30,9,"Delantero");
	equipo[1] = new Futbolista("Paulo","Dybala",24,10,"Delantero");
	equipo[2] = new Entrenador("Massimiliano","Allegri",50,"Defensiva");
	equipo[3] = new Medico("Alex","Marroni",59,"Fisioterapeuta",20);
		
	menu();
	
	return 0;
}
```
</details>