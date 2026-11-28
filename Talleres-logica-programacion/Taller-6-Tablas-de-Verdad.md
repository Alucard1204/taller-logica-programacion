# Taller: Tablas de Verdad y Operadores Lógicos en Lógica de Programación

**Asignatura:** Lógica de Programación

**Tema:** Operadores Booleanos y Tablas de Verdad

**Basado en:** Lógica de programación, Omar Iván Trejos Buriticá (Capítulo 4.4.3)

**Estudiante:** \[Miller Alexander Garzon\]

**Fecha de entrega:** \[27-11-2026\]

## Parte 1: ¿Qué es una tabla de verdad?

*Resumen de media página sobre qué es una tabla de verdad y para qué sirve en lógica de programación (basado en el libro y en tu investigación). Cita al autor y explica los tres operadores: Y, O, NO.*

&#91;Una tabla de verdad es una herramienta que muestra todos los resultados posibles de una expresión lógica, combinando los valores de verdad (Verdadero o Falso) de cada una de sus condiciones. En lógica de programación sirve para evaluar condiciones que involucran uno o más operadores lógicos y para saber con certeza cuándo una condición compuesta es verdadera o falsa. Según Omar Iván Trejos Buriticá (Capítulo 4.4.3), con los operadores booleanos se pueden construir muchas decisiones que el computador ejecuta correctamente.

Los tres operadores fundamentales son Y, O y NO. El operador Y (AND) solo genera Verdadero cuando ambas condiciones se cumplen; en cualquier otro caso es Falso, como cuando se pide traer una gaseosa y un pan, y la orden solo se cumple si se traen ambas cosas. El operador O (OR) es Verdadero si al menos una de las condiciones es Verdadera, como cuando se pide una gaseosa o una bolsa de leche y basta con traer una. El operador NO (NOT) actúa sobre una sola condición y la invierte: lo Verdadero pasa a Falso y viceversa.

Estos operadores se pueden combinar para formar condiciones más complejas, por ejemplo (A Y B) O C, evaluando primero lo que está entre paréntesis y luego combinándolo con el resto. Una expresión con n condiciones simples tiene 2ⁿ combinaciones posibles, por lo que la tabla permite revisar todos los casos sin olvidar ninguno. Por eso son importantes al escribir condiciones en algoritmos: ayudan a comprobar que una decisión funciona en todas las situaciones antes de programarla.\]

## Parte 2: Ejercicios resueltos

*Para cada ejercicio: completa la tabla de verdad (V = Verdadero, F = Falso), escribe el pseudocódigo del algoritmo que evalúa la condición y redacta una breve conclusión indicando en qué casos la condición es Verdadera. Agrega o quita filas si lo necesitas.*

### Nivel Básico (operadores simples)

#### Ejercicio 1: Operador Y

**Condición:** `(edad >= 18) Y (tiene_licencia = Verdadero)`

**Tabla de verdad**

| edad >= 18 | tiene_licencia | Resultado final |
| --- | --- | --- |
| F | F | F |
| F | V | F |
| V | F | F |
| V | V | V |

**Pseudocódigo**

