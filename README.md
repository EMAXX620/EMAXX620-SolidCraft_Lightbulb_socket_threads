# Lightbulb Socket Threads for SolidCraft


<img width="1341" height="1144" alt="image" src="https://github.com/user-attachments/assets/560f30d3-0479-453a-8b83-c4d22ec62505" />

Makes the screw base (the cap) of a household lightbulb as a new body, with the **real Edison
thread** of the chosen base, so it screws into an ordinary lampholder. One ribbon button,
**Bulb Base**, with a dropdown for the base style.

This is not an FDM90 thread. Edison threads are round: the standards define them as "two
circular segments tangent to each other and of equal radii". The plugin cuts exactly that form,
at each standard's pitch, arc radius and cap diameter.

| Base style | Name | Pitch | Arc radius | Major Ø (cap, max) | Minor Ø | Thread from |
|---|---|---|---|---|---|---|
| E10 Miniature | miniature, flashlight | 1.814 mm (14 tpi) | 0.533 mm | 9.525 | 8.514 | ANSI C81.61 / IEC 7004-22 |
| E12 Candelabra (US) | candelabra | 2.540 mm (10 tpi) | 0.792 mm | 11.811 | 10.538 | ANSI C81.61 / IEC 7004-28 |
| E14 Small Edison (EU) | SES, European candelabra | 2.822 mm (9 tpi) | 0.822 mm | 13.890 | 12.289 | IEC 7004-23 / DIN 40400 |
| E17 Intermediate (US) | intermediate | 2.822 mm (9 tpi) | 0.897 mm | 16.535 | 15.162 | ANSI C81.61 / IEC 7004-26 |
| E26 Medium (US) | medium, standard US | 3.629 mm (7 tpi) | 1.194 mm | 26.340 | 24.669 | ANSI C81.61 / IEC 7004-21A |
| E27 Edison (EU) | ES, standard European | 3.629 mm (7 tpi) | 1.025 mm | 26.450 | 24.259 | IEC 7004-21 / DIN 40400 |
| E39 Mogul (US) | mogul | 6.350 mm (4 tpi) | 2.301 mm | 39.497 | 36.956 | ANSI C81.61 / IEC 7004-24A |
| E40 Goliath (EU) | GES | 6.350 mm (4 tpi) | 1.850 mm | 39.500 | 35.900 | IEC 7004-24 / DIN 40400 |

US sizes take their pitch, radius and diameters from the American lamp-base thread table (NBS
Handbook H28, the basis of ANSI C81.61). European sizes take theirs from IEC 60061-1 and
DIN 40400. The thread depth follows from the pitch and radius, h = 2r − √(4r² − (P/2)²). That
gives the standards' minor diameters to within 0.005 mm. Diameters above are at 0.000
clearance.

E26 and E27 share a pitch but not a profile: E27's arcs are tighter and its thread deeper. Pick
the one for the lampholder you have. Likewise E39 and E40.

## Install

1. In SolidCraft (desktop), open **Preferences > Plugins** and choose **Install plugin…**
2. Pick `lightbulb-socket-threads.zip`. The plugin needs no files, folders or special
   permissions.
3. **Install**. A **Bulb Base** button appears in the ribbon's **Plugins** group and in the
   **Plugins** menu.

## Settings

- **Bulb base style**: one of the eight bases above. Default E26 Medium (US).
- **Tolerance (clearance)**: 0.000 to 0.500 mm, default 0.100. Every surface of the thread
  moves in by this much, keeping its shape. 0.000 is the standard's largest cap; real
  lampholders are made about 0.1 mm larger on the radius. Raise it if your printer prints
  outside surfaces oversize, or if the base is tight.
- **Thread length**: the length of the shell, including its 0.6 mm plain rim at the top. Empty = the standard length for the base
  (E10 9, E12 13, E14 16, E17 16, E26 21, E27 22, E39 32, E40 35 mm). That is at least the
  standards' minimum screw length (E26 19.56, E27 22.0).
