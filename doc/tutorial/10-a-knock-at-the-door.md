# 10. A knock at the door

**Story beat:** "A question mark appears above her head. Just then there is a knock at the door". Ellie answers it and finds her mum, Suzanne, with her dog Cooper, and in the conversation that follows Suzanne offers to lend her Cooper.
**Rust:** closures in depth: what they capture, `move`, and the `Fn`, `FnMut` and `FnOnce` traits; searching with iterators; why a list of floats will not sort without help.
**Bevy:** parent and child entities, events and observers, interacting with things in the world.
**Read first:** the Book 13.1 and 13.2. Then `examples/ecs/hierarchy.rs`, `examples/ecs/observers.rs` and `examples/2d/text2d.rs`.

By now most of the machinery exists: rooms, movement, dialogue, cutscenes, flags. This chapter is mostly about *using* it, with two additions: things that sit on top of other things, and things that react when the player pokes them.

## Language you need

### What a closure captures

You have been writing closures since chapter 5. Here is what they are.

*Demo*

```rust
fn apply_twice(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(f(x))
}

fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n
}

fn run_once(f: impl FnOnce() -> String) -> String {
    f()
}

fn main() {
    let mut count = 0;
    let mut bump = || count += 1; // borrows `count` mutably
    bump();
    bump();
    println!("{count}");

    let name = String::from("Ada");
    let greet = move || format!("hi {name}"); // takes ownership of `name`
    println!("{} {}", greet(), greet());

    println!("{}", apply_twice(|x| x * 3, 2));
    println!("{}", apply_twice(make_adder(5), 1));

    let parcel = String::from("fragile");
    println!("{}", run_once(move || parcel)); // gives `parcel` away when called
}
```

A closure is an anonymous struct holding whatever it uses from its surroundings, plus a function. How it holds those things is chapter 2 again:

| The body… | The closure captures by… | It implements |
|---|---|---|
| only reads its captures | shared borrow | `Fn`, `FnMut`, `FnOnce` |
| mutates a capture | exclusive borrow | `FnMut`, `FnOnce` |
| gives a capture away | value | `FnOnce` only |

`move` forces capture by value. `make_adder` needs it because `n` stops existing when the function returns, so a closure that merely borrowed `n` would dangle. Without `move` you get `E0373`: closure may outlive the current function.

When you *accept* a closure, ask for the least you need. `impl FnOnce` accepts any closure. `impl Fn` accepts only those that can be called repeatedly without changing anything.

Bevy takes closures in many places: as run conditions, as whole systems (`examples/ecs/system_closure.rs`), and as observers, which this chapter uses.

### Searching

*Demo*

```rust
fn main() {
    let names = ["desk", "door", "bed"];
    let distances = [2.5_f32, 0.5, 1.5];

    println!("{:?}", names.iter().find(|n| n.starts_with('d'))); // Some("desk")
    println!("{:?}", names.iter().position(|n| *n == "bed")); // Some(2)
    println!("{}", names.iter().any(|n| n.len() > 3)); // true

    let nearest = names
        .iter()
        .zip(distances)
        .min_by(|a, b| a.1.total_cmp(&b.1))
        .map(|(name, _)| *name);
    println!("{nearest:?}"); // Some("door")
}
```

`find`, `position`, `any` and `all` stop as soon as they know the answer. `zip` pairs two iterators up. `min_by` takes a closure that compares two items.

### Why not just `.min()`?

*Demo*

```rust
fn main() {
    let distances = [2.5_f32, 0.5, 1.5];
    let nearest = distances.iter().min(); // error[E0277]: the trait bound `f32: Ord` is not satisfied
    println!("{nearest:?}");
}
```

`Ord` means a total order: any two values compare as less, equal or greater. Floating point has `NaN`, which is not equal to anything, itself included. So floats implement only `PartialOrd`, and `min`, `max` and `sort` refuse them. `total_cmp` is a method on floats that defines a full ordering, and `min_by` and `sort_by` let you supply it. Most languages hide this wrinkle. Rust makes you look at it once.

## Design notes

