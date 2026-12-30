# 7. "Where are Joe and Juni?"

**Story beat:** "She wonders to herself where are 'Joe and Juni?'" A text box appears, the line types itself out, and a key press dismisses it. Suzanne's conversation in chapter 10 reuses all of it.
**Rust:** `String` and `&str`, UTF-8, a first real look at lifetimes, `Display`.
**Bevy:** UI nodes and text, messages, more than one state type.
**Read first:** the Book 8.2 and 10.3. Then `examples/ui/text/text.rs` and `examples/ecs/message.rs`.

## Language you need

### Two string types

*Demo*

```rust
fn first_word(text: &str) -> &str {
    text.split_whitespace().next().unwrap_or("")
}

fn main() {
    let literal: &'static str = "good morning";
    let mut owned: String = literal.to_string();
    owned.push_str(", Juni");

    let view: &str = &owned;
    println!("{view}");
    println!("{}", first_word(&owned));
    println!("{}", first_word(literal));
}
```

| | `String` | `&str` |
|---|---|---|
| What it is | An owned, growable buffer on the heap. | A borrowed view of string data that lives somewhere else. |
| Where the data lives | In the `String`. | In a `String`, or baked into the program for a literal. |
| Typical use | Struct fields, values you build or keep. | Function parameters, values you only read. |

A literal such as `"good morning"` has type `&'static str`: a view of data that lives for the whole run of the program. `&owned` gives a `&String`, which is accepted wherever `&str` is wanted, through the `Deref` mechanism from chapter 2. So a function that takes `&str` works with both kinds.

### Text is UTF-8, and a character is not a byte

Your README contains the word that demonstrates this best.

*Demo*

```rust
fn main() {
    let word = "Pokémon";
    println!("{}", word.len()); // 8, the number of bytes
    println!("{}", word.chars().count()); // 7

    let first_four: String = word.chars().take(4).collect();
    println!("{first_four}"); // Poké

    let cut = word.char_indices().nth(4).map(|(i, _)| i).unwrap_or(word.len());
    println!("{}", &word[..cut]); // Poké, without allocating

    println!("{}", &word[..4]); // panics: byte index 4 is not a char boundary
}
```

The `é` occupies two bytes. String slices are indexed by byte, and slicing through the middle of a character is a panic, not a garbled string. A typewriter effect reveals text one *character* at a time, so it has to count with `chars()` or `char_indices()`. Code that counts bytes works on every test line until the first accent.

### Lifetimes

Every reference has a *lifetime*: the stretch of the program for which the thing it points at is guaranteed to exist. Usually the compiler infers them. `first_word` above takes one reference and returns one, so the result obviously borrows from the argument. With two reference parameters the compiler will not guess:

*Demo*

```rust
fn longer<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    println!("{}", longer("bed", "staircase"));
}
```

Remove the three `'a` annotations and you get `E0106`, missing lifetime specifier. The annotation does not make anything live longer. It states a relationship: the result is valid only while both `a` and `b` are. The compiler then checks every caller against that statement.

A struct that holds a reference needs the same honesty:

*Demo*

```rust
struct Quote<'a> {
    text: &'a str,
}

fn main() {
    let quote;
    {
        let line = String::from("where are Joe and Juni?");
        quote = Quote { text: &line };
    } // `line` is dropped here
    println!("{}", quote.text); // error[E0597]: `line` does not live long enough
}
```

Now the part that matters for the game. An entity can outlive any function, so Bevy requires components to contain no borrowed data. Try `#[derive(Component)] struct Line<'a>(&'a str);` and the derive macro answers `Lifetimes must be 'static`. In practice: **a component that holds text owns a `String`**, or holds a `&'static str` if the text is a literal in your source. Lifetimes belong on the helper functions that look at that text briefly.

### `Display`

`Debug` output is for you. `Display` is for the player. You implement it by hand because only you know how a value should read.

*Demo*

```rust
use std::fmt;

enum Weekday {
    Mon,
    Tue,
}

impl fmt::Display for Weekday {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let name = match self {
            Weekday::Mon => "Monday",
            Weekday::Tue => "Tuesday",
        };
        write!(f, "{name}")
    }
}

fn main() {
    println!("See you on {}", Weekday::Tue);
    let owned: String = Weekday::Mon.to_string();
    println!("{owned}");
}
```

Implementing `Display` gives you `.to_string()` for free.

## Design notes

- **Keep the conversation logic out of Bevy.** A conversation is a list of lines, a current line, and a count of revealed characters. It reacts to two things: time passing and the player pressing the advance key. That is a plain struct with a few methods, and it can be tested exhaustively in milliseconds. The Bevy side then has little to do: draw a box, feed time and key presses in, copy the visible text out.
- **Starting a conversation should not require knowing how it is drawn.** A cutscene, a door and an NPC will all want to say things. Let them send a *message* that describes what to say. Only the dialogue plugin reads it.
- **Who has control while the box is open?** In chapter 4 you made a state that decides whether the keyboard moves Ellie. A conversation should freeze her too. When it ends, control must return to whoever had it *before*, and in chapter 8 that will sometimes be a cutscene. Bevy lets you have several independent state types at once, and `examples/state/` shows sub-states and computed states. Think about which facts are really independent.
- **Fonts.** Bevy's built-in font is fine for now. A pixel font is a `.ttf` file in `assets/`. Fonts have licences and authors, so add it to `CREDITS.md`.

