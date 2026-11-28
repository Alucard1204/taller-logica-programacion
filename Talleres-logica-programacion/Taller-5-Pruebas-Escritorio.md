# Taller 5: Pruebas de Escritorio en Lógica de Programación

**Asignatura:** Lógica de Programación

**Tema:** Metodología de la Prueba de Escritorio

**Basado en:** Lógica de programación, Omar Iván Trejos Buriticá (Capítulos 2.3 y 6.1.3)

**Estudiante:** \[Miller Alexander Garzon\]

**Fecha de entrega:** \[27/11/2026\]

## Parte 1: ¿Qué es una prueba de escritorio?

*Resumen de media página sobre qué es una prueba de escritorio y por qué es importante (basado en el libro). Cita al autor y explica con tus palabras para qué sirve.*

&#91;La prueba de escritorio es la simulación de la puesta en marcha de un algoritmo. Consiste en actuar como si fuéramos el computador: ejecutar las instrucciones una a una, en orden, sin saltarse ninguna y sin suponer resultados, mientras se anota en una tabla qué ocurre con las variables en memoria y qué mensajes aparecen en pantalla. Según Omar Iván Trejos Buriticá, con ella se puede determinar si el algoritmo diseñado logra el objetivo propuesto.

Su importancia es grande porque permite verificar que el algoritmo cumple su propósito y detectar errores lógicos antes de codificarlo. Corregir un error en el papel es mucho más fácil, rápido y económico que hacerlo ya escrito en un lenguaje de programación. Además, la tabla resultante documenta el comportamiento del algoritmo y muestra exactamente en qué paso se produce una falla. Por eso el autor advierte que un algoritmo sin una rigurosa prueba de escritorio no es más que un conjunto de órdenes posiblemente incoherente.

Para realizarla se necesita el algoritmo en pseudocódigo con sus variables declaradas, una tabla de memoria, una "pantalla" para las salidas y valores de entrada concretos para probar. Lo esencial es la disciplina: mientras se hace la prueba no se debe "razonar" el resultado, sino obedecer de forma automática cada orden. Si al final lo que aparece en pantalla no coincide con el objetivo del algoritmo, hay un error que debe corregirse.\]

## Parte 2: Ejercicios resueltos

*Para cada ejercicio: elige los valores de entrada, completa la tabla de memoria y pantalla paso a paso, responde la pregunta y escribe tu conclusión (¿el algoritmo cumple el objetivo? ¿Sí o no? ¿Por qué?). Agrega o quita filas según los pasos que necesites.*

### Ejercicio 1: Área de un círculo

**Pseudocódigo**

```
Algoritmo Area_Circulo
Variables
    Real: radio, area
    Real: pi = 3.1416
Inicio
    Escriba "Digite el radio del círculo:"
    Lea radio
    area = pi * radio * radio
    Escriba "El área es: ", area
Fin
```

**Valores de entrada:** radio = \[valor\]

**Prueba de escritorio**

| Paso | Instrucción | Memoria (radio) | Memoria (area) | Pantalla |
| --- | --- | --- | --- | --- |
| 1 | Definir radio, area, numPi Como Real; numPi <- 3.1416 | ? | ? | |
| 2 | Escribir "Digite el radio del círculo:" | ? | ? | Digite el radio del círculo: |
| 3 | Leer radio | 5 | ? | |
| 4 | area <- numPi * radio * radio → 3.1416 × 5 × 5 | 5 | 78.54 | |
| 5 | Escribir "El área es: ", area | 5 | 78.54 | El área es: 78.54 |

**Pregunta:** ¿El resultado coincide con el cálculo manual (π × r²)?

&#91;Sí. Con π × r² = 3.1416 × 5² = 3.1416 × 25 = 78.54, el cálculo manual da el mismo valor que mostró el algoritmo (78.54). Si se usara el π exacto (3.14159…), el resultado sería 78.5398…, que redondeado a dos decimales también es 78.54.\]

**Conclusión:** ¿El algoritmo cumple el objetivo? ¿Sí o no? ¿Por qué?

&#91;Sí, el algoritmo cumple el objetivo. Pide el radio, aplica correctamente la fórmula del área del círculo (π × r²) y muestra el resultado. La prueba de escritorio con radio = 5 coincide con el cálculo manual. Su única limitación es que no valida que el radio sea positivo, pero para valores válidos (radio > 0) funciona correctamente.\]

### Ejercicio 2: Determinar el mayor de dos números

**Pseudocódigo**

```
Algoritmo Mayor_Dos_Numeros
Variables
    Entero: a, b
Inicio
    Escriba "Digite el primer número:"
    Lea a
    Escriba "Digite el segundo número:"
    Lea b
    Si a > b Entonces
        Escriba "El mayor es: ", a
    Sino
        Escriba "El mayor es: ", b
    Fin_Si
Fin
```

