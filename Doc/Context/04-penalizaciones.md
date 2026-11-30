# Penalizaciones por descuento

Si una línea lleva descuento, a la comisión se le resta una penalización según el tramo de descuento.

## Cuándo se aplica

En `getCommission` (`CalculatorMod.php:145-154`): si el `%` de la regla es 0 **o** la línea no tiene descuento
(`dtopor == 0`), se devuelve el `%` sin más. Si no, `resultado = porcentaje - getPenalty(dtopor)` y el resultado
nunca baja de 0. La penalización se resta en puntos porcentuales al `%` de comisión, no es un tanto sobre la
comisión (así lo describe la ayuda `penalty-help-info`).

## Qué penalización se elige

`loadPenalties` (línea 229) solo carga penalizaciones si ya se cargaron reglas. Trae las de la empresa del
documento **o sin empresa**, y las del agente **o sin agente**, ordenadas por (líneas 246-250):

1. empresa concreta antes que sin empresa (`COALESCE(idempresa, 9999999) ASC`),
2. agente concreto antes que sin agente (`COALESCE(codagente, 'zzzzzz') ASC`),
3. `dto_desde` ascendente.

`getPenalty` (línea 160) devuelve la **primera** cuyo tramo contenga el descuento (`desde <= dto <= hasta`, ambos
incluidos). Si ninguna, 0. Un descuento menor que `dto_desde` (por defecto 1) no penaliza.

## Historial

`65affec` (2022-04-22) arregló el criterio de tramo: antes solo comprobaba `dto_desde` y no `dto_hasta`. No hay
pruebas automáticas de penalizaciones.

## Dónde se gestionan

Pestaña «Penalizar» del agente (`EditAgente`, lista editable en línea) y lista global en `ListAgente`. El bloque
`View/Block/PenaltyInfo.html.twig` muestra la ayuda en la edición. `EditComisionPenalizacion.xml` limita los campos:
descuentos de 0,01 a 100 y penalización de 0,01 a 999,99 (este máximo, desde `f6b12dd`). El modelo no valida que
`dto_desde` sea menor que `dto_hasta`.
