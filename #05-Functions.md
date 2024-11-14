# Introducción:

**Las funciones son herramientas esenciales en cualquier lenguaje de programación,** incluido Roblox Lua. Te permiten organizar y reutilizar tu código, lo que facilita el mantenimiento y la legibilidad del programa.

# ¿Qué son las funciones?

En términos simples, las funciones son como **bloques de código independientes** que realizan una tarea específica. Puedes llamarlas desde otras partes del programa para ejecutar esa tarea.

# Estructura de una función:

* **Declaración:** La primera línea **define la función con la palabra clave: `function`,** seguida del nombre de la función y los paréntesis que contienen los parámetros (si los hay).

* **Parámetros:** **Variables especiales** que se **pueden pasar a la función cuando la llamas.** **(No mencionaremos los parámetros en este artículo).**

* **Cuerpo:** El **bloque de código que se ejecuta** cuando se llama a la función.

# Ejemplo:

![Pantallazo 08-04-2024 15 11 17](https://github.com/ElBubens/Tutoriales/assets/150555634/888f705c-a228-4649-a82b-68bc81bc3d20)

Este script de Roblox Lua crea una única pieza roja y translúcida en el espacio de trabajo del juego.

Paso a paso:

* **Función** `crearparte`

  * La primera línea `function crearparte()` define una función llamada `crearparte`. Esta función no recibe ningún parámetro (información variable pasada a la función).

* Creación de la pieza

  * La segunda línea `local ParteNueva = Instance.new("Part")` crea una nueva instancia de tipo "Part" y la almacena en la variable local `ParteNueva`.
Configuración de la pieza

* Las siguientes líneas configuran las propiedades de la pieza ParteNueva:

  * `ParteNueva.Parent = game.Workspace`: Establece el padre de la pieza como el espacio de trabajo (game.Workspace), agregándola al juego.

  * `ParteNueva.BrickColor = BrickColor.new("Really red")`: Define el color de la pieza como rojo intenso.

  * `ParteNueva.Transparency = 0.5`: Establece la transparencia de la pieza al 50%.

  * `ParteNueva.Material = Enum.Material.Neon`: Define el material de la pieza como neón.

  * `ParteNueva.Position = Vector3.new(0, 35, 0)`: Establece la posición de la pieza en las coordenadas (0, 35, 0).

  * `ParteNueva.Anchored = true`: Fija la pieza en su posición para que no se mueva con la física del juego.

  * `ParteNueva.Name = "Parte sin nombre"`: Le asigna el nombre "Parte sin nombre" a la pieza para identificarla en el Explorador (opcional).

* Llamada a la función

  * La última línea `crearparte()` llama a la función `crearparte` que acabamos de definir. Al no tener parámetros, la función usará los valores predeterminados establecidos dentro de su código.

# Conclusión:

Las funciones son una herramienta poderosa para mejorar tu código en Roblox Lua. Te permiten:

* **Organizar tu código:** Divide tu programa en bloques más pequeños y manejables.
* **Reutilizar código:** Usa la misma función para crear diferentes objetos o realizar diferentes tareas.
* **Mejorar la legibilidad:** Haz que tu código sea más fácil de leer y comprender.
* **Escribir código más eficiente:** Reduce la cantidad de código duplicado.
