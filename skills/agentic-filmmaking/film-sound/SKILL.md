---
name: film-sound
description: Plan, write, voice, time and mix everything a film's audience hears - narration and voice-over written to fit the picture and laid line by line on its shots, dialogue, lip sync and dubbing, presenter and avatar voices (with the person's consent), music (a cue sheet from the cut, picture timed to beats and sections, licensed or generated, with a rights record), effects and ambience, and the final mix and loudness. Use when the user says "write the narration", "voice-over", "voice this script", "fit the narration to the shots", "duck the ambience", "dub this into Spanish", "lip sync", "clone a voice", "score this", "music cue sheet", "sound effects", "mix the sound", "LUFS", or "make it hit the beat". The agent drafts, generates, measures and logs options; the filmmaker chooses. Not for generating shots, stills or image-to-video prompts (cinematic-shots); cutting, captions and subtitles, delivery and upload (film-edit); titles, lower thirds and animated graphics (motion-graphics).
license: MIT
---

# Film sound

Everything the audience hears. The agent drafts, generates, measures and logs options; the filmmaker decides what stays. The agent cannot hear, so every judgment it reports comes from a measurement, and the user's ears have the last word.

## Ground rules

- **The user's words are locked.** A script or line the user wrote is spoken as written, in order. If a line runs long or the voice will trip on a word, raise it with a proposed fix; do not edit it in. Some generators treat a script as a concept to expand: if a tool would do that, say so and let the user choose.
- **Offer, don't decide.** Voices, structures, music and takes come as two or three options, or a template with blanks. When a result departs from what the user said they wanted, flag it once, let the user decide, and log the decision.
- **Ask before spending.** Before any paid voice, music, effect, dubbing or lip-sync job, state the model, how many, the length and the estimated cost, and wait for a yes. A cheap job still needs the yes; an API key in the environment is not one. Test one line or one cue before the batch.
- **Cheapest stage first.** Fix wording before voicing, voicing before lip sync, timing before paying for clip lengths. Approve the actual audio before paying for anything that depends on it.
- **Consent and rights.** Cloning a real person's voice or face needs that person's consent, recorded before the job; that includes the user's own voice. Uploading a voice sample to a provider for cloning is sharing it. Every voice, music track, effect and reference recording gets a row in the rights record, references used only to measure included. Credit AI voices and music as AI.
- **Never delete, never re-fire.** Rejected takes move to a `superseded` folder. A submitted job may still be running even if the call timed out: check its status before submitting again. Log each kept item: model, job ID, actual cost, settings, and the user's decision.
- **Report what was measured.** A job can fail three ways: an error, a "completed" with no file, or no answer. Count partial batches ("6 of 8 lines"). Say "verified" with the number that shows it, or "not checked yet".

Blank sheets for everything below are in [sound-sheets.md](sound-sheets.md); the ffmpeg commands are in [mix-recipes.md](mix-recipes.md).

## 1. Plan what is heard

