# small-weird-designs

Small, strange web toys. Each one is a single HTML file that does something a webpage probably shouldn't: it senses, remembers, or turns an everyday thing into something else.

No build step. No libraries. No images or fonts. Just vanilla HTML, CSS and JS.

<p align="center">
  <img src="screenshots/dust-remembers.jpg" width="49%" alt="Dust remembers">
  <img src="screenshots/thin-skin.jpg" width="49%" alt="Thin skin">
  <img src="screenshots/nothing-lasts.jpg" width="49%" alt="Nothing lasts">
  <img src="screenshots/loose-thread.jpg" width="49%" alt="Loose thread">
  <img src="screenshots/glass-sings.jpg" width="49%" alt="Glass sings">
</p>

## The pieces

| Piece | What it is | Try this first |
| --- | --- | --- |
| [**Dust remembers**](dust-remembers.html) | A desk that counts the time you were away. Leave a handwritten line, close the tab, and dust settles over it for as long as you were gone. | Drag to wipe the dust, press <kbd>Enter</kbd> to write, then hold the hourglass (or <kbd>T</kbd>) to age the room. |
| [**Thin skin**](thin-skin.html) | A full-screen soap film coloured by its thickness. | Drag to stir, tap to pop, hold still to feed it, use the arrow keys to tilt. Needs WebGL. |
| [**Nothing lasts**](nothing-lasts.html) | Words made of sand grains that crumble and pour when touched. | Touch the words, then type a new line to pour it. |
| [**Loose thread**](loose-thread.html) | A knitted swatch with a hidden picture (a cat, heart, star, moon, fish, mushroom, house, flower or ghost, picked at random), made from one single thread. Pull the loose end and it unravels row by row, piling up on the floor. | Grab the dangling end and pull. Then look for the pulsing loop near the top and tug it to run a ladder down the fabric. <kbd>R</kbd> re-knits. |
| [**Glass sings**](glass-sings.html) | Wine glasses on a wooden table, seen from above. Opens in chaos mode: twelve glasses to smash by tapping or flicking steel balls that bounce, hunt and chain into combos, then all pour back after a 2 second timer. The calm mode is gentler: rub a rim and the glass really sings, water trembling in waves, until you push it so hard it cracks and shatters. | Flick a ball at the glasses (or tap one, or press <kbd>1</kbd>–<kbd>5</kbd>). Switch to calm and circle a rim with your finger. Two glasses there are twins: sing one and watch the other. Tap "sing" to use your microphone or play music near it. Needs WebGL. |

[`index.html`](index.html) is the gallery: a list of the pieces with a live preview of each.

## Run it

Open `index.html` in a browser. That's it.

```sh
git clone https://github.com/rkeshri04/small-weird-designs.git
cd small-weird-designs
open index.html        # or just double-click it
```

Every piece works on desktop (mouse and keyboard) and on phones (touch), fills the viewport without scrolling, respects `prefers-reduced-motion`, and has a mute button where there's sound. Sound starts on your first interaction.

## What they have in common

- **One file each.** Copy it anywhere and it works.
- **The interaction is the point.** Something surprising should happen within three seconds of touching it.
- **Simulated, not animated.** Pixel buffers, springs, grains and shaders, with real pointer velocity.
- **Alive when untouched.** Each one already looks good, and moves on its own, before you do anything.

## Adding a piece

1. Drop a `lowercase-hyphenated.html` file in the repo root, with a `← back` link to `index.html`.
2. Add one line to the `PROJECTS` array in `index.html` (`title`, `file`, `tag`, `year`, `note`, `focus`, `zoom`). `focus` and `zoom` choose what the live preview crops to.
3. Take a 1440×900 screenshot into `screenshots/` and add it to this README.

## Browser support

Current Chrome, Safari and Firefox. Thin skin additionally needs WebGL.
