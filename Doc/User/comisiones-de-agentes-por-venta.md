El plugin Comisiones permite pagar a los agentes un porcentaje de lo que venden. La comisión se define con reglas generales o específicas por agente, cliente, familia o producto, se calcula **línea a línea** en cada documento de venta y se cobra después con una [liquidación](liquidacion-de-comisiones.md). Las reglas pueden reducirse con [penalizaciones por descuento](penalizaciones-por-descuento.md).

## 📋 Ver las comisiones

Abre el **menú Administrador** (1) → **Agentes** (2) y entra en la pestaña **Comisiones** (1). Con **Nuevo** (2) creas una regla.

![Menú Administrador con la opción Agentes marcada](../Assets/comisiones-de-agentes-por-venta/01-menu-agentes.png)

![Listado de comisiones con la pestaña y el botón Nuevo marcados](../Assets/comisiones-de-agentes-por-venta/02-listado-de-comisiones.png)

El listado muestra, de cada regla, el agente, el cliente, la familia, el producto, el porcentaje y la prioridad. Está ordenado por prioridad, de mayor a menor.

## 🧾 Crear una comisión

El único dato obligatorio es el **porcentaje de comisión**. El resto limita a quién y a qué se aplica la regla. Pulsa **Guardar** al terminar.

![Formulario de nueva comisión con el agente, el porcentaje, la prioridad, el cliente y la familia marcados](../Assets/comisiones-de-agentes-por-venta/03-nueva-comision.png)

- **Agente** (1): si lo dejas vacío, la regla vale para todos los agentes.
- **Comisión** (2): el porcentaje de la venta que recibe el agente.
- **Prioridad** (3): decide qué regla se aplica cuando hay varias que encajan. Gana la de número más alto.
- **Empresa**: la empresa a la que pertenece la regla. Solo aparece si tienes más de una.
- **Cliente** (4), **Familia** (5) y **Producto**: condiciones opcionales. La regla solo se aplica a las ventas de ese cliente, de esa familia o de ese producto.

⚠️ Si borras un agente, un cliente, una familia, un producto o una empresa, se borran también sus reglas de comisión.

## 🧭 Qué regla se aplica

Para cada línea de un documento de venta, el programa mira las reglas que encajan con la empresa, el agente, el cliente, la familia y el producto de esa línea, y aplica la **primera según la prioridad**. Una línea de suplido no lleva comisión.

Por ejemplo, con estas reglas:

| Regla | Porcentaje | Prioridad |
|---|---|---|
| Producto «Lámpara de escritorio» | 6 % | 3 |
| Familia «Material de oficina» | 7 % | 2 |
| Agente «Laura» | 10 % | 1 |

Si Laura vende una lámpara, se aplica el 6 %, porque la regla del producto tiene la prioridad más alta. Si vende una silla de la misma familia, el 7 %. Si vende un producto sin familia, el 10 % de su regla de agente.

Para que una venta no genere comisión, crea una regla con porcentaje 0 y más prioridad que las demás.

## 🔎 Ver la comisión de una factura

La comisión se calcula al crear o modificar el documento, para los documentos de venta que tienen agente. Para verla, abre la factura:

- En cada línea, pulsa el botón **···** y mira **% Comisión** (1) en la ventana.

![Ventana de una línea con el porcentaje de comisión marcado](../Assets/comisiones-de-agentes-por-venta/04-comision-de-una-linea.png)

- Para ver el total, depende del ajuste **Posición del Total** (**menú Administrador** → **Panel de control** → pestaña **Por defecto**). Con **Mostrar en ventana auxiliar** (el valor por defecto), pulsa el botón **+** del pie de la factura: la ventana **Detalle Pie de página** muestra la **Comisión** (1) total del documento. Con **Mostrar en pie de documento**, la **Comisión** aparece directamente en el pie de la factura.

![Ventana del pie de página con el total de la comisión marcado](../Assets/comisiones-de-agentes-por-venta/05-total-de-la-comision.png)

### ✏️ Cambiar la comisión a mano

Mientras la factura se pueda editar, abre **Detalle** debajo del cliente. Al final de la ventana está el selector de **edit-commission** (1) (aparece con ese nombre, sin traducir). Con **sí**, el porcentaje de cada línea deja de calcularse solo y puedes escribirlo en la ventana de la línea.

![Ventana Detalle con el selector de edición de la comisión marcado](../Assets/comisiones-de-agentes-por-venta/06-editar-comision.png)

## 🔒 Liquidaciones y facturas bloqueadas

La comisión de una factura **no se vuelve a calcular** cuando su liquidación ya tiene factura de proveedor. Puedes asignar o quitar una factura bloqueada de una liquidación sin errores. Si cambias las reglas o las penalizaciones, las facturas ya guardadas no se actualizan hasta que se vuelvan a calcular: al guardar el documento o desde la liquidación.

## 📊 Consultar las comisiones

Cada agente puede consultar las suyas desde el **menú Informes** → **Comisiones**. Se explica en [Liquidar comisiones](liquidacion-de-comisiones.md).

## Ver también

- [Penalizaciones por descuento](penalizaciones-por-descuento.md)
- [Liquidación de comisiones](liquidacion-de-comisiones.md)
