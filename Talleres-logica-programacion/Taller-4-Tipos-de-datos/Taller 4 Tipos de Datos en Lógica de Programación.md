# Taller 4: Tipos de Datos en Lógica de Programación

**Asignatura:** Lógica de Programación

**Tema:** Variables y Tipos de Datos

**Basado en:** Lógica de programación, Omar Iván Trejos Buriticá (Capítulo 3)

**Estudiante:** Miller Alexander Garzon

**Fecha de entrega:** \[27-11-2026\]

## Parte 1: Importancia de los tipos de datos

*Resumen de media página sobre la importancia de los tipos de datos en la lógica de programación (basado en el libro y en tu investigación). Cita al autor y explica la diferencia entre los tipos Entero, Real, Carácter, Lógico y Cadena.*

&#91;

En lógica de programación, un tipo de dato define la naturaleza de la información que puede guardar una variable. Determina qué valores puede contener (números, letras, valores de verdad), qué operaciones se pueden hacer con ellos y cómo se almacenan en la memoria del computador. Omar Iván Trejos Buriticá explica que las variables son como "cajitas de diferentes tamaños", y que el tipo de dato es lo que define el tamaño y la forma de cada cajita. Por eso las variables se deben declarar antes de usarlas: así el computador sabe cuánto espacio reservar según lo que se necesita guardar.

El libro presenta cinco tipos de datos básicos. El tipo **Entero** guarda números sin punto decimal, como 25, -96 o 0, y se rige por la aritmética entera. El tipo **Real** guarda números con punto decimal, como 12.3 o -78.56, y se rige por la aritmética real. El tipo **Carácter** guarda un solo símbolo, que puede ser una letra, un dígito o un signo de puntuación, y se basa en el código ASCII. El tipo **Lógico** solo puede tener dos valores, Verdadero o Falso, y se maneja con los operadores Y, O y NO. Por último, el tipo **Cadena** guarda un conjunto de caracteres entre comillas dobles, como "Hola", y permite comparar y concatenar.

Dos ideas del libro son clave para entender las diferencias entre tipos. La primera es la aritmética entera contra la real: las operaciones con enteros nunca generan decimales, entonces 7 / 2 da 3 y no 3.5, porque la parte decimal se descarta. Con reales, en cambio, 7.0 / 2.0 sí da 3.5. La segunda es el código ASCII, que le asigna un número entero a cada símbolo. Por ejemplo, la 'A' es 65, la 'a' es 97 y el dígito '0' es 48. Esto quiere decir que el computador guarda números por dentro, pero los interpreta como caracteres. Gracias a eso se puede pasar una letra minúscula a mayúscula restándole 32 a su código.

Elegir bien el tipo de dato es importante porque afecta directamente el resultado de un algoritmo. Si se usa un Entero donde se necesitan decimales, como en un promedio, un precio o un porcentaje, el resultado sale incorrecto porque se pierden los decimales. Si se usa un tipo muy pequeño para un valor muy grande, como en el factorial de un número, puede ocurrir un desbordamiento y el resultado sale mal. Además, cada tipo permite unas operaciones y otras no: por ejemplo, el operador `mod` solo sirve con enteros y los operadores lógicos solo con valores de verdad. Por todo esto, conviene pensar en el tipo de cada variable antes de empezar a escribir el algoritmo.\]

## Parte 2: Ejercicios resueltos

*Para cada ejercicio: responde las preguntas, justifica el tipo de dato de cada variable, escribe el pseudocódigo completo (declaración de variables, Inicio y Fin) y, opcionalmente, una prueba de escritorio.*

### Ejercicio 1: Calcular el área de un triángulo

**Enunciado:** Leer la base y la altura de un triángulo y calcular su área (base × altura / 2).

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para la base y la altura? ¿Entero o Real? ¿Por qué?

   Real. La base y la altura son medidas, y una medida puede tener decimales (por ejemplo, 4.5 cm). Si usara Entero, el programa solo aceptaría valores sin decimales y perdería precisión.

2. ¿Qué tipo de dato usarías para el área?

   Real. Al multiplicar la base por la altura y dividir entre 2, el resultado puede tener decimales aunque los datos sean enteros. Por ejemplo, con base 5 y altura 3 el área es 7.5.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| base | Real | Es una medida de longitud que puede tener decimales. |
| altura | Real | Es una medida de longitud que puede tener decimales. |
| area | Real | El resultado de (base × altura) / 2 puede ser decimal. |

**Pseudocódigo**

