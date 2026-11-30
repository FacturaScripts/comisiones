# Puntos delicados y riesgos

Comprobados en el código actual. Son hallazgos, no están corregidos.

## Fallos y dudas del código

1. **`clear()` con `||` en lugar de `&&`** (`Mod/CalculatorMod.php:126`): `if ($doc->hasColumn('editcomision') ||
   $doc->editcomision)`. Si la columna existe (siempre, con el plugin activo) devuelve antes de poner a 0 los `%` de
   línea; `calculateLine` (línea 106) usa `&&`. Lo introdujo `924bf39`. Efecto deducido: tras `clear()` el total queda
   a 0 pero las líneas conservan su `porcomision`.
2. **`$model->editliquidacion` no existe** (`Mod/SalesLineHTMLMod.php:108`): se usa para deshabilitar el campo de
   línea de un documento liquidado, pero no se ha encontrado esa propiedad en el plugin ni en el core; la columna
   real es `idliquidacion`. Con una propiedad inexistente la comprobación nunca bloquea (deducción).
3. **Textos sin traducir**: `edit-commission` (`Mod/SalesHeaderHTMLMod.php:87`) y `generated-commissions`
   (`Extension/Controller/Randomizer.php:32`) no están en ningún `Translation/*.json` del plugin ni en el `es_ES` del
   core; se ven como clave.
4. **Mes desbordado en el tablero** (`Extension/Controller/Dashboard.php:50-51`): `date('Y-m-01', strtotime('-N
   month'))` el día 29, 30 o 31 salta al mes siguiente (p. ej. «-1 month» desde el 31 de marzo cae en el 3 de
   marzo) y repite meses. Deducido del comportamiento de `strtotime`, no ejecutado.
5. **`ListAgente::newSettlement` no comprueba errores** (`Extension/Controller/ListAgente.php:159` y `:162`): ignora
   el resultado de `Calculator::calculate` y de `$invoice->save()`; una factura que no se guarde no se avisa.
6. **Comparación redundante** (`Mod/SalesHeaderHTMLMod.php:36`): `($formData['editcomision'] === 'true') ?? false`;
   el `?? false` no hace nada.
7. **Campo con otro nombre que la clave** (`XMLView/EditComision.xml:26`): columna `idcomision` con
   `fieldname="id"`, aunque la clave primaria es `idcomision`. Está con `display="none"`.
8. **Sin validación de rangos** en `ComisionPenalizacion` (no hay `test()`): se puede guardar `dto_desde >
   dto_hasta`; solo limita el formulario.
9. **`INNER JOIN formaspago`** en el modelo de unión (`Model/Join/LiquidacionComisionFactura.php`, `getSQLFrom`): una
   factura sin forma de pago válida no aparecería en la pestaña de la liquidación (deducción).
10. **Orden a igualdad de prioridad** no definido (`CalculatorMod.php:222`): dos reglas con la misma prioridad que
    encajan dan un resultado que depende del orden que devuelva la base de datos.
11. La errata `comissionposition` está en la clave de configuración (`Init.php:69`, `Mod/SalesFooterHTMLMod.php`).
12. **Claves sin traducir vistas en pantalla** (comprobado en la instancia el 2026-11-30): `edit-commission` aparece tal cual
    como rótulo del selector de la ventana «Detalle» de una factura (`Mod/SalesHeaderHTMLMod.php:87`) y `until` aparece
    como rótulo en el cuadro de ayuda de «Penalizar» (`View/Block/PenaltyInfo.html.twig:30`). Ninguna de las dos existe en
    el `Translation/es_ES.json` del plugin ni en el del núcleo.
13. **«Calcular» y «Crear factura» piden confirmación** en una ventana: hasta que se pulsa «Confirmar» no se hace nada
    (útil saberlo al automatizar pruebas o capturas).
14. Con una liquidación facturada la ficha queda sin botones (ni «Eliminar», «Crear factura», «+» ni «Calcular»), y
    para volver a editarla hay que borrar antes la factura de proveedor (ver «Riesgos de diseño»).

## Riesgos de diseño

- La comisión se calcula y se **guarda** al calcular el documento: cambiar reglas o penalizaciones no actualiza lo
  ya guardado hasta que se recalcule (liquidación masiva, botón «calcular» o guardar el documento).
- Una liquidación sin factura sigue siendo recalculable; con factura queda congelada. Si se borra la factura de
  proveedor, `idfactura` pasa a `NULL` y vuelve a ser recalculable.
- Borrar agente, cliente, familia, producto o empresa borra en cascada sus reglas de comisión (`comisiones`).
- El plugin `DobleAgente` duplica columnas y lógica; modificar aquí el cálculo puede obligar a tocar allí.

## Pruebas

`Test/main/ComisionTest.php` cubre: borrado en cascada, pedido con comisión general, sin agente, albarán sin cliente
(`3873530`), agente concreto, varias prioridades, producto, familia y regla general. `ModTest.php` solo comprueba que
los `Mod` se instancian (`testCalculatorMod` no tiene aserciones, línea 35). **No hay pruebas** de penalizaciones, `editcomision`,
liquidaciones, factura de comisión, `MisComisiones` ni tablero. El flujo CI (`.github/workflows/tests.yml`) se lanza
solo cuando cambia código (`201d3b3`) y prueba varias versiones de PHP (8.0 se quitó en `3f2be56`, 8.5 se añadió en
`434e4fe`).