- **Interior**: `hollow` (default) is a cup open at the top. `solid` is filled.
- **Wall thickness** (hollow only): the wall left inside the thread's root, and the floor's
  thickness above the insulator. Empty = auto, 5% of the base's diameter but at least 1.2 mm
  (E10–E17 1.2, E26/E27 1.3, E39/E40 2.0). Too thick a wall for the base, or a floor that would
  fill the whole thread, is refused with the largest wall that fits.
- **Remove foot to print flat**: leaves off the foot contact, the button at the bottom. The base
  then ends in the insulator's flat face and prints flat on it, with the 45° cone rising straight
  from that face (no lip). Every Edison base has a foot, so
  the option works on all of them.
- **Cut sides to lay flat**: cuts two opposite flats along the whole base, so it prints lying on
  its side with nothing overhanging more than 45°:
  - **Flats**: each flat is where the thread's *root* meets it at 45°, so the flats are 0.707 ×
    the minor diameter apart (E26 at 0.100: 17.3 mm). The bottoms of the grooves are the surfaces
    nearest the axis, so every surface of the thread is then 45° or steeper. About a third of the
    thread is cut away on each side; the rest still engages the lampholder.
  - **Insulator**: a single 45° cone from its bottom face to the thread, with no flat disc,
    because a round rim smaller than the thread would face nearly straight down above the bed.
  - **Hollow**: a diamond with 45° peaks towards the flats instead of a round bore, so it has no
    flat ceiling, and the wall stays at least the set thickness everywhere. A wall too thick to
    leave a hollow is refused with the largest that fits.
  - **Foot**: the foot contact still stands off the bed. Tick Remove foot to print flat as well
    for a base with no overhangs at all (checked by voxelizing every base lying on a flat).
  - Lay the base on either flat in your slicer. On Z the flats face ±Y.
- **Axis**: the base points along +axis from the origin, foot first. On Z it stands on the XY
  plane, ready to print.
- **Remember Settings/Use Last Settings**: as in FDM 90° Threads. The last settings are saved in
  the design; with the box ticked they are used instead of the dialog's.

The agent and CLI can also pass `x`, `y`, `z` (the base point) and `body_name`. These are never
remembered.

## What it builds

From the bottom up, on Z:

