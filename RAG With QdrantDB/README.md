# Project SENTINEL - Embeddings with Gemini Embedding 2 and Qdrant

## Project Overview

This project builds a semantic search system for Project SENTINEL
documents using Gemini Embedding 2 and Qdrant Cloud. It processes 200
selected documents, cleans and splits their content into overlapping
chunks, generates 3072-dimensional embeddings and stores them with
metadata for efficient similarity search and filtered retrieval.

## Project Structure

``` text
SENTINEL-Qdrant/
│
├── screenshots/
├── sentinelqdrantenv/
├── .env
├── .env.example
├── .gitignore
├── qdrant.ipynb
├── README.md
└── requirements.txt
```

## Environment Setup

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd SENTINEL-Qdrant
```

### 2. Create and activate a virtual environment

Create the environment:

``` bash
python -m venv sentinelqdrantenv
```

Activate it on Windows:

``` bash
sentinelqdrantenv\Scripts\activate
```

### 3. Install dependencies

Install the required Python packages:

``` bash
pip install -r requirements.txt
```

## Configure Environment Variables

Create a `.env` file in the project root and add your own credentials:

``` env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_key

QDRANT_URL=your_qdrant_cluster_url
QDRANT_KEY=your_qdrant_api_key

EURI_API_KEY=your_euri_api_key
```

The `.env.example` file contains the variable names and placeholder
values needed to configure the project. Copy it to create your local
`.env` file:

## How to Run

1.  Make sure your virtual environment is activated.

2.  Confirm that your `.env` file contains valid Supabase, Qdrant Cloud,
    and EURI credentials.

3.  Install the dependencies using `pip install -r requirements.txt`.

4.  Open `qdrant.ipynb` in Visual Studio Code and select
    the virtual environment as the notebook kernel.

5.  Run the notebook cells in order.


## Project Screenshots

### 1. Qdrant Cloud Cluster, Collection and Stored Vectors

![Qdrant Cluster](screenshots/qdrant_cluster_collection_stored_vectors.png)

### 2. HNSW Graph Visualization with Payload

![Qdrant HNSW Graph](screenshots/qdrant_hnsw_graph_with_payload.png)



