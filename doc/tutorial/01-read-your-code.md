# 1. Read the code you already have

**Story beat:** none yet. Ellie can already walk around a white void.
**Rust:** a tour of the syntax you have already typed: items, types, expressions, `match`, `let … else`, `derive`, tests.
**Read first:** the Book, chapter 3 (all of it), 5.1, 6.1–6.3, and 11.1. Then `examples/ecs/ecs_guide.rs`.

You have about 200 lines of working Rust in `src/main.rs` and `src/player.rs`. Before writing more, make sure none of it is magic. Line numbers below refer to the files as they were when this was written.

## The model in six sentences

- An **entity** is just an ID.
- A **component** is a plain Rust struct or enum attached to an entity. Yours are `Player`, `AnimationTimer` and `AnimationState`.
- A **resource** is a single global value, looked up by its type: `Time`, `ButtonInput<KeyCode>`, `AssetServer`, and the `ClearColor` you insert in `main`.
- A **system** is an ordinary Rust function: `spawn_player`, `move_player`, `animate_player`, `setup_camera`.
- Bevy decides what to pass to a system by looking at the *types* of its parameters. You never call your systems yourself.
- A **plugin** groups the registration of all of the above. `PlayerPlugin` is yours.

## Annotated tour

Go through this table with the code open. For every row, find the line and make sure you could explain it to someone else.

### `main.rs`

| Line | You wrote | The Rust feature |
|---|---|---|
| 1–2 | `use crate::player::PlayerPlugin;` `use bevy::prelude::*;` | Paths. `crate::` starts at the root of your own crate. `*` is a glob import, and a *prelude* is a module designed to be glob-imported. (Book 7.4) |
| 4 | `mod player;` | Declares a module. The compiler then looks for `src/player.rs`. Without this line that file is not part of the program at all. (7.5) |
| 7–15 | `App::new().insert_resource(…).add_plugins(…)….run();` | Method chaining. Each of these methods returns `&mut App`, so the next call can follow. |
| 9–12 | `AssetPlugin { file_path: "assets".into(), ..default() }` | A struct literal. `.into()` converts the `&str` literal into the `String` the field wants. `..default()` is *struct update syntax*: take every remaining field from this other value. (5.1) |
| 18 | `fn setup_camera(mut commands: Commands)` | `mut` here belongs to the *binding*, not the type. Chapter 2 is about this distinction. |

### `player.rs`

