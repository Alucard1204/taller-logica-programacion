# Taller: Manejo de Arrays en Lógica de Programación

**Asignatura:** Lógica de Programación

**Tema:**  Arreglos (vectores y matrices)

**Estudiante:** Miller Alexander Garzon

**Fecha de entrega:** \[20-2026\]


## Parte 1: Resumen sobre arreglos

Un arreglo es una estructura de datos que guarda varios valores del mismo tipo bajo un solo nombre, y cada valor se identifica por su posición (índice). Omar Iván Trejos Buriticá lo describe como un conjunto de variables que se referencian por su posición relativa respecto al primer elemento. Lo compara con una fila de personas en un banco: "la quinta persona" es la que ocupa la posición 5.

Todo arreglo tiene cinco características: un tipo único para todos sus datos (entero, real, carácter), un nombre, una dimensión (cuántos elementos almacena, fijada al declararlo), un índice entero que indica la posición (empieza en 1 en pseudocódigo y en 0 en muchos lenguajes) y un tamaño total. Gracias a esto, un ciclo Para puede recorrer el arreglo y repetir una operación sobre todos sus elementos, sin escribir una variable por cada dato.

Existen dos tipos principales. Un vector es un arreglo unidimensional (una sola fila o columna), y basta un subíndice para ubicar cada elemento, por ejemplo notas[5]. Una matriz es un arreglo bidimensional organizado en filas y columnas, y necesita dos índices, fila y columna, por ejemplo tabla[3,4], que tiene 3 × 4 = 12 elementos. Para recorrer un vector se usa un ciclo; para una matriz se anidan dos, con el externo para las filas y el interno para las columnas. Así se resolvieron los ejercicios de este taller: sumar, buscar el mayor o el menor, contar valores, invertir, transponer y sumar filas y columnas. El autor también recomienda no sobredimensionar los vectores, para no desperdiciar memoria.

---

## Parte 2: Ejercicios resueltos

### Nivel básico (vectores)

#### Ejercicio 1: Llenar y mostrar un vector

*Enunciado: Leer 8 números enteros en un vector y mostrarlos en pantalla en el mismo orden en que fueron ingresados.*

**Pseudocódigo:**

```text
Algoritmo mostrar_vector
	Definir numeros, i Como Entero;
	Dimension numeros[8];
	Para i <- 0 Hasta 7 Con Paso 1 Hacer
		Escribir "Digite el numero ", i + 1, ":";
		Leer numeros[i];
	FinPara
	Escribir "Los numeros ingresados son:";
	Para i <- 0 Hasta 7 Con Paso 1 Hacer
		Escribir numeros[i];
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 5, 12, 8, 3, 20, 7, 15, 9

| i | Se lee | numeros[i] |
|---|---|---|
| 0 | 5 | 5 |
| 1 | 12 | 12 |
| 2 | 8 | 8 |
| 3 | 3 | 3 |
| 4 | 20 | 20 |
| 5 | 7 | 7 |
| 6 | 15 | 15 |
| 7 | 9 | 9 |

Salida (un valor por línea, en el mismo orden):

```text
5
12
8
3
20
7
15
9
```

#### Ejercicio 2: Suma de un vector

*Enunciado: Leer 6 números reales en un vector y calcular la suma de todos sus elementos. Mostrar el resultado.*

**Pseudocódigo:**

```text
Algoritmo suma_vector
	Definir numeros, suma Como Real
	Definir i Como Entero
	Dimension numeros[6]
	suma <- 0
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":"
		Leer numeros[i]
		suma <- suma + numeros[i]
	FinPara
	Escribir "La suma es: ", suma
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 2.5, 4, 1.5, 3, 6, 3

| i | numeros[i] | suma |
|---|---|---|
| (inicio) | - | 0 |
| 1 | 2.5 | 2.5 |
| 2 | 4 | 6.5 |
| 3 | 1.5 | 8 |
| 4 | 3 | 11 |
| 5 | 6 | 17 |
| 6 | 3 | 20 |

