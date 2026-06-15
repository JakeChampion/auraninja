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
- Loudness normalized to -16 LUFS (peak ≈ -1.6 dBFS, no clipping)

## How it was made

Each source is looped to fill the duration, resampled to 44.1 kHz stereo,
summed together, then loudness-normalized:

```sh
ffmpeg -y \
  -stream_loop -1 -i assets/sounds/rain/light-rain.ogg \
  -stream_loop -1 -i assets/sounds/rain/heavy-rain.ogg \
  -stream_loop -1 -i assets/sounds/rain/rain-on-window.ogg \
  -stream_loop -1 -i assets/sounds/rain/rain-on-car-roof.ogg \
  -stream_loop -1 -i assets/sounds/rain/rain-on-umbrella.ogg \
  -stream_loop -1 -i assets/sounds/nature/thunder.ogg \
  -stream_loop -1 -i assets/sounds/nature/wind.ogg \
  -stream_loop -1 -i assets/sounds/noise/brown-noise.ogg \
  -filter_complex "\
[0:a]aresample=44100,aformat=channel_layouts=stereo[a0];\
[1:a]aresample=44100,aformat=channel_layouts=stereo[a1];\
[2:a]aresample=44100,aformat=channel_layouts=stereo[a2];\
[3:a]aresample=44100,aformat=channel_layouts=stereo[a3];\
[4:a]aresample=44100,aformat=channel_layouts=stereo[a4];\
[5:a]aresample=44100,aformat=channel_layouts=stereo[a5];\
[6:a]aresample=44100,aformat=channel_layouts=stereo[a6];\
[7:a]aresample=44100,aformat=channel_layouts=stereo[a7];\
[a0][a1][a2][a3][a4][a5][a6][a7]amix=inputs=8:normalize=0,loudnorm=I=-16:TP=-1.5:LRA=11[out]" \
  -map "[out]" -t 600 \
  -c:a libmp3lame -b:a 192k -ar 44100 -ac 2 \
  combined/rain-soundscape.mp3
```
