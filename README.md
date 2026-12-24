# History Game: A Historian's Desk

An offline educational browser game about how the modern world was made. The player sits at an old historian's desk, and every object on it opens a short mini-game built around world history from about 1400 to the twentieth century: global trade, empire, industrialization, famine, and Asian responses to Western power.

The whole game is a **single, self-contained HTML file**. It has no dependencies, needs no build step or server, and makes no network requests.

---

## Mini-games

| # | Desk object | Mini-game | What the player does |
|---|-------------|-----------|----------------------|
| 1 | Deck of antique cards | **Memory Match** | Turn over cards to find 10 related pairs (20 cards). |
| 2 | Open dictionary | **Word Match** | Match 10 key terms to their definitions. |
| 3 | Antique hourglass | **Timeline Puzzle** | Put 10 events in chronological order; the years are revealed after sealing the answer. |
| 4 | Magnifying glass | **Fact or Fiction** | Decide whether each of 10 statements is true or false, with an explanation after each one. |
| 5 | Stack of academic books | **Author Match** | Match 10 authors to their works, then read each work's core argument. |
| 6 | Small wooden chest | **Sort It Out** | Sort 30 items in 5 themed sets into two categories each. |
| 7 | Handwritten letter and quill | **Missing Words** | Complete 10 sentences by choosing the missing word from four options. |
| 8 | World map and compass | **Map Explorer** | Find 10 countries or regions on a pixel-art map. |

## Features

- **Original procedural pixel art.** Every sprite, frame, texture, icon and the world map are drawn in code on `<canvas>`. The game contains no image files.
- **Animated desk scene.** Candle flames, tea steam, dust in the window light, hover effects and a sparkle burst on success.
- **Procedural sound effects.** 13 vintage-style sounds are synthesized live with the Web Audio API, with mute and volume controls.
- **Progress and rewards.** Each activity awards up to three stars and a keepsake that is collected in a journal.
- **Source on every answer.** Feedback after each answer cites the reading it comes from and labels the item as a fact, a scholarly interpretation, a memoir or a key term.
- **Sources & Credits page.** A full bibliography, plus a table showing which readings feed which activity.
- **Accessibility.**
  - Every activity can be played with the keyboard (Tab, Enter and the arrow keys).
  - Drag-and-drop actions also have a click alternative.
  - Interactive elements carry ARIA labels, and focus is managed inside dialogs.
  - The game respects the `prefers-reduced-motion` setting.
- **Built-in self-test.** 140 automated checks cover the data, the UI and gameplay, plus an audio level test.

## Technologies

- **HTML5 and CSS3:** custom properties, CSS animations and responsive scaling.
- **JavaScript:** vanilla JavaScript with no frameworks or libraries.
- **Canvas 2D API:** pixel-art rendering at low resolution with nearest-neighbour scaling.
- **Web Audio API:** oscillators, filtered noise, a low-pass filter and a compressor.
- **Web Storage (`localStorage`):** saves progress and sound settings.

## Technical architecture

The file is organized into modules. Each one is a `<script>` block marked with a header comment such as `/* ---- js/core/core.js ---- */`, and all of them share a single global namespace, `window.HG`.

| Module | Responsibility |
|--------|----------------|
| `config` | Title, tagline and storage key |
| `core` | DOM helpers, seeded random number generator, event bus, progress storage, audio engine, screen manager |
| `art/pixel`, `art/icons`, `art/sprites`, `art/worldmap` | Pixel-art primitives, a 5×7 bitmap font, icons, desk objects, 9-slice frames and a rasterized world coastline map |
| `data/questions` | The question data: 100 items in 8 sets, each with its source reference |
| `data/content` | Turns the raw data into per-game items, the bibliography, the fact/interpretation labels and the rewards |
| `ui` | Shared mini-game shell, feedback slips, modals, sound controls and pointer drag-and-drop |
| `scenes` | Low-resolution stage (400×225) scaled to the window, plus the title, desk and journal screens |
| `games/*` | A registry and one module for each of the eight mini-games |
| `test/selftest` | Automated checks, an audio test and screenshot helpers |
| `main` | Boot: loads progress, installs the generated art as CSS variables, routes to the first screen |

Design notes:

- **Art is generated at runtime.** Frames and tiles are drawn once at startup and injected as CSS custom properties, so the file stays small and resolution-independent.
- **Graceful degradation.** If `localStorage` is blocked, progress is kept in memory for the session. If Web Audio is unavailable, the game continues silently.
- **Every item every session.** Each activity uses all of its items in every session and only randomizes their order.

## Offline functionality

The game runs entirely offline:

- It loads no external scripts, stylesheets, fonts, images or audio.
- It contains no analytics, tracking, cookies or network calls.
- The only data it stores is progress and sound settings, saved in the browser's `localStorage` on the player's own device.

## Running the game

1. Download or clone this repository.
2. Open `History_Game.html` in a modern desktop browser, such as a recent version of Chrome, Edge, Firefox or Safari.

That's all: no installation, build step or local server is needed.

Optional URL hashes:

| Hash | Effect |
|------|--------|
| `#desk` | Open directly at the desk |
| `#journal` / `#sources` | Open the journal or the Sources & Credits page |
| `#game=<id>` | Open a mini-game (`memory`, `words`, `timeline`, `fact`, `authors`, `sort`, `missing`, `map`) |
| `#selftest` | Run the automated self-test |
| `#audiotest` | Render every sound offline and report its levels |

## Known limitations

- **Designed for desktop and laptop browsers.** Phones and tablets have not been tested, and some layout checks need a window of roughly 1280×720 or larger.
- **Progress may not persist for local files.** Some browsers block `localStorage` for pages opened from the file system. The game still works, but progress lasts only until the page is closed.
- **Sound needs a first interaction.** Browser autoplay rules mean sound starts only after the first click or key press.
- **Fixed content.** The game has a fixed set of 100 English-language items, so there is no question randomization beyond order, no difficulty levels and no localization.
- **Source references are not independently verified.** They are reproduced as given in the question set.

## Academic references

The questions are short, paraphrased summaries based on the following readings. The game reproduces no excerpts from these works.

- Adas, Michael. *Machines as the Measure of Men: Science, Technology, and Ideologies of Western Dominance.* Ithaca and London: Cornell University Press, 1989.
- Davis, Mike. *Late Victorian Holocausts: El Niño Famines and the Making of the Third World.* London and New York: Verso, 2001.
- Marks, Robert. *The Origins of the Modern World.* 2015.
- Mishra, Pankaj. *From the Ruins of Empire: The Revolt Against the West and the Remaking of Asia.* New York: Picador, 2013 (© 2012).
- Satrapi, Marjane. *The Complete Persepolis.* New York: Pantheon, 2007.
- Tignor, Robert, et al. *Worlds Together, Worlds Apart.* 2011.

The in-game **Sources & Credits** page lists the exact chapters used. Author Match also covers thinkers discussed within these readings, including Smith, Marx, Weber and Bayly.
