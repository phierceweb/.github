# Phierce Web

Open-source Python tooling for LLM applications and music tech, built by [Mike Farr](https://www.linkedin.com/in/mike-farr-slc/).

Every project here is built on **pw-foundation**. **pw-core** adds the LLM layer on top of it, and **pagespeak** and **pagespring** are built on pw-core; **deckwright**, **x32scene**, **logicxkit**, **groovebin** and **kemperrig** need only the foundation. Each project has a page at [phierceweb.com/projects](https://phierceweb.com/projects/). More are in the works.

```mermaid
flowchart LR
    A["Documentation sites<br/>help centers, API specs"] --> B["pagespring<br/><i>acquire + normalize</i>"]
    B --> C["pagespeak<br/><i>structure + split</i>"]
    D["PDF, Word, Office<br/>HTML, Markdown"] --> C
    C --> E["Retrieval-ready<br/>markdown corpus"]
    F["pw-core — LLM clients, versioned prompts, cost tracking, jobs"] -.-> B
    F -.-> C
    L["pw-foundation — logging, errors, config, build gate"] -.-> F
    L -.-> G["deckwright<br/><i>deck spec → branded .pptx</i>"]
    L -.-> H["x32scene<br/><i>read + edit X32 console files</i>"]
    L -.-> I["logicxkit<br/><i>read + edit Logic sessions</i>"]
    L -.-> J["groovebin<br/><i>drum + bass MIDI, groove library</i>"]
    L -.-> K["kemperrig<br/><i>read Kemper rig libraries</i>"]
    J -.-> I
```

---

### [pw-foundation](https://github.com/phierceweb/pw-foundation) · `pip install pw-foundation` · [project page](https://phierceweb.com/projects/pw-foundation/)

The dependency-light foundation for a Python project: structured logging, an exception hierarchy that keeps expected domain failures apart from real errors, configuration resolved from the environment, and a structural build gate. Five small dependencies, no extras, no HTTP or database stack. It was the foundation layer of pf-core and is published on its own so a project that needs none of the LLM, database or web code can pin this package alone.

These projects are worked on by AI coding agents as much as by people, and `pw-guards` holds that code to the structure each project chose. It fails pre-commit and CI when a file outgrows its line budget or an import crosses a layer the wrong way, which keeps files small enough for an agent to read whole. A project can also opt in to a function-length limit, a comment budget, and a check that refuses a hand-rolled copy of something the foundation already provides. `pw-doctor` reports which copy of the package is actually loaded, flags an editable install that has gone stale, and with `--release` checks that the tag, `pyproject.toml` and `CHANGELOG.md` agree before a publish.

The 1.x line only adds, so a `pw-foundation~=1.0` pin takes every 1.x release.

### [pw-core](https://github.com/phierceweb/pw-core) · `pip install pw-core` · [project page](https://phierceweb.com/projects/pw-core/)

A Python foundation for building LLM applications whose prompts and spend you can see: every prompt lives in versioned configuration, and every call is recorded — prompt version, model, provider, response, tokens, cost — and replayable, in your choice of SQLite, MySQL, or Postgres.

It started as the shared core of AI-assisted projects that fanned multithreaded LLM calls out to external providers. Each was built differently, with config, prompts, clients and methodology buried in whichever file the AI found closest. pw-core keeps prompts, calls, costs, validations and eval results in one schema, so a prompt version joins to the tokens it used and the validation it failed through the same run id.

Budgets are checked before the call, and a cache refuses to pay twice for identical work. Approved runs promote into a golden set that a new model or prompt replays against before it ships, and `pw-eval` exits non-zero when that replay fails, so CI can block the merge. Jobs resume after a crash by skipping the steps that already succeeded. OpenRouter, the Anthropic SDK and Claude Code sit behind one interface, so a batch can route onto a local Claude Max session at no per-call cost and still be tracked the same way.

The base install is pw-foundation and PyYAML; the LLM, database and web layers install independently of each other. Formerly published as pf-core (0.2.3–0.26.0); renamed at 0.27.0.

### [pagespeak](https://github.com/phierceweb/pagespeak) · `pip install pagespeak` · [project page](https://phierceweb.com/projects/pagespeak/)

Convert PDF, Word, and other documents into retrieval-ready markdown — one document or a whole corpus, diagrams turned to Mermaid. The markdown is small and retrievable, and stays intelligible to an LLM at minimal token cost.

For an LLM to understand where a chunk sits, the document structure has to be as clean as possible: each section of text properly nested under its correct heading, related back to the document as a whole, and every chunk labeled with the document it came from. pagespeak uses existing converters — Marker and Docling for PDFs, others for non-PDF formats — and mechanically repairs the known heading corruptions each one produces. It can also blend them: Docling reads tables more cleanly than Marker, so pagespeak can replace mangled Marker tables with clean Docling ones.

It splits on hierarchy and gives each chunk breadcrumbs back to its parent sections, so a model can tell where a chunk sits as well as what it says. Images can optionally go to a vision model, which decides whether one is a diagram worth converting to Mermaid.

pagespeak is the ingestion and structuring stage of a retrieval pipeline and stops there: no embeddings, vector storage, retrieval or query layer, so it pairs with whichever retriever you already use. Testing so far has been mostly with [QMD](https://github.com/tobi/qmd), a local hybrid search engine for markdown, across about 200 documents; benchmarking against other retrieval stacks is still to do.

### [pagespring](https://github.com/phierceweb/pagespring) · `pip install pagespring` · [project page](https://phierceweb.com/projects/pagespring/)

Acquire and normalize online documentation into clean, convertible source files — the acquisition front end to pagespeak. Point it at a manual's URL: a pattern recognizes the source type, acquires the raw pages, and normalizes them into one clean file with absolute asset URLs. Converting the result is pagespeak's job.

It recognizes the platform a manual is published with, and for many of them — mdBook, MadCap Flare, Antora, Starlight and others — acquires the pages in the order the manual's own table of contents gives them. `ingest --batch` takes a file of URLs, one manual per line.

For publicly available documentation only — vendor manuals, help centers, open textbooks, API specs. No login handling, no paywall traversal, no bot-detection evasion. It identifies itself, honors `429 Retry-After`, backs off on server errors, paces its requests, and caps crawl size. Every source is a URL you supply, and it never discovers sources on its own: closer to "Save Page As" than to an autonomous crawler.

### [deckwright](https://github.com/phierceweb/deckwright) · `git clone` · [project page](https://phierceweb.com/projects/deckwright/)

Tell an AI agent your story; get a branded PowerPoint deck.

When you build a slide deck, deciding on the information and how to present it should be the challenge, not the details of the slide application. Tell Claude Code the story you want to tell and you have a deck in minutes: a built `.pptx` in your brand, charts drawn, type set. Then add a slide, cut two, reorder the middle, turn that list into a column chart, make Q4 the highlight instead of Q3. Each of those is one sentence to an assistant that has the spec open, and the deck rebuilds in seconds.

A deck is a `.deck.yaml`, one document per slide. Type, color, spacing and the grid live in the theme, decided once and applied to every slide, and `conform` builds a theme from a real PowerPoint template so the same deck comes out in that brand. The repo ships three reference docs the agent reads while it builds: which chart the numbers want and whether they want one at all, what shape a slide that isn't a chart should take, and whether the arrows in a diagram are making a claim. Text that doesn't fit stops the build with a message naming the fix, before any file is written.

There's no model inside it: it writes no content and picks no story. It builds `.pptx` only, and a build that passes the checks still has to be rendered and looked at. It's used from a checkout, so the reference docs and the compiler travel together.

### [x32scene](https://github.com/phierceweb/x32scene) · `pip install x32scene` · [project page](https://phierceweb.com/projects/x32scene/)

Create Behringer X32 and M32 console files on the fly: build, update, modify and transfer settings using AI via Python.

The X32 can route almost anything anywhere, and developing a great scene is a lot of work: the right EQs, frequency-keyed gate settings, the aux setup for each player's in-ears, the routing to the stage boxes. Editing through the desk is time-consuming and difficult, changing one thing at a time. **x32scene** can change entire swaths of functionality at once.

The console keeps a whole show as plain text, one parameter per line, and x32scene reads and writes those files directly: scenes, snippets, channel, effect and routing presets, and shows. Move a set of inputs to a second stage box with their head-amp gain and phantom power, carry one player's in-ear mix into the next band's scene, set an effect by parameter name, or describe a whole night in one JSON plan applied to a known-good template. You get back a file you load on the desk.

Parsing is byte-faithful, so an edited file differs from its source by exactly the lines that were meant to change. `diff` reports what moved in the desk's own terms ("channel 23, send to bus 9, level −14.0 → −11.0"), values are checked against the console's vocabulary before anything is written, and a plan is refused if the result changes anything the plan didn't name. Over the console's OSC interface, `pull` captures the running desk as a scene file, `watch` logs each change made on the desk, and `load` writes a scene or snippet and reads it back until the desk holds it. Most read commands have a `--json` form, so an AI agent can drive it as well as a person.

### [logicxkit](https://github.com/phierceweb/logicxkit) · `pip install logicxkit` · [project page](https://phierceweb.com/projects/logicxkit/)

Read and change Logic Pro projects from the command line without opening Logic: tracks, regions, the mixer, plug-in settings and MIDI, in one project or across a batch.

Seven songs into mixing an album, you find that sending the vocal reverbs to their own bus, with a side-chained EQ that knocks out the frequencies they share with the main vocal, makes the vocal clearer. Now it has to be applied to every song before it, and through Logic's interface that's tedious, especially when the bus numbers or inputs differ. A `.logicx` project is an opaque binary container: which plug-in sits in which slot, what it saved, the fader, the routing, the track list and the groups are reachable only by opening Logic and looking.

logicxkit reads and writes those containers directly. Inventory a project, diff two of them or one against your channel-strip library, copy a control bar or a set of mixer groups onto another project, migrate an old song onto a newer template, and decode the third-party plug-in state that Logic shows only as a preset name. `tracking-chains` makes a copy of a mix for recording, where plug-in latency gets in the way: each third-party plug-in it can translate becomes Logic's own equivalent with its settings carried over, and natives that carry lookahead are bypassed. `replace-plugin --translate` carries a Pro-C 2's settings into Logic's Compressor, or a Channel EQ's bands into Pro-Q 4.

None of these formats are documented, so all of it came out of measurement: one deliberate change per Logic save, then a byte diff against the save before it. Every control-bar button id was pinned across fifty single-toggle saves, and a control bar written by the tool and copied whole onto another project came up in Logic with that exact set. Each command is rated by what was checked, opened in Logic and confirmed or reasoned from diffs, and a write that hasn't been confirmed in Logic says so before it runs.

macOS only, since it reads and writes Logic's own files. Every project write lands on a copy; the input project is never modified.

### [groovebin](https://github.com/phierceweb/groovebin) · `pip install groovebin` · [project page](https://phierceweb.com/projects/groovebin/)

A drum groove programmed for one kit plays the wrong sounds on another, a folder of thousands of patterns can only be browsed by file name, and a bassline has to be written against the drums by hand. groovebin does these jobs on the MIDI files themselves, in Python, with no DAW or plug-in installed or running.

It reads and writes Standard MIDI Files and keeps every event in them. It translates notes between instrument maps — General MIDI drums, Addictive Drums 2, Logic's Drum Kit Designer and its brush kits, and EZbass's keyswitches — transforms them by selection (velocity curves, humanize, swing, note lengths), and moves a part within a key or into another. It indexes a folder of patterns so they can be searched by section, meter, tempo and feel, or ranked by how close their rhythm is to a groove you give it. logicxkit uses it for the MIDI it reads out of and writes into Logic projects.

For bass, it reads the chords a bassline implies, reports how a line sits with the kick and the chords, and writes a new line over a drum part, by rules or by picking real bars from a bass library and moving them onto your chords. On the 1,256 grooves EZbass installs, the root it reads from each bassline matches the bass note of EZbass's own chord labels on 89.7% of beats; that is one vendor's library, and other styles may read differently.

Each packaged map names its source: the MIDI Manufacturers Association's percussion table, or the keymap the instrument's vendor publishes. A note with no counterpart in the destination is counted in the report rather than moved onto a neighbor, and a choke never falls back onto a strike. groovebin ships note-number tables only: no sounds, patterns or MIDI content from any vendor. Alpha, so the commands, the library API and the index format may change before 1.0.

### [kemperrig](https://github.com/phierceweb/kemperrig) · `pip install kemperrig` · [project page](https://phierceweb.com/projects/kemperrig/)

Rig Manager shows a Kemper Profiler library one rig at a time. A library grows pack by pack and download by download, and questions about the whole of it — which rigs no performance uses, which performance slots point at a rig that is gone, which rigs carry a delay — mean opening rigs one by one.

kemperrig reads the whole library at once: a `.rmbackup` backup, the live Rig Manager folder, its dated snapshots, or a rig pack. `doctor` finds performance slots whose rig was renamed or deleted, and payloads that are damaged. `rigs --effect delay` and `rigs --ir V30` search what each rig loads, not only its metadata. `pack --against` says which rigs in a new pack the library already has, under any name, and `diff` lists what changed between two backups, field by field.

A backup is a zip of SQLite databases, and every rig in it carries the payload the Profiler loads, a stream of SysEx messages. kemperrig reads the databases for the metadata Rig Manager shows and decodes the payloads for the rest: the amp gain as stored in the amp block, the effect in each module slot, the cab IR a rig loads. Kemper publishes no specification for either layer, so every decode was established from real files — one library's backups and snapshots, and rigs published through Rig Exchange — and checked against what Rig Manager stores or shows. A value that has not been established decodes to `null` rather than a guess.

kemperrig only reads, since a backup is often the only copy of someone's profile library. The three commands that write — a renamed copy of a backup, rigs exported as `.krig` files, a census to test against — write new files only, and refuse to write over a source or inside any Rig Manager library. It never talks to the Profiler and doesn't decode the profile's DSP model, or knob values beyond the amp gain. Effect names are read from your own Rig Manager install, so nothing of Kemper's ships with it.

---

All Apache-2.0 licensed. (deckwright also bundles Google's Material Symbols glyphs, under Apache-2.0.)

### About

I'm a software architect and engineering manager. These are built nights and weekends. I hope others find these tools useful. I welcome collaboration. 

[LinkedIn](https://www.linkedin.com/in/mike-farr-slc/)
