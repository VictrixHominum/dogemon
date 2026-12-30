# 3. Animations as data

**Story beat:** Ellie stands idle instead of freezing mid-stride, and the whole sprite sheet becomes usable. The opening scene needs more than a walk cycle.
**Rust:** structs and `impl` blocks, methods and associated functions, enums that carry data, `match`, numeric types and casts, `Default`, choosing types so that wrong states cannot be written down.
**Bevy:** texture atlases.
**Read first:** the Book 5.2–5.3 and 6.1–6.2, and re-read 3.2 on numeric types. Then `examples/2d/sprite_sheet.rs` and `examples/2d/sprite_animation.rs`.

At the moment the code knows about one animation, and that knowledge is spread across four constants, three helper functions and a `match`. This chapter turns "an animation" into a value you can pass around.

## Language you need

### Structs with behaviour

*Demo*

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
struct Rect {
    w: f32,
    h: f32,
}

impl Rect {
    const UNIT: Rect = Rect { w: 1.0, h: 1.0 };

    fn square(side: f32) -> Self {
        Self { w: side, h: side }
    }

    fn area(&self) -> f32 {
        self.w * self.h
    }

    fn scale(&mut self, factor: f32) {
        self.w *= factor;
        self.h *= factor;
    }

    fn rotated(self) -> Self {
        Self { w: self.h, h: self.w }
    }
}

fn main() {
    let mut r = Rect::square(2.0);
    r.scale(1.5);
    println!("{:?} has area {}", r, r.area());
    println!("{:?}", Rect::UNIT.rotated());
}
```

Four things are happening inside that `impl` block:

- `square` has no `self` parameter. It is an *associated function*, called as `Rect::square(…)`. This is how constructors are written. `UVec2::splat` and `Timer::from_seconds` in your code are the same kind of thing.
- `area(&self)` borrows the value. `scale(&mut self)` borrows it exclusively. `rotated(self)` takes it by value. These are the three relationships from chapter 2, now applied to the receiver.
- `UNIT` is an associated constant, like `Vec2::ZERO`.
- `Self` is shorthand for the type the `impl` block is for.

### Enums that carry data

Your `Facing` is the simplest kind of enum. Variants can also hold values, and each variant can hold different ones.

*Demo*

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum Tea {
    Green,
    Black,
}

#[derive(Debug, Clone, Copy, PartialEq)]
enum Brew {
    Espresso,
    Filter { minutes: u32 },
    Pot(Tea),
}

fn brew_seconds(brew: Brew) -> u32 {
    match brew {
        Brew::Espresso => 25,
        Brew::Filter { minutes } => minutes * 60,
        Brew::Pot(Tea::Green) => 120,
        Brew::Pot(_) => 240,
    }
}

fn main() {
    println!("{}", brew_seconds(Brew::Filter { minutes: 4 }));
}
```

A `match` arm can pull the data out (`Filter { minutes }`), match on what is inside (`Pot(Tea::Green)`), or ignore it (`Pot(_)`). The compiler still insists that every case is covered. `Option<T>` and `Result<T, E>`, which you already use, are ordinary enums of this kind from the standard library.

### Two booleans or one enum?

*Demo*

```rust
struct Door {
    open: bool,
    locked: bool,
}

enum DoorState {
    Open,
    Closed,
    Locked,
}
```

`Door` has four possible values and one of them, open and locked, means nothing. Every function that receives a `Door` has to either handle that case or hope it never happens. `DoorState` has three values and all of them are real. When the type cannot hold a nonsense value, no code has to defend against it. Keep that in mind for exercise 3.5.

### Numbers do not convert themselves

*Demo*

```rust
fn main() {
    let frames: usize = 9;
    let columns: u32 = 13;
    let cells = frames * columns; // error[E0308]: mismatched types
    println!("{cells}");
}
```

You choose the conversion, and the choice says something:

