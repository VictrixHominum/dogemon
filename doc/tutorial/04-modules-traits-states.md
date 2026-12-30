# 4. Growing the project

**Story beat:** a second character stands on screen and animates without being controlled, and the game gains a notion of who is in control right now. Both are groundwork: Suzanne and Cooper need the first, and every cutscene and conversation needs the second.
**Rust:** modules, paths and visibility; traits; generics and trait bounds; the turbofish.
**Bevy:** one plugin per feature, generic systems, `States`.
**Read first:** the Book, chapter 7 (all), 10.1 and 10.2. Then `examples/app/plugin.rs`, `examples/ecs/generic_system.rs` and `examples/state/states.rs`.

`player.rs` now contains two things that are only neighbours by accident: how Ellie is controlled, and how any sprite animates. This chapter separates them and explains the language features that make the separation possible.

## Language you need

### Modules and privacy

*Demo*

```rust
mod kitchen {
    pub struct Order {
        pub table: u8,
        notes: String,
    }

    impl Order {
        pub fn new(table: u8) -> Self {
            Self { table, notes: String::new() }
        }

        pub fn add_note(&mut self, note: &str) {
            self.notes.push_str(note);
        }
    }

    pub(crate) fn ticket(order: &Order) -> String {
        format!("table {}: {}", order.table, secret_sauce(&order.notes))
    }

    fn secret_sauce(notes: &str) -> String {
        notes.to_uppercase()
    }
}

use kitchen::Order;

fn main() {
    let mut order = Order::new(4);
    order.add_note("no onions");
    println!("{}", kitchen::ticket(&order));
}
```

The rules, all visible in that demo:

- Everything is private to its module unless marked otherwise. `secret_sauce` cannot be called from `main` (`E0603`).
- A struct being `pub` does not make its fields `pub`. `order.notes` from outside is `E0616`, and writing `Order { table: 4, notes: … }` outside the module is `E0451`. A private field is how a type forces everyone to go through its constructor.
- `pub(crate)` means visible anywhere in this crate but not outside it. In a binary crate like yours it is equivalent in effect to `pub`. Pick one and be consistent.
- A child module can see private items of its ancestors. That is why `use super::*;` in your `tests` module can reach private functions.
- `mod kitchen;` with a semicolon means "the body is in `kitchen.rs`". A module with children of its own gets a directory: `kitchen.rs` plus `kitchen/prep.rs`.

Try each of the three errors in the scratch crate.

### Traits

A trait is a named set of methods that a type can promise to provide. You have been implementing one since your first commit: `impl Plugin for PlayerPlugin`.

*Demo*

```rust
trait Describe {
    fn name(&self) -> String;

    fn describe(&self) -> String {
        format!("This is {}.", self.name())
    }
}

struct Kettle;

struct Toaster {
    slots: u8,
}

impl Describe for Kettle {
    fn name(&self) -> String {
        String::from("a kettle")
    }
}

impl Describe for Toaster {
    fn name(&self) -> String {
        format!("a {}-slot toaster", self.slots)
    }

    fn describe(&self) -> String {
        format!("Careful, {} gets hot.", self.name())
    }
}

fn announce<T: Describe>(item: &T) -> String {
    item.describe()
}

fn main() {
    println!("{}", announce(&Kettle));
    println!("{}", announce(&Toaster { slots: 2 }));
}
```

- `name` is required. `describe` has a default body that implementors may override.
- `announce<T: Describe>` is a *generic* function with a *trait bound*: it works for any type `T`, as long as `T` implements `Describe`. `fn announce(item: &impl Describe)` is a shorter spelling of the same thing.
- `#[derive(Debug)]` and friends are the compiler writing an `impl` block like these for you.

There is no inheritance in Rust. Shared behaviour comes from traits, and shared data comes from putting one struct inside another. Bevy's whole design follows from that: instead of a `Character` base class, an entity *has* a sprite, *has* an animation, and may or may not *have* a `Player` marker.

### Generics and the turbofish

Usually the compiler infers a generic type from the arguments. When no argument carries the type, you supply it with `::<…>`:

*Demo*

```rust
fn main() {
    let a = "42".parse::<u32>().unwrap();
    let b: u32 = "42".parse().unwrap();
    let evens = (1..=6).filter(|n| n % 2 == 0).collect::<Vec<u32>>();
    let empty = Vec::<u8>::new();
    println!("{a} {b} {evens:?} {empty:?}");
}
```

You will write `app.init_state::<SomeState>()` in exercise 4.5 for exactly this reason: the method takes no argument that could tell it which type you mean.

### How can a plain function be a plugin, or a system?

A trait can be implemented for every type that meets some condition, all at once. Closures and functions are types too.

*Demo*

```rust
trait Greeter {
    fn greet(&self) -> String;
}

impl<F: Fn() -> String> Greeter for F {
    fn greet(&self) -> String {
        self()
    }
}

fn hello() -> String {
    String::from("hello")
}

fn run(greeter: impl Greeter) -> String {
    greeter.greet()
}

fn main() {
    println!("{}", run(hello));
    println!("{}", run(|| String::from("hi")));
}
```

Bevy does exactly this. Its source contains the line `impl<T: Fn(&mut App) + Send + Sync + 'static> Plugin for T`, which is why `add_plugins` accepts either a struct that implements `Plugin` or a bare function taking `&mut App`. Systems work the same way, with a more elaborate condition: a function is a system if every one of its parameters is a type Bevy knows how to supply.

That explains the most intimidating error you will meet in Bevy. Here it is, produced by changing `time: Res<Time>` to `time: Time` in your `move_player`:

