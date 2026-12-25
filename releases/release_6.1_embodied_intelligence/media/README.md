# Release 6.1 Real-World Audio & Video Media Bundle

This folder contains the exact open-license audio and video assets evaluated in **Release 6.1** (`Exp 3.4.2`, `Exp 5.3.2`, and `Exp 5.3.3`) so independent researchers can reproduce every naturalistic media measurement byte-for-byte.

## Contents & Attribution
- `speech_wav/` (`240` files, `7.33 MB`): 16 kHz PCM16 single-word human utterances (`down, go, left, no, off, on, right, stop, up, yes`) from **Google SpeechCommands v0.02** (`CC-BY-4.0`, Warden 2018), partitioned into strictly speaker-disjoint splits (`18` enrollment speakers / `122` files vs. `19` test speakers / `118` files; `0` overlap).
- `noise_wav/` (`8` files, `0.24 MB`): Real ambient background recordings extracted from the SpeechCommands v0.02 `_silence_` directory (`CC-BY-4.0`) used for real-noise SNR evaluation in `Exp 3.4.2`.
- `av_audio/live_surfing_720p_16k.wav` (`0.61 MB`): 16 kHz mono PCM16 audio demuxed from `video_720p/live_surfing_720p.mp4` (`CC0` / FileSamples) for `Exp 5.3.3`.
- `video_720p/` (`8` files, `84.24 MB` — note: `live_surfing_720p.mp4` alone is `68.43 MB`, or `74.0%` of the `92.42 MB` bundle): Verified `1280x720` and `1920x1080` H.264 `.mp4` clips classified empirically by inter-frame pixel delta (so low-motion sampled windows of `motion_big_buck_bunny_720p.mp4` and `motion_sintel_720p.mp4` are labeled `scene_type=static` in `real_media_manifest.csv` despite their filenames):
  - `motion_big_buck_bunny_720p.mp4`, `motion_sintel_720p.mp4`, `motion_jellyfish_720p.mp4` (`CC-BY-3.0`, Blender Foundation / public sample via `test-videos.co.uk`)
  - `live_street_5s_1080p.mp4`, `live_road_10s_1080p.mp4` (`CC0` / public sample via SampleLib)
  - `live_surfing_720p.mp4` (`CC0` / public sample via FileSamples)
  - `static_johnny_720p.mp4`, `static_fourpeople_720p.mp4` (transcoded to H.264 60 frames @ 30 fps from **Xiph.org Derf's Test Media Collection**, `media.xiph.org/video/derf/`)

## Integrity Verification
Every binary file in this folder is sealed by SHA-256 in `media_checksums.sha256` and summarized in `../benchmark_data/real_media_manifest.csv`.

```bash
sha256sum -c media_checksums.sha256
```

*Note: All third-party clips remain under their original open licenses (`CC-BY-4.0`, `CC-BY-3.0`, `CC0`, Xiph.org open test media).*
