# Changelog

Brick Bag Merge uses [semantic versioning](https://semver.org). While the version
starts with `0.` the app is in beta: new features bump the middle number, fixes bump
the last one. It becomes `1.0.0` once it's stable.

Builds before 0.8.3 showed a plain build number in the header (v39 to v46). Each
version below lists that old number and the commits it covers.

## 0.24.0 (2026-12-27)
- New Activity button next to Undo. It opens a list of your last 30 changes to the
  open set, newest first, each in words with the part's photo and when it
  happened: "Picked 10 × Brick 2 x 4 (Red)", "Into bags 1, 2", "Flagged 1 missing:
  Plate 1 x 2 (White)", "Unticked Bag 2".
- Each entry has its own Undo, which takes back just that change and leaves the
  ones after it alone. Undo an early "Picked 2 × Plate" after picking 1 more and
  you keep the 1.
- The Undo button works the same way, taking back the newest entry. Undo history
  is now saved on the device, so it survives a refresh or reopening the app. It
  isn't synced. Choosing the other device's version in a sync conflict clears it.
- On phones, Activity floats above the round Undo button and both appear once
  there's something in the list.

## 0.23.0 (2026-12-26)
- New Undo button. It takes back the last change to the open set's picks, missing
  flags or bag ticks, one step at a time, up to 30 steps back. That includes picks,
  Enter amount, Edit total, Reset (one part or the whole set), Flag missing and
  ticking or unticking bags. A short message says what was undone ("Undone: Plate 2
  x 4 (Red)"). Searching, filters and other view settings aren't steps.
- On tablets Undo sits in the header next to the sync button, greyed out when
  there's nothing to undo. On phones it's a round button floating at the bottom
  right, shown only when there's something to undo, so the header keeps the full
  app name. Ctrl+Z works too.
- Undo history lasts while the app is open. It's cleared when a newer version
  arrives from another device.

## 0.22.6 (2026-12-26)
- With Hide completed on, completed bags can't stay selected. Turning it on unticks
  any finished bags, and a bag you finish while it's on is unticked as it
  disappears. Turning it off doesn't tick them again, and you can still tick a
  finished bag yourself while it's off.

## 0.22.5 (2026-12-26)
- In the Bags panel, Hide completed bags and Select all swapped places. Hide
  completed bags is now a switch in the panel header, labelled "Hide completed" so
  it fits beside "Bags" on tablets. Select all sits under the pills.

## 0.22.4 (2026-10-08)
- Fixed: Keep screen on could stay active after you'd turned it off. With the app
  open in two windows (a Chrome tab and the installed app, say), a window that was
  in the background still thought it was on. When it came back to the front it
  kept the screen on again, and anything it saved switched the setting back on.
  Every window now follows the saved setting straight away.

## 0.22.3 (2026-10-08)
- Swatch edges are see-through over the swatch's own colour: 30% white in dark mode
  (each edge is a slightly lighter shade of its colour) and 30% black in light
  mode (a slightly darker shade).

## 0.22.2 (2026-10-08)
- Bag tags with the blue outline (bags selected in the Bags list) use the main text
  colour: white in dark mode, near-black in light mode.
- Colour swatches have a stronger edge that contrasts with the theme: light in dark
  mode, dark in light mode. Black now shows up in dark mode, and White in light mode.
- Grey dividers and outlines (buttons, fields, tags, panels, rows) are a little
  stronger.

## 0.22.1 (2026-10-08)
- "Enter pick amount" is now "Enter amount", with the pencil icon in front (the
  same pencil as Edit total).

## 0.22.0 (2026-10-08)
- The bag toggle beside the picked count says "Show bags", and "Hide bags" once
  it's open.
- Edit total moved inside it, as the first thing you see when it opens.
- Each bag is a tag like the page's other tags ("Bag 2: 0/4"). A bag you've
  selected in the Bags list gets a blue outline; the rest keep the normal outline.
  A finished bag adds a green tick, and its text stays the usual tag colour.
- Grey text on tags is a little stronger: lighter in dark mode, a touch darker in
  light mode. That covers the colour and category tags, the bag tags, the counts
  on the view filters and the pills in the Bags panel.

## 0.21.1 (2026-10-08)
- The bag list reads "Bag 9: 0/1", with a colon after each bag, and the counts are
  a step lighter than the bag names.

## 0.21.0 (2026-10-08)
- Part rows show how many bags the part is in ("4 bags") with a small arrow, right
  after the picked count. Tap it to open the bag list ("Bag 2 0/4 · Bag 3 2/2 ✓ …").
  It starts closed, and stays open while you pick or search until you close it.
  Edit total sits right after it, on the same line where there's room.
- In the bag list, the green tick now comes after the count ("Bag 3 2/2 ✓"), as in
  the Bags panel, so every line starts with a bag name.
- "Pick some…" is now "Enter pick amount".
- Printing still shows every bag for each part.

## 0.20.0 (2026-10-08)
- New "Hide completed bags" switch in the Bags panel. Bags with every piece picked
  drop out of the list, and a bag you finish goes as soon as its last piece is
  picked. If every bag is done, the list says so. While it's on, Select all only
  ticks or unticks the bags you can see; the pills still count every bag. The
  switch is remembered on each device and isn't synced.
- Reset, Flag missing and Remove flag are now the same width on every screen up to
  820px wide (tablet portrait and phone landscape too), not just on phones.
- Fixed: on small phones, a part with all three of those buttons squeezed "Flag
  missing" until its text spilled out of the button. When they don't fit on one
  row now, they wrap onto a second row, still the same width.

## 0.19.0 (2026-10-08)
- Each part row lists every bag the part is in, with how many you've picked from
  each: "Bag 1 4/4 · Bag 2 0/6 · Bag 3 0/2". Selected bags are in bold, and a bag
  whose share is all picked turns green with a tick. This replaces "6 more in
  bag 2", which only showed bags you hadn't selected.
- The Categories and Colours lists offer every category and colour in the set, not
  only the ones in the selected bags, so you can set a filter first. If nothing
  matches, the list says "No matching parts".
- The greys have no tint now, in light and dark mode: backgrounds, cards, lines and
  grey text. They used to be a slightly cool grey.
- Edit total is a small button labelled "Edit total" (with the pencil), still right
  after the picked count.
- The "bags selected" and "total pieces" pills in the Bags panel are much smaller.
- On phones, Reset and Flag missing (and Remove flag) are the same width.
- The filters are in three rows: the search box on its own, then Categories and
  Colours side by side, then Sort, Image size and Remaining parts threshold (these
  wrap onto more lines on phones).
- Categories and Colours stay one line high. Picks that don't fit show as "+3" (on
  narrow phones the field says "4 selected"). The search box in the list shows all
  your picks, each with its ×. Tapping the box is still the only thing that brings
  the keyboard up.
- Fixed: on phones, the Colours list could run off the right edge of the screen.
- Searching ignores spaces in sizes: "4x4", "4 x 4" and "4×4" all find
  "Plate 4 x 4". The searches in the Categories and Colours lists do too.

## 0.18.0 (2026-10-08)
- Searching parts no longer freezes on big sets. Letters show up as you type and the
  list updates once you pause (a quarter of a second after the last letter), instead
  of after every letter. Rows that haven't changed are reused rather than rebuilt.
  In a test with 20 bags (640 parts) all selected, on a CPU slowed to tablet speed:
  each letter used to freeze the app for 1.3 to 2.2 seconds; now the filtered list
  shows about 0.35 s after you stop. Clearing the search went from 1.5 s to 0.5 s,
  and a pick from 3 s to 0.3 s.
- The Categories and Colours fields can't be typed into anymore. Tapping one opens
  its list, which has its own search box at the top ("Search colours"). That box
  isn't selected when the list opens, so the keyboard only comes up if you tap it.
  A search with no results says "No matches". With nothing picked, the field shows a
  down arrow.
- On a phone, when the field is near the bottom of the screen, the page scrolls up
  so the whole list is in view.
- The Search parts box gets the same blue outline as Categories and Colours while
  it has text in it.
- Pick some… and Edit total no longer put the cursor in the amount box, so the
  keyboard stays down. Use − / +, or tap the number to type one.
- The X in Search parts clears it without bringing the keyboard up.
- Backspace no longer removes the last chip, since the field has no text box. Use
  the chip's × or the X instead.

## 0.17.1 (2026-10-08)
- Fixed: tapping an option in the Categories or Colours list brought the keyboard
  back. Now the keyboard only comes up when you tap the text box itself. Picking
  from the list closes the keyboard, and the list stays open for more picks.
  Tapping the chips or the empty part of the field opens or closes the list without
  the keyboard.
- Escape closes an open filter list from anywhere, not only from inside the text
  box.
- In the Pick some… and Edit total dialogs, "4 of 59 picked so far" is yellow, or
  green once the part is complete.

## 0.17.0 (2026-10-08)
- The "Changes on two devices" dialog shows each device as a radio option, with when
  it last changed things and what it holds. The newer one starts selected and is
  marked Latest. The button says what will happen ("Use Android phone’s" or "Keep
  this device’s").
- The app now notes when this device last changed synced data, so it can tell which
  version is newer. Changes made before this version have no time, so in that case
  this device starts selected as before.

## 0.16.0 (2026-10-07)
- New "Pick some…" button beside Pick remaining and Pick N. It adds to what you've
  already picked: "Enter amount to pick", with − / + buttons, starting at the Pick N
  number. It shows which bag needs how many ("Bag 2 needs 12 · 4 of 59 picked so
  far") and what the total will be ("Picked will be 5 of 59") before you tap
  "Add 1". Earlier picks stay in their own bags.
- Setting the total moved to a pencil right after the "4/59 picked" count ("Edit
  total picked", same − / + layout, "Save total"). It used to sit among the buttons
  that add, which made it look like it added too. It's also there on finished parts,
  so you can fix an over-pick.
- When the remaining-parts threshold is met, Pick remaining becomes the solid yellow
  button and Pick N becomes the yellow outline.
- All text buttons now use the same type as the main Pick button (toolbar and dialog
  buttons were a little larger and lighter).

## 0.15.0 (2026-10-06)
- The Categories and Colours filters show what you've picked as small chips inside the
  field (colours keep their swatch). Each chip has its own × to remove it, and the
  field grows to fit them.
- Picking a value from the list adds its chip and clears whatever you'd typed, and
  the full list comes back for the next pick. Enter picks the first match and
  Backspace in an empty field removes the last chip.
- The X in a filter now clears the picked values and any typed text. It also shows
  as soon as you type.
- Both filter lists are in alphabetical order. Colours used to be ordered by
  BrickLink colour number.

## 0.14.4 (2026-10-06)
- "Brick Architect ↗" and "Brickset ↗" no longer split across two lines, and neither
  does "Part 3001" with its copy button. When the row is too narrow, a whole link
  moves to the next line, and that line doesn't start with a stray "·".

## 0.14.3 (2026-10-06)
- The colour tag now comes before the category tag on part rows, and in the part
  summary at the top of the custom-amount and Flag missing dialogs.

## 0.14.2 (2026-10-06)
- Fixed: the Remaining parts threshold box (and other boxes) offered saved passwords
  and codes. Chrome had grouped every box on the page into one login form with the
  GitHub token field. The token field now has a form of its own, so it's the only
  place passwords are offered, and autofill is off on every other box.

## 0.14.1 (2026-10-06)
- The green "Picked" button on finished rows is now a green outline instead of a solid
  green fill, matching the outlined "Pick remaining" button. In light mode it uses a
  darker green so the text stays readable.

## 0.14.0 (2026-10-06)
- Settings → Keep screen on stops the screen from going to sleep while the app is
  open. Android lets go of it when you switch away or turn the screen off, and the
  app takes it back when you return. It's remembered on each device and isn't
  synced. If the device refuses (battery saver, say), the menu says so.

## 0.13.0 (2026-10-05)
- Progress bars are yellow while there's still picking to do and turn green at 100%,
  along with their numbers ("520 / 520 · 0 left"), with the green tick before the
  percentage.
- Each bag in the Bags panel has a thin progress bar under its piece count, yellow
  until the bag is done, then green.
- A settings button (gear) replaces the light/dark button. Its menu has a Dark mode
  switch and Refresh app, which reloads to the latest version (it saves any changes
  waiting to sync first).
- "Bags selected" and "Total pieces" moved into the Bags panel. "Part types" and
  "Picked" are gone ("Picked" counted fully picked part types, not pieces). Select all
  moved up next to the Bags heading.
- Fixed: on tablets in landscape, the end of the Bags list could sit below the bottom
  of the screen until you'd scrolled the parts list right down. The panel now always
  fits on screen, so its last bag can always be scrolled into view.
- Ticking Show progress no longer resizes the Bags panel; it just moves down with the
  header.

## 0.12.0 (2026-10-05)
- Picking more of a part that's flagged missing asks about the flag first:
  "Pick and remove flag" if you found them, "Pick, keep flag" if they're still
  missing (say you picked that part for another bag), or Cancel. Picking every last
  one always clears the flag.
- Flagged parts get a "Remove flag" button next to "Flag missing". The button in the
  Flag missing dialog is called "Remove flag" too (it was "Mark all found (clear)").
- Each bag in the Bags panel shows its picked pieces on a second line under the
  name ("12 / 145 pieces"), with a green tick next to the name once it's complete.
- On phones the Reset / Flag missing / Remove flag buttons share the row evenly, and
  question dialogs stack their buttons full width.

## 0.11.0 (2026-10-05)
- The progress bars are back in the header, behind a "Show progress" switch to the
  right of the sync button. Tick it and the header grows to show both bars (selected
  bags and whole set); untick it to get the space back. The sticky footer is gone.
  The switch is remembered on each device and isn't synced.
- The header stays on one row at every width. On narrower screens the tagline goes,
  then the sync label, and on phones "Show progress" becomes an icon button.
- On phones each progress bar sits under its own numbers so nothing runs off the
  screen.
- Fixed: on 360px-wide phones the part list ran 8px past the right edge of the
  screen.
- Fixed: in light mode the empty part of a progress bar was almost invisible.

## 0.10.5 (2026-10-05)
- Fixed: the custom amount (pencil) was capped at the selected bags' total, so
  entering 10 for a part with 8 in the selected bags and 30 overall saved 8. The
  number is now your total for the part, up to everything in all bags; selected
  bags fill first, then the others. The dialog says so when other bags are involved.

## 0.10.4 (2026-10-05)
- Fixed: on wide screens the Bags panel ran behind the sticky footer, hiding the
  last bags. It now fits between the header and footer, and its list scrolls
  inside it (or shows every bag when there's room).

## 0.10.3 (2026-10-05)
- The stacked progress bars moved to a sticky footer along the bottom of the screen;
  the header is back to a single row.

## 0.10.2 (2026-10-05)
- Fixed: picking a custom amount (pencil button) marked the whole bag as done, so
  the row showed as fully picked with no way to pick the rest. Rows now show how
  many are still to get and a Pick button for them; entering 0 leaves the part
  unpicked; half-picked parts count as Unpicked.
- Enter on the keyboard confirms the custom-amount and Flag missing dialogs.

## 0.10.1 (2026-10-05)
- The two progress bars moved from the floating footer into the header, stacked:
  beside the title on wide screens, on their own row under it on narrower ones.

## 0.10.0 (2026-10-05)
- Floating progress bar at the bottom of the screen: pieces picked and left for the
  selected bags, and for the whole set.
- The header now stays at the top however far you scroll (it used to scroll away
  after the first screen).

## 0.9.0 (2026-10-05)
- Copy button next to each part number: tap it to copy just the number (it shows a
  green tick when copied).

## 0.8.3 (2026-10-05)
- Tapped part photos scale up to fill the screen instead of staying at their small
  original size, and refit when the device rotates.
- Photo captions say "Part 57539", matching the rows.
- Semantic versioning, with a Beta badge in the header.
- On phone-width screens the version sits under the title instead of the tagline.

## 0.8.2 (2026-09-27), was v46 (`de8bd32`)
- Sync button shows a tick cloud when synced and an x cloud on errors, with a
  "Synced … ago" label.
- Reset moved into the toolbar next to Print.
- "Open gist" button text is white in dark mode.

## 0.8.1 (2026-09-27), was v45 (`37b83f9`)
- Removed the per-bag line from part rows; 8px gaps between detail rows.

## 0.8.0 (2026-09-27), was v44 (`496622c`)
- Sync sets and picking progress between devices through a private GitHub Gist.
- Installable as a Chrome app, and works offline.
- Filter control labels use the same type as the bag list.

## 0.7.3 (2026-09-27), was v43 (`8b7a9b2`)
- Filled circle check for picked parts; part numbers labelled "Part 3022".

## 0.7.2 (2026-09-27), was v42 (`f861c5d`)
- Bigger colour swatches and progress icons; part number moved beside the links.

## 0.7.1 (2026-09-27), was v41 (`e61b70b`)
- One checkbox style and one clear-button style everywhere; yellow kept for picking
  actions only; the set name became a text-only heading.

## 0.7.0 (2026-09-26 to 27), was v40 (`44f5c86` to `f2843ec`)
- Colour swatches, multi-select category and colour filters, colour-aware Brickset
  links, and a Select all checkbox for bags.
- Text 20% larger; blue (#127ab8) for secondary controls.

## 0.6.0 (2026-09-26), was v39 (`f788540`)
- Version number shown in the header; picking by bag became the only pick model.

## 0.5.0 (2026-09-26, `f099cb3` to `2c8c0d6`)
- Pick by bag: partial picks, missing-part tracking with Flag missing, BrickLink
  colour names, and All / Unpicked / Picked / Missing views.

## 0.4.0 (2026-09-23 to 24, `a5d8547` to `0bb9721`)
- Part row redesigns: completed-row state, per-row reset, category tags, and an
  enter-an-amount dialog.

## 0.3.0 (2026-09-23, `255f2bb` to `a87ee08`)
- Mobile fixes (file picker, wrapping rows), per-part undo, and an adjustable
  low-remaining highlight.

## 0.2.0 (2026-09-22, `9ae5483` to `a208178`)
- Grab tracking per bag, filters, image sizes, other-bag info, and grab controls.

## 0.1.0 (2026-09-22, `999a7b6`)
- First version: import BrickStore .bsx bags into one combined pick-list with part
  photos, names, categories and Brick Architect links.
