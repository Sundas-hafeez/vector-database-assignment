Semantic Search using Gemini & Pinecone

Project Overview

This project demonstrates the implementation of semantic search using Google's Gemini Embedding API and Pinecone Vector Database.

It converts natural language sentences into numerical vector embeddings, applies vector normalization, and retrieves semantically relevant results using similarity-based search.

The project also explores local similarity search using NumPy and vector retrieval through Pinecone.

Tech Stack

- Language: Python
- Environment: Google Colab
- Embedding Model: Google "gemini-embedding-001"
- Vector Database: Pinecone
- Libraries: Pandas, NumPy, Google GenAI SDK, Pinecone SDK

Key Features

- Sentence dataset loading and preprocessing.
- Text embedding generation using Gemini.
- Generation of 768-dimensional vectors.
- L2 vector normalization.
- Local semantic similarity search using NumPy.
- Pinecone vector index creation and configuration.
- Vector storage using upsert operations.
- Top-K similarity-based retrieval.

Workflow

1. Load sentence data from a CSV dataset.
2. Generate embeddings using the Gemini API.
3. Normalize embedding vectors using NumPy.
4. Perform local semantic similarity search.
5. Connect to Pinecone and configure a vector index.
6. Upload sentence embeddings with unique IDs and metadata.
7. Retrieve relevant sentences through semantic search.

Model & Database Configuration

Parameter| Value
Embedding Model| gemini-embedding-001
Embedding Dimension| 768
Task Type| SEMANTIC_SIMILARITY
Normalization| L2
Vector Database| Pinecone
Similarity Metric| Cosine
Cloud Region| AWS us-east-1

Project Results

- Successfully generated 768-dimensional sentence embeddings.
- Implemented local similarity-based retrieval.
- Successfully uploaded 9 vectors to Pinecone.
- Retrieved relevant sentences using Top-K semantic search.
- Retrieved matching metadata and similarity scores.

Getting Started

1. Clone the repository

git clone https://github.com/Sundas-hafeez/vector-database-assignment.git

2. Open the notebook

Open "vector_databases_practice.ipynb" in Google Colab.

3. Install dependencies

!pip install -q google-genai pandas numpy pinecone

4. Configure API keys

Add these credentials to Google Colab Secrets:

- "GEMINI_API_KEY"
- "PINECONE_API_KEY"

5. Run the notebook

Execute the notebook cells to generate embeddings, configure Pinecone, upload vectors, and perform semantic search.

Security

API credentials are managed through Google Colab Secrets. Never expose API keys in public repositories.

Future Improvements

- Build an interactive semantic search interface.
- Expand the dataset.
- Integrate semantic retrieval into a complete RAG application.
- Explore advanced vector search techniques.

Author

Sundas Hafeez

Aspiring AI Engineer | Generative AI Enthusiast

Interests: Generative AI, LLMs, RAG, Vector Databases, AI Agents.

"GitHub Profile" (https://github.com/Sundas-hafeez)

---

Developed as part of my hands-on learning journey in Generative AI and Vector Database technologies.
