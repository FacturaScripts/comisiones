# Liquidaciones y factura de comisión

Una liquidación (`LiquidacionComision`) agrupa facturas de cliente de un agente, suma su `totalcomision` y puede
generar una **factura de proveedor** al agente para pagarle.

## Crear liquidaciones

- **Una a una**: `EditLiquidacionComision` (menú admin). Datos: empresa, serie, agente, fecha y observaciones. La
  pestaña de facturas (`ListLiquidacionComisionFactura`) tiene un modal `insertinvoices` con filtros: fechas, cliente,
  estado (`ALL`/`CHARGED`: solo pagadas) y forma de pago (`ALL`/`DOMICILED`/`WITHOUT`) (`getInvoicesWhere`, `EditLiquidacionComision.php:218`). `LiquidacionComisionFactura::addInvoiceToSettle` solo toma facturas con
  `idliquidacion IS NULL` y las marca dentro de una transacción.
- **Masiva**: botón «generar» (`gen-settlements`, modal) en `ListAgente`. Recorre todos los agentes y, por cada uno
  con facturas sin liquidar de esa empresa y serie (y fechas opcionales), crea una liquidación (`ListAgente.php:112` y `:148`). Antes de asignar cada factura la recalcula con
  `Calculator::calculate($invoice, $lines, false)` y luego recalcula el total de la liquidación.

## Total

`calculateTotalCommission($code)` (`Model/LiquidacionComision.php:110`) hace un `UPDATE` con
`SUM(facturascli.totalcomision)` de las facturas de esa liquidación (0 si no hay). Se llama tras insertar, borrar
facturas y recalcular. Botón «calcular» (`calculatecommission`): recalcula las facturas seleccionadas con
`Calculator::calculate(..., true)`; si falla una, avisa con `error-calculate-commission` y sigue (`a1a148a`).

## Factura al agente

`generateInvoice()` (`Model/LiquidacionComision.php:128`):

1. Si ya hay `idfactura`, devuelve `true` sin hacer nada.
2. El agente debe tener un contacto con proveedor (`$contact->codproveedor`, línea 136); si no, avisa
   `agent-dont-have-associated-supplier`.
3. Crea una `FacturaProveedor` con la serie y fecha de la liquidación y el almacén de la primera empresa que
   coincida; añade **una línea** de cantidad 1 y `pvpunitario = total`, con el producto del agente si existe
   (`getProducto()`) y, si no, línea libre; la descripción es `commission-settlement`.
4. Calcula la factura; si falla, la borra. Guarda `idfactura` y redirige a la factura (`860f661`, `d04285e`).

`6647cf6` (2023-10-03) quitó la condición `total > 0` del botón: se permiten liquidaciones **negativas** (por
ejemplo abonos) (motivo deducido del título del commit). `11d65f9` añadió en la ficha del agente el botón «convertir
en proveedor» ([06](06-extensiones-y-vistas.md)).

## Qué bloquea la liquidación

- **Con factura generada** (`idfactura` no vacío): `CalculatorMod::isInvoiced` impide recalcular líneas y total de
  sus documentos, y la edición de la liquidación desactiva «nueva», «borrar», serie, agente y empresa
  (`setViewStatus`, `EditLiquidacionComision.php:332`). La comisión queda congelada.
- **Con liquidación, facturada o no**: el documento no puede cambiar de agente (`Extension\Model\Base\SalesDocument`,
  `cant-change-agent-in-settlement`, `2cbac08`).
- Hasta que se factura, el `Calculator` sigue recalculando los documentos de la liquidación; por eso el total puede
  cambiar y hay que pulsar «calcular».
- `TransformerDocument::addUnlockedField` para `editcomision`, `idliquidacion` y `totalcomision` (`Init.php:52-54`,
  `48d34ce`) permite escribir esos campos aunque la factura esté bloqueada. El motivo del commit solo dice "para
  evitar errores"; se deduce que son los campos que el plugin escribe en documentos ya no editables.

## Relaciones

`liquidacionescomisiones.idfactura` apunta a `facturasprov`; si se borra esa factura queda a `NULL` y la liquidación
vuelve a poder regenerarla. Borrar un agente con liquidaciones está bloqueado (`RESTRICT`).