```
[Algoritmo Puede_Conducir
	Definir edad Como Entero
	Definir tiene_licencia Como Logico
	Escribir "Digite la edad:"
	Leer edad
	Escribir "¿Tiene licencia? (Verdadero/Falso):"
	Leer tiene_licencia
	Si (edad >= 18) Y (tiene_licencia = Verdadero) Entonces
		Escribir "Puede conducir."
	SiNo
		Escribir "No puede conducir."
	FinSi
FinAlgoritmo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera únicamente cuando se cumplen las dos condiciones a la vez: la persona es mayor o igual a 18 años y tiene licencia. En los otros tres casos el resultado es Falso: si es menor de edad, si no tiene licencia, o si no cumple ninguna de las dos. Esto ocurre porque es necesario que las dos sean verdaderas.\]

#### Ejercicio 2: Operador O

**Condición:** `(dia = "sábado") O (dia = "domingo")`

**Tabla de verdad**

| dia = "sábado" | dia = "domingo" | Resultado final |
| --- | --- | --- |
| F | F | F |
| F | V | V |
| V | F | V |
| V | V | V |

**Pseudocódigo**

```
[Algoritmo Es_Fin_De_Semana
	Definir dia Como Caracter
	Escribir "Digite el día de la semana (en minúsculas):"
	Leer dia
	Si (dia = "sabado") O (dia = "domingo") Entonces
		Escribir "Es fin de semana."
	SiNo
		Escribir "No es fin de semana."
	FinSi
FinAlgoritmo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera cuando al menos una de las dos comparaciones se cumple: si el día es sábado, si es domingo, Solo es Falsa cuando el día no es ni sábado ni domingo, es decir, de lunes a viernes. En la práctica, la última fila (V, V) no puede ocurrir, porque una variable no puede valer "sábado" y "domingo" al mismo tiempo, pero se incluye para completar la tabla de verdad con todas las combinaciones.\]

#### Ejercicio 3: Operador NO

**Condición:** `NO (esta_lloviendo)`

**Tabla de verdad**

| esta_lloviendo | Resultado final |
| --- | --- |
| F | V |
| V | F |

**Pseudocódigo**

```
[Algoritmo Salir_Sin_Paraguas
	Definir esta_lloviendo Como Logico
	Escribir "¿Está lloviendo? (Verdadero/Falso):"
	Leer esta_lloviendo
	Si NO (esta_lloviendo) Entonces
		Escribir "Puede salir sin paraguas."
	SiNo
		Escribir "Debe llevar paraguas."
	FinSi
FinAlgoritmo
]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera únicamente cuando esta_lloviendo es Falso, es decir, cuando no está lloviendo (primera fila de la tabla). En ese caso se puede salir sin paraguas. Si está lloviendo (esta_lloviendo = Verdadero), el operador NO invierte el valor y el resultado es Falso. El operador NO actúa sobre una sola condición y siempre devuelve lo contrario de su valor.\]

#### Ejercicio 4: Combinación de Y con NO

**Condición:** `(tengo_dinero) Y NO (esta_cerrado)`

**Tabla de verdad**

| tengo_dinero | esta_cerrado | NO (esta_cerrado) | Resultado final |
| --- | --- | --- | --- |
| F | F | V | F |
| F | V | F | F |
| V | F | V | V |
| V | V | F | F |

**Pseudocódigo**

```
[Algoritmo Comprar_En_Tienda
	Definir tengo_dinero, esta_cerrado Como Logico
	Escribir "¿Tiene dinero? (Verdadero/Falso):"
	Leer tengo_dinero
	Escribir "¿La tienda está cerrada? (Verdadero/Falso):"
	Leer esta_cerrado
	Si (tengo_dinero) Y NO (esta_cerrado) Entonces
		Escribir "Puede comprar en la tienda."
	SiNo
		Escribir "No puede comprar en la tienda."
	FinSi
FinAlgoritmo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera únicamente cuando la persona tiene dinero y la tienda no está cerrada, es decir, cuando tengo_dinero = Verdadero y esta_cerrado = Falso (tercera fila de la tabla). En los otros casos el resultado es Falso: si no tiene dinero, si la tienda está cerrada, o si se dan ambas situaciones. Esto ocurre porque el operador NO invierte el valor de esta_cerrado y el operador Y exige que las dos condiciones sean Verdaderas.\]

#### Ejercicio 5: Combinación de O con NO

**Condición:** `NO (tengo_tarea) O (es_fin_de_semana)`

**Tabla de verdad**

| tengo_tarea | es_fin_de_semana | NO (tengo_tarea) | Resultado final |
| --- | --- | --- | --- |
| F | F | V | V |
| F | V | V | V |
| V | F | F | F |
| V | V | F | V |

**Pseudocódigo**

