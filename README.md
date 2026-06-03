# LangChain & LangGraph Reference Workspace

[![LangChain](https://img.shields.io/badge/LangChain-0.3-blue.svg)](https://python.langchain.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2-green.svg)](https://langchain-ai.github.io/langgraph/)
[![Models](https://img.shields.io/badge/LLMs-Gemini%20%7C%20Llama%203.3%20%7C%20Groq-orange.svg)](https://console.groq.com)

A hands-on study and reference repository containing practical implementation patterns for stateful LLM applications using **LangChain** and **LangGraph**. 

This workspace is designed to document the process of learning and implementing agentic workflows, moving from basic model integration to advanced custom middleware patterns, using API endpoints from **Google Gemini** and **Groq**.

---

## 📌 Table of Contents
- [Repository Structure](#-repository-structure)
- [Core Learning Objectives & Code Patterns](#-core-learning-objectives--code-patterns)
  - [1. Model Integration & Multi-Provider Setup](#1-model-integration--multi-provider-setup)
  - [2. Structured Output Parsing](#2-structured-output-parsing)
  - [3. Custom Summarization Middleware](#3-custom-summarization-middleware)
  - [4. Human-In-The-Loop Middleware](#4-human-in-the-loop-middleware)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 Quickstart & Setup Guide](#-quickstart--setup-guide)
- [🔒 Security & Key Management](#-security--key-management)

---

## 📂 Repository Structure

The core codebase consists of 6 developmental notebooks detailing different layers of the LangChain/LangGraph ecosystem:

```
updatedlangchain/
├── 1-langchainintro.ipynb     # Basics of agent factory patterns and tools
├── 2-modelintegration.ipynb   # Swapping and configuring various LLM providers
├── 3-tools.ipynb              # Creating custom python tools and tool binding
├── 4-messages.ipynb           # Managing state, prompts, and conversational history
├── 5-structured-Output.ipynb  # Enforcing Pydantic schemas on model outputs
└── 6-middleware.ipynb         # Custom summarization and human approval layers
```

---

## 🧠 Core Learning Objectives & Code Patterns

### 1. Model Integration & Multi-Provider Setup
Demonstrates how to decouple application logic from the underlying model provider, allowing seamless switching between models based on speed, cost, or utility:

```python
# Swapping between providers with unified LangChain abstractions
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_groq import ChatGroq

# Using Groq Llama 3.3 for ultra-fast structured reasoning
llm_groq = ChatGroq(model="llama-3.3-70b-versatile")

# Using Google Gemini for large context windows
llm_gemini = ChatGoogleGenerativeAI(model="gemini-1.5-flash")
```

### 2. Structured Output Enforcing
Illustrates how to enforce type safety and strict schema output structures from LLMs. Essential for extracting reliable metadata or preparing model output for database injection:

```python
from pydantic import BaseModel, Field

class ContactInfo(BaseModel):
    """Schema for contact extraction."""
    name: str = Field(description="Full name of the person")
    email: str = Field(description="Email address")
    phone: str = Field(description="Phone number")

# Enforcing schema at agent/model boundaries
agent = create_agent(
    model=llm,
    response_format=ContactInfo
)
```

### 3. Custom Summarization Middleware
Shows how to design custom state interceptors that run between conversational turns. This keeps token usage optimal by condensing older message history once predefined thresholds (e.g., token limits) are exceeded:

```python
from langchain.agents.middleware import SummarizationMiddleware

middleware = SummarizationMiddleware(
    model=llm,
    trigger=("fraction", 0.005),  # Triggers when context reaches 0.5% threshold
    keep=("fraction", 0.002)      # Condenses older history, leaving top 0.2% active
)
```

### 4. Human-In-The-Loop (HITL) Middleware
Exposes standard human authorization gates on dangerous tool actions (e.g., sending emails or database writes). The state graph pauses execution via an `interrupt` when a targeted tool is called, awaiting external manual approval to resume:

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware

middleware = HumanInTheLoopMiddleware(
    interrupt_on={
        "send_email_tool": {
            "allowed_decisions": ["approve", "edit", "reject"]
        }
    }
)
```

---

## 🛠️ Tech Stack

- **Orchestrator**: LangChain Core, LangGraph (checkpointing, state memory)
- **Providers**: `langchain-google-genai` (Gemini API), `langchain-groq` (Llama API)
- **Validation**: Pydantic v2
- **Runtime Environment**: Python virtual environments (`.venv`), Jupyter

---

## 🚀 Quickstart & Setup Guide (Using `uv`)

This workspace is managed using [uv](https://github.com/astral-sh/uv), a fast Python package installer and resolver.

### 1. Clone the Repo
```bash
git clone https://github.com/yourusername/LangchainUpdated.git
cd LangchainUpdated
```

### 2. Configure API Credentials
Create your `.env` file from the example template:
```bash
cp .env.example .env
```
Open `.env` and fill in your keys:
```env
GOOGLE_API_KEY=your_gemini_key_here
GROQ_API_KEY=your_groq_key_here
```

### 3. Sync & Launch Notebooks
Because the project was initialized using `uv init` (`pyproject.toml` and `uv.lock` are configured), you can run the notebook in a single command. `uv` will automatically create the virtual environment and install all dependencies:
```bash
uv run jupyter notebook
```
*(Alternatively, if you prefer to sync manually first, you can run `uv sync` to create the `.venv` and install all packages).*

---

## 🔒 Security & Key Management
> [!WARNING]
> This project uses `.env` files for local credential loading. Do **NOT** remove `.env` from `.gitignore` or push actual API keys to GitHub. Always use `.env.example` as a template for public contributions.
