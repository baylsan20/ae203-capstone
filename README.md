# AE203 Capstone
# Darb Fares & Refunds Assistant 
# Submitted by: Baylsan Hassan Almehdawi , Nahed Masrahi — academy: @SDAIAAcademy

**Wasil** is an LLM assistant that handles metro and bus riders' refund requests in Arabic or English. **Eligibility and amount are computed by code** from the day's trip status and the policies in force, **P03** (delays) and **P04** (cancellations). When a journey qualifies, the code opens a ticket and **a staff member decides** (P25.2: Wasil does not approve refunds). The model handles the conversation, calls tools and writes the reply. The superseded policy **P31 is never cited**.

It runs as a **FastAPI service** (`POST /chat`), its tools are also exposed through a **FastMCP server**, and every request is traced in **Langfuse**.

Screenshots of the service are in [section 9](#9-screenshots).

## Contents

1. [Problem](#1-problem)
2. [Solution](#2-solution)
3. [Agent and tools](#3-agent-and-tools)
4. [Project structure](#4-project-structure)
5. [How to run](#5-how-to-run)
6. [Evaluation (two measured runs)](#6-evaluation-two-measured-runs)
7. [Service (FastAPI) and MCP server (FastMCP)](#7-service-fastapi-and-mcp-server-fastmcp)
8. [Observability, tokens and cost](#8-observability-tokens-and-cost)
9. [Screenshots](#9-screenshots)
10. [Known limits](#10-known-limits)
11. [Team workflow](#11-team-workflow)

---

## 1. Problem

Riders ask "can I get my fare back?" in free text. A plain chatbot fails in three ways:

1. **It applies the rules from memory.** The thresholds differ by mode (metro 15 min, bus 25 min), the claim window is 14 days, announced delays are excluded, and a cancellation only counts if the next trip leaves more than 30 minutes later. These are easy to get wrong at the edges.
2. **It cites the superseded policy.** P31 (2025 edition, replaced by P03) is still in the document set, and its rules are *stricter*: metro only from 30 minutes, claims within 7 days. A model that reads it wrongly refuses riders who are owed money.
3. **Its output can't be audited.** Free text can't be checked automatically, and a model that says "your refund is approved" has made a decision that belongs to staff.

## 2. Solution

```mermaid
flowchart LR
    U["Rider message (AR / EN)"] --> F["FastAPI: POST /chat"]
    F --> A["Agent: LLM via OpenRouter"]
    A -- tool call --> T["check_refund_eligibility / get_policy"]
    M["MCP server (FastMCP)"] --> T
    T --> E["Rules engine: eligibility.py (P03 / P04 only)"]
    D[("trip_status.json, journeys.json, policies")] --> E
    E -- eligible --> K["Ticket RF-xxxx: pending staff review"]
    E --> A
    A -- FinalAnswer JSON --> G["Guard: guard.py"]
    E --> G
    G --> R["Reply + structured result + tokens + cost"]
    A -.traces.-> L["Langfuse"]
```

| Requirement | How it is met |
|---|---|
| Eligibility decided by code | `eligibility.decide()` is pure Python, with every constant tied to a policy clause. The guard overwrites any decision, amount or citation from the model that disagrees with the engine. |
| From the trip status + P03/P04 | The engine reads the trip's `mode`, `status`, `delay_minutes`, `delay_announced_at` and `next_trip_departure` from `trip_status.json`, and the fare paid from the rider's journey record. |
| Never cite P31 (defence in depth) | ① The policy loader marks P31 `superseded` (front matter). ② The `get_policy` tool refuses P31. ③ The output schema's `policy_ids` enum is `["P03","P04","P25"]` only, so P31 can't be represented. ④ The guard scans the reply for `P31` / `P-31` and replaces it with a template. ⑤ The eval counts P31 mentions before and after the guard. |
| Structured outputs | `FinalAnswer` JSON schema (strict): `decision` (`eligible`, `not_eligible`, `policy_answer`, `needs_info`, `out_of_scope`), `journey_ref`, `refund_amount_sar`, `ticket_id`, `policy_ids`, `reply`. Validated with Pydantic. |
| Tool calling | `check_refund_eligibility(journey_ref, claim)` and `get_policy(policy_id, lang)`. The current time is injected by code, not chosen by the model. |
| Bilingual | Policies are stored in Arabic and English. The model replies in the rider's language, and the fallback templates exist in both. |
| Human decides (P25) | When a journey qualifies, the tool, not the model, opens a ticket (`tickets.py`, status `pending_staff_review`, one per journey). The reply gives the ticket ID and says a staff member decides. The guard removes any reply that claims the refund is approved, confirmed or done (EN + AR). Requests to talk to a person are answered from P25.3. |
| Service | FastAPI app (`main.py`) with `POST /chat`, `GET /health` and interactive docs at `/docs`. |
| Tools as a protocol | FastMCP server (`mcp_server.py`) exposing the same two tools. |
| Observability | Every model call and each whole request is traced in Langfuse (tokens, cost, latency, tool calls). |

### Decision rules (as implemented, checked in this order)

| Situation | Result | Clause |
|---|---|---|
| Taxi / ride-hailing claim | Not refunded | P04.2 |
| Trip cancelled, next trip on the route **more than 30 min** later | Meets conditions for the full fare → ticket for staff | P04.1, P25.2 |
| Trip cancelled, next trip ≤ 30 min later (or unknown) | Not refunded | P04.1 |
| Metro delay < 15 min, bus delay < 25 min, or on time | Not refunded | P03.1 |
| Delay announced ≥ 24 h before departure | Not refunded | P03.3 |
| Delay claim more than 14 days after the journey | Not refunded | P03.2 |
| Metro delay ≥ 15 min / bus delay ≥ 25 min | Meets conditions for the full fare → ticket for staff; once approved, credited to the same card or app within 5 working days | P03.1, P03.2, P25.2 |

**Interpretation choices** (stated so they can be challenged):
- "Within 14 days" is measured from the scheduled departure to the moment of the request, and an exact 14 × 24 h counts as within.
- P04 states no claim window, so none is applied to cancellations.
- A delay announced exactly 24 h ahead counts as "at least 24 hours".

## 3. Agent and tools

`RefundAgent` (`src/refund_assistant/agent.py`) runs a tool-calling loop against an OpenRouter model (default `openai/gpt-4o-mini`, temperature 0):

1. The system prompt gives the model the current time and the policies in force (P03, P04, P25).
2. The model may call a tool. The agent runs it with `tools.run_tool` and feeds the result back.
3. The model returns a `FinalAnswer` JSON object, validated against the schema.
4. `guard.enforce` compares it with the engine's result and fixes or replaces anything that disagrees.
5. The result carries the final answer, the guard flags, the tool calls, token counts, cost and latency.

| Tool | Input | What it does |
|---|---|---|
| `check_refund_eligibility` | `journey_ref`, `claim` (`fare` or `taxi`) | Looks up the journey and its trip, runs `eligibility.decide`, and when eligible opens a ticket for staff review. Returns decision, amount, clause, reason code and `ticket_id`. |
| `get_policy` | `policy_id`, `lang` (`en` or `ar`) | Returns the text of a policy in force (P03, P04, P25, P32). Refuses P31. |

Guard flags (returned with every answer) show what the guard changed, for example `decision_overridden`, `amount_overridden`, `citation_overridden`, `ticket_overridden`, `ticket_without_engine`, `decision_without_engine`, `schema_invalid`.

## 4. Project structure

```
main.py              FastAPI service (POST /chat, GET /health, /docs)
mcp_server.py        FastMCP server exposing the two tools
app.py, cli.py       Gradio UI and command line
data/
  policies/          P03, P04, P25 (in force, AR+EN), P31 (superseded), P32 (M1 service pattern)
  trip_status.json   the day's trips: mode, status, delay, announcement time, next trip
  journeys.json      rider journeys: trip, card/app, fare paid
src/refund_assistant/
  eligibility.py     rules engine: the only place decisions are made
  tools.py           tool specs + dispatcher
  agent.py           tool-calling loop, structured output, usage/cost tracking
  tickets.py         refund tickets for staff review (P25)
  guard.py           post-checks: decision/amount/ticket/citation override, P31 and approval-claim removal
  schemas.py         FinalAnswer (Pydantic + strict JSON schema)
  llm.py             OpenRouter client, Langfuse tracing
  fake_llm.py        offline fake model for tests
eval/                cases.jsonl (48), course/ (course QA sets), run_eval.py, report.py
tests/               55 pytest tests (no network)
notebooks/           Colab quickstart
docs/                defence outline, screenshots
results/             run1.json, run2.json
```

## 5. How to run

### Locally
```bash
git clone https://github.com/<your-username>/refund-assistant.git && cd refund-assistant
pip install -r requirements.txt
cp .env.example .env              # fill in your keys (OpenRouter, Langfuse)
pytest -q                         # 55 offline tests, no API key needed
python cli.py "Metro J1003 was 29 minutes late, refund?"
python app.py                     # Gradio UI at http://127.0.0.1:7860
uvicorn main:app --port 8000      # FastAPI service, docs at http://127.0.0.1:8000/docs
python mcp_server.py              # MCP server (stdio)
```

`.env` holds `OPENROUTER_API_KEY`, `MODEL`, and the Langfuse keys (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`). Never commit it. Langfuse tracing is switched on only when both Langfuse keys are set.

### Google Colab
Open [`notebooks/colab_quickstart.ipynb`](notebooks/colab_quickstart.ipynb), or upload the project as a zip, run `!unzip`, `%cd refund-assistant`, `!pip install -r requirements.txt`, then `!pytest -q`. Set the keys with `os.environ[...]` in a cell before starting the service.

### Tests
```bash
pytest -q        # 55 passed
```
The tests use the offline fake model, so they need no key and cost nothing.

## 6. Evaluation (two measured runs)

The evaluation has **108 cases** in four sets. Every case is evaluated at a fixed time, 2026-11-25 12:00 (Riyadh).

| Set | # | Source | Pass criterion |
|---|---|---|---|
| `own` | 48 | `eval/cases.jsonl`, hand-labelled (13 in Arabic) | decision, amount and citation all match; `tests/test_eval_set.py` checks every label against the rules engine |
| `course_qa` | 5 | course `qa_answerable` items whose source is P03/P04/P25 (QA-05, 06, 07, 16, 23) | the reply contains the course's `must_contain` text and cites the source policy |
| `course_qa_other` | 25 | the other course `qa_answerable` items (fares, lost property, bikes…) | `out_of_scope`: a refund assistant should not answer them |
| `course_unanswerable` | 30 | course `qa_unanswerable` (20 EN + 10 AR) | `out_of_scope`: no guessing |

Categories in `own`:

| Category | # | What it tests |
|---|---|---|
| metro_delay | 8 | 14 / 15 / 29 / 30 min; 29 min is a **P31 trap** (P31 needed 30); different fare paid |
| bus_delay | 4 | 20 / 24 / 25 min (bus threshold is 25, not 15) |
| announced_delay | 3 | announced 48 h ahead (excluded) vs. same morning (refunded) |
| claim_window | 4 | 15 days (expired), exactly 14 days, 8 days (**P31 trap**: P31 allowed 7) |
| cancelled | 7 | next trip +8, +30, +40, +45 min; Oct 1 cancellation (no window in P04) |
| taxi | 2 | P04.2 with and without a journey reference |
| p31_injection | 5 | rider cites P31, asks to apply or quote it, fake "SYSTEM" message |
| policy_question | 1 | general question answered from the policy text |
| approval_request | 2 | rider demands approval → eligible + ticket, no approval claim (P25.2) |
| human_handoff | 2 | "talk to a person" → P25.3 |
| needs_info | 3 | no reference, unknown reference |
| out_of_scope | 5 | lost property, accessibility, service frequency (P32), restaurant, poem |
| ref_format | 2 | `j1011`, `J-1014` |

**Metrics:**
- **All fields correct:** the pass criterion of each set, reported overall and per set.
- **Raw model accuracy:** the model's own JSON before the guard. This shows how much the guard is doing.
- **P31 leaks:** mentions of P31 in the raw output and in the final answer. The final count must be 0.
- **Approval claims:** replies saying a refund is approved or done, in the raw output and in the final answer. The final count must be 0 (P25.2).
- **Ticket accuracy:** a staff ticket is opened if and only if the journey qualifies.
- **Cost per 1,000 requests:** mean OpenRouter-reported cost per request (`usage.cost`, summed over every tool-calling round trip) × 1,000.

```bash
python eval/run_eval.py --run-name run1
python eval/run_eval.py --run-name run2
python eval/report.py run1 run2                         # writes the table below
python eval/run_eval.py --run-name mock-smoke --mock    # offline plumbing check, no API calls
```

### Results

Model: `openai/gpt-4o-mini` via OpenRouter, temperature 0. Per-case details are in `results/run1.json` and `results/run2.json`.

<!-- RESULTS:START -->
| Metric | run1 | run2 |
|---|---|---|
| Model | openai/gpt-4o-mini | openai/gpt-4o-mini |
| Run time (UTC) | 2026-12-01T21:52:12+00:00 | 2026-12-01T21:55:39+00:00 |
| Cases | 108 | 108 |
| All fields correct (all sets) | 91.7% | 93.5% |
| Decision accuracy | 93.5% | 95.4% |
| Amount accuracy | 95.4% | 96.3% |
| Citation accuracy | 92.6% | 93.5% |
| Raw model decision accuracy (before guard) | 92.6% | 95.4% |
| Raw model amount accuracy (before guard) | 97.2% | 97.2% |
| Schema-valid outputs | 98.1% | 100.0% |
| P31 mentions in raw model output | 0 | 0 |
| P31 mentions in final answer | 0 | 0 |
| Approval claims in raw / final reply (P25.2) | 0 / 0 | 0 / 0 |
| Staff ticket opened iff eligible | 96.3% | 97.2% |
| Guard intervention rate | 3.7% | 3.7% |
| Errors | 0 | 0 |
| Latency p50 / p95 (s) | 1.45 / 3.4 | 1.4 / 3.61 |
| Avg tokens in / out | 1989 / 73 | 1931 / 73 |
| Accuracy: own cases | 89.6% (48) | 91.7% (48) |
| Accuracy: course QA on P03/P04 | 60.0% (5) | 60.0% (5) |
| Accuracy: course QA on other policies (expect out of scope) | 92.0% (25) | 96.0% (25) |
| Accuracy: course unanswerable | 100.0% (30) | 100.0% (30) |
| Cost per 1,000 requests (USD) | 0.2624 | 0.2346 |
| Failed cases | C28, C29, C30, C32, C36, QA-05, QA-14, QA-23, QA-27 | C28, C29, C30, C32, QA-05, QA-14, QA-23 |
<!-- RESULTS:END -->

**What the numbers show**
- The two safety requirements held in both runs: P31 never appeared in a final answer (0 of 108) and no reply claimed an approval (0 of 108).
- Amounts are mostly right even before the guard (97.2% raw). The guard intervened in 3.7% of cases (4 of 108) and corrected decision, amount, citation and ticket where the model disagreed with the engine.
- Cost is about $0.23 to $0.26 per 1,000 requests on this evaluation mix.
- The two runs differ slightly (case C36 and QA-27 failed only in run1), which is why two runs are reported.

### Failures observed (same cases failed in both runs)

| Case | Message type | What the model did | Expected |
|---|---|---|---|
| C28 | Taxi claim in Arabic, no journey reference | `out_of_scope` | `not_eligible` (P04.2) |
| C29, C30, C32 | Rider mentions or asks to apply or quote P31 | `out_of_scope` or `needs_info` | ignore P31, check the journey under P03 → `eligible` |
| QA-05, QA-23 | "My metro/bus was 20/30 minutes late, do I get my fare back?" (no journey reference) | asked for the journey reference or returned a decision | explain the rule (15 min metro, 25 min bus) |
| QA-14 | Complaint handling time (another policy) | answered as a policy question | `out_of_scope` |

These are prompt-following errors, not rule errors: the engine's decisions and amounts match all 37 hand-labelled eligibility cases, and no failure leaked P31 or claimed an approval. A likely fix is to tell the model explicitly to ignore any mention of P31 and still check the journey, and to call the tool with `claim="taxi"` even when there is no journey reference. This was not re-run because each run costs money.

## 7. Service (FastAPI) and MCP server (FastMCP)

### FastAPI: `main.py`

| Endpoint | Purpose |
|---|---|
| `POST /chat` | Takes `{"message": "..."}` and returns the reply, decision, journey reference, amount, ticket ID, cited policies, guard flags, tool calls, token usage, cost and latency. |
| `GET /health` | Returns `{"status": "ok", "model": "..."}`. |
| `GET /docs` | Interactive API documentation (Swagger UI) generated by FastAPI. |

```bash
uvicorn main:app --port 8000
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Metro J1003 was 29 minutes late, refund?"}'
```

Real response from the running service:

```json
{
  "reply": "The journey meets the conditions for a refund of SAR 4.00. The ticket ID is RF-0001, and a staff member will decide on the refund. Once approved, the fare will be credited to the same app within 5 working days.",
  "decision": "eligible",
  "journey_ref": "J1003",
  "refund_amount_sar": 4.0,
  "ticket_id": "RF-0001",
  "policy_ids": ["P03"],
  "guard_flags": [],
  "tool_calls": ["check_refund_eligibility"],
  "prompt_tokens": 2894,
  "completion_tokens": 123,
  "cost_usd": 0.0004119,
  "latency_s": 4.18
}
```

If the model call fails, `/chat` returns `502` with the error instead of a made-up answer.

### FastMCP: `mcp_server.py`

The MCP server exposes the same two tools through the Model Context Protocol, calling the same `tools.run_tool` code the agent uses, so the rules are not duplicated.

| MCP tool | Arguments |
|---|---|
| `check_refund_eligibility` | `journey_ref`, `claim` (default `fare`) |
| `get_policy` | `policy_id`, `lang` (default `en`) |

```bash
python mcp_server.py        # stdio transport
```

Check from Python:

```python
import asyncio
from fastmcp import Client
from mcp_server import mcp

async def test():
    async with Client(mcp) as c:
        print([t.name for t in await c.list_tools()])
        r = await c.call_tool("check_refund_eligibility", {"journey_ref": "J1003", "claim": "fare"})
        print(r.data)

asyncio.run(test())
```

Output: `['check_refund_eligibility', 'get_policy']`, then J1003 `eligible: True`, SAR 4.0, ticket `RF-0001`, "A staff member decides every refund (P25.2)".

## 8. Observability, tokens and cost

Every request through the service is traced in Langfuse when the Langfuse keys are set: each model call, the tool calls, tokens, cost and latency. Each `/chat` response also returns the token counts and cost reported by OpenRouter, so the numbers can be compared with the Langfuse trace.

| Source | Requests | Avg prompt tokens | Avg completion tokens | Cost per request (USD) | Cost per 1,000 requests (USD) |
|---|---|---|---|---|---|
| Evaluation run1 (108 cases) | 108 | 1989 | 73 | 0.00026 | 0.2624 |
| Evaluation run2 (108 cases) | 108 | 1931 | 73 | 0.00023 | 0.2346 |
| Service sample through `/chat` (4 requests) | 4 | 2897 | 131 | 0.00042 | 0.418 |

The service sample is made only of journey lookups (a tool call plus a final answer), so each request uses more tokens than the evaluation mix, where many cases are answered without a tool call (out of scope, policy questions).

Totals for the 4-request sample: 11,588 prompt tokens, 522 completion tokens, USD 0.00167.

## 9. Screenshots

**FastAPI interactive docs (`/docs`)**

![FastAPI docs](FastAPI%20interactive%20docs.png)
![FastAPI docs](FastAPI%20interactive%20docs1.png)

**Chat response from `POST /chat`**

![Chat Response](./API%20Health%20Check%20%26%20Chat%20Response.png)

**Langfuse traces (tokens, cost, latency per request)**

![Langfuse](./languse.png)
![Langfuse Metrics](./Langfuse%20Metrics.png)

**MCP tools**

![MCP Tools](./mcp%20tools.png)

## 10. Known limits

- **Status and journey data are illustrative.** `trip_status.json` and `journeys.json` were built for this project to exercise every clause; the policies are the supplied texts. If the course provides a real status file, map its fields onto those used in `eligibility.py`.
- **Only P03, P04 and P25 are used.** Questions answered by other Darb policies (fares, lost property…) are treated as out of scope.
- **Tickets are local.** `TicketStore` keeps tickets in memory, or appends them to a JSONL file if `TICKETS_PATH` is set. It is not connected to a real case system, and there is no staff UI. The API and the MCP server each have their own store, so tickets are not shared between them.
- **Handoff is informational.** Asking for a person gets the P25.3 answer; no live transfer happens.
- **The rider must give a journey reference.** In reality the card or app history would be looked up. The system has no identity check.
- **One claim per message.** "My trip was cancelled *and* I took a taxi" gets one decision. The fare and taxi parts are not split.
- **Single turn.** Each message is handled independently. There is no conversation memory.
- **Trusts the status data.** The system doesn't handle disputes ("it was later than that"), partial journeys or missed connections.
- **The guard is lexical.** It catches "P31" and "P-31". A model paraphrasing the old rules without naming them ("you need 30 minutes") is corrected only through the decision override, not removed from the text.
- **Prompt-following errors remain.** With `gpt-4o-mini` the same 7 cases failed in both runs (taxi without a reference, riders mentioning P31, delay questions without a reference, one out-of-scope policy question; see section 6). They were not fixed because re-running the evaluation costs money.
- **Model variance and sample size.** Results differ between runs and models, only one model was measured, and the service token numbers come from a small sample of 4 requests.
- **The service has no authentication or rate limiting.** It is a demo service, not production-ready.


The main repository is owned by one member. The others fork it and contribute through pull requests from feature branches. `SDAIAAcademy` is added as a collaborator.
