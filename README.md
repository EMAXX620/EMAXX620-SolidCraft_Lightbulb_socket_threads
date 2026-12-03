LIGHTBULB SOCKET THREADS PLUGIN FOR SOLIDCRAFT
Version 1.6.0
======================================================================

<img width="1341" height="1144" alt="image" src="https://github.com/user-attachments/assets/560f30d3-0479-453a-8b83-c4d22ec62505" />


WHAT IT IS
----------
SolidCraft is a CAD program for designing 3D parts. This plugin makes
the screw end of a household lightbulb (the metal "cap" or "base" that
screws into a lamp), as a 3D-printable part.

It uses the real Edison thread from the lightbulb standards, not the
FDM 90° thread, so the part screws into an ordinary lampholder. You can
use it to make lamp adapters, plugs, holders, test fixtures, or anything
else that has to screw into a light socket.

Edison threads are round: each turn is two curved arcs that meet
smoothly. The plugin draws exactly that shape, at each standard's
measurements.


WHAT YOU NEED
-------------
  - SolidCraft (the desktop version).
  - The file lightbulb-socket-threads.zip. This is the plugin. Don't
    unzip it; SolidCraft installs the zip directly.

For the pictures beside the choices, SolidCraft 0.50 or newer. Older
versions (tested back to 0.45) still run the plugin, just without the
pictures.

The file lightbulb-socket-threads-source.zip is only needed if you want
to look at or change how the plugin works (see "THE SOURCE CODE"
below). You don't need it to use the plugin.


HOW TO INSTALL
--------------
  1. Open SolidCraft.
  2. Go to Preferences > Plugins.
  3. Click "Install plugin..." and choose lightbulb-socket-threads.zip.
  4. Click Install.

One new button appears on the ribbon (the toolbar along the top), in
the "Plugins" group:

  Bulb Base  - makes a lightbulb screw base as a new part

It's also in the Plugins menu, as "Bulb Base". The button has its own
icon: a lightbulb on its screw base.

To update to a newer version: in Preferences > Plugins, click Remove on
"Lightbulb Socket Threads", then install the new zip. Bases you made
with the old version stay as they were; to give them the new version's
changes, delete their features and run the plugin again.


HOW TO USE IT
-------------
  1. Click Bulb Base. A window opens with the settings below.
  2. Pick the base, set the options, and click Run.
  3. The base appears as a new body, standing on the ground plane at
     the origin, foot down, ready to print.

You don't need to select anything first. Every base is a separate new
body, so you can join it to the rest of your part afterwards (Combine),
or keep it separate.

The settings:

  Remember Settings/Use Last Settings
                Tick this to reuse the settings from the last time you
                ran Bulb Base in this design, instead of the ones in
                the window. The first time, nothing is saved yet, so it
                uses the settings in the window and saves those. Every
                run saves its settings in the design file, so they're
                still there after you save, close and reopen it. To
                change them, untick the box and run with the new
                settings.

  Bulb base style
                Which lightbulb base to make. The list shows a picture
                beside each choice. See "SIZES" below. Default: E26
                Medium (US), the standard American bulb. In Europe,
                the standard bulb is E27.

  Tolerance (clearance)
                How much smaller than the standard's largest size to
                make the thread, from 0.000 to 0.500 mm. Default 0.100.
                Every surface of the thread moves in by this much, so
                the printed base screws in without jamming.
                If it's too tight, raise it; if it's loose, lower it.
                0.000 is the largest base the standard allows.

  Thread length
                How long the threaded part is, in mm, including a
                0.6 mm plain band at the top. Leave it empty for the
                standard length of that base (for example 21 mm for
                E26). Make it longer if you need more to hold on to.

  Interior      Hollow (default): a cup, open at the top, so it uses
                less plastic and you can fit things inside it.
                Solid: filled all the way through.
                The list shows a picture of each.

  Wall thickness
                Only used for Hollow. How thick the wall is, measured
                in from the bottom of the thread grooves, and how thick
                the floor is. Leave it empty for auto (1.2 mm on the
                small bases, 1.3 mm on E26/E27, 2.0 mm on E39/E40).

  Remove foot to print flat
                A real bulb has a small round "foot" contact at the
                very bottom. Tick this to leave it off, so the base
                ends in a flat face that sits flat on the print bed.
                The bottom then rises at 45° straight up to the thread,
                so there's no lip or overhang on the first layers.

  Cut sides to lay flat
                Cuts two flat sides along the whole base, opposite each
                other, so it can be printed lying on its side instead
                of standing up. Lying down, the thread prints with its
                layers along the grooves, which can be stronger and
                smoother. The flats are placed so that nothing
                overhangs more than 45° when the base lies on one of
                them, so it needs no supports. About a third of the
                thread is cut away on each side; the rest still screws
                into the lampholder.
                With this ticked, a hollow base gets a diamond-shaped
                hollow (pointed at the top when lying down) instead of
                a round one, so it has no flat ceiling to bridge.
                Tick "Remove foot to print flat" as well for a base
                with no overhangs at all.
                In your slicer, lay the base down on either flat. (On
                the Z axis, the flats face the front and back.)

  Axis          Which way the base points: Z (default) stands it up on
                the ground plane. X or Y lays it along that axis.


