# Intelligent Image Search Engine

A multimodal image search engine that lets you query an image collection using natural language, powered by a Gemini vision-language model for captioning and Gemini embeddings for semantic retrieval.

## Overview

| | |
|---|---|
| **VLM (captioning)** | Google Gemini (`gemini-flash-latest`) |
| **Embeddings** | `text-embedding-004` / `gemini-embedding-001` |
| **Vector store** | Chroma |
| **Stack** | `langchain`, `langchain-google-genai`, `langchain-chroma`, `chromadb` |
| **Dataset** | Stanford Dogs dataset (via Kaggle API) |

## How it works

1. **Ingest** — images pulled from the Stanford Dogs dataset (downloaded via the Kaggle API).
2. **Caption** — each image is passed to Gemini's vision-language model, which generates a structured JSON description (breed, appearance, setting, etc.).
3. **Embed & index** — captions are embedded with Gemini embeddings and stored in a Chroma vector database.
4. **Search** — a natural-language query (e.g. "a fluffy dog running on grass") is embedded and matched against the caption index to retrieve the most relevant images.

## Repository Structure

```
.
├── image_search_notebook.ipynb   # End-to-end pipeline (Colab-ready)
├── requirements.txt
└── README.md
```

## Usage

1. Open `image_search_notebook.ipynb` in Google Colab.
2. Add your `GOOGLE_API_KEY` to Colab's Secrets (`userdata`) — needed for captioning and embeddings.
3. Add your Kaggle API credentials (`kaggle.json`) to download the Stanford Dogs dataset, or point the notebook at your own image folder.
4. Run cells top to bottom: this builds the JSON captions, indexes them in Chroma, and lets you run semantic search queries.

## Requirements

See [`requirements.txt`](./requirements.txt). Core libraries:

```
langchain-google-genai
langchain-chroma
chromadb
kaggle
```

## License

MIT
