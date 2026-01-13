# RAG System

This is a Retrieval-Augmented Generation system implemented using LangChain, Pinecone, and Google Gemini.

## Setup

1. Install dependencies: `npm install`

2. Create a `.env` file with your API keys:

   GEMINI_API_KEY=your_gemini_api_key

   PINECONE_API_KEY=your_pinecone_api_key

   PINECONE_ENVIRONMENT=us-east-1

   PINECONE_INDEX_NAME=your_index_name

3. Place your PDF file (e.g., dsa.pdf) in the root directory.

4. Run the indexing script: `npm run index`

5. Run the chat script: `npm run chat`

## How it works

- Phase 1: Index the PDF into Pinecone vector database.

- Phase 2: Query the system with questions, it retrieves relevant context and generates answers using Gemini.

Note: The system is specialized for Data Structures and Algorithms based on the PDF content.
