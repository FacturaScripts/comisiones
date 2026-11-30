# 0006. La liquidación se paga con una factura de proveedor

- Fecha: 2022-04 (primera versión); botón de proveedor 2025-12-10
- Commits: `d223ec7`, `860f661`, `6647cf6`, `11d65f9`
- Estado: vigente

## Decisión

`LiquidacionComision::generateInvoice` crea una `FacturaProveedor` con una sola línea por el total, usando el
proveedor del contacto del agente. Si el agente no tiene proveedor se avisa, y desde `11d65f9` la ficha del agente
tiene un botón para convertirlo en proveedor. `6647cf6` permite totales negativos. La clave foránea de
`idfactura` apunta a `facturasprov`.

## Consecuencias

- El agente necesita contacto y proveedor.
- La factura generada congela la liquidación ([0003](0003-liquidacion-facturada-congela-la-comision.md)).
