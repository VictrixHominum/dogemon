# Appendix: a field guide to the errors you will meet

Every code and message below was produced with your toolchain (rustc 1.99.1, Bevy 0.20.1) while this tutorial was written, either from a ten-line demo or from a deliberate change to a copy of your `player.rs`. The last column says which chapter first makes you provoke it; blank means you will only meet it by accident.

## How to read an error

*Compiler*

```text
error[E0502]: cannot borrow `scores` as mutable because it is also borrowed as immutable
 --> src/bin/borrow.rs:4:5
  |
3 |     let first = &scores[0];
  |                  ------ immutable borrow occurs here
4 |     scores.push(13);
  |     ^^^^^^^^^^^^^^^ mutable borrow occurs here
5 |     println!("{first}");
  |                ----- immutable borrow later used here
```

- **The code** in brackets is the thing to look up: `rustc --explain E0502`, or `rustup doc --error-codes`.
- **The first line** is the summary. Read it literally.
- **`^^^`** marks the place the compiler is complaining about. **`---`** marks other places that are part of the story. Read them in line order and they usually narrate the problem: borrowed here, changed here, used again here.
- **`help:` and `note:` lines** often contain the fix. Read them before changing anything.
- **Fix the first error first.** Later ones are often consequences.

RustRover offers quick-fixes for many of these. While you are learning, read the error and decide on the fix yourself before accepting one.

## Ownership and borrowing

| Code | Says | Means | Usual ways out | Chapter |
|---|---|---|---|---|
| `E0382` | borrow of moved value / use of moved value | You used a name after its value was moved somewhere else. | Borrow instead of moving (`&x`), clone, reorder, or make the type `Copy` if it is small plain data. A `for x in collection` loop moves the collection; loop over `&collection`. | 2 |
| `E0502` | cannot borrow as mutable because it is also borrowed as immutable | A shared borrow is still in use while you try to change the thing. | End the shared borrow first: copy the value out, or move the later use above the mutation. | 2 |
| `E0499` | cannot borrow as mutable more than once at a time | Two exclusive borrows overlap. | Finish with the first before taking the second. | |
| `E0596` | cannot borrow as mutable, as it is not declared as mutable | The binding lacks `mut`. | `let mut x`, or `mut param: T`. | 1 |
| `E0384` | cannot assign twice to immutable variable | Same cause, for assignment. | `let mut`. | |
| `E0507` | cannot move out of … which is behind a reference | You have a borrow and tried to take ownership of something inside it. | `.clone()`, borrow the field instead, or swap something in with `Option::take` or `std::mem::replace`. | 2, 8 |
| `E0505` | cannot move out of … because it is borrowed | You moved a value while a reference to it was still in use. | Use the reference for the last time before the move. | |
| `E0506` | cannot assign to … because it is borrowed | You replaced a value while a reference into it was still in use. | Stop using the reference before assigning. | 6 |
| `E0597` | does not live long enough | A reference outlives the value it points at. | Move the owner to an outer scope, or own the data (`String` in place of `&str`). | 7 |
| `E0106` | missing lifetime specifier | A returned or stored reference could borrow from more than one place and you have not said which. | Add a lifetime parameter, or return or store an owned value. | 7 |
| `E0373` | closure may outlive the current function, but it borrows … | A closure that leaves the function still borrows a local. | `move` before the closure. | 10 |

## Types and traits

