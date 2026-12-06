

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
|**`CLIENTE`**|**Sin anomalías**|Conserva la columna `Telefono` a pesar de existir ya la tabla `TELEFONO_CLIENTE` para este atributo multivaluado. Si un cliente registra varios números, o se deja la columna vacía si no tiene teléfono, se generan redundancia y valores nulos innecesarios.|
|**`EMPLEADO`**|**Sin anomalías**|Incluye `Telefono` como columna atómica única cuando en el modelo EER se definió como multivaluado (doble elipse). Almacenar un solo número limita la regla del modelo y puede causar pérdida de información o duplicación de empleados para representar varios teléfonos.|
|**`PLATILLO`**|**Semántica clara**|Contiene la llave foránea `ID_Empleado` (Chef), mezclando la definición del platillo en el menú con la asignación de personal. Como la relación entre chef y platillo puede ser muchos a muchos, esta columna puede representar únicamente una asignación y no una propiedad inherente del platillo.|
|**`CHEF`**|**Semántica clara**|Presenta una columna residual llamada `Row 3` en el esquema Crow's Foot en lugar de `Especialidad` (como estaba definido en el diagrama Chen), perdiendo claridad semántica y dificultando comprender qué dato representa.|
|**`DETALLE_PEDIDO`**|**Sin anomalías**|Almacena el atributo derivado `Subtotal` ($Cantidad \times PrecioUnitario$). Si se actualiza `Cantidad` o `PrecioUnitario` sin recalcular `Subtotal`, se produce inconsistencia; además, el valor puede calcularse siempre a partir de los otros dos.|
|**`PEDIDO`**|**Sin anomalías**|Almacena el atributo derivado `Total` ($\sum Subtotal$). Cualquier inserción, borrado o edición en `DETALLE_PEDIDO` deja inconsistente el monto total guardado en `PEDIDO`, salvo que existan mecanismos automáticos de sincronización.|
|**`MESERO`, `TELEFONO_CLIENTE`, `ASIGNACION_CHEF_PLATILLO`**|**Ninguna**|Cumplen con las cuatro pautas: tienen un significado único y claro, no presentan redundancias ni anomalías, no requieren nulos artificiales y sus claves determinan sus atributos propios.|





## Ejercicio 1.2. Las dependencias funcionales

### 1. Conjunto $F$ de dependencias funcionales

* **En EMPLEADO:**
  * $DF_1: \text{ID\_Empleado} \rightarrow \text{Nombre, Telefono, FechaContratacion, RFC}$  
    *Justificación:* Cada empleado recibe un identificador interno único que determina sus datos personales y de contratación.
  * $DF_2: \text{RFC} \rightarrow \text{ID\_Empleado, Nombre, Telefono, FechaContratacion}$  
    *Justificación:* Por normativa fiscal, el Registro Federal de Contribuyentes (RFC) es único por persona física en México.

* **En MESERO:**
  * $DF_3: \text{ID\_Empleado} \rightarrow \text{Turno}$  
    *Justificación:* Todo mesero tiene asignado un único turno de atención activo (matutino, vespertino o nocturno).

* **En CHEF:**
  * $DF_4: \text{ID\_Empleado} \rightarrow \text{AñosExperiencia, Especialidad}$  
    *Justificación:* Cada chef registrado tiene asociada su trayectoria en años y su especialidad culinaria principal.

* **En CLIENTE:**
  * $DF_5: \text{ID\_Cliente} \rightarrow \text{Nombre, Correo, Calle, Numero, Colonia, Telefono}$  
    *Justificación:* Cada cliente cuenta con un identificador único que determina sus datos de contacto y domicilio.

* **En TELEFONO_CLIENTE:**
  * $DF_6: \{\text{ID\_Cliente, Telefono}\} \rightarrow \{\text{ID\_Cliente, Telefono}\}$ *(Dependencia trivial)*  
    *Justificación:* Un cliente puede registrar múltiples números telefónicos y un mismo número fijo puede pertenecer a más de un cliente del mismo hogar; ambos atributos forman la clave.

* **En PEDIDO:**
  * $DF_7: \text{ID\_Pedido} \rightarrow \text{FechaHora, ID\_Cliente, ID\_Mesero, Total}$  
    *Justificación:* Cada orden tiene un folio único, ocurre en una fecha y hora específica, pertenece a un único cliente y es atendida por un único mesero.

* **En PLATILLO:**
  * $DF_8: \text{ID\_Platillo} \rightarrow \text{Nombre, Descripcion, Precio, ID\_Empleado}$  
    *Justificación:* Cada platillo de la carta tiene un código único que determina su nombre, descripción y precio vigente.

