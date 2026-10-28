# Minimal local RAG + RAGAS evaluation

This repository started with a Hello World script, no API and no documents.
The included docs/sample.md and five eval/testset.json rows are **invented placeholders**.
Replace both with your actual documents and verified reference answers.

## Run the API and check

Python 3.12+, with no main application dependencies:

```sh
python main.py
# In another terminal:
python eval/run_eval.py --check
```

POST http://127.0.0.1:8000/ask with {"question":"What is the Atlas refund policy?"}.
Returns answer (string), contexts (list of strings), request_id, latency_ms, mode and usage.
Reads paragraph chunks from .md/.txt files under docs/, ranks by normalized keyword overlap,
and retrieves the top three matches. No vector database or retrieval embedding model is used.
By default, mode=extractive returns the top passage verbatim. This is a runnable retrieval
baseline, not LLM generation. Questions with no lexical matches return an empty context list.

To enable LLM generation, configure an OpenAI-compatible chat endpoint:

```sh
export RAG_LLM_BASE_URL="http://localhost:11434/v1"
export RAG_LLM_MODEL="<your-installed-model>"
# Set RAG_LLM_API_KEY only when your chosen service requires it.
python main.py
```

Other optional variables: RAG_DOCS_DIR (default docs/), RAG_TOP_K (3),
RAG_HOST (127.0.0.1), RAG_PORT (8000), RAG_TIMEOUT (120 seconds),
RAG_API_URL (evaluation target; default http://127.0.0.1:8000/ask).
Restart the API after changing environment variables; documents are read on each request.

## Choose a judge, then evaluate

No judge/model has been selected. Choose local Ollama (free), a free API tier,
or paid OpenAI/Anthropic. Judge and embedding models are independent of the API's generator.
Install only evaluation dependencies:

```sh
python -m pip install -r requirements-eval.txt
```

Set all four mandatory variables with your chosen models:

```sh
export JUDGE_PROVIDER="<ollama|openai|anthropic>"
export JUDGE_MODEL="<your-judge-model>"
export EMBEDDING_PROVIDER="<ollama|openai>"
export EMBEDDING_MODEL="<your-embedding-model>"
```

For Ollama, install/start Ollama and pull both models first. Optional JUDGE_BASE_URL
and EMBEDDING_BASE_URL default to http://localhost:11434 for Ollama.
For OpenAI or compatible services, set JUDGE_API_KEY and EMBEDDING_API_KEY;
optional JUDGE_BASE_URL and EMBEDDING_BASE_URL use the service's OpenAI-compatible
base URL (usually ending in /v1). Omitting those URLs uses OpenAI.
Free providers work here only if they offer the required compatible chat/embedding APIs.
For Anthropic, set JUDGE_API_KEY to its key; embeddings must use Ollama or an
OpenAI-compatible service with their own configuration. No API keys belong in files.

```sh
python eval/run_eval.py
python eval/run_eval.py --check
# Optional check against your own document:
python eval/run_eval.py --check --question "Your question"
```

The evaluation calls the running API sequentially, records client round-trip latency,
and scores faithfulness, answer_relevancy, context_precision and context_recall using
RAGAS. It writes eval/results.csv and prints finite-value averages with sample counts.
Failed requests/metrics are recorded and cause a nonzero exit; API responses are saved
before scoring. RAGAS telemetry and LangSmith tracing are disabled. Only the model
providers you explicitly configure receive evaluation inputs.

## Local observability

Python logging writes one JSON object per request to logs/rag.jsonl, including UTC timestamp,
request ID, question length, retrieval count, processing latency, HTTP status, token
counts when the generator supplies usage, and errors. The request ID is also returned in
X-Request-ID. Token counts are null for extraction; they are never estimated.

This is a local development server. Markdown/text input only; no PDF parsing, hosted
monitoring, background scheduler, vector indexing, or production server is included.

# rag_eval
