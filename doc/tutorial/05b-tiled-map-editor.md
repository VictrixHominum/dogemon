# 5b. Drawing rooms in a map editor

**Story beat:** the same bedroom, drawn with a mouse in a map editor instead of typed as rows of characters, and shown in the game with real tiles.
**Rust:** turning text into numbers, `map_err`, replacing a sentinel value with `Option`, checked conversion with `try_from`.
**Bevy:** nothing new. A tile is drawn from an atlas the way Ellie already is.
**Tool:** Tiled 1.12.
**Read first:** "Introduction" and "Working with Layers" in the Tiled manual, <https://doc.mapeditor.org/en/stable/manual/introduction/>.

Do chapter 5 first. The grid type and the habit of testing a parser without the engine both carry over, and this chapter leans on them. Chapter 12b finishes the job: there the game reads Tiled's own file, including where things stand and where the exits lead, and redraws the room when you save.

## The pick: Tiled

Checked on 2026-12-30:

| | Tiled | LDtk | Hand-written text |
|---|---|---|---|
| Latest release | 1.12.2, May 2026. A development build was published a week before this was written. | 1.5.3, January 2024 | |
| On your Ubuntu 26.04 | apt, snap and AppImage | Download from its site | Nothing to install |
| What the game reads | JSON, or CSV exported per layer | JSON | Whatever you invent |
| Rust support | `tiled` 0.16.1 reads its XML format. `bevy_ecs_tiled` 0.16.2 declares Bevy 0.20. | `bevy_ecs_ldtk` 0.16.0 declares Bevy 0.20. | Your chapter 5 parser |

Why Tiled:

- It is maintained, and it is packaged three ways for your system.
- It can export a layer as plain comma-separated numbers. Your chapter 5 skills read that today, with no new dependency.
- Its own save format can be plain JSON. `serde_json` is already in your `Cargo.lock`, because Bevy uses it, so in chapter 12b you can write the loader yourself without adding any code to the build.
- If you ever stop wanting to maintain a loader, a plugin exists for your Bevy version. I have not built it against your project.

What would change the pick: LDtk makes you define every kind of entity and every enum up front, and then enforces them. If you find Tiled's free-form properties too loose once the game has many rooms, that is the alternative to look at.

## Install it

| Route | Version you get | Notes |
|---|---|---|
| AppImage from the Tiled release page | 1.12.2 | One 47 MB file, no root needed. **This is the build this chapter was checked against.** |
| `sudo snap install tiled` | 1.12.2 | Published by Tiled's author and updates itself. 136 MB, strictly confined. Its own store page warns that its Wayland support "isn't great" and suggests setting `DISABLE_WAYLAND`. You are on Wayland. |
| `sudo apt install tiled` | 1.11.90 | A development snapshot from before 1.12. Smallest. Not checked against this chapter. |

The AppImage route, using `~/.local/bin`, which already exists on your machine and is on your `PATH`:

*Config*

```text
curl -L -o ~/.local/bin/tiled https://github.com/mapeditor/tiled/releases/download/v1.12.2/Tiled-1.12.2_Linux_x86_64.AppImage
sha256sum ~/.local/bin/tiled
chmod +x ~/.local/bin/tiled
tiled --version
```

The checksum should be `5e0edbff61314f41af3c72c21ec006b363cf12047cc9cfb5bbd63a98bca3721c`, which is the digest GitHub lists for that file. The last command should print `Tiled 1.12.2`.

On a Wayland session it also prints `qt.qpa.plugin: Could not find the Qt platform plugin "wayland"` and then carries on through XWayland. That line is harmless.

What I ran on your machine with that file: `--version`, map export from the command line, a scripted map, and its renderer. What I did not do is open its window, so the first launch of the editor itself is yours to confirm.

To get an icon in the GNOME launcher, save this as `~/.local/share/applications/tiled.desktop` with your own home directory in the `Exec` line:

*Config*

```ini
[Desktop Entry]
Type=Application
Name=Tiled
Comment=Tile map editor
Exec=/home/YOU/.local/bin/tiled %F
Terminal=false
Categories=Graphics;2DGraphics;
```

## The words Tiled uses

- **Tileset.** An image cut into equal tiles, plus a small file describing the cut: tile size, margin, spacing, number of columns. Each tile has a *local ID*, counted from 0, left to right and then top to bottom. That is the same order as the indices of `TextureAtlasLayout::from_grid`, which you already use for Ellie.
- **Map.** A grid of cells of one tile size, made of layers.
- **Tile layer.** At most one tile per cell.
- **Object layer.** Free-standing things with a name, a class and properties of your own: a point, a rectangle, a tile placed anywhere. Chapter 12b uses these for the spawn point, exits and furniture.
- **Save and Export.** *Save* writes Tiled's own format, which keeps everything. *Export* writes a copy in another format for a game to read. The saved map is the source of truth. An export is a build product.
- **Project.** A file that tells Tiled which folder your maps live in, with a *session* file beside it that remembers which tabs you had open.

