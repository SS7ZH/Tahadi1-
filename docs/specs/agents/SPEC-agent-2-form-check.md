# SPEC-agent-2 — Form check agent (squat)

> One of the five Tahadi agents (index: [`README.md`](README.md)). Decisions behind it:
> `ADR-0007`, `ADR-0012` (videos stay on Telegram).

### Goal

Give the coach a rep count and the form errors of a client's squat set, from either a video the
client sends on Telegram or a set recorded live in the browser, so the Coach Assistant can add
form tips to its drafts.

### Scope / non-goals

* **In scope:** the squat only; two sources: `browser` (live camera, MediaPipe Pose) and
  `telegram` (video from the client, reviewed by the coach on the website); three error types.
* **Out of scope:** other exercises, server-side video analysis (Render free tier memory),
  injury or pain assessment, storing videos outside Telegram.

### How it works

| Source | Who analyses | Result |
| --- | --- | --- |
| `browser` | Pose rules in the browser (below) | Saved at once as `analysed` |
| `telegram` | The coach watches the video on the client's page and enters reps and errors | `awaiting_review` → `analysed` |

**Browser rules (code, not AI):** knee angle from hip–knee–ankle on the more visible side.
* Standing: angle > 160°. Bottom: angle < 100°.
* One rep = standing → bottom → standing.
* `shallow_depth`: at the bottom the hip stays above the knee.
* `knees_caving` and `back_lean` are entered by the coach when he reviews a set.

### Constraints

* **Error types:** exactly `knees_caving`, `shallow_depth`, `back_lean`. Any other type is dropped.
* **Values:** reps 0–500; confidence 0–1 (browser sets 1; coach review sets 1).
* **Video limits:** Telegram bots can download up to 20 MB; larger videos still reach the coach in
  Telegram but cannot be played on the website.
* **Security:** only the client's own coach (or an admin) can list, review or watch his checks;
  video links are signed and expire after 10 minutes.

### Acceptance criteria (Given–When–Then)

#### Happy path

* **Given** a linked client **When** he sends a video in the bot chat
  **Then** a `squat_check` with `source = telegram`, `status = awaiting_review` and the Telegram
  `file_id` is saved, the client is told it was received, and the video is forwarded to the coach.
* **Given** a check awaiting review **When** the coach saves `reps = 8, errors = [knees_caving]`
  **Then** its status is `analysed` and the Coach Assistant uses it in the next draft.
* **Given** the browser checker **When** the coach finishes a set for a real client
  **Then** an `analysed` check with the counted reps and detected errors is saved.

#### Failure path

* **Given** another coach's client **When** listing, reviewing or watching **Then** 404.
* **Given** an expired or tampered video link **When** opened **Then** 404.
* **Given** Telegram cannot return the file **When** the coach presses Watch **Then** 502 with a retry message.

#### Boundary case

* Errors with an unknown type (`bogus`) are removed before saving.
* A check that is not `analysed` is never given to the Coach Assistant.
* A set with 0 reps can be saved (the coach may record a failed attempt).

### Input / output contracts

| Endpoint | Input | Success |
| --- | --- | --- |
| `GET /api/v1/clients/{id}/squat-checks` | — | `200 [check]` |
| `POST /api/v1/clients/{id}/squat-checks` | `{reps, errors[], confidence}` | `201 check` (browser) |
| `PATCH /api/v1/squat-checks/{id}` | `{reps, errors[], confidence}` | `200 check` (`analysed`) |
| `GET /api/v1/squat-checks/{id}/video` | — | `200 {url}` signed, 10 min |

`check = {id, client_id, source, status, reps, errors[{rep, type}], confidence, has_video, created_at}`

### Source files

| File | Role |
| --- | --- |
| `frontend/src/features/trainer/demo/SquatChecker.tsx` | Browser pose rules and rep counting |
| `frontend/src/features/trainer/telegram/TelegramTab.tsx` | Watch video and review form |
| `backend/app/routers/telegram.py` | Squat-check endpoints and signed video proxy |
| `backend/app/services/telegram_core.py` | `record_video` from the bot |
| `backend/app/agents/coach.py` | `latest_squat_check` handed to the Coach Assistant |

### Tests (independent oracle)

* `backend/tests/test_telegram_webhook.py` (video recorded, forwarded, reviewed, watchable;
  tampered link refused), `test_agents_real_clients.py`.
* **Oracle:** the error list and status rules above, written by hand; Telegram downloads are faked.
