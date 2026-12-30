# 5. A room made of tiles

**Story beat:** "Wooden log house, we are in the upstairs room with a clock on the wall, a double bed in the corner and CRT style computer on the desk by the wall. There is wall paper on the wall and a staircase that leads down." The room exists as data and is drawn on screen.
**Rust:** `Vec` and slices, iterators and closures, the basics of `&str`, `Option` for lookups that can miss, `Result` with `?`, and an error type of your own.
**Bevy:** spawning many entities in a loop, crisp pixel art, camera zoom.
**Read first:** the Book 8.1, 9.2, 13.1 and 13.2. Then `examples/camera/projection_zoom.rs`.

Most of this chapter is plain Rust with no engine involved: a function that turns text into a grid, developed test-first. It is the best language practice in the tutorial, so take your time over it.

## Language you need

### Collections and lookups that can miss

*Demo*

```rust
fn main() {
    let shelf = vec!["atlas", "novel"];
    println!("{:?}", shelf.get(1)); // Some("novel")
    println!("{:?}", shelf.get(10)); // None
    println!("{}", shelf[10]); // panics: index out of bounds
}
```

Indexing with `[]` is a promise that the index is valid, and the program dies if it is not. `.get()` returns an `Option`, which makes the caller deal with the miss. For "what tile is at this position?", where the position may be off the edge of the map, the second is the honest signature.

### Iterators and closures

*Demo*

```rust
fn main() {
    let temps = [18.5_f32, 21.0, 19.5, 23.0];

    let warm: Vec<f32> = temps.iter().copied().filter(|t| *t > 20.0).collect();
    let total: f32 = temps.iter().sum();
    let labels: Vec<String> = temps.iter().map(|t| format!("{t:.1}°C")).collect();

    for (day, temp) in temps.iter().enumerate() {
        println!("day {day}: {temp}");
    }

    let threshold = 20.0;
    let first_warm = temps.iter().position(|t| *t > threshold);

    println!("{warm:?} {total} {labels:?} {first_warm:?}");
}
```

- `.iter()` produces an iterator of references. `.copied()` turns `&f32` into `f32`.
- `|t| *t > 20.0` is a *closure*, an anonymous function. It can use variables from the surrounding code, as the last one does with `threshold`. Chapter 10 covers closures in depth.
- `map`, `filter` and `enumerate` are *lazy*. They build a description of work. Nothing runs until something consumes the iterator: `collect`, `sum`, `position`, `count` or a `for` loop.
- `collect` can build many kinds of collection, so it needs to be told which, by a type annotation or a turbofish. Leave it out and you get `E0282`, type annotations needed.

### Errors as values

Rust has no exceptions. A function that can fail returns `Result<T, E>`, and the caller cannot get at the `T` without deciding what to do about the `E`.

*Demo*

```rust
use std::fmt;

#[derive(Debug, Clone, Copy, PartialEq)]
enum Light {
    Red,
    Amber,
    Green,
}

#[derive(Debug, PartialEq)]
enum SignalError {
    Empty,
    Unknown { ch: char, position: usize },
}

impl fmt::Display for SignalError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            SignalError::Empty => write!(f, "the sequence is empty"),
            SignalError::Unknown { ch, position } => {
                write!(f, "unknown light '{ch}' at position {position}")
            }
        }
    }
}

impl std::error::Error for SignalError {}

fn parse_light(ch: char, position: usize) -> Result<Light, SignalError> {
    match ch {
        'R' => Ok(Light::Red),
        'A' => Ok(Light::Amber),
        'G' => Ok(Light::Green),
        other => Err(SignalError::Unknown { ch: other, position }),
    }
}

fn parse_sequence(text: &str) -> Result<Vec<Light>, SignalError> {
    if text.is_empty() {
        return Err(SignalError::Empty);
    }
    let mut lights = Vec::new();
    for (position, ch) in text.chars().enumerate() {
        let light = parse_light(ch, position)?;
        lights.push(light);
    }
    Ok(lights)
}

fn main() {
    println!("{:?}", parse_sequence("RAG"));
    match parse_sequence("RxG") {
        Ok(lights) => println!("{lights:?}"),
        Err(error) => println!("could not parse: {error}"),
    }
}
```

Things to take from it:

- The error is an enum, and its variants carry the details a person needs to fix the input.
- `?` after a `Result` means: if this is `Err`, return it from the current function now; otherwise give me the value inside. It only works in a function whose own return type can hold that error.
- `impl Display` is what `{error}` prints. `Debug`, the `{:?}` form, is for programmers. `Display` is for whoever reads the message.
- The loop can also be written as one expression: `text.chars().enumerate().map(|(position, ch)| parse_light(ch, position)).collect()`. Collecting an iterator of `Result`s into a `Result<Vec<_>, _>` stops at the first error. Try both.

### A grid in a flat `Vec`

You have done this already. An atlas index is `row * columns + column`, and you recover the parts with `/` and `%`. A tile grid stored as one `Vec` works the same way with `y * width + x`. A `Vec<Vec<Tile>>` also works, but it allows rows of different lengths, which is one more invalid state for the type to allow.

## Design notes before you start

These are decisions for you to make. The notes only say what the decisions are.

