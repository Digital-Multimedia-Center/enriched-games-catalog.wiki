# Introduction

The MSU Library's video game collection is currently housed in **closed stacks**, preventing patrons from the physical browsing experience available with literary media. While the existing **VuFind** and **Bento** search systems are optimized for books, they fail to meet the specific requirements of a 1,200+ item game collection. 

## Challenges of the Current System

* **Search Noise:** Platform-specific queries are processed as general keywords. A search for `PS2 Games` erroneously returns titles like `Psychonauts 2` or `It Takes Two` because the system doesn't distinguish between a platform name and a title numeral.
* **Lack of Visual Context:** Patrons cannot view cover art before checkout. For a medium where edition and platform are often confirmed visually, the absence of images makes online browsing unintuitive.
* **Limited Datapoints:** Genres or Total Number of Players aren't a part of each item's catalog entry. Sometimes they are like "how many players are supported locally vs online" but it's in the MARC 500 field which is relatively noisy (often multiple entries per item, covering anything from the catalog record’s original source to where one can find a user manual)
* **Controlled Vocabulary Barriers:** Existing systems often miss colloquial terms like "FPS" or "RPG," relying strictly on library subject headings like "Shooting" or "Role-playing."

## The Solution: Enriched Games Catalog

The **Enriched Games Catalog** project bridges the gap between traditional library records and modern gaming needs. By comparing and combining internal catalog data with metadata from the **Internet Games Database (IGDB)**, this tool provides:

* **Visual Browsing:** High-fidelity cover art to simulate a physical browsing experience.
* **Precise Filtering:** Dedicated facets for platform, genre, and multiplayer modes (e.g., local vs. online, split-screen) that go beyond standard MARC data.
* **Data Correction:** Automated supplement of library records to correct input errors (e.g., "ninetendo") and map colloquial search terms to formal library data.
* **At-a-Glance Descriptions:** Summary pages that prioritize platform and hardware requirements to ensure immediate usability for the patron.

# How it works

We use machine learning and leverage our internal metadata to match items to thorough, consistently styled and peer reviewed entries on IGDB. The core logic for item matching is done in the [[games-api]] service. This service queries the `MSU Catalog API` for all items tagged with "video game" as a genre and then uses the OAI API to fetch all relevant information (see schema in `MongoDB` for details and MARC fields).

IGDB keeps a database of platforms with unique platform IDs, given an entry from our DMC collection, we first use machine learning to match the `platform` / `edition` field to a platform from IGDB.

Then, for all entries we will query the [[IGDB-API]] with a query that has entries from `title` and `alternative_title` and filter by games available on the `platform-id` that we imputed with machine learning. The title that represents our game can be a combination of both, for example a game with:

```
title : ghost of tsushima
alternative_title : game of the year edition
```

We will query each entry, and IGDB can return hundreds of items for each search, so given all of our potential matches, we use machine learning to find the closest match and link the IGDB ID to our folio entry.

**Failure Modes**
The automated process has two primary points of failure:

- Resolution Error: Typos or mislabeling in source data lead to incorrect platform mapping.
- Ranking Error: The ML model fails to distinguish between high-similarity title candidates.

**Administrative Override**
A dedicated staff-facing interface allows for manual intervention. Administrators can:

- Manually link library records to correct IGDB IDs.
- Edit metadata for records with low-confidence scores.
- Correct erroneous automated matches.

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
> This diagram broadly shows how the services interact with each other, please read the dedicated subpage for detailed information


