# Addon: Art (`hfwm-art`)

Art is the map data half of High Fidelity World Map. It is large and rarely changes.

| | |
|---|---|
| Folder | `HighFidelityWorldMap_MapData_Forever` |
| CurseForge | [High Fidelity World Map Art](https://www.curseforge.com/projects/1727004) |
| Source | `src/addon/mapdata/` |
| Release tag | `mapdata-v*` |
| Depends on | Nothing |

## What it contains

- Generated map tiles in `WorldMap/`.
- A TOC file.

It contains no Lua logic. The [Client](WoW-Addon%28s%29/Client) loads these tiles by file path.

## Why it is separate from Client

The tiles are several GB and only change when the art is regenerated. Splitting them out means players download them once, not with every Client update.

## Installing

Normally installed automatically with the Client as a dependency. Manually, install this folder into `Interface/AddOns/` next to the Client.

## Releasing (maintainers)

Only release when the art itself changes. `release-addon-mapdata.yml` tags `mapdata-v*`, generating or restoring cached tiles, then `publish-mapdata-release-curseforge.yml` uploads it to CurseForge.
