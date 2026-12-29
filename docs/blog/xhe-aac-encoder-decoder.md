---
title: "FAAC 3.2: open-source xHE-AAC"
date: 2026-12-29
description: "FAAC 3.2 release: libfaac gains an xHE-AAC (USAC) encoder and FAAD3 decodes it by default — the only open-source pair that does both. Low-bitrate quality numbers, ESP32 real-time figures, build flags and patents."
---

# FAAC 3.2: open-source xHE-AAC

**The first open-source encoder and decoder for xHE-AAC — useful stereo from 12 kbps, in real time on a $4 microcontroller.**

| 12 kbps | 3.94 MOS | 2.0–9.6× | LGPL v2.1+ |
| :---: | :---: | :---: | :---: |
| useful stereo | stereo 24 kbps, beats HE-AAC v2 | decode real time, no PSRAM | one library pair, one license |

Need good audio at 12–64 kbps — speech, podcasts, weak links — and the ability to play it back from open-source code? Until now that was half-served: [exhale](https://gitlab.com/ecodis/exhale) encodes xHE-AAC but does not decode; FFmpeg, FDK-AAC and Apple decode but do not encode (FFmpeg's native decoder drops frames that the others play). FAAC 3.2 closes both halves in one library pair: libfaac encodes, libfaad3 decodes.

## What you get

| Capability | How | Notes |
| :--- | :--- | :--- |
| Encode xHE-AAC (USAC) | `meson setup -Dencoder-usac=true`, then `faac --object-type xhe-aac` | opt-in, so the default build stays small |
| Decode xHE-AAC | FAAD3 default build (`decoder-usac` on) | no flag needed |
| Round-trip your own streams | FAAC encodes, FAAD3 decodes | one pair, one license (LGPL v2.1+) |
| Run in real time without PSRAM | ESP32-S3 and classic ESP32 | decode 2.0–9.6× real time, encode 1.5–8.6× ([details](/docs/esp32-aac#xhe-aac)) |
| Use the speech core and DRC | speech mode; `-Dencoder-unidrc=true` to write DRC, `decoder-unidrc` on to apply | 16 kHz mono speech is first-class |

## Better audio where it matters: 12–64 kbps

Matched-bitrate benchmark, objective scores ([method](/docs/aac-benchmark)):

| Stereo bitrate | xHE-AAC | What ships at that rate | Its score |
| :--- | :---: | :--- | :---: |
| 24 kbps | **3.94** | AAC-LC | 3.27 |
| 64 kbps | **4.67** | HE-AAC v1 | 4.57 |
| 128 kbps | converges | AAC-LC | 4.87 |

xHE-AAC's win is 12–64 kbps; at 128 kbps and up there is nothing left to give. Mono speech 16–32 kbps: xHE-AAC leads AAC-LC by 0.13–0.34 MOS, and it beats every other encoder's best profile at each stereo rung (3.94 vs 3.60 at 24 kbps). Encode costs about 2–3× LC's time but stays far above real time on the test host (100–290×).

## Why this pair

| Option | Gap |
| :--- | :--- |
| exhale | encoder-only; pairing it with FAAD3 means two codebases and two projects |
| FFmpeg | decodes USAC only in some builds and drops frames when it does; native encoder is LC-only |
| FDK-AAC and Apple | decode-only; FDK-AAC's custom license grants no patent rights |

## Patents

xHE-AAC is not patent-free. Via Licensing Alliance's [AAC program](https://www.via-la.com/licensing-programs/aac/) covers xHE-AAC at no extra cost to licensees, and those patents have not expired: the latest observed USAC and uniDRC families run to 2034. Products that encode or decode xHE-AAC need a license until then; AAC-LC and HE-AAC v1 patents remain expired. See [patent status](/docs/comparison#patent-status-by-aac-profile).

## Also new since 3.1.2

- **MPEG-D DRC for xHE-AAC, both ends.** FAAC applies uniDRC when built with `-Dencoder-unidrc=true` (off by default); FAAD3 reads and applies DRC by default (`decoder-unidrc`), and the stats build reports xHE-AAC and DRC activity per stream.
- **A speech mode for the xHE core**, so the 16 kHz speech core is a first-class choice rather than a side effect of the bitrate.
- **5.1.2 in both directions.** FAAC encodes 5.1.2 with two top front speakers to MP4; FAAD3 decodes it, where it refused such files. Low-channel builds now play 5.1 and 7.1 mixed down (`--downmix`, new `decoder-downmix` option) instead of refusing.
- **Less memory, less time.** The stereo encoder at 48 kHz takes 66 instead of 90 KiB for AAC-LC and 80 instead of 141 for HE-AAC (82 with v2 instead of 183); HE-AAC v2 encodes about 30% faster on an ESP32-S3; lookup tables give back 9 KB (FAAD) and 2 KB (FAAC) of static RAM, and `-Dconst-tables=true` trades flash for RAM on microcontrollers.
- **HE-AAC sounds closer to the standard.** SBR envelopes start at the attack, high-band gains are smoothed per time slot as the spec asks, and lost or damaged frames are concealed instead of bursting the treble — the case radio reception produces.
- **libfaam fixes:** tags of a file that was cut short can be edited, and chapter edits now build the same way for size and speed.
- **Build robustness:** every source compiles in every build configuration — mono whole-tree builds guard the PS and stereo hooks — and long blocks with short transition slopes are windowed in one pass.

## Try it

```
meson setup build -Dencoder-usac=true
faac --object-type xhe-aac -b 24 input.wav -o output.m4a
faad -o output.wav output.m4a        # FAAD3, default build
```

The encoder flag is opt-in on purpose: a default build stays small. The decoder needs no flag. xHE-AAC is the last AAC profile open source could not close — close it with us. For where each profile wins, see the [codec comparison](/docs/comparison); for microcontroller budgets, [AAC on ESP32](/docs/esp32-aac).