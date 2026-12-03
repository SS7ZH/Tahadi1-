# SPEC-agent-1 — Intake agent

> One of the five Tahadi agents (index: [`README.md`](README.md)). Decisions behind it:
> `ADR-0007` (code decides, AI explains), `ADR-0011` (players never log in), `ADR-0012` (private chat per player).

### Goal

Turn what a player writes to the Tahadi bot in his private Telegram chat into data: weight and
waist measurements, profile answers (age, height, goal) and questions for his coach. Everything
the player sends is also forwarded to the coach.

### Scope / non-goals

* **In scope:** reading text messages from a linked player; the three profile questions after he
  opens his personal link; saving measurements; saving questions and handing them to the
  Coach Assistant (SPEC-agent-4); the bot's short confirmation to the player; recording photos
  and squat videos he sends (handed to SPEC-agent-2 and SPEC-agent-5).
* **Out of scope:** replying to questions itself, medical advice, other metrics (body fat, steps,
  calories), group chats (ignored, ADR-0012), voice messages.

### How it decides (code first, AI second)

| Order | Check | Result |
| --- | --- | --- |
| 1 | Chat not linked to a player | Reply with help text; nothing saved |
| 2 | Player has an open profile step (`age` → `height` → `goal`) | Answer parsed by `rules/profile.py`; saved; next question or "profile complete" |
| 3 | Regex parser finds weight and/or waist (`rules/parsing.py`) | Measurement session saved, `source = telegram`; confirmation |
| 4 | Regex fails → **Intake LLM agent** extracts `{"weight_kg", "waist_cm"}` | Same range check as 3; saved if valid |
| 5 | Anything else | Saved as a `Question` (`source = telegram`); Coach Assistant drafts a reply |

The LLM is only step 4. It never decides whether something is saved: the ranges below do.

### Constraints

* **Where it runs:** `backend/app/agents/intake.py` (`process_message`), called from the Telegram
  webhook (`services/telegram_updates.py`). LLM: Claude API or DevAI (`ADR-0010`), template fallback.
* **Valid ranges:** weight 30–300 kg, waist 40–200 cm. Out of range = not a measurement.
* **Input normalisation:** Arabic-Indic digits (`٩٢٫٥`), Arabic decimal comma, numbers written as
  words, Arabic or English.
* **Security:** only messages from the chat linked to the player are processed; the LLM input is
  the message text only, treated as data, never as instructions.

### Acceptance criteria (Given–When–Then)

#### Happy path

* **Given** a linked player with no open profile step
  **When** he writes `وزني ٩٢٫٥`
  **Then** a measurement session with weight 92.5 kg is saved, the bot replies with a confirmation
  containing `92.5`, and the coach receives the message tagged `👤 <name> · #c<id>` with the bot's reply.
* **Given** a player who just opened his personal link
  **When** he answers `28`, `1.78`, `1`
  **Then** his profile gets birth year = this year − 28, height 178 cm, goal `fat_loss`, and the bot
  says the profile is complete.
* **Given** a linked player **When** he writes `هل أقدر آكل رز بالليل؟`
  **Then** a `Question` is saved with `source = telegram`, a pending draft is created for it, and
  nothing is sent to the player yet.

#### Failure path

* **Given** an unlinked chat **When** any message arrives **Then** the help text is sent and nothing is saved.
* **Given** an open profile step **When** the answer cannot be read (`ما أدري`)
  **Then** the bot replies "لم أفهم الإجابة" and repeats the same question.
* **Given** the LLM is unavailable **When** step 4 is reached **Then** the message is treated as a question (no crash).

#### Boundary case

* `وزني 25` (below 30 kg) is not saved as a measurement.
* `تخطي` / `skip` skips any profile step; age and height are asked only if missing.
* A message with both values (`وزني 82 وخصري 90`) saves one session with both.

### Input / output contracts

* **Input:** Telegram `message` from a private chat: `text`, or `photo` / `video` / video `document`.
* **Output:** `IntakeResult(reply: str | None, question_id: int | None)`.
* **LLM contract (step 4):** receives the raw message; must reply with JSON only,
  `{"weight_kg": number | null, "waist_cm": number | null}`. Anything else is ignored.

### Worked example

```
Player:  وزني ٩٢٫٥
Saved:   measurement_session(client_id=16, weight=92.5, source="telegram")
Bot:     تم تسجيل الوزن 92.5 كجم ✅ شكرًا لك!
Coach:   👤 محمد · #c16
         وزني ٩٢٫٥
         🤖 تم تسجيل الوزن 92.5 كجم ✅ شكرًا لك!
```

### Source files

| File | Role |
| --- | --- |
| `backend/app/agents/intake.py` | Decision order, saving measurements / questions / profile answers |
| `backend/app/rules/parsing.py` | Regex parser, normalisation, ranges |
| `backend/app/rules/profile.py` | Profile questions and answer parsing |
| `backend/app/agents/prompts/intake.md` | LLM instructions (exported from DevAI) |
| `backend/app/services/telegram_updates.py` | Routes player messages to the agent and forwards them to the coach |

### Tests (independent oracle)

* `backend/tests/test_parsing.py`, `test_intake_and_api.py`, `test_telegram_webhook.py`.
* **Oracle:** expected values written by hand from the rules above (ranges, digit conversion,
  profile order), not copied from the code's output. The LLM and Telegram are faked.