Salida: `La suma es: 20`

#### Ejercicio 3: Contar números pares

*Enunciado: Leer 10 números enteros en un vector y contar cuántos son pares y cuántos son impares. Mostrar ambos resultados.*

**Pseudocódigo:**

```text
Algoritmo contar_pares
	Definir numeros, i, pares, impares Como Entero
	Dimension numeros[10]
	pares <- 0
	impares <- 0
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":"
		Leer numeros[i]
		Si numeros[i] MOD 2 = 0 Entonces
			pares <- pares + 1
		SiNo
			impares <- impares + 1
		FinSi
	FinPara
	Escribir "Pares: ", pares
	Escribir "Impares: ", impares
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 4, 7, 10, 3, 8, 15, 22, 9, 6, 1

| i | numeros[i] | numeros[i] MOD 2 | ¿Par? | pares | impares |
|---|---|---|---|---|---|
| (inicio) | - | - | - | 0 | 0 |
| 1 | 4 | 0 | Sí | 1 | 0 |
| 2 | 7 | 1 | No | 1 | 1 |
| 3 | 10 | 0 | Sí | 2 | 1 |
| 4 | 3 | 1 | No | 2 | 2 |
| 5 | 8 | 0 | Sí | 3 | 2 |
| 6 | 15 | 1 | No | 3 | 3 |
| 7 | 22 | 0 | Sí | 4 | 3 |
| 8 | 9 | 1 | No | 4 | 4 |
| 9 | 6 | 0 | Sí | 5 | 4 |
| 10 | 1 | 1 | No | 5 | 5 |

Salida:

```text
Pares: 5
Impares: 5
```

#### Ejercicio 4: Promedio de un vector

*Enunciado: Leer 5 notas (reales) en un vector y calcular su promedio. Mostrar el promedio.*

**Pseudocódigo:**

```text
Algoritmo calcularPromedio
	Definir notas, suma, promedio,i Como Entero;
	Dimension notas[5]
	suma <- 0
	para i <- 1 hasta 5 con paso 1 Hacer
		Escribir "Escriba las nota"
		leer notas(i)
		suma <- suma + notas(i)
	FinPara
	promedio <- suma / 5 
	Escribir "la suma de las notas es:", suma
	Escribir  "El promedio es: ", promedio;
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 3, 4, 5, 2, 1

| i | notas[i] | suma |
|---|---|---|
| (inicio) | - | 0 |
| 1 | 3 | 3 |
| 2 | 4 | 7 |
| 3 | 5 | 12 |
| 4 | 2 | 14 |
| 5 | 1 | 15 |

promedio = 15 / 5 = 3

Salida:

```text
la suma de las notas es: 15
El promedio es: 3
```

#### Ejercicio 5: Mostrar en orden inverso

*Enunciado: Leer 7 números enteros en un vector y mostrarlos en pantalla en orden inverso (del último al primero).*

**Pseudocódigo:**

```text
Algoritmo orden_inverso
	Definir numeros, i Como Entero;
	Dimension numeros[7];
	Para i <- 1 Hasta 7 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	Escribir "Los numeros en orden inverso son:";
	Para i <- 7 Hasta 1 Con Paso -1 Hacer
		Escribir numeros[i];
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 10, 20, 30, 40, 50, 60, 70

| Lectura (i) | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| numeros[i] | 10 | 20 | 30 | 40 | 50 | 60 | 70 |

En el recorrido inverso, i va de 7 a 1 y se muestran numeros[7], numeros[6], ..., numeros[1].

Salida: `70 60 50 40 30 20 10` (un valor por línea).

---

### Nivel intermedio (vectores con lógica)

#### Ejercicio 6: Buscar el menor

*Enunciado: Leer 8 números enteros en un vector y determinar cuál es el menor y en qué posición se encuentra.*

**Pseudocódigo:**

```text
Algoritmo menor_vector
	Definir numeros, i, menor, posicion Como Entero;
	Dimension numeros[8];
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	menor <- numeros[1];
	posicion <- 1;
	Para i <- 2 Hasta 8 Con Paso 1 Hacer
		Si numeros[i] < menor Entonces
			menor <- numeros[i];
			posicion <- i;
		FinSi
	FinPara
	Escribir "El numero menor es ", menor, " en la posicion ", posicion;
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 14, 9, 23, 5, 18, 12, 7, 30

