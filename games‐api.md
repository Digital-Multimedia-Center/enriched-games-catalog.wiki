# Games API

This Python-based service automates the ingestion of game records from the MSU Library's OAI API (Folio) and enhances them with enriched metadata from the IGDB (Internet Game Database).

## Core Functionality

* **OAI Harvesting**: Scrapes library records to identify games within the MSU collection.
* **Metadata Enrichment**: Matches harvested titles against the IGDB API to fetch cover art, summaries, genres, and release dates.
* **Consolidation**: Maps internal library IDs (`folio_id`) to enriched external data (`igdb_id`) for a unified catalog view.

## Project Structure

* **`main.py`**: Entry point for the scraping and enrichment pipeline.
* **`lib/`**: Contains core logic for API interactions and matching algorithms.
* **`Database/`**: Some functions can be run in "debug" mode where a debug flag in the parameter is set to true, in debug mode, the results are written to a local json file here
* **`Tests/` & `test.py`**: Acts as a data validation and audit utility. It identifies library records that haven't been processed or have "low-confidence" matches. It exports these edge cases to JSON files in the Tests/ directory for manual review, serving as a temporary bridge until a dedicated admin frontend is implemented to handle erroneous results.

## Technical Specifications

* **Language**: Python 3.13.5
* **Dependencies**: Managed via `requirements.txt`
* **Environment**: Built to run as a backend service alongside a MongoDB instance.
* **Environment Variables**: this file requires the MongoDB URI (passed in docker compose) and IGDB API keys defined in `.env` in root.

## Execution

The service is run within a Docker container. Configuration and API keys (IGDB credentials) are passed during the build or runtime environment setup.

