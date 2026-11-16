# Interview — Current ChatGPT Memory Design

We interview people about ChatGPT's **current** memory settings, then build the redesign from what they tell us. This replaces testing Prototype B first.

Background questions, demographics and the persona Alex are in [README.md](./README.md). This file covers the new interview.

## Setup

- **Length:** about 30 minutes.
- **Roles:** one researcher asks the questions. The other takes notes. No audio or video recording.
- **Materials:** consent form, the scenario card for Alex, and the current-ChatGPT screenshots (row 00 on the board, or `redesign-ai-memory-assets/cur-*.png`) shown full-screen.
- **Use Alex only.** Don't open the participant's own ChatGPT account or a researcher's real account. If the participant brings up their own memories, they don't need to share specifics.
- **Don't show Prototype B.** Participants should react to today's design without knowing what we have in mind.

Before running sessions, get the missing screenshots (TODO #2): the Memory summary **Manage** dialog, the "saved memories" list, the delete confirmations and the "Memory updated" note in a chat. Swap any real memories for Alex's.

## Interviewer rules

- Ask the open question first. Use the probes only if the participant doesn't bring the topic up themselves.
- Stay neutral. Don't say whether an answer is right, and don't explain how memory actually works until the debrief.
- If they say "I don't know", ask "What would be your best guess?"
- Write down their exact words for anything that sounds like a pain point or a wish.

## Part 1 — Introduction and consent (3 min)

> "Thanks for joining. We're studying how people understand and manage what AI assistants remember about them. This takes about 30 minutes. I'll ask about how you use AI assistants, then show you some screens from ChatGPT and ask what you think of them. There are no right or wrong answers. We're looking at the design, not at you. We won't record audio or video, and your notes will use a code instead of your name."

Collect the signed consent form before continuing.

## Part 2 — Background (7 min)

Use questions 1–7 from the README. If time is short, keep Q3 (how ChatGPT decides what to remember), Q5 (deleting a conversation) and Q6 (memory settings).

## Part 3 — Walkthrough of the current design (12 min)

Read the scenario card: *"Alex is a student in Seattle who uses ChatGPT for everyday things. Imagine this is Alex's account."* Then show each screen in order.

### 3a. Finding memory (screen 1: chat home and profile menu)

1. Suppose Alex wants to see what ChatGPT remembers about them. Where would you look first? Point to it.
   - Probe: Why there?
2. *(Show screens 2 and 3: Settings → Personalization.)* Memory is here, under Personalization. Is that where you expected it?
   - Probe: What would you call this section?

### 3b. Seeing what is remembered (screen 3 and the Memory summary)

3. Take a moment to look at this screen. What do you think it's telling you?
4. What do you think ChatGPT remembers about Alex, based on this screen?
5. ChatGPT shows memory as a written summary. Is that useful, or would you want it shown some other way?
   - Probe: What would be easier to check?
6. *(Point to the "saved memories" link.)* What do you think this link does? How is it different from the summary?

### 3c. Where memories come from

7. Pick one thing ChatGPT remembers about Alex. How do you think ChatGPT learned it?
8. Is there anywhere on these screens that tells you?
   - Probe: Would you want to know? Why or why not?
9. What would you expect to happen when ChatGPT saves something new? *(Show the "Memory updated" note if you have it.)*

### 3d. Removing a memory

10. Suppose Alex wants ChatGPT to forget one thing. How would you do it on these screens?
11. *(Show the delete confirmation.)* What do you think happens after you click this?
    - Probe: Is it gone right away? Could you undo it?
12. Suppose Alex deletes a whole conversation. What do you think happens to anything ChatGPT remembered from it?
    - Probe: Is there anything on these screens that tells you?

### 3e. Overall impressions

13. How confident are you that you know what ChatGPT remembers about Alex? *(1–5 scale, Q1 in the README)*
14. How much do you agree: "I would feel in control of what ChatGPT remembers about Alex"? *(1–5 scale, Q2 in the README)*
15. What was the most confusing or frustrating part of these screens?
16. Was there anything you liked or would keep?

## Part 4 — Ideas for a redesign (6 min)

1. If you could change one thing about how ChatGPT handles memory, what would it be?
2. Imagine an ideal memory page. What would be on it? *(If they want to, let them sketch on paper.)*
3. What would make you trust that ChatGPT forgot something?
4. Are there things ChatGPT should never remember, or should ask before remembering?
5. Would you rather manage memory in Settings, inside the chat, or somewhere else?

Only after they answer the open questions, ask how they'd react to each of these ideas. Read them in a different order for each participant.

- Seeing which chat each memory came from
- A list of memories instead of a written summary
- A warning that some memories come from chats you deleted
- Being able to undo a forget

For each idea: "Would this help you? Why or why not?"

## Part 5 — Wrap-up (2 min)

Ask the demographics questions from the README. Then read the debrief:

> "Thanks. To clear things up: in ChatGPT, deleting a chat doesn't always remove memories that came from it. Saved memories are managed separately, in Settings → Personalization. You can check your own account later if you want to."

## After each session

- Type up the notes within 24 hours, one row per participant. Use participant codes (P1, P2…) only.
- Write each pain point and each wish on its own line. Mark which question it came from.

## Turning interviews into a redesign

1. After all sessions, sort the pain points and wishes into groups (affinity mapping).
2. Count how many participants raised each group. A group raised by two or more people goes into the redesign.
3. For each design change, record the group it fixes and the participants who raised it:

| Pain point or wish | Participants | Design change |
|---|---|---|
| | | |