**Caso 1:** a = 8, b = 3

| Paso | Instrucción | Memoria (a) | Memoria (b) | Pantalla |
| --- | --- | --- | --- | --- |
| 1 | Escribir "Digite el primer número:" / Leer a | 8 | ? | Digite el primer número: |
| 2 | Escribir "Digite el segundo número:" / Leer b | 8 | 3 | Digite el segundo número: |
| 3 | Si a > b → 8 > 3 es verdadero; Escribir "El mayor es: ", a | 8 | 3 | El mayor es: 8 |

**Caso 2:** a = 4, b = 9

| Paso | Instrucción | Memoria (a) | Memoria (b) | Pantalla |
| --- | --- | --- | --- | --- |
| 1 | Escribir "Digite el primer número:" / Leer a | 4 | ? | Digite el primer número: |
| 2 | Escribir "Digite el segundo número:" / Leer b | 4 | 9 | Digite el segundo número: |
| 3 | Si a > b → 4 > 9 es falso; SiNo: Escribir "El mayor es: ", b | 4 | 9 | El mayor es: 9 |
**Preguntas**

1. ¿En ambos casos el algoritmo muestra el número correcto?

   &#91;   Sí. En el caso 1, 8 es mayor que 3 y el algoritmo muestra 8. En el caso 2, 9 es mayor que 4 y el algoritmo muestra 9.
\]
2. ¿Qué pasa si a = b?

   &#91;   La condición a > b es falsa (por ejemplo, 5 > 5), así que se ejecuta la rama SiNo y se muestra b. Como a y b valen lo mismo, el valor mostrado sigue siendo correcto, aunque el algoritmo no avisa que los números son iguales.\]

**Conclusión:** ¿El algoritmo cumple el objetivo? ¿Sí o no? ¿Por qué?

&#91;Sí, el algoritmo cumple el objetivo. Compara los dos números con la condición a > b y muestra el mayor en los dos casos probados. Cuando los números son iguales también muestra un valor correcto. Como mejora opcional, se podría agregar una condición para mostrar un mensaje cuando a = b.\]

### Ejercicio 3: Suma de los primeros N números

**Pseudocódigo**

```
Algoritmo Suma_N_Numeros
Variables
    Entero: n, i, suma
Inicio
    Escriba "Digite un número entero positivo:"
    Lea n
    suma = 0
    Para i = 1 Hasta n Hacer
        suma = suma + i
    Fin_Para
    Escriba "La suma de 1 a ", n, " es: ", suma
Fin
```

**Valores de entrada:** n = \[5\]

**Prueba de escritorio**

| Paso | Instrucción | Memoria (n) | Memoria (i) | Memoria (suma) | Pantalla |
| --- | --- | --- | --- | --- | --- |
| 1 | Escribir "Digite un número entero positivo:" / Leer n | 5 | ? | ? | Digite un número entero positivo: |
| 2 | suma <- 0 | 5 | ? | 0 | |
| 3 | Para i <- 1: suma <- 0 + 1 | 5 | 1 | 1 | |
| 4 | i <- 2: suma <- 1 + 2 | 5 | 2 | 3 | |
| 5 | i <- 3: suma <- 3 + 3 | 5 | 3 | 6 | |
| 6 | i <- 4: suma <- 6 + 4 | 5 | 4 | 10 | |
| 7 | i <- 5: suma <- 10 + 5 | 5 | 5 | 15 | |
| 8 | i <- 6: 6 > 5, termina el ciclo | 5 | 6 | 15 | |
| 9 | Escribir "La suma de 1 a ", n, " es: ", suma | 5 | 6 | 15 | La suma de 1 a 5 es: 15 |

**Preguntas**

1. ¿El resultado es el esperado?

   &#91;   Sí. La suma manual 1 + 2 + 3 + 4 + 5 = 15 coincide con lo que muestra el algoritmo. También coincide con la fórmula n(n + 1) / 2 = 5 × 6 / 2 = 15.\]

2. ¿Qué pasa si n = 1?

   &#91;   El ciclo se ejecuta una sola vez con i = 1, por lo que suma = 0 + 1 = 1. En la pantalla se muestra "La suma de 1 a 1 es: 1", que es correcto.\]

**Conclusión:** ¿El algoritmo cumple el objetivo? ¿Sí o no? ¿Por qué?

&#91;Sí, el algoritmo cumple el objetivo. Inicializa el acumulador en 0, suma cada valor de i desde 1 hasta n y muestra el total. La prueba de escritorio con n = 5 da 15, igual que el cálculo manual y la fórmula, y con n = 1 también funciona. Su limitación es que no valida el dato: si n es 0 o negativo, el ciclo no se ejecuta y muestra suma = 0.\]

