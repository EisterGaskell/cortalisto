# Experiment notebook

What we tried, with its numbers, including what went wrong. Back to the [summary](README.md). · [Español](EXPERIMENTOS.md)

**How to read it**
- **dB** and **SSIM** measure similarity to the original. More is better. An SSIM of 1 is identical.

![What dB are, with a sample photo](img/en/que_es_db.jpg)

- **crf** is the compressor's quality knob: lower looks better and weighs more.
- **Compare only within each table.** The video and the conditions change between tables.

## 1. The engine's 13 rounds on the PC

| Round | Date (2026) | What changed | Result |
|---|---|---|---|
| 1 | Dec 15 | The talking person is no longer drawn in Chrome | 6:54 video: 1129 → **902 s** |
| 2 | Dec 16 | Circle by direct calculation | The same: **866 s** |
| 3 | Dec 17 | Turns in Rust, 5 pieces at once | The same: **713 s** |
| 4 | Dec 18 | Stories no longer use Chrome; first time with the graphics card | The same: **873 s**, slower |
| 5 | Dec 19 | Chrome fully off in stories | The same: **798 s** |
| 6 | Dec 19 | Color, sharpness and subtitles in one Rust step | The same: **559 s** |
| 7 | Dec 20 | Nothing opens a browser | 12:21 video: 697 → **687 s** |
| 8 | Dec 23 | Less memory per step, silhouette only in its area | 4:47 video: 493 → **310 s** |
| 9 | Dec 24 | Memory counted by what is really used | The same, with Chrome open: 364-406 → **320 s** |
| 10 | Dec 24 | All tracks in one pass | With 0, 1 or 10 tracks: **320-321 s** |
| 11 | Dec 24 | A single color painter for everything | 5:01 story with colors: 494 → **450 s** |
| 12 | Dec 25 | The person is painted once; compressor chosen by measuring | 6:04 cuts only with images: 747 → **241 s** |
| **13** | Dec 28-31 | **A single program, one pass, no intermediate files** | 10 minutes with everything on: 572 → 252 → **216 s** |

**Round 4 was worse than round 3** and it stayed, because removing the browser opened the way for the next ones.

## 2. Compressing the video

### 600 frames of a story

| Compressor | Processor seconds | dB | SSIM | Megabits per second |
|---|---|---|---|---|
| x265 superfast (the previous one) | 116.3 | 42.97 | 0.9831 | 13.57 |
| **x264 veryfast tuned, crf 19.2** | **31.4** | 42.40 | 0.9838 | 11.71 |
| **x264 veryfast tuned, crf 19.8** | **30.8** | 42.05 | 0.9831 | 10.66 |
| x264 faster | 44.3 | 42.23 | 0.9838 | 10.76 |
| x264 fast | 49.9 | 42.30 | 0.9840 | 10.39 |
| x264 medium | 57.2 | 42.23 | 0.9836 | 9.60 |

### 600 frames of a clean recording

| Compressor | Processor seconds | dB | SSIM | Megabits per second |
|---|---|---|---|---|
| x265 superfast crf 17.8 | 87 | 43.27 | 0.978 | 7.3 |
| x265 medium crf 17 | 194 | 45.33 | 0.985 | 10.4 |
| x265 faster crf 16.2 | 114 | 46.62 | 0.988 | 11.3 |
| x264 superfast crf 17 | 33 | 45.23 | 0.988 | 21.9 |
| x264 veryfast crf 16 | 45 | 43.86 | 0.985 | 13.0 |
| x264 medium crf 17 | 101 | 44.37 | 0.985 | 12.4 |
| AV1 (SVT) level 10, crf 16 | 38 | 43.09 | 0.980 | 11.8 |
| AV1 (SVT) level 8, crf 20 | 75 | 43.49 | 0.980 | 9.1 |

### Discarded

| Idea | What happened |
|---|---|
| The PC's AMD chip in H.264, for stories and news | At equal quality the file is 43% larger |
| The same chip in "Cuts only", always | 5:45 in 94 s, but 719 MB against 551. Now it is measured with each recording |
| The AMD chip in H.265 | Between 60 and 74% larger for the same quality |
| Chip and x264 at once | 17 to 19.6 s against 14.3 for the chip alone |
| Two AMD chip compressors at once | 19.8 s against 11 for just one |
| A single x264 with 16 threads | A third of a second blurry after an image change |
| x264 superfast instead of veryfast | Loses 0.45 dB and is 9% larger |
| x264 without trellis | Loses 0.5 dB |
| x265 ultrafast | Loses 3 dB |
| Newer x265 | The same on this machine |
| AV1 | Fast, but larger at equal quality; we didn't confirm that social networks accept it |
| Compressors in Rust (rusty_h264, rav1e) | Discarded because of their published data; we didn't measure them |
| More than 20 individual x264 and x265 settings | None saved time without losing quality |