```
[Algoritmo Salir_A_Jugar
	Definir tengo_tarea, es_fin_de_semana Como Logico
	Escribir "¿Tiene tarea? (Verdadero/Falso):"
	Leer tengo_tarea
	Escribir "¿Es fin de semana? (Verdadero/Falso):"
	Leer es_fin_de_semana
	Si NO (tengo_tarea) O (es_fin_de_semana) Entonces
		Escribir "Puede salir a jugar."
	SiNo
		Escribir "No puede salir a jugar."
	FinSi
FinAlgoritmo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera cuando no hay tarea (tengo_tarea = Falso), cuando es fin de semana, o cuando se dan ambas cosas; es decir, en las filas 1, 2 y 4 de la tabla. Solo es Falsa cuando hay tarea y no es fin de semana (tengo_tarea = Verdadero y es_fin_de_semana = Falso), que es la única situación en la que no se puede salir a jugar. Esto ocurre porque el operador O solo necesita que una de las dos condiciones sea Verdadera, y NO convierte "tengo tarea" en "no tengo tarea".\]

### Nivel Intermedio (condiciones compuestas)

#### Ejercicio 6: Acceso a un sistema

**Condición:** `password_correcta Y NO (cuenta_bloqueada)`

**Tabla de verdad**

| password_correcta | cuenta_bloqueada | NO (cuenta_bloqueada) | Resultado final |
| --- | --- | --- | --- |
| F | F | V | F |
| F | V | F | F |
| V | F | V | V |
| V | V | F | F |

**Pseudocódigo**

```
Algoritmo Acceso_Sistema
	Definir password_correcta, cuenta_bloqueada Como Logico
	Escribir "¿La contraseña es correcta? (Verdadero/Falso):"
	Leer password_correcta
	Escribir "¿La cuenta está bloqueada? (Verdadero/Falso):"
	Leer cuenta_bloqueada
	Si password_correcta Y NO (cuenta_bloqueada) Entonces
		Escribir "Acceso permitido."
	SiNo
		Escribir "Acceso denegado."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera únicamente cuando la contraseña es correcta y la cuenta no está bloqueada (tercera fila de la tabla). En los otros tres casos el acceso se niega: si la contraseña es incorrecta, si la cuenta está bloqueada, o si se dan ambas situaciones. Esto ocurre porque NO invierte el valor de cuenta_bloqueada y el operador Y exige que las dos condiciones sean Verdaderas.\]

#### Ejercicio 7: Descuento en una tienda

**Condición:** `(compra_mayor_100 Y cliente_frecuente) O compra_mayor_200`

**Tabla de verdad**

| compra_mayor_100 | cliente_frecuente | compra_mayor_200 | compra_mayor_100 Y cliente_frecuente | Resultado final |
| --- | --- | --- | --- | --- |
| F | F | F | F | F |
| F | F | V | F | V |
| F | V | F | F | F |
| F | V | V | F | V |
| V | F | F | F | F |
| V | F | V | F | V |
| V | V | F | V | V |
| V | V | V | V | V |

**Pseudocódigo**