Inicio: menor = 14, posicion = 1

| i | numeros[i] | ¿numeros[i] < menor? | menor | posicion |
|---|---|---|---|---|
| 2 | 9 | 9 < 14 → Sí | 9 | 2 |
| 3 | 23 | 23 < 9 → No | 9 | 2 |
| 4 | 5 | 5 < 9 → Sí | 5 | 4 |
| 5 | 18 | 18 < 5 → No | 5 | 4 |
| 6 | 12 | 12 < 5 → No | 5 | 4 |
| 7 | 7 | 7 < 5 → No | 5 | 4 |
| 8 | 30 | 30 < 5 → No | 5 | 4 |

Salida: `El numero menor es 5 en la posicion 4`

#### Ejercicio 7: Contar un valor específico

*Enunciado: Leer 10 números enteros en un vector, luego leer un número adicional y determinar cuántas veces aparece ese número en el vector.*

**Pseudocódigo:**

```text
Algoritmo contar_valor
	Definir numeros, i, buscado, contador Como Entero;
	Dimension numeros[10];
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	Escribir "Digite el numero a buscar:";
	Leer buscado;
	contador <- 0;
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		Si numeros[i] = buscado Entonces
			contador <- contador + 1;
		FinSi
	FinPara
	Escribir "El numero ", buscado, " aparece ", contador, " veces";
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 3, 7, 3, 9, 3, 1, 7, 3, 5, 2. Número a buscar: 3

| i | numeros[i] | ¿= 3? | contador |
|---|---|---|---|
| (inicio) | - | - | 0 |
| 1 | 3 | Sí | 1 |
| 2 | 7 | No | 1 |
| 3 | 3 | Sí | 2 |
| 4 | 9 | No | 2 |
| 5 | 3 | Sí | 3 |
| 6 | 1 | No | 3 |
| 7 | 7 | No | 3 |
| 8 | 3 | Sí | 4 |
| 9 | 5 | No | 4 |
| 10 | 2 | No | 4 |

Salida: `El numero 3 aparece 4 veces`

#### Ejercicio 8: Vector de factoriales

*Enunciado: Leer 5 números enteros en un vector y calcular el factorial de cada uno, almacenándolos en otro vector. Mostrar ambos vectores.*

**Pseudocódigo:**

```text
Algoritmo vector_factoriales
	Definir numeros, i, j Como Entero;
	Definir factoriales Como Real;
	Dimension numeros[5], factoriales[5];
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer numeros[i];
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		factoriales[i] <- 1;
		Para j <- 2 Hasta numeros[i] Con Paso 1 Hacer
			factoriales[i] <- factoriales[i] * j;
		FinPara
	FinPara
	Escribir "Vector de numeros:";
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir numeros[i];
	FinPara
	Escribir "Vector de factoriales:";
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir factoriales[i];
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 3, 5, 1, 4, 2

| i | numeros[i] | Valores de j | Cálculo de factoriales[i] | factoriales[i] |
|---|---|---|---|---|
| 1 | 3 | 2, 3 | 1 → 1·2 = 2 → 2·3 = 6 | 6 |
| 2 | 5 | 2, 3, 4, 5 | 1 → 2 → 6 → 24 → 120 | 120 |
| 3 | 1 | (ninguno, 2 Hasta 1 no se ejecuta) | 1 | 1 |
| 4 | 4 | 2, 3, 4 | 1 → 2 → 6 → 24 | 24 |
| 5 | 2 | 2 | 1 → 2 | 2 |

Salida (un valor por línea):

```text
Vector de numeros:
3
5
1
4
2
Vector de factoriales:
6
120
1
24
2
```

#### Ejercicio 9: Invertir un vector

