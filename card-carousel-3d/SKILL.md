---
name: card-carousel-3d
description: Build a tactile 3D card carousel for any content, with cards that have a gold edge, a back, soft clay vectors and one spring that moves everything. Works for a portfolio, products, team, places, results, menu, events, quotes or a story. Use this skill whenever someone wants a card carousel, card slider, swipeable or flippable cards, coverflow, a card stack or fan, an interactive portfolio, or a "beautiful, fluid" way to display a small set of things, even if they never say "3D" or "carousel". Contains the full engine (plain HTML, CSS and JavaScript, no dependencies), the style rules, the vector drawing method, all motion values and a checklist.
---

# 3D card carousel

A design system and a working engine for showing any small set of things as cards you can pick up, turn over and swipe. Everything needed is in this file. `guide.html`, if it is next to this file, is a visual version for people; you do not need it to build.

## Contents

1. [How to work](#1-how-to-work)
2. [The style in six ideas](#2-the-style-in-six-ideas)
3. [The card: anatomy and slots](#3-the-card-anatomy-and-slots)
4. [Card recipes](#4-card-recipes)
5. [The carousel: shapes, options, commands](#5-the-carousel-shapes-options-commands)
6. [Colour](#6-colour)
7. [Type and size](#7-type-and-size)
8. [Depth and light](#8-depth-and-light)
9. [Vectors, patterns and scenes](#9-vectors-patterns-and-scenes)
10. [Motion](#10-motion)
11. [Touch, mouse and keys](#11-touch-mouse-and-keys)
12. [Screens and speed](#12-screens-and-speed)
13. [For everyone](#13-for-everyone)
14. [Real 3D objects (optional)](#14-real-3d-objects-optional)
15. [React, Vue and others](#15-react-vue-and-others)
16. [Mistakes and their causes](#16-mistakes-and-their-causes)
17. [Checklist before you hand it over](#17-checklist-before-you-hand-it-over)
18. [Installing this skill](#18-installing-this-skill)
19. [The code](#19-the-code)

---

## 1. How to work

1. **Find out what the cards are.** You need the list of things, what someone should do at the end, and where the deck lives (a whole page, or a part of one). If the user gave you content, use it. If they did not, write clearly marked sample content and say so. Never invent facts, prices, reviews or numbers about a real person or business.
2. **Check that a carousel fits.** It is right for five to twelve things that each deserve a moment. It is wrong for comparing side by side (use a table), for long lists people search (use a list with search) and for text that must be read in full. If it does not fit, say so and suggest the better form.
3. **Plan the deck on paper first.** One line per card: its one point, its recipe (section 4), its mood (section 6), its picture. The first card says what this is. The last card has one clear next step.
4. **Copy the engine from section 19 unchanged.** It has been tuned and tested, and small rewrites tend to break the depth or the feel. Your work is the data, the pictures and the page around it. If you have file tools, extract the code blocks with a script instead of retyping them; section 19 has a command for it.
5. **Write the cards as data** and call `createDeck`.
6. **Look at it** in a real browser if you can: wide, on a phone (375 by 812), with the back showing, with "All cards" open. Then go through the checklist in section 17.

Deliver one self-contained HTML file unless the project already has its own structure.

## 2. The style in six ideas

- **A card is an object.** It has a gold edge, a thickness, a back and a shadow. It leans towards the pointer and turns over when tapped. If something would look the same on a flat rectangle, it is not using the style.
- **One card, one point.** A project, a product, a person. If a card needs two headlines, make two cards.
- **One number moves everything.** The cards, the room, the light and the progress bar all follow one position on one spring. That is why nothing arrives late. Do not add separate transitions for things that move with the deck.
- **Each card brings its own mood.** The room takes the colour of the front card and blends to the next one during the swipe.
- **Depth means something.** The more important a thing is, the further it stands off the paper. When the card turns, everything folds flat.
- **It always works.** Without WebGL, without motion, without a mouse, every card can be read and reached.

**Voice.** Short, warm and a little witty, with real facts. "Holds coffee and opinions" is better than "Premium ceramic drinkware". The joke never replaces the information. Match the user's own tone if they have one; a law firm wants less of this than a studio.

## 3. The card: anatomy and slots

From back to front:

| Layer | Lift (em) | What it does |
|---|---|---|
| Back | behind | Cream paper for the longer story |
| Gold core and two sides | behind | The rim, the thickness (0.4em) and the shadow |
| Paper | 0 | The card colour, soft light from the top right, a pattern at 9% |
| Light band, foil | on the paper | Slide across as the card leans |
| Foot | 0.3 | Label on the left, position on the right |
| Eyebrow, text | 0.5 | Lead-in and one sentence |
| Tags | 0.7 | Two or three short labels |
| Photo or video | 0.8 | Stands off the paper as one piece |
| Title | 0.9 | What this card is |
| Action | 1.1 | One link that looks like a button |
| Turn badge | 1.2 | Shows only when the card has a back |
| Figure | 1.6 | The one number to remember |
| Scene layers | 0 to 3 | You choose the lift of each |

Inside a card **1em is 5% of the card's width** (never under 13px), so sizes and depth scale together. Use `em` for anything you add inside a card.

### Slots (the data for one card)

```js
{
  mood: 'harbor',            // a name, '#0a7d5a' (a full mood is made from it) or { card, ink, accent, room, edge }
  eyebrow: 'App design',     // small line on top, up to 4 words
  figure: 12480,             // big number or short text, up to 7 characters. See "Figures" below
  title: 'Tidewatch',        // up to 5 words
  text: 'A surf forecast you can read with wet hands.',   // one sentence, up to 14 words
  tags: ['Mobile', 'Motion'],                             // up to 3
  action: { label: 'See the case', href: 'https://…', newTab: true },
  label: 'Project',          // bottom left, up to 2 words
  pattern: 'rings',          // rings, dots, grid, rays or lines
  floats: ['star', 'spark'], // vectors that float in the room, up to 2 kinds
  foil: true,                // rainbow foil: at most one card in a deck
  celebrate: true,           // confetti when it arrives: at most two cards in a deck
  media: { … },              // see below
  back: {
    title: 'How it went',
    text: ['One or two short paragraphs.', 'Up to 60 words in all.'],
    facts: [['Role', 'Design and build'], ['Year', '2025']],
    link: { label: 'Read more', href: 'https://…' },
  },
}
```

Every slot is optional, but give each card a `title` or a `label`, because that is its name for screen readers. Leave out `back` and the card does not turn. If no card has one, the Flip button is gone too. An empty back is better than an invented one: if the user gave you no second story, leave backs out.

**Figures.** A number (`12480`) or a text without spaces (`'42%'`, `'$22'`, `'2.4k'`) counts up when the card arrives. Text with a space stands still, which is what you want for dates and times (`'14 May'`) and for prices like `'28 €'`. Numbers are written the English way (12,480); for any other format write the text yourself (`'12.480'`, `'1 200 €'`).

**Headings.** Card titles are `h2`. The page itself needs one `h1`; on a page that is only the deck, hide it with `class="deck-sr"`, as the starter page does.

### Media

```js
media: { src: 'photo.jpg', alt: 'A red boat on calm water' }           // a photo in the lower part
media: { place: 'top', src: 'mug.jpg', alt: '…' }                      // above the text: products
media: { place: 'cover', src: 'beach.jpg', alt: '…' }                  // fills the card, text on a dark fade
media: { src: 'demo.mp4', poster: 'demo.jpg', alt: '…' }               // silent loop, plays only on the front card
media: { html: vector('rocket') }                                      // one drawing or any markup of yours
media: { layers: [ { z: 0.4, html: '…' }, { z: 1.6, html: '…' } ] }    // a scene with depth
```

Layers work in the lower part and with `place: 'top'`, not with `cover`.

`alt` describes the picture for people who cannot see it. Drawings in `html` and `layers` have no `alt`, because they are decoration: the title already says what the card is. If a drawing carries information of its own, put `role="img"` and `aria-label` on its `<svg>`. **Text slots are escaped, but `media.html` and `layers` are not.** Put only your own markup there, never text that came from a visitor or a database.

## 4. Card recipes

| Card | Slots | Rule |
|---|---|---|
| Opening | eyebrow, title, text, scene | Says what this is and how to move on |
| Project | eyebrow (kind of work), title, text, tags, action, picture of the work | Who it helped, not what you used |
| Product | `place:'top'` picture, figure (price), title, text, action | One button and no tags, or the picture gets small. In a deck under 45rem high use `ratio: 0.76`, which makes the card wider and leaves more height for the picture |
| Person | eyebrow (role), title (name), text (one human detail), portrait | Contact on the back |
| Place or photo | `place:'cover'`, eyebrow (day or region), title, text | Keep faces and subjects in the upper half |
| Result | eyebrow (lead-in), figure, title (the unit), text | "We planted / 12,480 / trees" reads as one sentence |
| Quote | title (the quote), text (who said it), one small vector | Real quotes only, with permission |
| Event | eyebrow (name), figure (date), title (time), text (place), action | Practical details on the back |
| Article | eyebrow (reading time), title (the hook), text, action | |
| Dish | `place:'top'` picture, title, text, figure (price) or tags (diet) | Allergens on the back |
| Step | figure (1, 2, 3), title (a verb first), text | Use `stack` or `strip` |
| Closing | title (a question), text, action | One next step, nothing else |

**Order of a deck:** open with what it is, put the strongest card second, vary the recipes so two similar cards are not neighbours, and close with the next step. If the user decides which cards there are ("our six products"), use exactly those. The heading on the page then does the job of the opening card, and the action on each card does the job of the closing one.

## 5. The carousel: shapes, options, commands

A shape answers one question: where does a card stand when it is `d` places from the front? Distances are in card widths, angles in degrees.

| `layout` | Next card | Turn | Depth | Use it for |
|---|---|---|---|---|
| `stage` (default) | 1.25 away, then 0.97 each | 24° | 0.45 back per card | Portfolios, stories, anything in order |
| `coverflow` | 0.8 away, then 0.36 each | 56° | 0.5 back, then 0.1 each | Covers, albums, posters |
| `ring` | on a circle | 360° shared by all | the whole circle | Collections with no first or last. Use `loop:true` |
| `stack` | behind the front card | 16° tilt as it flies off | 0.24 back per card | Phones, quizzes, one decision at a time |
| `fan` | on a wide arc | 9° tilt each | almost none | Choosing one of a few |
| `strip` | 1.08 away | none | none | Photos, or pages that are already busy |

"All cards" is a seventh view. It lays every card flat and picks the number of columns that makes them biggest.

**Your own shape:** add a function to `CardDeck.LAYOUTS` before you create the deck. It must return `x:0`, `ry:0` and `rz:0` at `d = 0`, or the front card is off centre, and it must be continuous, or cards jump during a drag.

```js
CardDeck.LAYOUTS.stairs = { reach: 3, at(d) { return { x: d * 1.1, y: -d * 0.18, z: -0.2 * Math.abs(d) } } };
// reach: how many cards are drawn on each side.  Also possible: ry, rz (turn, tilt), s (size), o (opacity, 0 to 1)
```

### Options

```js
const deck = CardDeck.createDeck(element, cards, { layout: 'stage', page: true });
```

| Option | Default | Meaning |
|---|---|---|
| `layout` | `'stage'` | One of the six shapes |
| `page` | `false` | `true` when the deck is the whole page. It then also takes the vertical wheel and the keys. In a page with other content leave it `false`, or people cannot scroll past the deck |
| `loop` | `false` | No first or last card. Needs five cards or more |
| `start` | `0` | Which card is in front first |
| `ratio` | `0.68` | Width divided by height. 0.8 suits photos, 1 is square |
| `room` | `true` | The silk background. `false` leaves a plain glow. Use one silk room per page, because each costs a graphics context |
| `floats` | `true` | Things floating around the cards |
| `controls`, `progress`, `overview` | `true` | The button bar, the progress bar, the "All cards" button |
| `words` | English | `{ prev, next, flip, all, one, of, region }` for other languages |
| `onChange` | none | `(index, card) => {}` for each new front card |

### Commands

`deck.next()`, `deck.prev()`, `deck.go(i)`, `deck.flip()`, `deck.setLayout(name)`, `deck.overview(true)`, `deck.burst(60)` (confetti), `deck.index`, `deck.destroy()`. The first card is 0. Always call `destroy()` when the element goes away, or its listeners stay behind.

**The element needs a height.** A full page: `height:100dvh`. Inside a page: `40rem` to `46rem`. The progress and control bars take about 6.5rem of it. Text stops shrinking at 13px, so below about `36rem` a card with every slot filled runs out of room; go lower only for cards with little text.

**A deck inside a page** (a section of a homepage, for example) needs three changes to the starter page: give `#deck` its height instead of `100dvh`, leave out `page: true`, and drop the dark `body` colour. Then the page scrolls past the deck as normal.

```html
<h1>Our studio</h1>
<div id="deck" style="height:44rem"></div>
<p>More about the studio …</p>
<script>
  CardDeck.createDeck(document.getElementById('deck'), cards, { ratio: 0.76 });
</script>
```

## 6. Colour

A mood is five colours that belong together: **card** (the paper), **ink** (all text), **accent** (the big number and nothing else), **room** (the light behind) and **edge** (the dark at the edge of the room).

| Mood | card | ink | accent | room | edge | Feels like |
|---|---|---|---|---|---|---|
| `sunrise` | `#c5401f` | `#fff4e2` | `#fff0d6` | `#c4593a` | `#2a0b14` | Openings, energy |
| `garnet` | `#8a1240` | `#fff0dc` | `#f0bd5c` | `#c43a68` | `#2b0617` | Love, praise |
| `forest` | `#123f36` | `#f6efe2` | `#e9b75a` | `#3b8a68` | `#06201c` | Growth, calm |
| `sky` | `#74c6f4` | `#0c2338` | `#8c1d05` | `#e08a6c` | `#351440` | Light, travel |
| `midnight` | `#17122f` | `#f6efe2` | `#ff8fb0` | `#6a3fb0` | `#0c0620` | Music, evenings |
| `marigold` | `#f0b03a` | `#1d1614` | `#1d1614` | `#1f8391` | `#04191f` | Products, food |
| `harbor` | `#12365f` | `#f6efe2` | `#ffffff` | `#3f7fc4` | `#06152b` | Work, trust |
| `night` | `#0d0a10` | `#f6efe2` | `#e9b75a` | `#75486f` | `#0d0612` | Awards, finales |

- All text and number colours above reach at least 4.5 to 1 against their card. Keep that in any mood you make: `CardDeck.contrast('#cardcolour', '#inkcolour')` tells you the ratio.
- Never give two neighbours the same mood. The blend of the room during a swipe is half of the magic.
- A dark or strong card in a room of another colour looks better than the same colour twice (see `sky` and `marigold`).
- **Brand colour:** write `mood: '#5b2fd6'` and the engine makes the other four. If the colour is too close to both light and dark text, the card moves lighter or darker, only as far as readable text needs. For a whole brand deck, use the brand colour on the first and last card and on every second or third card between, with `night`, `harbor` or `forest` in the gaps.
- **What never changes:** the gold rim, the cream back (`#f6efe2` with text `#1d1614`) and the dark control bar with one aqua button (`#7de2d1`, the `--focus` colour). They make eight colours look like one deck. To change them for a brand, set `--gold`, `--paper`, `--paper-ink`, `--rule` and `--focus` on `.deck`.

## 7. Type and size

One rounded typeface that is already on the device: `ui-rounded, "SF Pro Rounded", "Avenir Next", "Segoe UI", system-ui, sans-serif`. Big jumps in size, few weights. If the brand has its own typeface, set `--font` on `.deck`.

| Text | Size | Weight | Line height |
|---|---|---|---|
| Figure | 6.6em, smaller when long | 800 | 1 |
| Title | 1.75em | 750 | 1.1 |
| Eyebrow | 1.02em | 500 | 1.4 |
| Text | 0.98em | 400 | 1.38 |
| Action | 0.95em | 700 | |
| Tags, foot | 0.76em, 0.78em | 650, 400 | 1.4 |
| Back title, back text | 1.75em, 1em | 700, 400 | 1.1, 1.45 |

| Part | Value |
|---|---|
| Card shape | 0.68 wide to 1 high. On an upright phone it grows taller to fill the space |
| Card size | 86% of the height, at most 84% of the width, so the next card always shows at the edge |
| Corners, thickness, rim | 1em, 0.4em, 0.12em |
| Inner margin | 1.5em, and 3.4em at the bottom for the foot |

Sentence case everywhere. No capitals-only labels.

## 8. Depth and light

- **Edge:** a gold core, two gold sides and a gold rim. Five flat pieces, no model.
- **Lift:** each slot is moved forward by its `--z`, in em. While the card turns, `--pop` goes from 1 to 0 and everything folds flat, so nothing pokes out of the side.
- **Light** comes from the top left on objects. A soft white band crosses the card as it leans, like light on varnish.
- **Shadow:** one wide and soft, one tight and close, both on the core, so they turn with the card.
- **Room:** slow folds of silk in the two room colours, brighter near the pointer. If WebGL 2 is missing, a CSS glow in the same colours stays.

**The one technical rule.** A browser flattens 3D as soon as an element between the card and its layers has `overflow` other than visible, `opacity` below 1, `filter`, `mask`, `clip-path`, `mix-blend-mode` or `isolation`. So clip and blend only inside `.deck-paper`, never on `.deck-card`, `.deck-front`, `.deck-slots` or `.deck-media`.

Cards are separate 3D worlds, stacked with `z-index` by their distance from the front. That is on purpose: neighbours can never cut through each other.

## 9. Vectors, patterns and scenes

29 drawings are built in. `vector('name')` returns SVG text:

`ball ring star spark heart bolt coin cube gem cloud leaf flower sun pin chat camera phone laptop cup bulb cursor trophy book note plane gift bag balloon rocket`

Recolour with CSS variables on any parent: `--a` (main), `--b` (second), `--c` (light), for example `<div style="--a:#0a7d5a">${vector('gift')}</div>`.

### Drawing a new one in the same style

"Soft clay": chunky, rounded, lit from the top left.

1. Work on `viewBox="0 0 100 100"` and fill about 90 of it, so all vectors look equally big.
2. Draw the big shape as one flat, rounded path in one colour.
3. Draw **the same path again** on top, filled with the shared light and shade: `url(#deck-vol)` for flat things, `url(#deck-ball)` for round things. This one step makes the style.
4. Add the one detail that makes it recognisable: the coffee, the lens, the ribbon.
5. Add one soft white spot near the top left: `<ellipse … fill="#fff" opacity=".55"/>`.

No outlines, no thin lines, no text. Two or three colours plus light and shade. Good colours: coral `#e2512f`, gold `#e9b75a`, cream `#f6efe2`, ink `#1d1614`, teal `#2a8d99`, leaf `#3fa57a`, pink `#ff8fb0`.

```html
<!-- a cup. The two gradients are on the page as soon as a deck or a vector exists -->
<svg viewBox="0 0 100 100" aria-hidden="true">
  <path d="M68 46H78A12 12 0 0 1 78 70H66" fill="none" stroke="#e9b75a" stroke-width="8" stroke-linecap="round"/>
  <path d="M16 36H72V66A22 22 0 0 1 50 88H38A22 22 0 0 1 16 66Z" fill="#e9b75a"/>
  <path d="M16 36H72V66A22 22 0 0 1 50 88H38A22 22 0 0 1 16 66Z" fill="url(#deck-vol)"/>
  <ellipse cx="44" cy="37" rx="28" ry="7" fill="#6b3b20"/>
  <ellipse cx="27" cy="55" rx="4" ry="10" fill="#fff" opacity=".55"/>
</svg>
```

### Scenes

A scene is a few drawings at different lifts. Three layers are enough: something behind (z 0 to 0.5), the subject (1.2 to 1.8), one small thing in front (2.5 to 3).

```js
const { vector } = CardDeck;
const at = (z, style, svg) => ({ z, html: `<div style="position:absolute;${style}">${svg}</div>` });

media: { layers: [
  at(0.4, 'left:52%;top:0;width:46%', vector('cloud')),
  at(1.4, 'left:16%;right:16%;bottom:0;aspect-ratio:1', vector('rocket')),
  at(3,   'left:2%;bottom:6%;width:26%', vector('star')),
] }
```

Place layers with percentages. Give a layer a width (or left and right) and let the height follow, with `aspect-ratio:1` when it is pinned to the bottom. The height left for the picture depends on the text above it, so for a tall or wide drawing it is safer to let one SVG fill the whole area: `{ z: 1.4, html: '<svg viewBox="0 0 240 200">…</svg>' }`. An `<svg>` directly inside a layer is sized to the area by itself and keeps its proportions. Layers pop in one after another, 0.08 seconds apart, in the order you list them.

**Room for the picture:** what the text does not use. With a figure, a title, a text, tags and an action there is little left on a small card. Drop the tags first.

### Patterns and floats

- Patterns are drawn in the ink colour at 9%: `rings` (calm), `dots` (friendly), `grid` (technical), `rays` (celebration), `lines` (neutral). Do not make them stronger; they should be felt more than seen.
- Floats: fourteen on a wide screen, eight on a phone. They keep to the edges, two large ones pass in front in the bottom corners. Pick kinds that belong to the subject. If in doubt, use `spark`.

## 10. Motion

| Movement | When | Values |
|---|---|---|
| Slide | A card changes | Spring, tension 110, drag 18, in steps of 1/240 s. At rest in about 0.45 s, no visible bounce |
| Turn over | Tap, Space, Enter, Flip | Follows at 7 per second, 180° |
| Lean | The pointer is on a card | Spring, tension 70, drag 9. At most 10° up and down, 16° left and right |
| Arrive | The deck opens | 1.4 s, 0.08 s between cards, from below with a 137° turn |
| Pop in | A picture or figure arrives | 0.75 s, `cubic-bezier(.34,1.5,.5,1)`, 0.08 s between layers |
| Count up | A card with a figure without spaces arrives | 1.4 s, fast then slow |
| Peek | Nobody has turned a card yet | After 3 s a 46° look at the back, 1.5 s long, twice at most |
| Breathe | Always | Up and down 1.3% of the width, turning 3.4° |
| Float | Things in the room | Slow drift, flee within 150px of the pointer, spring home |
| Change shape | `setLayout` | 0.7 s from the old place to the new one |
| Overview | All cards | Follows at 5 per second |
| Confetti | A `celebrate` card arrives | 60 pieces, 1.5 to 2.4 s |

**Principles**

- The finger leads. While it is down, the card is exactly where the finger is. Only after that does the spring take over, and it starts with the finger's speed.
- Any movement can be interrupted and continues from where it is. Never lock input during an animation.
- "Follows at 7 per second" means `value += (target - value) * (1 - Math.exp(-7 * seconds))`. It is the same at 60 and 120 Hz; `value += (target - value) * 0.1` is not.
- Only small pictures may overshoot. The card itself never bounces.
- **No autoplay.** Cards that move by themselves take the page out of people's hands, make text impossible to finish, and fail accessibility rules (WCAG 2.2.2) unless there is a pause button. If the user insists, stop at the first touch and offer a pause button.

## 11. Touch, mouse and keys

| Input | Result | Detail |
|---|---|---|
| Drag | The deck follows | Starts after 6px, so a tap stays a tap. At the ends only 30% of the pull gets through |
| Flick | One card on, never more | Position plus speed × 0.16 s. A finger that rested 90 ms has no speed left |
| Tap the front card | It turns over | Links and buttons on it still work. A drag that ends on a link does not open it |
| Tap a neighbour | It comes to the front | |
| Wheel, trackpad | One card per flick | With `page:false` only sideways scrolling moves cards |
| Left, right, Home, End | Move | Anywhere with `page:true`, else while focus is inside the deck |
| Space, Enter | Turn the card | Esc turns it back or leaves "All cards" |

## 12. Screens and speed

- The deck measures its own box, not the window. Make the box the right size and the rest follows.
- Upright phone: card at 84% of the width and a little taller. Phone on its side with `page:true`: controls move to the right edge, progress to the left, so the card keeps the full height.
- More than twelve cards: the progress bar becomes one line. An overview that would make cards too small to read scrolls instead.
- Off screen or in a hidden tab, the deck stops completely.
- When frames get slow, the room is drawn softer first, then the floats go. The cards stay smooth.
- Only `transform` and `opacity` change every frame. If you add something that moves, keep to these two.
- **Photos:** at most 1200px on the long side, WebP or JPEG, under 200 KB each. They are the most common reason for a slow deck. Videos: silent, under 10 seconds, with a `poster`.

## 13. For everyone

The engine already does this. Do not undo it:

- **Less motion:** if the device asks for it, cards change in place, nothing floats, pops or counts.
- **Keyboard:** everything works without a mouse, and the focus ring is always visible.
- **Screen readers:** the deck is a labelled region, each new card is announced once with its position and text.
- **Hidden means hidden:** links on cards that are not in front, or on the side facing away, cannot get focus.
- **Targets** are at least 44px high.

Your part: contrast of any new mood, `alt` for every picture, link labels that make sense alone ("See the Tidewatch case" rather than "Click here"), and `words` in the language of the page with a matching `lang` on `<html>`.

## 14. Real 3D objects (optional)

Use this only if the user asks for real 3D or the subject truly gains from it. It needs three.js, a 670 KB download, and the add-on at the end of section 19.

```html
<script src="https://cdn.jsdelivr.net/npm/three@0.159.0/build/three.min.js"
  integrity="sha384-Lwojr+0fOVR25P8bdL6E0T2dv0q0ZT4Yy2Ia1dGOz6b5jLSzWZkdqlw0cKTQYKzT" crossorigin="anonymous"></script>
<!-- then the engine, then the add-on -->
<script>
  const deck = CardDeck.createDeck(el, [{ title: 'First place', media: { html: '<div data-object="trophy"></div>' } }]);
  if (window.THREE) try { CardDeck.objects3D(deck.root, THREE) } catch {}   // no WebGL: the rest of the deck still works
</script>
```

- Included: `star`, `ring`, `camera`, `pin`, `plane`, `balloon`, `trophy`.
- One hidden canvas draws every object and copies it to its card. Never create one renderer per card; browsers allow only about sixteen.
- Keep to r159 with this script. From r160 on, three.js has no `three.min.js` for plain script tags. The console shows a note about that; it is harmless.
- To be safe offline, put a vector inside the `data-object` element: `<div data-object="trophy">${vector('trophy')}</div>`. It is replaced when the 3D object is ready.
- It returns `{ destroy() }`. Call it together with `deck.destroy()`.

Your own model, from the same soft materials:

```js
CardDeck.objects3D(deck.root, THREE, {
  mug: ({ model, clay, gold, lathe, torus, rbox, ball, cyl, slab, T }) => model([
    // [shape, colour or material, [x, y, z], [turn x, y, z]]
    [cyl(.34, .3, .7), '#f6efe2'],
    [torus(.2, .05), '#f6efe2', [.36, 0, 0]],
    [cyl(.3, .3, .02), '#6b3b20', [0, .35, 0]],
  ]),
});
```

Any size works; objects are centred and scaled to fit. Round every edge (`rbox` does it for boxes), use `clay` for most things and `gold()` for one part.

## 15. React, Vue and others

The engine owns everything inside its element. Give it an empty one, create it when the component appears and destroy it when it goes. Do not let the framework draw inside the element.

```jsx
import { useEffect, useRef } from 'react';
import './card-deck.css';
import './card-deck.js';               // sets window.CardDeck, so load it in the browser only

export function CardCarousel({ cards, options }) {
  const box = useRef(null);
  useEffect(() => {
    const deck = window.CardDeck.createDeck(box.current, cards, options);
    return () => deck.destroy();
  }, [cards, options]);                // keep both stable (a constant or useMemo), or the deck restarts on every render
  return <div ref={box} style={{ height: '40rem' }} />;
}
```

With server rendering (Next.js and others) make it a client component and load the script inside `useEffect` with `await import('./card-deck.js')`. Vue: `onMounted` and `onBeforeUnmount`. Svelte: return `destroy` from `onMount`. WordPress and site builders: paste the starter page into a "custom HTML" block and give the `div` a height.

## 16. Mistakes and their causes

| What you see | Why | Do this |
|---|---|---|
| Nothing shows, or the deck is flat and tiny | The element has no height | Give it one: `100dvh` or `40rem` |
| Layers lie flat on the paper | Something clips, fades or filters above them | Read "The one technical rule" in section 8 |
| The page cannot be scrolled past the deck | `page:true` in a page with other content | Use `page:false` |
| The picture is squeezed | Too many slots filled | Drop the tags, then the text |
| A date or time counts up | The figure has no space in it | Write `'6 pm'`, not `'6pm'` |
| A big number is cut off | More than about 9 characters | Shorten it: `2.4k`, `$1.2m` |
| Text sizes or margins look wrong inside cards | The page's own `p`, `h2`, `ul` styles are stronger than the deck's | Limit those page styles to your own sections |
| The card looks cheap | Same mood everywhere, or pattern or foil too strong | Vary moods, one foil card at most |
| Cards are hard to read over a photo | Subject in the lower half | Choose another crop, or put the photo at the top |
| Works alone, breaks with a second deck | Two silk rooms, or the first deck was not destroyed | `room:false` on the second, call `destroy()` |
| React shows two decks or restarts | New `cards` array on every render, or no cleanup | See section 15 |

## 17. Checklist before you hand it over

- [ ] Every card makes one point that can be said in a sentence
- [ ] The first card says what this is, the last has one next step
- [ ] No two neighbours share a mood, at most one has foil, at most two throw confetti
- [ ] Titles have five words or fewer, text is one sentence, backs have at most 60 words
- [ ] Nothing is invented about real people or businesses, and sample content is marked as such
- [ ] Every picture has `alt`, every link goes somewhere real
- [ ] Looked at in a browser: wide, 375 by 812, 844 by 390, back side, "All cards"
- [ ] Dragged, tapped, scrolled, and used with only the keyboard
- [ ] Works with "reduce motion" on
- [ ] No errors in the console
- [ ] The `<title>` and `lang` of the page are right

Tell the user what is sample content, what you could not check, and where to change the cards.

## 18. Installing this skill

- **Claude Code:** put the folder `card-carousel-3d` in `~/.claude/skills/` (for you) or `.claude/skills/` in a project (for a team).
- **Claude apps:** zip the folder and upload it where you manage your skills.
- **ChatGPT, Gemini, and other chat assistants:** attach this file to a message, or add it to the files of a project or custom assistant, and say "follow this guide".
- **Cursor, Copilot, and other editors:** keep the folder in the project and mention `SKILL.md` in the request or in the rules file.

A request that works well: "Use the card-carousel-3d skill to build a card carousel for my portfolio. A first card with my name, five projects, a last card with my email. Shape: stage. Brand colour: #5b2fd6. Here is my content: …"

## 19. The code

Three blocks: a starter page, the styles and the engine. The fourth, for real 3D, is optional. If you can run commands, this takes the blocks out of the file without retyping and builds a page that works:

```bash
python3 - <<'PY'
import re
s = open('SKILL.md', encoding='utf-8').read()               # path to this file
part = lambda name: re.search(r'<!-- file: ' + re.escape(name) + r' -->\n+(`{3,})\w+\n(.*?)\n\1', s, re.S).group(2)
html = part('index.html').replace('/* card-deck.css goes here */', part('card-deck.css')).replace('/* card-deck.js goes here */', part('card-deck.js'))
open('index.html', 'w', encoding='utf-8').write(html)      # now edit the cards near the end of index.html
PY
```

Otherwise put the styles and the engine where the starter page says so, unchanged.

### Starter page

<!-- file: index.html -->

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>My cards</title>
<style>
/* card-deck.css goes here */
html,body{height:100%;margin:0;background:#170d14}
.deck{height:100dvh}
</style>
</head>
<body>
<h1 class="deck-sr">My cards</h1>
<div id="deck"></div>
<script>
/* card-deck.js goes here */
</script>
<script>
const { createDeck, vector } = CardDeck;
// one layer of a scene: how far it stands off the paper, where it is, what it shows
const at = (z, style, svg) => ({ z, html: `<div style="position:absolute;${style}">${svg}</div>` });

const cards = [
  { mood: 'sunrise', eyebrow: 'Selected work', title: 'Hello, I make things', text: 'Swipe, scroll or use the arrow keys.',
    label: 'Portfolio', floats: ['cube', 'spark'],
    media: { layers: [at(.4, 'left:0;bottom:0;width:74%', vector('laptop')), at(1.8, 'right:0;bottom:0;width:42%', vector('phone'))] },
    back: { title: 'About me', text: ['Two or three short sentences.'], facts: [['Based in', 'Your city']] } },

  { mood: 'harbor', eyebrow: 'Project', title: 'Project name', text: 'Who it helped, in one sentence.',
    tags: ['Mobile', 'Motion'], label: 'Work', action: { label: 'See the case', href: 'https://example.com' },
    media: { layers: [at(1.5, 'left:20%;right:20%;bottom:2%;aspect-ratio:1', vector('rocket'))] } },

  { mood: '#0a7d5a', eyebrow: 'Result', figure: '42%', title: 'fewer emails', label: 'Numbers', celebrate: true,
    media: { layers: [at(1.5, 'left:22%;right:22%;bottom:2%;aspect-ratio:1', vector('trophy'))] } },

  { mood: 'midnight', eyebrow: 'Your turn', title: 'Have a project?', text: 'I reply within a day.',
    label: 'Contact', action: { label: 'Write to me', href: 'mailto:you@example.com' },
    media: { layers: [at(1.4, 'left:24%;right:24%;bottom:4%;aspect-ratio:1', vector('chat'))] } },
];

const deck = createDeck(document.getElementById('deck'), cards, { page: true });
</script>
</body>
</html>
```

### Styles

<!-- file: card-deck.css -->

```css
/* 3D card carousel: styles. Inside a card, 1em = 5% of the card's width, so everything scales with it. */
.deck{--gold:linear-gradient(135deg,#ffe6ac,#c8903a 38%,#f6d48c 58%,#a06c26);--focus:#7de2d1;--paper:#f6efe2;--paper-ink:#1d1614;--rule:#c5401f;
  --font:ui-rounded,"SF Pro Rounded","Avenir Next","Segoe UI",system-ui,sans-serif;--radius:1em;--thick:.4em;
  container-type:inline-size;position:relative;isolation:isolate;overflow:hidden;display:flex;flex-direction:column;height:100%;min-height:24rem;color:#fff;font:1rem/1.4 var(--font);
  background:radial-gradient(ellipse at 50% 45%,var(--room,#c4593a),var(--edge,#2a0b14) 78%);-webkit-user-select:none;user-select:none}
.deck *{box-sizing:border-box;margin:0}
.deck-room,.deck-floats{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.deck-room{z-index:-2;opacity:0;transition:opacity .8s}.deck-room.on{opacity:1}
.deck-view{flex:1;min-height:0;position:relative;touch-action:pan-y pinch-zoom;cursor:grab;outline-offset:-4px}
.deck-view.dragging{cursor:grabbing}

/* the card: gold core, gold sides, a front and a back. Nothing on this chain may clip, fade or filter, or the depth collapses */
.deck-card{position:absolute;left:50%;top:50%;width:var(--w);height:var(--h);font-size:var(--u);transform-style:preserve-3d;will-change:transform;cursor:pointer}
.deck-core,.deck-side,.deck-front,.deck-back{position:absolute;border-radius:var(--radius);background:var(--gold)}
.deck-core{inset:0;box-shadow:0 1.6em 3.4em #0007,0 .3em .8em #0005}
.deck-side{top:var(--radius);bottom:var(--radius);width:var(--thick);left:calc(var(--thick)/-2);border-radius:0;background:#d9a54e;transform:rotateY(90deg)}
.deck-side+.deck-side{left:auto;right:calc(var(--thick)/-2)}
.deck-front{inset:0;transform:translateZ(calc(var(--thick)/2));transform-style:preserve-3d;color:var(--ink);backface-visibility:hidden}
.deck-back{inset:0;transform:rotateY(180deg) translateZ(calc(var(--thick)/2));backface-visibility:hidden}
.deck-paper{position:absolute;inset:.12em;border-radius:calc(var(--radius) - .12em);overflow:hidden;background:var(--card);backface-visibility:hidden}
.deck-paper::before,.deck-paper::after{content:"";position:absolute;inset:0}
.deck-paper::before{background:radial-gradient(circle at 83% 8%,#ffffff30,#00000030 95%)}
.deck-paper::after{background:#000;opacity:var(--shade,0)}

/* what goes on the front, lifted off the paper by --z (in em) while --pop is 1 */
.deck-slots{position:absolute;inset:0;padding:1.5em 1.5em 3.4em;display:flex;flex-direction:column;gap:.35em;transform-style:preserve-3d}
.deck-slots>*,.deck-layer,.deck-badge,.deck-foot{transform:translateZ(calc(var(--z,0)*var(--u)*var(--pop,1)));backface-visibility:hidden}
.deck-eyebrow{--z:.5;font-size:1.02em;font-weight:500;padding-right:2.6em}
.deck-figure{--z:1.6;font-size:min(6.6em,24em/var(--len));line-height:1;font-weight:800;letter-spacing:-.04em;color:var(--accent);font-variant-numeric:tabular-nums;white-space:nowrap;
  text-shadow:0 .012em 0 color-mix(in srgb,var(--accent) 78%,#000),0 .024em 0 color-mix(in srgb,var(--accent) 66%,#000),0 .036em 0 color-mix(in srgb,var(--accent) 56%,#000),0 .1em .14em #0005}
.deck-title{--z:.9;font-size:1.75em;line-height:1.1;font-weight:750;letter-spacing:-.015em;text-wrap:balance}
.deck-text{--z:.5;font-size:.98em;line-height:1.38;text-wrap:pretty}
.deck-tags{--z:.7;display:flex;flex-wrap:wrap;gap:.4em;padding:0;margin-top:.35em;list-style:none}
.deck-tags li{font-size:.76em;font-weight:650;padding:.28em .8em;border-radius:9em;background:color-mix(in srgb,var(--ink) 15%,transparent)}
.deck-action{--z:1.1;align-self:flex-start;display:inline-flex;align-items:center;min-height:max(2.4em,44px);margin-top:.5em;padding:0 1.15em;border-radius:9em;background:var(--ink);color:var(--card);font-weight:700;font-size:.95em;text-decoration:none}
.deck-media{--z:0;flex:1;min-height:0;position:relative;margin-top:.5em;transform-style:preserve-3d}
.deck-media>img,.deck-media>video{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;border-radius:.6em;box-shadow:0 .5em 1.2em #0004}
.deck-media:has(>img,>video){--z:.8}
.deck-layer{position:absolute;inset:0}.deck-layer>svg{width:100%;height:100%;overflow:visible;display:block}
.deck-card[data-media=top] .deck-media{order:-1;margin:0 0 .6em}
.deck-card[data-media=top] .deck-eyebrow{padding-right:0}
.deck-card[data-media=cover] .deck-paper>:is(img,video,svg){position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.deck-card[data-media=cover] .deck-paper::before{z-index:1;background:linear-gradient(#0006,#0000 30%,#0000 42%,#000c 88%)}
.deck-card[data-media=cover] .deck-slots{justify-content:flex-end}
.deck-card[data-media=cover] .deck-front{color:#fff}
.deck-foot{--z:.3;position:absolute;inset:auto 0 0;height:2.7em;padding:0 1.9em;display:flex;align-items:center;justify-content:space-between;font-size:.78em}
.deck-paper>.deck-band{position:absolute;inset:auto 0 0;height:2.1em;background:#00000026}
.deck-badge{--z:1.2;position:absolute;top:1.05em;right:1.05em;width:1.9em;height:1.9em;border-radius:50%;background:#fff;color:#1d1614;display:grid;place-items:center;box-shadow:0 .2em .5em #0004}
.deck-badge svg{width:1.15em;height:1.15em}

/* paper patterns, drawn in the ink colour */
.deck-paper>.deck-pattern{position:absolute;inset:0;opacity:.09;color:var(--ink)}
[data-pattern=rings]{background:repeating-radial-gradient(circle at 10% 70%,#0000 0 1.72em,currentColor 1.76em 1.82em,#0000 1.86em)}
[data-pattern=dots]{background:radial-gradient(currentColor .11em,#0000 .13em) 0 0/1em 1em}
[data-pattern=grid]{background:linear-gradient(currentColor .05em,#0000 .06em) 0 0/1.4em 1.4em,linear-gradient(90deg,currentColor .05em,#0000 .06em) 0 0/1.4em 1.4em}
[data-pattern=rays]{background:repeating-conic-gradient(from 0deg at 50% 78%,currentColor 0 5deg,#0000 5deg 15deg)}
[data-pattern=lines]{background:repeating-linear-gradient(-45deg,currentColor 0 .06em,#0000 .08em .9em)}

/* a band of light that crosses the card as it tilts; foil adds the rainbow */
.deck-sheen{position:absolute;inset:-20% -60%;z-index:2;transform:translateX(calc(var(--s,0)*38%));background:linear-gradient(112deg,#fff0 41%,#fff3 48%,#fff4 50%,#fff0 56%,#fff1 60%,#fff0 63%)}
.deck-foil{position:absolute;inset:0;z-index:2;mix-blend-mode:color-dodge;opacity:.3;background:repeating-linear-gradient(115deg,#ff5f7f,#ffd24a 6%,#7cf0a8 12%,#5fc8ff 18%,#b48cff 24%,#ff5f7f 30%);background-size:300% 300%;background-position:calc(50% + var(--s,0)*60%) 50%}

/* the back: calm, light, readable */
.deck-back .deck-paper{background:var(--paper)}.deck-back .deck-paper::before{background:none;border:.09em solid var(--rule);inset:.55em;border-radius:.45em}
.deck-back .deck-paper::after{display:none}
.deck-back-text{position:absolute;inset:1.1em;padding:.9em .8em;overflow:auto;overscroll-behavior:contain;color:var(--paper-ink);display:flex;flex-direction:column;gap:.75em;line-height:1.45}
.deck-back-text h3{font-size:1.75em;line-height:1.1;letter-spacing:-.015em}.deck-back-text h3::after{content:"";display:block;width:2.1em;height:.13em;margin-top:.45em;background:var(--rule)}
.deck-back-text dl{display:grid;grid-template-columns:auto 1fr;gap:.35em 1em}.deck-back-text dt{font-weight:700}
.deck-back-text a{color:inherit;font-weight:700}

/* progress, controls */
.deck-progress{position:relative;z-index:2;display:flex;gap:.4rem;width:min(35rem,100% - 2rem);margin:.6rem auto 0;flex:none}
.deck button{font:inherit;color:inherit;background:none;border:0;cursor:pointer;min-height:2.75rem;padding:0 1rem;border-radius:1.4rem;white-space:nowrap;-webkit-tap-highlight-color:transparent}
.deck button:hover{background:#ffffff24}.deck button:disabled{opacity:.35;cursor:default;background:none}
.deck :focus-visible{outline:3px solid var(--focus);outline-offset:2px}
.deck .deck-progress button,.deck-bar{flex:1;min-height:1.75rem;padding:0;background:none;display:grid;align-items:center;--f:clamp(0,var(--p,0) - var(--i) + 1,1)}
.deck-progress>*::before,.deck-progress>*::after{content:"";grid-area:1/1;height:.25rem;border-radius:.13rem;background:#ffffff45}
.deck-progress>*::after{background:#fff;transform:scaleX(var(--f));transform-origin:0 0}
.deck-controls{position:relative;z-index:2;flex:none;margin:0 auto max(.9rem,env(safe-area-inset-bottom));display:flex;align-items:center;background:#0b0709d9;border-radius:1.65rem;padding:.25rem;box-shadow:0 .4rem 1.6rem #0006,inset 0 0 0 1px #ffffff1c}
.deck-pos{min-width:3.6rem;text-align:center;font-size:.94rem;color:#e4dad4;font-variant-numeric:tabular-nums;white-space:nowrap}
.deck .deck-flip{background:var(--focus);color:#1d1614;font-weight:700}.deck .deck-flip:hover{background:#fff}.deck .deck-flip:disabled{background:var(--focus)}
.deck-all :is([data-do=prev],[data-do=next],[data-do=flip],.deck-pos){display:none}
.deck-sr{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%)}

/* floating vectors and confetti */
.deck-floats{z-index:-1}.deck-floats.near{z-index:1}
.deck-float{position:absolute;left:0;top:0;width:6rem;height:6rem;margin:-3rem 0 0 -3rem;will-change:transform}
.deck-float svg,.deck-vector{display:block;width:100%;height:100%;overflow:visible}
.deck-bit{position:absolute;left:0;top:0;z-index:3;width:.62rem;height:.36rem;border-radius:.08rem;pointer-events:none}

/* when a card arrives, its picture and its number pop into place one after another */
@keyframes deck-in{from{opacity:0;scale:.45;translate:0 1.2em}60%{opacity:1}}
.deck-on .deck-layer,.deck-on .deck-figure{animation:deck-in .75s cubic-bezier(.34,1.5,.5,1) calc(.12s + var(--i,0)*.08s) backwards}

@container (max-width:420px){.deck button{padding:0 .75rem}}
@container (max-width:340px){.deck-controls{font-size:.85rem}.deck button{padding:0 .5rem}.deck-pos{min-width:3rem;font-size:.8rem}}
/* a phone on its side: the controls move to the edges so the card gets the full height */
@media (orientation:landscape) and (max-height:520px){.deck.deck-page{flex-direction:row}
 .deck-page .deck-progress{flex-direction:column;width:1.75rem;height:auto;margin:.8rem 0 .8rem .4rem}.deck-page .deck-progress>*{min-height:0;justify-items:center}
 .deck-page .deck-progress>*::before,.deck-page .deck-progress>*::after{width:.25rem;height:100%}.deck-page .deck-progress>*::after{transform:scaleY(var(--f))}
 .deck-page .deck-controls{flex-direction:column;align-self:center;margin:0 .7rem 0 0}}
@media (prefers-reduced-motion:reduce){.deck *{animation:none!important;transition:none!important}}
```

### Engine

<!-- file: card-deck.js -->

```js
/* 3D card carousel: the engine. No dependencies, no build step. Sets window.CardDeck.
   One number (pos) on one spring drives the cards, the room, the light and the progress bar. */
(()=>{'use strict';
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v)),mix=(a,b,t)=>a+(b-a)*t,mod=(a,n)=>((a%n)+n)%n,{abs,sign,sin,cos,min,max,round,PI}=Math;
const damp=(a,b,rate,dt)=>mix(a,b,1-Math.exp(-rate*dt)); // follow b, the same at any frame rate
const ease=t=>1-(1-clamp(t,0,1))**3;                      // fast start, soft stop
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>`&#${c.charCodeAt(0)};`);
const link=u=>{try{return/^(https?|mailto|tel|file):$/.test(new URL(u,document.baseURI).protocol)?u:'#'}catch{return'#'}};

/* ---------- colour: card, ink (text), accent (big number), room, edge of the room ---------- */
const MOODS={
  sunrise:{card:'#c5401f',ink:'#fff4e2',accent:'#fff0d6',room:'#c4593a',edge:'#2a0b14'},
  garnet:{card:'#8a1240',ink:'#fff0dc',accent:'#f0bd5c',room:'#c43a68',edge:'#2b0617'},
  forest:{card:'#123f36',ink:'#f6efe2',accent:'#e9b75a',room:'#3b8a68',edge:'#06201c'},
  sky:{card:'#74c6f4',ink:'#0c2338',accent:'#8c1d05',room:'#e08a6c',edge:'#351440'},
  midnight:{card:'#17122f',ink:'#f6efe2',accent:'#ff8fb0',room:'#6a3fb0',edge:'#0c0620'},
  marigold:{card:'#f0b03a',ink:'#1d1614',accent:'#1d1614',room:'#1f8391',edge:'#04191f'},
  harbor:{card:'#12365f',ink:'#f6efe2',accent:'#ffffff',room:'#3f7fc4',edge:'#06152b'},
  night:{card:'#0d0a10',ink:'#f6efe2',accent:'#e9b75a',room:'#75486f',edge:'#0d0612'}};
const rgb=h=>[1,3,5].map(i=>parseInt(h.slice(i,i+2),16)),css=c=>`rgb(${c.map(round)})`;
const contrast=(a,b)=>{const l=h=>{const[r,g,b]=rgb(h).map(v=>(v/=255)<=.03928?v/12.92:((v+.055)/1.055)**2.4);return .2126*r+.7152*g+.0722*b},x=l(a),y=l(b);return(max(x,y)+.05)/(min(x,y)+.05)};
/* a full mood from one brand colour. The card moves lighter or darker only as far as readable text needs */
const moodFrom=hex=>{const[r,g,b]=rgb(hex).map(v=>v/255),hi=max(r,g,b),lo=min(r,g,b),l=(hi+lo)/2,c=hi-lo,s=c?c/(1-abs(2*l-1)):0,h=!c?0:60*(hi===r?mod((g-b)/c,6):hi===g?(b-r)/c+2:(r-g)/c+4);
  const hsl=(s,l)=>'#'+[0,8,4].map(n=>{const k=(n+h/30)%12;return round(255*(l-s*min(l,1-l)*max(-1,min(k-3,9-k,1)))).toString(16).padStart(2,'0')}).join('');
  const dark='#1d1614',light='#fff4e2',ink=contrast(hex,dark)>contrast(hex,light)?dark:light;let L=l,card=hex;while(contrast(card,ink)<4.6)card=hsl(s,L+=ink===dark?.01:-.01);
  const gold='#f0bd5c';return{card,ink,accent:ink===light&&contrast(card,gold)>=4.5?gold:ink,room:hsl(s*.65,.5),edge:hsl(min(s,.7),.08)}};
const moodOf=m=>typeof m==='string'?m[0]==='#'?moodFrom(m):MOODS[m]||MOODS.sunrise:m||MOODS.sunrise;

/* ---------- the carousel shapes. d = cards away from the front (minus = already passed), n = how many cards.
   x, y, z are in card widths, angles in degrees. Every shape must return the card centred when d is 0 ---------- */
const LAYOUTS={
  stage:{reach:3,at(d){const a=abs(d);return{x:sign(d)*(min(a,1)*1.25+max(0,a-1)*.97),z:-.45*min(a,3),ry:-24*clamp(d,-1.4,1.4)}}},
  coverflow:{reach:4,at(d){const a=abs(d);return{x:sign(d)*(min(a,1)*.8+max(0,a-1)*.36),z:-.5*min(a,1)-.1*a,ry:-56*clamp(d,-1,1)}}},
  ring:{reach:99,at(d,n){const st=360/max(n,5),R=.58/sin(st*PI/360),q=d*st*PI/180;return{x:R*sin(q),z:R*(cos(q)-1),ry:d*st}}},
  stack:{reach:4,at(d){return d<0?{x:d*1.7,y:.12*d*d,z:.2,rz:d*16,pop:1+2*d,o:1-clamp((-d-.5)/.4,0,1)}:{y:-.075*d,z:-.24*d,rz:(d%2?1.4:-1.2)*min(d,1)}}},
  fan:{reach:4,at(d){const a=abs(d),q=d*9*PI/180,up=1-min(a,1);return{x:3*sin(q),y:3*(1-cos(q))+.06-.06*up,z:-.02*a,rz:d*9,s:.84+.16*up}}},
  strip:{reach:4,at(d){return{x:d*1.08}}}};

/* one position on a spring. Small fixed steps give the same feel at 60, 90 or 120 Hz */
const spring=({k=110,c=18}={})=>({pos:0,vel:0,to:0,step(dt){for(let h;dt>1e-6;dt-=h){h=min(dt,1/240);this.vel+=((this.to-this.pos)*k-this.vel*c)*h;this.pos+=this.vel*h}
  if(abs(this.to-this.pos)<1e-4&&abs(this.vel)<1e-3){this.pos=this.to;this.vel=0}return this.pos}});

/* ---------- vectors: soft, rounded, lit from the top left. Colours can be changed with --a, --b and --c ---------- */
const A='var(--a,#e2512f)',B='var(--b,#e9b75a)',P='var(--c,#f6efe2)',K='#1d1614',T='#2a8d99',Q='#ff8fb0';
const lit=(shape,fill,g='vol')=>shape.replace('/>',` fill="${fill}"/>`)+shape.replace('/>',` fill="url(#deck-${g})"/>`); // the shape in its colour, then the same shape as light and shade
const line=(shape,c,w)=>[c,'url(#deck-vol)'].map(s=>shape.replace('/>',` fill="none" stroke="${s}" stroke-width="${w}" stroke-linecap="round" stroke-linejoin="round"/>`)).join('');
const gleam=(x,y,rx,ry,r=-35)=>`<ellipse cx="${x}" cy="${y}" rx="${rx}" ry="${ry}" transform="rotate(${r} ${x} ${y})" fill="#fff" opacity=".55"/>`;
const round8=(x,y,w,h,r)=>`<rect x="${x}" y="${y}" width="${w}" height="${h}" rx="${r}"/>`,dot=(x,y,r)=>`<circle cx="${x}" cy="${y}" r="${r}"/>`,path=d=>`<path d="${d}"/>`;
const turn=(n,f)=>Array.from({length:n},(_,i)=>`<g transform="rotate(${i*360/n} 50 50)">${f(i)}</g>`).join('');
const DRAW={
  ball:()=>lit(dot(50,50,42),A,'ball')+gleam(35,29,11,6),
  ring:()=>line(dot(50,50,33),B,17)+`<path d="M25 37A29 29 0 0 1 42 23" fill="none" stroke="#fff" stroke-width="4.5" stroke-linecap="round" opacity=".7"/>`,
  star:()=>lit(path('M44 11a7 7 0 0 1 12 0l9 19 21 3a7 7 0 0 1 4 12L75 60l4 21a7 7 0 0 1-10 7L50 78 31 88a7 7 0 0 1-10-7l4-21L10 45a7 7 0 0 1 4-12l21-3Z'),B)+gleam(38,38,9,4),
  spark:()=>lit(path('M50 3Q55 45 97 50 55 55 50 97 45 55 3 50 45 45 50 3Z'),P),
  heart:()=>lit(path('M50 90C12 64 5 46 9 31 15 9 41 9 50 29 59 9 85 9 91 31 95 46 88 64 50 90Z'),A)+gleam(27,30,9,6),
  bolt:()=>lit(path('M56 6a4 4 0 0 1 7 4L56 40h23a5 5 0 0 1 4 8L43 95a4 4 0 0 1-7-4l7-31H21a5 5 0 0 1-4-8Z'),B),
  coin:()=>lit(dot(53,53,40),'#a06c26')+lit(dot(48,48,40),B)+`<circle cx="48" cy="48" r="31" fill="none" stroke="#a06c26" stroke-width="3" opacity=".55"/>`+lit(path('M48 29l5.6 12.4 13.4 1.5-10 9.1 2.8 13.3L48 58.500l-11.800 6.800L39 52l-10-9.100 13.400-1.500Z'),P),
  cube:()=>`<path d="M50 6 90 27 50 48 10 27Z" fill="${B}"/><path d="M10 27 50 48V95L10 73Z" fill="${A}"/><path d="M90 27 50 48V95L90 73Z" fill="${A}"/><path d="M90 27 50 48V95L90 73Z" fill="#000" opacity=".28"/><path d="M50 6 90 27 50 48 10 27Z" fill="url(#deck-vol)"/>`,
  gem:()=>`<path d="M26 14H74L95 40 50 92 5 40Z" fill="${T}"/><path d="M26 14 5 40H32Z" fill="#fff" opacity=".45"/><path d="M26 14 32 40 50 14Z" fill="#fff" opacity=".25"/><path d="M74 14 68 40 50 14Z" fill="#fff" opacity=".6"/><path d="M50 14 32 40H68Z" fill="#fff" opacity=".4"/><path d="M5 40H32L50 92Z" fill="#fff" opacity=".12"/><path d="M68 40H95L50 92Z" fill="#000" opacity=".25"/>`,
  cloud:()=>lit(path('M25 76a19 19 0 0 1-3-37.700A24 24 0 0 1 67 30a18 18 0 0 1 14 9.500A18.500 18.500 0 0 1 78 76Z'),'#fff'),
  leaf:()=>lit(path('M12 88C2 42 38 8 92 8 94 60 64 98 12 88Z'),'#3fa57a')+`<path d="M12 88C32 62 50 44 74 27" fill="none" stroke="#fff" stroke-width="3.500" stroke-linecap="round" opacity=".5"/>`,
  flower:()=>turn(8,i=>lit('<ellipse cx="50" cy="22" rx="13" ry="20"/>',i%2?Q:A))+lit(dot(50,50,15),B,'ball'),
  sun:()=>turn(12,()=>round8(46,3,8,15,4).replace('/>',` fill="${B}"/>`))+lit(dot(50,50,27),B,'ball')+gleam(40,38,7,4),
  pin:()=>lit(path('M50 97C32 70 17 55 17 36A33 33 0 0 1 83 36C83 55 68 70 50 97Z'),A)+lit(dot(50,36,13),P)+gleam(31,23,7,4),
  chat:()=>lit(path('M22 14H78A15 15 0 0 1 93 29V55A15 15 0 0 1 78 70H46L27 88A3 3 0 0 1 22 86V70A15 15 0 0 1 7 55V29A15 15 0 0 1 22 14Z'),T)+[31,50,69].map(x=>`<circle cx="${x}" cy="42" r="5.500" fill="${P}"/>`).join(''),
  camera:()=>lit(round8(33,14,34,20,7),K)+lit(round8(6,24,88,60,13),A)+`<rect x="6" y="40" width="88" height="28" fill="${K}" opacity=".85"/>`+lit(dot(50,54,23),P)+lit(dot(50,54,16),'#16324a','ball')+gleam(44,47,5,3)+`<circle cx="82" cy="33" r="4" fill="${B}"/>`,
  phone:()=>`<g transform="rotate(12 50 50)">`+lit(round8(25,4,50,92,11),K)+`<rect x="29" y="8" width="42" height="84" rx="8" fill="${P}"/><rect x="33" y="17" width="34" height="27" rx="5" fill="${A}"/><circle cx="43" cy="28" r="5" fill="${B}"/><rect x="33" y="50" width="34" height="6" rx="3" fill="${K}"/><rect x="33" y="61" width="22" height="5" rx="2.500" fill="${K}" opacity=".35"/><rect x="33" y="75" width="34" height="10" rx="5" fill="${T}"/></g>`,
  laptop:()=>lit(round8(15,14,70,52,6),K)+`<rect x="20" y="19" width="60" height="42" rx="3" fill="${T}"/><path d="M20 53 38 37 52 49 64 40 80 53V58a3 3 0 0 1-3 3H23a3 3 0 0 1-3-3Z" fill="${P}"/><circle cx="66" cy="30" r="5" fill="${B}"/>`+lit(path('M4 68H96L90 80A6 6 0 0 1 85 83H15A6 6 0 0 1 10 80Z'),'#d8cfc6'),
  cup:()=>line(path('M68 46H78A12 12 0 0 1 78 70H66'),P,8)+lit(path('M16 36H72V66A22 22 0 0 1 50 88H38A22 22 0 0 1 16 66Z'),P)+`<ellipse cx="44" cy="37" rx="28" ry="7" fill="#6b3b20"/><path d="M36 25Q31 18 36 11M51 25Q46 18 51 11" fill="none" stroke="#fff" stroke-width="4" stroke-linecap="round" opacity=".6"/>`,
  bulb:()=>lit(path('M50 5A33 33 0 0 1 69 65C65 69 64 72 64 76H36C36 72 35 69 31 65A33 33 0 0 1 50 5Z'),'#ffd84a','ball')+lit(round8(36,78,28,8,4),'#8a7a70')+lit(round8(40,88,20,8,4),'#8a7a70')+`<path d="M40 44 46 52 54 40 60 48" fill="none" stroke="${A}" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>`+gleam(34,25,8,5),
  cursor:()=>lit(path('M18 9A5 5 0 0 1 25 5L87 45A5 5 0 0 1 85 54L59 60 44 84A5 5 0 0 1 35 82Z'),A)+`<path d="M25 14 40 72" stroke="#fff" stroke-width="4" stroke-linecap="round" opacity=".45"/>`,
  trophy:()=>line(path('M26 20H12C12 40 20 50 32 50M74 20H88C88 40 80 50 68 50'),B,7)+lit(path('M24 9H76V34C76 54 64 64 50 64S24 54 24 34Z'),B)+lit(path('M44 62H56V78H44Z'),B)+lit(round8(28,77,44,15,5),K)+gleam(37,25,4,10,0),
  book:()=>lit(round8(18,8,66,84,8),A)+`<path d="M24 78H84V84A8 8 0 0 1 76 90H26A6 6 0 0 1 24 78Z" fill="${P}"/><rect x="18" y="8" width="10" height="84" rx="5" fill="#000" opacity=".18"/><rect x="38" y="24" width="34" height="7" rx="3.500" fill="${B}"/><rect x="38" y="37" width="24" height="5" rx="2.500" fill="${P}" opacity=".7"/>`,
  note:()=>lit(path('M34 20 82 9A4 4 0 0 1 87 13V67H77V30L44 38V78H34Z'),Q)+lit('<ellipse cx="29" cy="79" rx="16" ry="12" transform="rotate(-18 29 79)"/>',Q)+lit('<ellipse cx="72" cy="68" rx="16" ry="12" transform="rotate(-18 72 68)"/>',Q),
  plane:()=>`<path d="M95 8 5 45 34 57Z" fill="${P}"/><path d="M95 8 34 57 40 90 52 66Z" fill="#c9bcab"/><path d="M95 8 52 66 76 78Z" fill="${P}"/><path d="M95 8 5 45 34 57ZM95 8 52 66 76 78Z" fill="url(#deck-vol)"/>`,
  gift:()=>line(path('M50 30C30 30 24 8 36 8 46 8 50 22 50 30 50 22 54 8 64 8 76 8 70 30 50 30Z'),B,6)+lit(round8(14,46,72,46,7),A)+lit(round8(8,29,84,21,6),A)+`<path d="M43 29H57V92H43Z" fill="${B}"/>`,
  bag:()=>line(path('M34 36V26A16 16 0 0 1 66 26V36'),K,6)+lit(path('M20 32H80L88 85A8 8 0 0 1 80 94H20A8 8 0 0 1 12 85Z'),T)+`<path d="M36 47A14 14 0 0 0 64 47" fill="none" stroke="${P}" stroke-width="5" stroke-linecap="round"/>`,
  balloon:()=>`<path d="M50 76Q44 86 51 98" fill="none" stroke="${P}" stroke-width="2.500" stroke-linecap="round"/>`+lit(path('M50 74 43 82H57Z'),A)+lit(path('M50 3C73 3 84 20 84 37 84 56 66 75 50 76 34 75 16 56 16 37 16 20 27 3 50 3Z'),A,'ball')+gleam(33,24,6,11,28),
  rocket:()=>`<g transform="rotate(38 50 50)"><path d="M41 76Q50 104 59 76Z" fill="#ffb347"/>`+lit(path('M34 52 18 72V84L36 76ZM66 52 82 72V84L64 76Z'),A)+lit(path('M50 1C68 17 70 46 63 78H37C30 46 32 17 50 1Z'),P)+`<path d="M50 1C58 8 63 17 65 27H35C37 17 42 8 50 1Z" fill="${A}"/>`+lit(dot(50,43,9),T,'ball')+'</g>'};
const DEFS=`<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs><linearGradient id="deck-vol" x1="0" y1="0" x2=".8" y2="1"><stop stop-color="#fff" stop-opacity=".5"/><stop offset=".45" stop-color="#fff" stop-opacity="0"/><stop offset=".55" stop-opacity="0"/><stop offset="1" stop-opacity=".34"/></linearGradient><radialGradient id="deck-ball" cx=".34" cy=".28" r=".8"><stop stop-color="#fff" stop-opacity=".62"/><stop offset=".45" stop-color="#fff" stop-opacity="0"/><stop offset=".55" stop-opacity="0"/><stop offset="1" stop-opacity=".45"/></radialGradient></defs></svg>`;
const vector=name=>{if(!document.getElementById('deck-vol'))document.body.insertAdjacentHTML('beforeend',DEFS);return`<svg class="deck-vector" viewBox="0 0 100 100" aria-hidden="true">${(DRAW[name]||DRAW.ball)()}</svg>`};
const FLIP='<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.600" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M19.500 12.500a7.500 7.500 0 1 1-2.400-5.500"/><path d="M19.800 3.200v4.600h-4.600"/></svg>';

/* ---------- one card. Text is escaped. `media.html` and `layers` are not: only ever put your own markup there ---------- */
const file=m=>m.src?/\.(mp4|webm)(\?|$)/i.test(m.src)?`<video src="${esc(link(m.src))}" ${m.poster?`poster="${esc(link(m.poster))}"`:''} aria-label="${esc(m.alt)}" muted loop playsinline preload="metadata"></video>`:`<img src="${esc(link(m.src))}" alt="${esc(m.alt)}" loading="lazy" decoding="async" draggable="false">`:m.html||'';
const cardHTML=(d,i=0,n=1)=>{const m=moodOf(d.mood),M=d.media,where=M?.place||'bottom',fig=d.figure==null?'':typeof d.figure==='number'?d.figure.toLocaleString('en-US'):String(d.figure),p=(k,t='p')=>d[k]?`<${t} class="deck-${k}">${esc(d[k])}</${t}>`:'';
  return`<article class="deck-card" data-i="${i}" data-media="${M?where:'none'}" aria-roledescription="card" aria-label="${i+1} of ${n}: ${esc(d.title||d.label||fig)}" style="--card:${m.card};--ink:${m.ink};--accent:${m.accent}">
<i class="deck-core"></i><i class="deck-side"></i><i class="deck-side"></i>
<div class="deck-front"><div class="deck-paper">${M&&where==='cover'?file(M):`<i class="deck-pattern" data-pattern="${esc(d.pattern||'rings')}"></i>`}<i class="deck-band"></i><i class="deck-sheen"></i>${d.foil?'<i class="deck-foil"></i>':''}</div>
<div class="deck-slots">${p('eyebrow')}${fig?`<p class="deck-figure" style="--len:${max(3.6,fig.length)}">${esc(fig)}</p>`:''}${p('title','h2')}${p('text')}${d.tags?`<ul class="deck-tags">${d.tags.map(t=>`<li>${esc(t)}</li>`).join('')}</ul>`:''}${d.action?`<a class="deck-action" href="${esc(link(d.action.href))}"${d.action.newTab?' target="_blank" rel="noopener"':''}>${esc(d.action.label)}</a>`:''}${
  M&&where!=='cover'?`<div class="deck-media">${M.layers?M.layers.map((l,j)=>`<div class="deck-layer" style="--z:${+l.z||0};--i:${j}">${l.html}</div>`).join(''):file(M)}</div>`:''}</div>
<div class="deck-foot"><span>${esc(d.label)}</span><span>${i+1} / ${n}</span></div>${d.back?`<span class="deck-badge">${FLIP}</span>`:''}</div>
${d.back?`<div class="deck-back"><div class="deck-paper"></div><div class="deck-back-text"><h3>${esc(d.back.title)}</h3>${[].concat(d.back.text||[]).map(t=>`<p>${esc(t)}</p>`).join('')}${d.back.facts?`<dl>${d.back.facts.map(([k,v])=>`<dt>${esc(k)}</dt><dd>${esc(v)}</dd>`).join('')}</dl>`:''}${d.back.link?`<p><a href="${esc(link(d.back.link.href))}">${esc(d.back.link.label)}</a></p>`:''}</div></div>`:'<div class="deck-back"><div class="deck-paper"></div></div>'}</article>`};

/* ---------- the room: slow folds of silk that glow under the pointer. Without WebGL 2 the CSS gradient stays ---------- */
const silk=canvas=>{const g=canvas.getContext('webgl2',{alpha:false,antialias:false,powerPreference:'low-power'});if(!g)return null;
  const sh=(t,s)=>{const o=g.createShader(t);g.shaderSource(o,'#version 300 es\nprecision highp float;'+s);g.compileShader(o);g.attachShader(pr,o)},pr=g.createProgram();
  sh(g.VERTEX_SHADER,'out vec2 v;void main(){v=vec2(gl_VertexID==1?3.:-1.,gl_VertexID==2?3.:-1.);gl_Position=vec4(v,0.,1.);}');
  sh(g.FRAGMENT_SHADER,`in vec2 v;out vec4 o;uniform vec3 c1,c2;uniform float t,a,s;uniform vec2 m;
float h(vec2 p){p=fract(p*vec2(123.34,456.21));p+=dot(p,p+45.32);return fract(p.x*p.y);}
float n(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*f*(f*(f*6.-15.)+10.);return mix(mix(h(i),h(i+vec2(1,0)),f.x),mix(h(i+vec2(0,1)),h(i+vec2(1,1)),f.x),f.y);}
void main(){vec2 p=v*vec2(a,1.),q=(v-m)*vec2(a,1.);float d=dot(q,q);vec2 w=p*.8+vec2(s*.5+t*.02,t*.014);
w+=.55*vec2(n(w*1.3+t*.03),n(w*1.3+9.-t*.025));float k=(n(w*1.2)+.2*exp(-d*6.))*9.,fold=.5+.5*sin(k*2.2),f=fwidth(k),line=1.-smoothstep(f*.5,f*1.7,abs(fract(k)-.5));
vec3 c=mix(c1,c2,smoothstep(0.,1.3,length(v*vec2(.8,.9))));c*=.82+.36*fold*fold;c+=c1*.4*exp(-d*3.5);c+=vec3(1.,.85,.65)*line*(.03+.14*exp(-d*5.));
o=vec4(pow(c,vec3(1./2.2))+(h(gl_FragCoord.xy*.013)-.5)*.012,1.);}`);
  g.linkProgram(pr);if(!g.getProgramParameter(pr,g.LINK_STATUS))return null;g.useProgram(pr);const u=n=>g.getUniformLocation(pr,n),U=['c1','c2','t','a','s','m'].map(u),lin=c=>c.map(v=>(v/255)**2.2);
  canvas.addEventListener('webglcontextlost',()=>canvas.classList.remove('on'));canvas.classList.add('on');
  return{size(w,h,q){canvas.width=max(1,w*q);canvas.height=max(1,h*q);g.viewport(0,0,canvas.width,canvas.height);g.uniform1f(U[3],w/h)},
    draw(c1,c2,t,s,x,y){g.uniform3fv(U[0],lin(c1));g.uniform3fv(U[1],lin(c2));g.uniform1f(U[2],t);g.uniform1f(U[4],s);g.uniform2f(U[5],x,y);g.drawArrays(g.TRIANGLES,0,3)},end(){g.getExtension('WEBGL_lose_context')?.loseContext()}}};

/* ---------- the deck ---------- */
const WORDS={prev:'Back',next:'Next',flip:'Flip',all:'All cards',one:'One card',of:'of',region:'Cards'};
const createDeck=(root,list,{layout='stage',loop=false,page=false,room=true,floats=true,controls=true,progress=true,overview=true,ratio=.68,start=0,words={},onChange}={})=>{
  const W={...WORDS,...words},n=list.length,moods=list.map(d=>moodOf(d.mood)).map(m=>({...m,r:rgb(m.room),e:rgb(m.edge)})),calm=matchMedia('(prefers-reduced-motion:reduce)');loop=loop&&n>4;
  if(!n)throw Error('createDeck needs at least one card');
  vector('ball');root.classList.add('deck');root.classList.toggle('deck-page',page);root.setAttribute('role','region');root.setAttribute('aria-roledescription','carousel');root.setAttribute('aria-label',W.region);
  root.innerHTML=`${room?'<canvas class="deck-room" aria-hidden="true"></canvas>':''}<div class="deck-floats" aria-hidden="true"></div>${progress?`<div class="deck-progress" role="group" aria-label="${esc(W.region)}">${n<=12?list.map((d,i)=>`<button style="--i:${i}" aria-label="${i+1}: ${esc(d.title||d.label)}"></button>`).join(''):`<i class="deck-bar" style="--f:calc((var(--p,0) + 1)/${n})"></i>`}</div>`:''}
<div class="deck-view" tabindex="0" role="group" aria-label="${esc(W.region)}">${list.map((d,i)=>cardHTML(d,i,n)).join('')}</div><div class="deck-floats near" aria-hidden="true"></div><p class="deck-sr" aria-live="polite"></p>
${controls?`<div class="deck-controls"><button data-do="prev">${esc(W.prev)}</button><span class="deck-pos"></span>${list.some(d=>d.back)?`<button data-do="flip" class="deck-flip">${esc(W.flip)}</button>`:''}${overview?`<button data-do="all">${esc(W.all)}</button>`:''}<button data-do="next">${esc(W.next)}</button></div>`:''}`;
  const $=s=>root.querySelector(s),view=$('.deck-view'),bars=[...root.querySelectorAll('.deck-progress button')],btn=k=>$(`[data-do=${k}]`),off=new AbortController(),on=(t,e,f,o)=>t.addEventListener(e,f,{signal:off.signal,...o});
  const C=[...view.children].map((el,i)=>{const f=el.querySelector('.deck-figure'),all=[...(f?.textContent||'').matchAll(/\d[\d,]*(\.\d+)?/g)],m=all.length===1&&!/\s/.test(f.textContent)&&all[0];return{el,front:el.querySelector('.deck-front'),back:el.querySelector('.deck-back'),fig:f,full:f?.textContent,num:m&&[m[0],+m[0].replace(/,/g,''),(m[1]||'.').length-1,m[0].includes(',')],fa:0,tx:0,ty:0,vx:0,vy:0,at:0,lift:0,flipped:false,css:{}}});
  const s=spring();let cur=-1,all=false,grid=0,drag=null,moved=false,t=0,flow=0,lastP=0,hot=-1,knows=calm.matches,V={w:1,h:1,W:1,H:1,s:1,cols:1,rows:1},gy=0,from=LAYOUTS[layout]||LAYOUTS.stage,to=from,blend=1,level=2,dead=false;
  s.pos=s.to=clamp(start,0,n-1);lastP=s.pos;const ptr={x:0,y:0,sx:0,sy:0,on:false};
  const rel=i=>{const d=i-s.pos;return loop?mod(d+n/2,n)-n/2:d},write=(c,k,v)=>{if(c.css[k]!==v){c.css[k]=v;k[0]==='-'?c.el.style.setProperty(k,v):c.el.style[k]=v}};

  /* which card is in front, what can be focused, what is read out */
  const sync=()=>{C.forEach((c,i)=>{const live=i===cur&&!all;c.front.inert=!live||c.flipped;c.back.inert=!live||!c.flipped;c.el.classList.toggle('deck-on',live);if(all){c.el.tabIndex=0;c.el.setAttribute('role','button')}else{c.el.removeAttribute('tabindex');c.el.removeAttribute('role')}
      const v=c.el.querySelector('video');if(v)live&&!calm.matches?v.play().catch(()=>{}):v.pause()});
    if(controls){$('.deck-pos').textContent=`${cur+1} ${W.of} ${n}`;btn('prev').disabled=!loop&&!cur;btn('next').disabled=!loop&&cur===n-1;const f=btn('flip');if(f){f.disabled=!list[cur].back;f.ariaPressed=C[cur].flipped}}
    bars.forEach((b,i)=>b.ariaCurrent=i===cur?'true':null)};
  const seek=k=>{s.to=loop?k:clamp(k,0,n-1);const i=mod(s.to,n);if(i!==cur){if(C[cur])C[cur].flipped=false;const first=cur<0;cur=i;C[i].at=t+(first?.7:0);sync();const d=list[i];$('.deck-sr').textContent=first?'':[`${i+1} ${W.of} ${n}`,d.eyebrow,C[i].full,d.title,d.text].filter(Boolean).join('. ');if(!first&&d.celebrate)burst(60);onChange?.(i,d)}wake()};
  const go=i=>seek(loop?s.to+mod(i-mod(s.to,n)+n/2,n)-n/2|0:i),next=()=>seek(round(s.to)+1),prev=()=>seek(round(s.to)-1);
  const flip=(v=!C[cur].flipped)=>{if(!list[cur].back||all)return;knows=true;C[cur].flipped=v;sync();if(v)$('.deck-sr').textContent=[list[cur].back.title].concat(list[cur].back.text||[]).join('. ');wake()};
  const showAll=(v,i=cur)=>{all=v;gy=0;root.classList.toggle('deck-all',v);if(btn('all'))btn('all').textContent=v?W.one:W.all;C[cur].flipped=false;go(i);sync();wake()};
  const setLayout=k=>{if(!LAYOUTS[k]||LAYOUTS[k]===to)return;from=to;to=LAYOUTS[k];blend=0;wake()};

  /* input: buttons, keys, drag, wheel. In a page with other content, only a sideways wheel moves the cards */
  btn('prev')?.addEventListener('click',prev);btn('next')?.addEventListener('click',next);btn('flip')?.addEventListener('click',()=>flip());btn('all')?.addEventListener('click',()=>showAll(!all));bars.forEach((b,i)=>b.onclick=()=>showAll(false,i));
  on(page?window:root,'keydown',e=>{if(e.metaKey||e.ctrlKey||e.altKey||e.target.closest?.('input,textarea,select,[contenteditable]'))return;const k=e.key,ui=e.target.closest?.('button,a,video');
    if(all){if(k==='Escape')showAll(false);else if((k==='Enter'||k===' ')&&e.target.matches?.('.deck-card')){e.preventDefault();showAll(false,+e.target.dataset.i);view.focus()}return}
    const f={ArrowRight:next,ArrowLeft:prev,Home:()=>go(0),End:()=>go(n-1),Escape:()=>flip(false)}[k]||((k===' '||k==='Enter')&&!ui&&flip);if(f){if(k!=='Escape')e.preventDefault();f===flip?flip():f()}});
  const stepPx=()=>V.W*1.12;
  on(view,'pointerdown',e=>{moved=false;if(e.button)return;drag={id:e.pointerId,x:e.clientX,y:e.clientY,p:s.pos,g:gy,lx:e.clientX,lt:e.timeStamp,v:0}});
  on(window,'pointermove',e=>{const b=view.getBoundingClientRect();ptr.x=e.clientX-b.left-b.width/2;ptr.y=e.clientY-b.top-b.height/2;ptr.on=abs(ptr.x)<b.width/2&&abs(ptr.y)<b.height/2;hot=ptr.on?+(e.target.closest?.('.deck-card')?.dataset.i??-1):-1;if(!root.contains(e.target))hot=-1;
    if(!drag||e.pointerId!==drag.id)return;const dx=e.clientX-drag.x,dy=e.clientY-drag.y;if(!moved&&abs(all?dy:dx)<6)return;
    if(!moved){moved=true;view.setPointerCapture(e.pointerId);view.classList.add('dragging');drag.x=e.clientX;drag.y=e.clientY;return} // start from here, so the card does not jump
    if(all){gy=drag.g+dy;wake();return}
    let p=drag.p-dx/stepPx();if(!loop)p=p<0?p*.3:p>n-1?n-1+(p-n+1)*.3:p; // rubber band at the ends
    const dt=max(1,e.timeStamp-drag.lt);drag.v=mix(drag.v,-(e.clientX-drag.lx)/stepPx()/dt*1000,.4);drag.lx=e.clientX;drag.lt=e.timeStamp;s.pos=p;wake()},{passive:true});
  const drop=e=>{if(e.pointerType!=='mouse'){ptr.on=false;hot=-1}if(!drag||e.pointerId!==drag.id)return;const d=drag;drag=null;view.classList.remove('dragging');if(!moved||all)return;if(e.timeStamp-d.lt>90)d.v=0;s.vel=d.v; // a finger that stopped has no speed left
    const f=round(d.p);seek(clamp(round(s.pos+d.v*.16),f-1,f+1))};
  on(window,'pointerup',drop);on(window,'pointercancel',drop);on(document.documentElement,'pointerleave',()=>{ptr.on=false;hot=-1});
  on(view,'dragstart',e=>e.preventDefault());
  on(view,'click',e=>{if(moved){e.preventDefault();e.stopPropagation();return}if(e.target.closest('a,button,video[controls]'))return;const c=e.target.closest('.deck-card');if(!c)return all&&showAll(false);const i=+c.dataset.i;all?showAll(false,i):i===cur?flip():go(i)},{capture:true});
  let wAt=0,wLast=0,wD=0; // one card per flick: the long tail of a trackpad swipe is ignored
  on(view,'wheel',e=>{if(e.ctrlKey)return;const side=abs(e.deltaX)>abs(e.deltaY);if(all){if(V.over>0){e.preventDefault();gy-=e.deltaY;wake()}return}if(!page&&!side||e.target.closest('.deck-back-text')&&!side&&C[cur].flipped)return;e.preventDefault();
    const d=side?e.deltaX:e.deltaY,a=abs(d)*(e.deltaMode?30:1),q=performance.now();if(a>6&&(q-wLast>160||q-wAt>420&&a>wD*1.4+8||q-wAt>620&&a>=wD&&a>60)){wAt=q;seek(round(s.to)+sign(d))}wLast=q;wD=a},{passive:false});

  /* sizes: the card fills the height, never more than 84% of the width, and grows a little taller on a phone */
  let bg=room?silk($('.deck-room')):null;
  const size=()=>{const w=V.w=view.clientWidth||1,h=V.h=view.clientHeight||1;V.W=min(h*.86*ratio,w*.84);V.H=min(h*.86,V.W/min(ratio,max(ratio*.86,.58)));if(w>h)V.H=V.W/ratio;V.P=2*h;
    const u=max(V.W/20,13);root.style.setProperty('--w',V.W+'px');root.style.setProperty('--h',V.H+'px');root.style.setProperty('--u',u+'px');view.style.perspective=V.P+'px';
    V.s=0;for(let c=1;c<=n;c++){const r=Math.ceil(n/c),k=min(w*.94/c/(V.W*1.1),h*.94/r/(V.H*1.08));if(k>V.s)Object.assign(V,{s:k,cols:c,rows:r})}
    if(V.s*V.W<104){V.s=min(104/V.W,.9);V.cols=max(1,w*.94/(V.W*V.s*1.1)|0);V.rows=Math.ceil(n/V.cols)}V.over=max(0,V.rows*V.H*1.08*V.s-h*.94); // too many to fit: the overview scrolls
    bg?.size(root.clientWidth,root.clientHeight,[.35,.7,min(devicePixelRatio||1,1.5)][level]);wake()};

  /* floating vectors: they spring home, flee the pointer and lean into the swipe */
  const boxes=root.querySelectorAll('.deck-floats'),small=()=>root.clientWidth<700;let F=[];
  /* x, y (from -1 to 1), size. Bigger ones come nearer and pass in front of the cards, so they stay in the corners */
  const SPOTS=[[-.94,.84,1.2],[.95,.8,1.1],[-.8,-.8,.8],[.78,-.86,.6],[-.62,.3,.5],[.66,-.3,.55],[-.9,-.2,.7],[.92,.12,.75],[-.46,-.94,.5],[.44,.9,.55],[-.5,.78,.6],[.56,.46,.45],[-.7,-.42,.4],[.94,-.5,.6]],
    SMALL=[[-.86,.93,.8],[.88,.9,.75],[-.9,-.93,.65],[.86,-.95,.6],[-.96,.1,.5],[.97,-.2,.5],[-.3,.97,.45],[.3,-.98,.4]];
  const stock=()=>{F.forEach(f=>f.el.remove());F=floats&&level?(small()?SMALL:SPOTS).map(([nx,ny,z],i)=>{const near=i<2,el=document.createElement('i');el.className='deck-float';boxes[+near].append(el);
    return{el,nx,ny,z,near,o:[0,0],v:[0,0],r:(i*37)%50-25,ph:i*2.4,pop:0,kind:-1}}):[]};
  const float=(f,i,dt,still)=>{const names=list[cur].floats||[];if(f.kind!==cur){f.pop=still?0:damp(f.pop,-.15,9,dt);if(f.pop<.03){f.kind=cur;f.el.innerHTML=names.length?vector(names[i%names.length]):''}}else f.pop=still?1:damp(f.pop,1,4+i%4,dt);
    const w=root.clientWidth/2,h=root.clientHeight/2,x=w+f.nx*w+8*sin(t*.4+f.ph),y=h+f.ny*h+12*sin(t*.5+f.ph*2),px=ptr.x+w,py=ptr.y+view.offsetTop+view.clientHeight/2;f.v[0]-=flow*dt*(f.near?420:180);
    if(ptr.on&&!still){const dx=x+f.o[0]-px,dy=y+f.o[1]-py,r=Math.hypot(dx,dy);if(r<150){const k=(1-r/150)**2*2600*dt/(r+8);f.v[0]+=dx*k;f.v[1]+=dy*k}}
    for(const j of[0,1]){f.v[j]=(f.v[j]-f.o[j]*7*dt)*Math.exp(-2.1*dt);f.o[j]=clamp(f.o[j]+f.v[j]*dt,-220,220)}
    f.el.style.transform=`translate(${(x+f.o[0]).toFixed(1)}px,${(y+f.o[1]).toFixed(1)}px) rotate(${(f.r+14*sin(t*.35+f.ph)+f.o[0]*.12).toFixed(1)}deg) scale(${max(0,f.pop*f.z*(1-.35*grid)).toFixed(3)})`};
  const burst=(k=40,x=root.clientWidth/2,y=root.clientHeight*.9)=>{if(calm.matches)return;for(let i=0;i<k;i++){const b=document.createElement('i'),vx=(Math.random()-.5)*root.clientWidth*.9,up=root.clientHeight*(.45+Math.random()*.45),r=Math.random()*900-450;b.className='deck-bit';b.style.background=['#e2512f','#e9b75a','#ff8fb0','#7fd0ff','#f6efe2','#5cc093'][i%6];root.append(b);
    b.animate([0,.25,.5,.75,1].map(q=>({transform:`translate(${x+vx*q}px,${y-up*(4*q*(1-q))+q*q*60}px) rotate(${r*q}deg) rotateX(${r*2*q}deg)`,opacity:q>.8?0:1})),{duration:1500+Math.random()*900,easing:'linear'}).onfinish=()=>b.remove()}};

  /* one frame: move the spring, then place everything from that one number */
  const KEYS=['x','y','z','ry','rz'];
  const frame=(dt,still)=>{t+=dt;if(calm.matches){s.pos=s.to;s.vel=0}else if(!(drag&&moved&&!all))s.step(dt);flow=still?0:damp(flow,clamp((s.pos-lastP)/dt,-9,9),9,dt);lastP=s.pos;
    grid=still?+all:damp(grid,+all,5,dt);if(abs(grid-all)<.001)grid=+all;blend=still?1:min(1,blend+dt/.7);gy=V.over?clamp(gy,-V.over,0):0;const B=ease(blend);
    const nx=ptr.on?clamp(ptr.x/V.w*2,-1,1):.25*sin(t*.5),ny=ptr.on?clamp(-ptr.y/V.h*2,-1,1):.2*cos(t*.37);ptr.sx=still?0:damp(ptr.sx,nx,5,dt);ptr.sy=still?0:damp(ptr.sy,ny,5,dt);
    view.style.perspectiveOrigin=`${(50+ptr.sx*6).toFixed(2)}% ${(50-ptr.sy*4).toFixed(2)}%`;root.style.setProperty('--p',loop?mod(s.pos,n):s.pos);
    {const p=loop?mod(s.pos,n):clamp(s.pos,0,n-1),a=Math.floor(p),b=loop?(a+1)%n:min(n-1,a+1),q=p-a,c1=moods[a].r.map((v,i)=>mix(v,moods[b].r[i],q)),c2=moods[a].e.map((v,i)=>mix(v,moods[b].e[i],q));
      if(bg)bg.draw(c1,c2,t,s.pos,ptr.sx,ptr.sy);const key=css(c1)+css(c2);if(key!==root._c){root._c=key;root.style.setProperty('--room',css(c1));root.style.setProperty('--edge',css(c2))}}
    C.forEach((c,i)=>{const d=rel(i),a=abs(d),front=i===cur,pose=l=>{const q=l.at(d,n);return{s:1,o:clamp(l.reach+.5-a,0,1),...q,pop:q.pop??1-a*.5}},P1=pose(to),P=blend<1?pose(from):P1;
      const m=k=>mix(P[k]||0,P1[k]||0,B),row=i/V.cols|0,inRow=row<V.rows-1?V.cols:n-row*V.cols,gx=((i%V.cols)-(inRow-1)/2)*1.1*V.s,g0=V.over?V.H*1.08*V.s*(row+.5)+gy-V.h*.47:(row-(V.rows-1)/2)*V.H*1.08*V.s;
      const intro=still?1:ease((t-.1-min(a,4)*.08)/1.4),want=hot===i&&!still&&(front||grid>.5)&&!(drag&&moved);c.lift=damp(c.lift,hot===i&&(grid>.5||!front)&&!still?1:0,8,dt);
      const[X,Y,Z,RY,RZ]=KEYS.map(m),x=mix(X,gx,grid)*V.W,y=mix(Y*V.W+(still?0:.013*V.W*sin(t*.9+i)),g0,grid)+(1-intro)*V.h*1.1,z=(mix(Z,0,grid)+c.lift*.12)*V.W,sc=mix(m('s'),V.s*(1+c.lift*.05),grid),o=mix(m('o'),1,grid);
      const vis=o>.01&&abs(x)-V.W*.8<V.w/2*(1-min(z,0)/V.P)&&abs(y)-V.H*.8<V.h*(1.2+(1-intro)*2);write(c,'visibility',vis?'visible':'hidden');if(!vis)return; // nothing off screen costs time
      const lx=want?clamp((ptr.x-x)/(V.W*sc/2),-1,1):0,ly=want?clamp((ptr.y-y)/(V.H*sc/2),-1,1):0; // tilt on its own softer spring
      if(still){c.tx=c.ty=c.vx=c.vy=0}else{c.vx+=((-ly*10-c.tx)*70-c.vx*9)*dt;c.vy+=((lx*16-c.ty)*70-c.vy*9)*dt;c.tx+=c.vx*dt;c.ty+=c.vy*dt}
      let peek=0;if(front&&!all&&!knows&&list[i].back){const q=t-c.at-3,h=q%6;if(q>0&&q<12&&h<1.5)peek=46*sin(h/1.5*PI)} // shows that there is a back, until the first flip
      c.fa=still?c.flipped*180:damp(c.fa,c.flipped?180:peek,7,dt);const idle=still?0:want?.2:1,turn=c.ty+c.fa+RY*(1-grid)+idle*3.4*sin(t*.6)+(1-intro)*137,seenBack=cos(turn*PI/180)<.3,pop=clamp(cos(c.fa*PI/180)*1.4,0,1)*mix(clamp(m('pop'),0,1),.5,grid);
      write(c,'transform',`translate(-50%,-50%) translate3d(${x.toFixed(1)}px,${y.toFixed(1)}px,${z.toFixed(1)}px) rotateZ(${(RZ*(1-grid)+clamp(flow*1.1,-7,7)*(1-grid)+(1-intro)*28).toFixed(2)}deg) rotateX(${(c.tx+idle*1.1*sin(t*.8)).toFixed(2)}deg) rotateY(${turn.toFixed(2)}deg) scale(${sc.toFixed(4)})`);
      if(c.sb!==seenBack){c.sb=seenBack;c.back.style.visibility=seenBack?'':'hidden'} // while a card fades, browsers can let the back's text shine through
      write(c,'zIndex',String(1000+round((mix(Z,0,grid)+c.lift*.3)*200)-(front?0:round(a))));write(c,'opacity',o>.995?'':o.toFixed(2));write(c,'--pop',pop.toFixed(2));write(c,'--shade',(clamp(a,0,3)*.13*(1-grid)).toFixed(2));write(c,'--s',((c.ty+c.tx*.6)/16+.25*sin(t*.35+i)-clamp(d,-1.4,1.4)*.5).toFixed(3));
      if(c.num){const q=still||!front||all?1:clamp((t-c.at)/1.4,0,1),v=c.num[1]*ease(q),txt=q===1?c.full:c.full.replace(c.num[0],v.toLocaleString('en-US',{minimumFractionDigits:c.num[2],maximumFractionDigits:c.num[2],useGrouping:c.num[3]}));if(txt!==c.txt)c.fig.textContent=c.txt=txt}});
    F.forEach((f,i)=>float(f,i,dt,still))};

  /* the loop sleeps off screen. On a slow device the room gets softer, then the extras go */
  let raf=0,prevT=0,seen=true,sum=0,cnt=0,skip=40;
  const judge=dt=>{if(!document.hasFocus()){skip=20;return}if(skip-->0)return;skip=0;sum+=dt;if(++cnt<60)return;const a=sum/cnt;sum=cnt=0;if(a>.024&&level){level--;skip=30;if(!level)stock();size()}};
  const tick=now=>{raf=0;if(dead||calm.matches)return;const dt=(now-prevT)/1000;prevT=now;if(dt<.5)judge(dt);frame(clamp(dt,.001,.04),false);if(seen)raf=requestAnimationFrame(tick)};
  const wake=()=>{if(dead||!seen||raf)return;if(calm.matches)raf=requestAnimationFrame(()=>{raf=0;if(!dead)frame(.016,true)});else{prevT=performance.now();raf=requestAnimationFrame(tick)}};
  const io=new IntersectionObserver(e=>{seen=e.at(-1).isIntersecting;wake()}),ro=new ResizeObserver(()=>{if((F.length===8)!==small()&&floats)stock();size()});
  stock();go(s.to);io.observe(root);ro.observe(root);on(calm,'change',()=>{sync();wake()});size();
  return{go,next,prev,flip,overview:showAll,setLayout,burst,get index(){return cur},get position(){return s.pos},root,
    destroy(){dead=true;cancelAnimationFrame(raf);off.abort();io.disconnect();ro.disconnect();bg?.end();root.replaceChildren();root.classList.remove('deck','deck-page','deck-all')}}};

globalThis.CardDeck={createDeck,cardHTML,vector,LAYOUTS,MOODS,moodFrom,contrast,spring,VECTORS:Object.keys(DRAW)};
})();
```

### Add-on for real 3D objects (optional)

<!-- file: card-deck-3d.js -->

```js
/* Optional add-on: real 3D objects on the cards. Needs three.js r159, passed in as T.
   Put <div data-object="star"></div> in a card's media, then call objects3D(deck.root,THREE).
   One hidden WebGL canvas draws every object, so any number of cards costs one graphics context. */
CardDeck.objects3D=(root,T,more={})=>{
  const PI=Math.PI,R=new T.WebGLRenderer({antialias:true,alpha:true}),scene=new T.Scene(),cam=new T.PerspectiveCamera(28,1,.1,50),calm=matchMedia('(prefers-reduced-motion:reduce)');cam.position.z=5;
  /* light: a small studio of softboxes for reflections, one warm sun from the top left */
  {const e=new T.Scene();e.background=new T.Color('#4b4048');for(const[w,h,x,y,z,c,k]of[[9,4,0,9,4,'#fff',7],[2.5,9,-9,1,5,'#ffeedd',5],[2,8,9,2,3,'#ffc9a0',5],[12,6,-2,3,11,'#fff',1.4],[8,3,2,-9,4,'#8fa8ff',1.5]]){const m=new T.Mesh(new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({color:new T.Color(c).multiplyScalar(k),side:2}));m.position.set(x,y,z);m.lookAt(0,0,0);e.add(m)}
   const p=new T.PMREMGenerator(R);scene.environment=p.fromScene(e,.03).texture;p.dispose()}
  const sun=new T.DirectionalLight('#fff6ea',1.9);sun.position.set(-3.2,5.5,9);scene.add(new T.AmbientLight('#fff',.9),sun);
  /* materials and shapes: soft clay, polished gold, round edges everywhere */
  const clay=(color,o)=>new T.MeshStandardMaterial({color,roughness:.45,envMapIntensity:.45,...o}),gold=()=>clay('#e3b255',{metalness:.9,roughness:.22,envMapIntensity:1.1});
  const rbox=(w,h,d,r=.05,s=3)=>{const q=2*s+1,g=new T.BoxGeometry(1,1,1,q,q,q),a=g.attributes.position,b=g.attributes.normal,v=new T.Vector3(),e=.5/q,H=[w/2-r,h/2-r,d/2-r];
    for(let i=0;i<a.count;i++){v.fromBufferAttribute(a,i);const S=v.toArray().map(Math.sign);v.set(v.x-S[0]*e,v.y-S[1]*e,v.z-S[2]*e).normalize();b.setXYZ(i,v.x,v.y,v.z);a.setXYZ(i,H[0]*S[0]+v.x*r,H[1]*S[1]+v.y*r,H[2]*S[2]+v.z*r)}return g};
  const ball=(r,n=28)=>new T.SphereGeometry(r,n,n*.7|0),cyl=(a,b,h,n=36)=>new T.CylinderGeometry(a,b,h,n),lathe=p=>new T.LatheGeometry(p.map(a=>new T.Vector2(...a)),40),torus=(r,t)=>new T.TorusGeometry(r,t,20,72);
  const slab=(pts,d)=>new T.ExtrudeGeometry(new T.Shape(pts.map(p=>new T.Vector2(...p))),{depth:d,bevelSize:.03,bevelThickness:.03,bevelSegments:4}).translate(0,0,-d/2);
  /* a model is a list of parts: [shape, colour or material, [x,y,z], [turn x,y,z]] */
  const model=parts=>{const g=new T.Group();for(const[geo,c,p=[0,0,0],r=[0,0,0]]of parts){const m=new T.Mesh(geo,c.isMaterial?c:clay(c));m.position.set(...p);m.rotation.set(...r);g.add(m)}return g};
  const kit={T,clay,gold,rbox,ball,cyl,lathe,torus,slab,model},CORAL='#e2512f',CREAM='#f6efe2',INK='#1d1614';
  const MODELS={
    star:()=>model([[slab(Array.from({length:10},(_,i)=>{const a=i*PI/5,r=i%2?.27:.55;return[Math.sin(a)*r,Math.cos(a)*r]}),.16),clay('#ffc23d',{roughness:.25,envMapIntensity:.8})]]),
    ring:()=>model([[torus(.42,.085),gold()],[new T.OctahedronGeometry(.17,1),new T.MeshPhysicalMaterial({color:'#e4f4ff',roughness:.04,metalness:.25,flatShading:true,clearcoat:1,envMapIntensity:1.7}),[0,.6,0]]]),
    camera:()=>model([[rbox(1,.62,.34,.09,4),'#2b2422'],[rbox(1.01,.2,.35,.06),CREAM,[0,.2,0]],[cyl(.24,.24,.2),'#4a403c',[0,-.04,.24],[PI/2,0,0]],[cyl(.17,.17,.03),'#5fb3c9',[0,-.04,.35],[PI/2,0,0]],[rbox(.2,.1,.16,.03),CORAL,[-.3,.35,0]],[ball(.05),gold(),[.36,.22,.17]]]),
    pin:()=>model([[lathe([[0,-.55],[.04,-.45],[.18,-.05],[.26,.13],[.27,.26],[.22,.4],[.12,.49],[0,.52]]),CORAL],[ball(.12),CREAM,[0,.24,.17]]]),
    plane:()=>model([[lathe([[0,-.62],[.05,-.58],[.1,-.35],[.115,.1],[.1,.4],[.05,.55],[0,.59]]),CREAM],[slab([[0,.16],[.75,-.18],[.75,-.32],[0,-.14],[-.75,-.32],[-.75,-.18]],.02),CORAL],[slab([[0,-.38],[.28,-.5],[.28,-.58],[0,-.54],[-.28,-.58],[-.28,-.5]],.015),CORAL],[rbox(.035,.16,.26,.015),CORAL,[0,-.5,.15]]]),
    balloon:()=>{const l=[],prof=[];for(let i=0;i<=22;i++){const a=i/22*PI*.93;prof.push(new T.Vector2(Math.sin(a)*.5*(a>1.6?1-.12*(a-1.6)**2:1)+.001,Math.cos(a)*.5*(a>1.6?1.22:1)))}prof.reverse();
      for(let i=0;i<12;i++)l.push([new T.LatheGeometry(prof,5,i*PI/6,PI/6),[CREAM,'#e9b75a','#2a8d99'][i%3]]);l.push([rbox(.2,.16,.2,.03),'#8a5630',[0,-.92,0]]);for(const x of[-1,1])for(const z of[-1,1])l.push([cyl(.006,.006,.3,6),INK,[x*.085,-.72,z*.085]]);return model(l)},
    trophy:()=>model([[lathe([[0,-.12],[.1,-.1],[.27,.05],[.34,.28],[.36,.52],[.32,.52],[.29,.3],[.2,.1],[0,0]]),gold()],[cyl(.05,.09,.24),gold(),[0,-.22,0]],[rbox(.5,.16,.5,.05),INK,[0,-.4,0]],[torus(.16,.032),gold(),[-.38,.28,0]],[torus(.16,.032),gold(),[.38,.28,0]]]),...more};
  const items=[...root.querySelectorAll('[data-object]')].filter(el=>MODELS[el.dataset.object]).map(el=>{const o=MODELS[el.dataset.object](kit),g=new T.Group(),b=new T.Box3().setFromObject(o),s=b.getSize(new T.Vector3());o.position.sub(b.getCenter(new T.Vector3()));g.add(o);g.scale.setScalar(1.75/Math.max(s.x,s.y,Math.hypot(s.x,s.z)*.9));g.visible=false;scene.add(g);
    const c=document.createElement('canvas');c.style.cssText='position:absolute;inset:0;width:100%;height:100%';c.setAttribute('aria-hidden','true');if(getComputedStyle(el).position==='static')el.style.cssText+='position:absolute;inset:0';el.replaceChildren(c);return{el,g,c,x:c.getContext('2d'),card:el.closest('.deck-card')}});
  let t=0,prev=0,raf=0,seen=true,dead=false;const q=Math.min(devicePixelRatio||1,2);
  const draw=()=>{for(const it of items){if(it.card?.style.visibility==='hidden')continue;const w=it.el.clientWidth*q|0,h=it.el.clientHeight*q|0;if(!w||!h)continue;const S=parseFloat(it.card?.style.getPropertyValue('--s'))||0;
    if(it.c.width!==w||it.c.height!==h){it.c.width=w;it.c.height=h}R.setSize(w,h,false);cam.aspect=w/h;cam.position.z=5*Math.max(1,h/w);cam.updateProjectionMatrix();
    it.g.visible=true;it.g.rotation.set(.18+.08*Math.sin(t*.8),S*1.3+.55*Math.sin(t*.6)+.3,.06*Math.sin(t*.7));it.g.position.y=.05*Math.sin(t*1.1);R.render(scene,cam);it.g.visible=false;it.x.clearRect(0,0,w,h);it.x.drawImage(R.domElement,0,0)}};
  const tick=n=>{raf=0;if(dead)return;t+=Math.min(.04,(n-prev)/1000);prev=n;draw();if(seen&&!calm.matches)raf=requestAnimationFrame(tick)},wake=()=>{if(!raf&&!dead){prev=performance.now();raf=requestAnimationFrame(tick)}};
  const io=new IntersectionObserver(e=>{seen=e.at(-1).isIntersecting;if(seen)wake()});io.observe(root);if(calm.matches)root.addEventListener('click',()=>setTimeout(wake,60));wake();
  return{destroy(){dead=true;cancelAnimationFrame(raf);io.disconnect();R.dispose();items.forEach(i=>i.c.remove())}}};
```
