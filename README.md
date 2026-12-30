# Enterprise IT Support – Agentic RAG Copilot

An AI-powered enterprise IT support assistant built using **LangGraph, LangChain, FastAPI, Pinecone, OpenAI, and Tavily**. The system uses Agentic Retrieval-Augmented Generation (RAG) to answer employee IT queries using internal company documents and external web search when required.

The application provides intelligent query routing, document retrieval, relevance grading, query rewriting, and context-grounded response generation.

---

## 1. Project Overview

### Business Problem

Enterprise IT departments handle hundreds of repetitive employee queries related to:

- VPN connectivity and troubleshooting.
- Password resets and account access.
- Multi-factor authentication (MFA).
- Software installation and configuration.
- Laptop and network troubleshooting.
- Internal IT policies and documentation.

Traditional keyword-based search systems often return irrelevant results, while basic AI chatbots can generate inaccurate or unsupported answers.

### Solution

This project introduces an Agentic RAG-based IT Support Copilot that:

1. Understands and classifies employee queries.
2. Retrieves relevant information from a private company knowledge base.
3. Evaluates retrieved documents for relevance.
4. Uses external web search when internal information is insufficient.
5. Rewrites queries to improve retrieval quality.
6. Generates context-aware and grounded responses.
7. Provides visibility into the agent's execution workflow.

---

## 2. System Architecture

The application follows a modular architecture connecting the frontend, backend, agent orchestration layer, vector database, and external search services.

### Architecture Diagram

```mermaid
flowchart TD
    A[Employee / User] --> B[Web Interface]
    B --> C[FastAPI Backend]
    C --> D[LangGraph Agentic Workflow]

    D --> E[Query Router]
    E --> F[Pinecone Vector Database]
    F --> G[Document Retrieval]
    G --> H[Relevance Grading]

    H -->|Relevant| I[LLM Response Generation]
    H -->|Insufficient| J[Tavily Web Search]

    J --> K[Web Result Grading]
    K -->|Relevant| I
    K -->|Insufficient| L[Query Rewriting]

    L --> F
    I --> M[Grounded Response]
    M --> B
```

---

## 3. Agentic RAG Workflow

The system uses LangGraph to manage the execution of multiple intelligent processing stages.

### Workflow Steps

**1. Query Routing**

The incoming question is analyzed to determine whether it requires a direct response or IT knowledge retrieval.

**2. Knowledge Retrieval**

Relevant documents are retrieved from the Pinecone vector database using semantic similarity search.

**3. Document Relevance Grading**

The retrieved documents are evaluated to determine whether they contain sufficient information to answer the query.

**4. External Web Search**

If internal knowledge is insufficient, Tavily Search is used to retrieve additional information from external sources.

**5. Query Rewriting**

When retrieval results are inadequate, the LLM rewrites the original query to improve search accuracy.

**6. Response Generation**

The LLM generates a response using the available contextual information.

### Traditional RAG vs Agentic RAG

| Traditional RAG | Agentic RAG |
|---|---|
| Retrieve and generate | Retrieve, evaluate and generate |
| Fixed execution flow | Conditional execution |
| Limited retrieval correction | Query rewriting |
| Limited source selection | Internal and external retrieval |
| Less workflow transparency | Traceable agent decisions |

---

## 4. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| LLM Orchestration | LangChain |
| Agent Framework | LangGraph |
| Large Language Model | OpenAI |
| Vector Database | Pinecone |
| External Search | Tavily |
| Backend Framework | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| API Documentation | Swagger / OpenAPI |
| Environment Management | Python Virtual Environment |
| Containerization | Docker |

---

## 5. Project Structure

```text
Enterprise-IT-Support-Agentic-RAG/
│
├── app/
│   ├── api/
│   │   └── routes.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   └── logging.py
│   │
│   ├── rag/
│   │   ├── state.py
│   │   ├── vectorstore.py
│   │   └── workflow.py
│   │
│   ├── services/
│   │   ├── audit.py
│   │   └── ingestion.py
│   │
│   └── main.py
│
├── data/
│   └── sample_kb/
│
├── static/
│   ├── css/
│   └── js/
│
├── templates/
│   └── index.html
│
├── uploads/
│
├── docs/
├── Dockerfile
├── requirements.txt
├── .env.example
├── .gitignore
├── run.py
├── ingest_sample_kb.py
└── README.md
```

*Note: Directory structure may vary depending on the implementation.*

---

## 6. Installation and Setup

### Prerequisites

- Python 3.12
- Git
- VS Code
- OpenAI API Key
- Pinecone API Key
- Tavily API Key

### Step 1: Clone the Repository

