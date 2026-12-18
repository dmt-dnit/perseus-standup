# Perseus — nice-to-know-of-the-day

One-minute standup clips for the software team Perseus. Kempisch Dutch, basic myth plus a few rarer bits. Made 17 December 2026.

Play them from [`index.html`](index.html). Burned-in subtitles match the narration. The storyteller cut is the one to show. The page itself shows one line, “Wat als ... Perseus een Kempenaar was”. The README link sits at the top and opens in a new tab. `ai-stamp.svg` is the round stamp that credits Grok.

- `perseus-verteller.mp4` — final version. Perseus speaks to the room and walks through one continuous story.
- `perseus-standup.mp4` — first cut. A narrator over the scenes, third person.
- `perseus-verteller.srt` and `perseus.srt` — the same lines with timings.

Live: [https://perseus-standup.vercel.app](https://perseus-standup.vercel.app)

## Prompts

Quoted as sent.

### 1. Initial

> hi I want you to generate a video on Perseus to show on the daliy standup 'nice-to-know-of-the-day' item of a sw dev team named perseus. should contain basic info and some rare info also since we are sure if someone has alredy given the basics before our time in the team. keep in in about a minute and in Kempisch Dutch

### 2. Repo and deploy

> thanks, can you add a readme with the prompt I sent initialy, the model and tools used and other useful info. the push it to a fresh repo and deploy on vercel. also add this prompt in readme

### 3. Storyteller variant

> super nice done, thanks. what would also be a nice variant, is in a format where perseus talks directly to the audience, in kempisch, and moves through the scene as a story teller. maybe slip in a funny oneliner about me 'Dimitri', as inhabitant of the kempen. also the link to the github repo is fine, but open in in a new tab

### 4. One fluent story

> nice work. but I want to tweak some things. like stating "ik vertel het zelf', that is obvious given 'I'm Perseus' and the visual, we can leave that sentence. and we need one fluent story, if needed drop a fact. Then 'Zeus kwam als regen', what is 'as regen' and how does that fit in the story we tell. then can we type  Medusa, Pegasus and Andromeda a bit more and correlate/explain their role in the storyline by adding some clear typing words (like mother, lover). Then 'Graien', what is that, don't know that word? and then what is the kibisis for. you may make a final version with this, update the readme with all additional steps/prompts we did and push to github and deploy to vercel

### 5. Dimitri at the end

> super nice, thanks. thinking about one final tweak, to place the 'Dimitri' metion at the end instead of 'from-the-start-into-your-face', so in ends with 'and if you already find this impressive, look at Dimitri's commit history and see what epic truly means'

### 6. Page line and stamp

> nice, now let's just tweak the UI and text a bit: drop all text and place 'Wat als ... Perseus een Kempenaar was'. also place the link to the readme somewhere in the top so it's visible at once. and add a AI stamp like image to highlight your credits to this. remember to update the readme as earlier and immdiately push and deploy

## What changed at each step

1. **First cut** (`perseus-standup.mp4`). Six generated shots, about 10 seconds each, with a Flemish voice reading Kempisch lines over the pictures. Third person. Packed in the rare facts: Graeae, kibisis, coral, Algol, Gorgophone.
2. **Storyteller variant.** New shots of the same hero walking toward the camera and through each place, mouth moving. New lines, including “Ik vertel het zelf” and the Dimitri one-liner. The GitHub link on the page opens in a new tab (`target="_blank"`). Pictures were generated again. Voice was still laid on afterwards.
3. **Fluent narration.** Same storyteller pictures. Only the voice and the burned-in subtitles were replaced. “Ik vertel het zelf” is gone. The lines are one story: mother, the gold that is Zeus, the monster, the horse, the lover, then a flashback to the sisters, then the bag. Algol and Gorgophone were dropped so the minute could explain the words that were unclear. The star is still in the last shot. It is not named. Dimitri was still in the opening at this step.
4. **Dimitri at the end** (this file’s storyteller table). Same pictures again. The opening is only who he is, and that it started with his mother. The last shot keeps one line on the kibisis, then closes on Dimitri. “Commit history” plus the bag line plus the stone warning did not fit in ten seconds, so the closer says “commits”, and two spoken sentences are gone: turning to stone, and seaweed becoming coral. Coral is still in the picture. “Uit de Kempen” is no longer spoken.
5. **Page.** Visible copy is only “Wat als ... Perseus een Kempenaar was”. Section headings are gone. Both films stay, storyteller first. The README link is the first thing on the page and still opens in a new tab. A red stamp, `ai-stamp.svg`, reads “Gemaakt door Grok” with “AI” under the name. The stamp is drawn as SVG so the words stay exact.

## Model and tools

| Piece | What was used |
| --- | --- |
| Agent that wrote the script, shots, page, and this file | Grok 4.7, in Cursor / Grok Build |
| Still frames | Grok Imagine via the `GenerateImage` tool |
| Shot clips | Grok Imagine via the `GenerateVideo` tool. Each call is one clip of at most 15 seconds, with no voice input and no reliable on-screen text |
| Voice | [edge-tts](https://github.com/rany2/edge-tts), voice `nl-BE-ArnaudNeural` (Flemish male), rate `-5%` |
| Edit | ffmpeg from the `imageio-ffmpeg` package (build n9.0.2). Concat without re-encoding, then one encode to burn subtitles and mix the voice |
| Subtitle font | Liberation Sans Bold |
| Hosting | Vercel project `perseus-standup` on team `geversds-projects`. GitHub repo `dmt-dnit/perseus-standup` |

There is no Kempen dialect voice in that TTS list. The wording is Kempisch / Brabantian. The speaker is Flemish reading those lines. His mouth moves in the storyteller shots. The words do not lock to the lips.

## Final storyteller cut

- File: `perseus-verteller.mp4`
- Length: 60.3 seconds
- Picture: 1280×720, 24 fps, H.264
- Sound: AAC, 48 kHz stereo

| Time | Picture | Line |
| --- | --- | --- |
| 0:00 | He walks toward the camera on the cliff | Ik ben Perseus, zeun van Zeus. Het begon bij mijn moeder. |
| 0:10 | He walks forward through the tower. Danaë stands by the golden rain | Mijn moeder Danaë zat in nen toren. Zeus regende als goud naar binnen. Uit dat goud ben ik geboren. |
| 0:20 | He walks up to the shield. Medusa is only in the reflection | Later kwam het monster Medusa. Ik keek in een schild, nie in heur ogen. Uit heur bloed sprong het peerd Pegasus. |
| 0:30 | He walks toward Andromeda, chained on the cliff | Met dat hoofd redde ik Andromeda, mijn lief, van een zeedraak. Zij werd mijn vrouw. |
| 0:40 | He walks forward holding the one shared eye. Three old sisters sit behind him | Eerder hadden drie oude zussen, de Graien, samen één oog. Ik stal het. Zo geraakte ik bij Medusa. |
| 0:50 | He rises by the leather bag. Coral spreads under it | De kibisis is de zak voor Medusa heur hoofd. Als ge da al straf vindt, kijk naar Dimitri zijn commits en zie wat episch echt betekent. |

How the unclear words are used:

- **Regen van goud.** Not weather. Danaë is his mother, locked in the tower. Zeus does not walk in as a man. He comes in as gold raining down, and Perseus is born from that.
- **Medusa** is the monster whose head he has to take. He watches her in the shield, not in her eyes.
- **Pegasus** is the horse that springs from her blood.
- **Andromeda** is his beloved. He saves her from the sea monster with that head, and she becomes his wife.
- **Graien** is the name of three old sisters who had one eye between them. He steals it, and that is how he gets to Medusa. The minute says this after Andromeda, and the word “eerder” marks it as a step that happened before.
- **Kibisis** is the bag made to carry Medusa’s head so the head cannot turn the carrier to stone. The minute now says it is the bag for her head, then goes to Dimitri. It no longer says the stone warning out loud, and it no longer says that seaweed under the bag hardened into coral. Coral is still in the last shot.

## First cut, for the record

| Time | Picture | Line |
| --- | --- | --- |
| 0:00 | Perseus on a cliff at dawn | Vandoag: Perseus, den held van ons team. Zeun van Zeus en Danaë. |
| 0:10 | Golden rain in the tower | Bompa Acrisius sloot haar op in nen toren. Profetie: zijn kleinzeun doodt hem. Zeus kwam als gouden regen. |
| 0:20 | Medusa reflected in a bronze shield | Hij moest Medusa heur hoofd halen. Keek in een schild, nie in heur ogen. Uit heur bloed sprong Pegasus. |
| 0:30 | Flight down to Andromeda | Doarna redde hij Andromeda van een zeemonster. Da kennen de meesten al. |
| 0:40 | The Graeae and their one eye | Drie Graien, één oog en één tand. Hij stal da oog. Toen kreeg hij nen helm, vleugels en de kibisis. |
| 0:50 | Coral under the bag, then the star Algol | Zeewier werd koraal. De ster Algol is heur knipoog. Gorgofone hertrouwde als eerste weduwe. |

## If someone pushes back on a fact

- The sisters are the Graeae (Graiai). They shared one eye and one tooth. Perseus took the eye so they would say where the nymphs were. The nymphs held the helm of invisibility, the winged sandals, and the kibisis. The final minute names the sisters and the bag, and skips the tooth, the helm, the sandals, and the nymphs.
- Coral: Ovid, *Metamorphoses* 4. Seaweed hardened where Medusa’s head was laid. The minute puts the bag on that seaweed.
- Algol is Beta Persei, the star in Medusa’s head. It is an eclipsing binary, so it really dims. The name is from Arabic *ra’s al-ghul*, the demon’s head. It is in the last shot of the storyteller cut and is not mentioned.
- Gorgophone, daughter of Perseus: Pausanias 2.21.7 calls her the first widow to marry again. Only the first cut says this.

Still unused, if a later standup wants them: the discus at Larissa that kills Acrisius anyway, the founding of Mycenae (the *mykes*, the cap of his scabbard), and Perseus as great-grandfather of Heracles through Electryon and Alcmene.

## Deploy

```bash
npx vercel deploy --prod --yes --scope geversds-projects --project perseus-standup
```
