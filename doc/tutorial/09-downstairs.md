# 9. Down the stairs

**Story beat:** "…and then heads down the stairs to say good morning to them. When she gets downstairs there is still nobody there." A second room, a way between the two, and a world that remembers what has already happened.
**Rust:** `HashMap` and `HashSet`, what `Hash` and `Eq` are for, generic functions and types with trait bounds, `where` clauses.
**Bevy:** tearing a room down and building another, state-scoped entities, generic systems, fades.
**Read first:** the Book 8.3, and 10.1–10.2 again now that you have used generics for a while. Then `examples/ecs/state_scoped.rs`, `examples/ecs/generic_system.rs` and `examples/state/sub_states.rs`.

## Language you need

### Maps and sets

*Demo*

```rust
use std::collections::{HashMap, HashSet};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
enum Shelf {
    Fiction,
    Cookery,
    Maps,
}

fn main() {
    let mut stock: HashMap<Shelf, Vec<&str>> = HashMap::new();
    stock.insert(Shelf::Cookery, vec!["Soup"]);
    stock.entry(Shelf::Maps).or_default().push("Atlas");
    stock.entry(Shelf::Cookery).or_default().push("Bread");

    println!("{:?}", stock.get(&Shelf::Cookery)); // Some(["Soup", "Bread"])
    println!("{:?}", stock.get(&Shelf::Fiction)); // None

    let mut visited: HashSet<Shelf> = HashSet::new();
    println!("{}", visited.insert(Shelf::Maps)); // true: it was new
    println!("{}", visited.insert(Shelf::Maps)); // false: already there
}
```

- A key type must implement `Hash` and `Eq`. For your own types that is a derive. Leave `Hash` off and the error is `E0599`: the method `insert` exists, *but its trait bounds were not satisfied*. Read the notes under it and it names the missing trait.
- `get` returns `Option<&V>`. A key that is not there is a normal outcome and the type says so.
- `entry(key).or_default()` means "the value for this key, creating an empty one first if needed". It replaces the check-then-insert dance from other languages with one lookup.
- `HashSet::insert` returns whether the value was new. That one call both asks "has this happened before?" and records that it has.

### Generics with bounds

*Demo*

```rust
use std::fmt::Debug;

fn largest<T: PartialOrd + Copy>(items: &[T]) -> Option<T> {
    let mut rest = items.iter().copied();
    let mut best = rest.next()?;
    for item in rest {
        if item > best {
            best = item;
        }
    }
    Some(best)
}

struct Labelled<T> {
    label: String,
    value: T,
}

impl<T: Debug> Labelled<T> {
    fn show(&self) -> String {
        format!("{} = {:?}", self.label, self.value)
    }
}

fn describe_all<T>(items: &[T]) -> Vec<String>
where
    T: Debug,
{
    items.iter().map(|item| format!("{item:?}")).collect()
}

fn main() {
    println!("{:?}", largest(&[3, 9, 4]));
    println!("{:?}", largest(&[0.5, -1.0]));
    let l = Labelled { label: String::from("answer"), value: 42 };
    println!("{}", l.show());
    println!("{:?}", describe_all(&['a', 'b']));
}
```

- `T: PartialOrd + Copy` reads "any type that can be compared and copied". The body may use exactly what the bounds promise and nothing more. Delete `+ Copy` and the compiler points at `.copied()`.
- `impl<T: Debug> Labelled<T>` adds methods only for those `T` that satisfy the bound.
- `where` is the same thing written after the signature. Use it when the bounds get long.
- The compiler generates a separate copy of a generic function for each concrete type it is used with. There is no runtime cost and no boxing.

`examples/ecs/generic_system.rs` applies this to Bevy: `fn cleanup_system<T: Component>(…)` is one function, registered once for each marker type with a turbofish.

## Design notes

- **Rooms need names.** An enum of room identifiers, small and `Copy`, usable as a map key.
- **`match` or `HashMap` for room definitions?** A function that `match`es on the room enum and returns its map text and contents cannot forget a room: add a variant and it stops compiling. A `HashMap` from room to definition can be missing an entry, and you find out at runtime with a `None`. While rooms are written in code, `match` is the stronger choice. The map becomes right in chapter 12, when rooms come from files and the set of keys is no longer known to the compiler.
- **Where maps do earn their place now.** "Which entity is standing on this cell?" is a `HashMap` from your cell type to `Entity`. It answers the blocking question from chapter 6 for things that are not tiles, and chapter 10's "what is in front of Ellie?". "Which cells lead somewhere?" is another, from cell to destination.
- **What belongs to a room?** When Ellie leaves, the tiles, furniture and anyone standing in the room must go. Ellie, the camera and the UI must stay. You need a way to mark the first group. Two routes: a marker component with a generic despawn system, or making the current room a state and tagging entities with `DespawnOnExit`. Read both examples before choosing.
- **An exit knows where it leads.** Destination room, the cell to arrive on, and the direction to face on arrival.
- **Grid steps give you a moment of arrival.** With free movement, "she has reached the stairs" is fuzzy. With steps, the movement system knows the exact frame on which a character comes to rest on a cell. Announce it, and let the room logic react.
- **The world must remember.** Walk downstairs and back up. Does the opening cutscene play again? Is Ellie back in bed? Rebuilding a room from its definition resets it, so facts that should persist have to live outside the room: a set of things that have happened, checked when the room is built.

