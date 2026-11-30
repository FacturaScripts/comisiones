# Comisiones: contexto del equipo

Esta carpeta guarda **por qué el código es como es**: las decisiones que no se ven leyendo una sola clase, para que
todo el equipo y los agentes trabajen con el mismo contexto. Lee este índice y abre solo el tema o la decisión que
necesites.

Se puede dividir en tantos archivos y subcarpetas como haga falta; este índice dice qué hay en cada uno y se actualiza
en el mismo trabajo que cambia el código.

## Temas

- [`01-arquitectura.md`](01-arquitectura.md): piezas del plugin, inicio, autoría y relación con DobleAgente.
- [`02-modelo-de-datos.md`](02-modelo-de-datos.md): tablas propias, columnas añadidas a documentos de venta, modelo de unión y ajuste.
- [`03-calculo-de-la-comision.md`](03-calculo-de-la-comision.md): `CalculatorMod`, fases, qué regla gana y cuándo se recalcula.
- [`04-penalizaciones.md`](04-penalizaciones.md): resta por descuento, tramos y orden de selección.
- [`05-liquidaciones.md`](05-liquidaciones.md): liquidaciones manuales y masivas, factura de proveedor y bloqueos.
- [`06-extensiones-y-vistas.md`](06-extensiones-y-vistas.md): documentos de venta, ficha de agente, tablero, informe `MisComisiones` y aleatorizador.
- [`07-puntos-delicados.md`](07-puntos-delicados.md): fallos, textos sin traducir, riesgos y cobertura de pruebas.
- [`08-evolucion.md`](08-evolucion.md): etapas del plugin según el historial.

## Decisiones

- [`0001-calculo-con-calculatormod.md`](Decisiones/0001-calculo-con-calculatormod.md): el cálculo vive en un Mod del `Calculator`.
- [`0002-porcentaje-guardado-en-la-linea.md`](Decisiones/0002-porcentaje-guardado-en-la-linea.md): `%` por línea y total en la cabecera.
- [`0003-liquidacion-facturada-congela-la-comision.md`](Decisiones/0003-liquidacion-facturada-congela-la-comision.md): una liquidación con factura no se recalcula.
- [`0004-comision-editable-a-mano.md`](Decisiones/0004-comision-editable-a-mano.md): campo `editcomision`.
- [`0005-primera-regla-por-prioridad.md`](Decisiones/0005-primera-regla-por-prioridad.md): gana una regla, sin acumular.
- [`0006-factura-de-proveedor-al-agente.md`](Decisiones/0006-factura-de-proveedor-al-agente.md): cómo se paga la liquidación.
- [`0007-informe-mis-comisiones-por-permiso.md`](Decisiones/0007-informe-mis-comisiones-por-permiso.md): quién ve qué agente.
- [`0008-posicion-del-total-configurable.md`](Decisiones/0008-posicion-del-total-configurable.md): total en pie o en modal.
