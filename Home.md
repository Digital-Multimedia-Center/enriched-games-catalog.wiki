# Introduction

The MSU Library's video game collection is currently housed in **closed stacks**, preventing patrons from the physical browsing experience available with literary media. While the existing **VuFind** and **Bento** search systems are optimized for books, they fail to meet the specific requirements of a 1,200+ item game collection. 

## Challenges of the Current System

* **Search Noise:** Platform-specific queries are processed as general keywords. A search for `PS2 Games` erroneously returns titles like `Psychonauts 2` or `It Takes Two` because the system doesn't distinguish between a platform name and a title numeral.
* **Lack of Visual Context:** Patrons cannot view cover art before checkout. For a medium where edition and platform are often confirmed visually, the absence of images makes online browsing unintuitive.
* **Limited Datapoints:** Genres or Total Number of Players aren't a part of each item's catalog entry. Sometimes they are like "how many players are supported locally vs online" but it's in the MARC 500 field which is relatively noisy (often multiple entries per item, covering anything from the catalog record’s original source to where one can find a user manual)
* **Controlled Vocabulary Barriers:** Existing systems often miss colloquial terms like "FPS" or "RPG," relying strictly on library subject headings like "Shooting" or "Role-playing."

### The Solution: Enriched Games Catalog

The **Enriched Games Catalog** project bridges the gap between traditional library records and modern gaming needs. By comparing and combining internal catalog data with metadata from the **Internet Games Database (IGDB)**, this tool provides:

* **Visual Browsing:** High-fidelity cover art to simulate a physical browsing experience.
* **Precise Filtering:** Dedicated facets for platform, genre, and multiplayer modes (e.g., local vs. online, split-screen) that go beyond standard MARC data.
* **Data Correction:** Automated supplement of library records to correct input errors (e.g., "ninetendo") and map colloquial search terms to formal library data.
* **At-a-Glance Descriptions:** Summary pages that prioritize platform and hardware requirements to ensure immediate usability for the patron.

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