*Compiler*

```text
error[E0277]: `(fn(Res<'a, ButtonInput<KeyCode>>, Time, _) {move_player}, _)` does not describe a valid system configuration
   --> src/player.rs:182:34
    |
182 |             .add_systems(Update, (move_player, animate_player));
    |              -----------         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ invalid system configuration
```

Twenty more lines follow about `IntoScheduleConfigs`. Ignore them. The error is reported where the system is *registered*, not where it is defined, and the first line prints the function's parameter list. Read along it until you find the parameter that is not wrapped in something Bevy provides. Here it is the bare `Time`.

### What `States` asks of your type

Bevy's definition is `pub trait States: 'static + Send + Sync + Clone + PartialEq + Eq + Hash + Debug`. The list after the colon is a set of *supertraits*: to implement `States` a type must implement all of them. So a state enum carries a long derive list, and each entry is there because that line demands it. `init_state` additionally needs a starting value, which `Default` provides.

## Exercises

### 4.1 Split `player.rs`

Decide which modules the project should have now. At minimum, "how a sprite animates" and "how Ellie is controlled" are different subjects. The camera system from chapter 2 may want a home of its own too.

Move the code and let the compiler guide you. You will see `E0603` (private item), `E0616` (private field) and `E0412`, `E0425` or `E0433` (a name was not found, usually because of a missing `use`). For each one, choose deliberately between making the item visible and moving the code that needs it.

**Done when:** `main.rs` contains no logic other than building the `App` and adding plugins, each module has its own plugin, tests have moved alongside the functions they test, and `cargo clippy` is clean.

### 4.2 Animation that does not know about the player

Your animation system probably still says `With<Player>` and assumes there is exactly one match. Change it to animate *every* entity that has your animation components. Movement code should only record what Ellie is doing, by writing to a component, and the animation system should react to that data.

Then prove it works: spawn a second character from the same sprite sheet at a different position, without the `Player` marker.

**Done when:** two characters are on screen, both idle-animate, and only one responds to the keyboard.

<details><summary>Hint</summary>

A `Query` can be looped over with `for`. `execute_animations` in `examples/2d/sprite_animation.rs` shows the shape. Two sprites sharing one image is where cloning a handle, from chapter 2, becomes real.

</details>

### 4.3 A plugin is just a function, if you like

Rewrite one of your plugins as a plain `fn name(app: &mut App)` and register it with `add_plugins(name)`. Convince yourself from the `Greeter` demo why that compiles. Keep whichever style you prefer.

### 4.4 Provoke the system error

Make the `time: Time` change shown above in one of your systems. Find the offending parameter from the error's first line alone. Restore it. Next time this error appears unannounced you will know where to look.

Two related ones worth triggering now: pass a struct with no `#[derive(Component)]` to `commands.spawn` (the message is `… is not a Bundle`), and leave `Hash` off your state enum in the next exercise.

### 4.5 Who is in control?

Define a state enum for the game with at least two variants: the player has control, and something else does. Register it, and make the keyboard movement system run only when the player has control. Add a temporary debug key that switches between them.

`examples/state/states.rs` shows every piece: the derive list, `init_state`, `run_if(in_state(…))`, `NextState`, and logging transitions with `log_transitions` (which needs the `bevy_dev_tools` feature, part of `bevy/dev` from chapter 0).

Before you test it, predict what Ellie looks like if you take control away while she is mid-stride. Then look.

**Done when:** movement only works in the right state, transitions are logged, and Ellie ends up idle whenever control is taken away.

<details><summary>What you probably saw, and why</summary>

She walks on the spot forever. The movement system was the only thing that ever recorded "not moving", and it is no longer running. Fixing this properly means deciding which system is responsible for that fact. `OnExit` and `OnEnter` schedules are one tool; changing which part of the movement system is gated is another.

</details>

### 4.6 Write two ADRs

You committed to recording architectural decisions in `doc/adr/`, and so far only the decision to do so is recorded. Two are now overdue:

- **0001: Use the Bevy engine.** Your README gives the reason in one sentence. An ADR gives it room: what you looked at, what you chose, and what that costs. The engine's fast release cadence and its breaking changes belong under Consequences.
- **0002: Module and plugin structure.** What you decided in 4.1 and why.

Later chapters end with a *Decisions* section naming ADRs worth writing. They are prompts, not requirements.

## Check yourself

<details><summary>What is the difference between <code>fn f&lt;T: Describe&gt;(x: &amp;T)</code> and <code>fn f(x: &amp;impl Describe)</code>?</summary>

Nothing in what they accept. The first gives the type a name, which you need if two parameters must be the *same* type, or if a caller should be able to write `f::<Kettle>(…)`.

</details>

<details><summary>Why does a state enum need <code>Hash</code> and <code>Eq</code>?</summary>

Because the `States` trait lists them as supertraits, and it does that because Bevy uses state values as keys: `OnEnter(GameState::Something)` is looked up by value.

</details>

<details><summary>Your animation system now loops over a query. What happens when zero entities match?</summary>

The loop body never runs. That is the behaviour you want, and it is also why a typo in a filter produces a system that silently does nothing. When something that should happen does not, check that the query matches anything at all.

</details>

## Before you move on

- [ ] `main.rs` only wires plugins together.
- [ ] A second, uncontrolled character animates.
- [ ] A state decides whether the keyboard moves Ellie.
- [ ] ADRs 0001 and 0002 exist.

Suggested commits: `refactor: split animation and player into plugins`, `feat(state): add game state`, `docs(adr): record engine and structure decisions`.

Next: [5. A room made of tiles](05-the-bedroom.md)
