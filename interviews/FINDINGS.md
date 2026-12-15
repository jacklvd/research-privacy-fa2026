# Interview Findings So Far

Summary of the first three interviews, as of Nov 30, 2026. Three people is too few to generalize, so treat these as early patterns to check in later sessions.

Follow-ups on Prototype B v2 are analyzed in [`follow-up-interview/ANALYSIS.md`](../follow-up-interview/ANALYSIS.md). P2's was done on Dec 14.

| Code | File | Guide used | Notes |
|---|---|---|---|
| P1 (pilot) | [`PILOT.md`](./PILOT.md) | `INTERVIEW.md` (pilot) | Short notes: background Q1–Q7 (Q5 blank) and design wishes |
| P2 | [`interview2.md`](./interview2.md) | `INTERVIEW-WALKTHROUGH.md` | Background, W1–W5 outcomes, ratings, demographics |
| P3 | [`interview3.md`](./interview3.md) | Interviewer showed the current screens | Full transcript plus a summary; no ratings or task outcomes |

Counts below come from the participants' own words. For P3 that means the transcript, not the summary above it.

## Main findings

1. **Nobody had used the memory settings.** P1 and P3 didn't know the settings existed. P2 had only asked ChatGPT, in a chat, to delete something.
2. **Memory is hard to find.** P2 went through every setting and needed help (W1 assisted). P3 said that even knowing the feature existed, they would have to ask ChatGPT where it is. P1 called it "buried deep in the settings".
3. **People turn to the chat itself for help.** P2 asked ChatGPT to delete a memory, and ChatGPT replied with steps to do it in Personalization. P3 would ask ChatGPT where the setting is.
4. **No one knows how ChatGPT chooses what to remember.** All three guessed. Two of them (P1, P2) guessed it keeps whatever seems relevant or important.
5. **People want memory for useful context, but not for identity details.** All three value memory for ongoing work: projects (P1), job history (P2) and research progress (P3). P2 and P3 don't want identity details kept. P2 asked ChatGPT to delete their current employer's name.
6. **Everyone wants memory more visible.** All three want it moved out of Settings › Personalization, but they don't agree where it should go.

## RQ1 — Understanding what is remembered

| Question | P1 | P2 | P3 |
|---|---|---|---|
| Noticed ChatGPT recalling an earlier chat? | Yes, uses it for projects | Yes, job history ("it feels normal and I needed it") | Yes: flights, prices, clothing sizes |
| How does it decide what to remember? | "The main word that Chat thinks is important" | "No idea", maybe whatever is relevant to the task | "I honestly don't really know" |
| How long does it keep it? | Not sure ("some projects even forgot short-term memory") | Forever | "Maybe a month or two" |
| What happens after deleting a chat? | (not recorded) | Goes "into a db somewhere" and is used to learn for other chats | Like the iPhone "Recently Deleted" folder: still recoverable |

- **How long it keeps things:** there's no shared idea. Answers range from "forgets even short-term" to "forever".
- **Deleting a chat:** both people who answered (P2, P3) think something survives, which is partly true. Their reasons are wrong, though. P2 mixes up memory with model training, and P3 pictures a trash folder. Neither linked it to the saved memories in Settings.
- **Not knowing what's stored:** P3 said, after seeing the screens, "Right now, I'm not even sure what information of me that GPT already has."

## RQ2 — Challenges finding and managing memory

| | P1 | P2 | P3 |
|---|---|---|---|
| Ever looked at memory settings? | No, didn't know they existed | No, only asked ChatGPT in chat | No, didn't know they existed |
| Found memory on their own? | Not tested | No, assisted (W1) | No, the interviewer showed the path |
| Confidence (1–5) | — | 3 | — |
| Control (1–5) | — | 2 | — |

- **After finding it:** P2 completed W2–W5 without help. The hard part was getting there, not using the page.
- **What P2 liked:** the Memory summary gives an overview, and they could change it.
- **Trust:** P2 said "I will never 100% trust that ChatGPT forget something."

## What they would not want remembered

| | P1 | P2 | P3 |
|---|---|---|---|
| Would prefer it not remember | "Yes" (no detail) | Identity, anything too specific, ideas they came up with in the chat | Name, home address, age, bank details |
| Fine with it remembering | Project context | Job history | Research project progress, decisions |

P3: "If it stores about my identification, absolutely not comfortable with that. But if it stores the progress of my research project, that would be helpful."

## RQ3 — Redesign wishes

| Wish | Who | Count |
|---|---|---|
| Make memory easier to find, outside Personalization | P1 (front page), P2 (its own tab), P3 (under Account) | 3 |
| Show what is stored, organized more clearly | P1 ("memories organized better", an interface that lists what is stored), P2 (liked the overview) | 2 |
| Show which conversation each memory came from | P1 | 1 |
| Ask the user about memory before they start chatting | P3 | 1 |
| Treat identity details differently from useful context | P2, P3 (implied by what they don't want kept) | 2 |

Under the rule in `INTERVIEW.md` (two or more people), the first two wishes go into the redesign now. Keep watching the others.

## What this means for Prototype B

| B v1 feature | Supported so far? |
|---|---|
| Memory as its own item in the Settings nav | Partly. Everyone wants it easier to find, but P1 pictured it on the front page and P3 under Account. |
| List of memories instead of a prose summary | Partly. P1 wants it organized, but P2 liked the summary. Consider keeping both. |
| Source chat for each memory (B2) | 1 person (P1) |
| "From deleted chats" filter and warning (B4) | Not asked about directly. P2's and P3's mistaken models of deletion suggest the warning is needed. |
| Forget with undo (B3) | Not raised |

Not covered by B v1 yet:

- **A route from the chat itself.** For example, a "Memory updated · Manage" link, or an answer from ChatGPT that links straight to the memory page (P2, P3).
- **Different handling for sensitive details** such as name, address or money, compared with useful context (P2, P3).
- **Asking up front** what kinds of things to remember (P3).

## Caveats

- **Recording:** P3's file is a word-for-word speech-to-text transcript, which suggests the session was recorded or live-transcribed. The protocol and consent script both say there's no audio recording. Check this against the consent form and with the instructor before using P3's data.
- **Generated summary:** the summary at the top of `interview3.md` looks machine-generated, and some of its points go further than the transcript. For example, it says P3 asked for "control over which categories of information AI can retain". P3 actually said only which kinds of information they would and wouldn't want kept. Cite the transcript, not the summary.
- **Leading in P3:** the interviewer explained the memory settings before asking about them. So P3's difficulty finding memory is what P3 said, not something observed.
- **Mixed guides:** each session used a different guide, and only P2 has ratings and task outcomes. Ratings can't be compared yet.
- **Data not in the shared sheet:** none of the notes are in `notes-template.csv` yet.
