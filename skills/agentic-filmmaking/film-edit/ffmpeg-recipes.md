# ffmpeg recipes for film-edit

Every command on this sheet was run verbatim, in the order shown, on synthetic clips made with ffmpeg's own test sources (`testsrc2` picture, `sine` tone), and its output was probed. The commands marked **needs libass** or **needs freetype** need an ffmpeg built with those libraries; check with the filter test under Captions. Test media is not real footage: check the first real run of each recipe on one clip before a batch.

> **Tools as of 2026-11-17:** tested with Homebrew ffmpeg 8.1.2 under zsh and bash on macOS; the libass and freetype commands with the keg-only ffmpeg@6 (6.1.6), because that 8.1.2 build had neither library.

Conventions:

- Replace the file names with yours. Times are in seconds.
- Every command that writes uses `-n`, so ffmpeg refuses to overwrite a file that exists. Pick a new version name instead (`cut-v4.mp4`). Never point an output at a source file.
- Intermediates use H.264 at CRF 18 (a high-quality setting) so that the delivery encode at the end is the only lossy step that matters.
- Before a long encode, probe the inputs. After every encode, probe the output.

## Look and measure

### Probe a clip

```sh
ffprobe -v error -show_entries format=duration:stream=index,codec_type,codec_name,width,height,sample_aspect_ratio,pix_fmt,r_frame_rate,avg_frame_rate,sample_rate,channels -of compact shot-02.mp4
```

An `r_frame_rate` different from `avg_frame_rate` suggests a variable frame rate. A clip with no `codec_type=audio` line has no sound track.

### Find dropped frames

Set `fps` to the clip's frame rate. Prints every gap longer than one and a half frames.

```sh
ffprobe -v error -select_streams v:0 -show_entries frame=pts_time -of csv=p=0 dropped.mp4 | awk -v fps=24 'NR>1 && $1-p > 1.5/fps {print "gap after", p, "s:", $1-p, "s"} {p=$1} END {print NR, "frames read"}'
```

### Contact sheet: four frames per clip

```sh
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 shot-01.mp4)
ffmpeg -n -v error -i shot-01.mp4 -vf "fps=4/$D,scale=480:-2,tile=4x1" -frames:v 1 shot-01-sheet.png
```

The same for every clip in a folder:

```sh
mkdir -p sheets
for f in clips/*.mp4; do
  D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$f")
  ffmpeg -n -v error -i "$f" -vf "fps=4/$D,scale=480:-2,tile=4x1" -frames:v 1 "sheets/$(basename "${f%.*}").png"
done
```

With each frame's time printed on it (**needs freetype**):

```sh
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 shot-01.mp4)
ffmpeg -n -v error -i shot-01.mp4 -vf "fps=4/$D,scale=480:-2,drawtext=text='%{pts\:hms}':x=8:y=8:fontsize=24:fontcolor=white:box=1:boxcolor=black@0.6,tile=4x1" -frames:v 1 shot-01-sheet-timed.png
```

Every frame, 25 to a sheet, each numbered (for describing a clip before a re-render; **needs freetype**):

```sh
mkdir -p frames-shot-01
ffmpeg -n -v error -i shot-01.mp4 -vf "scale=384:-2,drawtext=text='%{n}':x=4:y=4:fontsize=20:fontcolor=yellow:box=1:boxcolor=black@0.5,tile=5x5" -fps_mode passthrough frames-shot-01/sheet_%03d.png
```

### One frame at a chosen time

```sh
ffmpeg -n -v error -ss 3.5 -i shot-01.mp4 -frames:v 1 shot-01-at-3.5s.png
```

### Scene-change candidates

```sh
ffmpeg -hide_banner -i source.mp4 -vf "select='gt(scene,0.35)',showinfo" -an -f null - 2>&1 | grep -o 'pts_time:[0-9.]*'
```

0.35 is a starting threshold, not a verdict. Fast motion, flashes and dissolves also score high; check each candidate at normal speed.

### Silence windows (where cuts can land)

```sh
ffmpeg -hide_banner -i interview.mp4 -vn -af silencedetect=noise=-35dB:d=0.4 -f null - 2>&1 | grep -E 'silence_(start|end)'
```

`noise` (how quiet counts as silence) and `d` (the shortest pause reported) are starting values. Raise `noise` toward 0 dB on a track with a loud room tone.

### Sound for a speech-recognition engine

```sh
ffmpeg -n -v error -i interview.mp4 -vn -ac 1 -ar 16000 -c:a pcm_s16le interview-16k.wav
```

Mono 16 kHz WAV is the input the local engines in the sources were given. Check your engine's own requirement.

## Cut and join

### Trim, frame-accurate

```sh
ffmpeg -n -v error -ss 1.5 -i shot-01.mp4 -t 3 -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k shot-01-trim.mp4
```