## 3. Combining layers and moving frames

| Change | Before | After |
|---|---|---|
| Reading directly from memory shared with the card | 11.8 ms per frame | **1 ms** |
| Converting to video format on the card | 3.95 ms | **1.2 ms** |
| Network that cuts out the person, input on the card | 3.1 ms | **2.0 ms** |
| Painting the person only once in Rust | 97 ms | **10.9 ms** |
| Blurred background in parallel | 340-410 ms | **11 ms** |
| Cutting out the person from a track's video | 193 ms | **28 ms** |
| Pipes between programs in 64 KB pieces | 42.6 s | **39.3 s** (80 s of video) |

### The neural network that got worse with more threads

![More threads are not always faster](img/en/hilos.svg)

| Threads | Processor per frame | Wait per frame |
|---|---|---|
| **1** | **8.3 ms** | 8.4 ms |
| 2 | 14.8 ms | 8.4 ms |
| 4 | 20.8 ms | 6.1 ms |
| 8 | 32 ms | 4.6 ms |
| 16 | 78.6 ms | 5.3 ms |

We chose 1 thread and several networks at once: it uses 9 times less processor.

### Discarded

| Idea | What happened |
|---|---|
| Reading the videos with the card | 47 to 50 s against 41 to 43: memory is the limit |
| Combining two layers with FFmpeg and Vulkan | 115 frames per second against 291 with the processor |
| More pieces at once | 385 frames per second with 4 processes, 354 with 12: memory saturates |
| Queues of 20 or 40 frames | The same |
| Compiling for newer instructions | 22.1 and 22.7 s against 23.4 in one test; nothing in another |
| Blood, an experimental compiler | 7% in sharpness only, and it is a very early version |

## 4. Drawing news without a browser

| Change | Before | After |
|---|---|---|
| Combining scenes in strips and not repainting what doesn't change | 9.9 frames per second | **59.8** |
| 60 s news video with everything on | 226 s | **62 s** |
| Changing how each thread allocates memory on Windows | 82.6 s | **21.6 s** |
| News video with videos inside | 176 s | **35 s** |

One expensive detail: with 12 threads, **65% of the time** was spent at one shared point in Windows that they all had to go through.

**Animated templates, from 1:03 to 0:39** (1:02 video). More threads didn't fix it: 14 or 16 gave 3% and asked for 700 MB more. What worked was not repeating drawings:

![The pieces of an animated template](img/en/plantilla_capas.jpg)

| Change | Milliseconds per frame (one thread) |
|---|---|
| Before: everything was drawn in every frame | 101 |
| The background is drawn once, and per frame we only compute where each piece goes | 64 |
| The turning scene is split into stored layers | 53 |
| The globe, with its points computed in Rust | 50 |

Splitting a scene into layers has traps: whatever floats must stay on top of whatever flows, a zero-size box can't be split, and what isn't visible yet still has to take up its space. We found them by comparing 48 frames of the 10 templates in 3 colors.

## 5. The phone (Poco F7 Pro)

| Test | What happened | Kept |
|---|---|---|
| Exporting inside Chrome | 8:25 in 11:32. The bottleneck is combining the layers inside the browser | No |
| First standalone Rust engine, with fewer features | 2:31, then 2:02 | It was completed |
| Two compressors, first attempt | 2:18 to 2:31 with the phone at 39-44 °C: more heat and late sound | Not then |
| Two compressors, after halving text and sound work | **1:30** at 38 °C, 1:52 at 43 °C; with one, 2:33 | **Yes** |
| H.265 and other chip modes | None really wins | No |
| News, first version | 16 s in 56, with 4.5 GB. **The phone rebooted** | No |
| News with a memory cap and a heat brake | 1:24 in **1:01** | **Yes** |
| Audio only, 8:25: MP3 | From 65 to **11 s** | **Yes** |
| Audio only, 8:25: WAV / M4A | From 51 to **11 s** / from 38 to **24 s** | **Yes** |

