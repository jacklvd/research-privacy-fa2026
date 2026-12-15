# CLAUDE.md

Class research project (Northeastern, Fall 2026) by Long Vo and Tran Cong Son Nguyen: a redesign of ChatGPT's memory settings, based on interviews with users. `README.md` has the research questions, the persona "Alex", the 7 seeded memories, tasks T1–T4 and the background and survey questions.

## Where things stand (Nov 30, 2026)

- **The method changed in mid-November.** We now interview people about ChatGPT's *current* memory design first, then build the redesign from what they say. This replaces testing Prototype B first (see the top of `INTERVIEW.md`).
- **Current guide:** `INTERVIEW-WALKTHROUGH.md`. The participant opens their own ChatGPT and does tasks W1–W5 (find memory, look at it, add a "dragon fruit" test memory, remove it, show how to turn memory off). `INTERVIEW-WALKTHROUGH.docx` is the Word copy, so keep both in sync.
- **Earlier guide:** `INTERVIEW.md` covers the same topics using the Alex persona and the current-ChatGPT screenshots. The walkthrough guide also falls back to the screenshots when a participant has no account.
- **Sessions so far:** three, all in `interviews/`. None of them are in `notes-template.csv` yet.
  - `PILOT.md` (P1) is the pilot, dated Nov 16. It answers background Q1–Q7 (Q5 is blank) and adds a few design wishes.
  - `interview2.md` (P2) is a walkthrough interview, dated Nov 29. It covers the background questions, W1–W5 outcomes, ratings and demographics.
  - `interview3.md` (P3) is a speech-to-text transcript with a summary above it. Its summary goes further than the transcript, so cite the transcript.
- **Findings:** `interviews/FINDINGS.md` summarizes P1–P3 by research question and compares them with Prototype B v1. Update it after each new session.
  - All three participants found memory hard to find and want it moved out of Settings › Personalization.
  - Two want what's stored shown more clearly.
  - Two turned to the chat itself for help.
- **Open concern:** P3's transcript suggests the session was recorded, which the protocol and consent script rule out. Check this with the instructor before using P3's data.
- **Out of date:** `README.md` ("Study at a glance", Files table), `ROUND1.md` and `TODO.md` still describe the old plan of a Round 1 test of B v1 followed by an A vs B comparison. They have not been updated for the interview approach.
- **Prototype B v1** (`prototype-b-v1.html`) is built and merged into `master`, but it isn't used in the current interviews, which say not to show Prototype B. Keep it for later testing of the redesign.
- **Prototype B v2** (`prototype-b-v2.html`) is v1 plus memory entry points placed where P1–P3 wanted them (see `interviews/FINDINGS.md`):
  - a **Memory** tab with a count in the main sidebar (P2), which opens the memory page in the main app instead of in Settings;
  - **Memory** in the profile menu next to Profile (P3);
  - a "ChatGPT remembers N things · Review" line under the message box on the home screen (P1);
  - a "Memory updated · Manage" note in the "Japan trip ideas" chat, which opens that memory's source panel (P2, P3).
- **Testing v2:** `TEST-V2.md` is the questionnaire for testing v2 with new participants (P4 onward). It covers T1–T4 from the README, a new task T5 that starts in a chat, ratings, and questions about the entry points. Notes go in `interviews/v2-P#.md`.
- **Follow-ups with P1–P3:** `FOLLOWUP-V2.md` is the guide for re-interviewing P1–P3 on v2. They do the same tasks first. Then they say whether each point they raised is fixed, check their own notes and the findings (a member check), and fill gaps from round one. Notes go in `follow-up-interview/` (each file starts "Follow up on P#"), with the analysis in `follow-up-interview/ANALYSIS.md`. Done so far: P2 on Dec 14 (`interview1.md`, plus Long's raw transcript `post-redesigned-interview.md`). Their results are reported separately from P4 onward. Resolve the P3 recording question before re-contacting P3.
- **Branches:** everything is on `master`. The `prototype-b-v1` branch was fast-forward merged on Nov 30 and has nothing new.

## Interview notes

- Put new session notes in `interviews/` and name the next one `interview4.md`.
- Use participant codes (P1, P2…) only, and never real names. Don't record what a participant's own memories say, only how many there are and what kinds.
- Within 24 hours of a session, write each pain point and each wish on its own line. Anything raised by two or more people goes into the redesign. Record it in the table at the end of `INTERVIEW.md`.

## prototype-b-v1.html (v2 has the same structure)

- v2 adds a `chat` screen and `data-act="manage"` (with `data-mem`), which opens the memory page with that memory's drawer.

- A single self-contained file with no build step and no dependencies. It runs offline, and the only network request is the Inter font from Google Fonts. Plain JS, with a state object `S` and a `render()` that rebuilds `#root`.
- **Screens:** `home` (E1, plus the E2 profile menu as `S.menu`), `general` (E3) and `memory` (B1). Overlays on top: `S.drawer` (B2 source panel), `S.confirm` (B3 forget dialog) and `S.toast` (B3b undo).
- **Click attributes:** `data-go` switches screen, `data-open` opens the drawer, `data-forget` asks to confirm a forget, `data-filter` sets the chip filter, and `data-act` covers the other actions. `data-nb="label"` marks a part that isn't built: clicking it shows the "not built yet" toast and logs the label as a wrong path.
- **Facilitator keys:** Shift+R resets to E1, Shift+L shows the wrong-path log.
- **`MEMORIES`** must stay identical to the README's seeded-memories table, because Prototype A will use the same data.

## Known issues and decisions

- **Board bug:** in `redesign-ai-memory.pen`, every memory row shows the Japan source label because the component overrides were never set. The HTML prototype uses the correct sources from the README. The board still needs fixing.
- **Invented wording:** Alex's quotes for the 6 non-Japan memories, and the deleted chat's name "Apartment hunting", were written for the prototype. They are not on the board.
- **No public hosting:** don't publish the prototype as a hosted page or public link, because it copies ChatGPT's name and look. Sessions run locally on a researcher's laptop.
- **Fictional data in prototypes:** prototypes and screenshots use only the fictional persona Alex. The walkthrough interview is the one exception: participants use their own ChatGPT, under the privacy rules in `INTERVIEW-WALKTHROUGH.md`. No audio, video or screen recording in any session.

## Working on this repo

- **Board file:** `redesign-ai-memory.pen` is JSON (pen.dev). Keep `redesign-ai-memory-assets/` next to it. Text lives in `"content"` fields, and reused rows are `"type": "ref"` with `descendants` overrides.
- **Testing the prototype:** use jsdom from a scratch folder (`npm i jsdom`). Append a script that clicks through T1–T4 and checks `textContent` (jsdom has no `innerText`). Headless Edge didn't work in the sandbox on the original machine.
- **Notes sheet:** `notes-template.csv` has one row per participant. Leave the `A_*` columns blank in Round 1.
- **Writing style:** keep docs short and plain, in the same style as the existing README, ROUND1 and TODO files.
