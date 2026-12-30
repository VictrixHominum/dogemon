# 8. The alarm clock

**Story beat:** "A fair brunette woman (Ellie) is asleep in the bed. We see the sheets lightly moving up and down. Then an alarm clock rings and Ellie wakes up." She wonders where Joe and Juni are. The opening plays by itself and then hands control to the player.
**Rust:** `VecDeque`, taking ownership out of a collection, why you cannot move out of a borrow and the three standard ways round it, `while let`, or-patterns, `Duration`.
**Bevy:** timers, audio, resources that exist only for a while, run conditions.
**Read first:** the Book 19.3 on pattern syntax, and the standard library pages for `VecDeque`, `Option::take` and `std::mem::replace`. Then `examples/time/timers.rs`, `examples/audio/play_sound_effect.rs` and `examples/ecs/run_conditions.rs`.

A cutscene is a list of things that happen in order. Some take time, some are instant, and some wait for the player. This chapter builds the machine that runs such a list. Every scripted moment in the rest of the game goes through it.

## Language you need

### A queue hands over ownership

*Demo*

```rust
use std::collections::VecDeque;

#[derive(Debug, PartialEq)]
enum Phase {
    Fill { litres: u32 },
    Wash { minutes: f32 },
    Spin { rpm: u32, minutes: f32 },
    Beep,
}

fn minutes_left(phase: &Phase) -> f32 {
    match phase {
        Phase::Wash { minutes } | Phase::Spin { minutes, .. } => *minutes,
        Phase::Fill { .. } | Phase::Beep => 0.0,
    }
}

fn main() {
    let mut programme = VecDeque::from([
        Phase::Fill { litres: 12 },
        Phase::Wash { minutes: 30.0 },
        Phase::Spin { rpm: 1200, minutes: 5.0 },
        Phase::Beep,
    ]);

    let first: Option<Phase> = programme.pop_front();
    println!("{first:?}, {} left in the queue", programme.len());

    let mut total = 0.0;
    while let Some(phase) = programme.pop_front() {
        total += minutes_left(&phase);
    }
    println!("{total} minutes");
}
```

- A `VecDeque` is a `Vec` that is cheap to push and pop at both ends.
- `pop_front` returns `Option<Phase>`, not `Option<&Phase>`. The phase has left the queue and the caller owns it. `front()` is the borrowing version.
- `while let` loops for as long as the pattern matches. Here that means until the queue is empty.
- `Phase::Wash { minutes } | Phase::Spin { minutes, .. }` is an *or-pattern*. Both alternatives must bind the same names with the same types.

A pattern can also reach in and change the data, given a mutable borrow:

*Demo*

```rust
#[derive(Debug)]
enum Phase {
    Wash { minutes: f32 },
    Spin { rpm: u32, minutes: f32 },
    Beep,
}

fn main() {
    let mut phase = Phase::Spin { rpm: 1200, minutes: 5.0 };
    if let Phase::Wash { minutes } | Phase::Spin { minutes, .. } = &mut phase {
        *minutes -= 1.5;
    }
    println!("{phase:?}");
}
```

### You cannot move out of a borrow

This is the wall everyone hits when writing their first state machine in Rust.

*Demo*

```rust
struct Jukebox {
    now_playing: Option<String>,
}

impl Jukebox {
    fn stop(&mut self) -> Option<String> {
        let track = self.now_playing; // error[E0507]: cannot move out of `self.now_playing` which is behind a mutable reference
        track
    }
}

fn main() {
    let mut jukebox = Jukebox { now_playing: Some(String::from("Clair de Lune")) };
    println!("{:?}", jukebox.stop());
}
```

`&mut self` is a loan. Taking the `String` away would leave the jukebox with a hole in it, and the lender expects a whole jukebox back. The answer is always the same: put something valid in the hole in the same breath.

*Demo*

```rust
fn main() {
    let mut slot: Option<String> = Some(String::from("tea"));
    let taken = slot.take(); // leaves None behind
    println!("{taken:?} {slot:?}");

    let mut name = String::from("old");
    let previous = std::mem::replace(&mut name, String::from("new")); // leaves a value you choose
    println!("{previous} {name}");

    let emptied = std::mem::take(&mut name); // leaves the type's Default
    println!("{emptied:?} {name:?}");
}
```

So the jukebox's `stop` is one line: `self.now_playing.take()`.

### Time

`std::time::Duration` is a length of time with no unit confusion: `Duration::from_secs_f32(1.5)`, `Duration::from_millis(250)`, `.as_secs_f32()`. Bevy's `Timer` is built on it. You tick a timer with the frame's delta and ask it questions: `is_finished()` stays true once the timer has run out, `just_finished()` is true only on the tick where that happened, and `fraction()` reports progress from 0 to 1.

## Design notes