*Enunciado: Leer 6 números enteros en un vector y crear un nuevo vector con los elementos en orden inverso. Mostrar ambos vectores.*

**Pseudocódigo:**

```text
Algoritmo invertir_vector
	Definir original, invertido, i Como Entero;
	Dimension original[6], invertido[6];
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "Digite el numero ", i, ":";
		Leer original[i];
	FinPara
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		invertido[i] <- original[7 - i];
	FinPara
	Escribir "Vector original:";
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir original[i];
	FinPara
	Escribir "Vector invertido:";
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir invertido[i];
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas: 4, 8, 15, 16, 23, 42

| i | original[i] | invertido[i] = original[7 - i] | Valor |
|---|---|---|---|
| 1 | 4 | original[6] | 42 |
| 2 | 8 | original[5] | 23 |
| 3 | 15 | original[4] | 16 |
| 4 | 16 | original[3] | 15 |
| 5 | 23 | original[2] | 8 |
| 6 | 42 | original[1] | 4 |

Salida: el vector original muestra `4 8 15 16 23 42` y el invertido muestra `42 23 16 15 8 4` (un valor por línea).

#### Ejercicio 10: Suma de vectores

*Enunciado: Leer dos vectores de 5 elementos cada uno y crear un tercer vector que contenga la suma de los elementos correspondientes. Mostrar el vector resultante.*

**Pseudocódigo:**

```text
Algoritmo suma_vectores
	Definir A, B, C, i Como Entero;
	Dimension A[5], B[5], C[5];
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite A[", i, "]:";
		Leer A[i];
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Digite B[", i, "]:";
		Leer B[i];
	FinPara
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		C[i] <- A[i] + B[i];
	FinPara
	Escribir "Vector resultante:";
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir C[i];
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

| i | A[i] | B[i] | C[i] = A[i] + B[i] |
|---|---|---|---|
| 1 | 1 | 10 | 11 |
| 2 | 2 | 20 | 22 |
| 3 | 3 | 30 | 33 |
| 4 | 4 | 40 | 44 |
| 5 | 5 | 50 | 55 |

Salida: `Vector resultante: 11 22 33 44 55` (un valor por línea).

---

### Nivel avanzado (matrices)

#### Ejercicio 11: Llenar y mostrar una matriz

*Enunciado: Leer una matriz de 3x3 (9 números enteros) y mostrarla en pantalla en forma de tabla.*

**Pseudocódigo:**

```text
Algoritmo llenar_mostrar_matriz
	Definir tabla, i, j Como Entero;
	Dimension tabla[3,3];
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, ",", j, "]:";
			Leer tabla[i,j];
		FinPara
	FinPara
	Escribir "La matriz ingresada es:";
	Para i <- 1 Hasta 3 Con Paso 1 Hacer
		Para j <- 1 Hasta 3 Con Paso 1 Hacer
			Escribir Sin Saltar tabla[i,j], " ";
		FinPara
		Escribir "";
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Entradas (por filas): 1, 2, 3, 4, 5, 6, 7, 8, 9

| tabla | j=1 | j=2 | j=3 |
|---|---|---|---|
| i=1 | 1 | 2 | 3 |
| i=2 | 4 | 5 | 6 |
| i=3 | 7 | 8 | 9 |

Salida:

```text
La matriz ingresada es:
1 2 3
4 5 6
7 8 9
```

#### Ejercicio 12: Suma de filas y columnas

*Enunciado: Leer una matriz de 4x4 y calcular la suma de cada fila y la suma de cada columna. Mostrar los resultados.*

**Pseudocódigo:**

```text
Algoritmo suma_filas_columnas
	Definir matriz, i, j, sumaFila, sumaColumna Como Entero;
	Dimension matriz[4,4];
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			Escribir "Digite el valor para [", i, ",", j, "]:";
			Leer matriz[i,j];
		FinPara
	FinPara
	Escribir "Suma de cada fila:";
	Para i <- 1 Hasta 4 Con Paso 1 Hacer
		sumaFila <- 0;
		Para j <- 1 Hasta 4 Con Paso 1 Hacer
			sumaFila <- sumaFila + matriz[i,j];
		FinPara
		Escribir "Fila ", i, ": ", sumaFila;
	FinPara
	Escribir "Suma de cada columna:";
	Para j <- 1 Hasta 4 Con Paso 1 Hacer
		sumaColumna <- 0;
		Para i <- 1 Hasta 4 Con Paso 1 Hacer
			sumaColumna <- sumaColumna + matriz[i,j];
		FinPara
		Escribir "Columna ", j, ": ", sumaColumna;
	FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Matriz ingresada:

