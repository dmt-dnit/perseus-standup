# Perseus — nice-to-know-of-the-day

One-minute standup clip for the software team Perseus. Kempisch Dutch voiceover, basic myth plus a few rarer bits. Made 17 December 2026.

Play it from [`index.html`](index.html) or open `perseus-standup.mp4` directly. Burned-in subtitles match the narration. `perseus.srt` is the same text with timings.

## Prompts

### Initial

> hi I want you to generate a video on Perseus to show on the daliy standup 'nice-to-know-of-the-day' item of a sw dev team named perseus. should contain basic info and some rare info also since we are sure if someone has alredy given the basics before our time in the team. keep in in about a minute and in Kempisch Dutch

### Follow-up

> thanks, can you add a readme with the prompt I sent initialy, the model and tools used and other useful info. the push it to a fresh repo and deploy on vercel. also add this prompt in readme

## Model and tools

| Piece | What was used |
| --- | --- |
| Agent that wrote the script, shots, page, and this file | Grok 4.7, in Cursor / Grok Build |
| Still frames | Grok Imagine via the `GenerateImage` tool |
| Shot clips | Grok Imagine via the `GenerateVideo` tool. Each call is one clip of at most 15 seconds, with no voice input and no reliable on-screen text |
| Voice | [edge-tts](https://github.com/rany2/edge-tts), voice `nl-BE-ArnaudNeural` (Flemish male), rate `-5%` |
| Edit | ffmpeg from the `imageio-ffmpeg` package (build n9.0.2). Concat without re-encoding, then one encode to burn subtitles and mix the voice |
| Subtitle font | Liberation Sans Bold |

There is no Kempen dialect voice in that TTS list. The wording is Kempisch / Brabantian. The speaker is Flemish reading those lines.

## The clip

- File: `perseus-standup.mp4`
- Length: 60.3 seconds
- Picture: 1280×720, 24 fps, H.264
- Sound: AAC, 48 kHz stereo
- Six shots, about 10 seconds each, same hero across shots (one reference portrait, then each scene)

| Time | Picture | Line |
| --- | --- | --- |
| 0:00 | Perseus on a cliff at dawn | Vandoag: Perseus, den held van ons team. Zeun van Zeus en Danaë. |
| 0:10 | Golden rain in the tower | Bompa Acrisius sloot haar op in nen toren. Profetie: zijn kleinzeun doodt hem. Zeus kwam als gouden regen. |
| 0:20 | Medusa reflected in a bronze shield | Hij moest Medusa heur hoofd halen. Keek in een schild, nie in heur ogen. Uit heur bloed sprong Pegasus. |
| 0:30 | Flight down to Andromeda | Doarna redde hij Andromeda van een zeemonster. Da kennen de meesten al. |
| 0:40 | The Graeae and their one eye | Drie Graien, één oog en één tand. Hij stal da oog. Toen kreeg hij nen helm, vleugels en de kibisis. |
| 0:50 | Coral under the bag, then the star Algol | Zeewier werd koraal. De ster Algol is heur knipoog. Gorgofone hertrouwde als eerste weduwe. |

## If someone pushes back on a fact

- The Graeae (Graiai) shared one eye and one tooth. Perseus took the eye so they would say where the nymphs were. The nymphs held the helm of invisibility, the winged sandals, and the kibisis (the bag for the head). The minute compresses that: it says he then received the helm, wings, and kibisis, and skips the nymphs.
- Coral: Ovid, *Metamorphoses* 4. Seaweed hardened where Medusa's head was laid.
- Algol is Beta Persei, the star in Medusa's head. It is an eclipsing binary, so it really dims. The name is from Arabic *ra's al-ghul*, the demon's head.
- Gorgophone, daughter of Perseus: Pausanias 2.21.7 calls her the first widow to marry again.

Left out of this minute, usable next time: the discus at Larissa that kills Acrisius anyway, the founding of Mycenae (the *mykes*, the cap of his scabbard), and Perseus as great-grandfather of Heracles through Electryon and Alcmene.

## Deploy

Live: [https://perseus-standup.vercel.app](https://perseus-standup.vercel.app)

Static site on the Vercel team `geversds-projects`, project `perseus-standup`. `index.html` plays the mp4. No build step.

```bash
npx vercel deploy --prod --yes --scope geversds-projects --project perseus-standup
```