```text
Algoritmo area_triangulo
	Definir base, altura, area Como Real;
	Escribir "Digite la base del triangulo:";
	Leer base;
	Escribir "Digite la altura del triangulo:";
	Leer altura;
	area <- (base * altura) / 2;
	Escribir "El area del triangulo es: ", area;
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 2: Determinar si un número es positivo

**Enunciado:** Leer un número y determinar si es positivo. Mostrar un mensaje.

**Respuestas a las preguntas**
1. ¿Qué tipo de dato usarías para el número? ¿Entero o Real? ¿Por qué?

   Real. Porque el enunciado no especifica que el número deba ser entero, así que podría ingresar un número con decimales, como 3.7 o -0.5. Al usar Real, puedo trabajar tanto con números enteros como con decimales sin ningún problema.

2. ¿Necesitas una variable lógica? ¿Para qué?

  No. Porque puedo poner la condición numero > 0 directamente en el Si, y así el programa puede comprobar si el número es positivo sin necesidad de guardar ese resultado en otra variable. No veo necesario crear una variable adicional para algo que puedo comprobar directamente.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| numero | Real | Es el valor que digita el usuario y puede tener decimales. |

**Pseudocódigo**

```text
Algoritmo numero_positivo
	Definir numero Como Real;
	Escribir "Digite un numero:";
	Leer numero;
	Si numero > 0 Entonces
		Escribir "El numero es positivo";
	SiNo
		Escribir "El numero no es positivo";
	FinSi
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 3: Convertir una letra a mayúscula

**Enunciado:** Leer una letra minúscula y convertirla a mayúscula usando el código ASCII (restar 32).

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para la letra?

   Carácter, porque lo que se lee es una letra y no un número. Para restar 32 uso otra variable de tipo Entero que guarde el código ASCII de esa letra.

2. ¿Qué pasa si el usuario ingresa un número en lugar de una letra?

   Si es un carácter como '5', el programa lo toma igual como un carácter, pero al restarle 32 a su código ASCII (53) da 21, que no es una letra sino un símbolo de control. El resultado sale mal. Para evitarlo, reviso antes que el código esté entre 97 ('a') y 122 ('z'), y si no, muestro un mensaje de error.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| letra | Carácter | Es la letra minúscula que digita el usuario. |
| codigo | Entero | Guarda el código ASCII de la letra, que es un número entero. |
| mayuscula | Carácter | Guarda la letra ya convertida a mayúscula. |

**Pseudocódigo**

```text
Algoritmo letra_mayuscula
	Definir letra, mayuscula Como Caracter;
	Definir codigo Como Entero;
	Escribir "Digite una letra minuscula:";
	Leer letra;
	codigo <- ASCII(letra);
	Si codigo >= 97 Y codigo <= 122 Entonces
		codigo <- codigo - 32;
		mayuscula <- CARACTER(codigo);
		Escribir "La letra en mayuscula es: ", mayuscula;
	SiNo
		Escribir "Error: no digito una letra minuscula";
	FinSi
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 4: Calcular el promedio de tres notas

**Enunciado:** Leer tres notas (pueden tener decimales) y calcular su promedio.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para las notas? ¿Entero o Real? ¿Por qué?

   Real, porque el enunciado dice que las notas pueden tener decimales, como 3.5 o 4.2. Si usara Entero se perderían los decimales y el promedio saldría mal.

2. ¿Qué tipo de dato usarías para el promedio?

   Real también. Aunque las notas fueran enteras, al dividir la suma entre 3 puede dar decimales. Por ejemplo, 3, 4 y 4 da 3.67.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| nota1 | Real | Primera nota, puede tener decimales. |
| nota2 | Real | Segunda nota, puede tener decimales. |
| nota3 | Real | Tercera nota, puede tener decimales. |
| promedio | Real | El resultado de la división puede ser decimal. |

**Pseudocódigo**

```text
Algoritmo promedio_tres_notas
	Definir nota1, nota2, nota3, promedio Como Real;
	Escribir "Digite la primera nota:";
	Leer nota1;
	Escribir "Digite la segunda nota:";
	Leer nota2;
	Escribir "Digite la tercera nota:";
	Leer nota3;
	promedio <- (nota1 + nota2 + nota3) / 3;
	Escribir "El promedio es: ", promedio;
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 5: Validar si un usuario puede votar

**Enunciado:** Leer la edad de una persona y determinar si puede votar (mayor o igual a 18 años). Mostrar un mensaje.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para la edad? ¿Entero o Real? ¿Por qué?

   Entero, porque la edad se cuenta en años completos, como 17 o 18. No hace falta usar decimales.

