# SPEC-agent-3 — Progress analyst agent

> One of the five Tahadi agents (index: [`README.md`](README.md)). Decision behind it: `ADR-0007`.

### Goal

Tell the coach, at a glance, how each client is doing: the facts from his measurements, two
alerts that need action, and a 2–3 sentence summary in Arabic and English.

### Scope / non-goals

* **In scope:** weight and waist history; facts and alerts computed in code; the summary written
  by the LLM from those facts only.
* **Out of scope:** predictions, body-fat estimates, plan changes, messages to the client
  (that is the Coach Assistant, SPEC-agent-4).

### Facts and alerts (code, not AI)

| Fact | Meaning |
| --- | --- |
| `entries` | Measurement sessions with a weight or waist |
| `latest_date`, `days_since_last` | Last entry and its age in days |
| `latest_weight_kg`, `latest_waist_cm` | Last known values |
| `weight_change_2w_kg`, `weight_change_4w_kg`, `waist_change_4w_cm` | Change against the entry about 2 / 4 weeks earlier (`null` without enough data) |

| Alert | Rule |
| --- | --- |
| `stalled` | Weight moved less than **0.3 kg** over the last **3 weeks** (needs at least 3 weeks of data) |
| `no_checkin` | The last entry is **10 or more days** old |

### Constraints

* **Where it runs:** `backend/app/agents/analyst.py`, rules in `backend/app/rules/progress.py`.
  LLM: Claude API or DevAI (`ADR-0010`), template fallback.
* **The LLM never invents numbers:** it receives only `client`, `facts` and `alerts`.
* **Security:** coach or admin only, own clients only.

### Acceptance criteria (Given–When–Then)

#### Happy path

* **Given** a client whose weight was 92.3 kg three weeks ago and 92.1 kg today
  **When** the summary is requested **Then** `alerts` contains `stalled` and both summaries are non-empty.
* **Given** a client whose last entry was 12 days ago **Then** `alerts` contains `no_checkin`.
* **Given** a client with one entry of 88 kg today **Then** `entries = 1`, no alerts, and the
  summary says it is his first measurement.

#### Failure path

* **Given** the LLM is unavailable or replies in the wrong format **Then** the template summary is returned (`source = template`).
* **Given** another coach's client **Then** 404.

#### Boundary case

* Exactly 10 days since the last entry raises `no_checkin`; 9 days does not.
* With less than 3 weeks of history `stalled` is never raised.
* No measurements: facts are `null`, no alerts, summary says there is no data yet.

### Input / output contracts

* **Endpoint:** `GET /api/v1/clients/{id}/agent-summary`
* **Output:** `200 {client_id, client_name, facts, alerts[], summary_ar, summary_en, source}`
  where `source` is `agent` or `template`.
* **LLM contract:** receives `{"client", "facts", "alerts"}`; must reply with JSON only,
  `{"summary_ar": "...", "summary_en": "..."}`, 2–3 sentences each, numbers only from `facts`.

### Worked example

```
facts:  {"entries": 1, "latest_date": "2026-11-17", "latest_weight_kg": 88.0, "days_since_last": 0, ...}
alerts: []
summary_ar: سجّل محمد أول قياس له في 2026-11-17، وكان وزنه 88.0 كجم. لا توجد بيانات كافية بعد لرصد أي تغيّر، ولا توجد تنبيهات.
```

### Source files

| File | Role |
| --- | --- |
| `backend/app/rules/progress.py` | Facts and alerts |
| `backend/app/agents/analyst.py` | Reads measurements, calls the LLM |
| `backend/app/agents/text.py` | LLM call, format check, template fallback |
| `backend/app/agents/prompts/analyst.md` | LLM instructions (exported from DevAI) |
| `frontend/src/features/trainer/telegram/TelegramTab.tsx` | Summary card with alert badges |

### Tests (independent oracle)

* `backend/tests/test_progress.py`, `test_agents_real_clients.py`.
* **Oracle:** hand-built measurement histories with known changes and day gaps; expected facts
  and alerts computed by hand from the rule table above. The LLM is faked.
