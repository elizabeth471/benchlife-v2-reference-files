# Benchlife — Master Location Prompt
*Single source of truth. Replaces all previous location prompt files.*
*Use PHASE 1 first (design + approval), then PHASE 2 (code).*

---

## WHAT IS A BENCH LOCATION?

A fully composed, animated scene layered on a horizon SVG. The scene is
a **screensaver, not a game.** Two people sit very still. The only sounds
are wind through leaves, distant water, a bird call once every few minutes.
Nothing should feel busy.

**Feeling: gentle · adorable · endearing · mesmerising · dainty · magical**

---

## MANDATORY ART DIRECTION (non-negotiable)

- **Style:** Watercolour displacement SVG. Semi-transparent `rgba` fills only.
  Zero solid fills. Zero neon. Zero primary colours. No hard edges anywhere.
- **Palette:** Muted, desaturated — dusty sage, warm stone, blush rose,
  soft gold, celadon, slate, ink. Nothing that demands attention.
- **Motion — most important:** Everything moves like a slow breath or a daydream.
  Creatures drift, they do not dart. Trees barely sway — you notice the motion
  only after watching for several seconds. Nothing should feel busy.
- **Visibility:** Every animated element must be legible against its background.
  A white butterfly on a pale sky disappears. Use shadow ellipses, wing veins,
  or a slightly saturated body colour to give contrast. Every creature needs
  something dark enough to read against the scene.
- **Sparsity:** Max 4 wildlife, max 8 ambient particles in air at once, max 6 sparks.
  Empty space is part of the design.

---

## SCENE DIMENSIONS

- ViewBox: `400 × 200`
- Bench zone (keep clear — nothing foreground): `x=118–282, y=118–155`
- Platform (surface bench rests on): `y=152–170, x=82–318`
- Platform clears: `y=170–200` ground zone

---

# ═══════════════════════════════════════════════════
# PHASE 1 — VISUAL MOCKUP (art approval required)

⚠️  IMPORTANT: The output of Phase 1 is a RENDERED HTML MOCKUP, not a text document.
Build a lightweight SVG scene (~100–150 lines) showing the concept visually.
Include: the horizon, bench skin, framing elements, one creature placeholder, sky palette.
NO special effects, NO click handlers, NO TOD switching — just the static scene.
End with: "Awaiting art approval — open [filename]_concept.html to review."
# ═══════════════════════════════════════════════════

*Run this phase with Claude before writing any code.*
*End the proposal with "Awaiting art approval."*
*Do not proceed to Phase 2 until the proposal is approved.*

---

## SECTION 1 — LOCATION CONCEPT

**Name:** 2–3 poetic words, lowercase
**Location key:** `snake_case` — used for all IDs, CSS, and JS prefixes
**Abbreviation:** 2–3 chars, lowercase (e.g. `cb`, `lp`, `th`) — prefix for all IDs
**Horizon:** Which of the 31 existing previews this pairs with, or "new"

**Available horizons:** park · meadow · rooftop · vineyard · greenhouse ·
snowy_village · autumn_forest · night_market · beach · japanese_garden ·
narnia · mountain · lavender · above_clouds · alpine_meadow · coastal_cliffs ·
desert · harbor · lake · lantern_festival · library · lotus_pond ·
moroccan · new_england · observatory · rainy_cafe · rice_terraces ·
santorini · train · treehouse · cherry_blossom

**One paragraph:** What is this place? What season, time, weather?
What happened here before two people arrived? Why does it feel safe?
**The one detail:** The single most mesmerising visual element.
**Mood word:** One word (e.g. "hush", "reverie", "tender")

---

## SECTION 2 — BENCH AESTHETIC

This bench belongs specifically in this place — shaped by years of sitting
in this particular light. Design every element explicitly.

| Element | Specify |
|---|---|
| Seat slats | material · exact `rgba` · number of planks · any wear detail |
| Frame / legs | material · `rgba` · scroll/iron/carved detail |
| Arm rests | material · `rgba` · any end detail |
| Top backrest rail | barely-visible carved motif OR leave plain |
| Seat shimmer | highlight strip rgba + opacity (.35–.55) |
| Seat details | what rests on seat: specific petals/leaf/drop/sand/moss + rgba + rotation |
| Feet details | moss/roots/sand/stone marks/water stain — specific and visual |
| Underside glow | warm ellipse that breathes at 9s — rgba + blur |
| Carved motif (optional) | barely-visible relief on top backrest rail |

