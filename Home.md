# Introduction

The existing VuFind search is built for books, as such it sometimes fails on games searches. For example, the search `PS2 Games`; results include `Psychonauts 2`, `Resident evil 2`, `It takes 2`. Patrons desire to browse the video game stack the same way they can for books so that if they don't have a title in mind they can browse for one and let inspiration strike. It is to address these pain points that the enriched-games-catalog project exists.

The goal of the enriched-games-catalog project is to take our existing records, and add enriched metadata using the [Internet Games Database](https://www.igdb.com/) (hereby referred to as IGDB).

# Diagram

```mermaid
flowchart LR
    subgraph External_APIs ["External API Endpoints"]
        direction TB
        subgraph IGDB_API ["IGDB API"]
            direction TB
            IGDB_G["games"]
            IGDB_P["platforms"]
        end
        subgraph MSU_API ["MSU API"]
            direction TB
            MSU_CAT["Catalog API"]
            MSU_OAI["OAI Metadata API"]
        end
    end

    subgraph ETL ["Games-API (Python ETL)"]
        direction TB
        BP["build_platforms()"]
        UDC["update_dmc_catalog_data()"]
        EIG["enrich_with_igdb()"]
    end

    subgraph DB ["MongoDB"]
        direction TB
        DI[(dmc-items)]
        EI[(enriched-items)]
        PD[(platform-data)]
    end

    subgraph Viewer ["Catalog-Viewer (Next.js)"]
        direction TB
        NextAPI["API Routes"]
        Web["Frontend UI"]
    end

    %% ETL Logic Connections
    IGDB_P --- BP
    BP --- PD

    MSU_CAT --- UDC
    MSU_OAI --- UDC
    PD --- UDC
    UDC --- DI

    IGDB_G --- EIG
    DI --- EIG
    EI --- EIG
    EIG --- PD

    %% Frontend Connections
    DB --- NextAPI
    NextAPI --- Web
```
> [!note]
> This diagram shows the broad strokes indicated components within services and their interactions with one another, read subpages for detailed information on how to use them and how they work.
