# 6. Walking in a world with walls

**Story beat:** Ellie walks around the bedroom, is stopped by the walls, the bed and the desk, and can reach the top of the stairs.
**Rust:** enums as state machines, pattern matching in depth, `Option` combinators, signed and unsigned arithmetic.
**Bevy:** explicit system ordering, gizmos for debug drawing, depth sorting.
**Read first:** the Book 6.2–6.3 again, then 19.1 and 19.3 on patterns. Then `examples/ecs/nondeterministic_system_order.rs`.

## A decision comes first

Ellie currently moves freely: her position is any pair of floats. There are two ways to add walls to that.

| | Free movement | Grid steps |
|---|---|---|
| Position | Any point. | Always at rest on a tile, or gliding between two neighbours. |
| Collision | Rectangle overlap tests, plus sliding along walls so she does not stick. | One grid lookup: is the next tile walkable? |
| Scripted walking | Needs steering towards a point. | "Take three steps left." |
| A follower | Needs a path or a trail of positions. | Steps onto the tile the leader just left. |
| Feel | Modern. | The feel of the games this one is a love letter to. |

Scene 1 needs scripted walking (Cooper walks in and sits beside Ellie) and, in spirit, a follower. Grid steps make both easy, and I recommend them. The rest of this tutorial assumes characters occupy grid cells. It is your game and your ADR, so if you choose free movement, the Rust in this chapter still applies and the collision exercise becomes a different one.

## Language you need

### An enum is a state machine

*Demo*

```rust
#[derive(Debug, PartialEq)]
enum Kettle {
    Off,
    Heating { temp: f32 },
    Boiled { seconds_ago: f32 },
}

impl Kettle {
    fn tick(&mut self, dt: f32) {
        match self {
            Kettle::Off => {}
            Kettle::Heating { temp } => {
                *temp += 10.0 * dt;
                if *temp >= 100.0 {
                    *self = Kettle::Boiled { seconds_ago: 0.0 };
                }
            }
            Kettle::Boiled { seconds_ago } => *seconds_ago += dt,
        }
    }

    fn is_busy(&self) -> bool {
        matches!(self, Kettle::Heating { .. })
    }
}

fn main() {
    let mut kettle = Kettle::Heating { temp: 95.0 };
    kettle.tick(0.2);
    println!("{kettle:?} busy={}", kettle.is_busy());
    kettle.tick(0.5);
    println!("{kettle:?} busy={}", kettle.is_busy());
}
```

Read this one slowly. It contains most of what the chapter needs.

- Each state carries only the data that makes sense in that state. A kettle that is off has no temperature to get wrong.
- `self` is `&mut Kettle`, so the names bound by the patterns are mutable references into it. `temp` is a `&mut f32`, which is why it is written `*temp += …`.
- `*self = Kettle::Boiled { … }` replaces the whole value. That is a state transition.
- `matches!(value, pattern)` is a `match` that returns `bool`. `{ .. }` ignores the fields.

### Patterns are everywhere

You have used patterns in `match`, in `let … else`, in `for (a, b) in …` and in function parameters. Two more forms are worth knowing now:

*Demo*

```rust
fn main() {
    let reading: Option<f32> = Some(21.5);
    let mut heating_on = true;

    if let Some(temp) = reading
        && temp > 21.0
    {
        heating_on = false;
    }

    println!("{heating_on}");
}
```

`if let` is a `match` with one interesting arm. In edition 2024 you can chain it with ordinary conditions using `&&`. The Bevy example `sprite_animation.rs` does this in `execute_animations`.

### `Option` has methods so that you rarely need `match`

*Demo*

```rust
fn seat_to_the_left(seat: usize) -> Option<usize> {
    seat.checked_sub(1)
}

fn main() {
    let row = ["Ada", "", "Grace"];
    let seat = |i: usize| row.get(i).copied();

    println!("{:?}", seat(0).map(|name| name.len())); // Some(3)
    println!("{:?}", seat(9).unwrap_or("nobody")); // "nobody"
    println!("{}", seat(1).is_some_and(|name| !name.is_empty())); // false
    println!("{:?}", seat_to_the_left(2).and_then(seat)); // Some("")
    println!("{:?}", seat_to_the_left(0).and_then(seat)); // None
}
```

`map` transforms the inside if there is one. `and_then` chains a second operation that can itself miss. `is_some_and` asks a yes-or-no question. `?` works on `Option` too, inside a function that returns `Option`.

### One step left of zero

Grid coordinates are naturally unsigned, and directions are naturally signed. They have to meet somewhere.

*Demo*

```rust
fn shifted(seat: usize, by: isize, row_len: usize) -> Option<usize> {
    let target = seat.checked_add_signed(by)?;
    if target < row_len { Some(target) } else { None }
}

fn main() {
    println!("{:?}", shifted(0, -1, 5)); // None
    println!("{:?}", shifted(4, 1, 5)); // None
    println!("{:?}", shifted(2, 2, 5)); // Some(4)
}
```

The other approach is to store positions as signed integers, for example Bevy's `IVec2`, and let the grid lookup reject anything negative or too large. Either is fine. What matters is that "off the edge" comes back as `None` from one function, and nothing else in the code base does coordinate arithmetic by hand.

### Systems have no order unless you give them one

`add_systems(Update, (a, b))` registers two systems. It does not say `a` runs before `b`. Bevy may run them in either order, or at the same time on different threads if their parameters allow it. Your original `(move_player, animate_player)` has exactly this property, so animation sometimes reacts one frame late.

