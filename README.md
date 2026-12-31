# Cortalisto: how we built a video export engine in Rust, with every measurement

[Español](README.es.md) · **English**

**13 engine rounds, one PC without a dedicated graphics card, one phone, and everything written down: what worked and what didn't.**

![Polaroid photo, carousel and animated news, in motion](img/movimiento.gif)

*Three pieces of video made with the editor.*

**This is the whole editor** (the app is in Spanish):

![The whole editor: video, cuts, tools and timeline](img/editor_completo.jpg)

*At the top, the buttons to import, clean the audio, find clips and make news videos or stories. On the left, the video. In the center, the list of cuts. On the right, the tools and Export. At the bottom, the timeline with the images and the voice.*

> **Closed beta.** For now, Cortalisto is used only by **Eister**, who created it, for making videos. You can't download or buy it yet. **The app is coming soon, with more features.**
>
> Website (in Spanish): **[cortalisto.blogspot.com](https://cortalisto.blogspot.com/)**

There is no code here. There are times, tests, mistakes and conclusions from a real video editor, so that others don't have to repeat the same attempts.

| | |
|---|---|
| **10 minutes of video with everything on** | from 9:32 to **3:36** on the same PC |
| **The same 6:04 story** | desktop PC **1:51**; phone **0:43** |
| **8:25 of video on a phone** | from 11:32 (inside Chrome) to **1:30** (our own Rust engine) |
| **Peak memory on the PC** | from 3.3-7.4 GB to **1.4-2.5 GB** (up to 2.8 for template news) |
| **Devices tested** | **one of each**: a Ryzen 7 5700G and a Poco F7 Pro |

## What we achieved

- **10 minutes of video with everything on export in 3:36**, on a PC **without a dedicated graphics card**. That is almost three times faster than watching the video.
- **On a phone, a 6:04 story exports in 43 seconds**: more than eight times faster than watching it.
- **With our previous engine, the same job took 9:32.** We cut it to less than half without removing a single effect.
- **Full videos, not 10-second clips**: 6 to 12 minutes, with the person cut out, images, subtitles, colors and several tracks.
- **For animated news, these are the fastest published times we found among tools that don't use a dedicated card**: 45 to 64 frames per second, against 6.6 to 23 for the other two.

Behind this there are **13 engine rounds in 17 days** and dozens of recorded tests, including the ones that failed.

> **To be fair:** we measured on a single PC and a single phone, and we haven't yet exported the same video in CapCut, DaVinci Resolve or Premiere. What's missing is in [Still to verify](#10-still-to-verify).

- Every experiment, including the failed ones: [EXPERIMENTS.md](EXPERIMENTS.md)
- The numbers in a table: [data/measurements.csv](data/measurements.csv)

## What makes us different

### Built to be driven by an AI, using few tokens

A token is the small piece of text an AI charges for. Here the AI decides as little as possible and the program does the repetitive work.

- **Another AI can drive the whole editor** through an MCP connector with **89 tools**: cuts, images, animations, subtitles, colors, tracks, stories, news and export.
- **The AI sees only 3 of those 89.** It looks up the one it needs when it needs it. What it reads at the start drops from about 68,000 characters to 1,900: **36 times less**.
- **Up to 15 steps in a single order.** One round trip instead of 15.
- **Exporting doesn't use a single token.** Neither do rendering subtitles, animations and colors, or cutting out the person: the program does it on your own device.
- **There is also a no-AI mode** for placing images and assembling news.
- **A person approves what matters**: the AI proposes the cuts, but doesn't sign them off.

### From idea to video, not just editing

| For | What it does |
|---|---|
| **Stories** | 29 topics and 105 drawing styles. From one idea you get the script, three opening lines to choose from and the instructions to create each image |
| **News** | From an audio file to a vertical video with animated scenes |
| **Movies and series** | Trailers, fragments and freely licensed photos |
| **Clips** | Looks for the best moments in a long video |
| **Recording** | A teleprompter that follows your voice, and the phone's camera |

### How it was made: Eister's ideas and the AI programming

Cortalisto didn't come from telling an AI "make me an editor". From day one, **Eister**, who is not a programmer, brought the ideas, tested every version, found the faults and ordered the fixes. **The AI wrote the code, and it often got stuck** or settled too early. In those cases, the way out was one of Eister's ideas:

| Where the AI got stuck | Eister's idea | What happened |
|---|---|---|
| Exporting on the phone inside Chrome took 11:32 and looked like the limit | Our own Rust engine, without Chrome | **1:30** |
| The PC engine took almost as long as the video lasted | A single pass, in half the time | 10 minutes in **3:36** |
| Template news took as long as it lasted | Take work away from JavaScript and move it to Rust | From 1:03 to **0:39** |
| A black flash showed between two images and no test caught it | Watch the video with human eyes: that's how it was found | Fixed |
| It split the stories into 105 separate topics | Merge them: "a single niche should have everything" | 29 topics |

**What we learned:** the AI measures and programs fast, but someone has to say "this isn't good enough yet" and suggest another way.

## 1. What it is

Cortalisto is an editor for vertical videos in Spanish (1080x1920 at 30 frames per second): short news and 6 to 10 minute stories with a person talking. It cleans the voice, places images, adds subtitles and effects, and exports.

The challenge was this: **exporting must take less time than the video lasts, with everything on, on a PC without a dedicated graphics card.**

## 2. Where we tested it

| | PC | Phone |
|---|---|---|
| Device | Desktop, Windows 11 | Poco F7 Pro, Android |
| Processor | AMD Ryzen 7 5700G, 8 cores and 16 threads | Snapdragon 8 Gen 3 |
| Graphics | Integrated Radeon (Vega 8) | Adreno 750 |
| Memory | 16 GB DDR4-3200, **a single stick** | LPDDR5X |
| What compresses the video | The processor, with x264 | The phone's video chip |
| Conditions | Chrome open (about 6 GB in use) | Screen on, 38 to 43 °C |

Not tested yet: NVIDIA cards, Intel processors, Mac, iPhone and other Android phones.

## 3. Today's times on the PC

![Export time before and now](img/en/antes_ahora.svg)

Rounds 12 and 13, **the same video in each row**. For the story, the 10 minutes and "Cuts only", today's figure is more recent and includes the latest improvements.

| Full video | Length | Round 12 | Today | Times its length |
|---|---|---|---|---|
| Story with everything on (circle, silhouette, colors, 3 tracks, animations, phrases, carousels) | 10:00 | 9:32 | **3:36** | 0.36 |
| Story with the person on screen | 6:04 | 4:53 | **1:53** | 0.31 |
| Voice and images | 12:21 | 8:21 | **3:34** | 0.29 |
| Cuts only, nothing on top, with subtitles | 5:45 | 2:17 | **1:49** | 0.32 |
| News with animated drawings, voice only | 1:21 | 1:38 | **0:38** | 0.47 |
| News made with templates, voice only | 1:02 | 1:07 | **0:39** | 0.63 |

"Times its length": 0.36 means that 10 minutes of video take 3.6 to export. **Less is better.**

**The heaviest things you can ask of "Cuts only"**, measured on 2026-12-31 with the full editor:

| What goes on top | Length | Before | Today | Size |
|---|---|---|---|---|
| 108 images (27 are videos), backgrounds, videos on top, animations, 42 phrases and music | 9:40 | 6:27 | **4:40** | 752 MB |
| A background video behind the cut-out person | 4:50 | 3:11 | **2:22** | 819 MB |
| Background photos behind the cut-out person | 4:50 | 2:32 | **1:43** | 685 MB |
| Images | 4:50 | 2:08 | **1:47** | 424 MB |

In the two background cases, the PC was somewhat busy when "before" was measured, so part of the improvement comes from that.

**The weak spot that remained:** template news took as long as it lasted. Everything moves in every frame (the background, the globe, the camera), and the program redrew about 66 pieces each time. Now each drawing is made once and stored, and per frame we only compute where each one goes: from 101 to 55 milliseconds per frame on one thread.

## 4. How the engine is built

Before, several programs handed the video to one another and kept intermediate copies. Now **a single Rust program does everything in one pass**:

![Before, several programs with copies; now, a single pass](img/en/una_pasada.svg)

```mermaid
flowchart LR
    A[Read the recording] --> B[Paint with the graphics card]
    B --> C[Convert to video format on the card]
    C --> D[Add subtitles]
    D --> E[Compress]
    S[Mix the sound] --> F[Final MP4]
    E --> F
```

| Step | With what |
|---|---|
| Read video | FFmpeg on the PC; the phone's chip on the phone |
| Combine layers, cut-outs, transitions, colors and blurs | Rust with OpenGL ES 3 |
| Cut out the person | A small neural network, inside the same process |
| News scenes | React drawn **without a browser** |
| Subtitles | Our own text engine in Rust |
| Compress on the PC | Tuned x264: two at once, half the video each |
| Compress on the phone | Two hardware compressors at once |

It is the same code base on the PC and on the phone.

**What isn't ours:** FFmpeg reads the videos and x264 compresses them on the PC. They are excellent projects by other people. What we made is everything that happens in between and the way it is coordinated.

### What helped most

1. **A single program, no intermediate files.** It was the biggest change: 10 minutes with everything on, from 572 to 252 seconds.
2. **Not waiting for the graphics card.** Reading directly from shared memory cut one step from 11.8 to 1 millisecond per frame.
3. **Not uploading the same frame twice** to the card.
4. **Measuring the compressor instead of guessing.** Well-tuned x264 used 3.7 times less processor than our previous x265, with similar quality.
5. **Draw once, move many times.** In animated templates, from 1:03 to 0:39.
6. **A single thread per small neural network.** With 16 threads it used 78.6 milliseconds of processor per frame. With one, 8.3.

![The pieces of an animated template](img/en/plantilla_capas.jpg)

![More threads are not always faster](img/en/hilos.svg)

### Is there any JavaScript left?

| When exporting | Does it use JavaScript? |
|---|---|
| Stories, "Cuts only", movies | **No** |
| How the person appears: circle, silhouette, half and half, background | **No** |
| Subtitles, colors, animations, carousels, sound | **No** |
| News with animated drawings | **Yes, one part**: it says what moves. Rust already computes the background, the globe and the turns |

That part runs inside the engine, without opening any browser. The editor's screen is a web page, but that doesn't affect how long exporting takes.

### What limits it today

On the PC, the processor: **x264 takes 56% and reading the videos, 32%.** Before, the limit was memory.

## 5. Is a phone faster than a desktop PC?

If you ask the internet which is better, a **Ryzen 7 5700G** or a **Poco F7 Pro**, the typical answer is the PC. We exported **the same three videos on both devices, with the same engine**, and this is what came out:

![Frames per second on the PC and on the phone](img/en/pc_celular.svg)

| The same video | Length | PC | Phone | Winner |
|---|---|---|---|---|
| Story with the person, images and effects | 6:04 | 1:51 to 1:59 | **0:43 to 0:48** | **Phone**, about 2.5 times |
| News with drawn scenes | 1:21 | 0:41 to 0:44 | 0:39 | Almost a tie |
| News made with animated templates | 1:02 | 0:41 to 0:44 | 0:41 to 0:44 | Tie |

Before the latest improvement, templates took 0:57 on the PC and 1:30 on the phone.

### What about quality?

We measure it in dB: the higher, the closer to the original.

![What dB are, with a sample photo](img/en/que_es_db.jpg)

We compared the story (1,700 frames, brightness only) against a lossless copy made on the PC:

| What compresses | Size | Similarity (PSNR) | Similarity (SSIM) |
|---|---|---|---|
| PC, x264 | 403 MB | **41.3 dB** | **0.978** |
| PC, Radeon chip | 464 MB | 39.5 dB | 0.967 |
| Phone, Snapdragon chip | 400 MB | 37.7 dB | 0.966 |

**The phone runs faster, but the PC keeps more detail at the same size.** The lossless copy was drawn on the PC, so a small part of the phone's difference may come from how its graphics card rounds numbers.

### Why it happens

| | Ryzen 7 5700G | Snapdragon 8 Gen 3 | Advantage |
|---|---|---|---|
| Processor, all cores (Geekbench 6) | 63% more | Reference | **PC** |
| Theoretical graphics power | about 2.0 trillion operations per second | 2.3 to 2.8, depending on the source | Phone, slightly |
| Memory speed | 25.6 GB/s with one stick (we measured 24) | about 77 GB/s | **Phone, 3 times** |
| Compressing the video | Done by the processor | Done by a dedicated chip | **Phone** |

1. **The phone has a specialist.** Its video chip compresses while the processor does other things. On the PC, compressing is more than half of the work.
2. **The phone's memory is about three times faster.** An uncompressed vertical frame takes about 8 MB and is copied several times. At 100 frames per second, memory matters a lot.
3. **The more there is to compute per frame, the closer the PC gets.** With drawn scenes and templates, both end up almost equal.

### "But the 5700G also has a video chip"

True, and we tried it. With it, 2 simple minutes of "Cuts only" took 32 seconds, against 42 with x264. The problem is size: **in stories and news, at the same quality, the file is 43% larger.** That's why it is used only when, with that recording, the file is no larger and looks no worse.

### So which one is better?

- **To export a video with a person, images and effects quickly:** in our tests, the phone.
- **For the best picture at the same size:** the PC.
- **For news with drawings and templates:** either one.
- **To work for a long time:** the PC, almost certainly. On the phone, an 8:25 video went from 1:30 to 1:52 just by starting at 43 °C instead of 38. A long series hasn't been measured.

**The useful conclusion:** for exporting video, "which processor is faster" is the wrong question. Ask what does the compressing, how fast the memory is and how much heat it can take.

*The 5700G's graphics power is a calculation (512 units × 2 × 2.0 GHz). The Snapdragon and Geekbench 6 data come from [NanoReview](https://nanoreview.net/en/soc/qualcomm-snapdragon-8-gen-3) and [CPU-Monkey](https://www.cpu-monkey.com/en/compare_cpu-qualcomm_snapdragon_8_gen_3-vs-amd_ryzen_7_5700g), as shown by the search engine.*

## 6. From Chrome to Rust on the phone

![The same 8:25 video on the phone](img/en/celular.svg)

The same 8:25 video on the same phone:

| Version | Time |
|---|---|
| Inside Chrome, already optimized | 11:32 |
| First installed app, in Rust | 2:49 |
| Telling Android the work is urgent, at 41 °C | 2:09 |
| Two compressors at once, at 43 °C | 1:52 |
| **The same, starting at 38 °C** | **1:30** |

![The news video that rebooted the phone](img/en/memoria_celular.svg)

What we learned:

- **Heat rules.** A time without a temperature doesn't say much.
- **A serious mistake:** the first version that drew news on the phone used 4.5 GB of memory and **rebooted it**. With a memory cap and a heat brake, 1:24 of news took 1:01, and with today's version 1:21 takes 0:39.
- **The sound came out 43 milliseconds late**, because Android's compressor adds silence at the start and doesn't say so.

## 7. Comparison with other editors

![Frames per second of each editor](img/en/comparativa.svg)

**What we do well:**

- **On the phone, 135 to 254 frames per second** in full 6 and 8 minute stories. Our best figure beats CapCut's on a laptop (176).
- **On the PC, 83 to 104 frames per second in 6 to 12 minute videos**, with the person cut out, images, effects and subtitles. The CapCut test was a 5-minute video with 3 layers, and Framewave's was 10 seconds with a GTX 1060 card.
- **We keep our speed in long videos.** The 12:21 one exports in 3:34.

![Videos with animated drawings, no dedicated card](img/en/comparativa_animadas.svg)

**For animated videos without a dedicated card, ours is, to date, the fastest we found with published times.** Kario goes higher, 223 to 267, but with an RTX 5090, one of the most powerful cards there is.

### Times published by others

**We did not measure these numbers.** Each one uses a different device, video and quality, so **they are not a ranking**. We list them with their source to give an idea of where each one stands.

| Program | Device | Test | Frames per second |
|---|---|---|---|
| [CapCut desktop](https://techsnopy.com/capcut-desktop-vs-davinci-resolve-on-a-mid-range-windows-11-laptop-real-export-speed-ram-usage-watermark-test/) | 6-core laptop, integrated graphics | 5:00 at 60 frames, 3 layers, color and subtitles: 1:42 | 176 |
| [DaVinci Resolve free](https://techsnopy.com/capcut-desktop-vs-davinci-resolve-on-a-mid-range-windows-11-laptop-real-export-speed-ram-usage-watermark-test/) | The same laptop | The same test: 2:38 | 114 |
| [Framewave](https://github.com/QDHShamiro/framewave) (Rust) | GTX 1060 | 10 s of 4K to 1080p with a title: 4.3 s | 70 |
| [HyperFrames](https://staffos.xyz/blog/hyperframes-vs-remotion-render-benchmark) (browser) | Server with 8 virtual cores | Animated cards over vertical video | 9.7 to 23 |
| [Remotion](https://staffos.xyz/blog/hyperframes-vs-remotion-render-benchmark) (browser) | The same server | The same test | 6.6 to 13.5 |
| [Kario](https://www.karioai.com/blog/kario-vs-hyperframes-vs-remotion-render-benchmark) (the maker's own test) | Core Ultra 9 and RTX 5090 | 30 s titles and graphics | 223 to 267 |
| **Cortalisto, PC** | Ryzen 7 5700G, integrated graphics | Full 6 to 12 minute stories | **83 to 104** |
| **Cortalisto, PC** | The same | "Cuts only" with backgrounds, videos and animations | **61 to 84** |
| **Cortalisto, PC** | The same | Drawn and template news | **45 to 64** |
| **Cortalisto, phone** | Poco F7 Pro | Full 6:04 and 8:25 stories | **135 to 254** |

**CapCut against us, no tricks:** in its published test, CapCut gets more frames per second than our PC (176 against 83 to 104). But the jobs are different: theirs is a 5-minute video with 3 layers; ours are 6 to 12 minute stories where, on top of that, a neural network cuts out the person frame by frame. That article doesn't state the final quality either. On the phone, our engine reaches 254. The same video still has to be measured on both.

### Open editors that remove silences and filler words

| Project | Silences | Repetitions | Filler words | Who decides | Publishes export times |
|---|---|---|---|---|---|
| [video-use](https://github.com/browser-use/video-use) | Yes | Yes, false starts | Yes | An AI; you approve the plan | No |
| [Vedit](https://github.com/onetwothird/Vedit) | Yes | Yes | Yes | Rules; then you or an AI | No |
| [MakeMyClip](https://github.com/MakeMyClip/editor) | Yes | Yes | We didn't see it | An AI with its tools | No |
| [Cutscript](https://github.com/astrospacelive-maker/cutscript) | Yes | Doesn't say | Yes | You or an AI | Gives no figures |
| [Orkas VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | Yes | Yes | Yes | An AI | No |
| [Framewave](https://github.com/QDHShamiro/framewave) | Yes | We didn't see it | Yes | You or an AI | Yes |
| [CanCut](https://github.com/thumanggors/cancut) (Windows and Android) | Doesn't say | Doesn't say | Doesn't say | You or an AI | No |
| **Cortalisto** | Yes | Yes, the last take stays | Yes | **Rules and an AI propose; a person approves** | **Yes, here** |

*According to each project's page, read on 2026-12-31. They may have changed.*

### What is different about it

- **An AI driving the editor isn't unique either.** Several on this list do it. Our approach is that the AI reads very little and the program does all the heavy work.
- **Removing filler words is no longer new.** Many do it, and it would be false to sell it as something unique.
- **What we hardly found elsewhere** is all of this together: the same engine measured on a PC and on a phone, full 6 to 12 minute videos instead of 10 to 30 second clips, and **the list of everything that went wrong**.

## 8. How it cleans the voice: filler words, silences and repeated takes

![One minute of real audio, before and after](img/en/limpiar_onda.png)

That minute became 42 seconds. This is how it looks in the editor, with doubtful cuts in yellow and safe ones in red (the editor is in Spanish):

![The editor with pauses and repetitions marked](img/editor_limpiar.jpg)

**A real example from that recording** (translated from Spanish):

| What was said | What stays |
|---|---|
| ~~Stay at the end,~~ stay until the end because you'll see his strategies | Stay until the end because you'll see his strategies |
| In Richford, ~~a small town in the States,~~ a small town in New York | In Richford, a small town in New York |

**What it didn't find on its own:** in the same recording, "1930" is said and immediately corrected to "1939". The rules didn't flag it. That's what the person and the manual AI mode are for.

### Step by step

1. **It turns voice into text**, with the time of every word.
2. **It marks what's unnecessary**:
   - *Certain filler words*: "eh", "em", "mmm".
   - *Doubtful filler words*: "este", "o sea", "bueno" (the Spanish "um", "I mean", "well"), only if they stand alone between pauses. In a normal sentence they are real words.
   - *Disguised filler words*: when the speech program writes an "eh" as if it were "a", "y" or "la".
   - *Repeated takes*: the last one stays.
   - *Silences*: it doesn't delete them all. It leaves a different pause at a comma, at a period and mid-sentence, so it doesn't sound like a robot.
3. **Manual mode with whichever AI you like.** The editor prepares a text, you paste it into your AI and bring back the answer. No need to pay for an automatic connection.
4. **The AI never decides seconds.** It only says which words stay. The program finds them in the audio and cuts at the exact edge.
5. **It listens to the result again** and, if there are doubts, repeats for up to 3 rounds.
6. **Nothing is cut without permission.** The person approves.

**What we measured:**

| Test | Result |
|---|---|
| Finding 21 repetitions planted on purpose | 18 in the cloud in 10 s; 19 on the PC in 73 to 89 s; none false |
| Finding cuts that were being missed, with 1 false alarm per minute (18 videos) | From 67% to 76% with 5 small networks of our own |
| Searching for repetitions by letters or by meaning | By letters 43 of 45; by meaning, 38 to 42 |
| Placing each word in its spot, Rust version against the previous one | 18,994 words: none changed |
| Filler words: how many it finds and how many it invents | **Not measured separately** |

## 9. What the editor does, in pictures

### How the person appears

![Eight ways to appear in the video](img/en/formas.jpg)

You choose with one button, for the whole video or just a piece. With any image or video as the background:

![Tab to choose how the person appears](img/editor_como_salgo.jpg)

### Images, effects and news

![Carousel, polaroid photo, big phrase and animated news](img/en/efectos.jpg)

- **Images**: they place themselves where they are talked about; there are also carousels and collages.
- **News**: from audio to video, with drawn scenes.

### Animations

28 entrances and 22 movements, on any track. You pick the ones you like and the editor mixes them:

![Animation window](img/editor_animacion.jpg)

### Subtitles and big phrases

![Window for editing subtitles](img/editor_subtitulos.jpg)

### Colors

There are 3 automatic settings (color, lighting and sharpness) and 6 manual ones. **You choose the intensity of each one**: the automatic ones go from 0 to 100%, and the manual ones from -100 to 100%. You can change the whole video or just a piece, and "Reset" puts it back as it was.

![The same take at 0, 40 and 100% intensity](img/en/colores.jpg)

A light touch is enough for most takes. Turning everything up to the maximum usually looks too strong.

![The whole editor with the color window open](img/editor_completo_colores.jpg)

The window up close (in Spanish, like the whole app): each slider raises or lowers the intensity of one setting, and the arrow beside it resets it.

<img src="img/editor_colores.jpg" width="380" alt="Color window, with an intensity slider for each setting">

### Teleprompter that follows your voice

![Teleprompter](img/editor_teleprompter.jpg)

### And also

- **Timeline**: several video and audio tracks, split, copy, magnet, speed from 1 to 3 times without changing the pitch, volume from 0 to 1000% and 100 undo steps.
- **Phone**: it sends the project with a QR code and the phone exports it.
- **AI control**: 89 MCP tools, explained [above](#what-makes-us-different).
- **Output**: MP4, MP3, WAV, M4A and SRT subtitles.

*The examples come from a test video. The period scenes are AI-generated images.*

## 10. Still to verify

- [x] The same video on the PC and on the Poco F7 Pro, with time, size and quality.
- [x] Animated templates on the phone, with the latest improvement.
- [ ] **The same video in CapCut, DaVinci Resolve and Premiere**, on this same PC.
- [ ] PCs with **NVIDIA** and with **Intel**, and older machines.
- [ ] Other Android phones.
- [ ] How much electricity each device uses per video.
- [ ] Several videos in a row on the phone, until it is fully hot.
- [ ] A second memory stick in the PC. We think it would help, but it isn't measured.
- [ ] Hits and misses for filler words alone.
- [ ] Someone else repeating the tests.

## 11. Next steps

1. **The whole engine in Rust.** Move the last thing left in JavaScript: moving the scenes in animated news. It is what slows down that kind of video the most.
2. **Then, the rest of the editor.** Move to Rust, piece by piece, the support programs that are in Python today, starting with the slowest or heaviest.
3. **Less memory on the phone.** Template news uses 1.9 GB. Bringing it down to 1.5 would let more threads work at once.
4. **The same video against CapCut, DaVinci Resolve and Premiere**, on this PC.
5. **More devices**: NVIDIA, Intel from the eighth generation on, and other phones.

Each step will be measured like the previous ones, and the result will be posted here, good or bad.

### When is the app coming out?

There is no date yet. First we want to add more features and test them well. When it's ready, we'll announce it at [cortalisto.blogspot.com](https://cortalisto.blogspot.com/).

## 12. How we measure

- **Full videos**, not just short pieces.
- **The same video before and after**, with the same programs open.
- **Test pieces, at least twice.** The same test can vary by up to 10%. Several full videos were measured only once.
- **Quality with numbers and with our eyes:** we set ourselves a limit of 0.3 dB of loss when tuning, and we also look at the pictures.
- **We look for faults:** black frames, frozen picture and voice out of step with the mouth.

**Limits:** we measured it ourselves, on our devices and with our videos. The recordings are personal and are not published.

## License

The text, charts and data are free under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/): you can copy and use them if you say where they came from: "Cortalisto, by Eister". The Cortalisto program is not included.

CapCut, DaVinci Resolve, Premiere and the other names belong to their owners. We have no relationship with them.
