# 12b. Rooms straight from the editor

**Story beat:** nothing new on screen, again. Rooms, the things standing in them and the exits between them now come from the file Tiled saves. Press `Ctrl+S` in Tiled and the running game redraws the room.
**Rust:** `serde` for a format you did not design, tagged enums, `serde_json::Value`, bits used as flags, `TryFrom` and the split between raw and checked types.
**Bevy:** an asset that depends on another asset, and reacting when an asset changes.
**Tool:** Tiled object layers, classes and custom properties.
**Read first:** <https://serde.rs/field-attrs.html> and <https://serde.rs/enum-representations.html>. The bitwise rows of the operator table in the Book's Appendix B. In Tiled's reference, <https://doc.mapeditor.org/en/stable/reference/json-map-format/> and the short page on global tile IDs linked from it. Then `examples/asset/custom_asset.rs` once more, the loader in `examples/asset/processing/asset_processing.rs` that calls `load_context.load`, and the system in `examples/3d/tonemapping.rs` that reads `AssetEvent`.

This chapter needs 5b, for the maps, and 12, for `serde` and asset loaders.

## One more dependency, and no new code

`serde_json` 1.0.154 is already in your `Cargo.lock`, because Bevy depends on it. I checked on a copy of your project: with `serde` and `serde_json` as direct dependencies, the lock file still lists 573 packages. Add the decision to the ADR from 12.3.

*Config*

```text
cargo add serde_json
```

## What Tiled writes

This is the practice map from 5b as Tiled 1.12.2 wrote it, with one object layer added. It has been shortened and re-wrapped, and `…` marks what was cut.

*File: `assets/maps/bedroom.tmj`*

```text
{
 "height":6,
 "infinite":false,
 "layers":[
    {
     "data":[2, 2, 2, 2, 2, 2, 2, 2,
        2, 1, 1, 1, 1, 1, 1, 2,
        …],
     "height":6,
     "name":"ground",
     "type":"tilelayer",
     "width":8,
     …
    },
    {
     "data":[0, 0, 0, 0, 0, 0, 0, 0,
        0, 4, 2147483652, 0, 0, 5, 0, 0,
        …],
     "name":"furniture",
     "type":"tilelayer",
     …
    },
    {
     "name":"objects",
     "objects":[
        { "name":"ellie", "point":true, "type":"spawn",
          "x":80, "y":112, "width":0, "height":0, … },
        { "name":"stairs", "type":"exit",
          "x":192, "y":128, "width":32, "height":32,
          "properties":[
             { "name":"arrive_x", "type":"int", "value":1 },
             { "name":"arrive_y", "type":"int", "value":2 },
             { "name":"to", "type":"string", "value":"downstairs" }],
          … },
        { "name":"clock", "gid":6, "type":"prop",
          "x":128, "y":32, "width":32, "height":32, … }],
     "type":"objectgroup",
     …
    }],
 "orientation":"orthogonal",
 "tileheight":32,
 "tilesets":[
    {
     "firstgid":1,
     "source":"tiles.tsj"
    }],
 "tilewidth":32,
 "width":8,
 …
}
```

How to read it:

| In the file | Means |
|---|---|
| `data` | One flat list, row by row from the top-left, `width × height` long. |
| A number in `data` | A *global tile ID*. `0` is an empty cell. Anything else is the tileset's `firstgid` plus the tile's local ID. With one tileset whose `firstgid` is 1, the wall that was `1` in the CSV export is `2` here. |
| `2147483652` | Global ID 4 with the top bit set. The top three bits are flags: `0x80000000` flipped horizontally, `0x40000000` vertically, `0x20000000` diagonally. Tiled's reference says to clear the fourth bit down as well. |
| `"type"` on a layer | `tilelayer` or `objectgroup`. There are also `imagelayer` and `group`. |
| `x`, `y` on an object | Pixels from the map's top-left corner, with y growing downward. |
| A rectangle | `x`, `y` is its top-left corner. |
| A point | `"point":true`, with zero width and height. |
| An object with a `gid` | A tile placed as an object. `x`, `y` is its **bottom-left** corner. The clock above has `y` 32 and height 32, and sits in row 0. |
| `"type"` on an object | The *Class* you typed in the editor. |
| `properties` | A list of `name`, `type`, `value`. The `type` is one of `bool`, `int`, `float`, `string`, `color`, `file`, `object` or `class`, and decides what kind of JSON value `value` is. |
| `tilesets` | Each entry is either a `firstgid` and a `source` path relative to the map file, or, if the tileset was embedded, the whole tileset. |

