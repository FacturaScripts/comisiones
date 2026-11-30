# 0004. La comisión se puede editar a mano por documento

- Fecha: 2025-12-18
- Commits: `924bf39`
- Estado: vigente

## Contexto

El cálculo automático no cubre excepciones puntuales (el commit solo dice "add edit commission").

## Decisión

Campo `editcomision` en los documentos de venta, visible en el modal de cabecera. Si está activo, `calculateLine` no
toca los `%` y el campo `porcomision` de la línea se habilita; `calculate` sigue sumando.

## Consecuencias

- El usuario asume el `%` de esas líneas.
- `clear()` tiene un `||` sospechoso con este campo (ver [07](../07-puntos-delicados.md)).
