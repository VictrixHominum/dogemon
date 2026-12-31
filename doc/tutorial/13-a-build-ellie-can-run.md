# 13. A build Ellie can run

**Story beat:** the game leaves your machine. Scene 1 runs from a folder you could hand to someone, with no debug keys, on the computer it will be played on.
**Rust:** panics versus errors and where each belongs, auditing `unwrap`, conditional compilation with `cfg`, release profiles, splitting a crate into a library and a binary.
**Bevy:** systems that return `Result`, the error handler, where a shipped game looks for assets, window settings, headless tests.
**Read first:** the Book 9.1, 9.3, 11.3 and 14.1. Then `examples/ecs/error_handling.rs` and `examples/ecs/fallible_params.rs`, and in the Bevy source `tests/how_to_test_apps.rs`.

This chapter comes before the remaining scenes on purpose. Problems with packaging, graphics drivers and missing files are far cheaper to find now, with one scene, than the night before.

## Language you need

### Panic or `Result`?

*Demo*

```rust
use std::error::Error;

fn parse_port(text: &str) -> Result<u16, Box<dyn Error>> {
    let port: u16 = text.trim().parse()?;
    if port < 1024 {
        return Err("ports below 1024 are reserved".into());
    }
    Ok(port)
}

fn main() -> Result<(), Box<dyn Error>> {
    println!("{}", parse_port(" 8080 ")?);

    let missing: Option<u32> = None;
    println!("{}", missing.unwrap_or(0));

    let port = parse_port("eighty")?; // main returns the error; the program exits with a message
    println!("{port}");
    Ok(())
}
```

- A **panic** means the program has found a bug in itself and cannot continue. `unwrap()`, `expect()`, indexing out of bounds and integer overflow in debug builds all panic.
- A **`Result`** means something outside the program's control went wrong, and the caller gets to decide what happens next.
- `Box<dyn Error>` is the trait-object idea from chapter 11 applied to errors: "some error, I do not care which". It is convenient at the top of a program and too vague for a library. `?` converts into it from any error type.
- `expect("…")` is `unwrap()` with a message. The convention is to say why the value should be there: `expect("the player is spawned before this system runs")`.

Book 9.3 gives the full guidance. The short version for this project: a wrong data file, a missing sound and an absent entity are all things that can happen, and a panic closes the window.

### Conditional compilation

*Demo*

```rust
fn build_kind() -> &'static str {
    if cfg!(debug_assertions) { "debug" } else { "release" }
}

#[cfg(debug_assertions)]
fn debug_only_helper() {
    println!("this function does not exist in a release build");
}

fn main() {
    println!("{}", build_kind());
    #[cfg(debug_assertions)]
    debug_only_helper();
}
```

`#[cfg(…)]` removes an item from the program entirely when the condition is false. `cfg!(…)` is the expression form. Besides `debug_assertions` you can test `feature = "dev"`, your own feature from chapter 0. Every debug key, overlay and skip button you have added belongs behind it. If you skipped that feature then, declare it now: an empty `dev = []` under `[features]` is enough to gate code on.

### Release builds differ

`cargo build --release` optimises fully and takes much longer. Two differences matter beyond speed:

- Integer overflow wraps silently instead of panicking. Tests normally run in debug, so run `cargo test --release` at least once.
- Anything gated on `debug_assertions` disappears.

Optional, standard Cargo settings that trade build time for a smaller and faster executable:

*Config*

```toml
[profile.release]
lto = "thin"
codegen-units = 1
strip = true
```

## What Bevy adds

- **Systems can return `Result`.** Then `?` works inside them. What happens when one returns an error is decided by the app's *error handler*. `examples/ecs/error_handling.rs` explains the default and shows how to install a different handler, such as one that logs a warning and carries on.
- **Some parameters skip the system instead of failing.** `Single` requires exactly one match and silently skips the system otherwise. `Option<Single<…>>` and `Populated` have their own rules. `examples/ecs/fallible_params.rs` lists them. Silent skipping is convenient and can also hide a bug, so know which behaviour each of your systems has.
- **Where assets are looked for.** Under `cargo run`, Bevy finds `assets/` through the `CARGO_MANIFEST_DIR` environment variable that Cargo sets. A shipped executable has no such variable and looks for an `assets` folder *next to itself*, unless `BEVY_ASSET_ROOT` is set. So the thing you ship is a folder containing the executable and `assets/`. The alternative is to compile assets into the executable: `examples/asset/embedded_asset.rs`.
- **Never ship the `dev` feature.** It turns on dynamic linking, which needs a shared library that will not be on Ellie's machine, and Bevy's docs say plainly that its `dev` collection is not for published apps. A plain `cargo build --release` leaves it off.
- **The window.** Title, size and fullscreen are set through the window plugin: `examples/window/window_settings.rs`. On Windows, a release build also opens a console window unless the crate root carries `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]`.

## The question to answer first

**What computer will she play it on?**

- The machine you develop on: nothing more to do.
- Another machine with the same operating system: copy the folder and test there.
- A different operating system: the dependable route is to build on that system, either on the machine itself or on a hosted CI runner for it. Cross-compiling from Linux to Windows is commonly done with the `x86_64-pc-windows-gnu` target and a MinGW toolchain. I have not tested that against your project, so treat it as a lead and not a recipe.