2. ¿Necesitas una variable lógica? ¿Para qué?

   No la necesito. Con el `Si edad >= 18` ya sé si puede votar o no y muestro el mensaje, entonces no hace falta guardar ese resultado en otra variable.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| edad | Entero | La edad se mide en años completos, sin decimales. |

**Pseudocódigo**

```text
Algoritmo puede_votar
	Definir edad Como Entero;
	Escribir "Digite su edad:";
	Leer edad;
	Si edad >= 18 Entonces
		Escribir "Puede votar";
	SiNo
		Escribir "No puede votar";
	FinSi
FinAlgoritmo
```aquí el pseudocódigo]
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 6: Concatenar nombre y apellido

**Enunciado:** Leer el nombre y el apellido de una persona y mostrar el nombre completo.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el nombre y el apellido? ¿Carácter o Cadena? ¿Por qué?

   Cadena, porque un nombre como "Miller" tiene varias letras. El tipo Carácter solo guarda una letra, entonces no alcanzaría.

2. ¿Cómo se concatenan las cadenas en pseudocódigo?

   Se unen con el operador `+` o con la función `Concatenar()`. Hay que agregar un espacio (" ") en el medio, si no el nombre y el apellido salen pegados.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| nombre | Cadena | Guarda el nombre, que tiene varias letras. |
| apellido | Cadena | Guarda el apellido, que tiene varias letras. |
| nombreCompleto | Cadena | Guarda el nombre y el apellido unidos. |

**Pseudocódigo**

```text
Algoritmo nombre_completo
	Definir nombre, apellido, nombreCompleto Como Cadena;
	Escribir "Digite su nombre:";
	Leer nombre;
	Escribir "Digite su apellido:";
	Leer apellido;
	nombreCompleto <- nombre + " " + apellido;
	Escribir "Su nombre completo es: ", nombreCompleto;
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 7: Diferencia entre aritmética entera y real

**Enunciado:** Realizar las siguientes operaciones y mostrar los resultados: a = 10 / 3 (con variables enteras) y b = 10.0 / 3.0 (con variables reales).

**Respuestas a las preguntas**

1. ¿Qué diferencia hay entre los resultados?

   Con enteros, `a` da 3. Con reales, `b` da 3.3333... (con decimales). El resultado con reales es más exacto.

2. ¿Por qué ocurre esta diferencia?

   Porque una variable Entero solo guarda números sin decimales. Cuando 10 / 3 da 3.3333, la parte decimal se pierde y queda solo el 3. En cambio, una variable Real sí guarda los decimales, entonces el resultado queda completo.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| x, y | Entero | Guardan el 10 y el 3 para la división con enteros. |
| a | Entero | Guarda el resultado de x / y, sin decimales. |
| m, n | Real | Guardan el 10.0 y el 3.0 para la división con reales. |
| b | Real | Guarda el resultado de m / n, con decimales. |

**Pseudocódigo**

```text
Algoritmo division_entera_real
	Definir x, y, a Como Entero;
	Definir m, n, b Como Real;
	x <- 10;
	y <- 3;
	a <- x / y;
	m <- 10.0;
	n <- 3.0;
	b <- m / n;
	Escribir "Division con enteros: ", a;
	Escribir "Division con reales: ", b;
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 8: Calcular el salario neto

**Enunciado:** Leer el salario bruto de un empleado y el porcentaje de descuento (ej: 0,10 para 10%). Calcular y mostrar el salario neto.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el salario y el descuento? ¿Entero o Real? ¿Por qué?

   Real para los dos. El descuento es un decimal como 0.10, entonces no puede ser Entero. El salario también lo dejo Real porque puede tener centavos y porque al multiplicarlo por el descuento el resultado sale con decimales.

2. ¿Qué pasa si el descuento se ingresa como entero (ej: 10 en lugar de 0.10)? ¿Cómo lo corregirías?

   El programa multiplicaría el salario por 10 en vez de por 0.10, y el descuento sería 10 veces el salario. El salario neto saldría negativo. Lo corregiría con un `Si`: si el descuento es mayor que 1, lo divido entre 100 para pasarlo a decimal (10 pasa a ser 0.10).

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| salarioBruto | Real | Puede tener decimales. |
| descuento | Real | Es un porcentaje en decimal, como 0.10. |
| valorDescuento | Real | Es el dinero que se descuenta, puede tener decimales. |
| salarioNeto | Real | Es el resultado de restar el descuento al salario bruto. |

