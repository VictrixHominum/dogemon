# 12. Scripts as data

**Story beat:** nothing new on screen. The words, scripts and rooms of Scene 1 move out of the source code into files you can edit while the game is running. Every later scene gets cheaper to write.
**Rust:** dependencies and Cargo features, `serde`, traits with associated types, `From` and how `?` converts errors, a first glimpse of `async`.
**Bevy:** custom assets and loaders, hot reloading, waiting for assets to arrive.
**Read first:** the Book 9.2 (the part about `?`), 20.2 on associated types, and skim 17.1. Then `examples/asset/custom_asset.rs`, `examples/asset/hot_asset_reloading.rs` and `examples/showcase/loading_screen.rs`.

Right now fixing a typo in Suzanne's dialogue means recompiling the game. By the end of this chapter it means saving a text file.

## A word about dependencies and your README

Your README promises human-written code. `serde` and `ron` are human-written open-source libraries, and Bevy itself already depends on both: your `Cargo.lock` had `serde 1.0.229` and `ron 0.12.3` in it before you started this tutorial. Making them direct dependencies adds no new code to the build, provided the versions match. It is still a decision, so write the ADR.

*Config*

```text
cargo add serde --features derive
cargo add ron@0.12
cargo tree -d
```

`cargo tree -d` lists crates that appear in the build at more than one version. Asking for `ron@0.12`, the version Bevy uses, keeps `ron` off that list.

A version requirement such as `"1"` or `"0.12"` means "any compatible release". `Cargo.lock` records the exact one chosen, so the build is reproducible. `--features derive` switches on an optional part of `serde`, the same mechanism as `bevy/dev` in chapter 0.

## Language you need

### Serde

*Demo. Add `serde` and `ron` to the scratch crate first.*

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize, PartialEq)]
struct Recipe {
    title: String,
    serves: u8,
    #[serde(default)]
    vegetarian: bool,
    steps: Vec<Step>,
}

#[derive(Debug, Deserialize, PartialEq)]
enum Step {
    Chop(String),
    Simmer { minutes: u32 },
    Serve,
}

fn main() {
    let text = r#"
        (
            title: "Leek soup",
            serves: 4,
            steps: [
                Chop("leek"),
                Simmer(minutes: 20),
                Serve,
            ],
        )
    "#;

    let recipe: Recipe = ron::from_str(text).unwrap();
    println!("{recipe:?}");

    let bad = r#"( title: "Leek soup", serves: "four", steps: [] )"#;
    println!("{}", ron::from_str::<Recipe>(bad).unwrap_err()); // 1:30-1:31: Expected integer
}
```

- `#[derive(Deserialize)]` generates the code that builds your type from any format `serde` supports. RON is one such format, and it was designed to look like Rust.
- Look at how the `Step` enum is written in the file. Structs, enums with data and vectors all have a direct spelling. This is the reason for insisting, since chapter 8, that cutscene steps be an enum of plain data.
- `#[serde(default)]` lets a field be left out of the file.
- The error names the line and column. You get that for free.
- `r#"…"#` is a raw string literal: quotes inside it need no escaping.

### How `?` converts errors

A loader can fail in two unrelated ways: the file cannot be read, or its contents do not parse. One function, two error types.

*Demo*

```rust
#[derive(Debug)]
enum LoadError {
    Io(std::io::Error),
    Parse(std::num::ParseIntError),
}

impl From<std::io::Error> for LoadError {
    fn from(error: std::io::Error) -> Self {
        LoadError::Io(error)
    }
}

impl From<std::num::ParseIntError> for LoadError {
    fn from(error: std::num::ParseIntError) -> Self {
        LoadError::Parse(error)
    }
}

fn load_number(path: &str) -> Result<i64, LoadError> {
    let text = std::fs::read_to_string(path)?;
    let number = text.trim().parse()?;
    Ok(number)
}

fn main() {
    println!("{:?}", load_number("/no/such/file"));
}
```

`?` does slightly more than chapter 5 said. On an error it calls `From::from` to convert the error into the function's own error type, then returns. Each `impl From` teaches `?` one conversion. The `thiserror` crate, which Bevy's example uses and which is also already in your lock file, generates these `impl`s and a `Display` from attributes. Write them by hand once before letting a macro do it.

### Associated types

*Demo*

```rust
trait Parser {
    type Output;
    type Error;

    fn parse(&self, text: &str) -> Result<Self::Output, Self::Error>;
}

struct WholeNumbers;

impl Parser for WholeNumbers {
    type Output = i64;
    type Error = std::num::ParseIntError;

    fn parse(&self, text: &str) -> Result<i64, Self::Error> {
        text.trim().parse()
    }
}

fn main() {
    println!("{:?}", WholeNumbers.parse(" 42 "));
}
```

An associated type is a type that each implementor of a trait chooses once. You have met two already: `Deref::Target` in chapter 2 and, implicitly, `Iterator::Item` in every `for` loop. Bevy's `AssetLoader` trait has three: the `Asset` it produces, its `Settings`, and its `Error`.

### A glimpse of `async`

`AssetLoader::load` is an `async fn`. Reading a file takes time, and Bevy loads many assets at once on background threads without stalling the frame. An async function can pause at each `.await` and let other work proceed. For this chapter that is all you need: the example writes `.await` after the call that reads the file, and so will you. Book chapter 17 is the real introduction.

