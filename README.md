# Beta Deriva

Repositorio **exclusivo de la Beta Test de Derivaland**. No es el de la serie (ese es `derivaland-versiones`).

- **Modpack**: Beta Deriva 1.79.0 (el modpack Coralosis 1.79.0, con coralosis-2.14.0 y minimapa-1.6.0, con nombre propio para la beta).
- **Launcher**: Launcher Derivaland Beta 1.1.1 (enseña el modpack como "Beta Deriva BETATEST"). Lee `version.json` de este repo y descarga de aquí el modpack y sus actualizaciones.

El modpack va con Git LFS (`modpack/`) y el instalador del launcher en `launcher/`, igual que en `derivaland-versiones`.

## version.json

| Campo | Qué hace |
|---|---|
| `version`, `url`, `sha256`, `size` | Modpack de la beta que descargan los launchers |
| `launcher_beta` | Última versión del launcher beta (`minimo` obliga a actualizar) |
| `beta.abierta` | `false` = nadie entra (salvo admins/moderadores de la lista) |
| `beta.acceso` | `"abierto"` = cualquiera · `"lista"` = solo los de `aprobados` |
| `beta.mantenimiento`, `beta.servidor`, `beta.anuncio` | Mantenimiento, IP del servidor y aviso de la beta |
| `bloqueados`, `admins`, `moderadores` | Propios de la beta. Los bloqueados de la serie se aplican también solos |

Para publicar una versión nueva de Beta Deriva: sube el zip a `modpack/` y cambia `version`, `url`, `sha256` y `size` en `version.json`.