Two settings from 5b show up here when they are wrong. A map saved with a Base64 tile layer format has a string for `data`. A map created as infinite has `chunks` and no `data`.

## Language you need

### Serde for a format you did not design

*Demo. Add `serde` and `serde_json` to the scratch crate.*

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct Report {
    hub: Hub,
    #[serde(default)]
    battery_low: bool,
    readings: Vec<Reading>,
}

#[derive(Debug, Deserialize)]
struct Hub {
    name: String,
    #[serde(rename = "type")]
    kind: String,
}

#[derive(Debug, Deserialize)]
#[serde(tag = "type", rename_all = "lowercase")]
enum Reading {
    Temperature { celsius: f32, sensor: Option<u32> },
    Door { open: bool },
    #[serde(other)]
    Unknown,
}

fn main() {
    let text = r#"
        {
            "hub": { "name": "hallway", "type": "mains", "firmware": "2.4.1" },
            "readings": [
                { "type": "temperature", "celsius": 19.5, "sensor": 3 },
                { "type": "temperature", "celsius": 21.0 },
                { "type": "door", "open": true },
                { "type": "humidity", "percent": 41 }
            ]
        }
    "#;

    let report: Report = serde_json::from_str(text).unwrap();
    println!("{report:#?}");

    let bad = r#"{ "hub": { "name": "attic", "type": "battery" }, "readings": "none" }"#;
    println!("{}", serde_json::from_str::<Report>(bad).unwrap_err());

    let anything: serde_json::Value = serde_json::from_str(text).unwrap();
    println!("{}", anything["readings"][0]["celsius"]);
    println!("{}", anything["readings"][9]["celsius"]);
}
```

- Fields that are in the file and not in your struct are ignored: nothing mentions `firmware`. You describe only the part of the format you use.
- `#[serde(rename = "type")]` is needed because `type` is a keyword in Rust.
- There are two ways for a field to be absent. `#[serde(default)]` fills in the type's default. `Option<T>` records that it was missing. Use the second when being missing means something.
- `#[serde(tag = "type")]` reads an enum whose variant is named by one of its own fields. `#[serde(other)]` on a variant with no data catches every tag you did not list.
- The error says `invalid type: string "none", expected a sequence at line 1 column 67`. A sequence is what serde calls a list.
- `serde_json::Value` is JSON with no types attached. Indexing something that is not there gives `null` and never panics, which makes it good for looking round a file and poor for running a game from.
- `{:#?}` is `{:?}` spread over several lines.

### Bits as flags

*Demo*

```rust
const DOOR_OPEN: u32 = 0x8000_0000;
const CHILD_LOCK: u32 = 0x4000_0000;
const FLAGS: u32 = DOOR_OPEN | CHILD_LOCK;

fn main() {
    let status: u32 = 0x8000_04B0;

    println!("{status}");
    println!("{status:#x}");
    println!("{status:#034b}");

    let door_open = status & DOOR_OPEN != 0;
    let child_lock = status & CHILD_LOCK != 0;
    let spin_rpm = status & !FLAGS;

    println!("door open: {door_open}, child lock: {child_lock}, spin: {spin_rpm} rpm");
    println!("{}", 1_u32 << 31 == DOOR_OPEN);
    println!("{}", status as i32);
}
```

A washing machine reports one 32-bit number: the spin speed, with the two highest bits borrowed as switches.

- `0x` starts a hexadecimal literal, and `_` may go anywhere in a number to make it readable. `{:#x}` and `{:#b}` print in hexadecimal and binary.
- `&` keeps the bits both sides have. `|` keeps the bits either has. `!` inverts every bit. `<<` shifts left.
- `status & DOOR_OPEN != 0` asks whether one flag is set. `status & !FLAGS` removes the flags and leaves the number.
- The last line prints `-2147482448`. In a signed type the highest bit is the sign. That is where the huge negative number in the CSV export came from.

