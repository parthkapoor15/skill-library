# Mix recipes (ffmpeg)

Audio commands for the mix in `SKILL.md`, section 9. Each one was run on synthetic audio (ffmpeg's own noise and tone sources) on 2026-11-17 with ffmpeg 8.1. They show the method; the settings are a starting point from the author's films, not a target. Write every output to a new file and keep the inputs.

Shell note (zsh): a filter label right after a shell variable is read as an array index. Write `${T}[out]`, never `$T[out]`.

## 1. Does the clip have sound?

```sh
ffprobe -v error -select_streams a -show_entries stream=codec_type -of csv=p=0 clip.mp4
```

Prints `audio` if the clip carries a track. No output means there is no ambience to keep.

## 2. Pull the ambience and level it

```sh
ffmpeg -i clip.mp4 -vn -ac 1 -ar 48000 amb-raw.wav
ffmpeg -i amb-raw.wav -af "loudnorm=I=-26:LRA=5" -ar 48000 amb-lev.wav
```

`I=-26` and `LRA=5` are the values from the author's film. Always pass `-ar`: without it, loudnorm writes 192 kHz audio. In the synthetic test, two ambient clips 21.6 LU apart came out about 1 LU apart after this step.

## 3. Lay the narration lines on the timeline

```sh
ffmpeg -i vo-001.wav -i vo-002.wav -filter_complex \
  "[0]adelay=400:all=1[a];[1]adelay=6400:all=1[b];[a][b]amix=inputs=2:normalize=0,apad=whole_dur=12[v]" \
  -map "[v]" vo-track.wav
```

`adelay` takes milliseconds: each line's voice start from the timing table. `normalize=0` keeps every line at its own level. `apad=whole_dur` pads the track to the film's length in seconds.

## 4. Duck the ambience under the voice and mix at a fixed gain

```sh
ffmpeg -i amb-lev.wav -i vo-track.wav -filter_complex \
  "[1:a]asplit=2[vo][key];[0:a][key]sidechaincompress=threshold=0.02:ratio=6:attack=30:release=800[duck];[duck][vo]amix=inputs=2:normalize=0:duration=first[out]" \
  -map "[out]" -ar 48000 -c:a pcm_f32le mix-raw.wav
```

The voice is split: one copy is heard, the other is the key that pushes the ambience down. The compressor settings are the ones in the author's film kit; its still-and-card films also turned the ambience down to 0.35 (`[0:a]volume=0.35[amb]`) before ducking. Music and effects join the same `amix` as more inputs.

## 5. Raise the mix to the target with a fixed gain and a limiter

```sh
I=$(ffmpeg -hide_banner -nostats -i mix-raw.wav -af ebur128 -f null - 2>&1 | grep -E '^ +I:' | tail -1 | awk '{print $2}')
G=$(python3 -c "print(round(-16 - ($I), 2))")
ffmpeg -i mix-raw.wav -af "volume=${G}dB,alimiter=limit=0.84:level=disabled:attack=5:release=80" -c:a pcm_s16le mix.wav
```

`-16` is the target the author's film landed on; use the user's delivery spec. `limit=0.84` is about -1.5 dB of sample peak. This is one fixed gain for the whole film, so the gaps stay where the duck put them. Do not run a single `loudnorm` over the finished mix instead.

## 6. Measure

```sh
ffmpeg -hide_banner -nostats -i mix.wav -af ebur128=peak=true -f null - 2>&1 | grep -E '^ +(I|LRA|Peak):'
```

Integrated loudness, loudness range and true peak. To compare a gap with a line, measure a stretch at a time:

```sh
ffmpeg -hide_banner -nostats -i mix.wav -af "atrim=4.5:6,ebur128" -f null - 2>&1 | grep -E '^ +I:' | tail -1
```

Use the same meter for every number in one report: loudnorm's own measurement and ebur128 can differ by a fraction of a LU on the same file.

## 7. Slow a clip by up to 10% (picture first, line too long)

```sh
ffmpeg -i clip.mp4 -filter_complex "[0:v]setpts=1.1*PTS[v];[0:a]atempo=1/1.1[a]" -map "[v]" -map "[a]" -c:v libx264 -c:a aac clip-slow.mp4
```

`1.1` makes the clip 10% longer, the most the author's rule allows; its ambience is slowed to match.

## 8. Loop a short ambience bed

```sh
ffmpeg -stream_loop -1 -i bed.wav -t 30 -c:a pcm_s16le bed-30s.wav
```

Listen at every seam (here, every length of `bed.wav`).

## 9. Put the mix on the picture

```sh
ffmpeg -i cut.mp4 -i mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 256k -shortest cut-mixed.mp4
```

The picture is copied, not re-encoded. Final encoding and delivery belong to the editing stage.