* **En DETALLE_PEDIDO:**
  * $DF_9: \{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{Cantidad, PrecioUnitario, Subtotal}$  
    *Justificación:* Dentro de un mismo pedido, un platillo se consolida en un solo renglón que indica la cantidad solicitada y el precio unitario vigente al momento de levantar la orden.
  * $DF_{10}: \{\text{Cantidad, PrecioUnitario}\} \rightarrow \text{Subtotal}$  
    *Justificación:* Por regla aritmética de facturación del restaurante, el subtotal de cada renglón equivale exactamente al producto de la cantidad por el precio unitario.

* **En ASIGNACION_CHEF_PLATILLO:**
  * $DF_{11}: \{\text{ID\_Empleado, ID\_Platillo}\} \rightarrow \text{FechaAsignacion}$  
    *Justificación:* La fecha de asignación corresponde al momento en que a un chef específico se le asigna la preparación de un platillo determinado.

---

### 2. Cálculo de cierre de atributos para claves candidatas

#### Tabla EMPLEADO
Esquema: $R = \{\text{ID\_Empleado, Nombre, Telefono, FechaContratacion, RFC}\}$

1. **Probando $X = \{\text{ID\_Empleado}\}$:**
   * Inicialización: $\{\text{ID\_Empleado}\}^+ = \{\text{ID\_Empleado}\}$
   * Aplicando $DF_1$: $\{\text{ID\_Empleado}\}^+ = \{\text{ID\_Empleado, Nombre, Telefono, FechaContratacion, RFC}\} = R$
   * **Conclusión:** $\{\text{ID\_Empleado}\}$ es **clave candidata**.

2. **Probando $X = \{\text{RFC}\}$:**
   * Inicialización: $\{\text{RFC}\}^+ = \{\text{RFC}\}$
   * Aplicando $DF_2$: $\{\text{RFC}\}^+ = \{\text{RFC, ID\_Empleado, Nombre, Telefono, FechaContratacion}\} = R$
   * **Conclusión:** $\{\text{RFC}\}$ es **clave candidata**.

#### Tabla DETALLE_PEDIDO
Esquema: $R = \{\text{ID\_Pedido, ID\_Platillo, Cantidad, PrecioUnitario, Subtotal}\}$

1. **Probando subconjuntos propios:**
   * $\{\text{ID\_Pedido}\}^+ = \{\text{ID\_Pedido}\} \neq R$
   * $\{\text{ID\_Platillo}\}^+ = \{\text{ID\_Platillo}\} \neq R$
2. **Probando $X = \{\text{ID\_Pedido, ID\_Platillo}\}$:**
   * Inicialización: $\{\text{ID\_Pedido, ID\_Platillo}\}^+ = \{\text{ID\_Pedido, ID\_Platillo}\}$
   * Aplicando $DF_9$: $\{\text{ID\_Pedido, ID\_Platillo, Cantidad, PrecioUnitario, Subtotal}\} = R$
   * **Conclusión:** $\{\text{ID\_Pedido, ID\_Platillo}\}$ es la **única clave candidata**.

---

### 3. Reducción de $F$ a un conjunto mínimo ($F_{\min}$)

#### Paso 1: Lados derechos simples
Se descomponen todas las dependencias con múltiples atributos en el lado derecho:
* $\text{ID\_Empleado} \rightarrow \text{Nombre}$, $\text{ID\_Empleado} \rightarrow \text{Telefono}$, $\text{ID\_Empleado} \rightarrow \text{FechaContratacion}$, $\text{ID\_Empleado} \rightarrow \text{RFC}$
* $\text{RFC} \rightarrow \text{ID\_Empleado}$, $\text{RFC} \rightarrow \text{Nombre}$, $\text{RFC} \rightarrow \text{Telefono}$, $\text{RFC} \rightarrow \text{FechaContratacion}$
* $\{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{Cantidad}$, $\{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{PrecioUnitario}$, $\{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{Subtotal}$
* $\{\text{Cantidad, PrecioUnitario}\} \rightarrow \text{Subtotal}$

#### Paso 2: Eliminación de atributos extraños en lados izquierdos
Evaluamos los determinantes compuestos:
* En $\{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{Cantidad}$:
  * $\{\text{ID\_Pedido}\}^+ = \{\text{ID\_Pedido}\}$ (no contiene a `Cantidad`).
  * $\{\text{ID\_Platillo}\}^+ = \{\text{ID\_Platillo}\}$ (no contiene a `Cantidad`).
  * Ningún atributo es extraño.
* En $\{\text{Cantidad, PrecioUnitario}\} \rightarrow \text{Subtotal}$:
  * $\{\text{Cantidad}\}^+ = \{\text{Cantidad}\}$ y $\{\text{PrecioUnitario}\}^+ = \{\text{PrecioUnitario}\}$.
  * Ningún atributo es extraño.
* En $\{\text{ID\_Empleado, ID\_Platillo}\} \rightarrow \text{FechaAsignacion}$:
  * $\{\text{ID\_Empleado}\}^+$ y $\{\text{ID\_Platillo}\}^+$ no determinan `FechaAsignacion` por separado.
  * Ningún atributo es extraño.

#### Paso 3: Eliminación de dependencias redundantes
1. **En `EMPLEADO`:** Probamos eliminar $\text{RFC} \rightarrow \text{Nombre}$ del conjunto:
   * Calculamos $\{\text{RFC}\}^+$ usando las dependencias restantes:
     $$\{\text{RFC}\}^+ = \{\text{RFC}\} \xrightarrow{\text{RFC} \rightarrow \text{ID\_Empleado}} \{\text{RFC, ID\_Empleado}\} \xrightarrow{\text{ID\_Empleado} \rightarrow \text{Nombre}} \{\text{RFC, ID\_Empleado, Nombre}\}$$
   * Como `Nombre` sigue derivándose de `RFC`, la dependencia $\text{RFC} \rightarrow \text{Nombre}$ es **redundante**. Por el mismo cierre, también se eliminan $\text{RFC} \rightarrow \text{Telefono}$ y $\text{RFC} \rightarrow \text{FechaContratacion}$.

2. **En `DETALLE_PEDIDO`:** Probamos eliminar $\{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{Subtotal}$:
   * Calculamos $\{\text{ID\_Pedido, ID\_Platillo}\}^+$ con las dependencias restantes:
     $$\{\text{ID\_Pedido, ID\_Platillo}\}^+ \xrightarrow{DF_9} \{\text{ID\_Pedido, ID\_Platillo, Cantidad, PrecioUnitario}\} \xrightarrow{DF_{10}} \{\dots, \text{Subtotal}\}$$
   * Como `Subtotal` se alcanza transitivamente mediante `Cantidad` y `PrecioUnitario`, la dependencia $\{\text{ID\_Pedido, ID\_Platillo}\} \rightarrow \text{Subtotal}$ es **redundante** y se elimina.
