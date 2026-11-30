# AI Use Disclosure — Tahadi (تحدي)

> A truthful record of how AI tools were used on this project, written by the two
> team members. Final version, 30 November 2026.

## 1. Tools and model used

| Field | Value |
| --- | --- |
| AI tool(s) | Claude Code (writing code and documents); DevAI Desktop (designing the three AI agents and some of their prompts) |
| Model / version | Claude Opus 5.5 in Claude Code; DeepSeek-V4.1-Flash in DevAI Desktop. Inside the app, the agents run on the Claude API (`claude-opus-5-5`, see ADR-0010) |
| Interface | Claude Code: coding agent in the terminal and the desktop app. DevAI Desktop: desktop app |
| Date range of use | 20 October 2026 – 30 November 2026 |
| Who operated it | Saeed Alzahrani, Muhanad Alhilal |

## 2. AI contribution per area

| Area | Contribution | Summary of what AI produced / what a human did |
| --- | --- | --- |
| Requirements / personas | Substantial | AI drafted the Milestone 1 requirements and charter. We reviewed them, added the team details and kept them up to date. |
| User stories & use cases | Substantial | AI drafted them from our description of the coach and the player. We checked them against the scope. |
| Architecture decisions | Substantial | AI wrote the ADR text. We made the decisions, for example the pivot to AI agents (ADR-0007), Telegram instead of WhatsApp (ADR-0008) and one private chat per player (ADR-0012). |
| Data model / schema | Primary | AI wrote the models and Alembic migrations. We reviewed each change. |
| Backend code | Primary | AI wrote the FastAPI backend, the agents and the Telegram webhook. We tried the bot on Telegram ourselves. |
| Frontend code | Primary | AI wrote the React pages, including the squat checker and the coach view. |
| Tests | Primary | AI wrote the pytest suite. CI runs it on every push to main and every pull request. |
| Documentation / README | Substantial | AI wrote most of the text. We corrected it and kept it in step with the code. |
| Deployment config | Primary | AI wrote the Dockerfiles and the Render and Vercel settings. We set the secrets and deployed. |
| Seeding / synthetic data | Primary | AI wrote the seed scripts. All data is synthetic. |
| Review / QA | Minor | AI ran the tests and suggested fixes. We decided which changes to keep. |

**How we checked the AI's work (Primary and Substantial areas):** the backend test
suite (over 200 tests) runs in CI on every push to main; we ran the agents with
`scripts/check_agents.py`; we tried the Telegram flow with our own accounts; and both
of us approved each architecture decision.

## 3. One AI error, detection, and correction

* **What went wrong:** on 14 November 2026 the DevAI agents stopped working. Every
  model call failed (`model-failed`) for all three agents, so the summaries and draft
  replies fell back to the fixed template text. DevAI's agent host also only ran on the
  computer where DevAI Desktop was open, so the deployed backend could never use it.
* **How it was detected:** in our demo, the agent replies came back as template text
  instead of AI text.
* **How it was corrected:** we added the Claude API as a second agent provider
  (ADR-0010, commit `0158fd8`). The prompts designed in DevAI are exported into
  `backend/app/agents/prompts/`, so both providers run the same agents. If the AI is
  unavailable, the app still uses the template text.

## 4. One rejected suggestion (with reason)

* **Suggestion:** for agent 2 (squat form check), analyse the players' Telegram videos
  on the server, either with Claude's image input or with MediaPipe running on the
  backend.
* **Why rejected:** Claude would cost money for every video and judge reps less
  precisely than joint angles, and MediaPipe needs more memory than Render's free
  instance has. We chose to run the analysis in the coach's browser instead: it is free,
  and the coach confirms the result before it is saved. (This work is on the branch
  `feat/agent2-squat-video-analysis` and is not merged yet.)

## 5. Provenance table

Each AI-influenced change is traced by commit. `raw(ai)` = AI output committed as it
was; `fix(human)` = our own correction.

