# Engineering College RAG Chatbot

A chatbot that answers student questions from college documents.

## Tools
n8n, Google Gemini, Pinecone, Google Drive, Lovable

## How it works
1. A new file in Google Drive triggers the workflow.
2. The file is split into chunks, embedded with Gemini and stored in Pinecone.
3. A student asks a question in the chat.
4. An AI Agent searches Pinecone and answers using Gemini.

## Workflow

```mermaid
flowchart LR
  A[Google Drive Trigger] --> B[Download File] --> C[Split and Embed] --> D[(Pinecone)]
  E[Student Question] --> F[AI Agent] --> G[Answer]
  D <--> F
  H[Gemini Model] --> F
  I[Memory] --> F
```

## How to run
1. Import the `.json` file into n8n.
2. Add your own Google Drive, Gemini and Pinecone credentials.
3. Upload a document to the Drive folder, then open the chat.
