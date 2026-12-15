# Follow-up Analysis

What returning participants said about Prototype B v2, compared with their first interview. Guide: [`FOLLOWUP-V2.md`](../FOLLOWUP-V2.md). First-round findings: [`interviews/FINDINGS.md`](../interviews/FINDINGS.md).

## P2

Sources:

- [`interview1.md`](./interview1.md): structured notes covering tasks, Part 3 and ratings.
- [`post-redesigned-interview.md`](../post-redesigned-interview.md): Long's raw transcript. It appears to be the same session, because it asks the P2-specific question about the summary they liked last time.
- [`interviews/interview2.md`](../interviews/interview2.md): P2's first interview, Nov 29, on their own ChatGPT.

### Before and after

| | First interview (own ChatGPT) | Follow-up (B v2, Alex) |
|---|---|---|
| Finding memory | Went through every setting and needed help (W1 assisted) | Went straight to the sidebar **Memory** tab (T1 completed, ease 7) |
| Confidence (1–5) | 3 | 4: "still some doubt this is not everything" |
| Control (1–5) | 2 | 4: "not sure what is hidden" |
| Compared with ChatGPT today (R6) | — | 4, more control |
| Summary or list | Liked the summary overview and being able to edit it | Prefers the list: "I like scrolling down more than going like from left to right" |
| Trust that a memory is forgotten | "I will never 100% trust that ChatGPT forget something" | "Not sure how much can trust that the memory is being 100% delete" |
| Identity details | Doesn't want identity kept | "I never want ChatGPT to remember/save any of my personal information but I doubt that will change anytime soon" |

The two rating columns measure different things. The first is about P2's own account in the real ChatGPT. The second is about Alex in a mock-up. So the rise from 3 and 2 to 4 and 4 is encouraging, but it isn't a measured improvement.

### P2's points from last time

| Point | Status | Evidence |
|---|---|---|
| Memory is hard to find; wants "a specific tab with all the info" | **Fixed** | Used the tab first in T1. "Much easier to find the memory setting compare to the original ChatGPT design." "I don't have to look for it in the setting." |
| Liked the summary overview and editing it | **Fixed for the overview; editing not tested** | Now prefers the list, which "helps me to identify what ChatGPT remembers about me easier". Edit isn't built in the prototype, so P2 couldn't try it. |
| Never fully trusts that a memory is forgotten | **Not fixed** | Same doubt after T3, even though they rated it 7, very easy. |
| Asked ChatGPT in a chat to delete a memory | **Not used** | In T5 they opened the Japan chat, then used the sidebar tab, not the in-chat "Memory updated · Manage" note. It's unclear whether they noticed the note. |

### New things P2 raised

- **"Is this everything?"** Seeing a clear list made P2 wonder what isn't on it: "I feel like I can control what ChatGPT is showing but not sure what is hidden". The doubt has moved from "where is memory?" to "is this all of it?". It's a reasonable doubt, because the real ChatGPT can also draw on past chats that don't appear as saved memories.
- **Newcomers.** P2 asked whether a new user would know to click Memory at all (transcript: "imagine like uh, newbie people seeing this screen. Will they, like, will the memory type [tab] will be the 1st thing that they click into?"). A tab makes memory easy to find only for people who already know it exists.
- **Memory as a reminder.** P2 would use the details panel to recall past decisions ("I don't really remember what options that ChatGPT gave me"). They'd also use it as a cue for "what not to tell ChatGPT". Seeing what is stored may change what people share.

### What this means for v3

| Change | Based on |
|---|---|
| Keep the sidebar Memory tab | P2 used it first, without help. Wait for P1 and P3 before dropping the other entry points. |
| Say what the list covers, and what it doesn't (for example "This is everything ChatGPT has saved. It may also use recent chats.") | P2's "not sure what is hidden" |
| After forgetting, say exactly what changed ("ChatGPT won't use this in new chats") instead of just "Memory forgotten" | P2's distrust, raised in both interviews |
| Add a short first-time explanation on the Memory tab | P2's newcomer concern; links to P3's "ask before remembering" |
| Build the Edit action | P2 valued editing in both interviews |
| Check whether the in-chat note is noticed before changing it | P2 didn't use it, but one person isn't enough |

### Caveats

- **T4 probably wasn't the intended task.** The notes say P2 "check[ed] all the memories left after delete a memory, couldn't find it anywhere". That describes checking the coffee shop memory from T3, not finding the apartment memory through the "From deleted chats" filter. Treat T4 as not tested. The deleted-chats warning is still untested.
- **Ceiling effect and bias.** Every task was rated 7, and P2 helped shape this design. `FOLLOWUP-V2.md` warns that returning participants may favor their own ideas.
- **Leading start.** The transcript opens by telling P2 that the design addresses their concern ("our team had tried to address it … bring the memories … into the home screen") before asking what they think. The guide says to run the tasks first and stay neutral.
- **Part 4 skipped.** P2 didn't check their first-round notes or the overall findings.
- **Recording.** `post-redesigned-interview.md` is a raw speech-to-text transcript. It raises the same recording question as P3, so check it with the instructor.
- **Possible names in the transcript.** It contains "Jason Chan" and "Caroline". These are probably transcription errors, but they read like real names in a pushed repo. Check them and replace them if they are names.