| Commit hash | Raw/fix | Files | Reviewed by | Notes |
| --- | --- | --- | --- | --- |
| aa762b7 – a894aa9 | AI (Claude Code) | Initial app and Render/Vercel deployment (8 commits, 20 Oct) | Saeed Alzahrani | Co-authored by Claude Opus 5.5 |
| fc3399c | `raw(ai)` | Repository structure (all files) | Saeed Alzahrani, Muhanad Alhilal | Unmodified AI output |
| 96eec2d | `raw(ai)` | `requirements.md`, `CHARTER.md`, `README.md`, `.env.example` | Saeed Alzahrani, Muhanad Alhilal | Unmodified AI output |
| ba87e93, 9640a1c, 77e0d7f | `fix(human)` | `CHARTER.md`, `README.md`, `AI_USE_DISCLOSURE.md` | Saeed Alzahrani, Muhanad Alhilal | Team details added by hand |
| e06e78d | Human | Architecture options, ADRs, cost model, traceability | Muhanad Alhilal | |
| a2ddb8f – f225a1a | AI (Claude Code) | English UI, nutrition, programs, onboarding, PDF export, home page, showcase accounts (22 Oct) | Saeed Alzahrani | 11 of these commits are co-authored by Claude Opus 5.5 |
| 44498d0 | `raw(ai)` | ADR-0007, ADR-0008, ADR-0009, agent spec, risks | Saeed Alzahrani, Muhanad Alhilal | Pivot to AI agents |
| 8316345, 177b75e, 008c78e | `raw(ai)` | Agent backend, DevAI agents connected | Saeed Alzahrani | |
| 1c6ccfe, 1a7d994 | AI (Claude Code) | Squat checker, coach view, Telegram webhook | Muhanad Alhilal | Merged both members' work |
| adf37ba, 20e720b, b135375, eaaa9b9, b5e25c3 | `raw(ai)` | Telegram bot endpoint, setup, tests, real client accounts | Muhanad Alhilal | |
| 0158fd8 | `raw(ai)` | Agents on real clients, Claude API provider (ADR-0010) | Saeed Alzahrani | Fix for the error in section 3 |
| 2afab55, 0e4a9ae, 57fafcf, 9f46b8e, 5584700 | `raw(ai)` | Telegram groups (ADR-0011), webhook on Render, status check, fixes | Saeed Alzahrani | |
| 6f1908a | `raw(ai)` | Private chat per player (ADR-0012) | Saeed Alzahrani, Muhanad Alhilal | |
| 5b3fd48 and this commit | `raw(ai)` | `AI_USE_DISCLOSURE.md` | Saeed Alzahrani, Muhanad Alhilal | This disclosure |

## 6. Data and licensing

* **Data used/committed:** Synthetic only. No real personal data.
* **Sources:** generated by our own seed scripts (`backend/app/db/seed.py`,
  `backend/app/db/seed_showcase.py`).
* **Prompt/input transparency:** Yes. The agents' prompts are kept in the repository in
  `backend/app/agents/prompts/`, and `docs/devai-agents.md` describes each agent. No
  third-party data is kept.
* **Licensing of generated output:** owned by the team; there is no open-source
  licence file. Written for the software engineering course.
* **External code/model licensing:** FastAPI, SQLAlchemy, Pydantic, React, Vite,
  Tailwind CSS and Recharts (MIT); WeasyPrint (BSD); MediaPipe Pose (Apache 2.0); IBM
  Plex Sans Arabic font (SIL Open Font License 1.1). The Claude API is used under
  Anthropic's terms; DevAI Desktop under its own terms.

## 7. DevAI Desktop

We used DevAI Desktop to design the three AI agents in Tahadi: Intake, Progress
Analyst and Coach Assistant. DevAI also helped us write some of the agents' prompts.
We exported the prompts into `backend/app/agents/prompts/`, read them ourselves and
changed them where needed. The agents now run on the Claude API with these prompts
(see ADR-0010).

## 8. Individual ownership statement

Each team member must sign that they understand the AI use and stand by the
disclosure.

> **Member 1**
> I, **Saeed Alzahrani**, confirm the AI contribution recorded above is
> accurate as it relates to my work. I reviewed and am responsible for the
> AI-assisted material attributed to this project.
> Signature: ____________________   Date: __________

> **Member 2**
> I, **Muhanad Alhilal**, confirm the AI contribution recorded above is
> accurate as it relates to my work. I reviewed and am responsible for the
> AI-assisted material attributed to this project.
> Signature: ____________________   Date: __________
