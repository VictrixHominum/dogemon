# 0. Workshop setup

Nothing in the game changes in this chapter. You set up the feedback loops you will use for the rest of the tutorial: the compiler, the offline docs, the official Bevy examples, and a scratch crate for language experiments.

## What you already have

Checked on your machine when this was written:

| Tool | Version / state |
|---|---|
| `rustc`, `cargo` | 1.99.1, project on edition 2024 |
| Bevy | 0.20.1 (pinned in `Cargo.lock`) |
| `clippy`, `rustfmt`, `rust-analyzer` | installed |
| Offline Rust docs (`rust-docs` component) | installed |
| Bevy 0.20.1 source and examples | in your cargo registry |
| Tiled map editor | not installed; chapter 5b installs it |

`cargo check` on the project passes with exactly one warning. You deal with it in chapter 1.

## The five commands

| Command | What it does | When |
|---|---|---|
| `cargo check` | Type-checks without producing a binary. Fast. | Constantly. This is the main loop. |
| `cargo clippy` | `check` plus several hundred lints that teach idiomatic Rust. | Before every commit. Read what it says; it is a free code reviewer. |
| `cargo fmt` | Reformats to the standard style. | Before every commit. |
| `cargo test` | Builds and runs every `#[test]` function. | Whenever you touch logic. |
| `cargo run` | Builds and launches the game. | When you need to see or feel something. |

A useful habit for learning: when `cargo check` fails, read the *first* error completely, top to bottom, before touching the code. Rust errors usually contain the fix. Later errors are often consequences of the first.

RustRover can run Clippy as you type (Settings → Rust → External Linters).

## Docs that work offline

Everything here is local, which fits the spirit of your README.

| Command | Opens |
|---|---|
| `rustup doc --book` | *The Rust Programming Language* ("the Book"). Every chapter of this tutorial tells you which sections to read. |
| `rustup doc --rust-by-example` | Short runnable examples per feature. |
| `rustup doc --std` | Standard library reference. |
| `rustup doc --error-codes` | Long explanation for every `E0xxx` code. |
| `rustc --explain E0382` | The same explanation in the terminal. |
| `cargo doc --no-deps --open` | Docs generated from *your* code and `///` comments. |
| `cargo doc --open` | Docs for your code and every dependency, so Bevy at exactly 0.20.1. Slow the first time and large on disk. <https://docs.rs/bevy/0.20.1> is the online equivalent. |

## The Bevy examples are your reference implementations

This tutorial never shows you Bevy game code. Whenever you need a Bevy technique it names the official example that demonstrates it. Those examples are written by the Bevy maintainers, they match your version, and reading them is good practice at reading Rust.

To read them, they are already on disk:

```text
~/.cargo/registry/src/index.crates.io-*/bevy-0.20.1/examples/
```

That copy has no `assets/` folder, so most of them cannot be run from there. To run them, clone the matching tag:

```text
git clone --depth 1 --branch v0.20.1 https://github.com/bevyengine/bevy.git
cd bevy
cargo run --example sprite_animation
```

The clone builds its own multi-gigabyte `target/` directory. See the next section before you do this.

Start with `examples/ecs/ecs_guide.rs`. It is a guided, heavily commented introduction to the model the whole engine is built on.

## Disk space and build speed

Two facts about your machine that will bite if ignored:

- Your `/` partition had about 22 GB free.
- The project's `target/` directory was already 9.2 GB. Each debug executable is about 1.7 GB because all of Bevy is statically linked into it, and `cargo test` builds a second executable of similar size.

`cargo clean` deletes `target/` and is always safe. It only costs a rebuild.

Bevy's own setup guide (<https://bevy.org/learn/quick-start/getting-started/setup/>) recommends two changes for development. Both are optional and both are configuration, not game code. If you want them, add this to `Cargo.toml`:

*Config*

```toml
[features]
dev = ["bevy/dynamic_linking", "bevy/dev"]

[profile.dev]
opt-level = 1

[profile.dev.package."*"]
opt-level = 3
```

Then run with `cargo run --features dev`. What each part means:

- `[features]` declares a feature of *your* crate called `dev`. Turning it on turns on two features of the `bevy` dependency. Cargo features are compile-time switches. You meet them again in chapters 8 and 12.
- `bevy/dynamic_linking` builds Bevy as a shared library, so your executable is small and re-links quickly after each change. It is for development only. The build you give Ellie must not use it (chapter 13).
- `bevy/dev` is Bevy's development collection: `debug`, `bevy_dev_tools`, `render_dev_tools` and `file_watcher`. Without `debug`, some of Bevy's runtime error messages replace system and component names with `<Enable the debug feature to see the name>`, which makes them much harder to act on.
- The two `[profile]` sections compile your own code with light optimisation and all dependencies with full optimisation. Dev builds then run at a sensible frame rate.

I checked this exact configuration against a copy of your project: it compiles, and `Cargo.lock` grows from 573 to 593 packages (`bevy_dylib`, `notify` and friends). Commit the lock file with the change. The first build afterwards recompiles everything, so run `cargo clean` first to get the 9 GB back.

## A scratch crate, outside this repository

Compiling the game takes seconds at best. Language experiments should take none. Make a separate crate with no dependencies:

```text
cd ~/RustroverProjects
cargo new rust-scratch
mkdir rust-scratch/src/bin
```

Each experiment is one file in `src/bin/`, for example `src/bin/moves.rs` with its own `fn main()`. Run it with `cargo run --bin moves`. One broken file does not stop the others from running, which matters because many experiments are *meant* not to compile.

Keep it outside the Dogemon repository on purpose. The demos in this tutorial were written by an LLM. Typing them into the scratch crate is how you study them. They have no place in a repository whose README promises human-written code.

## Commit rhythm

You already write conventional commits (`feat(main): initialised player`). Keep going: one commit per exercise, with `cargo fmt`, `cargo clippy` and `cargo test` clean before each. Small commits make it cheap to throw away an experiment, and the "break it on purpose" exercises depend on being able to do that. `git stash` or `git restore src/` gets you back to a working state.

## Before you move on

- [ ] `cargo check`, `cargo clippy`, `cargo test` and `cargo run` all work.
- [ ] `rustup doc --book` opens the Book.
- [ ] You have read `examples/ecs/ecs_guide.rs` once, without worrying about what you did not follow.
- [ ] The scratch crate exists and `cargo run --bin <something>` works in it.
- [ ] You have decided whether to adopt the `dev` feature and profile settings.

Next: [1. Read the code you already have](01-read-your-code.md)