![The news video that rebooted the phone](img/en/memoria_celular.svg)

At 43 °C the chip slows down suddenly: from 7.2 to 9.2 milliseconds per frame.

## 6. Speech to text

With **a single voice**, in Spanish. The reference text slightly favors Google.

| Model | Error |
|---|---|
| Google, in the cloud | 3.2% |
| Cohere 2 large, on the PC | 3.2%; takes almost as long as the audio |
| Nano | 8.3% |
| Parakeet | 13.1% |
| CrisperWhisper small | 13.9% |

- Splitting the audio in two halves reduced missing words **from 25 to 2**. Asking again for the same audio gave the same answer.
- **Aligning words in Rust**: the model went from 1,204 to 904 MB and none of 18,994 words changed. At half the size (603 MB), 1 in about 6,100 moved by 20 milliseconds, and it was discarded.

## 7. Cutting mistakes and repetitions

![One minute of real audio, before and after](img/en/limpiar_onda.png)

| Test | What happened | Kept |
|---|---|---|
| Our own small networks, with 18 videos | From 67 to 76% found, at 1 false alarm per minute | Yes |
| A local decision model | No improvement; 3.4 s per sentence and 4 GB | No |
| Memory of phrases the person usually cuts | Gets 0 of 143 right | No |
| Learning the color of the warnings with more videos | Stalls at 92% from 8 to 11 videos on | Ceiling |
| Learning the edges of the cut | From 86.4 to 86.6% | No |
| Comparing by meaning | 38 to 42 of 45 repetitions; by letters, 43 | No |
| A long pause as a sign of a mistake | Only 14 of 65 were | No |

## 8. Teleprompter that follows your voice

![Teleprompter](img/editor_teleprompter.jpg)

8 recordings: how many words away from the voice the text is, on average.

| Method | Distance |
|---|---|
| Fixed speed | 14.9 words |
| By volume and pauses, without internet | **2.3 words** |
| Recognizing words (simulated) | 1.8 words |
| By volume, following a single possible spot | 137: it gets lost and doesn't come back |

## 9. Choosing the best moments for clips

29 videos, compared with YouTube's "most replayed". **Choosing at random gives 0.99.**

| Method | Result |
|---|---|
| Short clips, our own score | 1.05 |
| Short clips, scored by an AI | 0.93, worse than chance |
| Long clips, 75 to 90 s | Tied with chance |

It is a very small improvement. We don't have a method that predicts what goes viral.

## 10. Mistakes that cost us dearly

### The circle that shook

The editor can show the speaker's face inside a **circle that moves across the screen**. Instead of gliding, it jittered.

![The circle shaking and fixed](img/en/circulo_temblaba.gif)

![Frame by frame, where it appeared and where it should have been](img/en/circulo_temblaba.jpg)

**Why:** the order to move arrived a little early or a little late, depending on how busy the PC was. Two exports of the same video matched in only 62% of the frames.
**Fix:** compute the position from the exact time of each frame. They matched 100%.

### The title that appeared mid-screen

![The title that jumped](img/en/titulo_saltaba.svg)

**Why:** what wasn't visible yet took up no space, so the title was placed as if it were alone. When the rest appeared, it jumped.
**Fix:** invisible items keep their place from the start.

### Comparing with misaligned frames

To know whether a video lost quality, you compare it frame by frame. If one is ahead, the score is bad even if the video is fine.

![Comparing correctly and comparing one frame late](img/en/cuadros_corridos.jpg)

**It happened to us with the phone:** a first measurement gave 26.8 dB. Once the frames were aligned, it was 37.7.

### Uploading the same thing to the card twice

The same frame traveled to the graphics card twice. The video came out fine and nobody noticed. Together with the waits, it cost more than a minute in a long video.

### Optimizing what isn't the bottleneck

We tried compressing with the card's chip in the old engine and it barely helped. The bottleneck was the copies on disk:

![Before, several programs with copies; now, a single pass](img/en/una_pasada.svg)

### Trusting a single measurement

The same test, with nothing changed, took 117 seconds once and 131 another time. With a single measurement you can believe something got better when it was just luck.

### Running out of memory doesn't always give an error

On the PC, a program kept spinning forever without writing anything. On the phone, the device rebooted (see the phone section above).
