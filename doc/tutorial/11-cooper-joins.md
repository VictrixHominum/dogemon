# 11. Cooper joined the party

**Story beat:** "At that point an animation should play with 'Cooper joined the party' and Cooper walks into the room and sits down on the floor next to Ellie." This is the last beat of Scene 1.
**Rust:** trait objects and `Box` compared with enums, why things that point at each other are awkward in Rust and what IDs do instead, `VecDeque` as a bounded history, function pointers.
**Bevy:** a resource that refers to entities, animating UI with easing, scripted movement, a follower.
**Read first:** the Book 18.2 and 15.1, and skim 15.4–15.6 to know what `Rc` and `RefCell` are. Then `examples/animation/easing_functions.rs` and `examples/ecs/relationships.rs`.

## Language you need

### Two ways to have many kinds of thing

Your cutscene steps are an enum. The other tool for "a list of different things that can all do X" is a *trait object*.

*Demo*

```rust
trait Instrument {
    fn play(&self) -> String;
}

struct Drum;

struct Flute {
    key: char,
}

impl Instrument for Drum {
    fn play(&self) -> String {
        String::from("boom")
    }
}

impl Instrument for Flute {
    fn play(&self) -> String {
        format!("toot in {}", self.key)
    }
}

enum Gadget {
    Drum,
    Flute { key: char },
}

impl Gadget {
    fn play(&self) -> String {
        match self {
            Gadget::Drum => String::from("boom"),
            Gadget::Flute { key } => format!("toot in {key}"),
        }
    }
}

fn main() {
    let band: Vec<Box<dyn Instrument>> = vec![Box::new(Drum), Box::new(Flute { key: 'C' })];
    for instrument in &band {
        println!("{}", instrument.play());
    }

    let gadgets = [Gadget::Drum, Gadget::Flute { key: 'C' }];
    for gadget in &gadgets {
        println!("{}", gadget.play());
    }
}
```

`dyn Instrument` means "some type that implements `Instrument`, decided at runtime". Such values can be different sizes, so they live behind a pointer, and `Box` is the owning pointer to the heap.

| | Enum and `match` | `Box<dyn Trait>` |
|---|---|---|
| Add a new kind | Edit the enum. The compiler lists every `match` to update. | Add a type and an `impl`. Nothing else changes. |
| Add a new operation | Write one new function. | Add a trait method. Every implementor must change. |
| The values are | Plain data. Comparable, printable, loadable from a file. | Behaviour. Hard to compare, hard to load from a file. |
| Cost | None. | A heap allocation each, and an indirect call. |

Use an enum when you own the full list of kinds, which you do for cutscene steps. Use a trait object when code you do not control must be able to add kinds. Bevy stores your systems that way: the long tail of the error in chapter 4 mentions `Box<dyn System<…>>`.

Not every trait can be used as `dyn`. A method that returns `Self`, for example, rules it out, and the compiler says so with `E0038`: the trait is not dyn compatible.

### Things that point at each other

In an object-oriented design the party has a list of members, each member has a pointer to its leader, and the leader has a pointer back to the party. In Rust every one of those arrows raises chapter 2's question: who owns this, and who may change it while others are looking?

The standard library has an answer in `Rc<RefCell<T>>`, shared ownership with borrow checks moved to runtime, and Book 15 covers it. Game code mostly uses a simpler answer: nothing points at anything. Things hold *IDs* and ask a central store when they need the real value.

*Demo*

```rust
struct MemberId(usize);

struct Choir {
    names: Vec<String>,
}

impl Choir {
    fn join(&mut self, name: &str) -> MemberId {
        self.names.push(name.to_string());
        MemberId(self.names.len() - 1)
    }

    fn name(&self, id: &MemberId) -> Option<&str> {
        self.names.get(id.0).map(String::as_str)
    }
}

fn main() {
    let mut choir = Choir { names: Vec::new() };
    let ada = choir.join("Ada");
    let grace = choir.join("Grace");
    println!("{:?} {:?}", choir.name(&ada), choir.name(&grace));
    println!("{:?}", choir.name(&MemberId(7))); // None: a stale or wrong ID is a normal case
}
```

An ID is a reference the borrow checker does not track. You can copy it freely and store it anywhere. The price is that it might no longer refer to anything, so every lookup returns an `Option` or a `Result` and you handle the miss. A Bevy `Entity` is exactly this, and the `World` is the central store. `examples/ecs/relationships.rs` shows Bevy's built-in support for components that refer to other entities.

### A bounded history

*Demo*

```rust
use std::collections::VecDeque;

fn main() {
    const KEEP: usize = 3;
    let mut trail: VecDeque<u32> = VecDeque::new();

    for step in 1..=5 {
        trail.push_back(step);
        if trail.len() > KEEP {
            trail.pop_front();
        }
    }

    println!("{trail:?}"); // [3, 4, 5]
    println!("{:?}", trail.front()); // Some(3): where the leader was KEEP steps ago
}
```

### Functions as values

*Demo*

```rust
fn ease_out_quad(t: f32) -> f32 {
    1.0 - (1.0 - t) * (1.0 - t)
}

fn lerp(from: f32, to: f32, t: f32) -> f32 {
    from + (to - from) * t
}

fn main() {
    let ease: fn(f32) -> f32 = ease_out_quad;
    let linear: fn(f32) -> f32 = |t| t;

    let t = (0.5_f32).clamp(0.0, 1.0);
    println!("{}", lerp(10.0, 20.0, ease(t))); // 17.5
    println!("{}", lerp(10.0, 20.0, linear(t))); // 15
}
```

