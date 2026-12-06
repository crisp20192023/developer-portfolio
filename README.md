# Developer Portfolio

**crisp20192023 · Independent Developer**

I build software for Chinese literature study and interactive reading, combining practical learning workflows with real-time 3D environments.

[简体中文](README.zh-CN.md) · [Technical notes](project-summary.md) · [GitHub](https://github.com/crisp20192023) · [X](https://x.com/s9crisp)

## 01 — Origami Bookhouse · Qiufen Paper Realms

**秋分纸境 | Playable browser prototype · In development · Open-source demo planned**

![Night scene with a flying paper crane, lanterns and illuminated pavilions, captured from the running prototype](assets/origami-bookhouse/screenshots/lantern-flight.jpg)

What if a book were a place you could actually walk through? Origami Bookhouse turns five literary realms into the pages of a navigable 3D pop-up book. Its illustrated paper landscapes, bridges, water and characters connect literary reading with exploration.

![Opening and unfolding the book into an explorable scene, a six-second excerpt from the local runtime recording](assets/origami-bookhouse/demos/book-opening-preview.gif)

*Actual local runtime capture, not a concept render.* [Full 18-second walkthrough (MP4)](assets/origami-bookhouse/demos/origami-bookhouse-walkthrough.mp4)

| Real-time page turn | Spring riverside realm |
| --- | --- |
| ![Paper page unfolding above the book](assets/origami-bookhouse/screenshots/page-turn.jpg) | ![Spring landscape with a bridge, residents and water](assets/origami-bookhouse/screenshots/spring-riverside.jpg) |

### What I have built

- **Real-time rendering:** procedural book, bridge and paper-creature geometry; texture atlases, instanced illustrated cutouts, and custom shaders for paper, water and lighting.
- **Exploration:** keyboard, pointer and touch input; camera presets; bridge and ground sampling; local crowd-spacing and yielding behavior; paper-crane flight, day/night lighting and scene capture.
- **Reading:** literary search, reading workshops, short routes across the terrain and local progress storage.

**Stack:** JavaScript · Vite · Three.js · WebGL · Anime.js · Node.js · Web Audio

**Current status:** Version 5.5 runs locally. A documented 5.5 build passed a 12-part desktop acceptance run, with subsequent focused checks for movement, controls and crowd spacing. Physical mobile testing and repeatable clean-environment setup remain outstanding.

**Next milestone:** Release a small standalone open-source demo with one realm, sample literary data cleared for redistribution and reproducible setup instructions. Code and asset licensing will be reviewed before release. The full project is not yet open source.

## 02 — Pingfen Qiuse · Literature Study Toolkit

**平分秋色 | Proprietary product · Xiaohongshu Mini Tool & WeChat Mini Program**

One product, two platform-specific implementations for Chinese literature graduate entrance exam preparation. Pingfen Qiuse brings spaced review, a searchable study library, writing practice and literary reading into one study workflow.

| Xiaohongshu — concept library | WeChat — essay practice | WeChat — literary timeline |
| :---: | :---: | :---: |
| <img src="assets/xhs-toolkit/screenshots/xiaohongshu-library.png" width="220" alt="Concept search and study filters"> | <img src="assets/xhs-toolkit/screenshots/wechat-essay.png" width="220" alt="Essay practice and draft editor"> | <img src="assets/xhs-toolkit/screenshots/wechat-timeline.png" width="220" alt="Comparative literary timeline"> |

[View the 7-second Xiaohongshu walkthrough (MP4)](assets/xhs-toolkit/demos/xiaohongshu-walkthrough.mp4)

### Two implementations, one learning workflow

| Xiaohongshu Mini Tool | WeChat Mini Program |
| --- | --- |
| HTML, CSS and JavaScript in a host web container; Python packaging for free and full-library editions. | Native JavaScript, WXML, WXSS and JSON; subpackages for question and reading details; WeChat Cloud Development. |
| Daily review, concept search, sample chapters, and full-library reading and annotation. | Timed practice, essay drafts, rubric-guided self-assessment, attempt archives and literary timelines. |

Both clients share a content source and use FSRS-based scheduling. They support self-rating, cloze practice and written recall.

### Engineering challenges

- **Host compatibility:** when on-demand scripts failed in Xiaohongshu creator preview, I declared the required scripts up front while keeping data-object construction lazy.
- **Reading continuity:** saved paragraph annotations can reopen the corresponding passage; the WeChat essay workflow supports draft recovery and archived attempts.

**Evidence & status:** Earlier Xiaohongshu publication and WeChat version 0.9.1205 release are developer-reported. The Xiaohongshu video shows local candidate 2.0.11 using a simulated host bridge; the WeChat screenshots are from local DevTools. These are demonstrations of the implementations, not independent verification of live-store availability. The commercial source code remains private.

## What I want to build next with Grok

- **Reliable study workflows:** turn interrupted saves, date rollover and platform-specific navigation into reproducible regression tests using synthetic fixtures.
- **Better 3D performance:** inspect frame-timing traces and test camera, collision and bridge-footing behavior, particularly on physical mobile devices.
- **A reproducible public demo:** use Grok Build to help prepare a clean, documented Three.js sample that another developer can run from a fresh checkout.

I plan to evaluate improvements through replayable tests, saved performance traces and reproducible builds rather than claims about user counts or adoption.

## Contact

GitHub: [crisp20192023](https://github.com/crisp20192023) · X: [@s9crisp](https://x.com/s9crisp)

*This repository is a portfolio, not a source-code release. The media shows the projects' current development state. Individual code, art, fonts, audio and literary datasets are not offered for redistribution here.*
