---
title: "AAC on ESP32: Encoder and Decoder Guide"
description: "Run FAAC encoding and FAAD decoding in real time on ESP32, ESP32-S3 and ESP32-C6, including xHE-AAC. See which chip handles each profile, RAM costs, PSRAM needs and build sizes."
pageClass: esp32-aac-page
---

# AAC on ESP32

Two things decide what an ESP32 project can do with AAC: whether the chip has an **FPU**, and how much **internal RAM** the codec state needs. PSRAM is how you get past the second limit, but the profiles below all fit without it. A third lever is the build: every FAAC and FAAD feature is optional, an AAC-LC-only decoder is 34.8 KB of flash, and `-Dconst-tables=true` moves the lookup tables into flash so the decoder's static state all but disappears. See [Trim the build](#trim-the-build).

- **ESP32-S3 with PSRAM** is the board to pick. It runs every path tested here: decode and encode through HE-AAC v2 and xHE-AAC, plus 5.1 encode.
- **Classic ESP32 without PSRAM** decodes and encodes AAC-LC, HE-AAC v1 and xHE-AAC in real time, all from internal RAM. HE-AAC v2 encode opens and encodes on current builds (not speed-benchmarked there); decode does not run: the default and PS-less builds both run out of memory on the first v2 frame, because the lazy SBR/PS state does not fit in internal RAM.
- **No FPU (ESP32-C6, ESP8266):** FAAD decodes AAC-LC in real time on the C6, and xHE-AAC on its 16 kHz speech core; anything with SBR — HE-AAC, xHE music — is not real time there, and HE-AAC v1 in real time comes from Helix. FAAC encoding on the C6 is far below real time on stereo; mono voice is the target.

## Pick a board for your job

| Product | Audio path | Board | Build | Caveat |
| :--- | :--- | :--- | :--- | :--- |
| Smart speaker, voice assistant | TTS and stream playback (AAC-LC, HE-AAC v1); intercom is mono voice encode | ESP32-S3 on a PSRAM module | FAAD3 and FAAC defaults; `-Dencoder-usac=true` for low-bitrate intercom | Wi-Fi and Bluetooth share internal RAM: check `heap_caps_get_free_size` before trusting a table; HE-AAC v2 decode does not run on classic |
| Smart panel, thermostat, appliance prompts | short mono AAC-LC prompts from flash | any board with an FPU, the C6 included | trimmed decoder, 34.8 KB of flash: `-Ddecoder-sbr=false -Ddecoder-ps=false -Ddecoder-dab=false -Ddecoder-drc=false -Ddecoder-usac=false` | prompts at 24 kHz mono sit well inside the trim |
| Battery doorbell, baby monitor, intercom | mono voice encode and decode, real time, no PSRAM | classic ESP32 | FAAC and FAAD defaults | the C6 sits near 0.5×, not real time; internal RAM is enough |
| Wi-Fi speaker, internet radio | streamed AAC-LC / HE-AAC v1 decode, DAB+ optional | classic ESP32 or S3 | FAAD3 defaults (DAB frames on) | classic: HE-AAC v2 does not run, xHE music runs at 2.2× |
| Voice recorder, dashcam | mono or stereo AAC-LC, or xHE-AAC at the lowest bitrate, into storage | S3 or classic | `-Dencoder-usac=true` for xHE | the C6 is not real time for encoding |
| Wearable, hearing aid | xHE-AAC speech-core decode at low power | ESP32-C6 | FAAD3 defaults | speech core only, 3.1× real time; xHE music is 0.22× there |

## Choose your board

