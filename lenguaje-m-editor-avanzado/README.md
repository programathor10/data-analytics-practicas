# Práctica 2: Script de limpieza en Lenguaje M (Editor Avanzado)

Ejercicio práctico de ETL y transformación de datos en Power Query escribiendo el código **M** directamente en el Editor Avanzado, sin depender de los botones de la interfaz. El objetivo es limpiar un export de ventas de **TechStore** con espacios residuales, categorías inconsistentes, comillas sueltas, registros de prueba y tipos de datos sin definir.

* **Script completo:** [`script_limpieza.md`](./script_limpieza.md)
* **Resultado final:** 5 filas válidas, tipos de datos asignados (`Int64.Type`, `type text`, `type number`, `type date`) y sin errores de ejecución.

---

## Preguntas técnicas

### 1. Si en lugar de `Text.Proper` hubieras usado `Text.Upper` para estandarizar la categoría, ¿qué tendrías que cambiar en el filtro de los registros de prueba? ¿Por qué?
Tendría que cambiar la condición de filtrado en `Table.SelectRows` de `each [categoria] <> "Prueba"` a `each [categoria] <> "PRUEBA"`. Esto se debe a que el lenguaje M es *case sensitive* (distingue entre mayúsculas y minúsculas): si `Text.Upper` convierte todos los textos a mayúsculas, el valor `"PRUEBA"` no coincidiría con `"Prueba"` y los registros de prueba no se eliminarían.

### 2. Si mañana llega un registro con la categoría `"prueba "` (con un espacio al final), ¿tu script lo elimina? Si no, ¿qué paso agregarías y en qué lugar del script?
No, el script actual **no** lo eliminaría porque `Text.Trim` solo se aplicó sobre la columna `nombre_producto`, no sobre `categoria`. Al aplicar `Text.Proper("prueba ")` el resultado sería `"Prueba "` (con el espacio residual al final), que no es exactamente igual a `"Prueba"`.

Para resolverlo, agregaría `{"categoria", Text.Trim, type text}` dentro del paso `LimpiarEspacios` (junto con `nombre_producto`), **antes** de estandarizar con `Text.Proper` y **antes** de filtrar en `EliminarPruebas`.

### 3. ¿Cuál es la diferencia entre usar `Text.Trim` y `Text.Clean` en M?
* **`Text.Trim`:** elimina únicamente los espacios en blanco (o un carácter específico si se indica) al **inicio y al final** de una cadena de texto.
* **`Text.Clean`:** elimina **caracteres no imprimibles o de control** (como saltos de línea, tabulaciones o retornos de carro, códigos ASCII del 0 al 31) que suelen aparecer en exportaciones de sistemas legacy.

### 4. ¿Por qué filtraste los registros `"PRUEBA"` después de estandarizar la categoría y no antes?
Porque M es *case sensitive*. Si filtrara antes de estandarizar, tendría que cubrir todas las variantes posibles de escritura (`"PRUEBA"`, `"prueba"`, `"Prueba"`, `"PrUeBa"`, etc.) en la condición del `Table.SelectRows`. Al aplicar `Text.Proper` primero, unifico todas las variantes en un solo formato (`"Prueba"`) y el filtro queda simple, legible y a prueba de inconsistencias de capitalización.