Show 3 colour swatches:
`<span style="display:inline-block;width:24px;height:24px;border-radius:4px;background:rgba(...)"></span>`
(seat · frame · accent)

**Existing bench skins for reference:**
- Cherry Blossom Lane: honey gold wood `rgba(195,158,65,.95)`, shimmer `rgba(255,245,205,.72)`, petals + sage moss feet
- Lotus Pond: grey granite `rgba(175,170,162,.90)` + charcoal iron `rgba(88,85,82,.85)`, lotus carved motif, heavy dark moss, water drop marks

---

## SECTION 3 — COLOUR PALETTE — ALL 4 TIMES OF DAY

For each of dawn · day · dusk · night:

- **Sky gradient:** 4-stop rgba values top→bottom (exact values)
- **Horizon glow:** warm/cool colour low on horizon (none if absent)
- **Ground/earth:** platform rgba in this light
- **Water/pond:** surface colour if present
- **Foliage tint:** leaves/flowers in this light
- **Lantern opacity:** 0.0–1.0
- **Sun position:** cx, cy in 400×200 (or "below horizon")
- **Moon:** yes/no + position + glow colour
- **Mood word:** one word for this TOD in this location
- **Bench:** one sentence on how the material looks

---

## SECTION 4 — SKY ELEMENTS (LOCATION-SPECIFIC, required)

**Every location gets its own sky personality — never generic.**

- Cherry Blossom Lane: round fluffy cumulus + blush shadows + pollen haze ellipse
- Lotus Pond: horizontal cirrus mare's tails + low stratus band

Design explicitly:
- **Cloud character:** exact shape, opacity, colour tint (1–2 sentences)
- **Atmospheric special:** one element unique to THIS sky
  (heat shimmer, aurora, sea-salt haze, pollen dust, rain streaks…)
- **Sun/Moon character:** warm/cool, diffuse/sharp, large/tiny
- **Stars (night):** sparse/dense, colour, any clusters

Fill this table for all 4 TOD states:

| Element | Dawn | Day | Dusk | Night |
|---------|------|-----|------|-------|
| Clouds | | | | |
| Atmospheric special | | | | |
| Mist bands | | | | |
| Sun position / colour | | | | |
| Moon | — | — | | |
| Stars | | — | | |

---

## SECTION 5 — WILDLIFE (2–4 creatures)

For EACH creature:
- **Species + visual:** what do they look like in watercolour SVG?
- **Visibility note:** what ensures it reads against the horizon?
- **Ambient behaviour:** exact path and motion (not "flies around")
  e.g. "traces a 35px oval, dipping 4px at far end, one circuit = 82 seconds"
- **Ambient cycle:** exact duration (minimum 45s for non-wing-beat)
- **Click reaction:** specific: "frog blinks, scales to 1.08 over 1.2s, then ♪ floats up"
- **TOD presence:** exactly when it appears/disappears
- **Position:** approximate x, y zone (avoid bench zone x=118–282, y=118–155)

---

## SECTION 6 — ENVIRONMENTAL ELEMENTS

For each non-creature element:
- **What it is** (specific — not "a tree" but "an ancient rain-bent pine...")
- **Position** (x, y zone)
- **Colours** (up to 3 rgba values)
- **Motion** (exact: "sways 58s cycle, ±0.9deg, transform-origin at base")
- **Clickable?** (yes/no + what happens)
- **Layer** (in front of or behind bench area?)

**Required in every location:**
- Left framing element
- Right framing element
- Light source (warm at night — lantern, paper lamp, candle, window)
- Water feature OR explicit reason there is none
- Far background feature (silhouette, opacity .20–.30 max)
- Platform/ground surface

---

## SECTION 7 — AMBIENT LAYER (always present)

- **Falling particles:** type, rgba, rx/ry, opacity range, max in air (6–10)
- **Dust motes:** rgba, radius, count (always exactly 6–8), drift direction
- **Shimmer sparks:** rgba, blink cycle (22–48s per spark), count (4–6)
  *These should feel like catching a glint — not a light show*