### Raw types and checked types

*Demo*

```rust
struct RawParcel {
    weight_grams: i64,
    postcode: String,
}

#[derive(Debug)]
struct Parcel {
    weight_grams: u32,
    postcode: String,
}

#[derive(Debug)]
enum ParcelError {
    Weightless,
    TooHeavy(i64),
    NoPostcode,
}

impl TryFrom<RawParcel> for Parcel {
    type Error = ParcelError;

    fn try_from(raw: RawParcel) -> Result<Self, Self::Error> {
        if raw.weight_grams <= 0 {
            return Err(ParcelError::Weightless);
        }
        let weight_grams =
            u32::try_from(raw.weight_grams).map_err(|_| ParcelError::TooHeavy(raw.weight_grams))?;
        if raw.postcode.trim().is_empty() {
            return Err(ParcelError::NoPostcode);
        }
        Ok(Parcel { weight_grams, postcode: raw.postcode })
    }
}

fn shipping_pence(parcel: &Parcel) -> u32 {
    300 + parcel.weight_grams / 10
}

fn main() {
    let raw = RawParcel { weight_grams: 1250, postcode: "LS1 4AP".to_string() };
    let parcel = Parcel::try_from(raw).unwrap();
    println!("{parcel:?} costs {}p", shipping_pence(&parcel));

    let bad = RawParcel { weight_grams: 0, postcode: "LS1 4AP".to_string() };
    let result: Result<Parcel, _> = bad.try_into();
    println!("{result:?}");
}
```

- `RawParcel` is whatever arrived from outside. `Parcel` is what the rest of the program works with.
- `TryFrom` is `From` for conversions that can fail. Implementing it gives you `.try_into()` as well, the way `From` gives you `.into()`.
- `shipping_pence` takes a `&Parcel` and checks nothing, because a `Parcel` cannot exist without having passed the checks. That only holds if `try_from` is the single way to build one, which is what private fields in a module are for (chapter 4).
- This pair is the shape of the whole chapter: types that mirror Tiled's file, and one conversion into the room types you already have.

## Design notes

- **Two sets of types.** Raw types mirror the file, derive `Deserialize` and stay private to the loader's module. Your room and grid from chapter 5 and your exits from chapter 9 do not change. One `TryFrom` joins them. When Tiled changes its format, only the raw types and the conversion notice.
- **Decide what to refuse.** An orientation that is not orthogonal. An infinite map. A tile size that is not yours. A layer you require that is missing. Layers of different sizes. A flipped tile, unless you support flips. An object whose class you do not know. A property that is missing or has the wrong type. Each is an error variant that names the layer or the object.
- **Global IDs in one function.** Clear the flags, treat 0 as empty, subtract `firstgid`. Test it with the real numbers above.
- **Pixels to cells in one function.** Divide by the tile size, and remember which corner each kind of object measures from. Turn on *View → Snapping → Snap to Grid* in Tiled so objects land on cell corners, and decide what your loader does with one that did not.
- **The tileset, three ways.**
  - By convention: the game knows there is one tileset, `tiles.png`, and how it is cut. The loader only checks that the map agrees.
  - As data: read `tiles.tsj` as an asset of its own. More work, and it gives you properties stored on tiles, such as "this tile blocks movement".
  - Embedded: have Tiled copy the tileset into each map on export. One file to read, but the game then reads an export and not the file you save.
- **An asset that needs another asset.** The room asset holds a `Handle<Image>` for its tiles. Marking that field with `#[dependency]` tells Bevy the room is not *loaded with dependencies* until the image is too, so the loading phase from 12.5 waits for both. A path inside a Tiled file is relative to that file. `AssetPath::resolve_embed` does exactly that arithmetic, and its documentation is a list of examples.
- **Keep everything under `assets/`.** By default Bevy refuses to load a path that climbs out of the assets folder, so a tileset image stored elsewhere will not load however correct the relative path is.
- **What Tiled owns and what RON owns.** Where things are belongs in the map. What is said and what happens stays in the files from chapter 12. The link between them is a name. A point named `bedside` lets a cutscene say "walk to `bedside`", and moving the bed in the editor no longer breaks the script.
- **A changed map is a room change.** When the current room's asset is modified, tear the room down and build it again with the mechanism from chapter 9. Decide what happens to Ellie if her cell has become a wall.
- **Images do not load in a headless test.** The PNG loader is registered by the renderer. In an app built from `MinimalPlugins` the image stays in the loading state for ever, and so does anything that depends on it. Test the conversion as plain Rust and leave the image out of it.

