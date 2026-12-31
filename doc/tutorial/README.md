# Learning Rust by building Dogemon

> **Provenance.** This tutorial was written by an LLM (Claude) at Joe's request, as a study guide. It is documentation, not part of the game. It contains no code for the game and nothing in it is meant to be pasted into `src/`. It also holds one image, `files/practice-tiles.png`, which a script produced as a practice tileset for chapter 5b.

A setup page, fourteen chapters, and two more about a map editor, numbered 5b and 12b so that they sit where you need them. Each chapter adds a piece of Scene 1 from [`story/OUTLINE.md`](../explaination/story/OUTLINE.md) and teaches the Rust that piece needs. By the end of chapter 11 the scene plays from Ellie asleep to Cooper sitting beside her. Chapters 12 and 13 make later scenes cheap to write and get the game off your machine. Chapter 14 looks ahead.

## Ground rules

The project [README](../explaination/README.md) says the game uses no LLM for code development, and an LLM only as a research tool for understanding. The tutorial is built around that promise.

1. **You write every line in `src/`.**
2. **Every code block is labelled as one of four things**, and none of them is game code:
   - *Demo*: a short Rust program about kettles, recipes or washing machines. It teaches a language feature and goes in a scratch crate outside this repository.
   - *Compiler*, *Runtime panic* or *Runtime output*: what you should expect to see.
   - *File*: an excerpt of a file that a tool wrote, such as a map saved by the editor.
   - *Config*: Cargo settings or commands, which you can take or leave.
3. **Bevy techniques are never shown as code.** Each one names the official Bevy example that demonstrates it. Those are written by the engine's maintainers and match your version.
4. **Hints come in layers and stop short of a solution.** They sit in collapsed blocks so you choose when to open them.

## How a chapter works

Each chapter opens with the story beat it delivers, the Rust it teaches, and what to read first. Then:

- **Language you need.** Concepts with demos. Type the demos in; do not just read them.
- **Design notes.** The decisions the feature involves, stated as decisions. They are yours to make.
- **Exercises.** Each has a *Done when* line. Many ask you to predict a result before running anything, and that prediction is where most of the learning happens.
- **Decisions.** ADRs worth writing, in the format you set up in `doc/adr/`.
- **Check yourself.** Questions with collapsed answers.
- **Before you move on.** A checklist and suggested commits.

One habit runs through all of it: put the logic in plain functions and types that know nothing about Bevy, test those, and keep the systems that touch the engine thin. It makes the game testable, and it means most of your time is spent writing ordinary Rust with a one-second feedback loop.

## Roadmap

| # | Chapter | What appears in the game | Rust | Book |
|---|---|---|---|---|
| 0 | [Workshop setup](00-setup.md) | Nothing | Cargo commands, offline docs | |
| 1 | [Read the code you already have](01-read-your-code.md) | A clean build and real tests | Syntax tour: items, types, expressions, `match`, `let … else`, derive, tests | 3, 5.1, 6, 11.1 |
| 2 | [Who owns Ellie?](02-ownership.md) | The camera follows Ellie | Ownership, moves, `Copy`, borrows, `Deref` | 4 |
| 3 | [Animations as data](03-animations-as-data.md) | Idle animation, the whole sprite sheet | Structs, `impl`, enums with data, numeric types, `Default` | 5, 6, 3.2 |
| 4 | [Growing the project](04-modules-traits-states.md) | A second character, game states | Modules, visibility, traits, generics | 7, 10.1–10.2 |
| 5 | [A room made of tiles](05-the-bedroom.md) | The bedroom | `Vec`, iterators, closures, `Result`, `?`, error types | 8.1, 9.2, 13 |
| 5b | [Drawing rooms in a map editor](05b-tiled-map-editor.md) | The bedroom, drawn in Tiled and shown with real tiles | Text to numbers, `map_err`, sentinels into `Option`, `try_from` | 9.2 |
| 6 | [Walking in a world with walls](06-walking.md) | Grid movement and collision | Enum state machines, patterns, `Option` methods | 6, 19 |
| 7 | ["Where are Joe and Juni?"](07-dialogue.md) | The dialogue box | `String` and `&str`, UTF-8, lifetimes, `Display` | 8.2, 10.3 |
| 8 | [The alarm clock](08-the-alarm-clock.md) | The opening cutscene | `VecDeque`, moving out of borrows, `Option::take` | 19.3 |
| 9 | [Down the stairs](09-downstairs.md) | A second room, transitions, memory | `HashMap`, `HashSet`, generics with bounds | 8.3, 10 |
| 10 | [A knock at the door](10-a-knock-at-the-door.md) | The question mark, the knock, Suzanne and Cooper | Closures and the `Fn` traits, searching, float ordering | 13 |
| 11 | [Cooper joined the party](11-cooper-joins.md) | The banner, Cooper walks in and sits, follows | Trait objects and `Box`, IDs in place of references, `fn` pointers | 18.2, 15 |
| 12 | [Scripts as data](12-scripts-as-data.md) | Dialogue and cutscenes in editable files | Dependencies, `serde`, associated types, `From` | 9.2, 20.2, 17.1 |
| 12b | [Rooms straight from the editor](12b-tiled-maps-as-assets.md) | Rooms, exits and furniture read from Tiled's own files and redrawn on save | `serde` attributes, tagged enums, bits as flags, `TryFrom` | App. B |
| 13 | [A build Ellie can run](13-a-build-ellie-can-run.md) | A release folder | Panic versus `Result`, `cfg`, release profiles, lib and bin | 9, 11.3, 14.1 |
| 14 | [Beyond Scene 1](14-beyond-scene-1.md) | | What is left of the language | |
| | [Appendix: compiler errors](compiler-errors.md) | | Every error the tutorial provokes, and the common ones it does not | |