- **The room is text first.** Drawing a room as rows of characters in a text file costs nothing and needs no tools. You choose the legend.
- **Tiles and props are different things.** Floor and wall are passive. The bed, the desk with its CRT, the clock and the staircase all *do* something later in the scene: the bed animates, the clock rings, the stairs lead somewhere. Things that do something should be entities with their own components. A character in the text map can still mark where one goes.
- **Two coordinate systems.** In the text, row 0 is the top line and rows grow downward. In Bevy, y grows upward and the origin is the centre of the window. Convert in exactly one function and test it.
- **`TILE_SIZE` is misnamed.** It holds 64, the size of one *frame* of Ellie's sprite sheet. Map tiles are a separate size and need not be 64. Art in the same style as Ellie's sheet commonly uses 32-pixel tiles, so she would stand one tile wide and two tall.
- **Art can wait.** `Sprite::from_color` squares are enough to build and test everything in this chapter and the next. When real tiles arrive, your README's rule applies: placeholders may be generated, final art is human-made. Keep a `CREDITS.md` from the first asset you download, because most free game art requires attribution.

## Exercises

### 5.1 Warm up in the scratch crate

Run the demos. Then write, without looking anything up beyond the standard library docs:

- A function from a `&str` of several lines to the length, in characters, of each line.
- A function that returns the index of the longest line, or `None` for empty input.
- A version of `parse_sequence` that also rejects sequences where two adjacent lights are the same. Add a variant to the error enum for it.

### 5.2 A tile and a grid

Define an enum of tile kinds and a struct that owns a width, a height and the tiles. Give it a method that looks up the tile at a position and returns an `Option`, and a method that says whether a position can be walked on.

Write the tests first. Include positions just inside and just outside every edge.

**Done when:** the tests pass and there is no `[]` indexing in the lookup path that could panic.

### 5.3 A parser with real errors

Write the function that turns map text into your grid: `&str` in, `Result` of your grid or your error type out. Test first, one failure at a time:

- Empty text.
- A character that is not in your legend. The error should say which character, and on which line and column.
- Rows of different lengths.
- Anything your design requires exactly one of, such as a staircase.

Implement `Display` for the error so that the message would let you fix the map file without opening the source.

**Done when:** every failure has a test that asserts the *specific* error variant, and the happy path is tested against a small map written inline in the test.

<details><summary>Hint: where do line and column come from?</summary>

`text.lines().enumerate()` gives you the row number, and `.chars().enumerate()` inside it gives you the column. The demo above already carries a position through to the error.

</details>

### 5.4 Draw the bedroom

Write the upstairs room from the story outline as a text map: bed in a corner, desk against a wall, clock on a wall, staircase leading down. For now the text can live in the source tree and be pulled in with `include_str!`, which compiles a file's contents into the program as a `&'static str`. The path is relative to the source file that contains the macro. Chapter 12 moves maps into `assets/`.

Parse it in a test.

**Done when:** a test proves that your real bedroom file parses.

### 5.5 Put it on screen

Write a system that runs once, walks the grid, and spawns a sprite for every tile and an entity for every prop. Use coloured squares. Write and test the function that converts a grid position to a world position before you write the system.

**Done when:** the room appears, upright and not mirrored, Ellie stands inside it, and she is drawn in front of the floor. She will still walk through walls; that is chapter 6.

<details><summary>Hint: it is upside down</summary>

That is the two coordinate systems. Fix it in the conversion function, not by reversing the text file.

</details>

### 5.6 Crisp pixels and a sensible zoom

Two things make pixel art look wrong by default: textures are smoothed when scaled, and one texture pixel is one screen pixel, which is tiny on a modern display.

- For the first, Bevy's image plugin has a nearest-neighbour preset. `examples/2d/sprite_animation.rs` uses it at the top of its `main`. You already know the `.set(…)` mechanism from your `AssetPlugin` override.
- For the second, the zoom of a 2D camera lives in its `Projection` component. `examples/camera/projection_zoom.rs` shows how to reach the orthographic `scale`.

**Done when:** Ellie's pixels have hard edges and the room fills a good part of the window.

### 5.7 Stretch: one draw call

One sprite per tile is fine for rooms this size. Bevy also has a built-in chunked tilemap renderer. `examples/2d/tilemap_chunk.rs` shows it. Port your room to it if you are curious, and note what it asks of your tileset image.

## Decisions

- **Map format.** Hand-written text is the cheapest thing that works. The alternative is a map editor such as Tiled or LDtk with a third-party loader crate. Before depending on one, check that it supports Bevy 0.20: community crates often trail new engine releases.
- **Tile size and pixel scale.** Everything visual depends on these two numbers.

## Check yourself

<details><summary>What has been computed after <code>let widths = text.lines().map(|l| l.chars().count());</code>?</summary>

Nothing. `widths` is an iterator that will do the work when consumed. This also means the closure can run zero times, which matters when a closure has side effects.

</details>

<details><summary>Why can <code>parse_sequence</code> use <code>?</code> on the result of <code>parse_light</code>?</summary>

Both return `Result<_, SignalError>`. `?` needs the enclosing function to return a `Result` whose error type the inner error can convert into. Chapter 12 uses that conversion deliberately.

</details>

<details><summary>Your lookup method takes <code>usize</code> coordinates. What is one step left of column 0?</summary>

`0 - 1` on a `usize` panics in a debug build. You will need an answer to this in the next chapter, when Ellie tries to walk off the left edge.

</details>

## Before you move on

- [ ] A tile enum, a grid type and a parser, all tested without Bevy.
- [ ] An error type with a `Display` implementation.
- [ ] The bedroom from the outline, on screen, crisp and zoomed.
- [ ] `CREDITS.md` exists if you have downloaded any art.

Suggested commits: `feat(map): parse rooms from text`, `feat(map): render the bedroom`.

Next: [6. Walking in a world with walls](06-walking.md)
