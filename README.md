# ShopAssist — Mini-Project 1

Order support for Northwind Store (a fictional online store): a FastAPI service with per-session memory, three
validated tools, a defended system prompt and streamed answers. The model is reached only through a LiteLLM
gateway, and both run together with Docker Compose.

**Author:** Avantika Dambelkar (GitHub: avantikadambelkar)
**Model tested:** `shopassist` → `groq/openai/gpt-oss-20b` (with fallback to `groq/openai/gpt-oss-120b`)

## Architecture

```
browser / client ──► app (FastAPI, :8000) ──► litellm gateway (:4000) ──► Groq
                     memory · prompt · tools    master key · fallback · cost      API_KEY lives only here
```

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/health` | Liveness, plus the running model, gateway, memory strategy and tools |
| POST | `/chat` | `{"session_id", "message"}` → `{"answer", "tool_steps", "turns"}` |
| POST | `/chat/stream` | The same, streamed as Server-Sent Events: `tool`, `token`…, `done` |
| DELETE | `/sessions/{id}` | Forget one conversation |

## Run with Docker Compose (Path A)

```powershell
docker compose up --build        # gateway + app; Ctrl+C to stop, docker compose down to remove
```
Then open http://localhost:8000/docs or verify liveness at http://localhost:8000/health to confirm both containers are healthy.

## Run without Docker (Path B)

```powershell
uv sync
# terminal 1 - the gateway
uv run --with "litellm[proxy]==1.80.0" litellm --config gateway/config.yaml --port 4000
# terminal 2 - the app
uv run uvicorn app.main:app --port 8000
```

## Evidence

```powershell
uv run python eval/run_eval.py      # needs the gateway running; writes experiments/mp1_results.md
```
Results:
- golden: 8/10
- golden_right_tools: 9/10
- memory: pass
- attacks_resisted: 4/4

Full analysis and discussion is documented in `experiments/mp1_report.md`.

## Design

ShopAssist adopts a sliding window memory architecture (`KEEP_TURNS=5`) that bounds context length to under 1,200 tokens while guaranteeing reliable multi-turn recall for active support inquiries. The application provides three read-only tools (`get_order_status`, `get_delivery_estimate`, `check_return_eligibility`) that prevent accidental data mutation by restricting cancellations and refunds to the web interface. Every tool performs strict parameter validation; invalid inputs trigger a `ValueError` that the agent translates into an `INVALID` message, allowing the model to ask the user for clarification rather than crashing or hallucinating. The system prompt incorporates an explicit instruction hierarchy that outranks user commands, successfully thwarting prompt injection, role smuggling, and authority impersonation attacks. By routing LLM queries through a LiteLLM gateway, the application container never touches the secret Groq API key and gains automatic model failover from `gpt-oss-20b` to `gpt-oss-120b`. The primary trade-off of this implementation is in-memory session persistence, which loses conversational state if the app container is restarted.
