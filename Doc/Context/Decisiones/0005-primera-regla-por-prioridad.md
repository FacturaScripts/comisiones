# 0005. Gana la primera regla por prioridad, sin acumular

- Fecha: 2022 (modelo original); probado en 2025-11-28
- Commits: `d223ec7`, `3e16624`
- Estado: vigente

## Contexto

Una línea puede encajar con varias reglas (general, de familia, de producto, de cliente...).

## Decisión

Las reglas se ordenan por `prioridad` descendente y se devuelve la primera válida para la línea. No hay
especificidad automática: la prioridad la fija el usuario. Un `%` 0 sirve para excluir (`b90adef`).

## Consecuencias

- Una regla específica debe tener más prioridad que la general.
- A igualdad de prioridad el resultado no está definido.
- `ComisionTest::testOrderWithMultipleCommissions` lo fija.
