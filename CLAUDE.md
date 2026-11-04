# CLAUDE.md

Class research project (Northeastern, Fall 2026) by Long Vo and Tran Cong Son Nguyen: a redesign of ChatGPT's memory settings, tested with users. Read `README.md` first. It has the research questions, the persona "Alex", the 7 seeded memories, tasks T1–T4 and all survey questions. `ROUND1.md` is the Round 1 protocol and `TODO.md` lists the open tasks.

## Where things stand (Nov 4, 2026)

- **Done:** proposal, current-ChatGPT screenshots, B v1 screens on the pen.dev board, survey, Round 1 protocol, notes sheet.
- **Clickable Prototype B v1 built:** `prototype-b-v1.html`, on branch `prototype-b-v1` (not merged into `master` yet).
- **Not started:** Prototype A (a faithful copy of current ChatGPT for Round 2). It is blocked on TODO #1 and #2.
- **No sessions run yet.** The results table at the end of `ROUND1.md` is empty.

## prototype-b-v1.html

- A single self-contained file with no build step and no dependencies. It runs offline, and the only network request is the Inter font from Google Fonts. Plain JS, with a state object `S` and a `render()` that rebuilds `#root`.
- **Screens:** `home` (E1, plus the E2 profile menu as `S.menu`), `general` (E3) and `memory` (B1). Overlays on top: `S.drawer` (B2 source panel), `S.confirm` (B3 forget dialog) and `S.toast` (B3b undo).
- **Click attributes:** `data-go` switches screen, `data-open` opens the drawer, `data-forget` asks to confirm a forget, `data-filter` sets the chip filter, and `data-act` covers the other actions. `data-nb="label"` marks a part that isn't built: clicking it shows the "not built yet" toast and logs the label as a wrong path.
- **Facilitator keys:** Shift+R resets to E1, Shift+L shows the wrong-path log.
- **`MEMORIES`** must stay identical to the README's seeded-memories table, because Prototype A will use the same data.

## Known issues and decisions

- **Board bug:** in `redesign-ai-memory.pen`, every memory row shows the Japan source label because the component overrides were never set. The HTML prototype uses the correct sources from the README. The board still needs fixing.
- **Invented wording:** Alex's quotes for the 6 non-Japan memories, and the deleted chat's name "Apartment hunting", were written for the prototype. They are not on the board.
- **No public hosting:** don't publish the prototype as a hosted page or public link, because it copies ChatGPT's name and look. Sessions run locally on a researcher's laptop.
- **Fictional data only:** use only the fictional persona Alex. No real accounts or conversations, and no audio or video recording.

## Working on this repo

- **Board file:** `redesign-ai-memory.pen` is JSON (pen.dev). Keep `redesign-ai-memory-assets/` next to it. Text lives in `"content"` fields, and reused rows are `"type": "ref"` with `descendants` overrides.
- **Testing the prototype:** use jsdom from a scratch folder (`npm i jsdom`). Append a script that clicks through T1–T4 and checks `textContent` (jsdom has no `innerText`). Headless Edge didn't work in the sandbox on the original machine.
- **Notes sheet:** `notes-template.csv` has one row per participant. Leave the `A_*` columns blank in Round 1.
- **Writing style:** keep docs short and plain, in the same style as the existing README, ROUND1 and TODO files.
