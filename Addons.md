# The Addons: Client vs Map Data

High Fidelity World Map ships as **two addons**. You need both installed.

| | **Client** (`hfwm`) | **Map Data** (`hfwm-art`) |
|---|---|---|
| Folder | `HighFidelityWorldMap` | `HighFidelityWorldMap_MapData_Forever` |
| CurseForge | [High Fidelity World Map](https://www.curseforge.com/projects/1701034) | [High Fidelity World Map Art](https://www.curseforge.com/projects/1727004) |
| Source | `src/addon/client/` | `src/addon/mapdata/` |
| Contains | Lua code, settings UI, HD/SD toggle, fog of war, zoom, cave overlay, FDID tables | Generated map tiles only (`WorldMap/`), plus a TOC |
| Size | Small | Large (several GB) |
| Changes | Often (features, fixes) | Rarely (when the art is regenerated) |
| Git tags | `v*` (e.g. `v0.4.4`) | `mapdata-v*` |
| Depends on | Map Data (`## RequiredDeps`) | Nothing |

## Why two addons?

The art is huge and rarely changes. Splitting it out means a UI or settings fix is a tiny download instead of re-fetching gigabytes of tiles. Each addon has its own CurseForge project, version and release workflow.

## How they fit together

```mermaid
flowchart LR
    subgraph Repo["HighFidelityWorldMap repo"]
        GEN["src/generator<br/>(Python pipeline)"]
        CL["src/addon/client"]
        MD["src/addon/mapdata"]
    end

    GEN -- "map tiles (WorldMap/)" --> MD
    GEN -- "FDIDMap.lua, CaveData.lua" --> CL

    CL -- "tag v*" --> RC["Release: Client<br/>CurseForge 1701034"]
    MD -- "tag mapdata-v*" --> RM["Release: Map Data<br/>CurseForge 1727004"]

    subgraph Game["World of Warcraft AddOns folder"]
        C["HighFidelityWorldMap<br/>(hfwm)"]
        A["HighFidelityWorldMap_MapData_Forever<br/>(hfwm-art)"]
    end

    RC --> C
    RM --> A
    C -- "RequiredDeps: loads tiles by file path" --> A
    C -- "draws HD map, fog of war, caves" --> MAP["World Map pane"]
```

## Installing

- **CurseForge / addon managers:** install the Client; Map Data is pulled in automatically as a dependency.
- **Manually:** download and install both folders into `Interface/AddOns/`.

If Map Data is missing or out of date, the Client prints a warning in chat.

## Releasing (maintainers)

- Client: push a `v*` tag (`release-addon-client.yml`, then `publish-client-release-curseforge.yml`).
- Map Data: `release-addon-mapdata.yml` tags `mapdata-v*`, generating or restoring cached art, then `publish-mapdata-release-curseforge.yml`.

Only regenerate and release Map Data when the art itself changes.
