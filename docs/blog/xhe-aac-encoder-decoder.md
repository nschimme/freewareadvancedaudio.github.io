---
title: "FAAC 3.2: open-source xHE-AAC"
date: 2026-12-29
description: "FAAC 3.2 release: libfaac gains an xHE-AAC (USAC) encoder and FAAD3 decodes it by default — the only open-source pair that does both. Low-bitrate quality numbers, ESP32 real-time figures, build flags and patents."
---

# FAAC 3.2: open-source xHE-AAC

xHE-AAC (the USAC object type) is the AAC family's low-bitrate profile: one core for speech and music, mandatory dynamic range control, useful stereo from 12 kbps. Until now open source could only do half of it. [exhale](https://gitlab.com/ecodis/exhale) encodes but does not decode; FFmpeg, FDK-AAC and Apple decode but do not encode (FFmpeg's native decoder drops frames that the others play). FAAC 3.2 ships both halves from one library pair: libfaac encodes xHE-AAC when built with `-Dencoder-usac=true` (`faac --object-type xhe-aac`), and libfaad3 decodes it in every default build (`decoder-usac` is on).

## How it scores

In our benchmark at matched bitrates (10% of the corpus, objective scores, [method](/docs/aac-benchmark)):

- **Against FAAC's own ladder:** xHE-AAC scores 0.2–0.4 MOS above HE-AAC v2 at 24–64 kbps stereo (3.94 vs 3.62 at 24 kbps, 4.67 vs 4.23 at 64 kbps) and 0.13–0.34 above LC at 16–32 kbps mono speech. Above 128 kbps the profiles level out, as they should.
- **Against FDK-AAC's best profile:** xHE-AAC leads at every stereo rung, 3.94 vs 3.60 at 24 kbps up to 4.67 vs 4.56 at 64 kbps. FDK-AAC has no USAC encoder to put next to it.
- **Speed:** xHE-AAC encode costs about 2–3× LC's encode time but stays far above real time (100–290× on the test host), and it runs in real time on an ESP32 without PSRAM: [decode 2.0–2.4× real time stereo at 48 kHz on the ESP32-S3, 8–9.6× mono speech at 16 kHz; encode from internal RAM at 68–93 KB heap](/docs/esp32-aac#xhe-aac).

## Why this pair and not the others

- **exhale** encodes xHE-AAC well but is encoder-only; pairing it with FAAD3 means two codebases and two projects.
- **FFmpeg** decodes USAC only in some builds and drops frames when it does; its native encoder is LC-only.
- **FDK-AAC and Apple** decode xHE-AAC but do not encode it (FDK-AAC also ships under a custom license that grants no patent rights; FAAC and FAAD3 are LGPL v2.1+).

One pair, one license, encoder and decoder that round-trip each other's streams — and the same pair runs on a microcontroller.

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

The encoder flag is opt-in on purpose: a default build stays small. The decoder needs no flag. For where each profile wins, see the [codec comparison](/docs/comparison); for microcontroller budgets, [AAC on ESP32](/docs/esp32-aac).