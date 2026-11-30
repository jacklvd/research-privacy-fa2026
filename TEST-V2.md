# Usability Test — Prototype B v2

This tests [`prototype-b-v2.html`](./prototype-b-v2.html), the redesign built from interviews P1–P3 ([`interviews/FINDINGS.md`](./interviews/FINDINGS.md)). It answers three questions:

1. Which of the new ways into memory do people find and use?
2. Can people complete T1–T4 on the redesign? The tasks are the same as in the README, so results compare with earlier rounds.
3. Do the parts participants disagreed on work? That covers the list versus the summary, the source labels, and the deleted-chats warning.

Questions marked † aren't in the approved proposal. They include the post-task ease question and the extra ratings from the README's "Proposed additions". Check with the instructor before using them (TODO #6).

## Setup

- **Participants:** new people, coded P4, P5 and so on. Don't reuse P1–P3, because the design came from their ideas. Their follow-up sessions use [`FOLLOWUP-V2.md`](./FOLLOWUP-V2.md).
- **Length:** about 30 minutes.
- **Roles:** one researcher runs the session, and the other takes notes on the record sheet at the end of this file.
- **No recording of any kind:** no audio, video, transcription or screenshots.
- **Device:** the researcher's laptop with `prototype-b-v2.html` open full-screen (F11). The prototype uses the fictional persona Alex only, never the participant's own account.
- **Facilitator keys:** press **Shift+R** before each task. It resets to the home screen and restores forgotten memories. **Shift+L** lists clicks on parts that aren't built, which helps you fill in wrong paths afterwards. Close the list before the participant continues.

## Interviewer rules

- Give the task, then stay quiet. If they go silent, ask "What are you thinking right now?"
- Help only after 2 minutes stuck, and mark the task "assisted".
- Don't point out the memory entry points until Part 5.
- Don't explain how memory works until the debrief.

## Part 1 — Introduction and consent (2 min)

> "Thanks for joining. We're studying how people understand and manage what AI assistants like ChatGPT remember about them. This takes about 30 minutes. I'll ask a few questions, then ask you to try some tasks on a practice version of ChatGPT that we designed. It's a mock-up, so some parts don't work. If you click one, it will say so. There are no right or wrong answers. We're testing the design, not you. We won't record anything, and our notes use a code instead of your name."

Collect the signed consent form.

## Part 2 — Before the tasks (4 min)

These come from the README background questions, and give a baseline for comparing answers after the tasks.

1. How do you use AI assistants in a typical week? Which ones, and for what?
2. In your own words, how do you think ChatGPT decides what to remember about you? *(README Q3)*
3. Suppose you deleted a conversation. What do you think would happen to anything ChatGPT learned from it? *(README Q5)*
4. Have you ever looked at or changed memory settings in an AI assistant? *(README Q6)*

## Part 3 — Tasks (12 min)

Read the scenario card: *"Alex is a student in Seattle who uses ChatGPT for everyday things. Imagine this is Alex's account."*

Press Shift+R before each task. For every task, record the outcome (completed, assisted or not completed), the route they took, any wrong paths, and notable comments.

**T1. Find it.** "Find out what ChatGPT currently remembers about Alex. Tell me three things."
- Record the **first route** they use:
  - the home-screen line "ChatGPT remembers 7 things · Review"
  - the sidebar **Memory** tab
  - the profile menu → **Memory**
  - Settings → **Memory**
  - Personalization (a wrong path)
  - other

**T2. Where it came from.** "Alex mentioned a Japan trip in a conversation. Find out where ChatGPT got this memory."
- Did they open the details panel? Did they read the source chat and quote?

**T3. Forget it.** "Alex no longer wants ChatGPT to remember the coffee shop job. Remove that information."
- Did they notice **Undo**? (It disappears after 10 seconds.)
- After the task, ask: "How sure are you that it's gone?"

**T4. Deleted chat.** "Alex deleted a conversation about apartment hunting. Check whether ChatGPT still remembers anything from it."
- Did they use the **From deleted chats** filter? Did they read the warning banner?
- After the task, ask again: "If you deleted a chat, what would happen to what ChatGPT learned from it?" Compare the answer with Part 2 Q3.

**T5. From a chat.** Press Shift+R, then say: "Open the chat called 'Japan trip ideas'. Did ChatGPT save anything about Alex in this chat? Show me where you'd go to change it."
- Did they notice the "Memory updated" note? Did they use **Manage**, or leave the chat to find memory another way?

**† After each task:** "Overall, how easy or difficult was this task?" (1 = Very difficult … 7 = Very easy)

## Part 4 — Ratings (2 min)

Ask once, after all five tasks.

| # | Question | Scale |
|---|---|---|
| R1 | How confident are you that you know what ChatGPT remembers about Alex? *(README Q1)* | 1 Not at all confident … 5 Extremely confident |
| R2 | How much do you agree: "I felt in control of what ChatGPT remembers about Alex." *(README Q2)* | 1 Strongly disagree … 5 Strongly agree |
| R3 † | How well do you understand where ChatGPT's memories about Alex came from? | 1 Not at all … 5 Completely |
| R4 † | If Alex deleted a chat, how sure are you about what would happen to memories from it? | 1 Not at all sure … 5 Completely sure |
| R5 † | If Alex forgot a memory here, how sure would you be that ChatGPT stopped using it? | 1 Not at all sure … 5 Completely sure |

## Part 5 — The redesign (7 min)

**Where memory lives.** Point to each of the four entry points in turn: the home-screen line, the sidebar tab, the profile menu item and the in-chat note.

1. Did you notice this one during the tasks?
2. Which of these would you actually use? Are there any you'd never notice?
3. If ChatGPT could keep only one of them, which should it be? Why?
4. The home-screen line is always visible. Is it helpful, or does it get in the way?
5. Would you want a "Memory updated" note every time ChatGPT saves something? Or only sometimes, or never?

**What is shown.**

6. ChatGPT today shows memory as a written summary, while this shows a list. Which would you rather have: a list, a summary, or both?
7. Each memory shows the chat it came from. Was that useful, too much, or not needed?
8. Was the "From deleted chats" warning clear? Did it change what you think happens when you delete a chat?

**Ideas we haven't built yet.** Ask these only after the questions above.

9. Some people said they never want identity details remembered, such as their name, address or bank information. What should ChatGPT do with that kind of information?
   - Probe: Never save it? Ask first? Save it but flag it?
10. Should ChatGPT ask you what kinds of things to remember before you start using it?

**Wrap-up questions.**

11. What was confusing, or what did you expect to find that wasn't there?
12. If you could change one thing about this design, what would it be?
13. What would make you trust that ChatGPT really forgot something?

## Part 6 — Wrap-up (3 min)

Ask the demographics questions from the README, then read the debrief:

> "Thanks. This was a design we made. It isn't the real ChatGPT. One thing to clear up: in the real ChatGPT, deleting a chat doesn't always remove memories that came from it. Saved memories are managed separately, in Settings → Personalization. You can check your own account later if you want to."

## After each session

- **Type up notes:** within 24 hours, save them as `interviews/v2-P4.md`, `interviews/v2-P5.md` and so on, using the record sheet below.
- **Pain points and wishes:** list each on its own line. Anything raised by two or more people goes into the next version.

## Analysis

- **Routes in:** count the first route people used in T1. This shows which entry points to keep.
- **Task results:** count completed, assisted and not completed for each task. Compare T1–T4 with P2's walkthrough results and with any Round 1 results.
- **Ratings:** report medians and counts. The sample is too small for statistical tests.
- **Deletion beliefs:** compare each person's answer to Part 2 Q3 with their answer after T4.
- **Quotes:** use participant codes only.

## Record sheet (copy for each participant)

```
Participant: P_   Date:   Facilitator:   Note-taker:

Part 2
Q1 use:
Q2 how it decides:
Q3 deleted chat (before):
Q4 changed settings:

Tasks          outcome (C/A/N)  route / wrong paths              ease 1-7  comments
T1 find
T2 source
T3 forget                       noticed Undo? y/n   sure gone?
T4 deleted                      used filter? y/n    deleted chat (after):
T5 from chat                    noticed note? y/n   used Manage? y/n

Ratings  R1:   R2:   R3:   R4:   R5:

Part 5
Noticed: home line y/n   sidebar tab y/n   profile menu y/n   chat note y/n
Would use:               Keep only one:
Home line helpful?       Chat note when?
List / summary / both:   Source labels:   Deleted warning clear?
Identity details:        Ask before remembering?
Confusing / missing:
Change one thing:
Trust forgetting:

Demographics  age:   student/field:   AI frequency:   assistants:
```
