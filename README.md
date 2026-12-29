Semantic Search with Gemini & Pinecone

Project Overview

This project demonstrates a practical implementation of semantic search using Google's Gemini Embedding API and Pinecone Vector Database.

It converts text sentences into 768-dimensional vector embeddings, applies L2 normalization, and retrieves semantically similar results through similarity-based search.

The project explores two approaches to semantic retrieval:

- Local Search: Similarity calculations using NumPy.
- Vector Database Search: Storing and retrieving embeddings using Pinecone.

This project demonstrates the core workflow of generating, processing, storing, and retrieving text embeddings.

Tech Stack

Category| Technology
Programming Language| Python
Development Environment| Google Colab
Embedding Model| Gemini "gemini-embedding-001"
Vector Database| Pinecone
Data Processing| Pandas
Numerical Computing| NumPy
AI Integration| Google GenAI SDK
Database Integration| Pinecone SDK

Key Features

- Loading and preprocessing sentence data from a CSV dataset.
- Generating text embeddings using Google's Gemini API.
- Creating 768-dimensional embedding vectors.
- Applying L2 normalization to embedding vectors.
- Performing local semantic similarity search using NumPy.
- Configuring a Pinecone vector index.
- Uploading vectors through Pinecone upsert operations.
- Retrieving semantically relevant results using Top-K search.
- Accessing matching metadata and similarity scores.

Project Workflow

1. Dataset Loading: Load sentence data from a CSV file.
2. Embedding Generation: Convert text sentences into numerical vectors using Gemini.
3. Vector Normalization: Apply L2 normalization using NumPy.
4. Local Search: Calculate similarity and retrieve relevant sentences locally.
5. Pinecone Configuration: Connect to Pinecone and configure the vector index.
6. Vector Upsert: Store embeddings with unique IDs and metadata.
7. Semantic Retrieval: Perform Top-K similarity search to retrieve relevant results.

Model & Database Configuration

Parameter| Value
Embedding Model| "gemini-embedding-001"
Embedding Dimension| 768
Task Type| "SEMANTIC_SIMILARITY"
Normalization| L2
Vector Database| Pinecone
Similarity Metric| Cosine
Cloud Region| AWS "us-east-1"

Project Results

- Generated 768-dimensional sentence embeddings using Gemini.
- Implemented local similarity-based retrieval using NumPy.
- Successfully uploaded 9 vectors to Pinecone.
- Performed Top-K semantic retrieval.
- Retrieved relevant sentence metadata and similarity scores.

Getting Started

1. Clone the Repository

git clone https://github.com/Sundas-hafeez/vector-database-assignment.git
cd vector-database-assignment

2. Open the Notebook

Open "vector_databases_practice.ipynb" in Google Colab.

3. Install Dependencies

Run the following command in a notebook cell:

!pip install -q google-genai pandas numpy pinecone

4. Configure API Keys

Add the following credentials to Google Colab Secrets:

- "GEMINI_API_KEY"
- "PINECONE_API_KEY"

Keep API credentials private and never commit them to GitHub.

5. Run the Notebook

Execute the notebook cells in sequence to load the dataset, generate embeddings, perform local similarity search, configure Pinecone, upload vectors, and retrieve relevant results.

Security

API credentials are managed through Google Colab Secrets. Sensitive keys should never be exposed in source code or public repositories.

Future Improvements

- Develop an interactive semantic search interface.
- Expand the dataset for broader retrieval.
- Integrate semantic retrieval into a complete RAG application.
- Explore advanced vector search and retrieval techniques.

Author

Sundas Hafeez

Aspiring AI Engineer | Generative AI Enthusiast

Areas of Interest: Generative AI, LLMs, RAG, Vector Databases, and AI Agents.

"GitHub Profile" (https://github.com/Sundas-hafeez)

---

Developed as part of my hands-on learning journey in Generative AI and Vector Database technologies.