```
Algoritmo Descuento_Tienda
	Definir compra_mayor_100, cliente_frecuente, compra_mayor_200 Como Logico
	Escribir "¿La compra es mayor a $100? (Verdadero/Falso):"
	Leer compra_mayor_100
	Escribir "¿Es cliente frecuente? (Verdadero/Falso):"
	Leer cliente_frecuente
	Escribir "¿La compra es mayor a $200? (Verdadero/Falso):"
	Leer compra_mayor_200
	Si (compra_mayor_100 Y cliente_frecuente) O compra_mayor_200 Entonces
		Escribir "El cliente recibe descuento."
	SiNo
		Escribir "El cliente no recibe descuento."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera en dos situaciones: cuando la compra es mayor a $200 (filas 2, 4, 6 y 8), sin importar lo demás, o cuando la compra es mayor a $100 y además el cliente es frecuente (filas 7 y 8). En los otros casos (filas 1, 3 y 5) el resultado es Falso. En la práctica, una compra mayor a $200 también es mayor a $100, por lo que algunas combinaciones (como compra_mayor_100 = F con compra_mayor_200 = V) no ocurrirían realmente, pero se incluyen para completar la tabla con todas las combinaciones posibles.\]

#### Ejercicio 8: Aprobación de un crédito

**Condición:** `(ingresos_mayores_1000 Y sin_deudas) O tiene_fiador`

**Tabla de verdad**

| ingresos_mayores_1000 | sin_deudas | tiene_fiador | ingresos_mayores_1000 Y sin_deudas | Resultado final |
| --- | --- | --- | --- | --- |
| F | F | F | F | F |
| F | F | V | F | V |
| F | V | F | F | F |
| F | V | V | F | V |
| V | F | F | F | F |
| V | F | V | F | V |
| V | V | F | V | V |
| V | V | V | V | V |

**Pseudocódigo**

```
Algoritmo Aprobar_Credito
	Definir ingresos_mayores_1000, sin_deudas, tiene_fiador Como Logico
	Escribir "¿Tiene ingresos mayores a $1000? (Verdadero/Falso):"
	Leer ingresos_mayores_1000
	Escribir "¿Está libre de deudas? (Verdadero/Falso):"
	Leer sin_deudas
	Escribir "¿Tiene fiador? (Verdadero/Falso):"
	Leer tiene_fiador
	Si (ingresos_mayores_1000 Y sin_deudas) O tiene_fiador Entonces
		Escribir "Crédito aprobado."
	SiNo
		Escribir "Crédito rechazado."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera en dos situaciones: cuando el solicitante tiene fiador (filas 2, 4, 6 y 8), sin importar sus ingresos o deudas, o cuando tiene ingresos mayores a $1000 y además no tiene deudas (filas 7 y 8). En los otros casos (filas 1, 3 y 5) el resultado es Falso y el crédito se rechaza. Esto ocurre porque el operador O solo necesita que uno de los dos grupos de condiciones se cumpla, y el operador Y dentro del paréntesis exige que ingresos y ausencia de deudas se cumplan a la vez.\]

#### Ejercicio 9: Validación de un triángulo

**Condición:** `(a + b > c) Y (a + c > b) Y (b + c > a)`

**Tabla de verdad**

| a + b > c | a + c > b | b + c > a | Resultado final |
| --- | --- | --- | --- |
| F | F | F | F |
| F | F | V | F |
| F | V | F | F |
| F | V | V | F |
| V | F | F | F |
| V | F | V | F |
| V | V | F | F |
| V | V | V | V |

*Puedes simplificar la tabla si lo consideras conveniente.*

**Pseudocódigo**

```
Algoritmo Validar_Triangulo
	Definir a, b, c Como Real
	Escribir "Digite el lado a:"
	Leer a
	Escribir "Digite el lado b:"
	Leer b
	Escribir "Digite el lado c:"
	Leer c
	Si (a + b > c) Y (a + c > b) Y (b + c > a) Entonces
		Escribir "Los lados forman un triángulo."
	SiNo
		Escribir "Los lados no forman un triángulo."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera únicamente cuando las tres desigualdades se cumplen a la vez (última fila de la tabla): la suma de cada par de lados debe ser mayor que el lado restante. Si alguna de las tres falla, el resultado es Falso y los lados no forman un triángulo. Esto ocurre porque el operador Y exige que todas las condiciones sean Verdaderas. En la práctica, con lados positivos no pueden fallar dos desigualdades al mismo tiempo, por lo que las filas con dos o más F no ocurrirían realmente, pero se incluyen para completar la tabla con todas las combinaciones.\]

#### Ejercicio 10: Clasificación de un número

**Condición:** `(es_positivo Y es_par) O (es_negativo Y es_impar)`

**Tabla de verdad**

| es_positivo | es_par | es_negativo | es_impar | es_positivo Y es_par | es_negativo Y es_impar | Resultado final |
| --- | --- | --- | --- | --- | --- | --- |
| F | F | F | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | V | F | F | F | F |
| F | F | V | V | F | V | V |
| F | V | F | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | V | F | F | F | F |
| F | V | V | V | F | V | V |
| V | F | F | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | V | F | F | F | F |
| V | F | V | V | F | V | V |
| V | V | F | F | V | F | V |
| V | V | F | V | V | F | V |
| V | V | V | F | V | F | V |
| V | V | V | V | V | V | V |

**Pseudocódigo**

```
Algoritmo Numero_Especial
	Definir num Como Entero
	Definir es_positivo, es_par, es_negativo, es_impar Como Logico
	Escribir "Digite un número entero:"
	Leer num
	es_positivo <- num > 0
	es_negativo <- num < 0
	es_par <- (num MOD 2 = 0)
	es_impar <- (num MOD 2 <> 0)
	Si (es_positivo Y es_par) O (es_negativo Y es_impar) Entonces
		Escribir "El número es especial."
	SiNo
		Escribir "El número no es especial."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera cuando el número es positivo y par, o cuando es negativo e impar (filas 4, 8, 12, 13, 14, 15 y 16 de la tabla). En los demás casos es Falsa: por ejemplo, un positivo impar, un negativo par o el cero. Esto ocurre porque el operador O solo necesita que uno de los dos grupos se cumpla, y cada grupo usa Y, que exige que ambas condiciones sean Verdaderas. En la práctica, un número no puede ser a la vez positivo y negativo ni par e impar, por lo que solo ocurren realmente las filas 13 (positivo par, Verdadero), 10 (positivo impar, Falso), 7 (negativo par, Falso) y 4 (negativo impar, Verdadero); las demás se incluyen para completar la tabla con todas las combinaciones.\]

