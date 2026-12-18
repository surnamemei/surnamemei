# Jinghang Mei

Electrical engineering student at the University of Sydney. I work on signal processing, measurement and reliable AI. I like building tools that let you check a result for yourself.

[![Listen to GW150914. Whitened data from LIGO Hanford overlaid with the fitted waveform.](./gw150914.svg)](https://surnamemei.github.io/black-holes-computed/hear/)

**[Hear two black holes collide](https://surnamemei.github.io/black-holes-computed/hear/)** · [Build a virtual telescope](https://surnamemei.github.io/black-holes-computed/photograph/) · [Inspect the calculations](https://github.com/surnamemei/black-holes-computed)

## [Reliability at the Limits](https://surnamemei.github.io/groundinglab/series/)

[Watch three ten-second replays](https://surnamemei.github.io/groundinglab/series/) or try a case below.

| Lab | Try it |
| :--- | :--- |
| [Signal Detective](https://surnamemei.github.io/signal-detective/?lang=en#ch1) | **When should you trust a signal?** Three frequencies stay fixed while a two-tone fit jumps between branches. [Change the error budget](https://surnamemei.github.io/signal-detective/?lang=en#ch2). |
| [GroundingLab](https://surnamemei.github.io/groundinglab/?lang=en#reg1/qwen/all/1/0) | **When should you trust an AI answer?** Inspect 25 regressions, then [swap two records](https://surnamemei.github.io/groundinglab/?lang=en#b1/B4/alt/1) and see which value the model borrows. |
| [WebDAQ](https://surnamemei.github.io/webdaq/?lang=en#serial) | **Can a clean waveform hide lost frames?** Start the simulated stream and diagnose a snapshot, or [inspect a BIN capture](https://surnamemei.github.io/webdaq/?lang=en#bin) for sequence gaps and CRC failures. |

## Tools you can run

| Project | Try it |
| :--- | :--- |
| [Grounding Proxy](https://github.com/surnamemei/grounding-proxy) | An assistant says it set a reminder. Check its reply against the tool log with [35 offline examples](https://github.com/surnamemei/grounding-proxy/blob/main/cases/minimal.jsonl). |
| [OpenECE Lab](https://github.com/surnamemei/open-ece-lab) | Turn a synthetic RC filter sweep into a pass/fail report. [Run the example](https://github.com/surnamemei/open-ece-lab#3-minute-quick-start) without lab equipment. |
| [FPGA Signal Platform](https://github.com/surnamemei/fpga-signal-platform) | Compare a streaming SystemVerilog FIR filter against its Python reference, sample by sample in simulation. |

## Research questions

- [When should a small language model abstain?](https://github.com/surnamemei/quote-or-quiet) I study answers backed by verifiable quotations and measure what gets lost when the model stays quiet.
- [What makes compressed speech harder to recognise?](https://github.com/surnamemei/opus-asr-bandwidth-decomposition) I separate the effect of reduced bandwidth from the remaining recognition errors at 8 kbit/s.

## Help test an assumption

Have a CSV export that confuses a lab tool? [Share a synthetic example with OpenECE](https://github.com/surnamemei/open-ece-lab/issues/new). A header, a few made-up rows and the expected units are enough.
