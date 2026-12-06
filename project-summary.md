# Project Summary

This summary describes the developer-supplied project records and local demonstrations. Publication status and acceptance results are not independently verified by a third party.

## Pingfen Qiuse · Literature Study Toolkit

Pingfen Qiuse is one proprietary study product for Chinese literature graduate entrance exams. It runs as a Xiaohongshu Mini Tool and a native WeChat Mini Program. A common content source feeds separate builds. Both clients use FSRS-based scheduling and offer self-rating, cloze exercises, and written recall.

### Xiaohongshu Mini Tool

- HTML, CSS, and JavaScript run in the host web container. A Python build produces separate free and full-library ZIPs. The platform bridge handles storage and navigation.
- The free edition combines a daily review allowance, a searchable concept library, practice entry points, and sample chapters. The full-library edition adds the complete chapter catalog and paragraph annotations with return-to-passage navigation.
- When on-demand files stopped opening in the creator preview, the build declared the necessary scripts up front and kept data-object construction lazy. Another fix moved annotation navigation to the saved paragraph within the reader's scroll container.
- An earlier public release was confirmed by the developer. The full-library 2.0.9 build was tested in creator preview. Full-library 2.0.10 and free 2.0.11 are later local candidates. The video uses the 2.0.11 free build, a simulated host bridge, and a clean study state.

### WeChat Mini Program

- JavaScript, WXML, WXSS, and JSON power the native client. The main package serves tab navigation and search indexes, while question and reading subpackages load detail views. Study state is saved locally. WeChat Cloud Development serves member chapters through entitlement checks.
- The workspace includes timed practice, an essay editor with draft recovery and rubric-guided self-assessment, an attempt archive, daily articles, and a literary timeline.
- Version 0.9.1205 has a development-upload record. The developer confirmed its release. The screenshots come from local DevTools that were used in the corresponding development round.

## Origami Bookhouse · Qiufen Paper Realms

**Work in Progress. A future open-source release is planned.**

An offline-capable browser prototype where five literary realms unfold as pages of a pop-up book. Version 5.5 is playable locally.

| Layer | Implementation |
| --- | --- |
| Client and build | JavaScript modules, Vite, Three.js, and WebGL. Anime.js supports motion in the reading and workshop panels. |
| Geometry and rendering | Procedural book, bridge, and paper-creature geometry. Illustrated cutouts use texture atlases and instancing. Shaders handle paper folds, water, wakes, and environmental light. |
| Simulation and input | Camera presets, pointer targeting, keyboard travel, and touch gestures. Movement uses ground and deck sampling. Residents follow local spacing and yielding rules. |
| Reading and local service | A Node.js HTTP service handles literary search and saves progress to disk. The interface includes reading workshops, short routes across the terrain, and bookplate export. |
| Sound and capture | Web Audio and a vendored Tone.js module support the soundscape. Canvas and MediaRecorder support scene capture. |

The 5.5 verification archive records a 12-part acceptance run that passed in the documented desktop environment. Later builds underwent focused checks for walking, controls, and crowd spacing. An isolated browser run for this portfolio reproduced the opening, movement, camera changes, and the day-to-night switch.

Remaining work includes physical mobile testing, investigation of a long frame interval observed during a page turn, repeatable contributor setup, and an asset-level redistribution review. The planned public demo starts with one scene, sample data, and documented build steps.