### Nivel Avanzado (aplicación en algoritmos)

#### Ejercicio 11: Sistema de inicio de sesión con múltiples condiciones

**Condición:** `usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado)`

**Tabla de verdad**

| usuario_correcto Y password_correcta | NO (cuenta_bloqueada) | correo_verificado O telefono_verificado | Resultado final |
| --- | --- | --- | --- |
| F | F | F | F |
| F | F | V | F |
| F | V | F | F |
| F | V | V | F |
| V | F | F | F |
| V | F | V | F |
| V | V | F | F |
| V | V | V | V |

*Con 5 variables la tabla completa tiene muchas filas: puedes agrupar variables (por ejemplo, correo_verificado O telefono_verificado en una sola columna) o agregar las filas que necesites.*

**Pseudocódigo**

```
Algoritmo Inicio_Sesion
	Definir usuario_correcto, password_correcta, cuenta_bloqueada Como Logico
	Definir correo_verificado, telefono_verificado Como Logico
	Escribir "¿El usuario es correcto? (Verdadero/Falso):"
	Leer usuario_correcto
	Escribir "¿La contraseña es correcta? (Verdadero/Falso):"
	Leer password_correcta
	Escribir "¿La cuenta está bloqueada? (Verdadero/Falso):"
	Leer cuenta_bloqueada
	Escribir "¿Verificó su correo? (Verdadero/Falso):"
	Leer correo_verificado
	Escribir "¿Verificó su teléfono? (Verdadero/Falso):"
	Leer telefono_verificado
	Si usuario_correcto Y password_correcta Y NO (cuenta_bloqueada) Y (correo_verificado O telefono_verificado) Entonces
		Escribir "Inicio de sesión exitoso."
	SiNo
		Escribir "No puede iniciar sesión."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera únicamente cuando se cumplen las tres partes a la vez (última fila de la tabla): el usuario y la contraseña son correctos, la cuenta no está bloqueada y el usuario verificó al menos uno de los dos medios (correo o teléfono). Si falla cualquiera de las tres, el resultado es Falso. En la tabla completa de 5 variables (32 filas), esto corresponde a solo 3 filas Verdaderas: las que tienen usuario y contraseña correctos, cuenta no bloqueada y alguna de las combinaciones de verificación (correo, teléfono o ambos).\]

#### Ejercicio 12: Elegibilidad para una beca

**Condición:** `(promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones)`

**Tabla de verdad**

| promedio_ge_8_5 | sin_reprobadas | promedio_ge_9_0 | tiene_publicaciones | Resultado final |
| --- | --- | --- | --- | --- |
| F | F | F | F | F |
| F | F | F | V | F |
| F | F | V | F | F |
| F | F | V | V | V |
| F | V | F | F | F |
| F | V | F | V | F |
| F | V | V | F | F |
| F | V | V | V | V |
| V | F | F | F | F |
| V | F | F | V | F |
| V | F | V | F | F |
| V | F | V | V | V |
| V | V | F | F | V |
| V | V | F | V | V |
| V | V | V | F | V |
| V | V | V | V | V |

**Pseudocódigo**

```
Algoritmo Beca_Estudiante
	Definir promedio Como Real
	Definir reprobadas, publicaciones Como Entero
	Definir promedio_ge_8_5, sin_reprobadas, promedio_ge_9_0, tiene_publicaciones Como Logico
	Escribir "Digite el promedio del estudiante:"
	Leer promedio
	Escribir "Digite la cantidad de materias reprobadas:"
	Leer reprobadas
	Escribir "Digite la cantidad de publicaciones:"
	Leer publicaciones
	promedio_ge_8_5 <- promedio >= 8.5
	sin_reprobadas <- reprobadas = 0
	promedio_ge_9_0 <- promedio >= 9.0
	tiene_publicaciones <- publicaciones >= 2
	Si (promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones) Entonces
		Escribir "El estudiante es elegible para la beca."
	SiNo
		Escribir "El estudiante no es elegible para la beca."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera en dos situaciones: cuando el promedio es mayor o igual a 8.5 y no hay materias reprobadas (filas 13 a 16), o cuando el promedio es mayor o igual a 9.0 y hay al menos 2 publicaciones (filas 4, 8, 12 y 16). En las demás filas el resultado es Falso. Esto ocurre porque el operador O solo necesita que uno de los dos grupos se cumpla, y cada grupo usa Y, que exige que ambas condiciones sean Verdaderas. En la práctica, un promedio mayor o igual a 9.0 también es mayor o igual a 8.5, por lo que las filas con promedio_ge_9_0 = V y promedio_ge_8_5 = F no ocurrirían realmente, pero se incluyen para completar la tabla con todas las combinaciones.\]

