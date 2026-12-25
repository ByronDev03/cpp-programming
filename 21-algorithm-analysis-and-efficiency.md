<h1 align="center">21. Análisis y Eficiencia de Algoritmos</h1>

<p align="justify">En esta unidad se estudia el análisis y la eficiencia de los algoritmos en C++, abordando los conceptos fundamentales de algoritmos, programas, tipos de datos y estructuras de datos. Se aprenderá a evaluar el comportamiento de un algoritmo, considerando su rendimiento, eficiencia y exactitud, con el propósito de comprender cómo influye la cantidad de operaciones realizadas en su tiempo de ejecución. A través de los ejercicios, se analizará la complejidad de diferentes funciones y estructuras de control, identificando el costo de las instrucciones básicas, los ciclos y los ciclos anidados. También se trabajará con la notación O-Grande (Big O), sus propiedades matemáticas y su aplicación para determinar la complejidad constante, lineal, logarítmica y cuadrática de distintos algoritmos.</p>

## Conceptos principales
- **Algoritmos y programas:** comprensión de sus conceptos fundamentales y su relación con la resolución de problemas mediante instrucciones.
- **Análisis de algoritmos:** estudio del comportamiento y los recursos que requiere un algoritmo para ejecutarse.
- **Rendimiento de algoritmos:** evaluación del comportamiento de un programa en función de las operaciones que realiza.
- **Eficiencia y exactitud:** análisis de la eficiencia y la corrección de los algoritmos para obtener resultados adecuados.
- **Eficiencia de ciclos:** análisis del número de iteraciones de estructuras repetitivas como `for` y `while`.
- **Notación O-Grande (Big O):** representación matemática del crecimiento de la complejidad de un algoritmo en función del tamaño de la entrada.
- **Propiedades de la notación O:** aplicación de las propiedades matemáticas para simplificar y determinar la complejidad de las funciones.
- **Complejidad de las instrucciones básicas de C++:** identificación del costo computacional de asignaciones, comparaciones, operaciones aritméticas y estructuras condicionales.
- **Complejidad constante O(1):** análisis de algoritmos que realizan una cantidad fija de operaciones.
- **Complejidad lineal O(n):** análisis de algoritmos cuyo número de operaciones crece proporcionalmente al tamaño de la entrada.
- **Complejidad logarítmica O(log n):** análisis de algoritmos en los que el tamaño del problema se reduce o los índices avanzan mediante factores multiplicativos.
- **Complejidad cuadrática O(n²):** análisis de algoritmos que utilizan ciclos anidados y cuyo número de operaciones crece aproximadamente con el cuadrado del tamaño de la entrada.

## Objetivos 
- Revisar los conceptos básicos de tipos de datos.
- Introducirse en las ideas fundamentales de estructuras de datos.
- Revisar el concepto de algoritmo y programa. 
- Entender los conceptos análisis, verificación y eficiencia de un algoritmo.
- Conocer las propiedades matemáticas de la notación O.
- Conocer la complejidad de las sentencias básicas de todo programa C++.

## Apuntes
- **Algoritmos y Programas** → [Ver apunte](/notes/21.%20algorithms-and-programs.md) 
- **Análisis de Rendimiento** → [Ver apunte](/notes/21.%20performance-analysis.md) 
- **Eficiencia y Exactitud** → [Ver apunte](/notes/21.%20efficiency-and-correctness.md)
- **Eficiencia de Bucles** → [Ver apunte](/notes/21.%20loop-efficiency.md)
- **Notación O-Grande** → [Ver apunte](/notes/21.%20big-o-notation.md)
- **Propiedades de la notación O** → [Ver apunte](/notes/21.%20properties-of-big-o-notation.md)
- **Complejidad de las sentencias básicas de C++** → [Ver apunte](/notes/21.%20basic-cpp-statements-complexity.md)

## Ejercicios

##### 1. Determinar la complejidad de la siguiente función: Función mayor
```cpp
double mayor(double x, double y) {
    if (x > y) { //O(1)
        return x;
    }
    else { //O(1)
        return y;
    }
}
```

<details>
<summary>Solución</summary>

**Paso 1. Identificar las instrucciones.**

La función contiene:

- Una comparación: `x > y`.
- Una instrucción `return x`.
- Una instrucción `return y`.

Cada una tiene complejidad constante O(1).

**Paso 2. Analizar la estructura condicional.**

La estructura `if/else` ejecuta solamente uno de los dos bloques, dependiendo de la condición.

Por lo tanto, se considera la complejidad máxima entre ambos bloques:

```math
T(n)=\max(O(1),O(1))
```

**Paso 3. Simplificar.**

```math
T(n)=O(1)
```

**Resultado final:**

```math
\boxed{O(1)}
```

**Interpretación:** La función tiene complejidad constante porque realiza una cantidad fija de operaciones, independientemente de los valores recibidos.

</details>

##### 2. Determinar la complejidad de la siguiente función: Mostrar arreglo
```cpp
void mostrarArreglo(double x[], int n) {
    int j;

    for (j = 0; j < n; j++) { //O(n)
        cout << x[j] << endl; //O(1)
    }
}
```

<details>
<summary>Solución</summary>

**Paso 1. Identificar las instrucciones.**

- Declaración de la variable `j`: O(1).
- Inicialización `j = 0`: O(1).
- Comparación `j < n`: se evalúa en cada iteración.
- Incremento `j++`: O(1) por iteración.
- Instrucción `cout`: O(1) por iteración.

**Paso 2. Determinar el número de iteraciones.**

El ciclo comienza con `j = 0` y termina cuando `j` alcanza `n`.

Por lo tanto, el cuerpo del ciclo se ejecuta `n` veces.

