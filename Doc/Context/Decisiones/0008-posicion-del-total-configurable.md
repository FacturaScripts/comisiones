# 0008. El total de la comisión se muestra en el pie o en el modal según un ajuste

- Fecha: 2022-04-21 (pie), 2024-03-23 (`d434bbb`), 2025-11-28 (ajuste)
- Commits: `43ef50d`, `d434bbb`, `6f3d96f`
- Estado: vigente

## Decisión

`comissionposition` (`modal` por defecto, `footer`) en los ajustes por defecto; `SalesFooterHTMLMod` devuelve
`totalcomision` en `newFields` o en `newModalFields` según el valor. `6f3d96f` añade `SettingsDefault.xml`; los
commits anteriores solo indican que se movió el campo al pie. El motivo concreto no consta.

## Consecuencias

- La clave tiene una errata ("comission") que hay que conservar mientras haya instalaciones con ella.