- **Breathing glow:** cx, cy, rx, ry, rgba, blur amount, animation at exactly 9s
- **Click-default scatter:** what appears when tapping an empty area

*Note on restraint: elements should be nearly invisible individually.
You should notice they've been there the whole time — not immediately.*

---

## SECTION 8 — CLICK INTERACTION MAP (no dead zones)

| Zone | Bounds | What happens | Duration | Self-resolving? |
|------|--------|--------------|----------|-----------------|
| Left framing element | x<80, y<140 | | | |
| Right framing element | x>320, y<140 | | | |
| Light source | near cx,cy | | | |
| Water | water bounds | | | |
| Wildlife A | near creature | | | |
| Wildlife B | near creature | | | |
| Wildlife C (if any) | | | | |
| Wildlife D (if any) | | | | |
| Night elements | y>135, night | | | |
| Far background | far object | | | |
| Sky | y<80 | | | |
| Ground/platform | y>155 | | | |
| Default | anywhere else | | | |

Describe specifically what the eye sees for each — shape, colour, motion, how it ends.

---

## SECTION 9 — BENCH SPECIAL EFFECTS (3 tiers)

All effects: self-resolving, scene returns to normal automatically.
All effects: spawned into `id="[abbrev]-sfx"`, cleaned up in JS.
All effects: must feel as slow and tender as the scene itself.

**🐾 CHILDISH** — pure delight, creature visit, 8–12s, loopable
Name: 2–3 words
Beat by beat (0s → resolution)
Total duration: __ seconds
The "aww" moment: ___
Motion quality: ___

**🎭 SILLY** — gentle chaos, self-resolving, 4–8s one-shot
Name: 2–3 words
Beat by beat
The gentle-chaos moment: ___
How it resolves: ___

**🌙 MATURE** — atmospheric mood shift, 15–25s slow fade, lingering
Name: 2–3 words
Beat by beat (very slow transitions)
Total duration: __ seconds
The tender detail (specific visual element that makes it romantic): ___
Motion quality: SLOWEST of all effects — a mood, not an event

---

## SECTION 10 — DEV PANEL LOCATION TAB

- **Emoji + name + sub-label** (wildlife list, 3–4 items)
- **Element toggles** (list exactly, default on/off):
  Wildlife · Mist/Clouds · [Particles] · Fireflies · Sparkles
- **TOD default:** which of the 4 is default?
- **Effect labels:** what the 3 SFX buttons say

---

*End with: "Awaiting art approval."*

---

# ═══════════════════════════════════════════════════
# PHASE 2 — CODE GENERATION (after art approval)
# ═══════════════════════════════════════════════════

*Reference the approved design doc throughout.*
*Build a standalone HTML preview first.*
*Do not embed into index.html until preview is approved.*

---

## FILTER NAMING CONVENTION

All filters and gradients for this location use the horizon prefix `hz_XX_`
where XX is the horizon abbreviation (e.g. `hz_pk_`, `hz_lp_`, `hz_th_`).

Required filters:
```
hz_XX_wc   — watercolour displacement (heavy)   feDisplacementMap scale=2.8–3.5
hz_XX_wcl  — watercolour displacement (light)   feDisplacementMap scale=1.6–2.2
hz_XX_b6   — gaussian blur 6 (far bg, sky haze)
hz_XX_b4   — gaussian blur 4 (mid elements)
hz_XX_b3   — gaussian blur 3 (glow effects)
hz_XX_b1   — gaussian blur 1.2 (fine edge softening)
```

Location-specific gradients (sky + any unique elements):
```
hz_XX_sky-day / hz_XX_sky-dawn / hz_XX_sky-dusk / hz_XX_sky-night
```

Clip path: `id="hz_XX_scene"` → `<clipPath><rect width="400" height="200"/></clipPath>`

---

## ANIMATION RULES (strict)

