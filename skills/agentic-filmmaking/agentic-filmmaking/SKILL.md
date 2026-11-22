---
name: agentic-filmmaking
description: Guide a filmmaker through making a film with AI agents, stage by stage and in cost order, from an idea or a finished screenplay to a released film, handing each stage to the right skill and stopping at each gate for the filmmaker's decision. Two ways in. With a screenplay, it starts at script notes and the shot table. With only an idea, it spends time on story first (whose story, what they want, what stands in the way, what changes), because a model will make beautiful shots of nothing. Keeps a status line per stage so any session can pick up where the last one stopped. Use when the user says "help me make a film with AI", "where do I start", "I have a screenplay", "I have an idea for a film", "what's next", "plan my AI film", "where am I in the film", or "walk me through it". Not the stage work itself: shots and stills (cinematic-shots), sound (film-sound), the cut and release (film-edit), titles and graphics (motion-graphics).
license: MIT
---

# Agentic filmmaking

This skill walks a filmmaker through the whole film and hands each stage to the skill that does the work. In this repository those four skills are in `skills/`:

- `cinematic-shots`: script notes, shot table, look rules, consistent characters, draft and hero stills, image-to-video, money.
- `film-sound`: narration, voices, dialogue, music, effects, the mix.
- `film-edit`: logging, the cut, captions, upscaling, delivery, disclosure, upload.
- `motion-graphics`: titles, lower thirds, charts, maps and animation drawn in code.

This skill holds the order, the gates and the status. It does not repeat the stage skills; open the one named at each stage.

## The rules over every stage

1. **The filmmaker conducts; the agent plays.** The agent generates, measures, prices and logs options. What to keep, reject or change belongs to the filmmaker. Where the filmmaker has not decided, the agent asks or offers two or three options or a template with blanks. It never fills the gap with its own taste.
2. **The +1 is intent, not taste.** When something departs from what the filmmaker said they want, the agent flags it once, the filmmaker decides, and the decision goes in the production log.
3. **Cost order.** Words, then draft stills, hero stills, motion, sound, the cut. Fix each problem at the cheapest stage that shows it. Never pay for motion to find out what something looks like.
4. **Ask before spending and before publishing.** Before any paid job: what, how many, the estimated cost, and what is left under the session cap; then wait for a clear yes. Before any upload: ask, and default to private.
5. **Consent and rights.** A real person's face or voice needs their consent. Footage, music, fonts and logos that are not the filmmaker's need rights. Say where AI was used.
6. **Never delete.** Rejected work moves to `superseded/`. Every paid job and every decision is logged.
7. **The filmmaker talks to the agent directly.** Someone may help set up the first session, but notes do not pass through a middleman. "Change this" goes from the filmmaker to the agent and is logged in the filmmaker's words.

## Start: which way in, and the project folder

Ask two questions:

1. **What do you have?** A finished screenplay, a treatment or outline, or an idea.
2. **What is this film for, and how long is it?** A festival short, the opening scene of a feature to raise money, a pitch, a personal piece. A first realistic win is often one finished scene, not a whole film.

Then set up one folder per film. `cinematic-shots` lists its files; this skill adds `status.md`, with one line per stage below: not started, in progress, waiting on the filmmaker, or done (with the date and what was approved). Ask the filmmaker for a spending cap for this session. The agent never sets it.

## Stage 1a. With an idea: story first

A model will draw anything it is asked for, so the hard part moves to deciding what to ask for. A film without a story is a sequence of pretty shots. Time spent here is the cheapest time in the whole film.

The agent asks; the filmmaker answers in their own words. Do not write the story for them.

- **Whose story is it?** One person (or creature, or crew) the audience follows.
- **What do they want?** Something concrete enough to picture.
- **What stands in the way?** Another person, the world, or themselves. Without opposition there is no conflict, and without conflict nothing happens.
- **What do they do about it, and what does it cost them?**
- **What has changed by the end?** In them, or in the world. An ending can be open, but it should be chosen, not abandoned.
- **Where does it start?** As late as possible, in a moment that already shows the want or the trouble.
- **What is the one image this film cannot do without?** It often anchors the look later.

Then, in order, each approved before the next:

