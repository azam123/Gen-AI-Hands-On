
# 🚀 Gen AI Explained: From Documents to Intelligent Answers

> A practical guide to Chunking, Embeddings, Vector Databases, Retrieval-Augmented Generation (RAG), and LLMs using Python.

![GenAI Banner](images/genai-flow-banner.png)

![GitHub stars](https://img.shields.io/github/stars/your-repo?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/your-repo?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-Ready-green?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-RAG-orange?style=for-the-badge)

---

## 👨‍💻 Author

**Mohammad Azam Shaikh**

Solution Architect | Azure | AI Engineering | Generative AI

Connect on LinkedIn and follow for AI Engineering, Azure, Cloud Architecture, and GenAI content.

---

# 📖 Table of Contents

* Introduction
* What is RAG?
* Architecture Overview
* Step 1: Chunking
* Step 2: Embeddings
* Step 3: Vector Database
* Step 4: Retrieval
* Step 5: Context Construction
* Step 6: LLM
* End-to-End Example
* Python Implementation
* Interview Questions
* Best Practices
* Advanced Topics
* Summary

---

# Why This Repository?

Most developers know how to call ChatGPT.

Few understand what happens between:

```text
Document
   ↓
Chunking
   ↓
Embeddings
   ↓
Vector Database
   ↓
Retrieval
   ↓
Context
   ↓
LLM
   ↓
Answer
```

This repository explains every component in a modern Generative AI architecture using diagrams, examples, and production-ready Python code.

---

# 🧠 What is RAG?

RAG (Retrieval-Augmented Generation) combines:

* Search
* Knowledge Retrieval
* Large Language Models

Instead of asking an LLM to remember everything, we provide the relevant context before generating an answer.

## Without RAG

```text
Question
   ↓
LLM
   ↓
May Hallucinate
```

## With RAG

```text
Question
   ↓
Search Documents
   ↓
Retrieve Context
   ↓
LLM
   ↓
Grounded Answer
```

---

# 🏗️ Architecture Overview

```mermaid
flowchart LR

A[Document]
--> B[Chunking]

B
--> C[Embeddings]

C
--> D[Vector Database]

D
--> E[Similarity Search]

E
--> F[Retrieved Context]

F
--> G[Prompt Construction]

G
--> H[LLM]

H
--> I[Answer]
```

---

# Step 1 — Chunking

Large documents cannot be directly sent to an LLM.

We split them into smaller chunks.

Example:

```text
Company Leave Policy

Employees receive:
- 20 Annual Leaves
- 10 Sick Leaves

Work From Home:
2 Days Per Week
```

Becomes:

```text
Chunk 1:
Employees receive 20 annual leaves...

Chunk 2:
Employees receive 10 sick leaves...

Chunk 3:
Work from home policy...
```

## Python

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)

chunks = splitter.split_text(document)
```

---

# Step 2 — Embeddings

Embeddings convert text into numbers.

```text
"Work From Home Policy"

↓

[0.21, -0.11, 0.98, ...]
```

Similar meanings produce similar vectors.

## Example

```text
Work from Home

≈

Remote Working
```

The vectors will be close together.

## Python

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer(
    "all-MiniLM-L6-v2"
)

embedding = model.encode(
    "Work From Home Policy"
)
```

---

# Step 3 — Vector Database

Embeddings are stored in a Vector Database.

Popular options:

| Database        | Use Case          |
| --------------- | ----------------- |
| ChromaDB        | Local Development |
| Pinecone        | Managed Cloud     |
| Qdrant          | Production        |
| Weaviate        | Enterprise        |
| Azure AI Search | Azure Ecosystem   |

---

# Step 4 — Retrieval

User asks:

```text
What is the Work From Home Policy?
```

System flow:

```text
Question
 ↓
Embedding
 ↓
Vector Search
 ↓
Top Chunks
 ↓
Context
```

---

# Step 5 — Context Construction

Retrieved chunks are added to the prompt.

Example:

```text
Context:
Employees may work remotely
2 days per week.

Question:
What is the work from home policy?
```

---

# Step 6 — Large Language Model

The LLM receives:

* Context
* User Question

And generates:

```text
Employees may work remotely
up to 2 days per week.
```

---

# 🔥 End-to-End Example

## Document

```text
HR Policy

Internet Allowance:
₹1500 Per Month

Remote Work:
2 Days Per Week
```

## Question

```text
What is the Internet Allowance?
```

## Flow

```text
Document
 ↓
Chunks
 ↓
Embeddings
 ↓
Vector DB
 ↓
Search
 ↓
Context
 ↓
LLM
 ↓
₹1500 Per Month
```

---

# 💻 Complete Python RAG Example

```python
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small"
)

db = Chroma.from_documents(
    docs,
    embeddings
)

retriever = db.as_retriever()

docs = retriever.invoke(
    "What is internet allowance?"
)

print(docs)
```

---

# 🎯 Interview Questions

### What is Chunking?

Breaking large documents into smaller pieces.

### What are Embeddings?

Numerical representation of text.

### Why Vector Databases?

Fast semantic search.

### What is RAG?

Retrieval + LLM generation.

### Fine Tuning vs RAG?

| Fine-Tuning           | RAG                     |
| --------------------- | ----------------------- |
| Changes model weights | Uses external knowledge |
| Expensive             | Cost Effective          |
| Hard to update        | Easy to update          |

---

# 🏆 Production Best Practices

## Chunk Size

```text
300 - 500 Tokens
```

## Overlap

```text
10% - 15%
```

## Use Metadata

```json
{
  "department":"HR",
  "source":"policy.pdf"
}
```

## Use Hybrid Search

```text
Vector Search
+
Keyword Search
```

---

# 🚀 Advanced Topics

## Hybrid Search

Vector + Keyword Search

## Graph RAG

Knowledge Graph + LLM

## Agentic RAG

Agents decide what to retrieve.

## Multi-Agent Systems

Multiple specialized agents collaborate.

## MCP

Model Context Protocol for tool integration.

---

# 📊 RAG Summary

| Step      | Purpose                 | Output           |
| --------- | ----------------------- | ---------------- |
| Chunking  | Split documents         | Chunks           |
| Embedding | Convert text to vectors | Embeddings       |
| Vector DB | Store vectors           | Indexed Data     |
| Retrieval | Find relevant chunks    | Context          |
| Prompting | Build prompt            | Augmented Prompt |
| LLM       | Generate answer         | Response         |

---

# Final Takeaway

```text
Documents
    ↓
Chunks
    ↓
Embeddings
    ↓
Vector Database
    ↓
Retrieval
    ↓
Context
    ↓
LLM
    ↓
Intelligent Answer
```

Understanding this pipeline is the foundation of becoming an AI Engineer, GenAI Developer, or AI Solution Architect.

⭐ If this repository helped you, please consider starring it and sharing it with your network.

For GitHub visibility, also add:

* A banner image at the top
* Mermaid diagrams (GitHub renders them natively)
* A `/code` folder with working examples
* A `/images` folder with your LinkedIn infographics
* A LinkedIn article link and Medium article link in the README

This format is much more likely to attract stars, forks, and recruiter attention than a plain article.
