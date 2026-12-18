# CreatorHub Functions

Serverless backend for CreatorHub, built with Azure Functions (Python). It manages creator assets: metadata is stored in Azure Cosmos DB and media files in Azure Blob Storage.

## Features

- HTTP-triggered Azure Functions (Python programming model v2)
- Asset creation and retrieval endpoints
- Cosmos DB for asset metadata
- Blob Storage for uploaded media
- Configuration entirely via environment variables — no secrets in code

## Tech Stack

- Python, Azure Functions
- Azure Cosmos DB
- Azure Blob Storage

## API Overview

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/assets` | Create an asset (`title` and `blobUrl` required) |
| GET | `/api/assets/{id}` | Retrieve a single asset |

## Configuration

Set these environment variables (locally in `local.settings.json`, which should **not** be committed; in Azure via Function App settings):

| Variable | Purpose |
| --- | --- |
| `COSMOS_ENDPOINT` | Cosmos DB account endpoint |
| `COSMOS_KEY` | Cosmos DB access key |
| `COSMOS_DATABASE` | Database name |
| `COSMOS_CONTAINER` | Container name |
| `BLOB_CONNECTION_STRING` | Blob Storage connection string |
| `BLOB_CONTAINER` | Upload container (defaults to `uploads`) |

## Getting Started

```bash
git clone https://github.com/OGO-OLUWA897/creatorhub-functions.git
cd creatorhub-functions
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
func start
```

Requires [Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local) and access to Cosmos DB and Blob Storage resources.

## Project Structure

```text
creatorhub-functions/
├── function_app.py     # Function definitions and routes
├── host.json           # Functions host configuration
├── requirements.txt    # Python dependencies
└── .github/            # CI/CD workflows
```

## Author

**Kolipe Ogo-Oluwa Emmanuel** — [GitHub](https://github.com/OGO-OLUWA897)