| Line | You wrote | The Rust feature |
|---|---|---|
| 3–6 | `const TILE_SIZE: u32 = 64;` … | Constants need an explicit type. You use three numeric types: `u32`, `usize`, `f32`. Rust never converts between them silently. (3.2) |
| 8–9 | `struct Player;` | A *unit struct*: no data. Used as a marker. |
| 11–17 | `enum Facing { Up, Left, Down, Right }` | An enum: a type whose value is exactly one of the listed variants. (6.1) |
| 19–20 | `struct AnimationTimer(Timer);` | A *tuple struct* with one field, often called a newtype. The field is reached as `.0`. |
| 22–27 | `struct AnimationState { facing: Facing, … }` | A struct with named fields. (5.1) |
| 8, 11, 19, 22 | `#[derive(…)]` | An attribute that asks a macro to write `impl SomeTrait for YourType` for you. `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq` come from the standard library. `Component`, `Deref`, `DerefMut` come from Bevy. (Book appendix C) |
| 29–33 | `asset_server: Res<AssetServer>`, `ResMut<Assets<TextureAtlasLayout>>` | Generic types. `Res<T>` is "read access to the resource of type `T`". Generics nest. |
| 34 | `let texture = asset_server.load("player-spritesheet.png");` | Type inference. `load` can produce a handle to any asset type. The compiler works out that you mean an image from how `texture` is used a dozen lines further down. |
| 37 | `WALK_FRAMES as u32` | An explicit numeric cast. `from_grid` wants `u32`, the constant is `usize`. |
| 46–62 | `commands.spawn(( … ))` | The double parentheses are one argument that happens to be a tuple. Lines 50 and 57 (`layout,` and `facing,`) use *field init shorthand*: a variable with the same name as the field. |
| 68 | `Query<(&mut Transform, &mut AnimationState), With<Player>>` | A generic type with two parameters: what to fetch, and a filter. |
| 70–72 | `let Ok((mut transform, mut anim)) = player.single_mut() else { return; };` | `let … else`. The pattern on the left must match, or the `else` block runs, and that block is not allowed to fall through: it has to `return`, `break`, `continue` or panic. The pattern also destructures the tuple inside the `Ok`. (6.3) |
| 74 | `Vec2::ZERO` | An *associated constant*: a constant that lives in a type's namespace. |
| 89 | `direction.normalize() * MOVE_SPEED * time.delta_secs()` | Operator overloading. `*` between a `Vec2` and an `f32` works because a trait implementation says so. |
| 94–106 | `anim.facing = if direction.x > 0.0 { Facing::Right } else { Facing::Left };` | `if` is an expression and has a value. There is no ternary operator in Rust because none is needed. (3.5) |
| 120–123 | `match sprite.texture_atlas.as_mut() { Some(a) => a, None => return, }` | `match` on an `Option`. One arm produces a value, the other leaves the function. That type-checks because `return` has the *never* type, which is compatible with anything. |
| 126–127 | `atlas.index % WALK_FRAMES`, `atlas.index / WALK_FRAMES` | Integer remainder and integer division, recovering column and row from a flat index. |
| 160–162 | `fn row_start_index(facing: Facing) -> usize { row_zero_based(facing) * WALK_FRAMES }` | The last expression of a block, written *without* a semicolon, is the block's value. No `return` keyword. (3.3) |
| 168–175 | `match facing { Facing::Up => 8, … }` | `match` must be *exhaustive*: every variant handled. Remember this for exercise 1.3. (6.2) |
| 177–184 | `pub struct PlayerPlugin;` `impl Plugin for PlayerPlugin { fn build(&self, app: &mut App) { … } }` | `pub` makes an item visible outside its module. Everything else in the file is private to `player`. `impl Trait for Type` is how a type takes on behaviour that other code relies on. Chapter 4 covers traits properly. |
| 186–200 | `#[cfg(test)] mod tests { use super::*; #[test] fn … }` | A child module compiled only for `cargo test`. `super::*` imports the parent module's items, including private ones. `assert_eq!` ends in `!` because it is a macro. (11.1) |

## Exercises

### 1.1 Make the compiler quiet

`cargo check` prints one warning:

*Compiler*

```text
warning: value assigned to `current_row` is never read
   --> src/player.rs:132:9
    |
132 |         current_row = target_row;
    |         ^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: maybe it is overwritten before being read?
```

Work out why the compiler is right. Starting at line 132, which later line reads `current_row`? Then decide what the code should look like and change it.

**Done when:** `cargo check` and `cargo clippy` print no warnings, and Ellie still animates correctly in all four directions.

<details><summary>Hint</summary>

There are two things on screen for that variable: the assignment the compiler complains about, and a keyword on the line where the variable is declared that only exists to permit that assignment. If you remove one, the compiler will tell you about the other.

</details>

### 1.2 Finish the tests

`test_row_start_index` has an empty body, and `atlas_index_for` has no test at all. Write them. Things worth pinning down:

- `row_start_index` for each of the four directions.
- `atlas_index_for` with frame `0`, with the last valid frame, and with a frame past the end. Read the function first and predict what the third case returns.
- A property that links the functions: for every direction and every frame in `0..WALK_FRAMES`, dividing the atlas index by `WALK_FRAMES` gives back `row_zero_based`. A `for` loop inside a test is fine.

**Done when:** `cargo test` reports at least four passing tests and you have seen one of them fail on purpose by temporarily changing an expected value.

Seeing a test fail first matters. A test you have never seen fail might not be testing anything, and the current empty one proves the point: it passes.

### 1.3 Break it on purpose

For each row: make the change, **predict** what the compiler will say, run `cargo check`, read the whole error, then undo the change with `git restore src/`.

