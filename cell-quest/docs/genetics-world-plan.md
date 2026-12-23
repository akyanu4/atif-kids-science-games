# World 2 implementation plan

## How World 2 fits into Cell Quest

Cell Quest is one HTML file with vanilla JavaScript and Three.js r149. World 2 reuses the existing systems instead of adding a second engine:

| Existing system | How World 2 uses it |
| --- | --- |
| Rover, driving physics, joystick, camera follow, minimap | Same controls; `gUpdate` drives the rover on the campus scene |
| Facility framework (`FAC`, `enterFacility`) | Every lab is a `FAC` config with its own 3D scene, Discovery and Play modes, steps, inputs and outputs |
| Mission box, `nextStep`, toasts, prompt, guide arrow | World 2 levels are lists of steps with `ok()` and `target()` |
| `quiz`, `chain`, `card`, badges, XP, localStorage save | Shared; World 2 progress lives in `save.g` |

New framework features (small and backwards compatible):

- `step.ui(W, batch, go)`: an interactive task shown in Play mode before the step animation. Discovery mode plays the solved version.
- `step.pick(W, object)`: click or tap objects in the 3D lab.
- `cfg.noEnergy`: hides the rover energy meter in labs that don't use it.
- Questions can carry a card label (`k`, such as "Prediction question") and are logged per question in `save.g.log`.

## Phases

| Phase | Content | Levels | Status |
| --- | --- | --- | --- |
| 10 | Mendel’s Garden (added Dec 2026 to match the textbook, which opens with Mendel): true-breeding peas, crossbreeding, F1 hybrids, F2 3 : 1, later scientists. Inserted as Level 1; older levels moved up one and saved progress is shifted once (`save.g.v13`) | 1 | ✅ Done |
| 1 | Campus, DNA lab, Chromosome Discovery Center, gene scanner | 2–4 | ✅ Done |
| 2 | Family Genetics Laboratory: alleles from two parents, offspring, 3-generation family tree | 5 | ✅ Done |
| 3 | Punnett Square Experiment Room: drag-and-drop alleles, ratios, chance | 6 | ✅ Done |
| 4 | Mutation Research Center: change a gene, protein machine, neutral, beneficial and harmful outcomes | 7 | ✅ Done |
| 5 | Animal Life Cycle Park: four life cycles, nesting mission | 8 | ✅ Done |
| 6 | Plant Reproduction Garden: flower parts, fly a bee, seeds, dispersal, grow a plant | 9 | ✅ Done |
| 7 | Genetic Variation Research Center: sexual vs asexual simulator | 10 | ✅ Done |
| 8 | Variation ecosystem and Growth Experiment Laboratory | 11–12 | ✅ Done |
| 9 | Ultimate challenge, teacher dashboard (levels, scores, mastery, wrong answers, progress report) | 13 | ✅ Done |

Each phase: build one complete lab, play it start to finish in a browser on desktop and phone sizes, check the science, then raise `G_BUILT` so the next level opens.

## Testing done for Phases 7–9

- Played Levels 9, 10 and 11 start to finish in headless Chromium in Play mode, including wrong answers on purpose. Played Level 12 (golden helixes, monument, 8-question final, thinking questions, Genetics Champion badge). Opened the teacher dashboard with sample data. No console errors.

## Testing done for Phases 5–6

- Played Levels 7 and 8 start to finish in headless Chromium in Play mode, including wrong answers on purpose to check hints. No console errors.

## Testing done for Phases 2–4

- Played Levels 4, 5 and 6 start to finish in headless Chromium in Play mode (every interactive step, lab questions, prediction and explanation questions, stars, module badges, unlocks). No console errors.

## Testing done for Mendel’s Garden

- Played Level 1 start to finish in headless Chromium, plus Levels 2–4 and the final challenge (now Level 13) after the renumbering. Loaded an old 12-level save and checked stars, unlocked level and the current mission moved up one.

## Testing done for Phase 1

- Played Levels 1, 2 and 3 start to finish in headless Chromium (collect items, enter lab, Play mode, every interactive step, lab questions, prediction and explanation questions, stars, badges, unlock).
- Checked portrait and landscape phone sizes and the World 2 map screen.
- Checked that the original 8 cell levels and the mitochondria power plant still start and show the rover energy meter.
- No console errors.


## Teacher dashboard

World 2 screen → **Teacher dashboard**: levels complete, stars, percent right first time per level, mastery per module (Mastered ≥ 80%, Developing ≥ 50%, Needs practice), most difficult questions, every wrong answer chosen, and a printable or copyable progress report. Data comes from `save.g.log` in the browser’s localStorage, so it shows one student on one device.
