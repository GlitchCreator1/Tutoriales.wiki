# Introducción:

En Roblox, la creación de mundos y objetos se basa en elementos llamados "partes". Si deseas personalizar estas partes con propiedades como diferentes colores, materiales, niveles de transparencia o estados de anclaje, puedes utilizar un script con un menú interactivo que permita al jugador seleccionar las opciones deseadas.

# ¿Qué son los parámetros en Roblox Lua?

Los parámetros son **variables especiales** que se utilizan para **pasar información a una función** cuando se la llama. Permiten que la función sea más flexible y adaptable a diferentes situaciones, ya que le permiten recibir datos específicos para realizar su tarea.

# Tipos de parámetros en Roblox Lua:

En Roblox Lua, existen dos tipos principales de parámetros:

1. **Texto:** Sirven para definir el nombre de un objeto, el color de un objeto, el material de un objeto, entre otros. Es **necesario que estén entre comillas dobles ("").**

1. **Numérico:** Pueden servir para definir la transparencia, la posición, entre otros. **No tienen que estar entre comillas dobles.**

1. **Booleano:** Para indicar si la pieza está anclada, si es traspasable, si es tocable, entre otros. Los parámetros booleanos pueden ser true o false y **no llevan comillas dobles.**

# Ejemplo explicado de parámetros:

Consideremos una función simple que crea una parte con un nombre y un color específicos:

![Pantallazo 30-04-2024 21 13 41](https://github.com/ElBubens/Tutoriales/assets/150555634/07c1d3dd-06cf-46b5-9457-605fbb009123)

* La función `crearParte `define dos parámetros: `nombre `y `color`.

* Al llamar a la función, se pasan los valores específicos para nombre `("MiParte")` y color `("Really red")`.

* Dentro de la función, se crea una nueva parte `(ParteNueva = Instance.new("Part"))`.

* Se configura el nombre de la parte `(ParteNueva.Name = nombre)` utilizando el valor del parámetro nombre.

* Se configura el color de la parte `(ParteNueva.BrickColor = BrickColor.new(color))` utilizando el valor del parámetro color.

* Finalmente, se agrega la parte al espacio de trabajo `(ParteNueva.Parent = game.Workspace)`.

# Tips para utilizar parámetros en Roblox Lua:

**Nombres claros y descriptivos:** Elige nombres de parámetros que sean fáciles de entender y que reflejen claramente el propósito de cada uno.

**Tipado de datos:** Especifica el tipo de dato que se espera para cada parámetro (texto, número, booleano, etc.) para mejorar la legibilidad y evitar errores.

**Validación de datos:** Comprueba que los valores proporcionados a los parámetros sean válidos y estén dentro del rango esperado.

**Valores predeterminados:** Define valores predeterminados para los parámetros en caso de que no se proporcionen al llamar a la función.

**Documentación:** Documenta tus funciones, incluyendo la descripción de cada parámetro y el tipo de dato esperado.

# Conclusión:

Los parámetros son una herramienta fundamental en la programación de Roblox Lua que permite crear funciones más flexibles, reutilizables y modulares. Al comprender y utilizar correctamente los parámetros, puedes escribir código más eficiente, organizado y fácil de mantener.
