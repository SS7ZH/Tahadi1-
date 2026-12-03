# Tahadi agents — one spec per agent

Five agents, each with one job. The rule behind all of them: **code decides, the AI explains**.
Numbers, ranges, alerts and permissions are computed in code; a language model only reads
messages or turns computed facts into words, and the coach approves anything a client receives.

| # | Agent | Reads | Produces | Uses an LLM | Status | Spec |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Intake | The client's Telegram chat | Measurements, profile answers, questions | Only when the regex parser cannot read a measurement | Live | [SPEC-agent-1-intake.md](SPEC-agent-1-intake.md) |
| 2 | Form check | Squat videos (Telegram) or live camera (browser) | Reps and form errors | No (pose rules + coach review) | Live | [SPEC-agent-2-form-check.md](SPEC-agent-2-form-check.md) |
| 3 | Progress analyst | Measurement history | Facts, alerts, summary (AR/EN) | Summary text only | Live | [SPEC-agent-3-progress-analyst.md](SPEC-agent-3-progress-analyst.md) |
| 4 | Coach assistant | Agents 1–3 + the client's question | Reply draft for the coach to approve | Draft text | Live | [SPEC-agent-4-coach-assistant.md](SPEC-agent-4-coach-assistant.md) |
| 5 | Progress photos | Photos sent on Telegram | Gallery; before/after comparison next | No | Collection live | [SPEC-agent-5-progress-photos.md](SPEC-agent-5-progress-photos.md) |

## How they connect

```
Client (Telegram private chat)
   │ text ─────────► 1 Intake ──► measurements ──► 3 Progress analyst ──┐
   │                    └──────► question ───────────────────────────────┤
   │ video ────────► 2 Form check (coach review / browser) ─────────────┤
   │ photo ────────► 5 Progress photos (gallery)                         ▼
   │                                                        4 Coach assistant ──► draft
   ▼                                                                               │
Coach (Telegram chat + website) ◄── everything forwarded ──────────── Approve / Edit / Reject
   │ Reply or Approve ──────────────────────────────────────────────► Client
```

## Shared rules

* **LLM provider:** Claude API or DevAI Desktop (`ADR-0010`); prompts in `backend/app/agents/prompts/`.
  If the model is missing or replies in the wrong format, fixed template text is used.
* **Access:** a coach sees only his own clients; anything else returns 404.
* **Data in, never instructions:** client text sent to a model is treated as data.
* Replaces the combined `../SPEC-agents-backend.md`, which describes the first demo endpoints.