SIZES
-----
  Choice                    Common name                Thread
  ------------------------  -------------------------  -------------
  E10 Miniature             flashlight, miniature      14 per inch
  E12 Candelabra (US)       candelabra, chandelier     10 per inch
  E14 Small Edison (EU)     European candelabra (SES)   9 per inch
  E17 Intermediate (US)     intermediate, appliance     9 per inch
  E26 Medium (US)           standard US bulb            7 per inch
  E27 Edison (EU)           standard European bulb      7 per inch
  E39 Mogul (US)            mogul, street/high-bay      4 per inch
  E40 Goliath (EU)          Goliath (GES)               4 per inch

The number after the E is roughly the diameter in millimetres.

E26 and E27 are close but not the same: E27's thread is a slightly
different shape and a little deeper. Pick the one for the lampholder
you have. The same goes for E39 and E40. US sizes follow ANSI C81.61;
European sizes follow IEC 60061-1 and DIN 40400.


PRINTING TIPS
-------------
  - Standing up (the default): nothing at the bottom of the thread
    overhangs, because the bottom cone carries on at 45° up into the
    thread. The round thread itself has slopes of up to about 50°,
    which most printers handle fine. The foot contact, if left on, is
    the only real overhang; tick "Remove foot to print flat" if your
    printer doesn't like it.
  - Lying down: tick "Cut sides to lay flat" and "Remove foot to
    print flat", and lay it on a flat. Nothing overhangs more than 45°.
  - Start with the default 0.100 mm clearance and adjust from there.
    A short test with a shorter Thread length saves plastic.
  - The plain 0.6 mm band at the top of the thread is deliberate. A
    real bulb has one too, and it keeps the top face simple, so you
    can extrude or sketch on it.


WHAT IT MAKES
-------------
From the bottom up: the foot contact (unless removed), a 45° cone (the
insulator), the threaded shell, and a 0.6 mm plain band at the top.
With Hollow, a bore from the top.

All the features go into one timeline folder named after the part, for
example "E26 0.100e bulb base". A second base of the same size in the
same design is named "E26 0.100e bulb base (2)", then "(3)", and so
on. The sketches are grouped and hidden at the end, so the design stays
tidy.


IF SOMETHING GOES WRONG
-----------------------
  "... takes a wall of at most N mm"
      The wall thickness is too big for that base. Use a thinner wall,
      or leave it empty for auto.

  "the N mm floor leaves no hollow ..."
      The floor would fill the whole thread. Make the wall thinner or
      the thread longer.

  "at least one and a half turns plus the 0.6 mm rim ..."
      The thread length is too short to make a thread. Make it longer,
      or leave it empty for the standard length.

  The printed base is too tight or too loose
      Raise or lower Tolerance (clearance), in steps of 0.025 or
      0.050 mm.

  "used the last settings saved in this design"
      Not an error: "Remember Settings/Use Last Settings" was ticked.
      Untick it to use the settings in the window.

  The pictures don't show
      They need SolidCraft 0.50 or newer. The plugin works the same
      without them.


THE SOURCE CODE (lightbulb-socket-threads-source.zip)
-----------------------------------------------------
You only need this to read or change how the plugin works.

How it works, in short: the plugin is a small program written in C and
compiled to WebAssembly (a format SolidCraft runs safely inside
itself). It can't draw anything by itself. It works by sending
SolidCraft the same commands you could run yourself: make a sketch,
revolve it into the base's shape, sweep the thread's shape around a
spiral and cut it from the base. The finished result is ordinary
SolidCraft geometry.

Files:

  plugin.json
      The plugin's description for SolidCraft: its name and version,
      the Bulb Base button, the settings it shows (with the pictures
      for each choice), which SolidCraft commands it may use, and its
      limits on time and memory. It is written by genmanifest.py.

  src/lamp.c
      The plugin itself, with the table of the eight bases and their
      standard measurements.

  icons/bulb_base.svg
      The button's icon.

  images/*.png
      The pictures beside the choices, rendered by SolidCraft from
      bases this plugin makes. test/pictures.py makes them again.

  genmanifest.py, build.sh, build_core.sh, splice.py, glue/, libc/,
  template/, wit/
      What builds the plugin from the C code. Run ./build.sh (it needs
      clang with the wasm32 target, wasm-ld and python3); the result is
      build/lightbulb-socket-threads.zip.

  test/
      The tests: a stand-in for SolidCraft that checks every command
      the plugin sends, overhang checks, and renders of the results.

  README.md
      The technical description: the thread measurements for every
      base, what each feature is, and notes on SolidCraft.

  CHANGELOG.md, CHANGELOG.txt
      What changed in each version.
