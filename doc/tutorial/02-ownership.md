# 2. Who owns Ellie?

**Story beat:** the camera follows Ellie, and the world gets a few landmarks so you can tell that it does. Every room larger than the window needs this.
**Rust:** ownership, moves, `Copy` and `Clone`, shared and exclusive borrows, the three places `mut` appears, `Deref`.
**Bevy:** `Single`, the `With` and `Without` filters, runtime error B0001.
**Read first:** the Book, chapter 4, all three sections. It is the most important chapter in the book. Then `examples/camera/2d_top_down_camera.rs`.

Ownership is the one idea that makes Rust feel different from other languages. This chapter is mostly language. The game feature at the end exists because it makes you collide with the rules in a controlled way.

## Ownership in one page

Three rules (Book 4.1): every value has exactly one owner; when the owner goes out of scope the value is dropped; assigning or passing a value *moves* it to a new owner unless its type is `Copy`.

*Demo. Type it into the scratch crate and predict the result before compiling.*

```rust
fn main() {
    let note = String::from("buy milk");
    let moved = note;
    println!("{note}"); // error[E0382]: borrow of moved value: `note`
    println!("{moved}");
}
```

After `let moved = note;` the name `note` is dead. Nothing was copied. There is still one string on the heap, and it has one owner.

Integers, floats, `bool`, `char` and tuples of those are `Copy`: assigning them duplicates the bits and both names stay valid. A type you define is `Copy` only if you say so with `#[derive(Clone, Copy)]`, and only if all its fields are.

If you do not want to give a value away, lend it. There are two kinds of loan:

- `&T`, a **shared** borrow. Any number may exist at once. Read-only.
- `&mut T`, an **exclusive** borrow. While it exists, nothing else can touch the value.

Many readers or one writer, never both. That is the whole rule.

*Demo*

```rust
fn main() {
    let mut scores = vec![3, 5, 8];
    let first = &scores[0];
    scores.push(13); // error[E0502]: cannot borrow `scores` as mutable because it is also borrowed as immutable
    println!("{first}");
}
```

This is not pedantry. `push` may move the whole vector to a bigger allocation, which would leave `first` pointing at freed memory. In C++ the equivalent code compiles and corrupts memory. Garbage-collected languages avoid the problem by never letting you hold a pointer into the buffer in the first place. Rust takes the middle path: direct pointers, checked at compile time.

A function signature tells you which of the three relationships it wants:

*Demo*

```rust
fn shout(text: &str) -> String {
    text.to_uppercase()
}

fn add_emphasis(text: &mut String) {
    text.push('!');
}

fn word_count(text: String) -> usize {
    text.split_whitespace().count()
}

fn main() {
    let mut note = String::from("buy milk");
    let loud = shout(&note); // lends it, read-only
    add_emphasis(&mut note); // lends it, exclusively
    let words = word_count(note); // gives it away
    println!("{loud} / {words} words");
    // `note` cannot be used from here on
}
```

## Where you have already met it

**`Facing` is `Copy`.** In `spawn_player` you pass `facing` to `atlas_index_for` and then use `facing` again a few lines later to build `AnimationState`. That only works because of the `Clone, Copy` in its derive list.

**Handles are moved into the sprite.** `texture` and `layout` are each used exactly once. To give a second sprite the same image you would write `texture.clone()`. That is cheap: a `Handle<Image>` is a reference-counted ID. Cloning it does not copy any pixels.

**System parameters are borrows.** `Res<Time>` is a shared borrow of the `Time` resource and `ResMut<Assets<…>>` is an exclusive one. `&Transform` and `&mut Transform` inside a `Query` are the same distinction per component. Bevy reads these declarations and runs systems in parallel whenever their borrows cannot conflict. It is the same many-readers-or-one-writer rule, applied between systems instead of between variables.

**`mut` appears in three places** and means something different in each:

| Where | Example from your code | Meaning |
|---|---|---|
| On a `let` | `let mut direction = Vec2::ZERO;` | This *binding* may be reassigned or mutated. |
| On a parameter | `mut commands: Commands` | The same thing. A parameter is a binding. Needed because `spawn` borrows `commands` exclusively. |
| In a type | `&mut Transform` | An exclusive *borrow*. This is part of the type. |

**`Deref` is why `timer.tick(…)` works.** `timer` in `animate_player` is not a `Timer`. It is a smart pointer to your `AnimationTimer`, which wraps a `Timer`. Method calls look through such wrappers automatically when the wrapper implements `Deref`. Here is what `#[derive(Deref, DerefMut)]` writes for you, on a type that has nothing to do with the game:

*Demo*

```rust
use std::ops::{Deref, DerefMut};

struct Stopwatch {
    elapsed: f32,
}

impl Stopwatch {
    fn tick(&mut self, dt: f32) {
        self.elapsed += dt;
    }
}

struct LapTimer(Stopwatch);

impl Deref for LapTimer {
    type Target = Stopwatch;
    fn deref(&self) -> &Stopwatch {
        &self.0
    }
}

impl DerefMut for LapTimer {
    fn deref_mut(&mut self) -> &mut Stopwatch {
        &mut self.0
    }
}

fn main() {
    let mut lap = LapTimer(Stopwatch { elapsed: 0.0 });
    lap.tick(0.5); // found through DerefMut; the long form is lap.0.tick(0.5)
    println!("{}", lap.elapsed);
}
```

