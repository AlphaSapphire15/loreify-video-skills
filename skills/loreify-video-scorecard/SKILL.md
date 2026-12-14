---
name: "loreify-video-scorecard"
description: "Grade a Loreify video with a fixed scorecard and pass marks before building, before voice credits and after render. Use for every Loreify video build and for \"audit this video\"."
---

# Loreify video scorecard: grade first, build second, spend last

Why this exists: on Nov 26 2026 a full 35-shot video was built before anyone graded the hook. It scored 6 out of 10, and the owner had to ask for the audit himself. The cause was two things: the gates had no pass mark, and Claude skipped gates that were already written down. This skill fixes both. It runs inside every Loreify video build (`loreify-dungeon-shorts`, `loreify-map-explainer`, `loreify-invented-it-videos`) and can run alone when the owner says "audit this video".

## Rules
- The owner never has to ask for an audit. Every stage below runs by itself, and its scores are shown to the owner without being asked.
- No building past a stage that has not passed. No ElevenLabs, Higgsfield or render spend until the receipt is all PASS, or the owner waives a named item in writing.
- Claude's own score never counts. Scores come from two independent graders that did not build the video (subagents, model sonnet). The score for an area is the lower of the two.
- Never skip a gate silently. A skipped gate is written as SKIPPED on the receipt with the reason.
- Graders are models giving opinions. Say so every time. A pass is a better guess, not proof of a viral video.
- Replies to the owner: plain English, bullets of one sentence each, fourth grade level, no em dashes, and end with the exact next prompt in a code block.

## The scorecard
Each hook area has 5 yes or no items worth 2 points. The body has 10 items worth 1 point. A grader must point at a frame time or a script line for every "yes".

### Visual hook (first 3 seconds), 10 points
1. Frame 0 shows the main character facing the camera at 30% or more of the frame height.
2. The strange thing the video is about is on screen by 1.0 s (the bat poop, the hidden stair, the mimic).
3. Something goes wrong on screen by 2.0 s and it leaves a mark (a hit, a break, a fall), not only a reaction face.
4. With captions hidden and no sound, a stranger can say what went wrong and who it cost.
5. The picture changes every 0.5 to 1.5 s, and nothing overlaps, is cut off, or covers a face.

### Written hook, 10 points
1. A headline or stamp is on screen from frame 0 and reads on a phone (check the frame shrunk to 360 px wide).
2. It is a flat claim or a blame to "you", not a maybe or a question mark.
3. It contains the odd words of the video.
4. The gold caption word in the first 3 s is the odd word, not a filler word.
5. A second written thing lands on the consequence by 2.0 s (NO, MISS, CRITICAL HIT), clear of the captions.

### Verbal hook, 10 points
1. The first line is 12 words or fewer and says "you" or "your".
2. The odd word is spoken by 1.5 s.
3. The cost is in the same sentence or the very next one.
4. The first line opens a question the video answers later. It does not explain itself.
5. A promise line by 8 s says what is coming (how many things, a fix, a question at the end).

### Rest of the video, 10 points
1. No shot is held over 3 s, and the average shot is 2.5 s or less.
2. From 3 to 8 s there is a new picture at least every 1.5 s.
3. On mute, every line shows its own picture.
4. A 10-year player names one thing they did not know, and it comes before the halfway mark.
5. A brand new player can retell the video in two sentences.
6. Never more than 3 text things on screen at once, captions included.
7. The subject fills 30% or more of the frame in at least 2 of every 3 shots, and empty floor or sky is never more than a quarter of the frame.
8. Every character who matters is seen before the moment they are needed.
9. The payoff or answer stays on screen for 2 s or more, and the video ends on a question or a loop.
10. The Loreify part is 10% of the length or less and the end card is 2 s or less.

### Must-pass items (any NO blocks the video, whatever the score)
- Every rule said or shown is checked against the 2024 rules with a quoted source.
- The clip check prints CLEAN.
- Nothing is claimed about Loreify beyond what it really does. The word "AI" is not used.

## Pass marks
- Visual hook 8, written hook 8, verbal hook 8, rest of the video 7.
- Up to 3 rewrite rounds per stage. If it still fails, stop and tell the owner the scores and the best guess at why. A hook that cannot pass is often a topic problem.

