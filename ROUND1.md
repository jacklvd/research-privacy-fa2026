# Round 1 Protocol — Prototype B v1 only

Round 1 is a formative test of the redesign. It finds what is confusing or missing in B v1 so we can fix it before the Round 2 comparison. It is **not** a comparison: participants see only Prototype B, so the Round 2 comparison questions are dropped.

Shared materials (persona, seeded memories, tasks, survey questions) are in [README.md](./README.md). This file only covers what differs in Round 1.

## Setup

- **Participants:** 2–3 people. They should **not** take part in Round 2, because they will have already seen B.
- **Length:** about 25 minutes.
- **Roles:** one researcher facilitates and swaps screens; the other takes notes in [`notes-template.csv`](./notes-template.csv) (one row per participant, `round` = 1).
- **Materials:** consent form, scenario card, B v1 screens from the pen.dev board, timer.

### Clickable prototype

Open [`prototype-b-v1.html`](./prototype-b-v1.html) in Chrome or Edge, full-screen (F11). It runs offline and follows the flow in the table below. Clicking anything that isn't built shows "That part isn't built yet. What would you expect to see?".

Facilitator keys:

- **Shift+R** resets to E1 and restores any forgotten memories. Press it before each task.
- **Shift+L** shows the log of clicks on unbuilt parts (wrong paths). Close the log before the participant continues.

### Fallback: screen swapping

If the HTML prototype can't be used, B v1 also works as a set of static screens. The facilitator shows the screens full-screen and swaps to the next one when the participant clicks or taps the matching element, like a paper prototype. If they click something that has no screen, say "That part isn't built yet. What would you expect to see?", note it as a wrong path, and stay on the current screen.

Every task starts from **E1 · Chat home**, so participants must find their own way to memory.

| Participant does | Show |
|---|---|
| Starting point for every task | E1 · Chat home |
| Clicks profile (Alex, bottom left) | E2 · Profile menu |
| Clicks **Settings** | E3 · Settings › General |
| Clicks **Memory** in the nav | B1 · Memory dashboard |
| Clicks the Japan row or its chevron | B2 · Memory source drawer |
| Clicks the trash icon on the coffee shop row | B3 · Forget confirmation |
| Clicks **Forget** in the dialog | B3b · Forgotten + undo |
| Clicks the **From deleted chats** chip | B4 · From deleted chats |

Wrong paths worth noting: clicking **Personalization** (in E2 or the nav, where memory lives in today's ChatGPT), searching chats, or opening a chat in the sidebar.

## Session outline

### Part 1 — Introduction and consent (3 min)

Same script as Round 2, with two changes:

> "…This session takes about **25 minutes**. … then I'll ask you to try some tasks on **a practice interface**. … **The screens are a mock-up, so I'll change the screen when you click on something.**"

Collect the signed consent form before continuing.

### Part 2 — Background interview (8 min)

Use questions 1–7 from the README. If time is short, keep Q3 (how ChatGPT decides what to remember), Q5 (deleting a conversation) and Q6 (memory settings). These map most directly to RQ1.

### Part 3 — Usability tasks on B v1 (10 min)

Read the scenario card, then run T1–T4 starting from E1 each time. Use the same interviewer rules as Round 2: stay neutral, prompt with "What are you thinking right now?", help only after 2 minutes stuck, and mark that task "assisted".

After all four tasks, ask the two ratings once (confidence and control, from the README). Add the proposed ease question after each task only if the instructor has approved it.

### Part 4 — Formative debrief (4 min)

These replace the Round 2 comparison questions:

1. What was confusing, or what did you expect to be there that wasn't?
2. Was there anything on these screens you didn't understand or didn't think you needed? *(probe: the "How memory works" strip, the source labels, the deleted-chats banner)*
3. If you could change one thing about this design, what would it be?
4. After today, is there anything you might do differently with memory in your own AI assistant?

Then ask the demographics questions from the README and read the debrief script.

## After Round 1

1. Type up notes within 24 hours.
2. Meet together and list every issue that came up. Mark an issue **fix** if two or more participants hit it, or if it blocked a task. Mark everything else **watch**.
3. Make the **fix** changes into B v2 on the board as a new row, and keep B v1 for the report.
4. Record each change and the participant(s) who prompted it in the table below.

| Issue | Participants | Fix in B v2 |
|---|---|---|
| | | |
