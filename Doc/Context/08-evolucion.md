# Evolución

175 commits, 2022-03 a 2026-11. Autores: Cuello (51), Daniel Fernández (35+22), Carlos García (24+23), Yopli2k (8),
Esteban Sánchez (8), Pablo Ferrández Roca (4).

1. **Origen en el core (2022-03).** `d223ec7` traslada al plugin controladores, modelos, extensiones de tabla y la
   clase `CommissionTools`. Al día siguiente se quita `BetaForms` (`a22035a`). Penalizaciones por descuento:
   `0810948` y `b9309c3` (2022-03-29).
2. **Integración con el `Calculator` (2022-04).** `cec2d14` sustituye `CommissionTools` por `CalculatorMod`.
   `247228b` rehace el cálculo: el `%` se guarda por línea y el total suma líneas; se respeta la liquidación. Se añade
   el bloqueo del cambio de agente (`2cbac08`), el total en el pie (`43ef50d`), el `%` en el modal de línea
   (`f748272`), compatibilidad con DobleAgente (`c2aafd1`), arreglos de penalizaciones (`65affec`) y la redirección
   a la factura generada (`860f661`, `d04285e`).
3. **Mantenimiento y compatibilidad (2022-10 a 2025).** Adaptaciones al core (`e987577`, `a0f5081`, `6a06d24`,
   `0198f1d`, `d400212`, `740eee8`...), primer test (`dec624a`), liquidaciones negativas (`6647cf6`), comisiones
   mayores de 100 (`f6b12dd`), tests ampliados y migración a `hasColumn()` (`3e16624`, `fe90773`), CI (`6a3c389`).
4. **Funciones de finales de 2025.** Comisión 0 % para excluir productos (`b90adef`), convertir agente en proveedor
   (`11d65f9`), enlace a la liquidación desde el documento (`fb41249`), arreglos en la selección de facturas de la
   liquidación (`53b05e6`) y comisión editable a mano (`924bf39`, 2025-12-18).
5. **2026.** Aleatorizador (`af6efb8`), `min_version` 2026 y paso de `DataBaseWhere` a `Where` (`2fa5903`,
   `a5bd822`), documentación de propiedades y clases de los modelos (`fef7d47`, `b25f4f4`, `39b9de8`), documentos sin
   cliente (`3873530`), tablero (`fd60584`, v2.4), campos desbloqueados (`48d34ce`), informe `MisComisiones` (`0c9e814`,
   `5d31785`) y versión 2.5 (`10eba4f`). Release en GitHub (`0bff777`) y CI solo cuando cambia código (`201d3b3`).

## Partes abandonadas

- `Lib/CommissionTools.php` (borrado en `cec2d14`).
- La recalculación al cambiar de agente (quitada en `247228b`).
- La condición `total > 0` para generar la factura (quitada en `6647cf6`).
