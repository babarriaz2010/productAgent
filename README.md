# AI Shopping Assistant with LangChain and Gemini

A Python-based shopping assistant demonstrating LLM tool calling, multi-tool selection, and conversation checkpointing using LangChain, LangGraph, and Google Gemini.

## Features

- Product lookup by name, including price, rating, and description.
- Customer review lookup, including review count and average rating.
- Two agent configurations: a product-only agent and a product-and-review agent.
- In-memory conversation checkpointing using LangGraph's `InMemorySaver` (requires a thread ID).
- Environment-based model and API key configuration.

## Technology Stack

Python 3.10+, LangChain, LangGraph, Google Gemini, python-dotenv.

## Architecture

```mermaid
flowchart TD
    U[User question] --> A[LangChain agent]
    A --> L[Gemini LLM]
    L -->|Tool call| T{Tool selection}
    T --> P[get_product]
    T --> R[get_review]
    P --> L
    R --> L
    L --> F[Final response]
    A <--> M[InMemorySaver]
```

The first agent exposes only `get_product`; the second exposes both tools. Product and review data are stored in local Python dictionaries, not an external database.

## Installation

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -U langchain langgraph langchain-google-genai python-dotenv
```

## Configuration

Create a `.env` file in the project directory:

```env
GOOGLE_API_KEY=your_google_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

Use a model available to your Google API account. Obtain an API key from [Google AI Studio](https://aistudio.google.com/apikey). Never commit the `.env` file.

Suggested `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
*.pyc
```

## Running the Project

Assuming the script is saved as `main.py`, apply the checkpoint configuration below, then run:

```bash
python main.py
```

### Required checkpoint configuration

Because both agents use `InMemorySaver`, pass a `thread_id` when invoking them. Without it, the checkpointer cannot associate messages with a conversation.

```python
def ask(question: str):
    result = agent.invoke(
        {"messages": [{"role": "user", "content": question}]},
        config={"configurable": {"thread_id": "product-session-1"}},
    )
    print(result["messages"][-1].text)


def ask2(question: str):
    result = agent2.invoke(
        {"messages": [{"role": "user", "content": question}]},
        config={"configurable": {"thread_id": "review-session-1"}},
    )
    print(result["messages"][-1].text)
```

Reuse the same thread ID with the same agent for follow-up questions. Each agent has its own checkpointer, so their histories are separate. In-memory checkpoints disappear when the process exits.

The configured Gemini model reports that it ignores `temperature`; omit that argument to avoid the warning. One LLM instance can also be reused by both agents.

## Available Tools

| Tool | Purpose | Input |
| --- | --- | --- |
| `get_product` | Retrieve product price, rating, and description | Product name |
| `get_review` | Retrieve review count and average rating | Product name |

## Sample Catalogue

| Product | Price | Product rating | Review rating | Review count |
| --- | ---: | ---: | ---: | ---: |
| Wireless headphones | 79.99 | 4.6 | 4.6 | 1,262 |
| Smart watch | 199.99 | 4.3 | 3.9 | 340 |
| Mechanical keyboard | 129.00 | 4.8 | 4.8 | 67 |
| Laptop stand | 34.99 | 4.5 | 4.5 | 781 |

Prices are numeric values in the source; no currency is explicitly defined.

## Example Queries

| Query | Expected behavior |
| --- | --- |
| Tell me about mechanical keyboard | Retrieve product details |
| How do people like smart watch? | Retrieve 340 reviews and a 3.9 rating |
| What is its price? | Resolve the previous product within the same conversation thread |
| What is the price and review count of laptop stand? | Retrieve information from both tools |
| Tell me about an iPhone | Return a product-not-found response |

These are illustrative expectations, not automated test results. Actual wording and tool selection may vary.

## Limitations and Future Improvements

- Product names require exact matches apart from capitalization; add alias handling or semantic search.
- The smart watch has inconsistent ratings across the two dictionaries; reconcile them or explicitly distinguish their sources.
- The product tool docstring promises stock information, but the catalogue does not contain stock data.
- The current prompt does not enforce domain boundaries or prevent unsupported actions such as adding items to a cart.
- Add automated tool-selection tests, conversation-memory tests, and structured tool responses.
- Introduce persistent storage and session isolation before production deployment.

## Learning Objectives

This project demonstrates how LLM agents select tools, consume tool results, generate natural-language answers, and maintain conversation state across invocations. It is an educational prototype rather than a production e-commerce platform.
