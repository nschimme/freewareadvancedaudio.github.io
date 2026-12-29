---
title: "FAAC 3.2: open-source xHE-AAC"
date: 2026-12-29
description: "FAAC 3.2 ships an xHE-AAC encoder; FAAD3 decodes it. One LGPL pair, real time on an ESP32 — the numbers, the flags, the patents."
---

# FAAC 3.2: open-source xHE-AAC

**Muddy audio on weak links? xHE-AAC keeps speech and music intelligible at 12–64 kbps where AAC-LC collapses. FAAC 3.2 ships the open-source encoder+decoder pair for it — in real time on a $4 microcontroller.**

Need good audio at 12–64 kbps — speech, podcasts, weak links — from open-source code? The only xHE-AAC pair in open source until now lived inside Android's tree, and [exhale](https://gitlab.com/ecodis/exhale) encodes without decoding. FAAC 3.2 closes it as a drop-in pair: libfaac encodes, libfaad3 decodes.

## Better audio where it matters: 12–64 kbps

Matched-bitrate benchmark, objective scores ([method](/docs/aac-benchmark)):

| Stereo bitrate | xHE-AAC | What ships at that rate | Its score |
| :--- | :---: | :--- | :---: |
| 24 kbps | **3.94** | AAC-LC | 3.27 |
| 64 kbps | **4.67** | HE-AAC v1 | 4.57 |
| 128 kbps | converges | AAC-LC | 4.87 |

Mono speech at 16–32 kbps leads AAC-LC by 0.13–0.34 MOS, and xHE-AAC beats every other encoder's best profile at each stereo rung. Encode costs 2–3× LC's time and stays far above real time on the test host (100–290×).

## What you get

| Capability | How |
| :--- | :--- |
| Encode xHE-AAC (USAC) | build with `-Dencoder-usac=true`; opt-in keeps the default build small |
| Decode xHE-AAC | FAAD3 default build; no flag |
| Round-trip your own streams | one pair, one license (LGPL v2.1+) |
| Real time without PSRAM | decode 2.0–9.6×, encode 1.5–8.6× on ESP32-S3 and classic ESP32 ([details](/docs/esp32-aac#xhe-aac)) |
| Speech core and DRC | speech mode; `-Dencoder-unidrc=true` writes DRC, `decoder-unidrc` applies it |

## Why this pair

| Option | Gap |
| :--- | :--- |
| exhale | encoder-only; pairing means two codebases and two projects |
| FFmpeg | decodes USAC only in some builds and drops frames when it does; native encoder is LC-only |
| FDK-AAC and Apple | USAC lives in the AOSP fork, not the upstream FDK-AAC tree, and FDK's license grants no patent rights; Apple is closed-source |
| Android's external/aac | has both halves, but no CLI, builds only inside the AOSP tree, and ships under a Fraunhofer license — not a drop-in pair |

## Patents

Not patent-free: the [Via LA AAC program](https://www.via-la.com/licensing-programs/aac/) covers xHE-AAC, and the latest observed USAC and uniDRC families run to 2034 — products need a license until then. AAC-LC and HE-AAC v1 remain expired ([status](/docs/comparison#patent-status-by-aac-profile)).

## Also new since 3.1.2

- **MPEG-D DRC for xHE-AAC, both ends**, with per-stream DRC reporting in the stats build.
- **5.1.2 in both directions**, and low-channel builds play 5.1/7.1 mixed down (`--downmix`) instead of refusing.
- **Less memory, less time**: stereo encoder state 66 KiB for LC (was 90), 80 for HE-AAC (was 141); HE-AAC v2 ~30% faster on an ESP32-S3; `-Dconst-tables=true` trades flash for RAM.
- **HE-AAC closer to the standard**: attack-starting SBR envelopes, spec-asked high-band smoothing, concealed lost frames instead of treble bursts.
- **libfaam fixes** for cut-short tags and chapter edits; **every source compiles in every build configuration**.

## Try it

```
meson setup build -Dencoder-usac=true
faac --object-type xhe-aac -b 24 input.wav -o output.m4a
faad -o output.wav output.m4a        # FAAD3, default build
```

One LGPL pair that round-trips its own streams and runs on a microcontroller. For where each profile wins, see the [codec comparison](/docs/comparison); for microcontroller budgets, [AAC on ESP32](/docs/esp32-aac).