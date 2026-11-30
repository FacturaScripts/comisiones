# Extensiones sobre agentes, tablero y documentos de venta

## Documentos de venta

- `Extension/Model/Base/SalesDocument`: `clear()` pone `editcomision=false` y `totalcomision=0`; `test()` pone el
  total a 0 si no hay agente; `onChange('codagente')` rechaza el cambio de agente si el documento tiene
  `idliquidacion` (`2cbac08`, `06a265f` añadió la comprobación de que la columna exista).
- `Extension/Model/Base/SalesDocumentLine`: propiedad `porcomision` y su valor 0 en `clear()`.
- `Mod/SalesHeaderHTMLMod`: campo `editcomision` (sí/no) en el modal de cabecera; solo editable si el documento es
  editable (`924bf39`). Activarlo hace que el cálculo no pise los `%` de línea.
- `Mod/SalesLineHTMLMod`: campo `porcomision` en el modal de línea, deshabilitado salvo que `editcomision` esté
  activo; el valor se lee de `porcomision_<id>` y `map()` lo devuelve al formulario (`f748272` mostró el `%` en el modal de líneas).
- `Mod/SalesFooterHTMLMod`: muestra `totalcomision` (solo lectura) en el pie o en el modal según el ajuste
  `comissionposition` (`43ef50d` lo movió al pie; `fb41249` añade enlace a la liquidación con el icono de
  «liquidado» cuando el documento ya está en una).
- `Extension/XMLView/{Edit,List}{Presupuesto,Pedido,Albaran,Factura}Cliente.xml` añaden el total (y
  `idliquidacion` en el listado de facturas, enlazado a la liquidación).

## Ficha y listado de agentes

- `EditAgente`: pestañas «comisiones» (`ListComision`), «liquidaciones» (`ListLiquidacionComision`) y «penalizar»
  (`EditComisionPenalizacion`, edición en línea), filtradas por el agente. Si el agente no tiene proveedor y el usuario
  puede editar proveedores, botón `convert-into-supplier` (`11d65f9`, `createSupplierAction` redirige al proveedor del
  contacto del agente).
- `ListAgente`: pestañas de liquidaciones (con el botón de generación masiva), comisiones y penalizaciones, con filtros
  y orden ([05](05-liquidaciones.md)).
- `Controller\EditComision` y `EditComisionPenalizacion` son controladores de edición simples (menú admin) con la
  columna de empresa oculta si solo hay una. `Model\*::url()` devuelve a `ListAgente?activetab=List`.

## Tablero

`Extension/Controller/Dashboard.php` (`fd60584`, tarea 3274) expone `getComisiones()` (total de `totalcomision` de
`facturascli` del agente del usuario para el mes actual y los 3 anteriores, sumando por fecha de factura, sin mirar si
están liquidadas) y `getLiquidaciones()` (últimas 5 del agente). `Extension/View/Dashboard_sectionsBefore.html.twig`
las pinta antes de las secciones, solo si hay datos. Sin agente vinculado al usuario devuelven vacío.

## Informe `MisComisiones`

`Controller/MisComisiones.php` (`0c9e814`, roadmap 5252; menú «informes», título `commissions`): facturas de cliente
del agente con `totalcomision <> 0` y sin liquidación, con su total pendiente, y las últimas 20 liquidaciones con su
factura de proveedor y sus facturas de cliente (una sola consulta para todas). Qué agente se ve (`resolveAgent`,
`5d31785`): ya no depende de ser administrador, solo del permiso:

| Permiso de la página | Agente del usuario | Resultado |
|---|---|---|
| Solo sus registros | sí | Su agente, sin selector |
| Solo sus registros | no | Aviso `user-without-linked-agent` |
| Normal | sí | Su agente por defecto, con selector de todos |
| Normal | no | Selector vacío y aviso `select-agent-to-view-commissions` |

## Aleatorizador de datos de prueba

Si existe el controlador `Randomizer` (plugin `Randomizer`), `Extension/Controller/Randomizer` añade el botón
`generated-commissions` en el grupo «ventas» (`af6efb8`, roadmap 4675, "tal y como lo hace el plugin Proyectos").
`Lib/Random/Comisiones::create($number = 50)` crea reglas con agente, cliente, familia, empresa y producto aleatorios
(los `static::codagente()` etc. vienen de `NewItems`), `%` entre 1 y 30 y prioridad entre 1 y 10 solo en ~10 % de los
casos (`optional(0.1)`, el resto `null`).