## Exercises

### 9.1 Scratch practice

- Count how many times each word appears in a sentence, using `entry`.
- Reproduce the missing-`Hash` error and read all of it.
- Write `smallest`, the mirror of `largest`, and then one generic function that takes a closure deciding which of two items wins. Chapter 10 explains the closure parameter; see how far the compiler's suggestions get you now.

### 9.2 A second room

Give rooms identity and make the downstairs room as a second map, drawn in Tiled if you have done chapter 5b. The outline only requires that it has the bottom of the staircase and a front door, and that it is empty of people.

**Done when:** a test parses both maps, and a debug key can switch which one is drawn at startup.

### 9.3 Announce arrivals

Make the movement code report, as a message, the moment a character comes to rest on a cell: who, and where.

**Done when:** a temporary system logs every arrival, and the log shows exactly one line per step.

### 9.4 Take the stairs

Mark the staircase cells as exits. When Ellie arrives on one, tear down the current room, build the destination, and place her on the arrival cell with the right facing.

**Done when:** she can go down and come back up, repeatedly, and each time arrives beside the stairs facing away from them.

<details><summary>Hint: she bounces between rooms forever</summary>

If the arrival cell is itself an exit, arriving triggers the exit again. Either the arrival cell is the neighbour of the stairs, or placing a character directly on a cell does not count as arriving by a step. Decide which, and write it down.

</details>

### 9.5 Prove nothing leaks

Add a debug log of the total number of entities. Go up and down the stairs ten times. The number in each room must be the same on the tenth visit as on the first.

**Done when:** it is, and you can explain which mechanism removes the old room.

### 9.6 Fade

A hard cut between rooms is jarring. Fade to black, switch, fade back. A full-screen UI node whose background colour alpha follows a timer will do it.

Then notice what a fade is: something that takes time, during which the player has no control, followed by a change to the world, followed by something else that takes time. Can your cutscene runner from chapter 8 express a room change as three steps? If it can, it is pulling its weight. If it cannot, what is missing?

**Done when:** room changes fade, and no input gets through during the fade.

### 9.7 Remember what happened

Introduce the set of things that have happened. Use it so that the opening plays once only and the bed stays empty afterwards, however many times Ellie climbs the stairs.

**Done when:** after the opening, returning to the bedroom shows an empty bed and no cutscene.

### 9.8 Stretch: the camera and the room

When a room is smaller than the window, centre it. When it is larger, follow Ellie but stop at the room's edges so the camera never shows the void outside.

## Decisions

- **How rooms are loaded and unloaded**, including what counts as belonging to a room.
- **Where persistent story state lives.** This one will matter in every later scene.

## Check yourself

<details><summary>Why does <code>stock.get(&amp;Shelf::Fiction)</code> take a reference?</summary>

Looking something up should not consume the key. `get` borrows it for the duration of the lookup. `insert` takes the key by value because the map needs to keep it.

</details>

<details><summary>What does deriving <code>Hash</code> on your cell type commit you to?</summary>

Two cells that compare equal must hash equally. The derives guarantee that as long as both are derived from the same fields. The thing to avoid is a hand-written `PartialEq` that disagrees with a derived `Hash`.

</details>

<details><summary>You registered <code>cleanup::&lt;RoomEntity&gt;</code>. Is <code>cleanup</code> one system or several?</summary>

One function in your source, and one compiled system for each type you register it with. Each registration is independent, with its own query.

</details>

## Before you move on

- [ ] Two rooms, with stairs that work in both directions.
- [ ] Entity counts are stable across room changes.
- [ ] Room changes fade.
- [ ] The opening plays once and its effects persist.

Suggested commits: `feat(rooms): downstairs and exits`, `feat(rooms): fade transition`, `feat(story): persistent flags`.

Next: [10. A knock at the door](10-a-knock-at-the-door.md)