- **A step is an enum variant.** Start with only what the opening needs: wait for a while, play a sound, start a conversation, change what something looks like. Add variants when a scene demands them. Each variant carries exactly the data that kind of step needs.
- **Steps finish in three different ways.** Some are done the moment they start. Some are done when a timer runs out. Some are done when something *else* finishes, such as the player dismissing a conversation. For the last kind the runner needs to hear about it, and you already have a mechanism for one part of the program telling another that something happened.
- **One step is current.** Each frame: if nothing is current, pop the next step and start it. Update the current step. If it has finished, clear it. If nothing is current and the queue is empty, the cutscene is over.
- **Keep the runner testable.** If the runner itself played sounds and opened dialogue boxes, testing it would need the whole engine. Consider having it *report* what should happen ("play this sound", "say these lines") and letting a thin system carry the reports out. Then "the steps run in order and the wait takes the right time" is a unit test.
- **A running cutscene can be a resource that exists only while it runs.** Bevy has run conditions for "this resource exists". When the last step finishes, the resource is removed and control goes to the player.
- **The sleeping Ellie may not need a sprite.** "Sheets lightly moving up and down" can be a two-frame bed, animated by the system you made generic in chapter 4. Ellie only needs to appear beside the bed at the moment she wakes, and the bed switches to an empty frame.
- **Sound format.** With default features Bevy decodes Ogg Vorbis only: its `audio` feature collection is `bevy_audio` plus `vorbis`. A `.wav` or `.mp3` file needs the matching cargo feature (`wav`, `mp3`) on the `bevy` dependency, or converting to `.ogg`. A recording of a real alarm clock is as human-made as audio gets.

Bevy offers two neighbouring tools that are worth knowing so you can decide *not* to use them here. `commands.delayed()` schedules a command to run after a delay (`examples/ecs/delayed_commands.rs`). It is ideal for fire-and-forget timing such as removing a speech bubble after two seconds, but it cannot wait for the player. And `examples/ecs/callbacks.rs` stores systems inside components and runs them on demand, which its own header recommends for cutscenes and scripted events. That design makes a step arbitrary code, which is very flexible and can never be loaded from a data file.

## Exercises

### 8.1 A washing machine

In the scratch crate, build a `Programme` that owns a queue of phases and an `Option` holding the phase in progress. Give it a `tick` method that takes elapsed minutes and behaves like the "one step is current" note above: instant phases complete immediately, timed ones count down. Test it:

- Phases complete in order.
- A timed phase takes exactly as long as it says.
- A tick longer than the current phase does not lose the extra time, or it does and you have decided that is acceptable. Write the test either way.
- Ticking a finished programme is harmless.

Along the way, reproduce `E0507` and fix it with each of `take`, `mem::replace` and `mem::take`.

This is the cutscene runner in another domain. Get comfortable here, where compiling takes a second.

### 8.2 Steps and a runner for the game

Design the step enum and the runner as plain Rust, test-first. The tests from 8.1 translate almost directly. Add one for a step that waits for an outside event: it must not finish however much time passes, and it must finish as soon as it is told the event happened.

**Done when:** the runner has tests and its module does not import `bevy`, or imports only plain data types from it.

<details><summary>Hint: how does a pure runner play a sound?</summary>

It does not. Its tick method returns a list of things that should now happen, and the Bevy system that called it owns that list and carries it out.

</details>

### 8.3 Connect it to Bevy

Write the thin layer: a resource holding a running cutscene, a system that ticks it with the frame time and carries out what it reports, and whatever tells it that a conversation has ended. Use the control state from chapter 4 so the keyboard does nothing while a cutscene runs, and make sure the conversation pause from chapter 7 still restores control to the cutscene and not to the player.

**Done when:** a three-step test cutscene (wait, speak, wait) runs from a debug key, cannot be interfered with from the keyboard except to advance the dialogue, and returns control at the end.

### 8.4 The opening

Build the real thing from the outline:

1. The game starts on the bedroom with the bed occupied and the sheets moving.
2. After a few seconds, the alarm rings.
3. Ellie wakes: she appears beside the bed and the bed is empty.
4. She wonders where Joe and Juni are.
5. The player has control.

You need a bed sprite with at least two occupied frames and one empty one, and an alarm sound. Placeholders are fine.

**Done when:** `cargo run` plays the opening without input until the dialogue, and after dismissing it you can walk to the stairs.

<details><summary>Hint: the alarm should stop when she wakes</summary>

A looping sound is an entity. Stopping it means despawning that entity or controlling its sink. `examples/audio/audio_control.rs` shows the second.

</details>

### 8.5 A skip key for development

You are about to watch this opening several hundred times. Add a development-only way to skip a running cutscene.

The interesting part: after skipping, the world must be in exactly the state it would have reached by watching. Ellie beside the bed, the bed empty, the alarm silent. If skipping leaves the bed occupied, that tells you which steps change the world and which are only presentation, and whether your runner knows the difference.

## Decisions

- **How cutscenes are represented.** An enum of steps interpreted by a runner, or something closer to callbacks. Chapter 12 loads scripts from files, which only the first option allows. Record what you chose and what it rules out.

## Check yourself

<details><summary>After <code>let step = queue.pop_front();</code> who owns the step?</summary>

The local variable, wrapped in an `Option`. The queue no longer contains it. If the runner wants to keep it across frames it has to store it somewhere, which is what the "current" slot is for.

</details>

<details><summary>Why do or-patterns require every alternative to bind the same names?</summary>

The code after the pattern uses those names without knowing which alternative matched. If one side did not bind `minutes`, there would be nothing for the body to refer to.

</details>

<details><summary>Your wait step checks <code>just_finished()</code> but the cutscene sometimes hangs. Why might that be?</summary>

`just_finished()` is true for one tick only. If the code that checks it does not run on that exact tick, for instance because a run condition skipped the system that frame, the moment is missed. `is_finished()` stays true.

</details>

## Before you move on

- [ ] A cutscene runner with tests.
- [ ] The opening scene plays from launch and hands over control.
- [ ] Conversations inside cutscenes return control to the cutscene.
- [ ] An ADR records how cutscenes are represented.

Suggested commits: `feat(cutscene): step runner`, `feat(scene1): opening in the bedroom`.

Next: [9. Down the stairs](09-downstairs.md)
