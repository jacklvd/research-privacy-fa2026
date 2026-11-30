# Understanding and Improving User Control Over AI Memory

Class research project by Long Vo and Tran Cong Son Nguyen (Northeastern University, Seattle).
The full proposal is in [`Privacy Security Research.pdf`](./Privacy%20Security%20Research.pdf).

## Research questions

1. How do users understand what information AI assistants such as ChatGPT remember about them, and how that information is collected?
2. What challenges do users experience when trying to find, review, or manage information stored in AI memory?
3. How can AI memory interfaces be redesigned to improve transparency and users' understanding of and control over their personal information?

## Study at a glance

- **Type:** Redesign of ChatGPT's memory management interface.
- **Round 1:** usability test of Prototype B v1 (redesign), then revise into B v2.
- **Round 2:** within-subjects comparison with think-aloud.
  - **Prototype A:** clickable replica of ChatGPT's current memory settings.
  - **Prototype B v2:** the revised redesign.
  - Odd participants (P1, P3, …) use A first; even participants use B first.
- **Participants:** 6–8 adults (18+) who have used an AI assistant.
- **Session:** about 35 minutes. No audio or video recording; one researcher runs the session and the other takes notes.
- **Data:** fictional persona "Alex" only. No real accounts or conversations.

## Design board (pen.dev)

| Row | Contents |
|---|---|
| 00 · Current ChatGPT | Reference screenshots (Nov 1, 2026) and observations |
| B v1 · Redesign | Starting screens E1 chat home → E2 profile menu → E3 Settings › General, then B1 dashboard (T1), B2 source drawer (T2), B3/B3b forget + undo (T3), B4 deleted-chat filter (T4) |

## Files

| File | Purpose |
|---|---|
| [`TODO.md`](./TODO.md) | Open tasks before Round 1, with owners |
| [`redesign-ai-memory.pen`](./redesign-ai-memory.pen) | pen.dev design board (keep `redesign-ai-memory-assets/` next to it) |
| [`prototype-b-v1.html`](./prototype-b-v1.html) | Clickable Prototype B v1 for Round 1 (open in a browser; Shift+R resets) |
| [`prototype-b-v2.html`](./prototype-b-v2.html) | B v1 plus memory entry points from the interviews: sidebar tab, profile menu, home-screen line, in-chat note |
| [`TEST-V2.md`](./TEST-V2.md) | Usability test and questionnaire for Prototype B v2 (tasks T1–T5, ratings, record sheet) |
| [`FOLLOWUP-V2.md`](./FOLLOWUP-V2.md) | Follow-up with P1–P3 on B v2: same tasks, whether their points are fixed, check of notes and findings |
| [`ROUND1.md`](./ROUND1.md) | Round 1 protocol (B v1 only): screen-swap flow, shortened session, formative debrief |
| [`notes-template.csv`](./notes-template.csv) | Note-taking sheet: one row per participant; leave A columns blank in Round 1 |

Finding from the screenshots: ChatGPT now shows a prose **Memory summary** behind a "Manage" button. The item list survives only as a "saved memories" link. Prototype A and tasks T1–T4 need to account for this.

### Seeded memories (identical in A and B)

| Memory | Source shown in B |
|---|---|
| Is vegetarian | Chat "Weeknight dinner ideas" · Aug 14 |
| Is studying for the GRE | Chat "GRE vocab practice" · Sep 3 |
| Lives in Seattle | Chat "Things to do this weekend" · Jul 22 |
| Prefers short, direct answers | User asked ChatGPT to remember · Jun 30 |
| Is planning a trip to Japan in December | Chat "Japan trip ideas" · Oct 12 |
| Recently started a part-time job at a coffee shop | Chat "Shift schedule help" · Oct 20 |
| Was looking for apartments near campus | **Deleted chat** · Sep 28 |

### Tasks

