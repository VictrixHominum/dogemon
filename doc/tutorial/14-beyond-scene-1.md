# 14. Beyond Scene 1

Scene 1 is the only scene in `doc/explaination/story/OUTLINE.md`, so it is as far as a tutorial built from your docs can go in detail. This chapter is about turning the next scenes into work, what they are likely to need, and which parts of Rust you have not met yet.

## What you have

After chapter 13 the project contains, each as its own module and plugin:

| System | From chapter | What a new scene gets from it |
|---|---|---|
| Animation descriptions | 3, 4 | A new character is a sprite sheet and a few values. |
| Rooms drawn in Tiled | 5, 5b, 9, 12b | A new place is a map drawn in the editor, exits and furniture included. |
| Grid movement and collision | 6 | Anyone can walk anywhere walkable. |
| Dialogue | 7, 12 | A conversation is a data file. |
| Cutscene runner | 8, 10, 11, 12 | A scripted moment is a list of steps in a file. |
| Story flags | 9 | Things happen once, and the world remembers. |
| Interaction | 10 | Anything can react to the action key. |
| Party and followers | 11 | Companions come along. |
| Validation tests | 12, 12b | A broken script or map fails `cargo test`. |
| Release folder | 13 | It runs away from your machine. |

## The loop for every new scene

1. **Write the scene in `OUTLINE.md`** in the same prose style as Scene 1. Do this before any code. The outline is the specification.
2. **Break it into beats.** One sentence each.
3. **For each beat, ask: does a step or system for this exist?** Fill in a table:

   | Beat | Needs | Exists? | New work |
   |---|---|---|---|
   | *The alarm clock rings* | A sound at a moment in a script | Play-sound step | An `.ogg` file |
   | *Cooper walks in and sits beside Ellie* | Scripted walking, an animation | Walk-to and play-animation steps | A sit animation for Cooper |
   | *(your next beat)* | | | |

4. **Build what is missing**, pure logic first, with tests, exactly as in chapters 5 to 11. A new kind of step is a new enum variant, and the compiler will list every place that has to learn about it.
5. **Draw the rooms and write the data files.** Run the validation tests.
6. **Play it in a release build.**

When a beat needs something that does not fit the existing systems at all, that is an architectural decision. Write the ADR first.

## What later scenes will probably ask for

The story is not written yet, so this is guesswork. Each item names where to start.

- **Places bigger than the window.** The camera clamp from exercise 9.8. Tiled is comfortable with large maps. One sprite per tile may not be, and that is when the chunked tilemap from 5.7 is worth another look.
- **Music.** `examples/audio/soundtrack.rs` switches tracks as game state changes.
- **A title screen.** `examples/showcase/game_menu.rs`.
- **Juni joining.** A second follower. The history queue from chapter 11 was shaped for this.
- **Saving.** `serde` has `Serialize` as well as `Deserialize`. The flags, the party, the current room and Ellie's cell are nearly the whole save file. Ask first whether a game meant to be played once, in one sitting, needs saving at all.
- **Anything like a battle.** The name invites the question and the docs do not answer it. If the game has encounters, that is the largest system still unbuilt: a turn-based state machine with its own screen, using everything from chapters 6 and 8. Decide early, because it dominates the remaining scope.

## The scene that matters most

Your README says what this game is for. That makes one scene different from all the others: it will be played once, by one person, and it has to work. Some engineering consequences:

- **Make it reachable directly.** Behind the `dev` feature, add a way to start the game at the final scene with the right flags set and the right party. You will want to rehearse it many times without replaying everything before it.
- **Nothing optional may block it.** A missing sound, a failed font or a late asset should degrade, not stop. That is the error policy from chapter 13, applied where it counts.
- **Guard the important line.** A player who has been tapping through dialogue will tap through that one too. A step that holds a line on screen for a minimum time, whatever is pressed, is a small addition to the conversation type from chapter 7.
- **Decide what the last screen is, and make it stay.** No automatic quit and no return to a title screen.
- **Have a way back.** If something goes wrong half-way through the real playthrough, you need to be able to get to the ending anyway. Decide what that is, whether a quiet key combination or a second build, and test it.
- **Rehearse on the real machine**, with the real folder, in the real seat.

## Rust you have not met yet

The tutorial followed the game, so some of the language never came up. None of it is needed to finish, and all of it will make you better.

| Topic | Book | A way to meet it in this project |
|---|---|---|
| Implementing `Iterator` yourself | 13.2 | An iterator over the walkable neighbours of a cell. |
| Operator traits (`Add`, `Sub`) | 20.2 | `cell + offset` for your grid types. |
| Lifetimes in depth | 10.3 | A borrowed "view" of a room that the pathfinder takes instead of the whole grid. |
| `Rc`, `RefCell`, `Arc`, `Mutex` | 15, 16 | You probably will not need them. Read the chapters to recognise them in other people's code. |
| Threads, `Send` and `Sync` | 16 | Bevy requires components and resources to be `Send + Sync`. Try storing an `Rc` in a component and read the error. |
| `async` and `await` | 17 | You touched it in the asset loader. |
| `macro_rules!` | 20.5 | A macro that builds a small test grid from a few string literals. |
| Writing a derive macro | 20.5 | You have used a dozen. Not needed here. |
| `unsafe` | 20.1 | You should not need it. If you think you do, ask why. |

`rustup doc --rust-by-example` covers all of these in short runnable pieces, and the Rustlings exercises are good drill for the ones that feel shaky.

## Keeping the docs honest

- **ADRs are a log, not a wiki.** When a decision changes, write a new ADR and mark the old one "Superseded by 00NN". The value is in being able to see why things are the way they are.
- **Upgrading Bevy is a decision.** New versions arrive a few times a year with breaking changes, and each comes with a migration guide. Staying on 0.20 until the game is done is a completely reasonable choice for a project with a date attached. Either way, record it.
- **This tutorial is scaffolding.** Delete it when it has stopped being useful. If you keep anything, keep your own notes on what each compiler error turned out to mean.

Back to the [index](README.md).
