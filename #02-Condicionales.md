# Introducción

Las condicionales son **estructuras de control** fundamentales en la programación, y en Lua no son una excepción. Estas estructuras **te permiten tomar decisiones** y **ejecutar diferentes líneas de código** dependiendo de **una condición específica.**

# ¿Qué es una condicional?

**Una condicional es una estructura de control que permite tomar decisiones en un programa.** Se basa en una condición que puede ser verdadera o falsa, y en función de esto, se ejecuta un código u otro.

En otras palabras:

1. **Si la condición se cumple:** Se ejecuta un conjunto de instrucciones.
1. **Si la condición no se cumple:** Se ejecuta otro conjunto de instrucciones.


# ¿Cómo se usa una condicional?

Imagina que quieres comparar dos números. Con las condicionales, puedes determinar si un número es mayor, menor o igual que otro, y ejecutar un código específico para cada caso.

**Ejemplo:**

`numero1 = 7 --- Definimos nuestros valores.`

`numero2 = 27`

`if numero1 < numero2 then` Si la condicion se cumple

  `print(numero1, "es menor que", numero2)` Se ejecuta este codigo.

`elseif numero1 > numero2 then` Si no se cumple la primera condicion y esta se cumple

  `print(numero2, "es menor que", numero1)` Se ejecuta este codigo.

`elseif numero1 == numero2 then` Si ninguna de las condiciones anteriores se cumplen

  `print(numero1, "y", numero2, "son iguales.")` Se ejecuta este codigo.

`end`

En este ejemplo, primero definimos dos variables, `numero1` y `numero2`. Luego, utilizamos un `if` para verificar si `numero1` es menor que `numero2`. Si la condición se cumple, se imprime un mensaje que indica que `numero1` es menor que `numero2`. De lo contrario, se verifica si `numero1` es mayor que `numero2`. Si ninguna de las dos condiciones anteriores se cumple, se imprime un mensaje que indica que `numero1` y `numero2` son iguales.

# Las ventajas de usar condicionales:

* Permiten crear **códigos más flexibles y adaptables** a diferentes situaciones.
* Ayudan a **organizar y estructurar** tu código de forma más lógica.
* Te permiten **controlar el flujo de ejecución** de tu programa.

# Tipos de condicionales en Lua:

1. `if`: Se utiliza para verificar una condición y ejecutar un código si se cumple.
1. `elseif`: Se utiliza para verificar una condición si la condición anterior no se ha cumplido.
1. `else`: Se utiliza para ejecutar un código si ninguna de las condiciones anteriores se ha cumplido.
1. `end`: Se utiliza para finalizar una estructura condicional.

# Conclusión

**Las condicionales en Lua** son estructuras de control que te permiten **tomar decisiones** y **ejecutar diferentes acciones** en función de una **condición específica**. Son como los "si... entonces..." del lenguaje de la programación, permitiéndote crear **códigos más flexibles y adaptables** a diferentes situaciones.
