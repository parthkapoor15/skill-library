# Edit sheets for film-edit

Templates for the logs and hand-offs in film-edit. `[...]` marks a blank for the user's decision; the agent fills in only what it measured or observed. The example rows use a generic scene (an old king on a cliff, a ship with black sails) to show the shape, not a choice to copy.

## Footage log

One row per clip, written before any cutting. Keep what is seen apart from what it might mean, and write "unclear" rather than guessing.

| Shot | File | Length, fps, size, sound | Seen in frame | Usable in to out (s) | Natural edit points (s) | Moment that carries the beat | Problems seen | Sheet |
|---|---|---|---|---|---|---|---|---|
| 07 | shot-07-v2.mp4 | 6.0 s, 24 fps, 1920x1080, ambient only | ship with black sails turns toward camera | 0.8 to 5.4 | turn completes 3.1 | the turn, 2.0 to 3.4 | a second mast appears from 4.6 | sheets/shot-07-v2.png |
| | | | | | | | | |

Interpretation, if any, goes in a separate note marked as such: "[the turn reads as the ship noticing the cliff: unclear]".

## Cut notes and the edit decision list

The user's notes, verbatim, each turned into a row. Source times stay in source seconds; anything placed on the output timeline (narration, captions, markers) is re-timed after each new version.

| Note | User's words | Shot | Source in | Source out | Action | Reason: beat, why in, why out | Status |
|---|---|---|---|---|---|---|---|
| 3 | "hold on the king longer" | 04 | 1.2 | 6.0 (was 4.5) | extend the out-point; the source ends at 6.0, so a longer hold needs a freeze or a new clip: asked | beat 2, his decision; in on his look down, out after he turns | asked |
| | | | | | | | |

Status: proposed, asked, approved, applied in v[n], rejected (with the user's reason).

Must-keep moments (checked again after every automatic boundary change):

| Id | Shot | Source in to out | Why it must survive | Must come after |
|---|---|---|---|---|
| | | | | |

## Production log entry

```
Date:
Version written: [cut-v4.mp4]   Superseded: [cut-v3.mp4 -> superseded/]
Notes applied: [3, 5, 6]   Notes not applied, and why:
User's decisions (their words):
Departures from what the user asked for, flagged once:   Decision:
Paid steps: tool [ ] model [ ] job ID [ ] count [ ] cost [ ] approved by the user [yes / no]
Open questions:
```

## Final report (five lines)

Numbers come from probing the delivered file, never from memory.

```
Done: film-v4-web.mp4, 152.4 s, 1920x1080, 24 fps, H.264 + AAC stereo
Steps: cut v4 (notes 3, 5, 6) -> captions burned (en) -> web encode
Check: decodes cleanly; subtitle timing matches the English file; durations match the master
Look: sheets/film-v4.png and one full playback; joins at 41.2 and 88.0 checked
Notes: note 4 not applied (the source ends too early): new clip or freeze? [user decides]
```

If the agent could not view images or play the file, the Look line says so.

## Delivery checklist

- [ ] Destination named; its current spec read and written down with the date read.
- [ ] Master made from the locked cut with the final mix.
- [ ] One distribution file per destination, each probed and decoded without errors.
- [ ] Subtitle files, one per language, cue count and timing checked against the source language.
- [ ] Transcript.
- [ ] Final viewing done on the file being delivered.
- [ ] Credits and disclosure edited and signed by the user.
- [ ] Rights record complete: every outside asset with source and licence; every generated asset with model and job ID.
- [ ] Superseded files kept; production log up to date.
- [ ] If uploading: title, description, tags, cover, visibility private, synthetic-media flag set truthfully; the user approved this platform.

## Credits and disclosure (a draft for the user to edit and sign)

```
[Title]
Directed by [name]
Written by [name], adapted from [source, and its rights status]
Picture: [which shots are AI-generated] ; [which are real footage, and who shot them]
Voices: [human or synthetic; for a cloned or synthetic voice of a real person, their consent: on file / not applicable]
Music: [title, composer or generator, licence]
Edited by [name] with an AI agent
This film contains AI-generated [images / video / sound]. [Any statement the user adds]
```

## FCPXML skeleton

The two-clip cut from the edit decision list above, as a starting point for a hand-off. Time is a frame count over the frame rate (`72/24s` is 3 s at 24 fps). `offset` is the position on the timeline, `start` is the in-point inside the source, `duration` is the length; the marker sits inside the clip it belongs to, in that clip's source time, and carries a cut note. Media paths are absolute file URLs.

This skeleton is well-formed XML (checked with `xmllint`) but has not been validated against Apple's FCPXML schema or imported into an editing program: import it once into the target program, with one real clip, before relying on it. Use the FCPXML version that program's import accepts.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fcpxml>
<fcpxml version="1.10">
  <resources>
    <format id="r1" name="FFVideoFormat1080p24" frameDuration="100/2400s" width="1920" height="1080"/>
    <asset id="r2" name="shot-01" start="0s" duration="144/24s" hasVideo="1" hasAudio="1" format="r1" audioSources="1" audioChannels="2" audioRate="48000">
      <media-rep kind="original-media" src="file:///Users/you/film/norm/shot-01.mp4"/>
    </asset>
    <asset id="r3" name="shot-02" start="0s" duration="96/24s" hasVideo="1" hasAudio="1" format="r1" audioSources="1" audioChannels="2" audioRate="48000">
      <media-rep kind="original-media" src="file:///Users/you/film/norm/shot-02.mp4"/>
    </asset>
  </resources>
  <library>
    <event name="film-edit hand-off">
      <project name="cut-v2">
        <sequence format="r1" duration="132/24s" tcStart="0s" tcFormat="NDF" audioLayout="stereo" audioRate="48k">
          <spine>
            <asset-clip ref="r2" name="shot-01" offset="0s" start="24/24s" duration="72/24s" format="r1" tcFormat="NDF">
              <marker start="48/24s" duration="1/24s" value="Note 2: [the user's words]"/>
            </asset-clip>
            <asset-clip ref="r3" name="shot-02" offset="72/24s" start="12/24s" duration="60/24s" format="r1" tcFormat="NDF"/>
          </spine>
        </sequence>
      </project>
    </event>
  </library>
</fcpxml>
```