1. **A logline:** one sentence with the person, the want and the obstacle.
2. **A one-page treatment** in the present tense: what we see and hear, beginning to end.
3. **A short scene in screenplay form.** Scene heading (place, day or night), action lines in the present tense describing only what can be seen or heard, then dialogue under the character's name. The agent can format the filmmaker's words; the words stay theirs.

Check the story before it becomes pictures. Can the filmmaker tell it in thirty seconds? Does each scene change something? Would the film lose anything if this scene were cut? Offer these as questions, never as rewrites.

Gate: the filmmaker approves the scene. Then go to stage 2.

## Stage 1b. With a screenplay: notes, then conversion

Use `cinematic-shots`, section 1. First come notes on the finished script (format, continuity, period, rights), each answered by the writer, after the writer has stated their intent. Then the screenplay becomes a scene list and a shot table, with no images yet.

Gate: the writer has answered every note. Go to stage 2.

## Stage 2. Shot table and register

Use `cinematic-shots`. Each row has one action and one camera move, with references, a first frame and an end state. The register gives every character, place and prop one fixed description.

Gate: the filmmaker has corrected and approved every row. A row with a blank that generation needs does not go forward.

## Stage 3. Look rules and draft storyboard

Use `cinematic-shots`, sections 2 to 5. Write the look rules once, in the filmmaker's words. Make draft stills of the whole scene from cheap models, plus reference sheets for the main characters and places. Show them on contact sheets as a draft storyboard. Check every still against its row, the look rules and the references.

Gate: **the storyboard review.** This is the last cheap moment to change the film. The filmmaker keeps or rejects every frame with a reason and marks the frames that become hero stills.

## Stage 4. Budget gate

Use the money section of `cinematic-shots`.

1. Run a **test budget**: one shot through a hero still and one clip.
2. Price the rest from what that cost, on three lines: hero stills, motion, sound.
3. For each shot the filmmaker decides: generate it, shoot it live, or cut it.
4. Choose the order with `film-sound` (section 4):
   - **Voice first:** narration is voiced and measured before the clips, and the clips are generated to those lengths.
   - **Picture first:** clips first, narration fitted to them.

Gate: the filmmaker approves the budget and the cap.

## Stage 5. Hero stills and motion

Use `cinematic-shots`, sections 4, 6 and 7. Hero stills only for approved frames. Then image-to-video, one gentle move per clip. Check four frames of every clip. After two failed tries on one shot, stop and offer redesigns.

Gate: every clip kept or rejected by the filmmaker, with a reason.

## Stage 6. Sound

Use `film-sound`. Plan what is heard shot by shot. Write narration for the picture, voice it, and lay each line on its shot. Then dialogue, lip sync or dubbing, music from a cue sheet, effects, and the mix.

Gate: the filmmaker has listened to the mix.

## Stage 7. The cut

Use `film-edit`. Log the clips and assemble them in shot-table order. The filmmaker watches and gives cut notes; the agent turns each note into a change, renders a new numbered version, and logs it. Repeat until the cut is the filmmaker's.

Gate: picture lock, the filmmaker's word.

## Stage 8. Titles and graphics

Use `motion-graphics`. Set the house style once, time every element to the locked cut, and composite over the clean footage. Graphics never go into generated footage.

Gate: the filmmaker approves proof frames, then the render.

## Stage 9. Finish and release

Use `film-edit`. Captions. Upscale last, clip by clip, after picture lock. A full final viewing. Then delivery files, credits and AI disclosure, signed by the filmmaker, and an upload only on a yes, private first.

Gate: the filmmaker signs the credits and the disclosure.

## "Where am I?"

When a session starts, or the filmmaker asks what is next:

1. Read `status.md`, the production log and the cost log.
2. Report each stage in one line: done, in progress, or waiting on the filmmaker. Give the spend so far against the cap.
3. Name the next gate and the one decision it needs from the filmmaker.
4. Resume at the first stage that is not done.

Never mark a stage done on the agent's own judgment. A finished render is not an approval, and silence is not a yes.

## Going back

Going back is normal; it costs the price of the stage being redone. A story change after stage 3 means new stills for the affected rows. A look change after stage 5 means new clips. Before going back, say which rows and stages it touches and roughly what it will cost. Move what is replaced to `superseded/`. Update `status.md`.