| | j=1 | j=2 | j=3 | j=4 |
|---|---|---|---|---|
| i=1 | 1 | 2 | 3 | 4 |
| i=2 | 5 | 6 | 7 | 8 |
| i=3 | 9 | 10 | 11 | 12 |
| i=4 | 13 | 14 | 15 | 16 |

Suma de filas (sumaFila empieza en 0 en cada fila):

| i | Acumulado al sumar j=1, 2, 3, 4 | sumaFila |
|---|---|---|
| 1 | 1 → 3 → 6 → 10 | 10 |
| 2 | 5 → 11 → 18 → 26 | 26 |
| 3 | 9 → 19 → 30 → 42 | 42 |
| 4 | 13 → 27 → 42 → 58 | 58 |

Suma de columnas (sumaColumna empieza en 0 en cada columna):

| j | Acumulado al sumar i=1, 2, 3, 4 | sumaColumna |
|---|---|---|
| 1 | 1 → 6 → 15 → 28 | 28 |
| 2 | 2 → 8 → 18 → 32 | 32 |
| 3 | 3 → 10 → 21 → 36 | 36 |
| 4 | 4 → 12 → 24 → 40 | 40 |

Salida:

```text
Suma de cada fila:
Fila 1: 10
Fila 2: 26
Fila 3: 42
Fila 4: 58
Suma de cada columna:
Columna 1: 28
Columna 2: 32
Columna 3: 36
Columna 4: 40
```

#### Ejercicio 13: Buscar un valor en una matriz

*Enunciado: Leer una matriz de 3x3, luego leer un número adicional y determinar si ese número se encuentra en la matriz y en qué posición (fila, columna).*

**Pseudocódigo:**

```text
Algoritmo BuscarEnMatriz
    Definir matriz Como Entero
    Definir i, j, numero, encontrado Como Entero
    Dimension matriz[3,3]

    // Leer la matriz
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese el valor de la posición [", i, ",", j, "]: "
            Leer matriz[i,j]
        FinPara
    FinPara

    // Leer el número a buscar
    Escribir "Ingrese el número a buscar: "
    Leer numero

    // Buscar en la matriz
    encontrado <- 0
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Si matriz[i,j] = numero Entonces
                Escribir "El número ", numero, " está en la fila ", i, ", columna ", j
                encontrado <- encontrado + 1
            FinSi
        FinPara
    FinPara

    // Resultado final
    Si encontrado = 0 Entonces
        Escribir "El número ", numero, " no se encuentra en la matriz"
    SiNo
        Escribir "El número aparece ", encontrado, " vez/veces en la matriz"
    FinSi
FinAlgoritmo
```

**Prueba de escritorio:** 

Matriz ingresada:

| | j=1 | j=2 | j=3 |
|---|---|---|---|
| i=1 | 4 | 9 | 2 |
| i=2 | 7 | 5 | 1 |
| i=3 | 8 | 3 | 6 |

Número a buscar: 5. Inicio: encontrado = 0

| i | j | matriz[i,j] | ¿= 5? | encontrado |
|---|---|---|---|---|
| 1 | 1 | 4 | No | 0 |
| 1 | 2 | 9 | No | 0 |
| 1 | 3 | 2 | No | 0 |
| 2 | 1 | 7 | No | 0 |
| 2 | 2 | 5 | **Sí** | 1 |
| 2 | 3 | 1 | No | 1 |
| 3 | 1 | 8 | No | 1 |
| 3 | 2 | 3 | No | 1 |
| 3 | 3 | 6 | No | 1 |