## The stages (cheapest first)
### Stage A, paper (free, minutes, before any 3D work)
- Write 3 first lines, 3 headlines and a half-second table of the first 3 s in words.
- Graders score verbal and written for real, and visual from the description (mark it "estimate").
- Pass before building anything.

### Stage B, hook stills (free)
- Build only the first 3 to 4 seconds. Render 7 frames, one every 0.5 s.
- Put them directly above the closest benchmark reel's first 3 s. Use real frames when they are on disk (the `watch-reel` skill saves them). If only notes exist, write "graded from notes" on the receipt.
- Graders score visual and written from the frames.
- Pass before building the rest of the video.

### Stage C, full stills on the placeholder voice (free)
- One or two stills from every shot, plus the script.
- Graders score the rest of the video and re-score the hook.
- Also send the owner a short moving preview of the first 6 s when the build allows, because stills hide motion and Claude cannot hear.
- Run the three motion checks below on every beat where something hits, breaks, falls or flies. They are free and they run before the receipt.

### The three motion checks (added Nov 26 2026)
Why: on the bat poop video, eight graders who saw stills and the script all passed a final that still had a one-frame pose pop, a blast that hid the goblin for 16 frames, and three empty frames. These three checks found all of them in minutes.
1. **Blind mute read.** Render the beat with no captions, no cards and no sound. Give a fresh reviewer (a subagent, model sonnet) only a grid of every third frame with frame numbers. Do not give the script, the plan or the expected answer. Ask what happens, what caused what, where they could not tell, and what looks like a mistake. The beat passes when their account names the cause and the result. Keep in-world diagram labels only where the action needs them. Say every time that the reviewer is a model, not a person.
2. **Every-frame strip.** Tile every frame of the fastest second of the beat, plus the frames on each side of every cut. Look for a pose that pops in one frame, a subject hidden by an effect, sliding hands or feet, and a missing or empty frame. The collision check does not replace this.
3. **Brightness screen and repeat render.** Read the mean brightness of every frame (ffprobe signalstats YAVG). Open any jump over 4 units that is not a cut or a planned flash. Render four frames twice and compare their hashes; a difference means something is random per frame.
- Start any restaged beat with a rough small moving preview before polishing it. The rough one shows whether the cause, the result and the key object still read.
- A failed check is fixed before the receipt. Up to 2 fix rounds per beat, then tell the owner.

### Stage D, the receipt (before any credits)
Show the owner this table every time, without being asked:

```
SCORECARD            grader 1   grader 2   counts   pass mark   result
Visual hook
Written hook
Verbal hook
Rest of the video
Must-pass items                                              PASS / FAIL
GATES
Hook spec             PASS / SKIPPED (why)
Script council        ...
Cold final read       ...
Robotic wording pass  ...
Hook vs benchmark     ...   (real frames / graded from notes)
Clip check            ...
Fresh-eyes stills     ...
Blind mute read       ...   (which beats, model or person)
Every-frame strip     ...   (which seconds)
Brightness and rerun  ...
```

- Voice credits are only quoted as "ready to spend" when every line is PASS.
- If something failed or was skipped, say so first, then give the fix prompt, not the voice prompt.

### Stage E, after the final render (free)
- Re-score the first 3 s from the real render and run the automatic checks.
- Run the brightness screen on the whole final render, and the every-frame strip on its fastest second, because the final voice moves the timing.
- Deliver the final scores with the video.

## Real viewers outrank the scorecard
- When the owner wants a real grade, build 3 hook versions as 5 second clips and the owner posts them as trial reels at the same hour.
- The lowest 3 second skip rate at 24 to 48 hours wins, and only that version gets the full build.

## Keep the scorecard honest
- The scorecard is a guess until it is checked against real numbers.
- For every posted video, log its four scores next to its real 3 second skip rate, share of video watched and shares per 1K at 48 hours and 7 days in a results log.
- After 8 posted videos, report which items matched the real numbers. Drop or re-weight the ones that did not, and update this skill.

## When used alone ("audit this video")
- Run Stage C and Stage D on the stills and script that exist.
- Give the scores, the three biggest fixes in order, and what was not checked (motion, sound, real viewers).

## Cost
- Grading spends no ElevenLabs or Higgsfield credits.
- It does use Claude usage: two graders at up to three stages. Keep each grader to one read of the sheets.