| Code | Says | Means | Usual ways out | Chapter |
|---|---|---|---|---|
| `E0308` | mismatched types | The type you gave is not the type expected. Includes `u32` where `usize` is wanted, and a closure that captures where a `fn` pointer is wanted. | Convert explicitly: `as`, `From`, `try_from`. | 1, 3 |
| `E0277` | the trait bound … is not satisfied | A type lacks a trait something requires. It has many faces; see below. | Derive or implement the trait, or use a type that has it. | 1, 4, 10, 12 |
| `E0599` | no method named … found | The method does not exist on that type. A second form says the method exists *but its trait bounds were not satisfied*, and names the missing trait. | Check which type you really have. Go through `.0` for a newtype, or derive `Deref`. For the second form, add the derive it names. | 2, 9 |
| `E0369` | binary operation `==` cannot be applied to type … | The type has no `PartialEq`. | `#[derive(PartialEq)]`. | |
| `E0282` | type annotations needed | The compiler cannot work out a generic type, most often for `collect()` or `parse()`. | Annotate the variable or use a turbofish. | 5 |
| `E0004` | non-exhaustive patterns | A `match` does not cover every variant. | Add the missing arms. Resist `_` on your own enums. | 1, 3 |
| `E0038` | the trait … is not dyn compatible | The trait has something, such as a method returning `Self`, that prevents `dyn Trait`. | Use an enum or generics, or change the method. | 11 |
| `E0015` | cannot call non-const … in constants | A `const` needs a value computable at compile time. `String::from` is not. | Use `&'static str` for constant text. | |
| `E0061` | this function takes N arguments but M were supplied | As it says. | | |
| no code | literal out of range for `i32` | An integer literal with no suffix defaults to `i32`, and this one does not fit. It is the `overflowing_literals` lint, which is an error by default. | Give the literal a type: `0x8000_0000_u32`. | 12b |
| `E0063` | missing field … in initializer | A struct literal left a field out. | Supply it, or end the literal with `..Default::default()`. | |

### The faces of `E0277`

| What you see | What happened |
|---|---|
| ``cannot subtract-assign `{integer}` from `f32` `` | Mixed an integer literal with a float. Write `1.0`. |
| ``cannot multiply `usize` by `u32` `` | Two integer types met. Cast one. |
| ``the trait bound `f32: Ord` is not satisfied`` | `min`, `max` or `sort` on floats. Use `min_by` or `sort_by` with `total_cmp`. |
| `` `Point` doesn't implement `Debug` `` | `{:?}` on a type without `#[derive(Debug)]`. |
| `` `?` couldn't convert the error to `LoadError` `` | No `impl From<ThatError> for LoadError`. |
| ``the trait bound `Mode: Hash` is not satisfied`` | A state enum or map key is missing a derive. |
| `` `…` does not describe a valid system configuration`` | A system parameter is not something Bevy can supply. Read the `fn(…)` in the first line and find the unwrapped type. Reported at the `add_systems` call. |
| `` `Marker` is not a `Bundle` `` | You spawned a type that does not derive `Component`. |

## Names and visibility

| Code | Says | Usual cause | Chapter |
|---|---|---|---|
| `E0425` | cannot find function or value … in this scope | Missing `use`, or a typo. | 4 |
| `E0412` | cannot find type … in this scope | Missing `use`. | 4 |
| `E0432`, `E0433` | unresolved import / failed to resolve | The path is wrong, or the `mod` declaration is missing. | 4 |
| `E0603` | … is private | The item needs `pub` or `pub(crate)`, or the code belongs in that module. | 2, 4 |
| `E0616` | field … is private | Add an accessor method, or make the field `pub`. | 4 |
| `E0451` | field … of struct … is private (in a struct literal) | The type wants you to use its constructor. | 4 |

## From Bevy, not from rustc

| Message | When | Means | Chapter |
|---|---|---|---|
| `error[B0001]: … accesses component(s) … in a way that conflicts with a previous system parameter` | A panic when the game starts. | Two parameters of one system could reach the same component, and at least one is mutable. Add `Without<…>` filters to prove they cannot, or merge them into a `ParamSet`. | 2 |
| `Lifetimes must be 'static` | At compile time, from `#[derive(Component)]`. | A component cannot hold borrowed data. Own it. | 7 |
| `<Enable the debug feature to see the name>` | Inside other Bevy messages. | Build with the `bevy/debug` feature, which `bevy/dev` includes, to get real system and component names. | 0 |

## Warnings worth obeying

Warnings do not stop the build, which makes them easy to ignore. The two you will see most:

- **`unused_assignments`, `unused_variables`, `dead_code`:** you wrote something that has no effect. It is either leftover or a sign that a connection you meant to make is missing.
- **`unused_must_use`:** you called something that returns a `Result` and dropped it. The failure, if there is one, has just been thrown away.

Back to the [index](README.md).
