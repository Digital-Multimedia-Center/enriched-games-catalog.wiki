# Introduction

The existing VuFind search is built for books, as such it sometimes fails on games searches. For example, the search `PS2 Games`; results include `Psychonauts 2`, `Resident evil 2`, `It takes 2`. Patrons desire to browse the video game stack the same way they can for books so that if they don't have a title in mind they can browse for one and let inspiration strike. It is to address these pain points that the enriched-games-catalog project exists.

The goal of the enriched-games-catalog project is to take our existing records, and add enriched metadata using the [Internet Games Database](https://www.igdb.com/) (hereby referred to as IGDB).

# How it works

We take our existing collection of games at the DMC, we take the title, and we use machine learning to match the platform and edition field to a standardized platform id from IGDB. (For example, ID 9 is PlayStation 3, all our playstation 3 games should have an IGDB platform id of 9 - we use machine learning for resilience to typos and noise).

We then take the titles and alternative titles for the game, and search IGDB for every candidate tile and filter by the platform id that we ascertained. Without filtering to specific platforms there are too many results from the IGDB API and too much noise. We can get hundreds of potential IGDB games across our candidate titles, we use machine learning to find the game whose title matches our candidates most closely. There are 2 points of failure
1) Machine learning doesn't correctly find platform id, this can happen when our data internally has a typo or is mislabelled
2) Title mismatch, the machine learning model doesn't appropriately match our internal title + alternative title to all the results it received

There is an admin page, where an administrator can manually go in, and link games to the correct IGDB ID, and edit metadata.

When we have a match to an IGDB entry, we take its metadata and id, and store it in our database. Our website can query the database and use additional fields from IGDB - for example, a cover image, game genre, potentially in the future split-screen compatibility.

We are using machine learning to guess a platform and matching IGDB entry, if the guess breaks or fails, there is a backend view reserved for DMC staff where they can manually edit and match the data.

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
