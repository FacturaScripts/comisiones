Una liquidación agrupa las facturas de venta de un agente para pagarle su comisión. Se puede generar de golpe para todos los agentes o crear a mano para uno, y cuando el agente es un proveedor externo se cierra con una factura de proveedor. Las reglas de cálculo están en [Gestión de comisiones de agentes](comisiones-de-agentes-por-venta.md).

## 📋 Ver las liquidaciones

Abre el **menú Administrador** → **Agentes** y entra en la pestaña **Liquidaciones**. Con **Nuevo** (1) creas una liquidación de un agente y con **Generar** (2) las creas todas a la vez. Las liquidaciones sin factura se muestran resaltadas.

![Listado de liquidaciones con los botones Nuevo y Generar marcados](../Assets/liquidacion-de-comisiones/01-listado-de-liquidaciones.png)

## 🧾 Generar las liquidaciones pendientes

Pulsa **Generar**. En la ventana elige la **Empresa** (3), la **Serie** (4) y, si quieres, una fecha **Desde** (1) y otra **Hasta** (2).

![Ventana Generar liquidaciones con las fechas, la empresa y la serie marcadas](../Assets/liquidacion-de-comisiones/02-generar-liquidaciones.png)

Se crea una liquidación por cada agente que tenga facturas con comisión, de esa empresa y esa serie, todavía sin liquidar. Al terminar, el programa indica cuántas ha creado.

![Listado con las liquidaciones nuevas](../Assets/liquidacion-de-comisiones/03-liquidaciones-generadas.png)

## ➕ Crear una liquidación a mano

Pulsa **Nuevo**, elige el agente y pulsa **Guardar**. Después añade las facturas con el botón **+**.

## 📂 La ficha de la liquidación

Al abrir una liquidación ves arriba la empresa, la serie, el agente, la fecha, la factura generada y el importe, y debajo las facturas que incluye con su comisión.

![Ficha de la liquidación con el botón Crear factura, el botón de añadir y el botón Calcular marcados](../Assets/liquidacion-de-comisiones/04-ficha-de-la-liquidacion.png)

### ➕ Añadir facturas

Pulsa el botón **+** (2). En la ventana elige un periodo, si quieres solo las facturas **pagadas** o todas, si la forma de pago es **domiciliada** o no, y el cliente. Se añaden todas las facturas del agente que cumplan esas condiciones.

![Ventana Añadir facturas con el periodo, el estado, el domiciliado y el cliente](../Assets/liquidacion-de-comisiones/05-anadir-facturas.png)

Así puedes liquidar las del mes, las del trimestre o las del año entero. El importe de la liquidación es la suma de las comisiones de sus facturas.

### 🔄 Recalcular las comisiones

Si cambias las comisiones o las penalizaciones, marca las facturas de la liquidación y pulsa **Calcular** (3). El programa pide confirmación; al pulsar **Confirmar** (1) recalcula la comisión de las facturas marcadas.

![Ventana de confirmación del cálculo con el botón Confirmar marcado](../Assets/liquidacion-de-comisiones/06-recalcular-comisiones.png)

## 🧾 Crear la factura de proveedor

Si el agente es un proveedor externo, puedes generar la factura de la liquidación. Antes hay que convertir al agente en proveedor o vincularlo con uno existente. Abre el agente (menú Administrador → Agentes) y pulsa **Convertir en proveedor** (1).

![Ficha del agente con el botón Convertir en proveedor marcado](../Assets/liquidacion-de-comisiones/07-convertir-en-proveedor.png)

El programa crea el proveedor a partir del contacto del agente y abre su ficha.

![Ficha del proveedor creado desde el agente](../Assets/liquidacion-de-comisiones/08-agente-convertido.png)

Después vuelve a la liquidación, pulsa **Crear factura** y confirma. La liquidación pasa a tener su **Factura generada** (1) y queda **cerrada**: ya no se pueden añadir ni quitar facturas, ni recalcular las comisiones, ni borrar la liquidación. Para editarla de nuevo hay que borrar antes la factura de proveedor.

![Liquidación cerrada con la factura de proveedor generada marcada](../Assets/liquidacion-de-comisiones/09-liquidacion-facturada.png)

## 📊 Informe de comisiones

En el **menú Informes** → **Comisiones**, cada agente consulta sus comisiones sin entrar en la administración. El informe muestra:

- Las **comisiones pendientes de liquidar**, con el total pendiente.
- Sus **últimas liquidaciones**, con la factura de proveedor generada y las facturas de cliente que incluye cada una.

![Informe de comisiones con el selector de agente marcado](../Assets/liquidacion-de-comisiones/10-informe-del-agente.png)

### 🔐 Qué ve cada usuario

El informe se adapta a los permisos del usuario:

- Si tiene un agente asignado, ve por defecto las comisiones de su agente.
- Si su permiso no está limitado a sus propios registros, puede elegir otro agente en el selector (1).
- Si su permiso tiene marcado **Mostrar solamente registros del usuario**, solo ve las de su agente.
- Si no tiene agente vinculado, se le avisa de que pida a un administrador que se lo asigne.

## Ver también

- [Gestión de comisiones de agentes](comisiones-de-agentes-por-venta.md)
- [Penalizaciones por descuento](penalizaciones-por-descuento.md)