## Design notes

- **Move the most-edited thing first.** That is dialogue. Then cutscene scripts. Room maps are already text and can follow, or stay as `include_str!`.
- **Data cannot contain an `Entity`.** IDs only exist at runtime. The character names from chapter 10 and plain cell coordinates are what make scripts writable in a file.
- **Keep the parser pure.** `&str` in, `Result` of your type out, exactly like the map parser in chapter 5. The asset loader is then a few lines that read bytes and call it, and every test you write runs without Bevy.
- **Loading is not instant.** `asset_server.load` returns a handle at once. The data arrives some frames later, and until then `Assets::get` returns `None`. The opening cutscene must not start before its script exists. `examples/showcase/loading_screen.rs` shows one way to wait.
- **Files can be wrong in ways types do not catch.** A script can name a conversation that does not exist, or send Cooper to a cell outside the room. Check what you can when the file is loaded, and report it in the style of chapter 5.
- **Hot reloading** needs Bevy's `file_watcher` feature, which is part of `bevy/dev`. Decide what happens if a conversation's file changes while that conversation is on screen. "It applies next time" is a perfectly good answer.

## Exercises

### 12.1 Scratch practice

Run the recipe demo. Break the RON three different ways and read each error. Add a field to `Recipe` without `#[serde(default)]` and see what the old text now produces.

### 12.2 Errors by hand, then by macro

Extend the `load_number` demo with a third failure of your own invention, as a third variant with its own `From`. Implement `Display`. Then add `thiserror@2` to the scratch crate and rewrite the enum with it. Compare the two versions line for line.

### 12.3 Decide, then add

Write the ADR for the new direct dependencies. Add them to the game. Confirm with `cargo tree -d` that nothing is duplicated because of them.

### 12.4 Dialogue from a file

Design the file format for conversations and the types that mirror it. Write the pure parse function and its tests. Then write the asset type and loader, following `custom_asset.rs`, and change conversations to start from loaded data.

**Done when:** every line Ellie and Suzanne speak lives under `assets/`, and no dialogue text remains in `src/`.

<details><summary>Hint: starting a conversation that might not have loaded</summary>

The message that starts a conversation used to carry the text. Now it can only carry something that *identifies* the text. Decide what happens when the lookup returns `None`, and make sure the answer is not a silent nothing.

</details>

### 12.5 Wait for the script

Add a loading phase before the opening, so the game only starts the first cutscene once everything it needs has arrived.

**Done when:** deliberately delaying or breaking one file produces a visible, logged reason, not a frozen bedroom.

### 12.6 Hot reload

Run with the `dev` feature, open the door scene, and change one of Suzanne's lines in the file while the game runs.

**Done when:** the next time that line is shown, it is the new text, with no restart.

### 12.7 Cutscenes from files

Do the same for cutscene scripts. Your step enum derives `Deserialize` and, if chapters 8 to 11 kept it as plain data, little else changes.

**Done when:** the opening and the door scene are script files, and reordering two steps is a text edit.

### 12.8 Test every file

Write a test that finds every script and conversation file under `assets/`, runs each through the pure parser and the validation, and fails with the file name and the error if any is wrong. `std::fs::read_dir` is enough.

**Done when:** introducing a typo in any data file makes `cargo test` fail with a message that names the file and the line.

This test is worth more than it looks. It is what stands between a late-night dialogue edit and a broken scene on the day.

### 12.9 Stretch: rooms as assets

Move the room maps into `assets/` with a loader that calls your chapter 5 parser. This is the point where the `HashMap` from room to definition, set aside in chapter 9, becomes the right structure.

## Decisions

- **Direct dependencies:** which, at which versions, and why.
- **Data formats:** what a conversation file and a script file look like. Future you will be writing a lot of them.

## Check yourself

<details><summary>Why can <code>?</code> turn an <code>io::Error</code> into a <code>LoadError</code>?</summary>

Because `impl From<io::Error> for LoadError` exists and `?` calls it. Remove the `impl` and the error is `E0277`: `?` couldn't convert the error to `LoadError`.

</details>

<details><summary>What is the difference between <code>trait Parser { type Output; }</code> and <code>trait Parser&lt;Output&gt; { }</code>?</summary>

With a generic parameter, one type could implement `Parser<i64>` and `Parser<String>` both, and callers would have to say which. With an associated type each implementor has exactly one `Output`, so `WholeNumbers.parse(…)` needs no annotation.

</details>

<details><summary>Your step enum has a variant that holds a function pointer. What happens when you derive <code>Deserialize</code>?</summary>

It does not compile: there is no way to read a function out of a text file. This is the practical meaning of "steps are data". Anything that cannot be written down in the file has to be referred to by name and looked up.

</details>

## Before you move on

- [ ] Dialogue and cutscene scripts are files under `assets/`.
- [ ] The game waits for them before starting.
- [ ] Editing a line while the game runs takes effect.
- [ ] A test parses and validates every data file.

Suggested commits: `docs(adr): serde and ron`, `feat(assets): load dialogue from RON`, `feat(assets): load cutscenes from RON`, `test(assets): validate all data files`.

Next: [13. A build Ellie can run](13-a-build-ellie-can-run.md)
