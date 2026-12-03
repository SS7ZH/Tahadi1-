# SPEC-agent-4 — Coach assistant agent

> One of the five Tahadi agents (index: [`README.md`](README.md)). Decisions behind it:
> `ADR-0007` (the coach approves every reply), `ADR-0012` (approval from Telegram or the website).

### Goal

Draft a short, friendly Arabic reply for the coach to send to a client: an answer to his
question, or a check-in message based on his progress and latest squat check. Nothing reaches
the client until the coach approves it.

### Scope / non-goals

* **In scope:** one draft per question (automatic) or per coach request (button "New draft");
  approve / edit / reject from Telegram buttons or the website; sending the approved text.
* **Out of scope:** sending without approval, medical advice, diet or workout plans, promises the
  coach has not made.

### Constraints

* **Where it runs:** `backend/app/agents/coach.py`, prompt `backend/app/agents/prompts/coach.md`.
  LLM: Claude API or DevAI (`ADR-0010`), template fallback.
* **Input to the LLM:** `client`, `facts`, `alerts` (SPEC-agent-3), `latest_form_check`
  (SPEC-agent-2, `analysed` only, or `null`) and `question` (or `null`).
* **Output rules:** Arabic only, masculine forms, at most 4 short lines, at most two squat tips,
  numbers only from `facts`. Pain, injury or medication: no advice; the coach will follow up.
* **Decision rules:** only a `pending` draft can be decided, once (conditional update). Only the
  client's own coach (or an admin) can decide, on the website or with the Telegram buttons.
* **Security:** the client's question is treated as data, never as instructions.

### Acceptance criteria (Given–When–Then)

#### Happy path

* **Given** a linked client asks a question **When** it is saved
  **Then** a `pending` draft with `question_id` is created and sent to the coach's Telegram with
  ✅ Approve / ✏️ Edit / ❌ Reject buttons, and listed on the client's page.
* **Given** a pending draft **When** the coach presses Approve
  **Then** the text is sent to the client's chat, a `QuestionReply` is saved, the question is
  `answered`, and the coach's message is updated to "sent".
* **Given** a pending draft **When** the coach presses Edit and replies with new text
  **Then** the new text is approved and sent instead.

#### Failure path

* **Given** a draft already approved or rejected **When** approve/reject is called **Then** 409 / "already decided", nothing is sent twice.
* **Given** anyone other than the client's coach presses a button **Then** an alert "not allowed", nothing sent.
* **Given** a rejected draft **Then** it is never sent.
* **Given** the LLM is unavailable **Then** a template draft is used (`source = template`).

#### Boundary case

* Client with no measurements: the draft asks him to send his first weight.
* Form check confidence below 0.6: no squat tips; ask him to re-film from the side.
* Client not linked to Telegram: approving is allowed, the response says it was not sent.

### Input / output contracts

| Endpoint | Input | Success |
| --- | --- | --- |
| `POST /api/v1/clients/{id}/agent-drafts` | — | `201 draft` |
| `GET /api/v1/clients/{id}/agent-drafts` | — | `200 [draft]` |
| `POST /api/v1/questions/{id}/agent-draft` | — | `201 draft` |
| `POST /api/v1/agent-drafts/{id}/approve` | `{text?}` | `200 draft` (`telegram_sent`) |
| `POST /api/v1/agent-drafts/{id}/reject` | — | `200 draft` |
| Telegram buttons | `approve:<id>` / `edit:<id>` / `reject:<id>` | Same rules as the endpoints |

`draft = {id, client_id, text, source, status, created_at, decided_at, telegram_sent, question_id}`

### Worked example

```
question: كم المفروض أكل وجبه باليوم
draft:    مرحبًا محمد 👋
          سؤال ممتاز! عدد الوجبات يعتمد على هدفك وخطتك، وسأتابع معك مباشرة لنحدد ما يناسبك.
coach:    ✅ اعتماد  →  sent to the client's chat
```

### Source files

| File | Role |
| --- | --- |
| `backend/app/agents/coach.py` | Create, notify, approve, reject |
| `backend/app/agents/text.py` | LLM call and template fallback |
| `backend/app/routers/agents.py` | Draft endpoints |
| `backend/app/services/telegram_core.py`, `telegram_updates.py` | Telegram buttons, Edit prompt, Reply routing |
| `frontend/src/features/trainer/telegram/TelegramTab.tsx` | Drafts card on the client's page |

### Tests (independent oracle)

* `backend/tests/test_telegram_webhook.py` (buttons, edit, single use, strangers refused, web
  approval), `test_agents_real_clients.py`, `test_claude_provider.py`.
* **Oracle:** the decision rules above (pending only, once, own coach only) checked by counting
  messages sent by a fake Telegram; the LLM is faked.