Salida:

```text
El número 5 está en la fila 2, columna 2
El número aparece 1 vez/veces en la matriz
```

Segundo caso: si se busca el 10, ninguna comparación da Sí, `encontrado` queda en 0 y la salida es `El número 10 no se encuentra en la matriz`.

#### Ejercicio 14: Transponer una matriz

*Enunciado: Leer una matriz de 3x3 y crear su matriz transpuesta (intercambiar filas por columnas). Mostrar ambas matrices.*

**Pseudocódigo:**

```text
Algoritmo MatrizTranspuesta
    Definir matriz, transpuesta Como Entero
    Definir i, j Como Entero
    Dimension matriz[3,3]
    Dimension transpuesta[3,3]
	
    // Leer la matriz original
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir "Ingrese el valor de la posición [", i, ",", j, "]: "
            Leer matriz[i,j]
        FinPara
    FinPara
	
    // Crear la transpuesta (filas por columnas)
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            transpuesta[j,i] <- matriz[i,j]
        FinPara
    FinPara
	
    // Mostrar la matriz original
    Escribir "Matriz original:"
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir Sin Saltar matriz[i,j], "  "
        FinPara
        Escribir ""
    FinPara
	
    // Mostrar la matriz transpuesta
    Escribir "Matriz transpuesta:"
    Para i <- 1 Hasta 3 Hacer
        Para j <- 1 Hasta 3 Hacer
            Escribir Sin Saltar transpuesta[i,j], "  "
        FinPara
        Escribir ""
    FinPara
FinAlgoritmo
```

**Prueba de escritorio:** 

Matriz ingresada:

| | j=1 | j=2 | j=3 |
|---|---|---|---|
| i=1 | 1 | 2 | 3 |
| i=2 | 4 | 5 | 6 |
| i=3 | 7 | 8 | 9 |

Asignaciones `transpuesta[j,i] <- matriz[i,j]`:

| i | j | matriz[i,j] | Se guarda en transpuesta[j,i] |
|---|---|---|---|
| 1 | 1 | 1 | transpuesta[1,1] = 1 |
| 1 | 2 | 2 | transpuesta[2,1] = 2 |
| 1 | 3 | 3 | transpuesta[3,1] = 3 |
| 2 | 1 | 4 | transpuesta[1,2] = 4 |
| 2 | 2 | 5 | transpuesta[2,2] = 5 |
| 2 | 3 | 6 | transpuesta[3,2] = 6 |
| 3 | 1 | 7 | transpuesta[1,3] = 7 |
| 3 | 2 | 8 | transpuesta[2,3] = 8 |
| 3 | 3 | 9 | transpuesta[3,3] = 9 |

Salida:

```text
Matriz original:
1  2  3
4  5  6
7  8  9
Matriz transpuesta:
1  4  7
2  5  8
3  6  9
```

#### Ejercicio 15: Contar números primos en una matriz

*Enunciado: Leer una matriz de 4x4 y contar cuántos de sus elementos son números primos. Mostrar el total.*

**Pseudocódigo:**

```text
Algoritmo PrimosEnMatriz
    Definir matriz, primos, i, j, k, divisor, contador, esPrimo Como Entero
    Dimension matriz[4,4]
    Dimension primos[16]
    contador <- 0
	
    // Leer la matriz
    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 4 Hacer
            Escribir "Ingrese el valor de la posición [", i, ",", j, "]: "
            Leer matriz[i,j]
        FinPara
    FinPara
	
    // Recorrer la matriz y revisar si cada elemento es primo
    Para i <- 1 Hasta 4 Hacer
        Para j <- 1 Hasta 4 Hacer
            Si matriz[i,j] > 1 Entonces
                esPrimo <- 1
                divisor <- 2
                Mientras divisor <= trunc(rc(matriz[i,j])) Y esPrimo = 1 Hacer
                    Si matriz[i,j] MOD divisor = 0 Entonces
                        esPrimo <- 0
                    FinSi
                    divisor <- divisor + 1
                FinMientras
                Si esPrimo = 1 Entonces
                    contador <- contador + 1
                    primos[contador] <- matriz[i,j]
                FinSi
            FinSi
        FinPara
    FinPara
	
    // Mostrar el total y cuáles son
    Escribir "La matriz tiene ", contador, " números primos"
    Si contador > 0 Entonces
        Escribir "Los números primos son:"
        Para k <- 1 Hasta contador Hacer
            Escribir Sin Saltar primos[k], "  "
        FinPara
        Escribir ""
    FinSi
FinAlgoritmo
```