#### Ejercicio 13: Control de acceso a una sala VIP

**Condición:** `(tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores))`

**Tabla de verdad**

| tiene_invitacion | es_mayor | es_socio | acompanado_menores | Resultado final |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

**Pseudocódigo**

```
[Escribe aquí el pseudocódigo]
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;Respuesta\]

#### Ejercicio 14: Validación de una contraseña segura

**Condición:** `longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial`

**Tabla de verdad**

| tiene_invitacion | es_mayor | es_socio | acompanado_menores | Resultado final |
| --- | --- | --- | --- | --- |
| F | F | F | F | F |
| F | F | F | V | F |
| F | F | V | F | V |
| F | F | V | V | F |
| F | V | F | F | F |
| F | V | F | V | F |
| F | V | V | F | V |
| F | V | V | V | F |
| V | F | F | F | F |
| V | F | F | V | F |
| V | F | V | F | V |
| V | F | V | V | F |
| V | V | F | F | V |
| V | V | F | V | V |
| V | V | V | F | V |
| V | V | V | V | V |

**Pseudocódigo**

```
Algoritmo Acceso_Sala_VIP
	Definir tiene_invitacion, es_mayor, es_socio, acompanado_menores Como Logico
	Escribir "¿Tiene invitación? (Verdadero/Falso):"
	Leer tiene_invitacion
	Escribir "¿Es mayor de edad? (Verdadero/Falso):"
	Leer es_mayor
	Escribir "¿Es socio del club? (Verdadero/Falso):"
	Leer es_socio
	Escribir "¿Está acompañado de menores? (Verdadero/Falso):"
	Leer acompanado_menores
	Si (tiene_invitacion Y es_mayor) O (es_socio Y NO (acompanado_menores)) Entonces
		Escribir "Puede entrar a la sala VIP."
	SiNo
		Escribir "No puede entrar a la sala VIP."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera en dos situaciones: cuando la persona tiene invitación y es mayor de edad (filas 13 a 16), sin importar si es socio, o cuando es socio y no está acompañado de menores (filas 3, 7, 11, 13, 14 y 15), sin importar si tiene invitación. En las demás filas el resultado es Falso. Un caso destacable es la fila 16: aunque el socio vaya acompañado de menores, puede entrar si además tiene invitación y es mayor, porque el operador O solo necesita que uno de los dos grupos se cumpla.\]