| Board | FPU | Plays in real time | Records in real time | What limits it |
| :--- | :--- | :--- | :--- | :--- |
| ESP32-S3 (240 MHz) | Yes | AAC-LC, HE-AAC v1, HE-AAC v2, xHE-AAC | AAC-LC, HE-AAC v1, HE-AAC v2, xHE-AAC, and 5.1 with PSRAM | 5.1 needs PSRAM |
| Classic ESP32 (240 MHz) | Yes | AAC-LC, HE-AAC v1, xHE-AAC (streamed) | AAC-LC, HE-AAC v1, xHE-AAC | HE-AAC v2 decode does not run (out of memory on the first frame, default and PS-less builds); v2 encode opens, unbenchmarked |
| ESP32-C6 (160 MHz) | No | AAC-LC, xHE-AAC (FAAD3, 16 kHz speech), HE-AAC v1 (Helix) | Nothing in real time; mono voice comes closest (about 0.5×) | No FPU: FAAC runs at a fraction of real time on stereo |
| ESP8266 (80/160 MHz) | No | AAC-LC (Helix) | None tested | No SBR, so no HE-AAC |

<Esp32Showcase view="devices" />

PSRAM depends on the module, not the chip: check your board's datasheet. HE-AAC v2 encode runs at about 2× real time on the ESP32-S3 for 48 kHz stereo, which is one scenario and a rough indication, not a general figure.

### Speed, times real time

