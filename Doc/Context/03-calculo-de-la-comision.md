# Cálculo de la comisión

Todo ocurre dentro del `Calculator` del core mediante `Mod\CalculatorMod` (desde `cec2d14`, que sustituyó la clase
`CommissionTools` por un Mod). Los métodos devuelven `$this->done()` (cadena) desde `2fa5903`.

## Fases

1. **`apply`** (`CalculatorMod.php:64`): si el documento es de venta, carga las reglas (`loadCommissions(empresa,
   agente, cliente)`), las penalizaciones y la liquidación del documento (`idliquidacion`).
2. **`calculateLine`** (línea 98): pone `porcomision` de la línea. No lo hace si:
   - la línea no tiene la columna o la liquidación del documento ya tiene factura (`isInvoiced`), o
   - el documento tiene `editcomision` activado (el usuario escribe el `%` a mano), o
   - la línea es un suplido: entonces el `%` es 0.
3. **`calculate`** (línea 79): `totalcomision = redondeo(suma(porcomision * pvptotal / 100))` con los decimales del
   ajuste `decimals`. Usa el `pvptotal` de la línea (ya con descuento) y se salta los documentos con liquidación
   facturada.
4. **`clear`** (línea 116): pone `totalcomision` a 0 y, en teoría, los `%` de línea a 0 (ver el fallo en
   [07](07-puntos-delicados.md)).

`calculate` suma lo que haya en `porcomision`, venga del cálculo o de la edición manual.

## Qué regla gana

`loadCommissions` (línea 208) no carga nada si el documento no tiene agente. Trae las reglas de la empresa cuyo
agente es el del documento **o no tiene agente** (`Where::sub` con `orIsNull`), ordenadas por `prioridad`
**descendente** (línea 222), y descarta las del agente o cliente que no coinciden (`isValidCommissionForDoc`: un
campo vacío en la regla vale para todos).

`getCommission` (línea 136) recorre las reglas por ese orden y **devuelve la primera que sirve para la línea**:
`isValidCommissionForLine` exige que coincidan `codfamilia` (con la del producto) e `idproducto` si la regla los
trae. No se mezclan ni se suman reglas. Si ninguna encaja, el `%` es 0. Lo comprueba
`testOrderWithMultipleCommissions` (gana la de prioridad 10 con 15 %). A igualdad de prioridad el orden no está
definido por el código (solo se ordena por `prioridad`).

Un `%` de 0 en una regla sirve para **excluir** un producto o familia (`b90adef`, "Permitir comisiones al 0% para
excluir productos": solo cambió el `min` del campo en `EditComision.xml`, ahora `min="0"`). Para que gane, esa regla
debe tener más prioridad que la general. Desde `f6b12dd` el `%` puede ser mayor de 100 (máximo `999.99`).

## Cuándo se recalcula

- Al guardar o recalcular el documento, por el `Calculator`.
- Al generar liquidaciones masivas y al pulsar «calcular» en una liquidación ([05](05-liquidaciones.md)).
- **No** al cambiar el agente: la versión inicial recalculaba en `onChangeAgent`, pero `247228b` lo quitó (y
  `06a265f` arregló un error con presupuestos, pedidos y albaranes). Hoy el cambio de agente solo se bloquea si hay
  liquidación ([06](06-extensiones-y-vistas.md)).

Las penalizaciones por descuento se explican en [04](04-penalizaciones.md).