`(a, b).chain()` fixes the order. `.before(…)` and `.after(…)` express single constraints, and *system sets* let whole groups be ordered across plugins. A frame of this game has a natural pipeline: read input, decide on movement, advance movement, choose the animation, move the camera.

## Exercises

### 6.1 Extend the kettle

In the scratch crate, add a `Cooling` state that a boiled kettle enters after thirty seconds, and that returns to `Off` once the temperature falls to 20. Notice what the compiler makes you revisit when you add the variant.

### 6.2 Write the ADR

Record the movement decision in `doc/adr/` before writing code. Include what you gave up.

### 6.3 What is in front of her?

Write the pure functions first:

- From a `Facing` to a one-tile offset. This belongs in an `impl Facing` block.
- From a grid, a cell and a `Facing` to the neighbouring cell, or `None` if it is off the map or cannot be walked on.

Decide how props block movement. Is the bed part of the grid, or a separate thing the walkability check also consults? Suzanne and Cooper will need to block movement too, and they are not tiles.

**Done when:** tests cover all four edges of the map, a wall, a prop, and a free tile.

### 6.4 The movement state machine

Give a character a component that says where it is in grid terms: at rest on a cell, or part-way through a step between two cells. Then:

- At rest, with a direction held, and the neighbouring cell walkable: start a step.
- At rest, with a direction held, and the neighbour blocked: turn to face it and stay put.
- Mid-step: advance. Input cannot change a step that has started.
- On arrival: at rest again. If the key is still held, the next step should begin without a visible pause.

Make the grid state the single source of truth. The `Transform` is computed *from* it every frame, by interpolating between two cell centres. Nothing else writes to a character's `Transform`.

**Done when:** Ellie moves exactly one tile per step at a constant speed, never ends up between tiles, cannot enter walls or furniture, and turns to face an obstacle when you push against it. The walk and idle animations from chapter 3 still follow what she is doing.

<details><summary>Hint 1: shape</summary>

Two variants. The stepping variant needs to know where it came from, where it is going, and how far along it is. Compare with `Kettle::Heating`.

</details>

<details><summary>Hint 2: progress</summary>

A `Timer` has a `fraction()` method that goes from 0 to 1, and Bevy's vector types have `lerp`. Alternatively keep an `f32` and add `time.delta_secs() / seconds_per_step` to it.

</details>

<details><summary>Hint 3: she hesitates between tiles</summary>

A step usually finishes part-way through a frame. If the leftover time is thrown away and the next step only starts on the following frame, the walk stutters slightly. Either start the next step in the same frame as the arrival, or carry the leftover time into it.

</details>

### 6.5 Make the order explicit

Write down the pipeline for one frame and encode it. Decide whether you want a simple `.chain()` inside each plugin or named system sets that several plugins can join. The second scales better once dialogue and cutscenes arrive.

**Done when:** every `Update` system that reads something another system writes has a declared order relative to it.

### 6.6 Depth and feet

Two visual problems appear as soon as there is furniture:

- Ellie's sprite is centred on her position, so her *waist* is on the tile, not her feet. Sprites have an `Anchor` component that moves the pivot.
- When she stands above the desk on screen she should be drawn behind it, and when she stands below, in front. Things lower on the screen are nearer the viewer. Write a system that derives each sprite's z from its y.

**Done when:** her feet are on her tile and she passes correctly behind and in front of furniture.

### 6.7 See the collision grid

Bugs in this chapter are much easier to find when you can see what the game thinks is solid. Bevy's `Gizmos` system parameter draws immediate-mode debug shapes: `rect_2d` and `grid_2d` are the relevant methods. Draw the walkable and blocked cells, toggled with a key. The on/off flag is a good first `Resource` of your own.

**Done when:** a key shows and hides an overlay that matches where Ellie can and cannot go.

## Decisions

- **Movement style.** ADR from 6.2.
- **Where occupancy lives.** If you made a non-obvious choice in 6.3, a short ADR will save a future you from re-deriving it.

## Check yourself

<details><summary>In the <code>Kettle</code> demo, why is assigning to <code>*self</code> allowed while <code>temp</code> borrows from it?</summary>

The borrow held by `temp` ends at its last use, which is the comparison in the `if`. By the time `*self = …` runs, nothing else refers into `self`. Use `temp` *after* the assignment and you get `E0506`.

</details>

<details><summary>Why make the grid cell the truth and derive the <code>Transform</code>, instead of moving the <code>Transform</code> and working out the cell from it?</summary>

Going from floats back to a cell means rounding, and rounding at a tile boundary is where "stuck in a wall" bugs come from. With the cell as the truth, a character is never in an ambiguous place, collision is exact, and a cutscene can ask "has she arrived?" with `==`.

</details>

<details><summary>What does <code>.chain()</code> cost?</summary>

The chained systems can no longer run in parallel with each other. For a handful of gameplay systems that cost is invisible. Correct order matters far more.

</details>

## Before you move on

- [ ] An ADR records the movement style.
- [ ] Movement rules are pure functions with tests.
- [ ] Ellie cannot leave the room or walk through furniture.
- [ ] System order is explicit.
- [ ] Depth sorting and the debug overlay work.

Suggested commits: `docs(adr): grid-step movement`, `feat(movement): grid steps with collision`, `feat(debug): collision overlay`.

Next: [7. "Where are Joe and Juni?"](07-dialogue.md)