**Pseudocódigo**

```text
Algoritmo salario_neto
	Definir salarioBruto, descuento, valorDescuento, salarioNeto Como Real;
	Escribir "Digite el salario bruto:";
	Leer salarioBruto;
	Escribir "Digite el porcentaje de descuento (ej: 0.10 para 10%):";
	Leer descuento;
	Si descuento > 1 Entonces
		descuento <- descuento / 100;
	FinSi
	valorDescuento <- salarioBruto * descuento;
	salarioNeto <- salarioBruto - valorDescuento;
	Escribir "El salario neto es: ", salarioNeto;
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 9: Determinar si un carácter es una vocal

**Enunciado:** Leer un carácter y determinar si es una vocal (a, e, i, o, u). Mostrar un mensaje.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el carácter?

   Carácter, porque solo se lee una letra. No necesito una cadena porque no hay que guardar una palabra.

2. ¿Cómo compararía el carácter con las vocales?

   Comparo la letra con cada vocal usando el operador `=` y los uno con `O`. Así, si la letra es igual a cualquiera de las cinco, la condición se cumple y es vocal.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| letra | Carácter | Guarda la letra que digita el usuario. |

**Pseudocódigo**

```text
Algoritmo es_vocal
	Definir letra Como Caracter;
	Escribir "Digite una letra:";
	Leer letra;
	Si letra = "a" O letra = "e" O letra = "i" O letra = "o" O letra = "u" Entonces
		Escribir "La letra es una vocal";
	SiNo
		Escribir "La letra no es una vocal";
	FinSi
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

### Ejercicio 10: Calcular el factorial de un número

**Enunciado:** Leer un número entero positivo y calcular su factorial (ej: 5! = 120). Mostrar el resultado.

**Respuestas a las preguntas**

1. ¿Qué tipo de dato usarías para el número y el factorial? ¿Entero o Real? ¿Por qué?

   El número lo dejo Entero, porque el factorial solo se calcula con enteros positivos. El factorial en teoría también es un entero, pero lo declaro Real porque crece muy rápido y un Entero se queda corto con números grandes (ver la pregunta 2).

2. ¿Qué pasa si el número es muy grande? ¿Qué tipo de dato usarías para evitar el desbordamiento?

   El factorial crece muy rápido. Por ejemplo, 12! es 479.001.600, pero 13! ya da 6.227.020.800, que no cabe en un entero normal (el máximo es de unos 2.147 millones). Entonces el resultado sale mal o negativo. Para evitarlo uso Real, que aguanta números más grandes, o un entero largo si el lenguaje lo tiene.

**Justificación de variables**

| Variable | Tipo de dato | Justificación |
| --- | --- | --- |
| numero | Entero | El factorial se calcula con enteros positivos. |
| i | Entero | Es el contador del ciclo, va de 1 hasta el número. |
| factorial | Real | Guarda el resultado, que crece muy rápido y puede desbordar un Entero. |

**Pseudocódigo**

```text
Algoritmo factorial_numero
	Definir numero, i Como Entero;
	Definir factorial Como Real;
	Escribir "Digite un numero entero positivo:";
	Leer numero;
	Si numero >= 0 Entonces
		factorial <- 1;
		Para i <- 1 Hasta numero Con Paso 1 Hacer
			factorial <- factorial * i;
		FinPara
		Escribir "El factorial de ", numero, " es: ", factorial;
	SiNo
		Escribir "Error: el numero debe ser positivo";
	FinSi
FinAlgoritmo
```

**Prueba de escritorio (opcional)**

| Entradas | Proceso | Salida |
| --- | --- | --- |
|  |  |  |

## Reflexión final

*Un párrafo sobre qué aprendiste al elegir tipos de datos y por qué crees que es importante hacerlo correctamente antes de programar.*

&#91;## Reflexión final

En este taller aprendí que escoger el tipo de dato no es un detalle, porque de eso depende que el programa dé el resultado correcto. Antes pensaba que un número era simplemente un número, pero ahora entiendo que un Entero y un Real se comportan distinto: por ejemplo, 10 / 3 da 3 con enteros y 3.33 con reales. También aprendí que no siempre hace falta una variable lógica, porque a veces la comparación se puede poner directo en el `Si`. En ejercicios como el promedio, el salario neto y el factorial vi que una mala elección me habría dado resultados errados o un desbordamiento. Creo que es importante pensarlo bien antes de programar porque así se evitan errores difíciles de encontrar después, y el algoritmo queda más claro y ordenado.\]
