# Modelo de datos

## Tablas propias (`Table/`)

- `comisiones` (`Model\Comision`): `idcomision` (serial), `idempresa` (obligatorio), `codagente`, `codcliente`,
  `codfamilia`, `idproducto` (los cuatro opcionales), `porcentaje`, `prioridad` (por defecto 0). Claves foráneas con
  `ON DELETE CASCADE` a agentes, clientes, empresas, familias y productos: borrar un agente (o cliente, familia o
  producto) borra sus reglas (lo prueba `ComisionTest::testCreateToAgent`).
- `comisionespenalizaciones` (`Model\ComisionPenalizacion`): `id`, `codagente` y `idempresa` (opcionales; la empresa
  pasa a `NULL` si se borra, `ON DELETE SET NULL`), `dto_desde`, `dto_hasta`, `penalizacion`. Valores por defecto del
  modelo: desde 1, hasta 100, penalización 100.
- `liquidacionescomisiones` (`Model\LiquidacionComision`): `idliquidacion`, `codagente` (`RESTRICT`: no se borra un
  agente con liquidaciones), `codserie` (`RESTRICT`), `idempresa`, `fecha`, `total`, `observaciones` e `idfactura`
  (clave foránea a **`facturasprov`**, `SET NULL`).

## Columnas añadidas a tablas del core (`Extension/Table/`)

- `facturascli`, `albaranescli`, `pedidoscli`, `presupuestoscli`: `editcomision` (boolean, por defecto false),
  `idliquidacion` (entero) y `totalcomision` (double, por defecto 0). Solo en `facturascli` se ha visto la clave
  foránea `ca_facturascli_liquidaciones` hacia `liquidacionescomisiones` con `SET NULL`; `editcomision` llegó con
  `924bf39`.
- `lineasfacturascli`, `lineasalbaranescli`, `lineaspedidoscli`, `lineaspresupuestoscli`: `porcomision` (double, 0).

La comisión se **guarda** en la línea (`porcomision`) y el total en la cabecera (`totalcomision`); no se recalcula al
consultar. Ver [03](03-calculo-de-la-comision.md).

## Modelo de unión

`Model\Join\LiquidacionComisionFactura` es un `JoinModel` sobre `facturascli INNER JOIN formaspago` con los campos de
la factura que necesita la pestaña de la liquidación. `delete()` no borra la factura: hace `UPDATE ... SET
idliquidacion = NULL`. Su `primaryColumnValue()` devuelve `idfactura`.

## Ajuste

`comissionposition` (grupo `default`): `modal` (por defecto) o `footer`; decide dónde se ve el total de comisión en el
documento (`Extension/XMLView/SettingsDefault.xml`, `Mod/SalesFooterHTMLMod.php`). El nombre de la clave lleva la
errata "comission".

## Traducciones

`Translation/*.json` se descargan del proyecto 191 de facturascripts.com con `Translation/updater.php`. El
`es_ES.json` del plugin solo contiene las claves propias; muchas claves usadas (`commissions`, `settlement`,
`commission-settlement`, `cant-change-agent-in-settlement`...) vienen del `es_ES` del core.