### CSS keyframes (ambient loops)
- Use for: ambient breathing, sway, bob, drift — things that loop forever
- Name EVERY keyframe with `[abbrev]-` prefix to avoid collision
- Use **explicit pixel/degree values only** — no `var(--x)` or CSS custom props
- No `transform: translate(var(--x), var(--y))` — these are broken in SVG
- Minimum cycle: **45 seconds** for ambient creature motion
- Wing beats: 5–7s only (the single fast exception)
- Breathing glow: exactly **9s ease-in-out**

```css
/* CORRECT */
@keyframes cb-crane-walk {
  0%   { transform: translateX(-55px); opacity: 0; }
  5%   { opacity: 0.70; }
  100% { transform: translateX(460px); opacity: 0; }
}

/* WRONG — CSS custom props break in SVG keyframes */
@keyframes broken {
  0% { transform: translate(var(--x1), var(--y1)); }
}
```

### rAF animations (interactions and effects)
- Use `requestAnimationFrame` loops + `element.setAttribute()` for ALL:
  - Click reactions (creature startles, ripples, spirals)
  - Special effects (bunny walk, firefly heart, candle rise)
  - Particle systems (petal fall, scatter)
- NEVER use CSS `transition` on SVG `cx`, `cy`, `r` attributes
- NEVER use CSS `animation` in JS-spawned effect elements (use rAF instead)

---

## GROUP AND TAG RULES (critical for correct animation)

Every animated creature or multi-part element MUST be grouped so it
scales and transforms as a single unit:

```svg
<!-- CORRECT — outer group animates position/path,
     inner translate group centers all parts at (0,0),
     sub-groups handle individual part animations -->
<g id="[abbrev]-crane"
   style="animation:[abbrev]-crane-walk 72s linear infinite;
          transform-box: fill-box; transform-origin: 0px 108px">
  <g id="[abbrev]-crane-inner"
     style="animation:[abbrev]-crane-bob 3.2s ease-in-out infinite;
            transform-box: fill-box; transform-origin: center">
    <g transform="translate(0, 108)">  <!-- all parts drawn around (0,0) -->
      <!-- body, head, wings, legs — all relative to group center -->
    </g>
  </g>
</g>

<!-- CORRECT — wing pivot from inner edge, not absolute (0,0) -->
<g style="transform-origin: 1px 1px; transform-box: fill-box;
           animation: [abbrev]-wing-l 6s ease-in-out infinite">
  <path d="M0 0 Q-13 -11 -17 -3 ..."/>
</g>
```

**Rules:**
1. Every animated group: `transform-box: fill-box` + `transform-origin`
2. Every creature: draw all parts relative to `(0,0)` inside a `translate(cx,cy)` inner group
3. Wing/leg sub-animations: `transform-origin` set to the pivot point in local coords, never absolute scene coords
4. Fireflies (glow + core): each is one `<g>` — never separate elements with separate animations

---

## SCENE LAYER ORDER (build in this order)

1. `sky` — fill driven by TOD JS
2. `[abbrev]-night-dark` — `fill="rgba(0,0,0,0)"`, driven by JS
3. `[abbrev]-stars` — `display:none` by default
4. `[abbrev]-moon` — `display:none` by default
5. `[abbrev]-sun` — with `[abbrev]-sun-orb` + `[abbrev]-sun-haze` for JS repositioning
6. Location-specific sky atmosphere (pollen haze, mist scatter, water shimmer — unique per location)
7. `[abbrev]-clouds` — location-specific cloud character
8. `[abbrev]-mist` — driven by JS
9. Horizon glow radialGradient ellipse
10. Far background (hills/silhouette, opacity .20–.30, heavy blur)
11. Distant feature (pagoda/tower/arch, barely visible)
12. Left framing element
13. Right framing element
14. Light source (lantern/lamp/candle)
15. Water feature + ripple group `[abbrev]-ripples`
16. Creature groups (all inside `[abbrev]-wildlife` for toggle)
17. `[abbrev]-fireflies` — `display:none` by default
18. Platform (2 layers + texture)
19. Ground bands
20. **BENCH** — `id="[abbrev]-bench"` with `filter="url(#hz_XX_wc)"`:
    - Underside glow ellipse (9s breath animation)
    - Legs, arm posts, seat planks, backrest planks
    - Shimmer highlights
    - Grain/texture lines
    - Seat details (petals/drops/moss)
    - Feet details
    - Dark framing elements (reeds/ferns/plants for contrast — see below)
