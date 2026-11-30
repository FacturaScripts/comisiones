# 0003. Una liquidación facturada congela la comisión de sus documentos

- Fecha: 2022-04 (primera versión con `idliquidacion`), refinada después
- Commits: `247228b`, `2cbac08`, `48d34ce`
- Estado: vigente

## Contexto

Si se recalculara una comisión ya pagada al agente, el total liquidado dejaría de coincidir con la factura al agente.

## Decisión

`CalculatorMod::isInvoiced` (la liquidación del documento tiene `idfactura`) hace que no se calculen ni líneas ni
total. Aparte, un documento con `idliquidacion` no puede cambiar de agente (`2cbac08`). Los campos `editcomision`,
`idliquidacion` y `totalcomision` se desbloquean en `TransformerDocument` (`48d34ce`).

## Consecuencias

- Mientras no haya factura, la liquidación se puede recalcular con el botón «calcular».
- Si se borra la factura de proveedor, la comisión vuelve a ser recalculable.
- El motivo de `48d34ce` no consta en el commit; ver [05](../05-liquidaciones.md).
