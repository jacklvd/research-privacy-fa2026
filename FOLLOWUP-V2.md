# Follow-up — P1–P3 on Prototype B v2

A follow-up session with the three people we first interviewed (P1–P3). Prototype B v2 ([`prototype-b-v2.html`](./prototype-b-v2.html)) was built from their answers ([`interviews/FINDINGS.md`](./interviews/FINDINGS.md)). This session checks three things:

1. Do the changes fix the problems each person raised?
2. Did we get their views right? This is a member check of our notes and findings.
3. Can we fill gaps in the first round of data?

New participants (P4 onward) use [`TEST-V2.md`](./TEST-V2.md) instead. These sessions use the same tasks, but report P1–P3 separately, because they suggested many of the ideas and may favor them.

Questions marked † aren't in the approved proposal. Check with the instructor before using them (TODO #6).

## Before contacting anyone

- **P3:** sort out the recording question first. P3's file is a word-for-word transcript, but the protocol said there would be no recording. Ask the instructor how to handle it before re-contacting P3.
- **Consent:** collect a new signed consent form at the start of the session. This is a new session.
- **Prep:** re-read the person's notes in `interviews/` and their row in the table below. Print their notes so you can show them in Part 4.

## Setup

- **Length:** about 25 minutes.
- **Roles:** one researcher runs the session, and the other takes notes.
- **No recording of any kind:** no audio, video, transcription or screenshots.
- **Device:** the researcher's laptop with `prototype-b-v2.html` open full-screen (F11), using the fictional persona Alex only.
- **Facilitator keys:** press **Shift+R** before each task. **Shift+L** lists clicks on parts that aren't built.

## Interviewer rules

- **Tasks first, ideas later.** Let them try the design before saying which changes came from them. Otherwise they may praise their own idea instead of testing it.
- **Stay neutral when reading back their wish.** Say "We tried to address it", not "We did what you asked". Make it easy for them to say it doesn't work.
- **Stuck on a task:** help only after 2 minutes, and mark the task "assisted".

## What each person said last time

Use this table in Part 3 and Part 4. Don't read it out before the tasks.

| | Said last time | What v2 changed | Gap to fill this time |
|---|---|---|---|
| **P1** | Memory is "buried deep in the settings". Wants it "on the front page". Wants memories "organized better". Wants to "know exactly which conv connect with which memories". | The home-screen line "ChatGPT remembers 7 things · Review", a list of memories, and a source chat for each memory | Q5 was never answered: what happens to memories when you delete a chat? No ratings were collected. |
| **P2** | Went through every setting and needed help. Wants memory as "a specific tab with all the info". Liked the summary overview and being able to edit it. "I will never 100% trust that ChatGPT forget something." Had asked ChatGPT in a chat to delete a memory. | A sidebar Memory tab, forget with Undo, and the in-chat "Memory updated · Manage" note | The list replaces the summary they liked. Does that lose something for them? |
| **P3** | Didn't know memory settings existed, and would ask ChatGPT where to find them. Would put memory "under account". Thought deleted chats work like the iPhone "Recently Deleted" folder. Not comfortable with identity details being stored, but fine with research progress. Thought ChatGPT should ask before remembering. | Memory in the profile (account) menu, the in-chat note, and the deleted-chats filter with its warning | What did "under account" mean: the profile menu, or Settings › Account? Did they want *categories* of memory controlled? (Only the generated summary says so.) No ratings or task results were collected. |

## Part 1 — Welcome back and consent (2 min)

> "Thanks for coming back. Last time you told us how you think about ChatGPT's memory. We've since designed a new version, partly based on what people said. Today I'll ask you to try a few tasks on it, then ask what you think of the changes. It's a mock-up, so some parts don't work. If you click one, it will say so. It's fine to say something doesn't work for you. That's the most useful thing you can tell us. We won't record anything, and our notes use a code instead of your name."

Collect the signed consent form.

## Part 2 — Tasks (9 min)

Read the scenario card: *"Alex is a student in Seattle who uses ChatGPT for everyday things. Imagine this is Alex's account."* Press Shift+R before each task.

These are the same tasks as [`TEST-V2.md`](./TEST-V2.md), so results can be compared with P4 onward. Record the outcome (completed, assisted or not completed), the route, any wrong paths, and comments.

**T1. Find it.** "Find out what ChatGPT currently remembers about Alex. Tell me three things."
- Record the first route: home-screen line / sidebar tab / profile menu / Settings / Personalization (a wrong path) / other.

**T2. Where it came from.** "Alex mentioned a Japan trip in a conversation. Find out where ChatGPT got this memory."

**T3. Forget it.** "Alex no longer wants ChatGPT to remember the coffee shop job. Remove that information."
- Did they notice Undo? Ask: "How sure are you that it's gone?"

**T4. Deleted chat.** "Alex deleted a conversation about apartment hunting. Check whether ChatGPT still remembers anything from it."

**T5. From a chat.** Press Shift+R, then say: "Open the chat called 'Japan trip ideas'. Did ChatGPT save anything about Alex in this chat? Show me where you'd go to change it."