`fn(f32) -> f32` is a *function pointer* type. Any plain function fits, and so does a closure that captures nothing. It is `Copy`, has no generics, and can be stored in a struct field or a constant. An easing function maps progress from 0 to 1 onto a curve from 0 to 1, and combined with `lerp` it turns a timer into motion that starts fast and settles. Bevy ships a full set as the `EaseFunction` enum, plotted in `examples/animation/easing_functions.rs`.

## Design notes

- **The party is a resource holding entity IDs**, in order. Joining is adding an ID and setting a flag.
- **The banner is a timed cutscene step.** Text slides or fades in, holds, and leaves. One timer drives it. The calculation from elapsed time to position and opacity is a pure function, so test it. Add a short jingle.
- **Scripted walking reuses player movement.** The movement state machine from chapter 6 should not care *why* a character wants to step left. The keyboard is one source of intent and a script is another. If your state machine reads the keyboard directly, this is the moment to separate "what this character wants to do" from "doing it".
- **A path can be a list.** For this scene Cooper walks a straight line or an L-shape, so a sequence of cells or directions written by hand is enough. Finding a path automatically is the stretch exercise.
- **"Next to Ellie" is a question for the grid.** Which neighbouring cells are free? Which one should he prefer? A pure function again.
- **Following.** With grid steps, a follower's rule is short: when the leader starts a step, step onto the cell the leader is leaving. A history of the leader's recent cells generalises this to a chain of followers, which matters if Juni joins later. Decide what happens when Ellie turns round and walks into Cooper.
- **Followers are not part of a room.** They come along through the stairs.

## Exercises

### 11.1 The band, twice

Run the demo. Then add a third instrument and a second operation, say `tune`, to both versions. Write down what you had to touch each time. Reproduce `E0038` by adding a method that returns `Self` to the trait.

### 11.2 Easing

Write three easing functions and a `tween` that takes a start, an end, a progress value and an easing function pointer. Test that every easing function maps 0 to 0 and 1 to 1, and that progress outside that range is clamped.

### 11.3 Intent

Make sure the movement state machine takes its instructions from a component that any system can write, and that the keyboard is merely the system that writes Ellie's.

**Done when:** a debug key makes the second character from chapter 4, or Suzanne, take one step, using none of the keyboard movement code.

### 11.4 Walk there

Add a cutscene step that makes a named character walk to a cell and finishes when they arrive. You have the arrival message from chapter 9.

**Done when:** a debug cutscene walks Cooper from the door to a chosen cell, with his walk animation, and the next step starts only once he is there.

### 11.5 The banner

Add a step that shows a banner with a line of text and plays a jingle.

**Done when:** "Cooper joined the party" eases in, holds long enough to read comfortably, eases out, and leaves no entities behind.

### 11.6 The party

Create the party resource. Joining it should be something a cutscene step can do.

### 11.7 Sit

Write and test the function that picks a free cell beside a character. Give Cooper a sit animation description, and a step that makes a character play a named animation.

### 11.8 Finish Scene 1

Assemble the ending: after Suzanne's offer, the banner plays, Cooper joins the party, walks in, and sits beside Ellie.

Then play the whole scene from a fresh `cargo run`, without touching any debug key: asleep, alarm, waking, the thought, down the stairs, the question mark, the knock, the door, the conversation, the banner, Cooper sitting.

**Done when:** that run works twice in a row. Then tag it: `git tag scene-1`.

### 11.9 Follow

Make party members follow Ellie when she walks, including through the stairs.

**Done when:** Cooper trails one tile behind, never ends up inside a wall or on top of Ellie, and arrives downstairs or upstairs with her.

### 11.10 Stretch: find the way

Write a breadth-first search over your grid: from a start cell and a goal cell to the list of cells between them, or `None` if there is no route. It needs a `VecDeque` for the frontier, a set of visited cells, and a map from each cell to the one it was reached from. It is pure, so test it on tiny maps written inline: an open room, a wall with a gap, a sealed room.

## Decisions

- **Party and followers:** what a party member is, and how following behaves at corners, doors and dead ends.

## Check yourself

<details><summary>Why keep cutscene steps as an enum when a <code>Box&lt;dyn Step&gt;</code> would let each step carry its own code?</summary>

You own the whole list, you want the compiler to tell you when the runner forgets a kind, and you want scripts to be data that can be written in a file. All three favour the enum. The trait object would win if steps had to be added by code outside your crate.

</details>

<details><summary>The party resource holds Cooper's <code>Entity</code>, and a bug despawns Cooper. What happens when the follower system looks him up?</summary>

The lookup returns an error value, and your code decides what to do: skip him, log it, remove him from the party. Compare that with a dangling pointer. The ID design turns a memory-safety problem into an ordinary missing-value case.

</details>

<details><summary>Can <code>let ease: fn(f32) -&gt; f32 = |t| t * strength;</code> compile, where <code>strength</code> is a local variable?</summary>

No. That closure captures `strength`, so it is not a plain function. Use `impl Fn(f32) -> f32` for a parameter, or `Box<dyn Fn(f32) -> f32>` to store it, which is the trait-object idea again.

</details>

## Before you move on

- [ ] Scene 1 plays from start to finish with no debug keys.
- [ ] The repository is tagged `scene-1`.
- [ ] Cooper follows Ellie between rooms.

Suggested commits: `feat(cutscene): walk, banner and animation steps`, `feat(party): Cooper joins and follows`, `feat(scene1): complete`.

Next: [12. Scripts as data](12-scripts-as-data.md)
