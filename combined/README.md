# Combined Rain Soundscape

`rain-soundscape.mp3` layers all of the following Auraninja sounds **playing
simultaneously** into a single file, so it can be used in players (like the
Yoto) that can't mix multiple tracks at once:

- Light Rain — `assets/sounds/rain/light-rain.ogg`
- Heavy Rain — `assets/sounds/rain/heavy-rain.ogg`
- Rain on Window — `assets/sounds/rain/rain-on-window.ogg`
- Rain on Car Roof — `assets/sounds/rain/rain-on-car-roof.ogg`
- Rain on Umbrella — `assets/sounds/rain/rain-on-umbrella.ogg`
- Thunder — `assets/sounds/nature/thunder.ogg`
- Wind — `assets/sounds/nature/wind.ogg`
- Brown Noise — `assets/sounds/noise/brown-noise.ogg`

## Output specs

- Format: MP3, 192 kbps, 44.1 kHz, stereo
- Duration: 10 minutes (shorter clips are looped to fill the length)
- Loudness normalized to -16 LUFS (peak ≈ -1.3 dBFS, no clipping)
- Each clip's loop point uses a 0.5 s equal-power crossfade, so the shorter
  clips loop smoothly with no audible "click" at the seam

## How it was made

This is a two-stage process.

### 1. Make each clip loop seamlessly

Each source clip is turned into a seamless loop unit by crossfading its tail
into its head with a 0.5 s equal-power (`qsin`) crossfade. The file is decoded
twice (two `-i`) to avoid an `asplit -> acrossfade` deadlock. Example for one
clip (repeat for all eight; output is 0.5 s shorter than the source):

```sh
C=0.5
ffmpeg -nostdin -y -i in.ogg -i in.ogg -filter_complex \
"[0:a]aresample=44100,aformat=channel_layouts=stereo,atrim=$C,asetpts=PTS-STARTPTS[body];\
[1:a]aresample=44100,aformat=channel_layouts=stereo,atrim=0:$C,asetpts=PTS-STARTPTS[head];\
[body][head]acrossfade=d=$C:c1=qsin:c2=qsin[out]" \
  -map "[out]" seamless/in.wav
```

### 2. Loop and mix the seamless units

Each seamless unit is looped to fill the duration, summed together (no per-clip
attenuation), then loudness-normalized:

```sh
ffmpeg -nostdin -y \
  -stream_loop -1 -i seamless/light-rain.wav \
  -stream_loop -1 -i seamless/heavy-rain.wav \
  -stream_loop -1 -i seamless/rain-on-window.wav \
  -stream_loop -1 -i seamless/rain-on-car-roof.wav \
  -stream_loop -1 -i seamless/rain-on-umbrella.wav \
  -stream_loop -1 -i seamless/thunder.wav \
  -stream_loop -1 -i seamless/wind.wav \
  -stream_loop -1 -i seamless/brown-noise.wav \
  -filter_complex \
"[0:a][1:a][2:a][3:a][4:a][5:a][6:a][7:a]amix=inputs=8:normalize=0,loudnorm=I=-16:TP=-1.5:LRA=11[out]" \
  -map "[out]" -t 600 \
  -c:a libmp3lame -b:a 192k -ar 44100 -ac 2 \
  combined/rain-soundscape.mp3
```
