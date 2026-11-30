# ABRAR

ABR in shared AR. This is the [Locator](https://github.com/GregAbram/Locator)
with ABR: data from a [DataManager](https://github.com/GregAbram/DataManager),
styled in `abr_server` (colormaps, glyphs, textures), appears at a fixed place
in the room, the same place for every viewer on Quest 3 and iPhone. It's the
ABR counterpart of [PVAR](https://github.com/GregAbram/PVAR), which shows the
same data as ParaView colored it, at the same place and size.

Unity 6000.3.10f1, with [edu.tacc.apriltags](https://github.com/GregAbram/AprilTags),
and ABREngine and the DataManager package from the DataManager repository
(pinned to one commit in `Packages/manifest.json`). For how the pieces fit
together, see `OVERVIEW.md` in the DataManager repository.

## Using it

1. Find the room as with Locator. On a Quest where the room was surveyed with
   Survey, that's automatic; otherwise scan the room code. Then look at two
   tags. The room's guides (status, tag markers, reference posts) hide 3 s
   after it's anchored; **Y** brings them back.
2. Run a DataManager and `abr_server` (see the DataManager user guide), and
   style the current state. ABRAR finds the DataManager by discovery, also when
   it's restarted on another machine; a room code that names one ("host" or
   "host:port") is used instead. Browser edits appear as you make them.
3. **Right thumbstick:**
   - **Left and right** step through time, for every app on the state. A
     flick moves one step, holding repeats, and stepping stops Play.
   - **Up and down** switch this headset to another state. A label below your
     line of sight names it, with its place among the states sorted by name
     ("GDA-bake, 2 of 5").

The other Quest controls come from the AprilTags package: **A** scans now,
**B** re-anchors, **X** forgets learned tags, and the left trigger scans a room
code.

ABRAR keeps what the DataManager sends in a store on the device
(`/sdcard/DataManager/store` on Quest, shared with PVAR and the DataManager
example apps), and goes on showing it when the DataManager can't be reached; a
label says so. Only timesteps that have been shown are kept, so play a bake
through once while connected to keep all of it. On Quest the app needs All
files access for that store and for the shared room, once per install:

```bash
adb shell appops set edu.utexas.tacc.abrar MANAGE_EXTERNAL_STORAGE allow
```

## Where the data goes

`ABR` (under `Room`) is at (0, 1.4, −2) in the room's frame. With a room
surveyed from a `room_base.json` (AprilTags 0.8), the origin is on the floor
below the reference tag, +X is to the right facing it and +Z runs into its
wall: the data's center is 1.4 m up and 2 m out from that wall. It's 1 m
across: ABR fits the data to -1..1, and `ABR` is scaled 0.5. ABR turns the data
so ParaView's +Z is up (`ABRConfig.upAxis`), as PVLink does in PVAR. To place
the data elsewhere, move `ABR` in the scene.

## Performance on Quest

ABR's glyphs can be far more than a Quest can draw, so ABREngine limits them:

- Only the glyphs **Glyph Density** keeps are sent to the GPU.
- `GlyphLod` keeps all glyphs within a triangle budget each frame. It uses the
  finest glyph mesh that fits, lowers the budget while frames run long, and
  thins the glyphs when even the coarsest mesh doesn't fit. The budget is
  `ABRConfig.glyphTriangleBudget`: 0 (the default) means 1.2 million on Quest,
  and −1 means no limit.
- In the logcat, `[ABR GlyphLod]` lines report level changes, and every 10
  seconds the glyph triangles, the level, the budget and the frame time.

## Building

Menu **Tools > ABRAR**, or batchmode `ABRARApp.BuildIOS` / `ABRARApp.BuildQuest`
(see the Locator README). Bundle ID `edu.utexas.tacc.abrar`. New scenes get
their ABR objects from `Assets/Editor/ABRARContent.cs`. Quest builds use MSAA
off, no shadows and a 0.8x resolution limit (AprilTags README: Performance on
Quest).

The DataManager repository is private, so Unity needs your GitHub sign-in to
download its packages. After changing their pin, open the project in the
Editor once so it fetches them; a batch build run over ssh can't sign in.

This repository uses Git LFS for images and models.

## Scripts

| File | What it does |
|---|---|
| `Assets/Scripts/ABRARDataManager.cs` | Points ABREngine at the room's DataManager and caches it on the device. It copies the engine's config the first time, and sets the copy up so ABR's schema is loaded. |
| `Assets/Scripts/ABRARThumbstick.cs` | The Quest right thumbstick (time and state) and its label. |
| `Assets/Scripts/ABRARStatusToggle.cs` | Hides the room's guides after anchoring; **Y** toggles them. |
| `Assets/Editor/ABRARApp.cs` | App info and the build menu. |
| `Assets/Editor/ABRARContent.cs` | What new scenes get: the `ABR` object and the DataManager link. |
