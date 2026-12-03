

* **`EMPLEADO`:** Cada fila es un trabajador contratado en el restaurante, identificado de manera única por su `ID_Empleado` y su `RFC`.
* **`MESERO`:** Cada fila es un empleado especializado en la atención de mesas en sala dentro de un `Turno` específico.
* **`CHEF`:** Cada fila es un empleado especializado en la preparación de alimentos, con sus `AñosExperiencia` y `Especialidad`.
* **`CLIENTE`:** Cada fila es un comensal registrado en el sistema con sus datos de contacto y domicilio (`Calle`, `Numero`, `Colonia`).
* **`TELEFONO_CLIENTE`:** Cada fila es un número telefónico individual vinculado a un cliente específico.
* **`PEDIDO`:** Cada fila es una orden de consumo levantada en una `FechaHora` determinada por un mesero para un cliente.
* **`DETALLE_PEDIDO`:** Cada fila es un renglón o línea de un pedido que especifica qué platillo se solicitó, en qué `Cantidad` y a qué `PrecioUnitario` histórico.
* **`PLATILLO`:** Cada fila es un producto gastronómico ofrecido en el menú del restaurante con su precio vigente.
* **`ASIGNACION_CHEF_PLATILLO`:** Cada fila es la asignación formal que vincula a un chef con un platillo que está autorizado a preparar desde una `FechaAsignacion`.

---

### 2. Evaluación contra las cuatro pautas informales de diseño

|Tabla|Pauta que falla|Diagnóstico y justificación|
|:--|:--|:--|
|**`CLIENTE`**|**Sin anomalías **|Conserva la columna `Telefono` a pesar de existir ya la tabla `TELEFONO_CLIENTE` para este atributo multivaluado. Si un cliente registra varios números, o se deja `CLIENTE.Telefono` en `NULL` o se duplica un dato generando anomalías de actualización.|
|**`EMPLEADO`**|**Sin anomalías **|Incluye `Telefono` como columna atómica única cuando en el modelo EER se definió como multivaluado (doble elipse). Almacenar un solo número limita la regla de negocio y obliga a dejar valores nulos o concatenar cadenas.|
|**`PLATILLO`**|**Semántica clara **|Contiene la llave foránea `ID_Empleado` (Chef), mezclando la definición del platillo en el menú con la asignación de personal. Como la relación entre chef y platillo es de muchos a muchos (`ASIGNACION_CHEF_PLATILLO`), mantener esa FK en `PLATILLO` obliga a elegir arbitrariamente a un solo chef o a duplicar platillos.|
|**`CHEF`**|**Semántica clara**|Presenta una columna residual llamada `Row 3` en el esquema Crow's Foot en lugar de `Especialidad` (como estaba definido en el diagrama Chen), perdiendo claridad semántica.|
|**`DETALLE_PEDIDO`**|**Sin anomalías**|Almacena el atributo derivado `Subtotal` ($Cantidad \times PrecioUnitario$). Si se actualiza `Cantidad` o `PrecioUnitario` sin recalcular `Subtotal`, se produce una anomalía de modificación.|
|**`PEDIDO`**|**Sin anomalías**|Almacena el atributo derivado `Total` ($\sum Subtotal$). Cualquier inserción, borrado o edición en `DETALLE_PEDIDO` deja inconsistente el monto total guardado en `PEDIDO`.|
|**`MESERO`, `TELEFONO_CLIENTE`, `ASIGNACION_CHEF_PLATILLO`**|**Ninguna**|Cumplen con las cuatro pautas: tienen un significado único y claro, no presentan redundancias ni anomalías, no requieren nulos en atributos clave y no generan tuplas espurias al reunirse.|