The same mechanism is why `transform.translation.x += …` works on the `Mut<Transform>` a query gives you, and why a `&String` can be passed where a `&str` is expected. Book 15.2 has the full story.

## Exercises

### 2.1 Run the demos

Type each demo above into its own file in the scratch crate. For the two that fail, read the complete error. Then make each compile in two different ways, for example with `.clone()` and by reordering lines, and say what each fix costs.

### 2.2 Take `Copy` away from `Facing`

Change the derive to `#[derive(Component, Debug, Clone, PartialEq, Eq)]`. Predict where it breaks, then run `cargo check`.

You should get five errors: one `E0382` (use of moved value) in `spawn_player` and four `E0507` (cannot move out of dereference of `Mut<'_, AnimationState>`) in `animate_player`. Read both kinds. The second says: you have a *borrow* of the animation state, and a borrow does not let you take one of its fields away with you.

Now fix all five **without** restoring `Copy`. Try it twice: once by cloning at the call sites, once by changing the helper functions to borrow their argument. Then put `Copy` back.

**Done when:** you can state a rule of thumb for when a type of yours should be `Copy`.

<details><summary>A reasonable rule of thumb</summary>

Small, plain data with no heap allocation, where copying costs about the same as passing a reference: a direction, a grid coordinate, an ID. Not anything that owns a `String`, a `Vec` or a handle. `Copy` is also a promise to users of the type, so it is easier to add later than to remove.

</details>

### 2.3 Take `Deref` away from `AnimationTimer`

Change its derive to just `#[derive(Component)]`. You should get five `E0599` errors, each saying a method was not found on `Mut<'_, AnimationTimer>`. Fix them without restoring the derive, then restore it.

**Done when:** you can explain what `.0` is doing in your fix.

### 2.4 Give the world some landmarks

With a white void behind her, Ellie looks the same whether or not the camera moves. Spawn a handful of coloured rectangles at fixed positions. `Sprite::from_color` takes a colour and a size.

Ellie and a rectangle will overlap sooner or later. Find out what decides which is drawn on top, and make sure Ellie wins.

**Done when:** there are at least three landmarks and Ellie walks in front of them.

<details><summary>Hint</summary>

Look at the third component of the `Vec3` in a `Transform`. In 2D it has no visual depth, but it is not ignored.

</details>

### 2.5 The camera follows Ellie

Write a system that, every frame, sets the camera's x and y to Ellie's. Two things to expect on the way:

1. If the system lives outside `player.rs`, you get `E0603`: `Player` is private. Decide where the system belongs and what needs to become `pub`. Chapter 4 returns to this.
2. The obvious version has one parameter that reads Ellie's `Transform` and another that writes the camera's `Transform`. It compiles. Then the game panics as soon as it starts:

*Runtime panic*

```text
error[B0001]: … accesses component(s) … in a way that conflicts with a previous system parameter.
Consider using `Without<T>` to create disjoint Queries or merging conflicting Queries into a `ParamSet`.
See: https://bevy.org/learn/errors/b0001
```

This is `E0502` again, wearing a different coat. One parameter wants `&Transform`, another wants `&mut Transform`, and as far as Bevy can tell they could be the same entity. The compiler cannot check this because which entity has which components is only known while the game runs, so Bevy checks when the system is first set up. Your job is to *prove* the two sets of entities never overlap.

**Done when:** Ellie stays in the centre of the window, the landmarks slide past, and there is no panic.

<details><summary>Hint 1</summary>

Nothing in the type system stops one entity from being both the player and a camera. Add filters that rule it out.

</details>

<details><summary>Hint 2</summary>

`examples/camera/2d_top_down_camera.rs` has a system called `update_camera`. Look at its two parameters, in particular the filters. It also uses `Single` instead of `Query`, which is the tidy way to say "there is exactly one of these".

</details>

### 2.6 Stretch: a camera with some give

The same example moves the camera smoothly towards the player instead of snapping. Read how it does that and apply it.

## Check yourself

<details><summary>Why is <code>let b = a;</code> a copy when <code>a</code> is an <code>i32</code> but a move when it is a <code>String</code>?</summary>

`i32` implements `Copy`: the whole value is a few bytes on the stack. A `String` owns a heap buffer. Duplicating that implicitly would be an invisible allocation, and having two owners of one buffer would mean freeing it twice. So Rust moves by default and makes you write `.clone()` when you want a real duplicate.

</details>

<details><summary>Your camera system never touches Ellie's transform through the mutable parameter. Why did Bevy still refuse?</summary>

Bevy checks what the parameters *could* access, not what the body happens to do, exactly as the borrow checker judges a function by its signature. That is what makes it safe to schedule systems in parallel without looking inside them.

</details>

<details><summary>After <code>let a = texture.clone();</code> how many images are in memory?</summary>

One. Two handles point at it. The image is freed when the last strong handle is dropped.

</details>

## Before you move on

- [ ] You have produced `E0382`, `E0502`, `E0507` and `E0599` on purpose and fixed each.
- [ ] You have seen B0001 and fixed it.
- [ ] The camera follows Ellie.
- [ ] You can explain the three places `mut` appears.

Suggested commit: `feat(camera): follow the player`.

Next: [3. Animations as data](03-animations-as-data.md)