| Part | |
|---|---|
| Foot contact | a button of the base's contact diameter (E26/E27 10 mm, 1.2 mm high), with a 0.2 mm chamfer |
| Insulator | a 45° cone that runs up to the thread's crests, so it prints without support either way up. With the foot, it starts with a short flat disc under the contact; without the foot (or with flats), it is all cone, straight from the bottom face |
| Screw shell | the Edison thread, starting out of the cone (as a real cap's rolled lead-in does), up to 0.6 mm below the top, then a plain rim (as a real cap has, where it is crimped to the glass) |
| Hollow | a bore from the top, leaving the wall inside the root and a floor above the insulator |

The insulator and foot sizes are typical caps', not gauged dimensions: in a lampholder only the
thread and the centre contact touch the base.

| Feature | |
|---|---|
| *… profile* sketch | the thread's profile, made first (see the thread row) |
| *… foot* (or *… insulator*): sketch + **Revolve** (new body) | the blank: foot contact, insulator, the cone up to the crests, and the shell |
| **Coil** of *… profile* (lines and 3 arcs), *… trim* **Cylinder**, **Combine** (cut) | the Edison thread, from 30% of its depth up the cone to 0.6 mm below the top |
| *… hollow* **Cylinder** (cut) | the bore, with Interior hollow |
| *… hollow*: sketch (a diamond) + **Extrude** (cut) | the bore instead, with Cut sides to lay flat |
| *… flats*: sketch (2 rectangles) + **Extrude** (cut) | Cut sides to lay flat |

Printed standing, nothing at the start of the thread overhangs: the cone carries on at 45° to
the crests, and the first groove is cut into the cone. (Like any Edison thread, the round
flanks themselves are about 50° at their steepest.)

The thread profile is drawn with SolidCraft's three-point arcs, so each of the standard's arcs is
one true arc. The Coil is a screw sweep with one wall per profile edge, so each turn of thread
is three smooth helical faces: the root and the two crest flanks. There is also a hair-thin strip
on the crest, 1% of a pitch wide, because a coil's section must be narrower than its pitch. The
cut thread is within about 0.006 mm of the standard form on every base.

As in FDM Bolt & Nut Designer 2.4.0, all the features go into one timeline folder named after
the part (for example *E26 0.100e bulb base*). A second base of the same size and clearance in
the same design is named *E26 0.100e bulb base (2)*, then *(3)* and so on, because SolidCraft
requires every sketch, feature and body name to be unique. Its two sketches go into one browser group of
the same name, and the sketches and the group are hidden at the end. If SolidCraft refuses any of
that, the base is still made and a note says so.

## Notes on SolidCraft

Tested by running the plugin in SolidCraft 0.44.1 itself (its command-line build), for every
base, then extruding the finished part's top face, bottom face and flats:

- The thread stops 0.6 mm below the top. Where a thread ran out through the top face, Extrude
  and Press Pull on that face failed with "1 profile points are given, but Sketch1 has 0
  profiles". SolidCraft can't copy those curved edges into a sketch as a closed loop: its
  fitted curves miss each other by about 70 nanometres.
- With Cut sides to lay flat, the flats are cut before the thread. Cut afterwards, SolidCraft
  could leave a flat as a surface that isn't quite a plane, and Extrude refused it as "not
  planar".

- Before making anything, the plugin reads every sketch, feature and body name in the design
  (`document.inspect`) and picks a part name none of them clash with. SolidCraft 0.45 needs all
  those names to be unique, and ends a plugin's run at the first command it refuses, so the
  plugin can't try a name and fall back.

## Icon

`icons/bulb_base.svg` is the Bulb Base button's icon, named by `x-solidcraft-icon` in the entry's
input schema. It follows SolidCraft's icon rules (64×64 viewBox, palette role colours only), so
it follows the app's light and dark themes; `plugin.check` validates it.

## Pictures

Bulb base style and Interior show a picture beside each choice (`x-solidcraft-image` on each
`oneOf` option, SolidCraft 0.50+), as FDM Bolt & Nut Designer does. `images/*.png` are 340 px
renders by SolidCraft (`solidcraft-cli render`) of bases this plugin makes: one solid base per
style, and an E26 hollow and solid for Interior. `test/pictures.py PLUGIN_DIR OUT_DIR` makes them
again (it runs the plugin, saves the design, renders it and crops the part to a square). Older
SolidCraft versions ignore the pictures.

## Building from source

`./build.sh` (clang with the wasm32 target, wasm-ld, python3), as FDM Bolt & Nut Designer.

- `src/lamp.c`: the plugin. Host calls, timeline folder, browser group, hiding and remembered
  settings come from FDM Bolt & Nut Designer 2.4.0. The Edison thread is new.
- `src/json.c`, `glue/`, `libc/`, `splice.py`, `template/`: FDM Bolt & Nut Designer's, unchanged.
  The plugin uses `atan2` for its arcsine (the mini libc has no `asin`).
- `genmanifest.py`: writes `plugin.json`. Its base labels must match `BASES[]` in `src/lamp.c`.
- `test/mockhost.mjs`: runs the core module against a mock SolidCraft. `test/scene.py` replays
  the commands as solids. `test/overhang.py` voxelizes a lay-flat run lying on a flat and
  counts anything overhanging more than 45°. `test/render.py` renders a run and measures the cut thread against the
  analytic Edison form. `test/matrix.py` runs every base × interior × foot option, checks the
  diameters against the standards, and runs the error cases.


## License

[MIT](LICENSE)
