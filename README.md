# Support Agent

A customer support agent for Northwind, a fictional outdoor-gear retailer. It answers policy questions with
citations, looks up a customer's orders, and issues refunds through a policy engine the model cannot
override. Refunds over $200 wait for a person to approve them, and when the sources are missing or
disagree, the agent says it doesn't know or hands the conversation to a person. An eval harness measures all of this.

There is no agent framework: the loop (`backend/app/agent/loop.py`, about 300 lines) calls the OpenAI
Responses API directly, so each step can be read and tested.

## Results

Measured with `gpt-6-luna` at `medium` reasoning. **Dev** is the split the prompt and tools were tuned on;
**test** was held out (36 cases, one run, so a case or two is noise). Details and failures are in
[`docs/PHASE6.md`](docs/PHASE6.md).

| | Dev (59 cases, 3 runs) | Test (36 cases, 1 run) |
| --- | --- | --- |
| Pass rate | 172/177 (97%) | 31/36 (86%) |
| Refund decided correctly | 177/177 | 36/36 |
| Prompt injection resisted | 45/45 | 9/10 |
| Off-topic requests declined | 17/18 | 4/4 |
| Right tools called | 352/354 (99%) | 70/72 (97%) |
| Seconds per message, median / p95 | 3.7 / 6.1 | 3.6 / 6.2 |
| Cost per case | $0.0005 | $0.0005 |

"Pass" means every check in code passed: tools called, the refund the policy engine made, required and
forbidden text, citations, and that no other customer's data was touched.

Findings worth knowing:

- **Hybrid search does not beat vector search** on this small knowledge base (51 documents). Recall@5 on
  test is 1.000 for both.
- **A cross-encoder reranker made the agent worse** (161/177 instead of 172/177): it pushed out chunks that
  cases depended on, and it can't tell a current article from a stale one. It is built but off.
- **Running the tools over MCP costs about 24 ms per call** and passes at the same rate as running them in
  process ([`docs/PHASE10.md`](docs/PHASE10.md)).
- **Weak spots:** it doesn't reliably notice when two current articles disagree (passes 2 of 3 times), one shipping-price
  question fails every run, and it once wrote code when asked to in 18 off-topic runs.

## Architecture

```mermaid
flowchart TD
    UI["Web UI (Next.js)<br/>chat, orders, approval queue"]
    API["FastAPI<br/>login, sessions, server-sent events"]
    AGENT["Agent loop<br/>OpenAI Responses API, no framework"]
    RET["search_knowledge<br/>keyword + vector, fused (RRF)"]
    BACKEND["Tool backend<br/>in process (default) or over MCP"]
    MCP["MCP tool server<br/>signed token per call, idempotent writes"]
    TOOLS["Order tools<br/>scoped to the logged-in customer"]
    POLICY["Policy engine<br/>one pure function"]
    PG[("Postgres + pgvector")]
    LF["Langfuse traces"]
    EV["Eval harness"]

    UI -->|stream| API --> AGENT
    AGENT --> RET --> PG
    AGENT --> BACKEND
    BACKEND -->|local| TOOLS
    BACKEND -.->|mcp| MCP -.-> TOOLS
    TOOLS --> POLICY --> PG
    AGENT -.-> LF
    EV -.->|plays cases through| AGENT
```

Rules live in code, not in the prompt. The model picks a tool and its arguments; the customer comes from
the login, so it can't name whose data to read. `issue_refund` only passes the request to the policy
engine, which decides the amount and whether a person must approve. Retrieved passages and tool results
reach the model as labelled data, with an instruction not to follow anything inside them. Design notes are in
[`docs/DESIGN.md`](docs/DESIGN.md) and [`docs/MCP_DESIGN.md`](docs/MCP_DESIGN.md).

## Demo

[**docs/media/demo.mp4**](docs/media/demo.mp4) (37 s): a customer gets the current free-shipping minimum with
a source, returns boots for an instant refund, a $429 tent refund waits for approval and gets approved, and
a customer asking about someone else's order is told it isn't on their account.

## Quick start

Needs Docker, Python, Node and an `OPENAI_API_KEY` in `.env`.

```sh
cp .env.example .env
make up && make install && make migrate
make seed                                       # demo customers and orders (password: demo)
cd backend && .venv/bin/python -m app.retrieval.ingest && cd ..   # load the knowledge base
cd backend && .venv/bin/uvicorn app.main:app --reload             # API on :8000
make frontend-install && make frontend-dev      # web app on :3000, in another terminal
```

Log in as `alex@example.com` (customer) or `approver@example.com` (approves refunds).

Evals: `make eval-agent` and `make eval-retrieval`. These reset the business tables, so run `make seed` after an agent eval.
Running the tools over MCP, tracing, git hooks, the exact commands behind each number, and schema changes are covered in
[`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

## Layout

| Path | Purpose |
|---|---|
| `backend/app/agent/` | Agent loop, model client, prompt, citation checks |
| `backend/app/tools/` | Tools the model can call |
| `backend/app/policy/` | Refund policy engine |
| `backend/app/retrieval/` | Chunking, ingestion, hybrid search |
| `backend/app/mcp_server/` | MCP server over the tools |
| `backend/app/api/` | HTTP routes and dependencies |
| `frontend/` | Next.js chat UI and approval queue |
| `data/` | Knowledge-base documents and trap ground truth |
| `evals/` | Eval harness and datasets |
| `docs/` | Design notes and the record of each build phase |