### Ejercicio 4: Contar números pares e impares en un vector

**Pseudocódigo**

```
Algoritmo Contar_Pares_Impares
Variables
    Entero: v[5], i, pares, impares
Inicio
    Para i = 1 Hasta 5 Hacer
        Escriba "Digite el número ", i, ":"
        Lea v[i]
    Fin_Para
    pares = 0
    impares = 0
    Para i = 1 Hasta 5 Hacer
        Si v[i] mod 2 = 0 Entonces
            pares = pares + 1
        Sino
            impares = impares + 1
        Fin_Si
    Fin_Para
    Escriba "Cantidad de pares: ", pares
    Escriba "Cantidad de impares: ", impares
Fin
```

**Valores de entrada:** v = \[4, 7, 10, 3, 8\]

**Prueba de escritorio**

| Paso | Instrucción | i | v[i] | pares | impares | Pantalla |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Escribir "Digite el número ", i / Leer v[1] | 1 | 4 | ? | ? | Digite el número 1: |
| 2 | Escribir "Digite el número ", i / Leer v[2] | 2 | 7 | ? | ? | Digite el número 2: |
| 3 | Escribir "Digite el número ", i / Leer v[3] | 3 | 10 | ? | ? | Digite el número 3: |
| 4 | Escribir "Digite el número ", i / Leer v[4] | 4 | 3 | ? | ? | Digite el número 4: |
| 5 | Escribir "Digite el número ", i / Leer v[5] | 5 | 8 | ? | ? | Digite el número 5: |
| 6 | pares <- 0; impares <- 0 | 6 | - | 0 | 0 | |
| 7 | i = 1: 4 MOD 2 = 0 → pares <- pares + 1 | 1 | 4 | 1 | 0 | |
| 8 | i = 2: 7 MOD 2 = 1 → impares <- impares + 1 | 2 | 7 | 1 | 1 | |
| 9 | i = 3: 10 MOD 2 = 0 → pares <- pares + 1 | 3 | 10 | 2 | 1 | |
| 10 | i = 4: 3 MOD 2 = 1 → impares <- impares + 1 | 4 | 3 | 2 | 2 | |
| 11 | i = 5: 8 MOD 2 = 0 → pares <- pares + 1 | 5 | 8 | 3 | 2 | |
| 12 | Escribir "Cantidad de pares: ", pares / Escribir "Cantidad de impares: ", impares | 6 | - | 3 | 2 | Cantidad de pares: 3 / Cantidad de impares: 2 |

**Estado final del vector**

| v[1] | v[2] | v[3] | v[4] | v[5] |
| --- | --- | --- | --- | --- |
| 4 | 7 | 10 | 3 | 8 |

**Pregunta:** ¿Cuántos pares e impares hay?

&#91;Hay 3 números pares (4, 10 y 8) y 2 números impares (7 y 3). Coincide con el conteo manual, y 3 + 2 = 5, que es el total de elementos del vector.
\]

**Conclusión:** ¿El algoritmo cumple el objetivo? ¿Sí o no? ¿Por qué?

&#91;Sí, el algoritmo cumple el objetivo. Recorre los 5 elementos del vector y usa MOD 2 para decidir si cada uno es par (residuo 0) o impar (residuo distinto de 0), actualizando el contador que corresponde. Cada elemento se cuenta una sola vez, por lo que pares + impares siempre es igual a 5. El resultado de la prueba de escritorio (3 pares y 2 impares) coincide con el conteo manual.\]

### Ejercicio 5: Validar contraseña con 3 intentos

**Pseudocódigo**

```
Algoritmo Login
Variables
    Carácter: password[10]
    Entero: intentos
    Lógico: acceso
Inicio
    intentos = 0
    acceso = Falso
    Mientras intentos < 3 Y NO acceso Hacer
        Escriba "Digite la contraseña:"
        Lea password
        Si password = "12345" Entonces
            acceso = Verdadero
        Sino
            intentos = intentos + 1
            Escriba "Contraseña incorrecta. Intento ", intentos, " de 3"
        Fin_Si
    Fin_Mientras
    Si acceso Entonces
        Escriba "Bienvenido"
    Sino
        Escriba "Cuenta bloqueada"
    Fin_Si
Fin
```

**Caso 1:** el usuario ingresa \["abc", "hola" y "12345"\]