Decode / encode, 48 kHz stereo music; speech and mono runs faster, see [xHE-AAC](#xhe-aac) and the [benchmark notes](#benchmark-notes). The C6's HE-AAC row is Helix, the only decoder that runs it there, and its xHE figure is 16 kHz mono speech — not the same workload.

| Board | AAC-LC | HE-AAC v1 | HE-AAC v2 | xHE-AAC |
| :--- | :---: | :---: | :---: | :---: |
| ESP32-S3 | 11.1× / 7.5× | 4.5× / 5.9× | 4.55× / 2× | 2.6× / 3.9× |
| Classic ESP32 | 10.4× / 6× | 3.9× / 2.8× | — | 2.2× / 2.8× |
| ESP32-C6 | 9.35× / 0.5× | 2.45× / 0.23× | — / 0.1× | 3.1× / 0.1× |

## What each feature costs in RAM

The state is allocated when you open the codec. It is the same at every bitrate and sample rate.

| Profile (2-channel build) | Decode peak | Encode peak |
| :--- | :--- | :--- |
| AAC-LC | ~40 KB | mono ~40 KB, stereo ~68 KB |
| HE-AAC v1 | ~40 KB | stereo ~68 KB |
| HE-AAC v2 | ~40 KB | stereo ~68 KB |
| xHE-AAC | stereo 93 KB, mono speech 75 KB | stereo 83 KB, mono speech 68 KB |

The 8-channel default build opens at ~164 KB for every profile and peaks there for LC and HE; `-Dmax-channels=2` quarters it. Encoder peaks above are 8-channel-build measurements of what the stream needs.

The spectra and PCM buffers are sized by the build's `MAX_CHANNELS`, so open-time state is a per-build constant; `-Dmax-channels=2` shrinks it to about a quarter. SBR, PS and USAC state is allocated lazily at the first decode of a stream that needs it, so an HE-AAC or xHE-AAC stream peaks above the open-time figure. The xHE-AAC peaks are heap measured on the 2026-12 build (see [Benchmark notes](#benchmark-notes)).

- **Stack:** the encoder measured 2.1 KB on an `xhe-aac-final-8` build and fits in a 3.5 KB task; the decoder measured 9.4 KB for AAC-LC and 10.2 KB for HE-AAC; budget 12 KB for a decode task.
- **Flash and static RAM:** the default FAAD build takes about 166 KB of flash and 35 KB of static RAM; the default FAAC encoder about 57 KB. Most of FAAD's footprint is optional; see [Trim the build](#trim-the-build).
- **HE-AAC v2 support costs flash and lazy heap on every HE stream.** With `-Dencoder-ps=true` the encoder gains about 10 KB of flash, and the decoder's PS state is allocated for HE streams even if you never encode v2.
- **More channels cost nothing on stereo streams.** A 6-channel encoder build uses the same state for a stereo stream as a 2-channel build.

## xHE-AAC

xHE-AAC (the USAC object type) is the low-bitrate profile with a speech core.

- **Decode** works out of the box: `decoder-usac` is on by default.
- **Encode** needs `-Dencoder-usac=true`; `-Dencoder-unidrc=true` adds MPEG-D DRC for about 6 KB more heap.

Measured on 2026-12-30 on `xhe-aac-final-8`, internal RAM only:

| Chip | Decode | Encode |
| :--- | :--- | :--- |
| ESP32-S3 | 2.6× real time (48 kHz stereo music), 18.7× (16 kHz mono speech) | 1.5× (24 kHz speech), 2.1× (16 kHz speech), 3.9× (48 kHz stereo music), 8.6× (24 kHz mono music) |
| Classic ESP32 | 2.0–2.4× real time, streamed; 8× (16 kHz mono speech) | 1.4× (24 kHz speech), 2.1× (16 kHz speech), 2.8× (48 kHz stereo music), 5.8× (24 kHz mono music) |
| ESP32-C6 | 3.1× real time (16 kHz mono speech); 0.22× (48 kHz stereo music) | not real time (0.1× on the speech core; the LPD transform has no SIMD or FPU path there) |

- **Heap peaks:** 93 KB for stereo decode and 83 KB for stereo encode; the 16 kHz speech core peaks at 75 KB (decode) and 68 KB (encode).
- **Open times:** encode in ≤3 ms in every build; decode in about 0.6 s unless you build with [const tables](#tables-in-flash-dconst-tablestrue), which cuts that to under 1 ms.
- **Fidelity:** decoded audio matches the host decoder at 103–106 dB SNR on every clip.

## When you need PSRAM

Compare the state size above with the internal RAM that is free in your own app, after Wi-Fi, Bluetooth and your tasks have started: `heap_caps_get_free_size(MALLOC_CAP_INTERNAL)`. If the state is close to that number, or the open call returns an out-of-memory error, move the state to PSRAM.

For reference, a bare ESP32-S3 (minimal firmware, Wi-Fi and Bluetooth not started) has about 245 KB free and a bare classic ESP32 about 257 KB. Free RAM is split into regions: on the classic ESP32 the HE-AAC v1 encoder opened and ran; the build with HE-AAC v2 support only opened on current builds, after region fixes, although 257 KB was free.

In practice:

- **5.1 encode always needs PSRAM** on the S3: its state is far larger than the 245 KB free.
- **Stereo HE-AAC v2 encode** opens on a bare S3 but leaves little for anything else; on the bare classic ESP32 it opens on current builds, where earlier builds failed.
- **Stereo HE-AAC v1 encode** ran on a bare classic ESP32, leaving about 115 KB for your PCM buffers and everything else.
- **HE-AAC v2 decode** ran from internal RAM on the S3. On the classic ESP32 it did not: the default and PS-less builds both ran out of memory on the first v2 frame.
- **Everything else — AAC-LC, HE-AAC v1, xHE-AAC, decode and encode — ran from internal RAM on every board and profile tested.** Every figure newly measured on this page comes from runs without PSRAM.

## If it doesn't fit

When opening the codec returns an out-of-memory error, work down this list:

1. **Encode mono, or AAC-LC.** State shrinks with channel count and profile.
2. **Leave HE-AAC v2 out of the encoder build** unless you encode v2. It adds about 10 KB of flash and PS state on every HE stream.
3. **Trim the decoder** ([below](#trim-the-build)). That saves static RAM, not the open-time state.
4. **Put the state in PSRAM.** Both libraries let you override `AllocMemory` and `FreeMemory` at build time. For the decoder, this moved HE-AAC v2 decode into a small internal-RAM footprint at a modest speed cost. Be aware that this moves every large `malloc` in your app.
5. **Choose a board with more RAM.**

## Trim the build

The default build enables SBR, HE-AAC v2 decoding, xHE-AAC decoding, DAB and DRC; most projects need only some of these.

- **HE-AAC v2 encode** is off by default and needs `-Dencoder-ps=true`.
- **xHE-AAC encode** is off by default and needs `-Dencoder-usac=true`, with its costs measured in the [xHE-AAC](#xhe-aac) section.

Pick the smallest build that covers what you need.

**What a build changes:** options cut flash for both libraries, and some decoder options also cut static RAM. The encoder's static RAM stays at 22 KB, and what you encode decides its codec state. This table pairs each profile's flash with the codec state it needs at run time (stereo).

| You need | Decoder build | Decoder flash | Decoder static RAM | Encoder flash |
| :--- | :--- | ---: | ---: | ---: |
| AAC-LC | `-Ddecoder-sbr=false -Ddecoder-ps=false -Ddecoder-dab=false -Ddecoder-drc=false -Ddecoder-usac=false` | 34.8 KB | 15.9 KB | 57.4 KB |
| + HE-AAC v1 | `-Ddecoder-ps=false -Ddecoder-dab=false -Ddecoder-drc=false -Ddecoder-usac=false` | 62.5 KB | 16.9 KB | 57.4 KB |
| + HE-AAC v2 | `-Ddecoder-dab=false -Ddecoder-drc=false -Ddecoder-usac=false` | 76.2 KB | 21.9 KB | 67.9 KB |
| + xHE-AAC | defaults (`-Dencoder-usac=true` to encode) | 165.7 KB | 34.7 KB | 128.3 KB |

Each switch on its own, against the defaults:

| Option | Removes | Flash | Static RAM |
| :--- | :--- | :--- | :--- |
| `-Ddecoder-dab=false` | DAB 960/120-sample frames; ordinary 1024-sample AAC is unaffected | −4.7 KB | −13.2 KB |
| `-Ddecoder-drc=false` | Dynamic range control | −2.9 KB | none |
| `-Ddecoder-ps=false` | HE-AAC v2 decode; those streams play as mono | −11.8 KB | −16.9 KB |
| `-Ddecoder-sbr=false` | All HE-AAC (also removes PS); HE streams then play as the half-rate core | −40.5 KB | −21.0 KB |

### Recording AAC (FAAC)

| I need to record | Build | Flash | Static RAM |
| :--- | :--- | ---: | ---: |
| AAC-LC (voice or music) | `-Dencoder-sbr=false` | 37.4 KB | 22.0 KB |
| Low-bitrate HE-AAC v1 | Defaults | 47.4 KB | 22.0 KB |
| Low-bitrate stereo HE-AAC v2 | `-Dencoder-ps=true` | 57.4 KB | 22.0 KB |
| 5.1 surround | `-Dmax-channels=6` as well | +0.7 KB | unchanged |

**Build options mostly save flash, not RAM.** The encoder's static RAM is 22 KB in every build, and its heap state depends on what you encode: mono against stereo, and AAC-LC against HE-AAC. Leave `encoder-ps` off unless you encode v2; it adds state to every HE-AAC stream.

### Tables in flash: `-Dconst-tables=true`

<Esp32Showcase view="memory" />

On a microcontroller flash is the cheap resource and RAM the scarce one, so this option is the recommended default for embedded builds: it stores the lookup tables of both libraries as constant data instead of computing them at the first open. Measured on an ESP32-S3:

| | Static RAM | Flash | Decode speed | First open |
| :--- | :--- | :--- | :--- | :--- |
| HE-AAC decoder | 58.2 → 0.7 KB | 78.9 → 127.2 KB | unchanged | 584 → 0.3 ms |
| xHE-AAC decoder | 58.4 → 0.7 KB | 171.8 → 234.7 KB | unchanged | 584 → 0.6 ms |
| HE-AAC encoder | 19.8 → 1.3 KB | 61.2 → 78.9 KB | unchanged | — |
| xHE-AAC encoder | 23.2 → 4.7 KB | 133.0 → 156.7 KB | unchanged | — |

Two caveats. On the classic ESP32, which reads flash through a 32 KB cache, decode gets about 12–20% slower (HE-AAC 8.9 → 10.0 ms/frame, xHE-AAC 10.4 → 12.2 ms/frame) while staying in real time. And xHE-AAC needs about 63 KB more flash than the default build, so check a flash-constrained part against the table. On the S3 and C6 the speed is identical, and the encoder's speech heap drops by about 6 KB.

## Start building

1. **Build for ESP-IDF** with the FAAC and FAAD sources and the [installation guide](/docs/install).
2. **Pick build options** from the table in [Trim the build](#trim-the-build) that matches your goal.
3. **Feed frames or PCM.** FAAD consumes AAC frames; FAAC consumes PCM. See the [libfaad API](/docs/libfaad) and [libfaac API](/docs/libfaac).

**ESP8266:** not ESP-IDF. Use the Helix port in [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio).

## Common questions

### Can an ESP32 encode AAC?

Yes: AAC-LC and HE-AAC v1 on every chip with an FPU, xHE-AAC on the S3 and the classic ESP32, and stereo HE-AAC v2 on the S3 and, unbenchmarked, the classic ESP32. See [Choose your board](#choose-your-board).

### Can an ESP32 encode xHE-AAC?

Yes, with `-Dencoder-usac=true`: 1.4–5.8× real time on the classic ESP32 and 1.5–8.6× on the S3, including the 16 kHz speech core. See [xHE-AAC](#xhe-aac).

### Should I enable const tables?

For microcontroller builds, yes: it removes nearly all static RAM (58 KB to under 1 KB for the decoder) and the first open goes from about 0.6 s to milliseconds. The cost is flash (18–63 KB) and, on the classic ESP32 only, about 12–20% slower decode. See [Tables in flash](#tables-in-flash-dconst-tablestrue).

### What is the difference between AAC-LC, HE-AAC v1, and HE-AAC v2?

LC is the baseline; v1 adds SBR for low bitrates; v2 adds PS for low-bitrate stereo.

### Does FAAC encode HE-AAC v2 on ESP32?

Yes, on the ESP32-S3 at about 2× real time for 48 kHz stereo, if you build with `encoder-ps`; the classic ESP32 opens it on current builds, unbenchmarked. See [What each feature costs in RAM](#what-each-feature-costs-in-ram).

### Do I need PSRAM?

Not for AAC-LC, HE-AAC v1 or xHE-AAC, encoding or decoding, on the boards tested — xHE-AAC, the largest, peaked at 93 KB of internal RAM. For 5.1 encode, yes; for HE-AAC v2 encode and decode it depends on the board and on how much internal RAM your app has left. See [When you need PSRAM](#when-you-need-psram).

### Can I use AAC on an ESP8266?

AAC-LC decode with Helix. No HE-AAC (no SBR) and no tested encoder.

### Does FAAD support multichannel on ESP32?

Not measured. The decoder tests covered stereo.

<details>
<summary>Known limits and benchmark notes</summary>

- Memory figures are heap taken by the codec on a minimal firmware. Wi-Fi, Bluetooth and your own tasks draw from the same pool and were not measured.
- Stereo HE-AAC v1 encode on the classic ESP32 was tested with a PCM buffer under 0.1 s, so its speed (at least 2.8× real time) is a lower bound.
- 5.1 was tested as encode only. The 5.1 test input was synthesized from a stereo clip, so it is valid for memory but not for speed. 5.1 decode and an 8-channel decoder build were not measured.
- Speed and bitrate accuracy were measured, not listening quality.

The xHE-AAC speed and stack figures come from on-device runs of `xhe-aac-final-8` (`511670e2`) on ESP-IDF v5.5.5 on 2026-12-30; the const-tables, flash and static-RAM figures from `esp32-next-release` (`8891486e`) on 2026-12-29. Both campaigns used an ESP32-S3 (8 MB PSRAM), an ESP32-C6 and a classic ESP32, all without PSRAM; the classic ESP32 HE-AAC v2 encoder open was verified on the same final-8 build. Speed ranges for AAC-LC and HE-AAC v1 come from the [full ESP32 AAC benchmark notes](https://gist.github.com/nschimme/cfa0a3d225c8c001eb7d998739b7298a), which cover earlier builds, scenarios, and exact numbers.

</details>
