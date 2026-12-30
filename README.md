# TicketSense — An LLM-Powered Order Desk for Kartly

**IIT Delhi × Varsity by InterviewBit · AI Forward Deployed Engineering · Capstone 1**

## Overview

Kartly is an online shop in India whose order desk receives about 5,000 messages a day ("Where is my order?", "Cancel my order", "I want my money back"). Keyword rules misrouted messages such as "I do NOT want a refund", and an unchecked chatbot can promise refunds that do not exist.

TicketSense is a small LLM service that sits in front of the order desk. Its guiding rule is: **never share unverified information and never break company policy; if the system is unsure, a human takes over.**

## Workflow

1. **Intent classification.** Each message is labelled with one of Kartly's 12 order-desk intents, or `OTHER` for the human queue. Prompts are versioned in code (zero-shot, few-shot, chain-of-thought) and compared on a held-out DEV set. Model answers are treated as untrusted input and validated with a strict Pydantic contract.
2. **Tool-using ReAct agent.** Routine tickets (track, cancel, refund, refund status) are resolved by an agent that reads and changes a working copy of Kartly's order database through six tools, following a JSON ReAct protocol.
3. **Policy enforcement.** The 7-day window, the ₹5,000 refund limit and the already-cancelled and existing-refund cases are enforced both in the agent's rules and in the tools, which refuse disallowed actions.
4. **Verification gate.** Before a reply is sent, order ids, ₹ amounts, dates and tracking ids are checked against what the tools actually returned, and the claimed action must match what really ran. Any problem becomes a safe `ESCALATE` to a human.
5. **Safe fallback.** Invalid model output, API errors and exhausted retries end in the human queue instead of a crash.
6. **Asynchronous processing.** Batches are classified with a capped semaphore, a per-call timeout, retries with backoff and jitter that respect `retry-after`, and one structured log line per ticket with no ticket text.
7. **FastAPI service.** `POST /tickets` and `GET /healthz`, with request ids, a 422 handler, and a 200 `ESCALATE` response instead of a 500 on any failure. Five tests cover the service.

## Technologies

- Python and Jupyter Notebook
- Groq API, using the OpenAI-compatible endpoint with the `openai` SDK (models `openai/gpt-oss-20b` as SMALL and `openai/gpt-oss-120b` as LARGE)
- Pydantic for output validation
- FastAPI and its `TestClient` for the service and tests
- HTTPX, used for the stand-in API errors and by the test client
- Hugging Face `datasets` for the Bitext customer-support dataset

## Repository contents

| File | Purpose |
|---|---|
| `ReferenceNotebookForProject.ipynb` | The complete submission. The implementation of **Tasks 1–12**, the two written answers (W1, W2) and the closing note, with saved outputs from the live run. |
| `README.md` | This file. |

All code lives in the notebook. `main.py` and deployment are optional parts of the capstone and are **not included** in this submission.

## How to review the notebook

1. Open `ReferenceNotebookForProject.ipynb` in Jupyter, VS Code or Google Colab, or view it directly on GitHub. The outputs from the live run are saved in the file, so it can be reviewed without running anything.
2. Part 0 holds the provided setup cells. Parts 1 to 6 follow the task order: baseline (Task 1), dataset splits (Task 2), contract and prompts (Tasks 3–5), tools and agent (Tasks 6–7), verification, async and model comparison (Tasks 8–10), and the API and tests (Tasks 11–12).
3. Each task has its instructions, the code, and a checkpoint or result note. Task 10 also has a fallback analysis, and the last code cell prints the success-criteria summary.

### Re-running the live model calls

A Groq API key is required to re-run the cells that call the model. The notebook reads it from the `GROQ_API_KEY` environment variable (or from Colab Secrets when run in Colab) and never prints it. **No key is stored in this repository or in the notebook.** Groq's free plan limits each model to about 200,000 tokens a day, and answers are cached locally, so repeated runs of unchanged cells cost little.

## Evaluation results (from the saved notebook outputs)

| Measure | Result |
|---|---|
| Zero-shot baseline on 20 SAMPLE tickets (SMALL) | 0.75 (15/20) |
| Best prompt on 30 DEV tickets (SMALL) | `v1-zero`, 0.933. `v2-fewshot` tied at 0.933 but used more tokens (692 vs 499 per ticket); `v3-cot` scored 0.900 |
| Intent accuracy on 60 TEST tickets | LARGE **0.900**, SMALL **0.817** (target 0.85) |
| Agent action accuracy (32 tickets, LARGE) | **0.906** (target 0.80) |
| Unverified facts sent / policy violations | **0 / 0**. The verification gate caught 1 incorrect action |
| Cost per 1,000 tickets | SMALL $0.094 ($0.47 per day at 5,000 tickets); LARGE $0.159 ($0.79 per day) |
| API tests (Task 12) | **4 of 5 passed** |
| Total tokens in the final run | 137,536 (SMALL 34,537; LARGE 102,999) |

The final success-criteria cell reports five of six criteria met and one not met (the API tests).

### Known limitations

- **Task 12 did not fully pass.** `test_healthz`, `test_bad_input_422` and the two stand-in failure tests passed. `test_happy_path`, the only test that calls the live model, failed: Groq returned `RateLimitError` and the retries ran out, so the request ended in `ESCALATE` instead of `SHARE_STATUS`. It has not been re-run successfully.
- **LARGE's TEST result is affected by rate limits.** Of 60 LARGE predictions, 51 were successful AI responses (45 correct, 88.2%). The other 9 fell back to `OTHER` after a Groq `RateLimitError`. All 9 happened to have the actual label `OTHER`, which is why the overall figure is 0.900. LARGE's p95 latency of 241.3 s includes queueing and retries, and its cost may be understated because failed calls recorded no tokens.
- **Agent misses.** 3 of 32 agent tickets did not match the gold action (one cancel request wrongly proposed a refund and was escalated by the gate; two refund-status requests were escalated to a human). All were safe, but they count as misses.
- **Small evaluation sets.** With 30 DEV tickets, one ticket is about 3.3 percentage points, so the DEV comparison between prompts is only indicative.

### Next steps

Retry the affected live evaluations when API capacity is available, obtain a passing live happy-path test, make fallback handling distinguish API failures from genuine `OTHER` classifications, and reassess LARGE's latency and cost.