**† After each task:** "Overall, how easy or difficult was this task?" (1 = Very difficult … 7 = Very easy)

## Part 3 — Your ideas, revisited (7 min)

Ask the general questions first, before naming anything they said last time.

1. Compared with ChatGPT today, what's different here? What stood out?
2. Does anything here fix a problem you've had with ChatGPT's memory?
3. Is anything here worse than today's ChatGPT?

Then go through each of **their** points from the table, one at a time:

> "Last time you mentioned *[their point, in their words]*. We tried to address it with *[the change, pointing to it on screen]*. Does this do what you had in mind?"

- Probe: What's missing? What would you change about it?
- Record each point as **fixed**, **partly fixed** or **not fixed**, in their words.

Then ask about ideas that came from other people:

4. *(Point to the four ways into memory: the home-screen line, the sidebar tab, the profile menu item and the in-chat note.)* Different people wanted memory in different places, so we put it in all four. Which would you use? If ChatGPT kept only one, which should it be?
5. ChatGPT today shows a written summary, while this shows a list. Which would you rather have: a list, a summary, or both?
6. Some people said they never want identity details remembered, such as their name, address or bank information. What should ChatGPT do with that kind of information? Never save it, ask first, or save it but flag it?

**Questions for one person only:**

- **P1:** "If you deleted a conversation, what do you think would happen to anything ChatGPT learned from it?" This is README Q5, which wasn't recorded last time. Then ask: "Does the deleted-chats warning match what you expected?"
- **P2:** "Last time you liked the summary and being able to edit it. Does the list give you that, or is something lost?" Then ask: "Would anything here make you trust that ChatGPT forgot something?"
- **P3:** "You said you'd put memory under Account. Is the profile menu what you meant, or somewhere else?" Then ask: "You said ChatGPT should ask before remembering. What would that look like?" And: "Would you want to choose which *kinds* of things it remembers, or decide one memory at a time?"

## Part 4 — Did we get it right? (4 min)

**Their own notes.** Show the person their typed-up notes from last time, and only theirs.

1. Is this an accurate picture of what you said? Is anything wrong or missing?
2. Has anything changed since then? For example, have you looked at your own memory settings?

**The overall findings.** Read these out:

- Nobody we spoke to had used the memory settings before.
- Memory was hard to find, and everyone wanted it easier to get to.
- People turned to the chat itself to ask about or delete memories.
- People wanted memory for useful context, like work or projects, but not for identity details.

3. Does this match your experience? Is there anything we got wrong or left out?

## Part 5 — Ratings and wrap-up (3 min)

| # | Question | Scale |
|---|---|---|
| R1 | How confident are you that you know what ChatGPT remembers about Alex? *(README Q1)* | 1 Not at all confident … 5 Extremely confident |
| R2 | How much do you agree: "I felt in control of what ChatGPT remembers about Alex." *(README Q2)* | 1 Strongly disagree … 5 Strongly agree |
| R6 † | Compared with ChatGPT today, does this design make you feel more or less in control of what it remembers? | 1 Much less … 3 About the same … 5 Much more |

Last question: "If you could change one more thing, what would it be?"

Ask the README demographics questions only if they weren't recorded last time. P1's are missing, and P3 gave only their job.

Debrief:

> "Thanks again. This is a design we made, not the real ChatGPT. As a reminder, in the real ChatGPT, deleting a chat doesn't always remove memories that came from it. Saved memories are in Settings → Personalization."

## After each session

- **Type up notes:** within 24 hours, save them in `follow-up-interview/` and start the file with "Follow up on P#". Add the analysis to `follow-up-interview/ANALYSIS.md`.
- **Correct earlier notes:** if they corrected anything in Part 4, note the correction in the follow-up file. Don't edit the original notes. Update `interviews/FINDINGS.md` to match.

## Analysis

- **Their own points:** for each person, list each point and whether they rated it fixed, partly fixed or not fixed. Anything "not fixed" or "partly fixed" goes into v3.
- **Report separately:** keep P1–P3 task results and ratings apart from P4 onward. You can compare them, but don't pool them.
- **Ways in:** combine P1–P3's "keep only one" answers with the T1 route counts from `TEST-V2.md` to choose which entry points to keep.
- **Member check:** record any finding a participant disagreed with, and revise `FINDINGS.md` if more than one person disagrees.

## Record sheet (copy for each participant)

```
Participant: P_   Date:   Facilitator:   Note-taker:   New consent signed: y/n

Tasks          outcome (C/A/N)  route / wrong paths              ease 1-7  comments
T1 find
T2 source
T3 forget                       noticed Undo? y/n   sure gone?
T4 deleted                      used filter? y/n
T5 from chat                    noticed note? y/n   used Manage? y/n

Part 3
What's different / fixes / worse:
Their points (fixed / partly / not fixed, in their words):
  1.
  2.
  3.
Keep only one way in:            List / summary / both:
Identity details:
Questions for this person only:

Part 4
Own notes accurate? corrections:
Changed since last time:
Findings match? disagreements:

Ratings  R1:   R2:   R6:
One more change:
```
