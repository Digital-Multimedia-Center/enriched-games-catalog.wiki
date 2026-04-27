# Catalog Viewer

The **Catalog Viewer** is a Next.js-based frontend designed to provide a visual, card-based interface for the enriched metadata stored in our MongoDB database.

## Tech Stack

* **Framework:** Next.js (App Router)
* **UI Library:** shadcn/ui (Tailwind CSS)
* **Database:** MongoDB
* **Deployment:** Docker / Docker Compose

## Architecture & Implementation

### Frontend Structure
* **`src/app/page.js`**: The entry point. It renders the `HomeClient.js` component.
* **`HomeClient.js`**: Content is loaded here rather than directly in the server-side `page.js` to ensure stability for database queries within the Docker environment.
* **`src/app/component/GameCard.js`**: The primary visual component. It accepts a MongoDB document as a prop and renders game metadata for patrons.

### Backend & Database
* **`lib/mongodb.js`**: Contains all database connection and query logic. 
* **`src/app/api/games/`**: A public API endpoint for handling search queries.

### Security
* Database queries are fully **parameterized** to prevent query injection.
* The `mongodb.js` file is structured to be the primary focus for any penetration testing or security audits.

## Build and Deployment

This project is containerized using Docker. 

* **Environment Variables**: No environment variables are needed, only the database URI which gets passed in the docker-compose

## Roadmap

The current version is a functional skeleton focusing on data retrieval. Future updates will include:
* **Accessibility**: MSU Library required accessibility features
* **Mobile View**: Responsive layouts for browsing on tablets and smartphones.

