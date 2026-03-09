# GRID//MATRIX_PROTOCOL

Neon-cyber grid-to-slideshow demo system powered by GSAP Flip transitions.

This project renders a cinematic image matrix that morphs into an interactive slider, with three visual/behavioral variants sharing one design language and core interaction model.

## LIVE CONCEPT

- `SEQUENCE_01` (`index.html`): vertical stacked slider transition (`intro-grid--slider`) with centered hero frame.
- `SEQUENCE_02` (`index2.html`): thumbstrip composition (`intro-grid--thumbs`) with selected image expanded across the main viewport row.
- `SEQUENCE_03` (`index3.html`): spatial scatter field (`intro-grid--scatter`) with pan-to-center navigation.

## CYBER VISUAL DNA

Defined in `css/base.css`:

- Dark matrix background with floating blurred blobs (`.bg-blobs`, `.blob-*`).
- Gradient title ink using `--title-gr-1` and `--title-gr-2`.
- Futuristic typography via Adobe Typekit (`vinila`, `organetto-variable`, `microgramma-extended`).
- Loader beam animation (`.loading::after` + `@keyframes cyberLoaderAnim`).
- Glassmorphism control chrome for close/nav controls.
- Variant color shifts through body classes:
- `.demo-1`: default accent.
- `.demo-2`: cyan-biased accent (`--title-gr-2` override).
- `.demo-3`: magenta-crimson accent (`--title-gr-2` override).

## PROJECT STRUCTURE

```text
GridSlideShow/
|- index.html            # Demo 1 entry (SEQUENCE_01)
|- index2.html           # Demo 2 entry (SEQUENCE_02)
|- index3.html           # Demo 3 entry (SEQUENCE_03)
|- css/
|  |- base.css           # Shared layout, theme, responsive rules, transitions
|- js/
|  |- gsap.min.js
|  |- Flip.min.js
|  |- imagesloaded.pkgd.min.js
|  |- utils.js           # preloadImages(selector)
|  |- demo1/index.js     # slider layout mode logic
|  |- demo2/index.js     # thumbs layout mode logic
|  |- demo3/index.js     # scatter layout mode logic
|- img/                  # Background-image assets consumed by .intro-grid__img
```

## INTERACTION LOGIC

Each demo script follows the same state machine:

- `mode`: `grid` or `slider`
- `isAnimating`: transition lock to prevent overlap/race conditions
- `current`: selected image index

Common flow in `js/demo*/index.js`:

1. Preload grid images (`preloadImages('.intro-grid__img')`), then remove `body.loading`.
2. Click any tile to open slider mode:

- Intro title shifts out.
- Grid class changes (`--slider`, `--thumbs`, or `--scatter`).
- GSAP Flip animates element reflow from previous layout state.
- Slider title and controls animate in.

3. Navigate with controls or keyboard:

- `ArrowLeft` / `ArrowRight` for previous/next.
- `Escape` to close and restore grid layout.

4. `updateNav()` manages index text and button disabled states.

## DIFFERENCE BETWEEN DEMOS

- `demo1/index.js`:
- Moves the slider container along Y (`yPercent`) to center the selected frame in a vertical strip.
- `demo2/index.js`:
- Uses `intro-grid__img--current` inside a thumbnail-grid layout where the active image occupies a large row region.
- `demo3/index.js`:
- Uses absolute-like spatial scatter behavior and translates the whole grid (`x`, `y`) so the current image is centered in viewport.

## CONTROLS

- Mouse:
- Hover glow/filter shift in grid mode.
- Click tile to open slider.
- Click `PREV` / `NEXT` / `X` while open.
- Keyboard (slider mode):
- `ArrowLeft`: previous image
- `ArrowRight`: next image
- `Escape`: close slider and return to grid

## RUN LOCALLY

Because each HTML file imports JS modules (`type="module"`), use a local server instead of opening files directly.

```bash
cd GridSlideShow
python3 -m http.server 8080
```

Then open:

- `http://localhost:8080/index.html`
- `http://localhost:8080/index2.html`
- `http://localhost:8080/index3.html`

## TUNING NOTES

- Change motion feel in each demo via `DURATION` and `EASE` constants.
- Change neon palette in `:root` and `.demo-*` custom properties.
- Add/remove tiles by editing `.intro-grid--images` blocks in `index*.html`.
- Ensure tile count and nav index expectations remain aligned with `gridImages.length`.

## STACK

- GSAP + Flip plugin for layout morph transitions.
- imagesLoaded for reliable start after image backgrounds are ready.
- CSS Grid + custom properties for responsive matrix orchestration.

---

`JACK IN -> SELECT NODE -> FLIP THE GRID -> JACK OUT`