## Exercises

### 7.1 Reveal the first n characters

In the scratch crate, write a function that takes a `&str` and a count and returns the first that-many *characters* as a `&str`, without allocating. It must be correct for `"Pokémon"`, for a string with an emoji in it, and for a count larger than the string.

Notice that the signature needs no lifetime annotation, and be able to say why.

### 7.2 Meet the errors

Reproduce `E0106` and `E0597` from the demos above. Then fix the `Quote` demo in two ways: by moving a line of code, and by making the struct own its text.

### 7.3 The conversation type

Write the plain Rust type described in the design notes, test-first. Behaviours to pin down:

- A new conversation shows none of its first line.
- Time reveals characters at a steady rate and never runs past the end of the line.
- Advancing while a line is still appearing completes that line at once.
- Advancing when a line is complete moves to the next line, starting from nothing.
- Advancing past the last line finishes the conversation. Further calls do no harm.
- A line containing `é` behaves. So does an empty line.

**Done when:** each behaviour has a test, and nothing in the module mentions `bevy`.

<details><summary>Hint: what does "visible text" return?</summary>

A `&str` borrowed from the conversation's own `String`. You wrote the function for it in 7.1. Elision gives it the lifetime of `&self`, which is exactly right: the view is valid for as long as the conversation is borrowed.

</details>

### 7.4 The box

Build the UI: a panel across the bottom of the window with text inside it. `examples/ui/text/text.rs` shows how UI text is spawned and how a system changes it afterwards. `examples/state/states.rs` contains a small centred layout worth reading for the `Node` fields.

Wire a temporary debug key to open it with two or three test lines.

**Done when:** the debug key opens the box, text types out, the advance key completes or advances as in 7.3, and the box disappears after the last line.

### 7.5 Start conversations with a message

Define a message type that carries what should be said. Make the dialogue plugin the only reader. Change the debug key so that all it does is write that message.

**Done when:** the system that handles the debug key has no knowledge of UI, text or the conversation type.

### 7.6 Freeze the world

While a conversation is open Ellie must not move, and she should be idle, not walking on the spot. When it closes, control returns to whatever had it before.

**Done when:** opening the box mid-stride leaves Ellie standing on a tile in her idle pose, and closing it restores exactly the previous situation.

<details><summary>Hint</summary>

"Is a conversation open?" and "who is in control otherwise?" are two separate questions. If one state enum has to answer both, closing the box has to guess. Two state types, or a state plus a run condition that checks both, do not have that problem.

</details>

### 7.7 Who is speaking?

Chapter 10 needs Ellie and Suzanne to talk to each other. Extend a line so that it can have a speaker, and show the name in the box. The outline says Ellie *wonders to herself*, so decide how a thought differs from speech on screen.

### 7.8 Stretch: polish

- A small marker that appears when a line has finished appearing and more follow.
- Lines too long for the box. Does the text wrap? What happens with four lines' worth?

## Decisions

- **How the game pauses for dialogue.** Whatever you chose in 7.6 will shape cutscenes, so record it.

## Check yourself

<details><summary>Why does <code>first_word</code> compile without lifetime annotations when <code>longer</code> does not?</summary>

With exactly one reference parameter, the compiler assumes any returned reference borrows from it. With two, it could be either, and the rules refuse to guess. Methods get one more rule: with `&self` present, the result is assumed to borrow from `self`.

</details>

<details><summary>You store revealed progress as a number of bytes. When does it break?</summary>

The first time the count lands inside a multi-byte character and something slices with it. The program panics mid-sentence. Count characters, and convert to a byte offset only at the moment of slicing.

</details>

<details><summary>Could the conversation type hold <code>Vec&lt;&amp;str&gt;</code> instead of <code>Vec&lt;String&gt;</code>?</summary>

Only with a lifetime parameter, and then it could not be stored in a component or resource unless that lifetime is `'static`. That works while every line is a literal in the source and stops working the day dialogue is loaded from a file, which is chapter 12. Owning `String`s is the choice that survives.

</details>

## Before you move on

- [ ] A conversation type with tests and no Bevy imports.
- [ ] A dialogue box that types, completes, advances and closes.
- [ ] Conversations start from a message.
- [ ] The world freezes while the box is open and resumes correctly.

Suggested commits: `feat(dialogue): conversation model`, `feat(dialogue): text box`, `feat(dialogue): pause movement during dialogue`.

Next: [8. The alarm clock](08-the-alarm-clock.md)
