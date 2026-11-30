Una penalización reduce la [comisión](comisiones-de-agentes-por-venta.md) de un agente cuando hace un descuento al cliente. Así, a mayor descuento, menor comisión, y los comerciales tienen un motivo para no regalar margen. Las penalizaciones se gestionan en el **menú Administrador** → **Agentes** → pestaña **Penalizar**.

## ❓ Cómo funciona

La penalización se calcula **con el descuento de cada línea** del documento de venta y se **resta** en puntos al porcentaje de comisión de esa línea. Por ejemplo, con una comisión del 20 % y una penalización de 15 puntos, la línea queda con el 5 %. Si la penalización es mayor que la comisión, la comisión queda en 0 %, nunca en negativo.

Solo se aplica si la línea tiene descuento y la regla de comisión es mayor que 0.

## 📋 Ver las penalizaciones

Abre **menú Administrador** → **Agentes** y entra en la pestaña **Penalizar** (1). Con **Nuevo** (2) creas una penalización.

![Listado de penalizaciones con la pestaña y el botón Nuevo marcados](../Assets/penalizaciones-por-descuento/01-listado-de-penalizaciones.png)

## ➕ Añadir una penalización

![Formulario de nueva penalización con el agente, el descuento desde, el descuento hasta y la penalización marcados](../Assets/penalizaciones-por-descuento/02-nueva-penalizacion.png)

- **Empresa**: la empresa a la que se aplica. Solo aparece si tienes más de una. Vacía, vale para todas.
- **Agente** (1): el agente penalizado. Si lo dejas vacío, vale para todos.
- **Para descuentos desde** (2): el descuento a partir del cual se aplica, mínimo 0,01.
- **Hasta descuento** (3): el descuento hasta el que se aplica, máximo 100.
- **Penalización** (4): los puntos que se restan al porcentaje de comisión.

Los dos límites **se incluyen** en el tramo. El programa no comprueba que el límite inferior sea menor que el superior: revísalo tú.

## 📌 Ejemplo

Se configuran estos tramos para un agente:

| Descuento desde | Hasta | Penalización |
|---|---|---|
| 1 % | 10 % | 5 puntos |
| 10,01 % | 20 % | 10 puntos |
| 20,01 % | 100 % | 100 puntos |

Con una regla de comisión del 7 %, una línea con un 8 % de descuento queda con el 2 %: 7 menos 5 puntos. Una línea con un 15 % de descuento queda en 0 %. En la ventana de la línea del documento se ve el resultado en **% Comisión** (1).

![Ventana de una línea con el porcentaje de comisión ya penalizado marcado](../Assets/penalizaciones-por-descuento/03-comision-penalizada.png)

## ⚠️ Qué penalización se elige

Si varios tramos encajan con un mismo descuento, el programa aplica **uno solo**, con este orden de preferencia:

1. Los de una empresa concreta antes que los de todas las empresas.
2. Los de un agente concreto antes que los de todos los agentes.
3. El de descuento inicial más bajo.

Evita los tramos solapados para que el resultado no te sorprenda. Un descuento menor que el inicio del primer tramo no penaliza.

## Ver también

- [Gestión de comisiones de agentes](comisiones-de-agentes-por-venta.md)
- [Liquidación de comisiones](liquidacion-de-comisiones.md)
