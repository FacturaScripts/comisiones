# 0002. El porcentaje se guarda en cada línea y el total en la cabecera

- Fecha: 2022-04-20
- Commits: `247228b`
- Estado: vigente

## Contexto

La versión inicial calculaba la comisión dentro de `calculate` recorriendo las líneas (`recalculateLine`).

## Decisión

`calculateLine` fija `porcomision` en cada línea y `calculate` solo suma `porcomision * pvptotal / 100`. Título del
commit: "respete las excepciones".

## Consecuencias

- El `%` puede editarse a mano por línea sin que el cálculo lo pise (ver [0004](0004-comision-editable-a-mano.md)).
- El cálculo respeta los suplidos (`%` 0).
- Un cambio de reglas no afecta a lo ya guardado hasta recalcular.