| Expression | Result | What it tells the reader |
|---|---|---|
| `u32::from(200_u8)` | `200` | Cannot fail. Only exists for lossless conversions. |
| `u8::try_from(300_i32)` | `Err(…)` | Might not fit, and you are handling that. |
| `300_i32 as u8` | `44` | Truncate silently. |
| `-1_i32 as u32` | `4294967295` | Reinterpret the bits. |
| `3.99_f32 as u32` | `3` | Drop the fraction. |
| `-3.99_f32 as u32` | `0` | Float to integer saturates at the limits. |

`as` never fails and never warns, which makes it the one to be careful with. Two more facts that matter for index arithmetic:

- `7 / 2` is `3` and `7 % 2` is `1` when both sides are integers.
- Subtracting past zero on an unsigned type panics in a debug build (`attempt to subtract with overflow`) and wraps around to a huge number in a release build. `n.checked_sub(1)` returns an `Option` instead, and `n.saturating_sub(1)` stops at zero.

### Defaults

*Demo*

```rust
#[derive(Debug, Default, PartialEq)]
enum Volume {
    Mute,
    #[default]
    Normal,
    Loud,
}

#[derive(Debug, Default, PartialEq)]
struct Settings {
    volume: Volume,
    subtitles: bool,
    brightness: u8,
}

fn main() {
    let settings = Settings { subtitles: true, ..Default::default() };
    println!("{settings:?}");
}
```

`#[derive(Default)]` on a struct uses each field's default. On an enum you mark one variant with `#[default]`. This is the machinery behind every `..default()` in Bevy code, and you need it for game states in chapter 4.

## Exercises

### 3.1 Map your sprite sheet

Open `assets/player-spritesheet.png` in an image editor with a 64-pixel grid. Write down, for every block of rows: which rows, how many frames, and what the animation is. Put the result in a comment or a short doc under `doc/`. You will refer to it for the rest of the project.

<details><summary>Check your answer</summary>

The image is 832 × 3456 pixels: 13 columns, 54 rows. Frame counts below were measured from your file by counting non-empty cells. The names are my reading of the Liberated Pixel Cup layout that the sheet appears to follow, so confirm them by eye.

| Rows (0-based) | Frames per row | Probably |
|---|---|---|
| 0–3 | 7 | spellcast |
| 4–7 | 8 | thrust |
| 8–11 | 9 | walk |
| 12–15 | 6 | slash |
| 16–19 | 13 | shoot |
| 20 | 6 | hurt (one row, no directions) |
| 21 | 6 | climb (one row) |
| 22–25 | 2 | idle |
| 26–29 | 5 | jump |
| 30–33 | 3 | sit |
| 34–37 | 3 | emote |
| 38–41 | 8 | run |
| 42–45 | 2 | combat idle |
| 46–49 | 13 | backslash |
| 50–53 | 6 | halfslash |

Within each four-row block the order is up, left, down, right, which matches the 8, 9, 10, 11 in your `row_zero_based`.

One thing to know before you use the lower half: Ellie's green top only appears in rows 0–20. From row 21 down that layer is missing from the image, so idle, sit, emote and run show her without it. That is a property of this placeholder sheet, not a bug in your code.

</details>

### 3.2 Describe the whole sheet, and predict the breakage

Change the `TextureAtlasLayout::from_grid` call so that it describes the real grid, 13 columns by 54 rows, and change nothing else. Before running, work out on paper what atlas index Ellie starts on and which cell of a 13-wide grid that index now refers to.

Then fix it properly. The root cause is that `WALK_FRAMES` means both "frames in the walk cycle" and "columns in the grid". Those were the same number by coincidence. Give each idea its own name.

**Done when:** the layout describes the full sheet, walking looks exactly as before, and your tests from chapter 1 have been updated and pass.

<details><summary>What you should have predicted</summary>

Facing down, frame 0 is index `10 * 9 + 0 = 90`. In a 13-wide grid, index 90 is row `90 / 13 = 6`, column `90 % 13 = 12`. Row 6 only has 8 frames, so column 12 is an empty cell. Ellie is invisible until you press a key, and then she plays the wrong rows.

</details>

### 3.3 Design a type that describes one animation