`-ss` before `-i` seeks the input; with re-encoding, the cut starts on the exact frame (in the test, frame 36 of a 24 fps clip, which is 1.5 s). A stream-copy trim (`-c copy`) can only start cleanly on a keyframe: in the same test it kept the frames back to the previous keyframe, hidden behind an edit list that some players and editing programs ignore, and ran 3.08 s instead of 3. Use stream copy only for rough pulls.

### Normalize clips before joining

All pieces of a stream-copy join must match: size, square pixels, frame rate, pixel format, audio rate and channels. "Fit" keeps the whole frame and adds bars:

```sh
mkdir -p norm
for s in shot-01 shot-02; do
  ffmpeg -n -v error -i $s.mp4 -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=24,format=yuv420p" -c:v libx264 -crf 18 -preset medium -c:a aac -b:a 192k -ar 48000 -ac 2 norm/$s.mp4
done
```

"Fill" crops instead, and this one also gives a clip with no sound a silent stereo track, so every piece has the same streams:

```sh
ffmpeg -n -v error -i shot-03.mp4 -f lavfi -i anullsrc=r=48000:cl=stereo -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,setsar=1,fps=24,format=yuv420p" -c:v libx264 -crf 18 -preset medium -c:a aac -b:a 192k -ar 48000 -ac 2 -shortest norm/shot-03.mp4
```

### Join with stream copy (pieces identical in format)

```sh
printf "file '%s'\n" norm/shot-01.mp4 norm/shot-02.mp4 norm/shot-03.mp4 > cut-v1.txt
ffmpeg -n -v error -f concat -safe 0 -i cut-v1.txt -c copy cut-v1.mp4
ffprobe -v error -show_entries stream=codec_type,duration -of compact cut-v1.mp4
```

The list is in shot-table order. A file name containing an apostrophe has to be escaped in the list. Compare the video and audio durations in the probe: if they drift apart, use the next recipe.

### Join with one re-encode (the concat filter)

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -i norm/shot-02.mp4 -i norm/shot-03.mp4 -filter_complex "[0:v][0:a][1:v][1:a][2:v][2:a]concat=n=3:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k cut-v1b.mp4
```

### Apply an edit decision list in one pass

One `trim`/`atrim` pair per EDL row, in output order. Reset timestamps after each trim (`setpts=PTS-STARTPTS`, `asetpts=PTS-STARTPTS`) or the join gets gaps. This one keeps 1.0 to 4.0 s of shot 1 and 0.5 to 3.0 s of shot 2 (5.5 s in the test, exactly):

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -i norm/shot-02.mp4 -filter_complex "[0:v]trim=start=1.0:end=4.0,setpts=PTS-STARTPTS[v0];[0:a]atrim=start=1.0:end=4.0,asetpts=PTS-STARTPTS[a0];[1:v]trim=start=0.5:end=3.0,setpts=PTS-STARTPTS[v1];[1:a]atrim=start=0.5:end=3.0,asetpts=PTS-STARTPTS[a1];[v0][a0][v1][a1]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k cut-v2.mp4
```

### Dissolve between two clips

`offset` is the first clip's length minus the dissolve (6 s clip, 1 s dissolve, so 5). A dissolve is the user's choice, never a way to hide a bad cut.

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -i norm/shot-02.mp4 -filter_complex "[0:v][1:v]xfade=transition=fade:duration=1:offset=5,format=yuv420p[v];[0:a][1:a]acrossfade=d=1[a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -c:a aac -b:a 192k shot-01-02-dissolve.mp4
```

## Reframe, speed, hold

### 16:9 to 9:16

Fill, cropped at the centre:

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -vf "crop=trunc(ih*9/16/2)*2:ih,scale=1080:1920,setsar=1" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a copy shot-01-vertical.mp4
```

The crop window moved: the last number is where across the spare width it sits, 0 for the left edge and 1 for the right (0.25 here). Ask the user which side the subject is on rather than guessing the centre.

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -vf "crop=trunc(ih*9/16/2)*2:ih:(iw-ow)*0.25:0,scale=1080:1920,setsar=1" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a copy shot-01-vertical-left.mp4
```

Fit, the whole frame kept with bars above and below:

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2,setsar=1" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a copy shot-01-vertical-fit.mp4
```

A centre crop from 16:9 to 9:16 keeps under a third of the width, so look at the contact sheet of the result.

### Change speed

