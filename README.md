# Reef Aquarium

An interactive 150-gallon reef aquarium in the browser: 11 fish with real swimming
behaviour, 8 coral species seated on the rockwork by habitat, and an editor to add,
move, turn, resize and remove corals, or to load a layout file of your own.

Live: <https://pinkmyst.github.io/reef-aquarium/>

## Using it on a phone

- The editor is a drawer at the bottom of the screen. Collapsed, it is a bar with three
  tabs: **Catalog**, **In the tank**, **Layout**. Tap a tab to open the drawer on that
  tab; tap it again to collapse.
- **Catalog** tab: press **Add** next to a fish to drop one into the tank, or next to a
  coral to arm tap-to-place.
- **Edit mode**: Layout tab, tick *Edit coral layout*. Tap a rock or the sand to place an
  armed coral (a ring shows whether the seat is valid), tap a placed coral to select it,
  drag to move it, use the turn and size sliders, **Delete** removes it.
- Drag with one finger to orbit, pinch with two fingers to orbit and zoom.
- **Layout** tab also holds *Reset to default tank*, *Export layout* (downloads
  `reef-aquarium-layout.json`), *Import layout*, and the **Quality** option
  (Auto / High / Low), which is saved with your layout.

On a desktop the same panel sits at the top right; drag orbits, the wheel zooms, and
clicking a fish follows it.

## Models

Every model (`models/*.glb`) and thumbnail (`thumbs/*.png`) was built locally for this
project — sculpted, textured and baked in Blender — and ships in this repository. The
only thing the page loads from outside is the Three.js r187 library from the jsdelivr
CDN, declared in the page's import map.