Start from the shot table. Ask the user to describe, beat by beat in their own words, what the audience hears, and turn that into a sound list: which sound owns each shot (narration, dialogue, the clip's own ambience, an effect, music, or silence). Decide ownership before writing a word. Keep the user's words for a quality ("boxy", "too clean") verbatim, and check what they meant before changing anything.

Narration gets a line only when it has a job the picture cannot do: context, a cause, a setup that pays off later, an interpretation backed by evidence, or a bridge between scenes. Where the picture, the clip's own sound or silence is enough, the job is "none".

## 2. Write narration for the picture

Ask which mode applies. **Create**: no structure yet, so offer at least two that could work. **Directed**: the user set the structure; carry it out without inventing alternatives. **Revision**: the user's latest notes are the truth, and everything they did not mention stays frozen.

Write for the ear:

- Complete spoken thoughts (a premise, what happened, what changed), broken where a speaker breathes, not where a caption line would.
- Concrete nouns and verbs, short sentences, active voice, nothing the voice cannot say.
- Do not describe what the picture shows; add what it cannot. A claim about motive or cause points to evidence, and background research is never presented as something on screen.
- Open with a question the film really answers. Foreshadow only what pays off. End by answering the opening question or deliberately leaving it open.

One documentary structure to offer, among others: name the large subject in a line; ground it in one specific, concrete case; draw the connection the audience has not made; turn on what happened instead of what was intended; end where the film leaves things. Its register: plain declarative sentences, with juxtaposed pictures doing the arguing. Offer structures by their moves, never as "in the style of" a named filmmaker.

Budget words by measured pace: voice a test line, measure words (or characters) per second, and check each line against its window. If a line will not fit, cut words or move part of its job elsewhere; never speed the voice up to cram. (One Japanese-narration source paces at 5 to 6 characters per second.)

Before voicing, test the draft four ways: delete each line (nothing lost? cut it); mute the narration (does the picture still carry the action?); listen without the picture (is there a thread?); swap a line for the clip's own sound or silence (stronger? give it back). Fix the one to three worst problems first, structure before wording. Show the script with its word count and estimated length, and get approval before voicing.

## 3. Voice it

- **Choose the voice.** Offer a few candidates with previews in the film's language and let the user pick; never auto-select. Prefer a voice native to the language. Keep one voice and one pace for a whole film, and record voice, model and settings in the voice sheet so later lines match.
- **Respell for the voice only.** Before generating, list the words a voice is likely to misread: names, foreign and technical terms, abbreviations, numbers, symbols, words with several pronunciations. Put corrections (a respelling or IPA) in a pronunciation map applied only to the text sent to the voice. The script and captions keep the real spelling.
- **Test first.** Voice one line and check pace, loudness, misreadings and what was actually said. Then voice the rest.
- **Per line or one pass.** One file per line gives per-shot control. Some voices drift in tone between separate requests; if yours does, voice the whole script in one pass and split it on the measured line timings. Test which holds on one shot first. Use delivery tags (laughs, whispers, an emotion) sparingly; on some services a tag carries forward until the next one, so check.
- **Keep the files.** One WAV per line with a stable name (`vo-012.wav`), its measured duration, and the text and settings that made it. Regenerate only lines whose text or settings changed. A failed line stays listed as missing.

## 4. Lay each line on its shot

There are two orders, and the user chooses.

**Picture first** (the clips exist). Fit the narration to the picture, not the reverse. The author's procedure, measured on one film: render one line per shot at one pace for the whole film; measure each; start each line 0.4 s into its shot and never closer than 0.35 s to the end of the previous line; if a line is longer than its shot, slow that clip by at most 10% and let the rest spill into the next shot. On that film 7 of 25 shots needed slowing, and the voice never lagged its picture by more than 1.8 s.

**Voice first** (the clips are not made yet, or the shots are stills and cards). Voice and measure the lines, set each shot's length from them, and let the picture cut in the silences between lines. The author's still-and-card films give each beat its line plus 0.85 s. Generating clips to measured lengths is cheaper than refitting paid clips of the wrong length.

Either way, fill in the timing table. When a line overflows, offer the choices (cut words with the user's approval, slow the clip within the limit, spill, split the line) and log the pick. Never truncate a line or speed up the voice without the user's yes.

## 5. Dialogue, lip sync and dubbing

**Dialogue.** One file per cue, numbered in order, with its duration converted to frames. Keep the display text separate from the text sent to the voice. Each character gets a voice sheet.

**Lip sync** depends on approved audio, so approve the dialogue first. It holds best on front-facing, well-lit faces large in frame and on longer takes, and degrades on profiles, a covered mouth, fast cuts, low light and motion blur: warn before paying for such shots. For drawn characters, derive mouth states (closed, half, open) offline from the voice file's loudness at syllable pace (one source: a change roughly every 0.12 to 0.18 s), not from the frame rate. Check a frame where the character speaks and one where the mouth should be closed, in the rendered file, not a preview.

**Dubbing** a finished film:

1. Triage the source: is the speech clear, does music cover it, are faces visible, is there burned-in text that will stay in the old language?
2. Count the speakers exactly; a wrong count moves voices between people.
3. Transcribe with timestamps and let the user choose what is translated. Untouched ranges keep the original sound.
4. Proofread the translation before the final render: names, terms to keep untranslated, formality, the audience's regional variant. Check for empty lines, overlapping lines and lines that run past their window.
5. Decide length: locked to the original (speech squeezed to fit) or flexible (more natural; some language pairs run longer or shorter).
6. Keep the music-and-effects bed under the new voice. With no separate stems, a stem separator can split the dialogue from the rest; listen for artifacts.
7. Test on a short clip first.

If the original speaker's voice cannot be kept, stop and ask; never quietly substitute another voice. Captions and subtitles belong to the editing stage.

## 6. Presenter and avatar voices

Ask first: visible presenter, or voice-over only? For a presenter or a cloned voice:

- Record consent from the person whose face or voice it is before any job, and note it in the voice sheet. A photo or recording someone else made is not consent. With no consent, stop, and offer a designed voice or a stock presenter instead.
- Show the appearance description and voice candidates for approval before creating anything. The user picks the voice from previews.
- Keep one voice sheet per presenter or character and reuse it, so every film sounds and looks the same.

## 7. Music

**Where it comes from.** An existing track (licensed library, public domain, commissioned) or a generated one; look for an existing one first. Public-domain verse and compositions are safe, but a modern recording of them is not; modern recordings and lyrics need a licence. A service's "royalty-free" claim depends on its terms and the user's plan: quote them in the rights record and recheck before a monetized release.

**Spotting.** From the cut, draft a cue sheet: each cue's in and out timecode, what it is about, its hit points, its intensity, and the dialogue or narration it sits under. The cue sheet is a proposal; the user decides where music goes. Ads, trailers and music videos usually run music wall to wall; dialogue drama is spotted. Intensity decides how hard and when; the picture decides what. A short piece is usually one cue at one tempo that builds, with a new cue only where the music's world changes (a new place or time, a switch in music playing on screen, the end card). Music played on screen keeps its own piece and tempo through cutaways and is not ducked.

**Timing music and picture.** For an existing song, measure its beats, downbeats and sections, and cut on them. A shorter window of a song ends on a downbeat, with a warning if the end cuts a sung word. To land hit points, pick a tempo that puts them on downbeats, and name any that miss.

**Generated music.** Describe the feeling and the scene, the genre, instruments, tempo, energy arc (quiet, builds, resolves) and length. When it must sync, give sections with exact durations taken from the cut or the narration. Never name a real artist or song; describe the qualities instead. A tempo or key in a prompt is a hint the output can drift from, so measure the result. Generate at least two takes, check each take's actual length, and let the user pick; if the pick was left to you, say how you chose and that nobody has listened yet. Treat tips such as "a dense arrangement overruns a short target" as things to test on one cue first.

**Under narration.** Thin the music during lines, and land its ending in a gap, not on a word.

## 8. Effects and ambience

- **Keep the video model's ambience.** A generated clip's own sound is the scene's room tone: duck it under the voice rather than replace it. Check that each clip has an audio track.
- **Effects.** Describe texture, place and length ("a heavy wooden door in a stone hall, 2 s"). Generate several candidates, screen them, and place each by its measured onset or peak: a whoosh peaks on the cut, a footstep on the frame the foot lands.
- **Long ambience.** If the generator's maximum is shorter than the scene, generate a loopable piece and loop it; listen at the seams.

## 9. The mix

Order matters. On one of the author's films the generated clips varied widely in ambient loudness, so raw ducking left some gaps louder than the voice. The order that fixed it:

1. Level the ambience to one loudness first.
2. Duck it under the voice with a sidechain compressor keyed by the narration.
3. Mix voice, ducked ambience, music and effects at a fixed gain.
4. Raise the whole mix to the target by one measured gain, with a limiter on the peaks.
5. Measure again.

Do not put a single loudness normalizer over the finished mix: it pumps the gaps back up. That film landed at -16 LUFS, with the gaps about 5 dB under the speech.

The delivery loudness is the user's spec; ask for it. Report numbers: integrated loudness, true peak, gaps against speech, the loudest and quietest sections. Listen on headphones and a phone speaker, or say that nobody has. Deliver stems with the mix (narration and dialogue, music, effects and ambience) plus a music-and-effects stem with no voice, for future dubs. The user listens to the final mix before it is called done.

Not covered yet: recording dialogue and room tone on set, loudness targets for particular platforms or broadcasters, and writing a score note by note.

> **Tools as of 2026-11-17:** The author's films: Kokoro narration (voice am_onyx, speed 0.95; free, local), Kling 4.0 clips (they carry an AAC ambient track), Homebrew ffmpeg 8.1 for the mix. Services wrapped by the sources: ElevenLabs (voice, music, effects, dubbing), OpenAI and MiniMax voices via CellCog, Runway, ListenHub, MiMo TTS, Fish Audio, VOICEVOX and AivisSpeech (local), HeyGen (avatars, translation with lip sync), Pika (dubbing; lip sync about $4 a minute per its source), Suno via Kolbo (15 credits a generation per its source), doseedo (spotting, tempo maps). Prices are the sources' claims at their pinned commits; check before quoting.
