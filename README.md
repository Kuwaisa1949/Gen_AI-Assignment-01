# Vector Databases Practice

This repository contains hands-on practice and experiments with vector databases, embeddings, and similarity search.

## Topics Covered

- **Text Embeddings:** Generating vector embeddings using Gemini, OpenAI, and Hugging Face.
- **FAISS:** Exploring different indexing and similarity search methods:
  - IndexFlatL2
  - IndexIVFFlat
  - IndexIVFPQ
- **Pinecone:** Working with a managed vector database for storing and querying embeddings.

## Project Structure

```text
vector-databases/
├── images/
├── sentences.csv
├── embedded_sentences_by_underfitted.csv
├── embedded_sentences_MALE.csv
├── embedded_sentences___fm.csv
├── vector-databases.ipynb
├── vector-databases-practice.ipynb
└── requirements.txt
```

## Technologies Used

- Python
- Jupyter Notebook
- Google Gemini API
- OpenAI API
- Hugging Face
- FAISS
- Pinecone
- NumPy
- Pandas

## Getting Started

1. Clone this repository.
2. Navigate to the `vector-databases` directory.
3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Open either notebook in Jupyter Notebook or VS Code.
5. Configure the API credentials required by the selected embedding provider.

## Purpose

This project is part of my hands-on learning journey in Generative AI, focusing on vector embeddings, similarity search, and vector database technologies.


