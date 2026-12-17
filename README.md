# Vector DB from Scratch

A minimal, educational Python notebook demonstrating how a vector database works under the hood—storing text records with vector embeddings and performing nearest-neighbor search using Euclidean distance.

## Key Features & Workflow

1. **In-Memory Vector Store**: Stores structured records containing `id`, `text`, and 2D `vector` coordinates.
2. **Query Vector**: Defines a target query vector (`[0.85, 0.15]`) for similarity lookup.
3. **Euclidean Distance Calculation**: Implements a pure-Python `distance(vector_a, vector_b)` function to compute L2 distance between the query and every stored record.
4. **Ranked Retrieval**: Sorts records by ascending distance to return the closest semantic matches.

## Tech Stack

- **Python 3** (pure Python, no external dependencies)
- **Google Colab / Jupyter Notebook**

## Getting Started

1. Open `vector_db.ipynb` in **Google Colab** or **Jupyter Notebook** locally.
2. Run all cells sequentially—no package installation is required.

## Project Structure

```text
Vector-DB/
├── vector_db.ipynb   # Pure-Python vector store and similarity search demo
└── README.md         # Project documentation
```