21. `[abbrev]-petals` — 6–8 seed ellipses + JS spawns
22. `[abbrev]-sparks` — 4–6 shimmer circles
23. `[abbrev]-motes` — 6–8 dust motes
24. Breathing glow ellipse (cx=200, cy=162, 9s)
25. `[abbrev]-darken` — `fill="rgba(0,0,0,0)"`, for night/mature
26. Special effect base overlay (water glow / ambient etc.)
27. `[abbrev]-fx` — click particles land here
28. `[abbrev]-sfx` — special effects spawn here
29. Invisible hit rect `id="[abbrev]-hit"` — full 400×200, `fill="transparent"`, `cursor:crosshair`

**BENCH ZONE: x=118–282, y=118–155 — nothing foreground here**

---

## BENCH DARK FRAMING (required for contrast)

Every location needs dainty dark elements framing the bench to give it
contrast against the lighter platform. These sit in layer 20 (with the bench).

Design location-appropriate dark framing:
- Reeds / grass tufts with seed heads (outside bench zone, both sides)
- Fern fronds with fiddlehead tips curling inward
- Iris blades or sword plants rising from platform edge
- Trailing vegetation from side elements (bamboo tips, willow fronds)
- Deeper dark moss shadow layers at bench feet

Use `rgba(28–45, 40–58, 22–35, .50–.72)` dark green tones.
All filtered with `filter="url(#hz_XX_wcl)"` for watercolour softness.

---

## BENCH SVG GEOMETRY REFERENCE

Bench drawn at these coordinates (400×200 viewBox):

| Part | x | y | w / h |
|------|---|---|-------|
| Left leg pair | x=104/118 | y=140 | h=48 |
| Right leg pair | x=273/287 | y=140 | h=48 |
| Left arm post | x=92 | y=100 | h=44 |
| Right arm post | x=299 | y=100 | h=44 |
| Seat plank 1 | x=88 | y=120 | w=224 |
| Seat plank 2 | x=88 | y=131 | w=224 |
| Seat plank 3 | x=88 | y=142 | w=224 |
| Backrest plank 1 | x=96 | y=100 | w=208 |
| Backrest plank 2 | x=96 | y=111 | w=208 |

---

## TIME OF DAY — JS CONFIG (4 states required)

```js
const _[abbrev]TOD = {
  day:   {
    sky: 'url(#hz_XX_sky-day)',
    sun: true, moon: false, stars: false, clouds: true, mist: false, ff: false,
    lg: 0,       // lantern glow opacity (0 = off)
    sunX: 280, sunY: 38, sunR: 11,
    blossomTints: [  // 6 rgba strings for foliage ellipses l1,l2,l3,r1,r2,r3
      'rgba(...)', 'rgba(...)', 'rgba(...)',
      'rgba(...)', 'rgba(...)', 'rgba(...)'
    ]
  },
  dawn:  { sky: '...', sun: true,  moon: false, stars: false, clouds: true,  mist: true,  ff: false, lg: .55, sunX: 48,  sunY: 102, sunR: 9,  blossomTints: [...] },
  dusk:  { sky: '...', sun: true,  moon: false, stars: false, clouds: false, mist: false, ff: false, lg: .75, sunX: 348, sunY: 105, sunR: 13, blossomTints: [...] },
  night: { sky: '...', sun: false, moon: true,  stars: true,  clouds: false, mist: false, ff: true,  lg: .90, sunX: 280, sunY: 38,  sunR: 11, blossomTints: [...] }
};

function _[abbrev]SetTod(tod) {
  const c = _[abbrev]TOD[tod]; if (!c) return;
  const $ = id => document.getElementById(id);
  // Set sky fill
  const sky = $('[abbrev]-sky'); if (sky) sky.setAttribute('fill', c.sky);
  // Show/hide groups
  [['[abbrev]-sun', c.sun], ['[abbrev]-moon', c.moon], ['[abbrev]-stars', c.stars],
   ['[abbrev]-clouds', c.clouds], ['[abbrev]-mist', c.mist], ['[abbrev]-fireflies', c.ff]
  ].forEach(([id, show]) => { const el = $(id); if (el) el.style.display = show ? '' : 'none'; });
  // Reposition sun
  if (c.sun) {
    const o = $('[abbrev]-sun-orb'), h = $('[abbrev]-sun-haze');
    if (o) { o.setAttribute('cx', c.sunX); o.setAttribute('cy', c.sunY); o.setAttribute('r', c.sunR); }
    if (h) { h.setAttribute('cx', c.sunX); h.setAttribute('cy', c.sunY); }
  }
  // Lantern glow
  const lgi = $('[abbrev]-lg-i'), lgo = $('[abbrev]-lg-o');
  if (lgi) lgi.setAttribute('fill', `rgba(252,215,128,${c.lg * .85})`);
  if (lgo) lgo.setAttribute('fill', `rgba(245,195,95,${c.lg * .40})`);
  // Foliage tints
  if (c.blossomTints) {
    ['[abbrev]-bl-l1','[abbrev]-bl-l2','[abbrev]-bl-l3',
     '[abbrev]-bl-r1','[abbrev]-bl-r2','[abbrev]-bl-r3'
    ].forEach((id, i) => { const el = $(id); if (el && c.blossomTints[i]) el.setAttribute('fill', c.blossomTints[i]); });
  }
}
```

