```m 
let
    Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("ZZBBTsMwEEWvMvK6QbYTQ1g2tBIIKlU0iEXownW9sJR4IieRuE7PwBFyMSZGSDXsZp70NH9+0zDBVgxedD9iD/uAIBQQecCun0Zt3PzlaRWS8xvOaZJcFhkXGVfsuGqYJLTDabDw5HU7X7pTcAYJamPsgMHhsEjlH7mMck6otqbVZ4SdNfPFk/vBiO5f37bVmoZ7lZpCRrOIZ70bMUDx/D9voZK4MuN59BSh9UQRp1YHO0BVR3B2+PNkKgkepVtCh8MGtp+jDZ4aqqvriCJPtPy3mjtC7/ZkdAePm+XMdSOlSp3lr+M3", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [id_venta = _t, nombre_producto = _t, categoría = _t, precio = _t, fecha_venta = _t]),

        #"Tipo cambiado" = Table.TransformColumnTypes(Origen,{{"id_venta", Int64.Type}, {"nombre_producto", type text}, {"categoría", type text}, {"precio", Int64.Type}, {"fecha_venta", type date}}),

    // Paso 1: Renombramos la columna "categoría" a "categoria" (sin tilde) para estandarizar el esquema
    RenombrarCategoria = Table.RenameColumns(#"Tipo cambiado", {{"categoría", "categoria"}}),

    // Paso 1: Eliminamos la comilla doble residual en "Teclado Mecánico"
    LimpiarComillaTeclado = Table.ReplaceValue(RenombrarCategoria, "Teclado Mecánico""", "Teclado Mecánico", Replacer.ReplaceText, {"nombre_producto"}),

    // Paso 2: Eliminar espacio en blanco al inicio y al final de nombre_producto
    LimpiarEspacios = Table.TransformColumns(LimpiarComillaTeclado, {{"nombre_producto", Text.Trim, type text}}),

    // Paso 3: Estandarizar la columna categoria a Title Case para unificar "computación", "COMPUTACIÓN" y "Computación"
    EstandarizarCategoria = Table.TransformColumns(LimpiarEspacios, {{"categoria", Text.Proper, type text}}),

    // Paso 4: Filtrar y eliminar registros de prueba excluyendo donde categoria sea exactamente "Prueba"
    EliminarPruebas = Table.SelectRows(EstandarizarCategoria, each [categoria] <> "Prueba"),

    // Paso 5: Definir los tipos de datos correctos para el análisis y modelado posterior
    TiparColumnas = Table.TransformColumnTypes(EliminarPruebas, {
        {"id_venta", Int64.Type},
        {"nombre_producto", type text},
        {"categoria", type text},
        {"precio", type number},
        {"fecha_venta", type date}
    })
in
    TiparColumnas
```