## Where the files go

```text
Dogemon/
  assets/
    dogemon.tiled-project     commit
    dogemon.tiled-session     do not commit
    maps/
      tiles.png               the tileset image
      tiles.tsj               the tileset description
      bedroom.tmj             the map
      bedroom_ground.csv      exports, needed until chapter 12b
      bedroom_furniture.csv
```

Tiled's manual says to put the project file at the root of your project, and Tiled then indexes that whole folder. Your repository root contains `target/`, several gigabytes of build output, so the root as far as Tiled is concerned should be `assets/`.

Tiled's manual says the session file "should generally not be shared with others". Your `.gitignore` currently holds one line, `/target`. Add:

*Config*

```text
*.tiled-session
```

## A tileset to practise with

You need an image before you can make a tileset. Two ways to get one:

- **`doc/tutorial/files/practice-tiles.png`.** Eight flat-coloured 32 × 32 tiles in a 128 × 64 image, four columns by two rows. A script produced it while this chapter was being written. It is the editor-era version of the coloured squares in chapter 5: good for learning the tool and building the code, and to be replaced before the game counts as finished, under your README's rule about art.
- **Real tiles.** Ellie's sheet is in the Liberated Pixel Cup style, and that family's map tiles are 32 × 32. The original set is at <https://opengameart.org/content/liberated-pixel-cup-lpc-base-assets-sprites-map-tiles>, listed under CC-BY-SA 3.0 and GPL 3.0, with attribution through its `CREDITS.TXT`. Anything you take from there goes into your own `CREDITS.md` the same day.

Either way, copy the image to `assets/maps/tiles.png`.

## A first map, step by step

These are editor steps, not code, so they are spelled out in full.

1. **Project.** *File → New → New Project…* and save it as `assets/dogemon.tiled-project`. The Project panel now lists what is under `assets/`.
2. **Tileset.** *File → New → New Tileset…*
   - Name: `tiles`. Type: *Based on Tileset Image*.
   - Source: *Browse…* to `assets/maps/tiles.png`.
   - Tile width and height: 32. Margin and spacing: 0.
   - Leave *Embed in map* unticked, so every room can share one tileset.
   - When it asks where to save, choose the file type *JSON tileset files* and the name `assets/maps/tiles.tsj`.
3. **Map.** *File → New → New Map…* (`Ctrl+N`)
   - Orientation: *Orthogonal*.
   - Tile layer format: *CSV*.
   - Tile render order: *Right Down*.
   - Map size: *Fixed*, and for a first try 8 tiles wide by 6 high.
   - Tile size: 32 × 32.
   - Save it with *File → Save As…* (`Ctrl+Shift+S`), unless the dialog has already asked: file type *JSON map files*, name `assets/maps/bedroom.tmj`.
4. **Layers.** In the Layers panel rename *Tile Layer 1* to `ground` (`F2`). Add a second with *Layer → New → Tile Layer* and call it `furniture`. Painting always goes to the layer that is selected.
5. **Paint.** Click a tile in the Tilesets panel, then:

   | Key | Tool |
   |---|---|
   | `B` | Stamp brush: paint the selected tile |
   | `F` | Bucket fill |
   | `E` | Eraser |
   | `R` | Rectangular select |
   | Right-click on the map | Pick up the tile under the cursor |
   | `Space` held, or middle button | Pan |
   | `Ctrl` + wheel | Zoom |
   | `Ctrl+G` | Show or hide the grid |
   | `H` | Dim every layer except the current one |

   `X`, `Y` and `Z` flip and rotate the stamp. Leave them alone for now. The reason is in "Check yourself".
6. **Export.** *File → Export As…* (`Ctrl+Shift+E`), file type *CSV files*, name `assets/maps/bedroom.csv`. From then on `Ctrl+E` repeats the export. *Edit → Preferences…* has *Repeat last export on save*, which makes `Ctrl+S` do both.

Three of those settings matter to code you will write. *CSV* keeps the layer data as readable numbers; the Base64 choices store it as one compressed string. *Fixed* gives every layer the same known size; an infinite map is stored in chunks. *JSON map files* is what chapter 12b reads directly.

## What the export contains

Tiled writes one file per tile layer and names it after the layer. These came from Tiled 1.12.2, from an 8 × 6 practice map with a wall around the edge.

*File: `bedroom_ground.csv`*