| Change | You should get |
|---|---|
| Add a fifth variant `UpLeft` to `Facing` and change nothing else. | `E0004`, non-exhaustive patterns, pointing into `row_zero_based`. |
| Remove `mut` from `mut commands: Commands` in `spawn_player`. | `E0596`, cannot borrow `commands` as mutable. |
| Change `const TILE_SIZE: u32 = 64;` to `64.0`. | `E0308`, mismatched types. |
| Change one `direction.x -= 1.0;` to `direction.x -= 1;`. | `E0277`, cannot subtract-assign `{integer}` from `f32`. |

For one of them, run `rustc --explain` with the code. The first row is the important one. In most languages adding a case to an enum silently leaves old code handling only the old cases. In Rust the compiler lists every `match` you now need to visit. You will lean on that constantly from chapter 3 on.

### 1.4 One idea, two spellings

Lines 70–72 and 116–118 use `let … else`. Lines 120–123 do the same job with a `match`. Rewrite the `match` as a `let … else`.

**Done when:** it compiles and behaves the same, and you can say which you prefer and why.

### 1.5 Is it needed?

Two things to investigate by deleting and observing. Predict first.

1. `Facing` derives `Component`. Is a `Facing` ever attached to an entity on its own? What happens if you remove `Component` from that derive list?
2. `main.rs` overrides `AssetPlugin` to set `file_path: "assets"`. That override was needed when the sprite sheet lived in `src/assets`. What is the default value of `file_path`? What happens if you replace the whole `.set(…)` call with plain `DefaultPlugins`?

Keep or revert each as you see fit. The point is that you can now answer "what is this line for?".

### 1.6 Explain it back

Add a `///` doc comment in your own words above every item in `player.rs`, then run `cargo doc --no-deps --open`. For a binary crate, private items are included in the generated pages. Writing one sentence per item is the quickest way to find the ones you do not understand yet.

## Check yourself

<details><summary>Why does <code>move_player</code> take <code>mut player: Query&lt;…&gt;</code> but plain <code>input: Res&lt;…&gt;</code>?</summary>

`single_mut` needs mutable access to the query in order to hand out mutable access to components. `input` is only read. The `mut` is on the local binding in both cases; chapter 2 explains what that means.

</details>

<details><summary>What is the difference between <code>With&lt;Player&gt;</code> in the filter position and <code>&amp;Player</code> in the fetch tuple?</summary>

Both restrict the query to entities that have a `Player`. `&Player` also hands you a reference to the component, which is pointless for a unit struct with no data. `With<Player>` only filters.

</details>

<details><summary>Why is no cast needed in <code>atlas.index % WALK_FRAMES</code>?</summary>

Both sides are `usize`. Casts are only needed where two different numeric types meet, as on line 37.

</details>

<details><summary>What would <code>atlas_index_for(Facing::Down, 500)</code> return?</summary>

`frame_in_row.min(WALK_FRAMES - 1)` clamps the frame to 8, so the result is `10 * 9 + 8 = 98`. Whether silently clamping is the behaviour you want is a design question. A test documents the answer either way.

</details>

## Noticed, deliberately not fixed

Three things in the current code that later chapters build on. Just notice them for now.

- The sprite sheet is 832 × 3456 pixels, which is 13 columns by 54 rows of 64-pixel cells. `from_grid` on lines 35–41 describes a 9 × 12 grid. It works because the walk cycle lives in rows 8–11 and has 9 frames. `WALK_FRAMES` is doing two jobs: "frames in the walk cycle" and "columns in the grid". Chapter 3 separates them.
- `(move_player, animate_player)` on line 182 is a tuple of systems with no stated order. Bevy is free to run either first. Chapter 6 makes the order explicit.
- `moving` and `was_moving` are two booleans describing one thing. Chapter 3 asks whether a type could say it better.

## Before you move on

- [ ] No warnings from `cargo check` or `cargo clippy`.
- [ ] Real tests for `row_start_index` and `atlas_index_for`.
- [ ] You triggered and read all four errors in 1.3.
- [ ] Every row of the tour makes sense. If one does not, read the Book section named in it.

Suggested commit: `test(player): cover atlas index helpers` and `refactor(player): remove dead assignment`.

Next: [2. Who owns Ellie?](02-ownership.md)