- **The question mark is a child of Ellie.** A child entity's `Transform` is relative to its parent, so "above her head" is a fixed offset, and it moves with her and vanishes with her. `examples/ecs/hierarchy.rs` shows several ways to spawn children. `Text2d` draws text in the world as opposed to in the UI.
- **Scripts need to say who.** A cutscene step such as "show a question mark over Ellie" or "Suzanne says…" has to refer to a character, but entity IDs do not exist when you write the script. Give characters a name the script can use, such as an enum stored in a component, and let the Bevy layer find the entity that carries that name.
- **"The first time she arrives downstairs" is three things you already have:** an arrival message, a room, and a flag.
- **The knock ends the cutscene.** The outline has Ellie *go* to answer the door, so the player walks there. What the knock changes is what the door does when she reaches it. That is another flag.
- **Interaction is a lookup followed by an event.** Pressing the action key asks what is on the cell in front of Ellie, using the cell-to-entity map from chapter 9. If something is there, tell *that entity* it was interacted with. An *entity event* with an *observer* attached to the door, the clock or the computer is the natural fit: each thing carries its own reaction.
- **Messages or observers?** A message is a note left in a queue for systems to read on their next run. An observer is a function that runs immediately when an event is triggered, optionally only for one entity. Use messages for "this happened, whoever cares may react when convenient". Use observers for "this happened *to that thing*, and it should respond".
- **People stand on cells too.** Suzanne and Cooper block movement and can be interacted with, through the same map as the furniture.
- **Art.** Any character sheet in the same layout as Ellie's works with your existing animation descriptions unchanged. That is the payoff from chapter 3. Cooper will have a different sheet with a different layout and probably a different frame size. Check now that your animation types can describe it. He needs to walk in four directions and to sit.

## Exercises

### 10.1 Scratch practice

- Write a function that takes a number of attempts and a closure returning `bool`, and calls the closure until it returns `true` or the attempts run out. Which of the three closure traits should it ask for? Test it with a closure that counts its own calls.
- Reproduce `E0373` by deleting `move` from `make_adder`.
- Given a list of `(name, distance)` pairs, sort it by distance. Reproduce the `Ord` error first, then fix it.

### 10.2 Name the cast

Give characters an identity that scripts can use and write the lookup from that identity to an entity. Extend the speaker field from chapter 7 to use it, so a line of dialogue and a cutscene step refer to a character in the same way.

**Done when:** a cutscene step can say "this character" without any entity ID appearing in the script.

### 10.3 An emote step

Add a cutscene step that shows a symbol above a character for a short time and then removes it.

**Done when:** a debug cutscene puts a question mark over Ellie, it follows her if she is moved while it is showing, and it is gone afterwards with nothing left behind. Use the entity count from chapter 9 to check.

### 10.4 Nobody is home

The first time Ellie arrives downstairs: a short pause, the question mark, then a knock at the door, then control returns to the player. It must happen once only.

**Done when:** it plays on first arrival, not on later ones, and a flag records that the knock has happened.

### 10.5 The action key

Implement interaction. Test it upstairs by giving the clock and the computer a line of text each when Ellie faces them and presses the key.

**Done when:** facing an object and pressing the key triggers that object's own reaction, facing nothing does nothing, and the key is ignored during cutscenes and conversations.

<details><summary>Hint</summary>

`examples/ecs/observers.rs` defines an `EntityEvent`, triggers it for one entity with `commands.trigger`, and attaches a closure to a specific entity with `.observe(…)`. Those three pieces are the whole mechanism.

</details>

### 10.6 Answer the door

Before the knock, the door has nothing much to say. After it, interacting with the door starts the scene from the outline: Suzanne and Cooper are there, Ellie asks why, Suzanne explains, Ellie says she is worried about Joe and Juni, and Suzanne offers to lend her Cooper.

Write the lines yourself. They are the first words anyone speaks to Ellie in the game.

**Done when:** the whole exchange plays, both visitors are visible and animating, each line shows the right speaker, and the scene can only be triggered once.

### 10.7 Stretch: look at me when I am talking to you

When Ellie interacts with a character, that character turns to face her. The core is a pure function from two cells to a `Facing`. Test it, including the case where they are not adjacent.

## Decisions

- **How scripts refer to characters.**
- **When to use a message and when an observer.** A two-line rule of your own is enough, as long as it is written down.

## Check yourself

<details><summary>Which traits does <code>|| count += 1</code> implement?</summary>

`FnMut` and `FnOnce`. It mutates something it captured, so it cannot be `Fn`. That is also why the variable holding it has to be declared `mut`: calling it changes its captured state.

</details>

<details><summary>In the demo, <code>greet</code> is called twice even though it was created with <code>move</code>. Why is that allowed?</summary>

`move` decides how the closure *captures*: it owns `name`. What it may be called as depends on what the *body* does with the capture. The body only reads `name` to format it, so the closure is still `Fn`. The closure passed to `run_once` returns its capture, which consumes it, so that one is `FnOnce` only.

</details>

<details><summary>Why is an observer on the door entity better than one system with a <code>match</code> over everything interactable?</summary>

The `match` has to know about every interactable thing in the game and grows with each one. With observers, what a thing does lives next to where the thing is spawned, and adding a new one touches nothing else. The cost is that the behaviour is spread out, so it is harder to see all of it at once.

</details>

## Before you move on

- [ ] Characters can be named in scripts.
- [ ] The question mark and the knock play once on first arrival downstairs.
- [ ] The action key works on furniture, the door and people.
- [ ] The conversation with Suzanne plays in full.

Suggested commits: `feat(cutscene): emotes and actors`, `feat(interaction): action key`, `feat(scene1): Suzanne at the door`.

Next: [11. Cooper joined the party](11-cooper-joins.md)