Chapters 1 to 4 are short and work on code you already have. Chapters 5 to 11 are the bulk of the game. Chapters 5b and 12b are as much about a tool as about the language: the first installs the Tiled map editor and gets a room from it into the game, and the second makes the game read Tiled's own files. The exercises get less prescriptive as they go, because by then you are making design decisions that later chapters cannot predict.

## Scene 1, sentence by sentence

| From the outline | Chapter |
|---|---|
| "Wooden log house, we are in the upstairs room with a clock on the wall, a double bed in the corner and CRT style computer on the desk by the wall … and a staircase that leads down." | 5, 5b |
| "A fair brunette woman (Ellie) is asleep in the bed. We see the sheets lightly moving up and down." | 3, 4, 8 |
| "Then an alarm clock rings and Ellie wakes up." | 8 |
| "She wonders to herself where are 'Joe and Juni?'" | 7, 8 |
| "and then heads down the stairs" | 6, 9 |
| "When she gets downstairs there is still nobody there. A question mark appears above her head." | 9, 10 |
| "Just then there is a knock at the door" | 10 |
| Ellie answers the door to Suzanne and Cooper, and they talk. | 7, 10 |
| "an animation should play with 'Cooper joined the party'" | 11 |
| "Cooper walks into the room and sits down on the floor next to Ellie." | 6, 11 |

## When you are stuck

1. **Read the first error to the end.** Look its code up in the [appendix](compiler-errors.md) or with `rustc --explain`.
2. **Shrink it.** Reproduce the problem in the scratch crate in ten lines with no Bevy. If you can, it is a language question and the Book answers it. If you cannot, it is an engine question.
3. **Go back to the named example.** Run it, change it, break it.
4. **Restate the problem without the engine.** Can the part that is wrong be a function from plain values to plain values, with a test?
5. **Ask for an explanation, not for code.** Your README allows using an LLM to understand things. "Why do these two borrows conflict?" keeps the promise. "Fix this function" does not.
6. **Leave a hole and move on.** `todo!()` compiles in place of any expression and panics if reached. It lets you finish the shape of something before filling in every part.

## Versions

Written on 2026-12-30 against rustc 1.99.1 (edition 2024), Bevy 0.20.1 and Tiled 1.12.2, with your repository at commit `b69585e` plus uncommitted changes. Example file names and API names were checked against the Bevy 0.20.1 source in your cargo registry. If you upgrade Bevy, some of them will have moved.

## Progress

- [ ] 0. Workshop setup
- [ ] 1. Read the code you already have
- [ ] 2. Who owns Ellie?
- [ ] 3. Animations as data
- [ ] 4. Growing the project
- [ ] 5. A room made of tiles
- [ ] 5b. Drawing rooms in a map editor
- [ ] 6. Walking in a world with walls
- [ ] 7. "Where are Joe and Juni?"
- [ ] 8. The alarm clock
- [ ] 9. Down the stairs
- [ ] 10. A knock at the door
- [ ] 11. Cooper joined the party (Scene 1 complete)
- [ ] 12. Scripts as data
- [ ] 12b. Rooms straight from the editor
- [ ] 13. A build Ellie can run
- [ ] 14. Beyond Scene 1
