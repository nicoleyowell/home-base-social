# Home Base sound rules (Nicole, Dec 12, 2026)

Our sound is never aggressive. Every reel, ad, voiceover and in-app sound follows this.

- **Voice:** soft and warm, not loud. Mix to about -18 to -20 LUFS integrated, true peak no higher than -3 dB.
- **Music:** a gentle bed a little under the voice (about 12 dB below), and it dips while someone talks. Never louder than the voice.
- **Every reel at the same level,** so nothing jumps out of the feed louder than the last one.
- **No hard limiting or heavy compression:** nothing that makes it sound punchy or shouty.

ffmpeg recipe (voice clip + reel with music):

```
[music]volume=0.14 → sidechaincompress (ratio 4, keyed by the voice)
[voice]adelay=500ms, loudnorm=I=-20:TP=-3
amix, alimiter=limit=0.8
```

To even out a finished reel: `loudnorm=I=-19:TP=-3:LRA=9,alimiter=limit=0.8`