**Paso 3. Calcular la complejidad del ciclo.**

Cada iteración realiza operaciones de costo constante:

```math
T(n)=n\cdot O(1)
```

**Paso 4. Simplificar.**

```math
T(n)=O(n)
```

**Resultado final:**

```math
\boxed{O(n)}
```

**Interpretación:** La complejidad es lineal porque el tiempo de ejecución aumenta proporcionalmente al número de elementos del arreglo.

</details>

##### 3. Determinar la complejidad de la siguiente función: Suma con bucle logarítmico
```cpp
double suma(double d[], int n) {
    int k = 0, s = 0; //O(1)

    while (k < n) { //O(log₂ n)
        s += d[k];  //O(1)

        if (k == 0) { //O(1)
            k = 2;
        }
        else { //O(1)
            k *= 2;
        }
    }

    return s;
}
```

<details>
<summary>Solución</summary>

**Paso 1. Identificar las instrucciones.**

- Inicialización de `k` y `s`: O(1).
- Condición del `while`: O(1) por evaluación.
- Suma `s += d[k]`: O(1).
- Condición `if (k == 0)`: O(1).
- Asignación `k = 2`: O(1).
- Multiplicación `k *= 2`: O(1).
- Retorno `return s`: O(1).

**Paso 2. Analizar el comportamiento de la variable `k`.**

La variable `k` comienza en cero. En la primera iteración se establece en 2. Después, se multiplica por 2 en cada iteración.

Su comportamiento es:

| Iteración | Valor de `k` |
| ---:      |---:          |
| 1         | 0            |
| 2         | 2            |
| 3         | 4            |
| 4         | 8            |
| 5         | 16           |
| 6         | 32           |
| ...       | ...          |
| Última | Menor que `n`   |

**Paso 3. Determinar el número de iteraciones.**

Después de la primera iteración, los valores de `k` siguen una progresión geométrica:

```math
k=2,4,8,16,\ldots
```

En cada iteración se duplica el valor anterior.

Para determinar cuántas veces se puede multiplicar por 2 antes de alcanzar `n`, se plantea:

```math
2^i \geq n
```

Aplicando logaritmos:

```math
i\geq \log_2 n
```

Por lo tanto, el número de iteraciones es de orden logarítmico.

**Paso 4. Calcular la complejidad del ciclo.**

El cuerpo del ciclo tiene complejidad constante:

```math
T(n)=O(\log_2 n)\cdot O(1)
```

**Paso 5. Simplificar.**

```math
T(n)=O(\log_2 n)
```

**Resultado final:**

```math
\boxed{O(\log n)}
```

**Interpretación:** La función tiene complejidad logarítmica porque el valor de `k` se duplica en cada iteración, haciendo que el número de repeticiones crezca lentamente conforme aumenta `n`.

</details>

##### 4. Determinar la complejidad de la siguiente función: Transpuesta de una matriz
```cpp
void traspuesta(float d[][M], int n) {
    int i, j;

    for (i = n - 2; i > 0; i--) { //O(n)
        for (j = i + 1; j < n; j++) { //O(n)
            float t;

            t = d[j][i]; //O(1)
            d[j][i] = d[i][j]; //O(1)
            d[i][j] = t; //O(1)
        }
    }
}
```

<details>
<summary>Solución</summary>

**Paso 1. Identificar las estructuras de control.**

La función contiene dos ciclos `for` anidados:

- Un ciclo externo controlado por `i`.
- Un ciclo interno controlado por `j`.

Dentro del ciclo interno se realizan operaciones de intercambio de elementos de la matriz.

**Paso 2. Determinar las iteraciones del ciclo externo.**

El ciclo externo comienza en `i = n - 2` y termina cuando `i` deja de ser mayor que cero.

Por lo tanto, se ejecuta aproximadamente `n` veces.

Su complejidad es:

```math
O(n)
```

**Paso 3. Determinar las iteraciones del ciclo interno.**

El ciclo interno comienza en `j = i + 1` y termina cuando `j` alcanza `n`.

Para cada iteración del ciclo externo, el número de iteraciones internas depende del valor de `i`.

Su complejidad máxima es:

```math
O(n)
```

**Paso 4. Analizar las operaciones internas.**

Dentro del ciclo interno se realizan las siguientes instrucciones:

```cpp
float t;

t = d[j][i];
d[j][i] = d[i][j];
d[i][j] = t;
```

Estas instrucciones tienen complejidad constante:

```math
O(1)
```

**Paso 5. Calcular la complejidad total.**

Se multiplican las complejidades de los ciclos anidados y las operaciones internas:

```math
T(n)=O(n)\cdot O(n)\cdot O(1)
```

**Paso 6. Simplificar.**

```math
T(n)=O(n^2)
```

**Resultado final:**

```math
\boxed{O(n^2)}
```

**Interpretación:** La función tiene complejidad cuadrática porque contiene dos ciclos anidados. A medida que aumenta el tamaño de la matriz, el número de operaciones crece aproximadamente con el cuadrado de `n`.

</details>

## Resumen de complejidades
| Ejercicio | Función            | Complejidad                                         | Tipo        |
| ---       | ---                | ---                                                 | ---         |
| 1         | `mayor()`          | O(1) + O(1) = O(1)                                  | Constante   |
| 2         | `mostrarArreglo()` | O(n) * O(1) = O(n)                                  | Lineal      |
| 3         | `suma()`           | O(1) + $O(\log_{2} n)$ * O(1) = $O(\log_{2} n)$     | Logarítmica |
| 4         | `traspuesta()`     | O(n) * O(n) * O(1) = O(n²)                          | Cuadrática  |