Whichever it is, the game uses the GPU through whatever graphics API that machine offers. Older or unusual hardware is where surprises live. Run the real build on the real machine early.

## Exercises

### 13.1 Scratch practice

Run the demo. Change `main` so that it handles the bad port itself with a `match` and exits normally. Then find out what `unwrap_or_default`, `unwrap_or_else` and `ok()` do.

### 13.2 The audit

List every place in `src/` that can panic: `unwrap`, `expect`, `[]` indexing, `panic!`, and unsigned subtraction. Clippy can find most of them if you temporarily add `#![warn(clippy::unwrap_used, clippy::expect_used, clippy::indexing_slicing)]` to the top of `main.rs`.

Sort each into one of two piles:

- "If this fails, my code is wrong." Keep it, and give it an `expect` message that says why it cannot fail.
- "This can happen while the game is running." Handle it.

**Done when:** every remaining panic site has a sentence justifying it.

### 13.3 An error policy

Convert at least one system to return `Result` and use `?` in it. Then decide, for the released game, what should happen when a system reports an error, and install the handler that does it.

There is a real tension here. During development you want failures to be loud. On the day, a missing sound effect must not end the game. Your `dev` feature can select between two policies.

**Done when:** the policy is written down and both behaviours have been seen.

### 13.4 Take the tools out

Put every development aid behind `#[cfg(feature = "dev")]`.

**Done when:** `cargo run` without the feature has no debug keys, no overlays and no skip button, and `cargo run --features dev` has all of them.

### 13.5 A library, a binary and one headless test

Unit tests cover your pure logic. To test that plugins work *together*, a test needs to build an `App`. Tests in a top-level `tests/` directory can only use a library crate, so:

- Move the module declarations into `src/lib.rs` and expose one function or plugin that adds the whole game.
- Reduce `src/main.rs` to building the `App` and calling it.

Adding `lib.rs` produces a warning that the crate `Dogemon` should have a snake case name. A `[lib]` section in `Cargo.toml` with `name = "dogemon"` settles it.

Then write one integration test in the style of Bevy's `tests/how_to_test_apps.rs`: minimal plugins, your game logic, a few calls to `app.update()`, and an assertion about the world. A good first one: a character told to walk into a wall is still on its starting cell afterwards.

**Done when:** `cargo test` runs the unit tests and at least one test that drives real systems.

<details><summary>Hint: what the minimal plugin set lacks</summary>

No window, no renderer, no input and no asset loading. Systems that need those resources will not run without them. The header comment of `how_to_test_apps.rs` explains how to add or fake the pieces you need. If a plugin of yours cannot be tested without a window, that tells you which of its systems are logic and which are presentation.

One trap: an image never finishes loading in such an app, because the renderer is what registers the PNG loader. A test that waits for a room and its tileset image will wait for ever.

</details>

### 13.6 The folder

Build in release mode. Copy the executable and `assets/` into an empty directory somewhere outside the repository. Run it from there, from a terminal that was not started in the project.

**Done when:** Scene 1 plays to the end from that folder.

Now delete one sound file from the copy and run it again. Is what happens acceptable?

### 13.7 The rehearsal

Take the folder to the machine it will be played on and play Scene 1 twice. While there, also try: unplugging headphones mid-scene, clicking away from the window and back, pressing keys rapidly during a cutscene, and closing the game in the middle of a conversation and starting again.

**Done when:** you have a written list of what went wrong, even if it is empty.

### 13.8 Stretch

- A single-file build with embedded assets.
- A window icon and a proper title.
- A key that toggles fullscreen.
- An in-game credits screen built from `CREDITS.md`. Much freely licensed game art requires visible attribution, so this is more than a nicety.

## Decisions

- **Error policy:** what panics, what is logged, what is ignored, in development and in release.
- **Target platform and distribution:** which machine, which build, what is in the folder.

## Check yourself

<details><summary>You copy only the executable to another folder and Ellie is invisible. Why?</summary>

The game looks for `assets/` beside the executable and finds nothing. Loading fails, which is logged but is not a crash, and sprites with no image draw nothing. Under `cargo run` you never saw this because Cargo points Bevy at the project directory.

</details>

<details><summary>Why run the tests in release mode at least once?</summary>

Overflow panics in debug and wraps in release, and optimisation can expose code that relied on accidental behaviour. A test suite that only ever ran in debug has not tested the program you are shipping.

</details>

<details><summary>What is the difference between <code>#[cfg(feature = "dev")]</code> and <code>if cfg!(feature = "dev") { … }</code>?</summary>

The attribute removes the item from compilation, so code inside it may refer to things that only exist with the feature. The macro is an ordinary `bool`: both branches must compile in every configuration, and the optimiser removes the dead one.

</details>

## Before you move on

- [ ] Every panic site is justified.
- [ ] The error policy is written and implemented.
- [ ] Development tools are behind the `dev` feature.
- [ ] A release build runs from a folder outside the repository.
- [ ] It has run on the machine that matters.

Suggested commits: `refactor: split into lib and bin`, `test: headless movement test`, `feat(dev): gate debug tools behind a feature`, `docs(adr): error policy and distribution`.

Next: [14. Beyond Scene 1](14-beyond-scene-1.md)
