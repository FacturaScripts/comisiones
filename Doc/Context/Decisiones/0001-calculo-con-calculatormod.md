# 0001. El cálculo vive en un `CalculatorMod`

- Fecha: 2022-04-04
- Commits: `cec2d14` (tarea #810), `247228b`
- Estado: vigente

## Contexto

Al mover el código del core al plugin (`d223ec7`) el cálculo estaba en `Lib/CommissionTools.php`, que se invocaba
desde las extensiones de modelo.

## Decisión

Sustituir `CommissionTools` por `Mod\CalculatorMod`, registrado con `Calculator::addMod`, de modo que la comisión se
calcula en las mismas pasadas que el resto de importes del documento (`cec2d14`). No se ha encontrado en el
historial una explicación más allá del título de la tarea.

## Consecuencias

- Cualquier flujo que llame al `Calculator` (guardar, recalcular, liquidar) recalcula la comisión.
- Hay que protegerse de documentos sin las columnas (`hasColumn`) y de documentos no de venta.
- Ver [03](../03-calculo-de-la-comision.md).
