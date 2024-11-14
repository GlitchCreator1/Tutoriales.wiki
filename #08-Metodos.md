# Introducción:

En Roblox Studio, **existen tres métodos** específicos para las instancias: `:Clone()`, `:Destroy()` y `:ClearAllChildren()`. **Cada uno de ellos tiene una función específica** que te permite modificar la estructura de tu juego de forma precisa.

# Explicación de los métodos:

### `:Clone()` 
**Este método crea una copia exacta de una instancia existente.** La nueva instancia **tendrá las mismas propiedades, configuraciones y comportamiento** que la original, **a no ser que sean modificados** Esto es útil para crear objetos repetitivos o para modificar una copia sin afectar al original.

#### **Ejemplo:**

![Pantallazo 02-04-2024 09 46 13](https://github.com/ElBubens/Tutoriales/assets/150555634/83183f74-dd1c-406d-bdf6-1a97836ccec5)

**En el ejemplo anterior, realizamos un script** cuya **función es clonar la misma parte,** **con la única diferencia que aparezcan en las coordenadas** `-6.4, 0.5, 166.6` del mapa.

### `:Destroy()`

**Este método elimina una instancia y todos sus descendientes del juego.** Es importante **tener en cuenta que esta acción es irreversible.** **Se utiliza para eliminar objetos que ya no son necesarios o para liberar memoria.**

#### **Ejemplo:**

![Pantallazo 07-04-2024 16 32 56](https://github.com/ElBubens/Tutoriales/assets/150555634/ae93591e-aa57-491c-85cb-c781add8c6a7)

**En el ejemplo anterior, realizamos un script** que lo único **que hace** es que **cuando se haga clic en la pieza, la pieza se destruye.**

### `:ClearAllChildren()`

**Este método elimina todos los descendientes de una instancia sin eliminar la instancia en sí.** Es útil p**ara vaciar un contenedor o para eliminar un grupo de objetos sin afectar a la estructura principal.**

#### **Ejemplo:**

![Pantallazo 07-04-2024 16 32 56](https://github.com/ElBubens/Tutoriales/assets/150555634/c8a740f9-c88f-4cbd-a531-73241ae31ae4)

**En el ejemplo anterior, realizamos un script que es similar al de `:Destroy()`,** con **la única diferencia de que solo destruye las partes descendientes de la pieza definida.**

# Conclusión:

**Los métodos `:Clone()`, `:Destroy()` y `:ClearAllChildren()` son herramientas esenciales para trabajar con instancias en Roblox Studio.** **Comprender su funcionamiento te permite crear estructuras de objetos complejas, optimizar tu código y mejorar el rendimiento de tu juego.**
