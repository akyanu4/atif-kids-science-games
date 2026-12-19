# Kids Science Games

Educational science games for middle school, playable in any web browser.

| Game | Path | About |
| --- | --- | --- |
| Cell Quest: The Microscopic Adventure | `cell-quest/` | Grade 6 3D cell-biology adventure: drive a micro-rover through an animal cell and run organelle facilities such as the mitochondria power plant. World 2, **The Genetics & Life Adventure**, adds all 8 modules (12 levels) on DNA, chromosomes, genes, heredity and reproduction. World 3, **The Body Systems Expedition** (MS-LS1-3), adds 6 levels on cells, tissues, organs, the heart, lungs, digestion and how body systems work together. World 4, **The Sunlight & Food Web World** (MS-LS1-6, MS-LS2-1 to 2-4), adds photosynthesis, energy flow, food webs, the carbon cycle and populations. World 5, **The Evolution & Fossil Expedition** (MS-LS4-1 to 4-6), adds the fossil record, similar anatomy and embryos, natural selection, selective breeding and whale evolution. See `cell-quest/docs/`. |
| Sky Lab: The Weather & Climate Adventure | `weather-climate/` | 3D Earth science game (NGSS MS-ESS2-4, MS-ESS2-5, MS-ESS2-6): 6 levels on evaporation, clouds and rain shadows, the water cycle, air masses and fronts, uneven heating and global winds, and ocean currents and climate. Teacher notes in `weather-climate/docs/`. |

## Adding a game

1. Put the game in its own folder with an `index.html`, for example `fraction-fair/index.html`. Use relative links so it works on any host.
2. Open the root `index.html`, find the `GAMES` list near the bottom, and add one entry (copy an existing one). The comment above the list explains each field.
3. Set `status: "live"` when it is playable, or `"soon"` to show a greyed-out "Coming soon" card. A new `subject` gets its own filter button automatically.
4. Add a row to the table above.

## How it works

Every game is a static page (plain HTML and JavaScript). Cell Quest loads Three.js r149 from jsDelivr and saves progress in the browser's localStorage, so no server, build step, or database is needed.

## Hosting on Vercel

1. Open https://vercel.com/new and import this repository.
2. Keep the framework preset as **Other**, with no build command and no output directory.
3. Click **Deploy**.

The home page is the games platform, Cell Quest is at `/cell-quest/`, Isle of Why is at `/science-adventure/` and Sky Lab is at `/weather-climate/`. Every push to `main` redeploys the site.
