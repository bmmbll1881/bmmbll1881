# Leo | Agent Engineering, RAG, and Model Post-Training

I build multi-turn agents and document QA systems that trace answers back to source evidence. My work also includes post-training small language models for tool use with supervised fine-tuning and preference optimization. I use fault injection and reproducible evaluations to check how these systems behave when plans fail or evidence is incomplete.

## Featured work

### LocalLife | Local Dining Decision Agent

A multi-turn assistant that compares nearby venues using budget, party size, reviews, and discount rules.

- The default LangGraph pipeline runs a fixed sequence from venue discovery to result validation. Supervisor and model-planner modes are available for comparison. The planner can only reorder review evidence and discount estimation.
- Six read-only tools share call and time budgets. MySQL stores conversation turns and idempotency receipts. In fixed-fixture HTTP tests, planner failures used the default Supervisor order, matched baseline business results, and stored the turn once.
- Recorded local checks passed across business regression (111/111), agent decisions (30/30), and permissions and safety (20/20).

### Youju | Traceable Document QA

Answers questions about policies, business reports, and contracts with source excerpts, file locations, and a run ID for retrieving the recorded answer and evidence.

- Weighted reciprocal rank fusion combines pgvector and Chinese BM25. Parent-child chunking preserves context around matching passages.
- Checks citations, numerical claims, and answer completeness. Insufficient evidence and incomplete answers return a refusal reason and a run ID. Cache hits also produce their own run records.
- A failed embedding update leaves the previous document version available. A local fault-injection demo verified an uncached query against that version using real PostgreSQL and Redis with deterministic model substitutes.

### VERP | Shopping Agent Post-Training

Post-trains Qwen3.5-2B for multi-constraint shopping tasks in ShopSimulator v2.1, which contains 23,421 products.

- Trains the SFT-669 baseline with LoRA on teacher trajectories, computing logits and loss only for assistant action tokens to fit 8,192-token contexts. On the frozen 200-task evaluation, SFT-669 achieved 127/200 strict successes and a mean reward of 0.4796.
- Initializes step-level DPO from SFT-669. Preference pairs branch at the first differing tool call and are checked by replaying both trajectories to their final outcomes.
- On the frozen 200-task paired evaluation, DPO-v1 raised mean reward from 0.4796 to 0.5202. Strict successes rose from 127 to 131 out of 200 (McNemar p = 0.219).
- An online GRPO comparison reached 129/200 strict successes and a mean reward of 0.4955. DPO-v1 remained the selected model.


## Additional projects

| Project | What it demonstrates |
| --- | --- |
| **Lab Management System** | Full-stack laboratory and equipment reservations with a React/Vite interface, FastAPI, SQLAlchemy, MySQL, and service-backed LangChain tools. |
| **Text ReAct Agent** | A ReAct loop with structured tool dispatch, MCP tool integration, and file operations restricted to an allowlisted workspace. |
| **Traceable RAG** | A reproducible LangGraph prototype for evidence gating, retrieval retries, extractive answers, citation checks, and failure attribution. |
| **NSC Layer-Order Tilt Scoring Framework** | A CPU-only study of layer order in neural architecture ranking, with pinned benchmark inputs, baseline comparisons, and reproducible ranking and selection experiments. |

Project summaries are public. Source access for private repositories is restricted.

## Engineering focus

**Agent systems** · LangGraph · Supervisor orchestration · structured tool calls · MCP · multi-turn state · fault injection · offline evaluation

**Backend and retrieval** · Python · FastAPI · SQLAlchemy · MySQL · PostgreSQL · Redis · pgvector · BM25 · pytest

LocalLife uses MCP to query Youju and retrieve the corresponding evidence and run records. Backend and evaluation workflows have been verified locally.
