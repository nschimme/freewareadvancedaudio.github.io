---
title: "FAAC 3.2: open-source xHE-AAC"
date: 2026-12-29
description: "FAAC 3.2 release: libfaac gains an xHE-AAC (USAC) encoder and FAAD3 decodes it by default — one LGPL library pair, in real time on an ESP32. Low-bitrate quality numbers, ESP32 real-time figures, build flags and patents."
---

# FAAC 3.2: open-source xHE-AAC

**Open-source xHE-AAC in both directions under one LGPL license — useful stereo from 12 kbps, in real time on a $4 microcontroller.**

Need good audio at 12–64 kbps — speech, podcasts, weak links — and open-source code to play it back? The only open-source xHE-AAC pair until now lived inside Android's tree (external/aac), not as a drop-in library, and [exhale](https://gitlab.com/ecodis/exhale) encodes without decoding. FAAC 3.2 ships both halves as one LGPL library pair: libfaac encodes xHE-AAC, libfaad3 decodes it.

## What you get

| Capability | How | Notes |
| :--- | :--- | :--- |
| Encode xHE-AAC (USAC) | build with `-Dencoder-usac=true` | opt-in, so the default build stays small; commands below |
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

Mono speech 16–32 kbps: xHE-AAC leads AAC-LC by 0.13–0.34 MOS, and it beats every other encoder's best profile at each stereo rung (3.94 vs 3.60 at 24 kbps). Encode costs about 2–3× LC's time but stays far above real time on the test host (100–290×).

## Why this pair

| Option | Gap |
| :--- | :--- |
| exhale | encoder-only; pairing it with FAAD3 means two codebases and two projects |
| FFmpeg | decodes USAC only in some builds and drops frames when it does; native encoder is LC-only |
| FDK-AAC and Apple | USAC lives in the AOSP fork, not the upstream FDK-AAC tree, and FDK's license grants no patent rights; Apple is closed-source |
| Android's external/aac | has both halves (the `xhe-aac/` encoder and libAACdec's USAC decoder), but no CLI, builds only inside the AOSP tree, and ships under a Fraunhofer license — not a drop-in pair |

## Patents

xHE-AAC is not patent-free. Via Licensing Alliance's [AAC program](https://www.via-la.com/licensing-programs/aac/) covers xHE-AAC at no extra cost to licensees, and those patents have not expired: the latest observed USAC and uniDRC families run to 2034. Products that encode or decode xHE-AAC need a license until then; AAC-LC and HE-AAC v1 patents remain expired. See [patent status](/docs/comparison#patent-status-by-aac-profile).

## Also new since 3.1.2

- **MPEG-D DRC for xHE-AAC, both ends.** FAAC writes uniDRC gains on request; FAAD3 applies them by default, and the stats build reports DRC activity per stream.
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

One LGPL pair that round-trips its own streams and runs on a microcontroller. For where each profile wins, see the [codec comparison](/docs/comparison); for microcontroller budgets, [AAC on ESP32](/docs/esp32-aac).