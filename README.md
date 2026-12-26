# Employee Policy Q&A – RAG Application

## About the Project

A simple Retrieval-Augmented Generation (RAG) application that answers employee questions based on predefined company policies.

Users can ask questions about employee benefits, leave policies, work-from-office schedules, reimbursements, and notice periods. The application retrieves the most relevant policy using semantic similarity and passes it as context to an LLM to generate a relevant answer.

## Technologies Used

- **Python** – Application development
- **Sentence Transformers** (`all-MiniLM-L6-v2`) – Generate text embeddings
- **NumPy** – Cosine similarity calculation
- **Groq API** (`llama-3.3-70b-versatile`) – LLM-based answer generation
- **python-dotenv** – Environment variable management

## How It Works

1. Predefined employee policies are converted into embeddings.
2. The user's question is converted into an embedding.
3. Cosine similarity is used to find the most relevant policy.
4. The retrieved policy is passed to the Groq LLM as context.
5. The LLM generates an answer based only on the retrieved context.

## Example

**Question:** How much vacation do I get?

**Answer:** Employees receive 24 days of paid leave per year.

## Key Learning Outcomes

- Understanding Retrieval-Augmented Generation (RAG).
- Working with pretrained Sentence Transformer models.
- Generating and comparing text embeddings.
- Implementing cosine similarity for semantic search.
- Integrating an LLM using the Groq API.

## Setup

1. Install dependencies:
   ```bash
   uv add groq python-dotenv numpy sentence-transformers
   ```

2. Create a `.env` file:
   ```env
   GROQ_API_KEY=your_api_key
   ```

3. Run the application:
   ```bash
   uv run python main.py
   ```