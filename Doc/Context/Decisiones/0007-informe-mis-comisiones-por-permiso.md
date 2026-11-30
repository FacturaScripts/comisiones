# 0007. El informe `MisComisiones` depende del permiso, no del administrador

- Fecha: 2026-10-14
- Commits: `0c9e814`, `5d31785`
- Estado: vigente

## Contexto

La primera versión distinguía a los administradores. `5d31785` explica que así los usuarios sin permisos de
administrador podían elegir agente.

## Decisión

Solo importan dos cosas: si el usuario tiene agente y si su permiso de la página lleva «Mostrar solamente registros
del usuario» (`onlyOwnerData`). Los cuatro casos están en [06](../06-extensiones-y-vistas.md).

## Consecuencias

- Quien tenga permiso de ver y no esté limitado puede ver las comisiones de cualquier agente.