```bash
git clone https://github.com/entbappy/Enterprise-IT-Support-Agentic-RAG-Copilot.git
```

Navigate to the project directory:

```bash
cd Enterprise-IT-Support-Agentic-RAG-Copilot
```

### Step 2: Create a Virtual Environment

```bash
py -3.12 -m venv project
```

Activate the environment on Windows:

```powershell
.\project\Scripts\Activate.ps1
```

For Linux/macOS:

```bash
source project/bin/activate
```

### Step 3: Upgrade pip

```bash
python -m pip install --upgrade pip
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create a `.env` file in the root directory.

Add the following configuration:

```env
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key

# Pinecone Configuration
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

# Tavily Configuration
TAVILY_API_KEY=your_tavily_api_key

# Application Configuration
APP_ENV=development
ADMIN_API_KEY=your_secure_admin_key
```

**Important:** Never upload your `.env` file or API keys to GitHub.

### Step 6: Ingest Sample Knowledge Base

```bash
python ingest_sample_kb.py
```

This processes the sample company documents and stores their vector embeddings in Pinecone.

### Step 7: Run the Application

```bash
python run.py
```

Open the application:

```text
http://127.0.0.1:8000
```

FastAPI Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 7. Knowledge Base Ingestion Pipeline

The document ingestion process converts unstructured company documents into searchable vector representations.

```mermaid
flowchart TD
    A[Company Documents] --> B[Document Loader]
    B --> C[Text Extraction]
    C --> D[Text Chunking]
    D --> E[Embedding Generation]
    E --> F[Pinecone Vector Database]
    F --> G[Semantic Retrieval]
```

Supported document formats in the reference implementation:

- PDF
- TXT
- Markdown
- DOCX

---

## 8. Example Use Cases

### Use Case 1: VPN Troubleshooting

**User Query:**

"How can I connect to the company VPN from home?"

Expected behavior:
- Identify the IT support query.
- Retrieve VPN instructions from the internal knowledge base.
- Evaluate retrieved information.
- Generate a contextual answer.

### Use Case 2: Password and MFA Policy

**User Query:**

"Can IT support ask me to share my MFA verification code?"

Expected behavior:
- Retrieve internal security policies.
- Identify the relevant MFA guidelines.
- Generate a response based on company documentation.

### Use Case 3: External Information Retrieval

**User Query:**

"What is the latest Microsoft Teams outage guidance?"

Expected behavior:
- Search the internal knowledge base.
- Evaluate whether internal information is sufficient.
- Trigger Tavily search if necessary.
- Evaluate external results.
- Generate a response using available evidence.

### Use Case 4: Query Rewriting

**User Query:**

"My office communication application stopped working after an update. What should I do?"

Expected behavior:
- Retrieve relevant troubleshooting information.
- Evaluate the retrieved context.
- Rewrite the query if necessary.
- Retry retrieval and generate a response when sufficient evidence is available.

---

## 9. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Application health check |
| POST | `/api/chat` | Process employee IT queries |
| POST | `/api/ingest` | Upload and ingest company documents |

### Example Chat Request

```json
{
  "question": "How do I reset my company password?"
}
```

### Example Response

```json
{
  "answer": "Follow your company's password reset procedure...",
  "source_used": "private_kb",
  "trace": [
    "Query routing",
    "Private knowledge retrieval",
    "Document relevance grading",
    "Answer generation"
  ],
  "citations": []
}
```

*Response fields and values are illustrative.*

---

## 10. Security Considerations

- Store API keys in environment variables.
- Protect document ingestion endpoints using admin authentication.
- Validate uploaded document formats.
- Avoid exposing sensitive company information.
- Keep secrets out of source control.
- Apply appropriate access controls before production deployment.

---

## 11. Future Enhancements

- Multi-agent IT support architecture.
- Conversation history and persistent memory.
- User authentication and role-based access control.
- Advanced document-level access permissions.
- Response evaluation and monitoring.
- Automated IT ticket creation.
- Docker-based deployment.
- Cloud deployment with AWS.

---

## 12. Learning Outcomes

This project demonstrates practical implementation of:

- Retrieval-Augmented Generation (RAG).
- Agentic AI and autonomous workflow orchestration.
- LangChain and LangGraph.
- Semantic search and vector databases.
- Prompt engineering and LLM integration.
- Document processing and embedding generation.
- REST API development using FastAPI.
- External tool integration.
- Backend application architecture.

---

## 13. License

This project is based on the original reference repository and its Apache 2.0 license. Refer to the repository's LICENSE file for applicable terms.

---

**Built with Python, LangGraph, LangChain, FastAPI, Pinecone and OpenAI.**