---

## CLICK HANDLER PATTERN

```js
function _[abbrev]HandleClick(e) {
  if (_activeLoc !== '[key]') return;
  const r = e.currentTarget.getBoundingClientRect();
  const px = (e.clientX - r.left) * 400 / r.width;
  const py = (e.clientY - r.top) * 200 / r.height;
  const fx = document.getElementById('[abbrev]-fx');
  if (!fx) return;

  // Zone routing — check most specific zones first
  if (Math.hypot(px - LANTERN_CX, py - LANTERN_CY) < 18) { _[abbrev]LanternReact(fx); return; }
  if (Math.hypot(px - BF_A_X, py - BF_A_Y) < 22 && !_[abbrev]BfBusy.a) { ... return; }
  if (px > POND_X1 && px < POND_X2 && py > POND_Y1 && py < POND_Y2) { _[abbrev]PondReact(px, py, fx); return; }
  if (px < 80 && py < 140) { _[abbrev]TreeReact('left', fx); return; }
  if (px > 320 && py < 140) { _[abbrev]TreeReact('right', fx); return; }
  if (py < 100) { _[abbrev]ShootingStar(px, py, fx); return; }
  // Default scatter
  _[abbrev]PetalScatter(px, py, fx);
}
```

---

## SPECIAL EFFECTS PATTERN

```js
// All 3 share this structure:
function _[abbrev]Sfx_childish() {
  const fx = document.getElementById('[abbrev]-sfx');
  if (!fx || _[abbrev]SfxBusy) return;
  _[abbrev]SfxBusy = true;

  // ... rAF-driven animation ...
  // All elements created here, tracked in array
  // After completion: elements.forEach(el => el.remove())
  //                   _[abbrev]SfxBusy = false;
}
```

---

## APP INTEGRATION (embedding into index.html)

### 1. Add to SVG `<defs>` (before `</defs>`)
All `hz_XX_` filters and gradients. Clip path.

### 2. Add location group (before `id="benchGroup"`)
```svg
<g id="loc-[key]" data-location="[key]"
   style="display:none;visibility:hidden;opacity:0">
  <g clip-path="url(#hz_XX_scene)">
    <!-- ALL scene SVG -->
  </g>
</g>
```

### 3. Add CSS keyframes (inside `<style>`)
All prefixed with `[abbrev]-`.

### 4. Add location JS (as separate `<script>` before `</body>`)
```js
function _[abbrev]Init() {
  _[abbrev]SetTod('day');
  _[abbrev]StartRippleLoop();
  _[abbrev]StartPetals();
  _[abbrev]AttachClicks();
}
function _[abbrev]SetTod(tod) { /* as above */ }
function _[abbrev]Sfx_childish() { /* ... */ }
function _[abbrev]Sfx_silly() { /* ... */ }
function _[abbrev]Sfx_mature() { /* ... */ }
```

