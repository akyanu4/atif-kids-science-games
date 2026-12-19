# World 3: The Body Systems Expedition

**Standard:** California NGSS MS-LS1-3 (grades 6 to 8): use evidence to argue that the body is a system of interacting subsystems made of groups of cells.

World 3 runs on the same engine as World 2 (campus, labs, Discovery and Play modes, questions, stars, badges, teacher dashboard). Its progress is saved separately in `save.w3`.

## Levels

| Level | Lab | What the player does | Big idea |
| --- | --- | --- | --- |
| 1 From Cells to Systems | Body Building Center | Collect cell samples. Pick a system (circulatory, respiratory or digestive) and build it cell → tissue → organ → organ system → organism, choosing the right part at each level. | Levels of organization |
| 2 The Heart Pump | Heart Pump Lab | Collect red blood cells. Guide a blood cell through all four chambers, the lungs and the body (click the 3D model or the buttons). Pump the heart. Name an artery and a vein. | Circulatory system; double loop |
| 3 Breathe In, Breathe Out | Breathing Lab | Collect oxygen bubbles. Contract and relax the diaphragm for 3 breaths. Decide which way oxygen and carbon dioxide move in the air sacs. Test one big sac against 8 small ones and explain the result. | Respiratory system; gas exchange; surface area |
| 4 Digestion Station | Digestion Station | Collect food. Chew, swallow and churn. Sort nutrients (absorbed) from fiber (moves on). Send glucose and oxygen to a muscle cell's mitochondria. | Digestive system links to circulatory and respiratory |
| 5 Systems Working Together | Body Teamwork Arena | Predict, then measure heart rate and breathing rate at rest, walking and running. Order the chain of events (muscles → need oxygen → nervous system → heart and lungs). Cool down. | Interacting subsystems; evidence |
| 6 The Body Systems Challenge | Giant heart | Collect 5 golden hearts, then 8 mixed questions. | Review |

Each lab level ends with the lab's 3 questions, then a prediction question and an explanation question, like World 2.

## Science notes

- Blood is always red; darker when low in oxygen. Diagrams that use blue are explained as a code.
- Heart and breathing rates are typical teenage values and labeled as such.
- Fatty acids are described as passing through the intestine wall into the body, not "into the blood", since most go into the lymph first.
- Models are not to scale (a sign on the campus says so).

## Code map

In `cell-quest/index.html`, section "WORLD 3": `W3` (world settings, hub theme, centerpiece), `W3LABS`, `W3GLV`, `W3MODS`, `FAC.bbuild`, `FAC.heart`, `FAC.lungs`, `FAC.digest`, `FAC.team`, then the levels (`GDEF`), questions (`b_*` keys) and badges.

The shared multi-world engine: `WORLDS`, `useWorld(w)`, `SG()` (the current world's save), `buildHub(w)`, `worldLabs()`, `finalLevel()` and `worldButton()`.