**Prueba de escritorio:** 

Matriz ingresada:

| | j=1 | j=2 | j=3 | j=4 |
|---|---|---|---|---|
| i=1 | 1 | 2 | 3 | 4 |
| i=2 | 5 | 6 | 7 | 8 |
| i=3 | 9 | 10 | 11 | 12 |
| i=4 | 13 | 14 | 15 | 16 |

Inicio: contador = 0

| Valor | ¿> 1? | trunc(rc(valor)) | Divisores probados | esPrimo | contador | primos[contador] |
|---|---|---|---|---|---|---|
| 1 | No | - | - | - | 0 | - |
| 2 | Sí | 1 | ninguno (2 > 1) | 1 | 1 | 2 |
| 3 | Sí | 1 | ninguno | 1 | 2 | 3 |
| 4 | Sí | 2 | 2 (4 MOD 2 = 0) | 0 | 2 | - |
| 5 | Sí | 2 | 2 (resto 1) | 1 | 3 | 5 |
| 6 | Sí | 2 | 2 (resto 0) | 0 | 3 | - |
| 7 | Sí | 2 | 2 (resto 1) | 1 | 4 | 7 |
| 8 | Sí | 2 | 2 (resto 0) | 0 | 4 | - |
| 9 | Sí | 3 | 2 (resto 1), 3 (resto 0) | 0 | 4 | - |
| 10 | Sí | 3 | 2 (resto 0) | 0 | 4 | - |
| 11 | Sí | 3 | 2 (resto 1), 3 (resto 2) | 1 | 5 | 11 |
| 12 | Sí | 3 | 2 (resto 0) | 0 | 5 | - |
| 13 | Sí | 3 | 2 (resto 1), 3 (resto 1) | 1 | 6 | 13 |
| 14 | Sí | 3 | 2 (resto 0) | 0 | 6 | - |
| 15 | Sí | 3 | 2 (resto 1), 3 (resto 0) | 0 | 6 | - |
| 16 | Sí | 4 | 2 (resto 0) | 0 | 6 | - |

Vector final: primos = [2, 3, 5, 7, 11, 13]

Salida:

```text
La matriz tiene 6 números primos
Los números primos son:
2  3  5  7  11  13
```

---

## Reflexión final

Con este taller aprendí que los arreglos resuelven un problema muy práctico. En lugar de crear una variable distinta para cada dato (nota1, nota2, nota3…), puedo guardar muchos valores bajo un mismo nombre y manejarlos con un índice. Al combinarlos con ciclos, tareas como sumar, contar pares, buscar el menor, invertir un vector o transponer una matriz se resuelven con pocas líneas, sin importar cuántos datos haya. Los ejercicios con matrices me mostraron la importancia de los ciclos anidados y de no confundir los índices de fila y columna. También aprendí a declarar bien las dimensiones y a no salirme del rango, porque un error ahí produce resultados incorrectos. Las pruebas de escritorio me ayudaron a seguir paso a paso cómo cambian las variables y a encontrar errores antes de ejecutar el algoritmo. Creo que los arreglos son fundamentales porque casi todos los programas reales trabajan con colecciones de datos, como listas de estudiantes, inventarios o tablas. Además, son la base de algoritmos más avanzados de búsqueda y ordenamiento.



[⬅ Volver al README](../../README.md)