For a speed factor `s` (0.9 is 90% speed, 11% longer; 1.5 is 50% faster), the picture uses `setpts=PTS/s` and the sound `atempo=s` (one `atempo` covers 0.5 to 2; chain two for more). The `fps` filter keeps the frame rate constant: without it the 90% version came out at a variable rate averaging 21.6 fps, which no longer matches the other clips for a stream-copy join.

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -filter_complex "[0:v]setpts=PTS/0.9,fps=24[v];[0:a]atempo=0.9[a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k shot-01-slow90.mp4
```

### Hold the last frame

Two seconds longer, with silence added to the sound to match:

```sh
ffmpeg -n -v error -i norm/shot-02.mp4 -filter_complex "[0:v]tpad=stop_mode=clone:stop_duration=2[v];[0:a]apad=pad_dur=2[a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a aac -b:a 192k shot-02-hold2.mp4
```

### Short fades so a join does not click

Fades in at the start and out at the end of one clip's sound without needing its length (the second fade runs on the reversed sound). 0.02 s is an example value; listen and adjust.

```sh
ffmpeg -n -v error -i norm/shot-02.mp4 -af "afade=t=in:d=0.02,areverse,afade=t=in:d=0.02,areverse" -c:v copy -c:a aac -b:a 192k shot-02-fades.mp4
```

## Fixes that keep the original pixels

### Fill dropped frames by motion interpolation

Slow on large frames; try it on a short section first and look at the result frame by frame, because interpolation invents in-between frames.

```sh
ffmpeg -n -v error -i dropped.mp4 -vf "minterpolate=fps=24:mi_mode=mci" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p dropped-filled.mp4
```

### Light denoise

```sh
ffmpeg -n -v error -i norm/shot-01.mp4 -vf "hqdn3d" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a copy shot-01-denoised.mp4
```

## Captions and subtitles

### Can this ffmpeg burn subtitles?

```sh
ffmpeg -hide_banner -filters | grep -E ' (subtitles|ass) '
```

No output means the build has no libass. On such a build a burn command fails with a confusing message ("No option name near ..."). Use a build with libass.

### Convert formats and shift timing

```sh
ffmpeg -n -v error -i subs.en.srt subs.en.vtt
ffmpeg -n -v error -i subs.en.srt subs.en.ass
ffmpeg -n -v error -itsoffset 2.5 -i subs.en.srt subs.en.plus2.5.srt
```

A negative `-itsoffset` moves cues earlier.

### Check a translation kept the timing

Same number of cues, identical timing lines:

```sh
grep -c -- '-->' subs.en.srt subs.es.srt
diff <(grep -- '-->' subs.en.srt) <(grep -- '-->' subs.es.srt) && echo "same cues, same timing"
```

Then read the translation for dashes, parentheses and brackets the source does not have.

### Burn captions into the picture (**needs libass**)

Last step on the picture, after upscaling and reframing.

```sh
ffmpeg -n -v error -i cut-v1.mp4 -vf "subtitles=subs.en.srt" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a copy cut-v1-captioned.mp4
```

With a style (`FontName` is the font's internal name, which can differ from its file name):

```sh
ffmpeg -n -v error -i cut-v1.mp4 -vf "subtitles=subs.en.srt:force_style='FontName=Helvetica,FontSize=28,Outline=2,MarginV=40'" -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p -c:a copy cut-v1-captioned-styled.mp4
```

### Mux switchable subtitle tracks, one per language

MP4 (subtitles become `mov_text`):

```sh
ffmpeg -n -v error -i cut-v1.mp4 -i subs.en.srt -i subs.es.srt -map 0:v -map 0:a -map 1:s -map 2:s -c:v copy -c:a copy -c:s mov_text -metadata:s:s:0 language=eng -metadata:s:s:1 language=spa cut-v1-subs.mp4
ffprobe -v error -show_entries stream=index,codec_type,codec_name:stream_tags=language -of compact cut-v1-subs.mp4
```

MKV keeps SRT as is: the same command with `-c:s srt` and a `.mkv` output.

## Picture and sound together

### Lay the final mix under the locked picture

The mix comes from film-sound. Compare the two lengths first; the mix should match the picture. Do not add `-shortest` here: with stream-copied video it cut the last two frames in the test.

```sh
ffprobe -v error -show_entries format=duration -of csv=p=0 cut-v1.mp4
ffprobe -v error -show_entries format=duration -of csv=p=0 final-mix.wav
ffmpeg -n -v error -i cut-v1.mp4 -i final-mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k cut-v1-mix.mp4
```

## Deliver

### Master

ProRes 422 HQ with uncompressed 24-bit sound. Large files (about 145 MB for 15 s of 1080p test pattern).

```sh
ffmpeg -n -v error -i cut-v1-mix.mp4 -c:v prores_ks -profile:v 3 -pix_fmt yuv422p10le -c:a pcm_s24le film-v1-master.mov
```

### Distribution file for the web

H.264 in MP4, `yuv420p` for players that reject other pixel formats, and `+faststart` to move the index to the front so playback starts before the download ends (checked: the index sat before the media data).

```sh
ffmpeg -n -v error -i film-v1-master.mov -c:v libx264 -crf 18 -preset slow -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart film-v1-web.mp4
```

### Check before handing over

A decode pass with no errors, then the numbers to report:

```sh
ffmpeg -v error -i film-v1-web.mp4 -f null - && echo "decodes cleanly"
ffprobe -v error -show_entries format=duration,size:stream=codec_name,profile,width,height,pix_fmt,r_frame_rate,sample_rate,channels -of compact film-v1-web.mp4
```