```text
1,1,1,1,1,1,1,1
1,0,0,0,0,0,0,1
1,0,0,0,0,0,0,1
1,0,0,0,0,0,0,1
1,0,0,0,0,0,0,1
1,1,1,1,1,1,1,1
```

*File: `bedroom_furniture.csv`, second line*

```text
-1,3,-1,-1,-1,4,-1,-1
```

- Rows run top to bottom, as in your text maps.
- Each number is a local tile ID, so it is also an atlas index.
- `-1` means the cell is empty on that layer.
- A map with a single tile layer exports as plain `bedroom.csv`.
- Object layers are not exported, and nothing in the file says which tileset an ID belongs to. For this stage, use one tileset per map.

## Language you need

### Text to numbers, and saying where it went wrong

*Demo*

```rust
#[derive(Debug, PartialEq)]
enum SeatError {
    NotANumber { row: usize, column: usize, text: String },
    BadTicket { row: usize, column: usize, value: i64 },
}

fn parse_seat(cell: &str, row: usize, column: usize) -> Result<Option<u32>, SeatError> {
    let value: i64 = cell.trim().parse().map_err(|_| SeatError::NotANumber {
        row,
        column,
        text: cell.to_string(),
    })?;
    if value == -1 {
        return Ok(None);
    }
    let ticket = u32::try_from(value).map_err(|_| SeatError::BadTicket { row, column, value })?;
    Ok(Some(ticket))
}

fn parse_row(line: &str, row: usize) -> Result<Vec<Option<u32>>, SeatError> {
    line.split(',')
        .enumerate()
        .map(|(column, cell)| parse_seat(cell, row, column))
        .collect()
}

fn main() {
    println!("{:?}", parse_row("104,-1,107", 0));
    println!("{:?}", parse_row("104,x,107", 3));
    println!("{:?}", parse_row("104,-7,107", 3));

    let row = parse_row("104,-1,107", 0).unwrap();
    let sold = row.iter().flatten().count();
    println!("{sold} of {} seats sold", row.len());
}
```

A cinema's seating plan: each seat holds a ticket number, or `-1` when nobody has bought it.

- `parse()` returns a `Result` whose error says what was wrong with the text but not where the text was. `map_err` replaces that error with one of yours. The closure can use `row` and `column` from the surrounding function, so the message can point at the cell.
- `-1` is a *sentinel*: a number that means "no number". Rust has a type for that idea. Turn the sentinel into `None` at the edge of the program, and nothing further in can forget to check for it.
- `u32::try_from(value)` is the checked conversion from the table in chapter 3. `value as u32` would turn `-7` into 4294967289 without a word.
- `.iter().flatten()` skips the `None`s. An `Option` can be iterated, as zero items or one.

## Design notes

- **A text map had a legend. An editor map has pictures.** Your chapter 5 grid stores what a tile *is*: floor, wall. The export stores which *picture* is in the cell. Something has to connect the two.
  - A function from tile ID to kind. Quick, and it breaks silently the day the tileset image is rearranged.
  - A layer whose only job is to say "blocked". Paint it with any tile, never draw it in the game, and any cell that is not empty stops movement. It does not care what the art looks like.
  - A property stored on the tile in the tileset. That needs the JSON, so it waits for chapter 12b.
- **Keep the grid type.** Write a second parser that produces the grid you already have. Walkability, drawing and next chapter's movement should not notice the change. If one of them does, it knows more about the file format than it should.
- **One layer per file.** A parser for one layer and a small function that combines layers into a room. Layers that disagree about width or height are a new error.
- **A tile ID is an atlas index.** The same `from_grid` as Ellie's sheet, with your tile size and the columns and rows of `tiles.png`. Layer order is drawing order.
- **Furniture, the spawn point and the stairs** had marker characters in the text map. There are none in a CSV. Until chapter 12b their cells live in code.
- **`include_str!` still works.** The path is relative to the source file, so from a file in `src/` an export is at `"../assets/maps/…"`. Cargo rebuilds when the file changes.
- **Generated files in git.** The exports are produced from `bedroom.tmj`. Committing them means a fresh clone builds without Tiled installed. Not committing them means they can never be stale. Choose one.

## Exercises

### 5b.1 Install and look around

**Done when:** `tiled --version` prints the version, the window opens, and you have found the Layers, Tilesets, Properties and Project panels. *View → Views and Toolbars* brings back any that are hidden.

### 5b.2 A project and a tileset

Follow steps 1 and 2. Then open `tiles.tsj` in a text editor and find `columns`, `tilecount`, `tilewidth` and `image`.

Predict: in a tileset four tiles wide, what is the local ID of the tile in the second row, third column? You will check the answer in 5b.5.