I tested the path this chapter asks for on a copy of your project. A loader registered for `.tmj` read the file above through Bevy 0.20.1. The tileset reference inside it resolved to `maps/tiles.tsj`, and that file's image to `maps/tiles.png`, which loaded as a dependency. When Tiled rewrote the map, `AssetEvent::Modified` arrived about a third of a second later with the new contents.

## In the editor

1. *Layer → New → Object Layer*, named `objects`. While an object layer is selected the letter keys choose object tools, so `R` and `T` no longer mean what they did in 5b.
2. **A point.** Press `I` and click a cell. In the Properties panel give it a name and a class, for example `ellie` and `spawn`.
3. **A rectangle.** Press `R` and drag across the stair cell. Give it a name and the class `exit`. Then use *Add Property*, the plus at the bottom of the Properties panel, to add whatever your exit type from chapter 9 needs: a destination, an arrival cell, a facing.
4. **A tile as an object.** Press `T`, pick the clock's tile and click to place it.
5. Save, open the `.tmj` in a text editor, and find all three.

The names, classes and properties in the listing above are an example. Yours are a design decision, and every later room will follow them.

## Exercises

### 12b.1 Scratch practice: serde

Run the first demo. Then:

- Change one `celsius` in the JSON to `"warm"` and read the error.
- A reading now arrives as `{ "unit": "celsius", "amount": 19.5 }` or `{ "unit": "count", "amount": 3 }`: one field names the kind, and a second field holds a value whose type depends on the kind. Find the enum representation on the serde page that fits, and parse both.

Keep the second one. You will meet that shape again in this chapter.

### 12b.2 Scratch practice: bits

Predict, then print: `0x8000_0004_u32 & 0x0FFF_FFFF`, and `6_u32 & 0x8000_0000 != 0`. Then take the `_u32` off the first one and read what the compiler says.

Write a function that takes a `u32` and returns the plain number and each of three flags separately. Feed it `2147483652`.

### 12b.3 Look round your own file

Add an object layer to your bedroom and save it. In the scratch crate, read the file into a `serde_json::Value` and print the map's size, each layer's name and type, and the first row of the first tile layer.

**Done when:** you can say where in the file each thing you drew has ended up.

### 12b.4 Raw types

In the game, write the types that mirror the parts of the file you use, and a test that parses your real `bedroom.tmj` into them.

**Done when:** the test passes and no raw type is visible outside its module.

<details><summary>Hint: a list whose items come in different shapes</summary>

`layers` holds tile layers and object layers, told apart by one field. `properties` holds values told apart by another. `tilesets` holds two shapes with no field that says which. The serde page on enum representations has an answer for each. The demo and 12b.1 covered two of them.

</details>

### 12b.5 From raw to room

Implement the conversion from the raw map into your room type, with an error type that covers everything you decided to refuse. Test each refusal with a small map written inline in the test.

Then make Tiled produce two bad files on purpose, by changing the tile layer format in *Map → Map Properties…* to one of the Base64 choices, and by creating an infinite map.

**Done when:** every refusal has a test, and for each bad file you have read the error and can say whether it would let you fix the map without opening the source.

<details><summary>What those two files produce if <code>data</code> is a list of numbers in your raw type</summary>

*Runtime output*

```text
invalid type: string "eJxjZEAAJiAGAAAoAAQ=", expected a sequence at line 18 column 10
missing field `data` at line 40 column 10
```

Both are true and neither says what to do. You could catch these cases yourself and say "set the tile layer format to CSV" and "infinite maps are not supported".

</details>

### 12b.6 The loader

Write the asset type and the loader for `.tmj` files, following `custom_asset.rs` as you did in chapter 12. Make the tileset image a dependency. Build the bedroom from the loaded asset.

