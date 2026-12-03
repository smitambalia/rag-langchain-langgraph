# HR Policy Assistant

A small retrieval-augmented generation (RAG) demo that answers questions about an
HR policy handbook. The project is implemented as a Jupyter notebook and uses
LangChain to connect document retrieval with a Groq-hosted language model.

## How it works

```text
HR policy → text chunks → Jina embeddings → FAISS index
                                             ↓
User question → retriever → Groq assistant → answer
```

The assistant searches the handbook before answering and is instructed not to
guess when the policy does not contain the answer.

## Project contents

| Path | Description |
| --- | --- |
| [`rag.ipynb`](./rag.ipynb) | Notebook containing the RAG pipeline and HR assistant |
| [`data/hr_policy.txt`](./data/hr_policy.txt) | Sample employee handbook used as the knowledge source |
| [`requirements.txt`](./requirements.txt) | Python dependencies |

## Get started

### 1. Set up Python

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

### 2. Configure API keys

Create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your_groq_api_key
JINA_API_KEY=your_jina_api_key
```

The notebook loads these values with `python-dotenv`. Keep the `.env` file
private; it is excluded from Git.

### 3. Run the notebook

Start Jupyter from the project root and open `rag.ipynb`:

```bash
jupyter notebook
```

Run the notebook cells in order to load and split the handbook, build the FAISS
vector index, and initialize the assistant.

## Try it

Ask questions about topics covered by the sample handbook, for example:

- How many paid sick days are available each year?
- How many days per week can employees work from home?
- What is the notice period during probation?
- How soon must reimbursement claims be submitted?

## Tech stack

- [LangChain](https://www.langchain.com/) for document processing and agent orchestration
- [Jina](https://jina.ai/) for text embeddings
- [FAISS](https://github.com/facebookresearch/faiss) for local vector search
- [Groq](https://groq.com/) for language-model inference
- Jupyter Notebook for the interactive workflow

## Learning resource

For additional LangGraph learning material, see
[LangGraph Life](https://github.com/d-hackmt/langgraph-life).

> **Note:** This is a learning demo using a sample handbook, not an official HR
> policy or production-ready employee support system.
