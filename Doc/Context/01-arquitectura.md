# Arquitectura

Plugin `Comisiones` (versión 2.5, `min_version = 2026`): añade comisiones y liquidaciones a los agentes de ventas. No
tiene dependencias declaradas en `facturascripts.ini` (la dependencia `BetaForms` se quitó en `a22035a`). Nació el
2022-03-10 al mover el código de comisiones del core al plugin (`d223ec7`).

## Piezas

| Pieza | Dónde | Para qué |
|---|---|---|
| Cálculo | `Mod/CalculatorMod.php` | Se registra con `Calculator::addMod`; pone el `%` de cada línea y el total del documento |
| Formularios de venta | `Mod/SalesHeaderHTMLMod.php`, `SalesFooterHTMLMod.php`, `SalesLineHTMLMod.php` | Campos `editcomision`, `totalcomision` y `porcomision` en el modal de cabecera, pie y línea |
| Modelos | `Model/Comision`, `ComisionPenalizacion`, `LiquidacionComision`, `Model/Join/LiquidacionComisionFactura` | Reglas, penalizaciones, liquidaciones y la lista de facturas de una liquidación |
| Controladores | `Controller/EditComision`, `EditComisionPenalizacion`, `EditLiquidacionComision`, `MisComisiones` | Edición y el informe del agente |
| Extensiones de controlador | `Extension/Controller/EditAgente`, `ListAgente`, `Dashboard`, `Randomizer` | Pestañas del agente, generación masiva de liquidaciones, tablero y datos de prueba |
| Extensiones de modelo | `Extension/Model/Base/SalesDocument`, `SalesDocumentLine` | Valores iniciales y bloqueo del cambio de agente |
| Extensión de tablas y vistas | `Extension/Table/*.xml`, `Extension/XMLView/*.xml`, `Extension/View/Dashboard_sectionsBefore.html.twig` | Columnas nuevas en documentos de venta y sus listados/ediciones |
| Datos de prueba | `Lib/Random/Comisiones.php` | Generador del plugin `Randomizer` |
| Pruebas | `Test/main/ComisionTest.php`, `ModTest.php` | Ver [07](07-puntos-delicados.md) |

## Inicio (`Init.php`)

- `init()` carga las extensiones (`Dashboard`, `EditAgente`, `ListAgente`, `SalesDocument`, `SalesDocumentLine`),
  registra el `CalculatorMod` y los tres `Mod` de formulario, y desbloquea tres campos en `TransformerDocument`:
  `editcomision`, `idliquidacion` y `totalcomision` (`Init.php:52-54`; los añadió `48d34ce` "para evitar errores",
  ver [05](05-liquidaciones.md)). La extensión `Randomizer` solo se carga si existe el controlador `Randomizer`.
- `update()` instancia `Cliente` y `LiquidacionComision` (para que existan las tablas de las que dependen las
  extensiones de tabla) y toca el ajuste `comissionposition`.

## Autoría

Código original de Jose Antonio Cuello Principal (`Yopli2k`) y Daniel Fernández Giménez; Carlos García Gómez
(copyright de la mayoría de archivos). Esteban Sánchez añadió el generador de datos de prueba y el informe
`MisComisiones`.

## Convivencia con DobleAgente

El plugin `DobleAgente` (si está instalado) tiene su propio `CalculatorMod`, sus propias extensiones de tabla con las
mismas columnas y controladores `EditLiquidacionComision` y `ListAgente`. El commit `c2aafd1` cambió los parámetros
de `loadCommissions`/`loadPenalties` (empresa, agente, cliente en vez del documento) "para dar compatibilidad con el
plugin DobleAgente". Qué hace exactamente DobleAgente no se ha leído aquí.