**Done when:** the room is drawn from `bedroom.tmj`, deleting the exported `.csv` files changes nothing, and the loading phase from 12.5 waits for the map and its image.

When that works, delete the CSV parser from 5b. It did its job, and git remembers it.

### 12b.7 Things from the object layer

Take the spawn point, the exits and the furniture from the object layer. Give the downstairs map the same treatment.

**Done when:** no cell coordinate for a spawn point, an exit or a piece of furniture is left in `src/`, and dragging the stairs to another cell in Tiled moves the exit in the game.

### 12b.8 Save and see

Run with `--features dev`. React to the map asset being modified by rebuilding the room.

**Done when:** you paint a tile in Tiled, press `Ctrl+S`, and the game shows it within about a second without a restart. The entity count from 9.5 must be the same before and after.

<details><summary>Hint: nothing happens when I save</summary>

Check three things in order. Is the `dev` feature on? Without the file watcher Bevy never looks at the file again. Is the game reading the file you saved, and not an export of it? Does your system react to *modified*, and not only to the first load?

</details>

### 12b.9 Test every map

Extend the test from 12.8. Every `.tmj` under `assets/maps` parses and converts. Every exit names a room that exists and an arrival cell that can be walked on. Every place a script refers to by name exists in its room.

**Done when:** deleting the stairs object from one map makes `cargo test` fail with the name of the map and of what is missing.

### 12b.10 Stretch

- Read `tiles.tsj` as its own asset. Give tiles a `solid` property in Tiled's tileset editor and take walkability from it.
- Define your classes once in Tiled's *Custom Types Editor*, so every new exit starts with the right properties and their types.
- Support flipped tiles. `examples/2d/sprite_flipping.rs` shows the two fields on `Sprite`.

## Decisions

- **Your own loader or a plugin.** `bevy_ecs_tiled` 0.16.2 declares support for Bevy 0.20 and brings `bevy_ecs_tilemap` and the `tiled` crate with it. I have not built it. It does more than you will write. It is also other people's code that has to keep pace with each Bevy release, which sits oddly with the reason your README gives for this project.
- **The conventions:** layer names, classes, property names. Write them down where future you will look, because every later room depends on them.
- **What lives in a map and what lives in RON.**

## Check yourself

<details><summary>The CSV export said <code>0</code> for the floor and the <code>.tmj</code> says <code>1</code>. Why?</summary>

The export wrote local IDs and used `-1` for empty. The map file writes global IDs, which start at the tileset's `firstgid`, so that `0` is free to mean empty. With one tileset, global is local plus one.

</details>

<details><summary>A tile object has <code>y</code> 32 and height 32 on a map of 32-pixel tiles. Which row is it in? What about a rectangle with the same numbers?</summary>

The tile object is in row 0, because its `y` is its bottom edge. The rectangle is in row 1, because its `y` is its top edge. Tiled's renderer confirms it. A tileset's *Object Alignment* property can make tile objects measure from the top-left as well.

</details>

<details><summary>In C, <code>status & FLAG != 0</code> is a well-known bug. Why is it correct in Rust?</summary>

In C, `!=` binds tighter than `&`, so it means `status & (FLAG != 0)`. Rust gives `&` the higher precedence, so it means what it looks like.

</details>

<details><summary>Why keep the raw types private to the loader?</summary>

Everything that can see a raw type can depend on Tiled's field names, pixel coordinates and off-by-one IDs. Keeping them in one module means there is one place where those are translated, and one place to fix when they change.

</details>

## Before you move on

- [ ] The game builds rooms from the `.tmj` files Tiled saves, through an asset loader.
- [ ] Spawn points, exits and furniture come from object layers.
- [ ] Saving in Tiled redraws the room while the game runs.
- [ ] A test parses, converts and cross-checks every map.
- [ ] The conventions for layers, classes and properties are written down.

Suggested commits: `feat(assets): load rooms from Tiled maps`, `feat(rooms): spawn points, exits and props from object layers`, `feat(dev): rebuild the room when its map changes`, `test(assets): validate every map`.

Next: [13. A build Ellie can run](13-a-build-ellie-can-run.md)