| Paso | Instrucción | Memoria (intentos) | Memoria (password) | Memoria (acceso) | Pantalla |
| --- | --- | --- | --- | --- | --- |
| 1 | intentos <- 0; acceso <- Falso | 0 | ? | Falso | |
| 2 | Mientras 0 < 3 Y NO Falso (verdadero): Escribir / Leer password | 0 | "abc" | Falso | Digite la contraseña: |
| 3 | Si "abc" = "12345" (falso): intentos <- 1; Escribir mensaje | 1 | "abc" | Falso | Contraseña incorrecta. Intento 1 de 3 |
| 4 | Mientras 1 < 3 Y NO Falso (verdadero): Escribir / Leer password | 1 | "hola" | Falso | Digite la contraseña: |
| 5 | Si "hola" = "12345" (falso): intentos <- 2; Escribir mensaje | 2 | "hola" | Falso | Contraseña incorrecta. Intento 2 de 3 |
| 6 | Mientras 2 < 3 Y NO Falso (verdadero): Escribir / Leer password | 2 | "12345" | Falso | Digite la contraseña: |
| 7 | Si "12345" = "12345" (verdadero): acceso <- Verdadero | 2 | "12345" | Verdadero | |
| 8 | Mientras 2 < 3 Y NO Verdadero (falso): sale del ciclo | 2 | "12345" | Verdadero | |
| 9 | Si acceso (verdadero): Escribir "Bienvenido" | 2 | "12345" | Verdadero | Bienvenido |

**Caso 2:** el usuario ingresa \["abc", "hola" y "0000"\]

| Paso | Instrucción | Memoria (intentos) | Memoria (password) | Memoria (acceso) | Pantalla |
| --- | --- | --- | --- | --- | --- |
| 1 | intentos <- 0; acceso <- Falso | 0 | ? | Falso | |
| 2 | Mientras 0 < 3 Y NO Falso (verdadero): Escribir / Leer password | 0 | "abc" | Falso | Digite la contraseña: |
| 3 | Si "abc" = "12345" (falso): intentos <- 1; Escribir mensaje | 1 | "abc" | Falso | Contraseña incorrecta. Intento 1 de 3 |
| 4 | Mientras 1 < 3 Y NO Falso (verdadero): Escribir / Leer password | 1 | "hola" | Falso | Digite la contraseña: |
| 5 | Si "hola" = "12345" (falso): intentos <- 2; Escribir mensaje | 2 | "hola" | Falso | Contraseña incorrecta. Intento 2 de 3 |
| 6 | Mientras 2 < 3 Y NO Falso (verdadero): Escribir / Leer password | 2 | "0000" | Falso | Digite la contraseña: |
| 7 | Si "0000" = "12345" (falso): intentos <- 3; Escribir mensaje | 3 | "0000" | Falso | Contraseña incorrecta. Intento 3 de 3 |
| 8 | Mientras 3 < 3 (falso): sale del ciclo | 3 | "0000" | Falso | |
| 9 | Si acceso (falso): Escribir "Cuenta bloqueada" | 3 | "0000" | Falso | Cuenta bloqueada |


**Pregunta:** ¿Qué mensaje aparece en cada caso?

&#91;En el caso 1 aparece "Bienvenido", porque el usuario acierta la contraseña en el tercer intento (antes de agotar los 3 permitidos) y acceso pasa a Verdadero. En el caso 2 aparece "Cuenta bloqueada", porque los 3 intentos fallan, intentos llega a 3 y acceso sigue en Falso.
\]

**Conclusión:** ¿El algoritmo cumple el objetivo? ¿Sí o no? ¿Por qué?

&#91;Sí, el algoritmo cumple el objetivo. El ciclo se repite mientras queden intentos y no se haya acertado, termina apenas la contraseña es correcta y bloquea la cuenta al fallar 3 veces. La prueba de escritorio muestra los dos desenlaces correctos: acceso concedido o cuenta bloqueada. Como limitación, la contraseña está escrita directamente en el código ("12345") y se muestra al digitarla, algo que no sería seguro en un sistema real.\]

## Reflexión final

*Un párrafo sobre qué aprendiste al realizar las pruebas de escritorio y por qué crees que son importantes antes de programar.*

&#91;Al realizar las pruebas de escritorio aprendí que un algoritmo no se puede dar por bueno solo porque "parece" correcto: hay que ejecutarlo paso a paso, como lo haría un computador, para comprobarlo. Seguir cada instrucción y anotar el valor de las variables en la tabla me ayudó a entender cómo funcionan los ciclos, las decisiones y los acumuladores. También me hizo notar casos que a simple vista se pasan por alto, como qué ocurre cuando a = b en el mayor de dos números, cuando n = 1 en la suma, o cuando el usuario falla los tres intentos de la contraseña. Considero que estas pruebas son importantes antes de programar porque permiten encontrar errores de lógica cuando todavía es fácil y barato corregirlos, y evitan perder tiempo depurando un código construido sobre una idea equivocada. Además, la tabla sirve como documentación del comportamiento del algoritmo y me da más seguridad de que el programa final hará lo que debe hacer.\]



[⬅ Volver al README](../../README.md)