#### Ejercicio 15: Sistema de alerta de temperatura

**Condición:** `(temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte)`

**Tabla de verdad**

| temp_mayor_40 | humedad_mayor_80 | temp_menor_0 | viento_fuerte | Resultado final |
| --- | --- | --- | --- | --- |
| F | F | F | F | F |
| F | F | F | V | F |
| F | F | V | F | F |
| F | F | V | V | V |
| F | V | F | F | F |
| F | V | F | V | F |
| F | V | V | F | F |
| F | V | V | V | V |
| V | F | F | F | F |
| V | F | F | V | F |
| V | F | V | F | F |
| V | F | V | V | V |
| V | V | F | F | V |
| V | V | F | V | V |
| V | V | V | F | V |
| V | V | V | V | V |

**Pseudocódigo**

```
Algoritmo Alerta_Temperatura
	Definir temperatura, humedad Como Real
	Definir viento_fuerte Como Logico
	Definir temp_mayor_40, humedad_mayor_80, temp_menor_0 Como Logico
	Escribir "Digite la temperatura en °C:"
	Leer temperatura
	Escribir "Digite la humedad en %:"
	Leer humedad
	Escribir "¿Hay viento fuerte? (Verdadero/Falso):"
	Leer viento_fuerte
	temp_mayor_40 <- temperatura > 40
	humedad_mayor_80 <- humedad > 80
	temp_menor_0 <- temperatura < 0
	Si (temp_mayor_40 Y humedad_mayor_80) O (temp_menor_0 Y viento_fuerte) Entonces
		Escribir "ALARMA ACTIVADA."
	SiNo
		Escribir "Alarma desactivada."
	FinSi
FinAlgoritmo
```

**Conclusión:** ¿En qué casos la condición es Verdadera?

&#91;La condición es Verdadera en dos situaciones: cuando la temperatura es mayor a 40 °C y la humedad mayor al 80% (filas 13 a 16), o cuando la temperatura es menor a 0 °C y hay viento fuerte (filas 4, 8, 12 y 16). En las demás filas el resultado es Falso y la alarma no se activa. Esto ocurre porque el operador O solo necesita que uno de los dos grupos se cumpla, y cada grupo usa Y, que exige que ambas condiciones sean Verdaderas. En la práctica, la temperatura no puede ser a la vez mayor a 40 °C y menor a 0 °C, por lo que las filas 11, 12, 15 y 16 no ocurrirían realmente, pero se incluyen para completar la tabla con todas las combinaciones.\]

## Reflexión final

*Un párrafo sobre qué aprendiste al construir tablas de verdad y por qué crees que son importantes para escribir condiciones en algoritmos.*

&#91;Al construir las tablas de verdad aprendí que una condición no se puede dar por correcta solo porque "suena bien": hay que revisar todas las combinaciones posibles para saber exactamente cuándo es Verdadera y cuándo es Falsa. Me ayudó a entender cómo funcionan los operadores Y, O y NO, y cómo cambia el resultado cuando se combinan y se agrupan con paréntesis, como en la sala VIP, la beca o el sistema de alerta de temperatura. También noté que algunas combinaciones de la tabla no ocurren en la realidad, como un número positivo y negativo a la vez, pero que se incluyen para no dejar ningún caso sin analizar. Considero que son importantes antes de escribir condiciones en un algoritmo porque permiten detectar errores lógicos desde el principio, evitan que el programa deje pasar casos que no debería (o bloquee los que sí debería) y dan seguridad de que la decisión funciona en todas las situaciones antes de programarla.\]


[⬅ Volver al README](../../README.md)