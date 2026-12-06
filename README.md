# The Bold Fantastic

**Final project, CRCP 6330 Creative Coding for the Web, SMU Meadows, Fall 2026**
Steve Elias Oregel

**Live site:** https://the-bold-fantastic.web.app
**Source for the final:** [`final/`](final/)

![The Bold Fantastic: a figure in a red gown at the center of gold orbits](final/img/bold-fantastic.jpg)

## What it is

An interactive p5.js magazine cover, and the semester of work behind it, published as one site.

- **The piece.** One figure in a red gown stands at the center of an orrery. Five planets orbit her, one for each spec brand I have art directed, each made of that brand's material. A flock swarms the gown and forms a crescent on the trailing edge of every sweep. A gold line that never lifts embroiders the floor wherever the pointer goes.
- **The hub.** Under the piece, the page walks through everything I built in this course, in order, with what each project taught the next one. Three of the pieces run live inside the site.

| Input | What it does |
| --- | --- |
| Move | Steer the always-down gold stylus |
| Click | Sonic burst, comets off the belt |
| 1 to 5 | Spotlight a brand world |
| Up / Down | Kaleidoscope segments, 3 to 12 |
| Space | Clear the embroidery |
| H | Hide or show the cover type |
| S | Save a PNG |

## Intent

The Week 9 brief said AI does not understand creativity, but it is great at mimicking the data you give it. I wanted to test that as directly as I could: give the model nothing but my own work, and see if what comes back looks like mine.

So I did not write a concept. I stuffed my entire curated context folder (148,864 characters of my sketches, brand campaigns, prompts and notes) into one prompt and required a source for every visual decision. Anything the model could not trace to one of my files had to be labeled as its own interpretation.

## How it works

**The piece** is one file, [`final/bold-fantastic/sketch.js`](final/bold-fantastic/sketch.js), about 1,100 lines of p5.js (the first 100 are source notes) with no image assets.

- **The figure** is 13 rings of 34 points, from neck to hem, drawn back to front with simple shading. The skirt sways, twists and lifts. The body does not. The train trails away from the direction of the sweep.
- **The clock** is the real 55-frame timing of a fashion GIF I built generative overlays for last spring: right sweep, left sweep, up sweep, settle. The bar at the bottom of the piece is that timing data, drawn.
- **The orrery** tilts every ellipse by 0.654, a ratio I pixel-measured for an older sketch. The belt and outer ring are 2D grids.
- **The flock** is a boids simulation steered by the phase of the clock.
- **The stylus** eases toward the pointer at 0.15 per frame and its line is mirrored like a kaleidoscope. Strokes are stored in normalized coordinates, so resizing never wipes them.
- **The background** is a soft-edged color field rebuilt for each brand world.

All 16 decisions and their sources are listed in the comment block at the top of `sketch.js`, along with what the context could not supply.

**The site** is plain HTML, CSS and JavaScript with no build step. `final/index.html` is the hub. The piece runs in an iframe at the top. Firebase Hosting serves the `final/` folder.

```
final/
  index.html             the hub
  bold-fantastic/        the final piece
  elemental-ribbons/     Week 7 piece, live
  silvertrace/           Week 2 team drawing toy, live
  img/                   screenshots used by the hub
firebase.json            tells Firebase to publish final/
art/                     the Week 7 and Week 9 versions, kept as history
COMPARISON.md            Week 6 context curation results
WEEK7_COMPARISON.md      Week 7 results
```

**To run it locally:** open `final/index.html` in a browser. It needs an internet connection to load p5.js. If the live pieces do not load from a `file://` address, serve the folder instead:

```
cd final
python -m http.server 8000
```

## Why I chose to build it

I spent fifteen years in luxury fashion editorial before I wrote code, and I am heading toward creative direction. I wanted my final to be the place where those two halves meet, and to be a synthesis in the literal sense: a piece that could not exist without the earlier projects.

- The gold stylus is **Silvertrace**, our Week 2 drawing toy.
- The habit of using written specs as the prompt came from **Sourced**, our Week 3 and 4 team re-brand.
- The curated folder, and knowing how to feed it to a model, came from the **Context Curation** lab in Weeks 6 and 7.
- **Elemental Ribbons** (Week 7) showed me what retrieval misses, which is why Week 9 went the other way and stuffed everything in.

## The semester

| When | Project | What it was | Where |
| --- | --- | --- | --- |
| Week 2 | Silvertrace | Team drawing toy with an always-down stylus | [Copy in this site](final/silvertrace/) and [repo](https://github.com/SteveElias78/CRCP-6330-Creative-Coding-for-the-Web) |
| Weeks 3 and 4 | Sourced | Team re-brand of Pinterest. I built the combined prototype | [Team repo](https://github.com/marthanle/CRCP6330ReBrand) |
| Weeks 6 and 7 | Context Curation | Same question asked five ways, local model vs. cloud model | [Week 6](COMPARISON.md), [Week 7](WEEK7_COMPARISON.md) |
| Week 7 | Elemental Ribbons | First art from my context, through an MCP agent | [Source](art/context-portrait/sketch.js) |
| Week 9 | The Bold Fantastic, first cut | Context stuffing | [Build notes](art/week9-the-bold-fantastic/BUILD_NOTES.md) |
| Final | This repo | The figure, the hub and the Firebase deploy | [`final/`](final/) |

Sourced was a team project with Martha Le, Rhea and Frances Parker. The version in the team repo was restyled by Martha after my build. Silvertrace was a team project as well.

## Learnings

**I direct, AI builds, I review.** Every project ran on that loop. It went well when I gave direction and a quality bar and then looked hard at what came back.

**Curation is the real prompt.** The model could use my measured ratios and frame timings because I had already written them down in my own words in Week 6. The gaps in my folder became guesses in the art.

**How you feed the model matters more than which model it is.** Retrieval (Week 7) found my themes. Stuffing (Week 9) found my numbers. Neither is better. They find different things.

**Git is the memory.** Commit messages that name the stage of the work let me, a teammate or an agent pick a project back up.

## Successes

- A piece where I can point at almost any element and name the file of mine it came from.
- The Week 9 gown read as a cone. For the final it is a figure with shoulders, a waist, arms and a train.
- Three pieces from the semester run live in one published site.
- The model had to run its own work and look at screenshots before calling anything done. That caught two bugs that produced no error message at all.

## Failures

- **A fix that never arrived.** In Week 9 the model reported a change as done, but the file copy to my laptop had silently delivered an old version. I caught it only because I looked at the piece running. Every copy is now verified with a checksum.
- **My context has no brand colors.** The only hex value in 148,864 characters is one gold. Every planet and background color is the model's interpretation, and so is the figure herself.
- **The image captions in my context are often wrong.** They were written by a local vision model. Stuffing everything means stuffing the errors too.
- **Git evidence on Sourced.** My build reached the team repo through a teammate's commit, so the history does not show my work.
- **The knowledge graph never finished building** in Week 7: 18 of 64 batches before the free tier gave out.
- **Still open:** touch devices are untested, and performance is only measured in a headless browser (25 to 35 fps without a GPU).

## How AI was used

This project is AI-native on purpose, and the course asked for that. Claude wrote the code. I supplied the context, the direction and the art direction calls, reviewed every result running in a browser, and made the decisions the context could not make, such as cutting the masthead the model had put across the top. Commits that the model helped write credit it as co-author.