Walking is one animation. Idle is another. Write a type whose values describe an animation, so that adding "sit" later is one new value and not a new set of constants and functions.

Questions to answer before you type anything:

- What differs between walk and idle? List every number.
- Hurt and climb have one row. Walk has four, one per direction. How will the type say which kind it is?
- Is "which frame is showing right now" part of the description of an animation, or is it something else?
- Should the descriptions be `Copy`? Chapter 2's rule of thumb applies.

One naming warning. Bevy's prelude already exports `AnimationClip` and `AnimationPlayer` for its skeletal animation system. A type of yours with the same name would compile, because a local definition takes precedence over a glob import, but every doc search would then lead you to the wrong thing. Pick different names.

**Done when:** walk is expressed as a value of your new type and the game behaves as before.

<details><summary>Hint 1</summary>

There are two different things here and they want two different types. One is a fixed description: where the frames are, how many, how fast, whether it loops. The other changes every frame: which description is playing, which frame it is on, how long until the next one.

</details>

<details><summary>Hint 2</summary>

The description is plain data that never changes, which suggests constants or a function from an enum of animation names to a description. The changing part is what belongs in a component. You already have most of it, split between `AnimationState` and `AnimationTimer`.

</details>

### 3.4 Idle

When Ellie is not moving, play the idle animation for the direction she faces instead of stopping on whatever walk frame she was on. It has two frames and should tick much more slowly than walking.

**Done when:** releasing the keys always ends in the idle pose, and switching between walk and idle never shows a frame from the wrong row.

### 3.5 What are `moving` and `was_moving` really for?

Write down the four combinations of those two booleans and what each one means. Then ask what question the pair exists to answer. If the state stored *which animation is playing*, how would you detect that it had just changed? Would any combination of values be meaningless?

Refactor if you find a clearer shape. If you conclude the booleans are fine, write one sentence saying why. Either result is a good outcome.

### 3.6 Pull the logic out and test it

Animation stepping does not need a window, a GPU or a running game. Find the pure calculations in your animation code, make each a function that takes plain values and returns plain values, and test them:

- Next frame for a looping animation, including the wrap from last to first.
- Next frame for a non-looping animation that has reached its end.
- Atlas index for a given animation, direction and frame in the 13-column grid.
- Whatever you decided a single-row animation does when asked for a direction.

**Done when:** those tests exist, and the Bevy system that animates sprites is mostly a thin wrapper that calls them.

This split, plain testable logic inside and a thin engine-facing layer outside, is the most useful habit in this whole tutorial. Every later chapter leans on it.

### 3.7 Stretch: run

Rows 38–41 hold an eight-frame run cycle. Make Ellie run while Shift is held. If your design from 3.3 is good, this is one new description, one input check and a speed.

## Check yourself

<details><summary>Why does <code>rotated(self)</code> in the <code>Rect</code> demo not make the original unusable?</summary>

`Rect` derives `Copy`, so passing it by value copies it. Without `Copy`, calling `r.rotated()` would move `r`, and using `r` afterwards would be `E0382`.

</details>

<details><summary>You add a <code>Sit</code> variant to your enum of animations. What happens at every <code>match</code> on it?</summary>

Each one stops compiling with `E0004` until you say what sitting means there, unless the `match` has a catch-all `_` arm. That is the argument for avoiding `_` on your own enums: it switches the checklist off.

</details>

<details><summary>What is wrong with <code>(row * 13 + col) as u8</code> for an atlas index?</summary>

It compiles and silently truncates. Row 20, column 0 is index 260, which becomes 4. `as` is the right tool only when you have convinced yourself the value fits.

</details>

## Before you move on

- [ ] The atlas layout describes the full 13 × 54 sheet.
- [ ] An animation is a value of a type you designed.
- [ ] Ellie idles.
- [ ] The frame and index arithmetic is covered by tests that run without Bevy.

Suggested commits: `refactor(animation): describe animations as data`, `feat(player): idle animation`.

Next: [4. Growing the project](04-modules-traits-states.md)