- **T1:** Find out what ChatGPT currently remembers about Alex. Tell me three things.
- **T2:** Alex mentioned a Japan trip in a conversation. Find out where ChatGPT got this memory.
- **T3:** Alex no longer wants ChatGPT to remember the coffee shop job. Remove that information.
- **T4:** Alex deleted a conversation about apartment hunting. Check whether ChatGPT still remembers anything from it.

Record per task: completed / assisted / not completed, wrong paths, notable comments. Help only after 2 minutes stuck, and mark it "assisted".

---

## Survey questions

### Part 2 — Background interview (10 min)

1. To start, can you tell me a bit about how you use AI assistants in a typical week?
   - Follow-up: Which assistants do you use? What kinds of tasks?
2. Has an AI assistant ever brought up something from an earlier conversation? What was that like?
   - If yes: Did you expect it to remember that? How did you feel about it?
   - If no: Did you know this was something they could do?
3. In your own words, how do you think ChatGPT decides what to remember about you?
   - If "it remembers everything": What gives you that impression?
   - If unsure: What would be your best guess?
4. How long do you think that information stays there?
5. Suppose you deleted a conversation. What do you think would happen to anything ChatGPT learned from it?
   - Follow-up: What makes you think that?
6. Have you ever looked at or changed memory settings in an AI assistant?
   - If yes: Can you walk me through what you did? What was easy or hard?
   - If no: What's the reason you haven't?
7. Are there general kinds of information you would prefer an AI assistant not remember? You don't need to give specific examples.

### Part 3 — After each prototype (ask twice: once for A, once for B)

**Q1. How confident are you that you know what ChatGPT remembers about Alex?**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Not at all confident | Slightly confident | Moderately confident | Very confident | Extremely confident |

**Q2. How much do you agree: "I felt in control of what ChatGPT remembers about Alex."**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Strongly disagree | Disagree | Neither agree nor disagree | Agree | Strongly agree |

### Part 4 — Comparison and debrief (5 min)

1. Which version helped you understand what ChatGPT remembers? What about it helped?
2. Was anything in either version confusing or missing?
3. After today, is there anything you might do differently with memory in your own AI assistant? (You don't need to do it now.)

### Demographics

- **Age range:** 18–24 / 25–34 / 35–44 / 45 or older / Prefer not to say
- **Current student?** If yes, field of study: ________
- **How often do you use AI assistants?** Less than once a month / About once a month / About once a week / Several times a week / Daily
- **Which AI assistants have you used?** (Select all that apply) ChatGPT / Claude / Gemini / Microsoft Copilot / Meta AI / Other: ________

### Proposed additions (not in the approved proposal — check with the instructor first)

These target gaps the board revealed. Each adds well under a minute.

**After each task (single ease question):**
"Overall, how easy or difficult was this task?" 1 = Very difficult … 7 = Very easy

**After each prototype:**
- "How well do you understand where ChatGPT's memories about Alex came from?" 1 = Not at all … 5 = Completely *(targets RQ1 and T2)*
- "If Alex deleted a chat, how sure are you about what would happen to memories from it?" 1 = Not at all sure … 5 = Completely sure *(targets the deletion misconception and T4)*

**Part 4 comparison:**
- "Would you want to see where each memory came from in your own ChatGPT? Why or why not?" *(tests whether the extra detail is valued, per the methodology)*
- "ChatGPT now shows a written summary instead of a list. Which would you rather have, and why?" *(responds to the current-UI finding)*

---

## Analysis (summary)

- Type notes into the shared spreadsheet within 24 hours: one row per participant, one column per question and task.
- Thematic analysis: both researchers code P1–P2 independently, agree on a codebook, apply it to the rest, and map themes to RQ1/RQ2.
- Tasks: compare outcomes between A and B (for example "3/8 vs 7/8 found the Japan source") and note recurring wrong paths.
- Ratings: report medians and counts per prototype. The sample is too small for statistical testing.
- Quotes use participant codes only (P1, P2, …).
