# SPEC-agent-5 — Progress photos agent

> One of the five Tahadi agents (index: [`README.md`](README.md)). Decision behind it: `ADR-0012`.
> **Status:** collection is live; the before/after comparison is the next step (not built yet).

### Goal

Collect the progress photos a client sends on Telegram and show them to the coach on the
client's page; next, pair photos over time into an aligned before/after comparison.

### Scope / non-goals

* **In scope (live):** saving every photo a linked client sends (largest size, caption kept);
  forwarding it to the coach; a photo gallery on the client's page with short-lived links.
* **In scope (next):** choosing a "before" and "after" photo and showing them side by side with
  dates and the weight change between them (numbers from SPEC-agent-3).
* **Out of scope:** body-fat or body-shape estimates from photos, face recognition, editing
  photos, sharing photos with anyone other than the coach.

### Constraints

* **Storage:** photos stay on Telegram; the database keeps only `telegram_file_id` and caption
  (`client_photos`). No file storage needed.
* **Viewing:** signed links that expire after **10 minutes**; at most 60 photos listed, newest first.
* **AI use:** none for collection. For the comparison, any text must use numbers from code only.
* **Security / privacy:** only the client's own coach (or an admin) can list or open his photos;
  photos are personal data and never leave Telegram and the coach's view.

### Acceptance criteria (Given–When–Then)

#### Happy path

* **Given** a linked client **When** he sends a photo with the caption `بعد 4 أسابيع`
  **Then** a `client_photo` is saved with the largest size's `file_id` and the caption, the client
  is told it was received, and the photo is copied to the coach tagged `👤 <name> · #c<id>`.
* **Given** saved photos **When** the coach opens the client's page **Then** the gallery shows
  them newest first with date and caption, and each opens in full size.

#### Failure path

* **Given** another coach's client **When** listing photos **Then** 404.
* **Given** an expired or tampered photo link **When** opened **Then** 404.
* **Given** Telegram cannot return the file **Then** 502 with a retry message.

#### Boundary case

* A photo without a caption is saved with `caption = null`.
* Captions longer than 2000 characters are cut to 2000.
* A client with no photos sees "no photos yet" on his page (coach view).

### Input / output contracts

* **From Telegram:** `message.photo[]` (sizes, the last is the largest) and optional `caption`.
* `GET /api/v1/clients/{id}/photos` → `200 [{id, caption, created_at, url}]`
* `GET /api/v1/telegram-files/photo/{id}?expires=&token=` → the image (`image/jpeg`), no login, signed.

### Source files

| File | Role |
| --- | --- |
| `backend/app/models/agent.py` (`ClientPhoto`) | Table `client_photos` (migration `0010`) |
| `backend/app/services/telegram_core.py` | `record_photo`, forwarding to the coach |
| `backend/app/routers/telegram.py` | Photo list and signed file proxy |
| `frontend/src/features/trainer/telegram/TelegramTab.tsx` | Photo gallery card |

### Tests (independent oracle)

* `backend/tests/test_telegram_webhook.py::test_photo_recorded_forwarded_and_viewable`.
* **Oracle:** the largest size is the last item Telegram sends; the fake download returns known
  bytes (`FILE:<file_id>`) so the test checks the right file is served; a tampered token must fail.