### 5. Register in app systems
```js
// In ENABLED_LOCATIONS:
ENABLED_LOCATIONS.add('[key]');

// In LOC_METADATA:
[key]: {
  tod: 'day',
  wildlife: '[creature list]',
  anim: '[animation list]',
  bench: '[bench description]',
  sky: '[sky description]'
},

// enterLocation() calls _[abbrev]Init() — add to switch/if chain
```

### 6. Dev panel (DP_ZONES + Locations section)
```js
// DP_ZONES.world.subs — add '[key]' if giving it its own sub-tab
// Or use the Locations accordion section (preferred for draft locations)
```

Add to the Locations section in `id="dps-locations"`:
- New sub-tab button: `id="loc-tab-[abbrev]"`
- New panel div: `id="loc-panel-[abbrev]"`
- Enter/Exit buttons calling `dpActivateLocation('[key]', '[abbrev]')`
- TOD pills calling `_[abbrev]SetTod()`
- Scene element toggles calling `locToggleEl(id, btn)`
- SFX buttons
- Art notes (bench rgba, zone coords, filter prefix, horizon name)

---

## STANDALONE PREVIEW FORMAT

Preview file: `/mnt/user-data/outputs/[key]_preview.html`

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    body { background: #0d0a08; display: flex; align-items: center;
           justify-content: center; min-height: 100vh; margin: 0; }
    svg { width: min(100vw, 160vh); height: auto; }
    /* All CSS keyframes here */
  </style>
</head>
<body>
  <svg viewBox="0 0 400 200" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <!-- All hz_XX_ filters and gradients -->
    </defs>
    <!-- All scene SVG in layer order -->
  </svg>
  <script>
    /* Dev controls: TOD picker, SFX triggers */
    /* All location JS */
  </script>
</body>
</html>
```

---

## QUALITY CHECKLIST

### Art
- [ ] Bench looks like it genuinely belongs in this scene
- [ ] All 4 TOD states are visually distinct and beautiful
- [ ] Sky elements are DIFFERENT from every other location (no generic clouds)
- [ ] Every creature is visible against the horizon (no disappearing into background)
- [ ] Scene is sparse enough (max 4 wildlife, max 8 particles, max 6 sparks)
- [ ] Dark framing elements give bench contrast against platform
- [ ] Breathing glow is at exactly 9s — the scene's heartbeat

### Animation
- [ ] All ambient cycles 45s+ (wing beats 5–7s only)
- [ ] No CSS custom props in `@keyframes` — explicit values only
- [ ] All interactive animations use `requestAnimationFrame` + `setAttribute`
- [ ] No CSS `transition` on SVG `cx`/`cy`/`r`
- [ ] Every animated group has `transform-box: fill-box` + `transform-origin`
- [ ] Every creature is a `translate(cx,cy)` group — all parts drawn at `(0,0)`
- [ ] Each firefly glow+core is ONE `<g>` — not separate animated elements
- [ ] All keyframes prefixed `[abbrev]-`

### Interaction
- [ ] Every scene zone responds to click — no dead zones
- [ ] All creature clicks have busy flags — no stacking
- [ ] All 3 SFX effects are self-cleaning (remove from `[abbrev]-sfx`, restore scene)
- [ ] SFX busy flag prevents stacking

### App integration
- [ ] `enterLocation('[key]')` shows layer, calls `_[abbrev]Init()`
- [ ] `exitLocation()` hides layer cleanly
- [ ] Added to `ENABLED_LOCATIONS`
- [ ] Added to `LOC_METADATA`
- [ ] Dev panel Locations section has sub-tab + all toggles
- [ ] JS clean (node --check passes)
- [ ] One `</body>`, one `</html>`

---

## SHIPPED LOCATIONS

| Key | Abbrev | Horizon | Bench | Wildlife | Childish | Silly | Mature |
|-----|--------|---------|-------|----------|----------|-------|--------|
| cherry_blossom_lane | cb | cherry_blossom | Honey gold wood + petal stain + sage moss | butterflies · crane · koi · fireflies | Bunny Visit | Petal Avalanche | Firefly Heart |
| lotus_pond | lp | lotus_pond | Grey granite + charcoal iron + lotus motif + heavy dark moss | lotus · willow · koi · fireflies | Frog Parade | Koi Leap | Midnight Candles |

