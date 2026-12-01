
# 📚 Beginner's Guide to RAG: Naive RAG & Agentic RAG

A beginner-friendly, hands-on introduction to **Retrieval-Augmented Generation (RAG)** using simple synthetic university policy documents.

This repository contains two Jupyter notebooks that demonstrate how to build a basic RAG application and explore how AI agents make retrieval more intelligent.

The project uses three sample university policies covering attendance, examinations, and library rules to build an AI-powered university helpdesk assistant.

---

## 🎯 Project Overview

The objective is to understand how LLMs can retrieve information from external documents and generate context-aware answers instead of relying entirely on their pretrained knowledge.

## 📂 Repository Contents

### Notebooks

- `Naive_RAG_Webinar.ipynb` – Implementation of a basic Naive RAG pipeline.
- `Agentic_RAG_Webinar.ipynb` – Introduction to Agentic RAG and agent-driven retrieval.

### Expanded Synthetic Policy PDFs

- `Attendance_Policy.pdf`
- `Library_Policy.pdf`
- `Examination_Guidelines.pdf`

---

## 🧠 What You Will Learn

### 1. Naive RAG

Understand the fundamentals of Retrieval-Augmented Generation through a straightforward pipeline:

**Document Loading → Chunking → Embedding → Retrieval → LLM → Answer**

Topics covered:

- Loading and extracting text from PDF documents.
- Splitting documents into smaller chunks.
- Generating embeddings using Nomic Embed.
- Understanding semantic search and cosine similarity.
- Retrieving relevant document chunks.
- Providing retrieved context to an LLM.
- Generating answers grounded in the supplied documents.

**Key Technologies:**

- Python
- PyPDF
- Ollama
- Nomic Embed
- NumPy
- Scikit-learn
- Qwen2

**Storage:** The Naive RAG implementation uses in-memory NumPy arrays for storing document embeddings. A separate vector database is not required.

### 2. Agentic RAG

Explore how AI agents can make retrieval more intelligent and flexible.

Unlike a traditional fixed RAG pipeline, Agentic RAG introduces decision-making capabilities that allow an agent to determine which tools or retrieval actions are appropriate.

Topics covered:

- Understanding user queries.
- Agent-based decision-making.
- Tool selection and retrieval.
- Working with policy documents.
- Evaluating retrieved information.
- Generating context-aware responses.

The objective is to understand how AI agents extend traditional RAG workflows.

---

## ⚖️ Naive RAG vs Agentic RAG

| Feature | Naive RAG | Agentic RAG |
|---|---|---|
| Workflow | Fixed pipeline | Agent-driven |
| Document retrieval | Yes | Yes |
| Embeddings | Yes | When using vector retrieval |
| Query processing | Basic | Agent-driven |
| Tool selection | Predefined | Dynamic |
| Iterative retrieval | Usually absent | Can be supported |
| Complexity | Beginner | Intermediate |

---

## 🛠️ Setup and Prerequisites

Before running the notebooks, make sure you have:

- Python installed.
- Jupyter Notebook or VS Code with the Jupyter extension.
- Ollama installed and running.

### Step 1: Install Python and Jupyter

Install Python and Jupyter Notebook, or use VS Code with the Jupyter extension.

### Step 2: Install Ollama

Download Ollama from:

https://ollama.com/download

Install and start Ollama.

### Step 3: Download the Required Models

Open your terminal and run:

**Pull the Qwen2 LLM:**

```bash
ollama pull qwen2:7b
```

**Pull the Nomic embedding model:**

```bash
ollama pull nomic-embed-text:latest
```

### Step 4: Organize Your Files

Keep both notebooks and all three PDF documents in the same folder:

```text
RAG-Beginners/
│
├── Naive_RAG_Webinar.ipynb
├── Agentic_RAG_Webinar.ipynb
│
├── Attendance_Policy.pdf
├── Library_Policy.pdf
└── Examination_Guidelines.pdf
```

### Step 5: Run the Notebooks

1. Open Jupyter Notebook or VS Code.
2. Open `Naive_RAG_Webinar.ipynb`.
3. Run the cells from top to bottom.
4. Explore the implementation and experiment with different questions.
5. Open `Agentic_RAG_Webinar.ipynb` and repeat the process.

**Important:** Make sure Ollama is running before executing the notebooks.

---

## 💡 Example Questions to Try

### Attendance Policy

- What are the attendance requirements?
- What happens if a student has low attendance?

### Examination Guidelines

- What are the examination rules?
- What should students follow during examinations?

### Library Policy

- How many books can an undergraduate student borrow?
- For how many days can a student borrow books?

The assistant should retrieve relevant information from the policy documents before generating an answer.

---

## 🏗️ High-Level Architecture

### Naive RAG

```text
PDF Documents
      |
      v
Document Loading
      |
      v
Text Chunking
      |
      v
Nomic Embeddings
      |
      v
In-Memory Vector Storage
      |
      v
Cosine Similarity Search
      |
      v
Retrieve Relevant Chunks
      |
      v
Qwen2 LLM
      |
      v
Final Answer
```

### Agentic RAG

```text
      User Query
           |
           v
        AI Agent
           |
           v
    Query Understanding
           |
           v
     Tool Selection
           |
           v
   Retrieval Operations
           |
           v
  Information Evaluation
           |
           v
     LLM Response
           |
           v
      Final Answer
```

---

## 📌 Important Notes

- This is a beginner-level educational project.
- The policy PDFs are synthetic sample documents created for demonstration and learning purposes. They are not official university regulations.
- The Naive RAG notebook uses in-memory vector storage rather than a dedicated vector database.
- Ollama runs the models locally.
- Answer quality depends on document content, retrieval accuracy, and model performance.
- This project is intended for learning and experimentation, not production deployment.

---

## 🎓 Suggested Learning Path

If you are new to RAG, follow this sequence:

1. Understand Large Language Models (LLMs).
2. Learn what embeddings are.
3. Understand document loading and chunking.
4. Explore semantic search and cosine similarity.
5. Build Naive RAG.
6. Understand AI agents and tool calling.
7. Explore Agentic RAG.
8. Move towards Advanced RAG and vector databases.

---

## 🌱 Who Is This Repository For?

- Beginners exploring Generative AI.
- Students learning Retrieval-Augmented Generation.
- Python developers interested in LLM applications.
- Anyone curious about the difference between Naive RAG and Agentic RAG.

---

## ⭐ Final Note

**Learn RAG by building it, not just by reading about it!**

Start with Naive RAG, understand the fundamentals, and then explore Agentic RAG to see how AI agents can make retrieval more intelligent.

If you find this repository helpful, consider giving it a ⭐.

**Happy Learning! 🚀**