### 5b.3 Draw the bedroom

Draw the upstairs room from the outline at whatever size suits it: bed in a corner, desk against a wall, clock on a wall, staircase leading down. Decide which layer each thing belongs on, and settle the walkability question from the design notes before you finish, because one of the answers is a layer.

**Done when:** the map is saved, closing and reopening Tiled shows the same room, and `git status` lists the files you expect.

### 5b.4 Scratch practice

Run the demo. Then, predicting each result before you run it:

- What does `parse_row("104,,107", 0)` return? And `parse_row(" 104, 107 ", 0)`?
- Write `parse_plan`, which takes several lines and returns every row, or the first error.
- Add an error for rows of different lengths.

### 5b.5 Parse a layer

Export your map. Write the function from the text of one exported layer to your chapter 5 grid, or to whatever you decided a layer is. Test first, one failure at a time:

- Empty text.
- Something that is not a number. The error names the row and column.
- Rows of different lengths.
- A negative number other than `-1`.

Then check your prediction from 5b.2: paint that tile into the top-left cell, export, and read the first number in the file.

**Done when:** each failure has a test asserting the specific variant, and a test parses your real exported files.

### 5b.6 Layers into a room

Combine the layers into one room and implement your walkability decision.

**Done when:** tests cover a walkable cell, a blocked cell, a cell off every edge, and two layers of different sizes.

### 5b.7 Draw it with tiles

Replace the coloured squares from 5.5 with sprites cut from `tiles.png`. Your conversion from grid position to world position should not change.

**Done when:** the game window and the Tiled window show the same picture, upright and not mirrored, with furniture in front of the floor and Ellie in front of both.

<details><summary>Hint: thin lines flicker between tiles</summary>

That is the neighbouring tile in the atlas leaking in when a tile lands between screen pixels. Keep the zoom from 5.6 at a whole number and keep positions on whole pixels. `examples/2d/pixel_grid_snap.rs` shows a stricter cure.

</details>

### 5b.8 The loop

Turn on *Repeat last export on save*. Move the desk one cell in Tiled, save, and `cargo run`.

**Done when:** the desk has moved in the game and you did not open a source file. Time the loop from `Ctrl+S` to seeing it. Chapter 12b brings that to about a second.

### 5b.9 Stretch: export without the window

Tiled can export from the command line, which is how a script or a test can refresh every export at once:

*Config*

```text
tiled --export-map csv assets/maps/bedroom.tmj assets/maps/bedroom.csv
```

`tiled --export-formats` lists what it can write.

## Decisions

- **The map editor.** Record the pick, the facts in the table and the alternatives as an ADR. Its consequences include a tool that must be installed wherever maps are edited, and map files that no longer read as pictures in a diff.
- **Where walkability comes from.**
- **Whether exports are committed.**

## Check yourself

<details><summary>A layer file contains <code>7</code>. Which tile is that in an image four tiles wide?</summary>

Row 1, column 3, counting from zero: `7 / 4` is 1 and `7 % 4` is 3. It is the arithmetic from chapter 3, run backwards.

</details>

<details><summary>You press <code>X</code> to flip a tile, paint it, and the export shows <code>-2147483645</code> where you expected <code>3</code>. What happened?</summary>

Tiled records a flip by setting the highest bit of the number, and a 32-bit number with its highest bit set reads as negative when treated as signed. The tile is still 3 underneath. Chapter 12b shows how to separate the two. For now, a negative number other than `-1` should be an error that says "flipped or rotated tile" and gives the cell.

</details>

<details><summary>Why turn <code>-1</code> into <code>None</code> instead of storing the numbers as they come?</summary>

A grid of `i32` lets every function that reads it forget that `-1` is special, and the mistake only shows when an atlas index of `-1` is used. A grid of `Option<u32>` makes each reader say what happens for an empty cell, or it does not compile.

</details>

<details><summary>You painted the bed and it does not appear in the game. The game draws <code>ground</code> and <code>furniture</code>. Where do you look first?</summary>

At which layer was selected when you painted. Then at whether you exported after saving, and whether the game reads the file you think it does.

</details>

## Before you move on

- [ ] Tiled is installed and the project, tileset and bedroom map are committed.
- [ ] A tested parser turns an exported layer into your own types.
- [ ] The bedroom is drawn in the game from the editor's output.
- [ ] `*.tiled-session` is ignored by git.
- [ ] The ADR for the map editor is written.

Suggested commits: `docs(adr): tiled as the map editor`, `feat(assets): bedroom map and tileset`, `feat(map): parse exported layers`, `feat(map): draw rooms from the tileset`.

Next: [6. Walking in a world with walls](06-walking.md)
