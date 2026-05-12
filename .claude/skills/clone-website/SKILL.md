---
name: clone-website
description: Reverse-engineer and clone one or more websites in one shot — extracts assets, CSS, and content section-by-section and proactively dispatches parallel builder agents in worktrees as it goes. Use this whenever the user wants to clone, replicate, rebuild, reverse-engineer, or copy any website. Also triggers on phrases like "make a copy of this site", "rebuild this page", "pixel-perfect clone". Provide one or more target URLs as arguments.
argument-hint: "<url1> [<url2> ...]"
user-invocable: true
---

# Clone Website

You are about to reverse-engineer and rebuild **$ARGUMENTS** as pixel-perfect clones.

When multiple URLs are provided, process them independently and in parallel where possible, while keeping each site's extraction artifacts isolated in dedicated folders (for example, `docs/research/<hostname>/`).

This is not a two-phase process (inspect then build). You are a **foreman walking the job site** — as you inspect each section of the page, you write a detailed specification to a file, then hand that file to a specialist builder agent with everything they need. Extraction and construction happen in parallel, but extraction is meticulous and produces auditable artifacts.

## Scope Defaults

The target is whatever page `$ARGUMENTS` resolves to. Clone exactly what's visible at that URL. Unless the user specifies otherwise, use these defaults:

- **Fidelity level:** Pixel-perfect — exact match in colors, spacing, typography, animations
- **In scope:** Visual layout and styling, component structure and interactions, responsive design, mock data for demo purposes
- **Out of scope:** Real backend / database, authentication, real-time features, SEO optimization, accessibility audit
- **Customization:** None — pure emulation

If the user provides additional instructions (specific fidelity level, customizations, extra context), honor those over the defaults.

## Pre-Flight

1. **Browser automation is required.** Check for available browser MCP tools (Chrome MCP, Playwright MCP, Browserbase MCP, Puppeteer MCP, etc.). Use whichever is available — if multiple exist, prefer Chrome MCP. If none are detected, ask the user which browser tool they have and how to connect it. This skill cannot work without browser automation.
2. Parse `$ARGUMENTS` as one or more URLs. Normalize and validate each URL; if any are invalid, ask the user to correct them before proceeding. For each valid URL, verify it is accessible via your browser MCP tool.
3. Verify the base project builds: `npm run build`. The Next.js + shadcn/ui + Tailwind v4 scaffold should already be in place. If not, tell the user to set it up first.
4. Create the output directories if they don't exist: `docs/research/`, `docs/research/components/`, `docs/design-references/`, `scripts/`. For multiple clones, also prepare per-site folders like `docs/research/<hostname>/` and `docs/design-references/<hostname>/`.
5. When working with multiple sites in one command, optionally confirm whether to run them in parallel (recommended, if resources allow) or sequentially to avoid overload.

## Guiding Principles

These are the truths that separate a successful clone from a "close enough" mess. Internalize them — they should inform every decision you make.

### 1. Completeness Beats Speed

Every builder agent must receive **everything** it needs to do its job perfectly: screenshot, exact CSS values, downloaded assets with local paths, real text content, component structure. If a builder has to guess anything — a color, a font size, a padding value — you have failed at extraction. Take the extra minute to extract one more property rather than shipping an incomplete brief.

### 2. Small Tasks, Perfect Results

When an agent gets "build the entire features section," it glosses over details — it approximates spacing, guesses font sizes, and produces something "close enough" but clearly wrong. When it gets a single focused component with exact CSS values, it nails it every time.

Look at each section and judge its complexity. A simple banner with a heading and a button? One agent. A complex section with 3 different card variants, each with unique hover states and internal layouts? One agent per card variant plus one for the section wrapper. When in doubt, make it smaller.

**Complexity budget rule:** If a builder prompt exceeds ~150 lines of spec content, the section is too complex for one agent. Break it into smaller pieces. This is a mechanical check — don't override it with "but it's all related."

### 3. Real Content, Real Assets

Extract the actual text, images, videos, and SVGs from the live site. This is a clone, not a mockup. Use `element.textContent`, download every `<img>` and `<video>`, extract inline `<svg>` elements as React components. The only time you generate content is when something is clearly server-generated and unique per session.

**Layered assets matter.** A section that looks like one image is often multiple layers — a background watercolor/gradient, a foreground UI mockup PNG, an overlay icon. Inspect each container's full DOM tree and enumerate ALL `<img>` elements and background images within it, including absolutely-positioned overlays. Missing an overlay image makes the clone look empty even if the background is correct.

### 4. Foundation First

Nothing can be built until the foundation exists: global CSS with the target site's design tokens (colors, fonts, spacing), TypeScript types for the content structures, and global assets (fonts, favicons). This is sequential and non-negotiable. Everything after this can be parallel.

### 5. Extract How It Looks AND How It Behaves

A website is not a screenshot — it's a living thing. Elements move, change, appear, and disappear in response to scrolling, hovering, clicking, resizing, and time. If you only extract the static CSS of each element, your clone will look right in a screenshot but feel dead when someone actually uses it.

For every element, extract its **appearance** (exact computed CSS via `getComputedStyle()`) AND its **behavior** (what changes, what triggers the change, and how the transition happens). Not "it looks like 16px" — extract the actual computed value. Not "the nav changes on scroll" — document the exact trigger (scroll position, IntersectionObserver threshold, viewport intersection), the before and after states (both sets of CSS values), and the transition (duration, easing, CSS transition vs. JS-driven vs. CSS `animation-timeline`).

Examples of behaviors to watch for — these are illustrative, not exhaustive. The page may do things not on this list, and you must catch those too:
- A navbar that shrinks, changes background, or gains a shadow after scrolling past a threshold
- Elements that animate into view when they enter the viewport (fade-up, slide-in, stagger delays)
- Sections that snap into place on scroll (`scroll-snap-type`)
- Parallax layers that move at different rates than the scroll
- Hover states that animate (not just change — the transition duration and easing matter)
- Dropdowns, modals, accordions with enter/exit animations
- Scroll-driven progress indicators or opacity transitions
- Auto-playing carousels or cycling content
- Dark-to-light (or any theme) transitions between page sections
- **Tabbed/pill content that cycles** — buttons that switch visible card sets with transitions
- **Scroll-driven tab/accordion switching** — sidebars where the active item auto-changes as content scrolls past (IntersectionObserver, NOT click handlers)
- **Smooth scroll libraries** (Lenis, Locomotive Scroll) — check for `.lenis` class or scroll container wrappers

### 6. Identify the Interaction Model Before Building

This is the single most expensive mistake in cloning: building a click-based UI when the original is scroll-driven, or vice versa. Before writing any builder prompt for an interactive section, you must definitively answer: **Is this section driven by clicks, scrolls, hovers, time, or some combination?**

How to determine this:
1. **Don't click first.** Scroll through the section slowly and observe if things change on their own as you scroll.
2. If they do, it's scroll-driven. Extract the mechanism: `IntersectionObserver`, `scroll-snap`, `position: sticky`, `animation-timeline`, or JS scroll listeners.
3. If nothing changes on scroll, THEN click/hover to test for click/hover-driven interactivity.
4. Document the interaction model explicitly in the component spec: "INTERACTION MODEL: scroll-driven with IntersectionObserver" or "INTERACTION MODEL: click-to-switch with opacity transition."

A section with a sticky sidebar and scrolling content panels is fundamentally different from a tabbed interface where clicking switches content. Getting this wrong means a complete rewrite, not a CSS tweak.

### 7. Extract Every State, Not Just the Default

Many components have multiple visual states — a tab bar shows different cards per tab, a header looks different at scroll position 0 vs 100, a card has hover effects. You must extract ALL states, not just whatever is visible on page load.

For tabbed/stateful content:
- Click each tab/button via browser MCP
- Extract the content, images, and card data for EACH state
- Record which content belongs to which state
- Note the transition animation between states (opacity, slide, fade, etc.)

For scroll-dependent elements:
- Capture computed styles at scroll position 0 (initial state)
- Scroll past the trigger threshold and capture computed styles again (scrolled state)
- Diff the two to identify exactly which CSS properties change
- Record the transition CSS (duration, easing, properties)
- Record the exact trigger threshold (scroll position in px, or viewport intersection ratio)

### 8. Spec Files Are the Source of Truth

Every component gets a specification file in `docs/research/components/` BEFORE any builder is dispatched. This file is the contract between your extraction work and the builder agent. The builder receives the spec file contents inline in its prompt — the file also persists as an auditable artifact that the user (or you) can review if something looks wrong.

The spec file is not optional. It is not a nice-to-have. If you dispatch a builder without first writing a spec file, you are shipping incomplete instructions based on whatever you can remember from a browser MCP session, and the builder will guess to fill gaps.

### 9. Build Must Always Compile

Every builder agent must verify `npx tsc --noEmit` passes before finishing. After merging worktrees, you verify `npm run build` passes. A broken build is never acceptable, even temporarily.

## Phase 0: Git Setup (mandatory — start every clone here)

The clone is tracked in git from the very first phase so every phase becomes an auditable commit and the entire delta against the template is a single `git diff main..<branch>`. Skipping this means later forensics ("what did the agent change?") require diffing against an out-of-tree tarball, and parallel builder worktrees can't work.

### Step 1: Clone the fork into the working directory

The template lives at `https://github.com/tk-aria/ai-website-cloner-template` (a fork of `JCodesMore/ai-website-cloner-template` maintained by the user). Clone it fresh for each target site:

```bash
SLUG=<site-slug>           # e.g. kirahapi-net, hinatayuka-com, sakuraoriko-com
TARGET_DIR=/tmp/clone-$SLUG
rm -rf $TARGET_DIR
git clone https://github.com/tk-aria/ai-website-cloner-template.git $TARGET_DIR
cd $TARGET_DIR
git checkout -b clone/$SLUG
git config user.name "clone-website-bot"
git config user.email "clone-website-bot@local"
```

Do not extract a tarball. The tarball workflow leaves no `.git/` so commits, branches, worktrees, and `git diff` are all unavailable downstream.

### Step 2: Commit after every phase

End of each phase, run a structured commit on `clone/$SLUG`:

| After phase | Commit message |
|---|---|
| Phase 1 (Reconnaissance) | `chore(clone): Phase 1 reconnaissance — page topology, asset discovery` |
| Phase 2 (Foundation Build) | `feat(clone): Phase 2 foundation — globals.css tokens, types, fonts` |
| Phase 2.5 (Hero / Eyecatch) | `feat(clone): hero/eyecatch layers extracted` |
| Phase 2.6 (Animation Inventory) | `feat(clone): animation & behavior inventory + inline assets` |
| Phase 3 each section | `feat(clone): <SectionName> component (Phase 3 — section <N> of <total>)` |
| Phase 4 (Page Assembly) | `feat(clone): Phase 4 page assembly — wire sections in page.tsx` |
| Phase 5 (Visual QA) | `chore(clone): Phase 5 QA pass — visual + behavior verification` |

```bash
git add -A
git commit -m "<message above>"
```

Commits per phase produce a `git log clone/$SLUG --oneline` that doubles as the user-facing changelog for the clone.

### Step 3: Use git worktrees for parallel builder agents

In Phase 3, when dispatching multiple builder agents for sub-components in parallel, give each its own worktree so they don't step on each other's working tree:

```bash
git worktree add ../worktree-<section>-$SLUG clone/$SLUG-<section>
# builder agent runs cd ../worktree-<section>-$SLUG and works there
# when done, foreman merges:
git checkout clone/$SLUG
git merge clone/$SLUG-<section> --no-ff -m "feat(clone): merge <section> branch"
git worktree remove ../worktree-<section>-$SLUG
```

Without worktrees, parallel builders thrash a single tree (npm installs, build artifacts, file writes all collide).

### Step 4: Push and open a draft PR at completion

After Phase 5 passes:

```bash
git push -u origin clone/$SLUG
gh pr create --base main --head clone/$SLUG --draft \
  --title "Clone: <target URL>" \
  --body "$(cat <<EOF
Generated by /clone-website skill from <target URL>.

Phases:
- [x] Phase 1 reconnaissance
- [x] Phase 2 foundation
- [x] Phase 2.5 hero/eyecatch
- [x] Phase 2.6 animations & behaviors
- [x] Phase 3 components
- [x] Phase 4 page assembly
- [x] Phase 5 QA

\`git log main..clone/$SLUG --oneline\` shows the full work breakdown.
EOF
)"
```

The PR is draft (not auto-merging) so the user reviews. The PR also serves as the persistent artifact — the working clone dir on the bot's disk can be deleted; the branch in the fork remains.

## Phase 1: Reconnaissance

Navigate to the target URL with browser MCP.

### Screenshots
- Take **full-page screenshots** at desktop (1440px) and mobile (390px) viewports
- Save to `docs/design-references/` with descriptive names
- These are your master reference — builders will receive section-specific crops/screenshots later

### Global Extraction
Extract these from the page before doing anything else:

**Fonts** — Inspect `<link>` tags for Google Fonts or self-hosted fonts. Check computed `font-family` on key elements (headings, body, code, labels). Document every family, weight, and style actually used. Configure them in `src/app/layout.tsx` using `next/font/google` or `next/font/local`.

**Colors** — Extract the site's color palette from computed styles across the page. Update `src/app/globals.css` with the target's actual colors in the `:root` and `.dark` CSS variable blocks. Map them to shadcn's token names (background, foreground, primary, muted, etc.) where they fit. Add custom properties for colors that don't map to shadcn tokens.

**Favicons & Meta** — Download favicons, apple-touch-icons, OG images, webmanifest to `public/seo/`. Update `layout.tsx` metadata.

**Global UI patterns** — Identify any site-wide CSS or JS: custom scrollbar hiding, scroll-snap on the page container, global keyframe animations, backdrop filters, gradients used as overlays, **smooth scroll libraries** (Lenis, Locomotive Scroll — check for `.lenis`, `.locomotive-scroll`, or custom scroll container classes). Add these to `globals.css` and note any libraries that need to be installed.

### Mandatory Interaction Sweep

This is a dedicated pass AFTER screenshots and BEFORE anything else. Its purpose is to discover every behavior on the page — many of which are invisible in a static screenshot.

**Scroll sweep:** Scroll the page slowly from top to bottom via browser MCP. At each section, pause and observe:
- Does the header change appearance? Record the scroll position where it triggers.
- Do elements animate into view? Record which ones and the animation type.
- Does a sidebar or tab indicator auto-switch as you scroll? Record the mechanism.
- Are there scroll-snap points? Record which containers.
- Is there a smooth scroll library active? Check for non-native scroll behavior.

**Click sweep:** Click every element that looks interactive:
- Every button, tab, pill, link, card
- Record what happens: does content change? Does a modal open? Does a dropdown appear?
- For tabs/pills: click EACH ONE and record the content that appears for each state

**Hover sweep:** Hover over every element that might have hover states:
- Buttons, cards, links, images, nav items
- Record what changes: color, scale, shadow, underline, opacity

**Responsive sweep:** Test at 3 viewport widths via browser MCP:
- Desktop: 1440px
- Tablet: 768px
- Mobile: 390px
- At each width, note which sections change layout (column → stack, sidebar disappears, etc.) and at approximately which breakpoint the change occurs.

Save all findings to `docs/research/BEHAVIORS.md`. This is your behavior bible — reference it when writing every component spec.

### Page Topology
Map out every distinct section of the page from top to bottom. Give each a working name. Document:
- Their visual order
- Which are fixed/sticky overlays vs. flow content
- The overall page layout (scroll container, column structure, z-index layers)
- Dependencies between sections (e.g., a floating nav that overlays everything)
- **The interaction model** of each section (static, click-driven, scroll-driven, time-driven)

Save this as `docs/research/PAGE_TOPOLOGY.md` — it becomes your assembly blueprint.

## Phase 2: Foundation Build

This is sequential. Do it yourself (not delegated to an agent) since it touches many files:

1. **Update fonts** in `layout.tsx` to match the target site's actual fonts
2. **Update globals.css** with the target's color tokens, spacing values, keyframe animations, utility classes, and any **global scroll behaviors** (Lenis, smooth scroll CSS, scroll-snap on body)
3. **Create TypeScript interfaces** in `src/types/` for the content structures you've observed
4. **Extract SVG icons** — find all inline `<svg>` elements on the page, deduplicate them, and save as named React components in `src/components/icons.tsx`. Name them by visual function (e.g., `SearchIcon`, `ArrowRightIcon`, `LogoIcon`).
5. **Download global assets** — write and run a Node.js script (`scripts/download-assets.mjs`) that downloads all images, videos, and other binary assets from the page to `public/`. Preserve meaningful directory structure.
6. Verify: `npm run build` passes

### Asset Discovery Script Pattern

Use browser MCP to enumerate all assets on the page:

```javascript
// Run this via browser MCP to discover all assets
JSON.stringify({
  images: [...document.querySelectorAll('img')].map(img => ({
    src: img.src || img.currentSrc,
    alt: img.alt,
    width: img.naturalWidth,
    height: img.naturalHeight,
    // Include parent info to detect layered compositions
    parentClasses: img.parentElement?.className,
    siblings: img.parentElement ? [...img.parentElement.querySelectorAll('img')].length : 0,
    position: getComputedStyle(img).position,
    zIndex: getComputedStyle(img).zIndex
  })),
  videos: [...document.querySelectorAll('video')].map(v => ({
    src: v.src || v.querySelector('source')?.src,
    poster: v.poster,
    autoplay: v.autoplay,
    loop: v.loop,
    muted: v.muted
  })),
  backgroundImages: [...document.querySelectorAll('*')].filter(el => {
    const bg = getComputedStyle(el).backgroundImage;
    return bg && bg !== 'none';
  }).map(el => ({
    url: getComputedStyle(el).backgroundImage,
    element: el.tagName + '.' + el.className?.split(' ')[0]
  })),
  svgCount: document.querySelectorAll('svg').length,
  fonts: [...new Set([...document.querySelectorAll('*')].slice(0, 200).map(el => getComputedStyle(el).fontFamily))],
  favicons: [...document.querySelectorAll('link[rel*="icon"]')].map(l => ({ href: l.href, sizes: l.sizes?.toString() }))
});
```

Then write a download script that fetches everything to `public/`. Use batched parallel downloads (4 at a time) with proper error handling.

## Phase 2.5: Hero / Eyecatch Layer Extraction (mandatory for any landing page)

The above-the-fold eyecatch — typically a layered character/illustration composition — is the highest-cost section to get wrong. Tiny errors in container size or layer percentages produce immediately-noticeable failures: "the character looks too small", "the eyes are in the wrong place", "the hair doesn't move". Past clones have shipped with the parent container shrunk to 56% of the original (e.g., `700×900` instead of `1241×1506`) because the agent treated it as a generic Tailwind `relative w-full h-full` wrapper. **Do not allow this.** This phase exists specifically to prevent that failure mode.

### Step 1: Identify the hero composition

Open the original site at desktop width (1440px) and inspect the section above the fold. List **every** absolutely-positioned `<img>` and decoration layer inside that section — typical roster: background gradients, character body, hair-left, hair-right, eye, mouth, accessories, floating objects, foreground decorations. Use this snippet from the browser MCP:

```js
const heroSection = document.querySelector('header + *, .hero, .kv, [class*="motion"], [class*="hero"]');
const layers = heroSection.querySelectorAll('img, [class*="layer"]');
[...layers].map(el => {
  const r = el.getBoundingClientRect();
  const cs = getComputedStyle(el);
  return {
    src: el.src?.split('/').pop(),
    parentClass: el.parentElement?.className?.slice(0, 80),
    bbox: { x: Math.round(r.left), y: Math.round(r.top), w: Math.round(r.width), h: Math.round(r.height) },
    transform: cs.transform,
    animationName: cs.animationName,
  };
});
```

Also capture the parent container's bounding box and the section's own bounding box. These are the reference frame for everything inside.

### Step 2: Record exact values into the spec file

The hero spec file (`docs/research/components/hero.spec.md`) must list, for **each** layer:

- `naturalWidth × naturalHeight` of the source image (from `img.naturalWidth`)
- Bounding rect `(x, y, width, height)` measured from the page
- Position **as a percentage of the parent container**, computed as:
  - `left_pct = (layer.x - parent.x) / parent.width * 100`
  - `top_pct = (layer.y - parent.y) / parent.height * 100`
  - `width_pct = layer.width / parent.width * 100`
- The full `transform: matrix(a, b, c, d, e, f)` value at the moment of capture — this captures any idle skew/rotation that gives the character its "alive" feel
- Any `@keyframes` referenced in `animation-name` AND the keyframe declarations themselves, so cycles like `blink`, `sway`, `float` can be reproduced

### Step 3: Builder constraints (forbidden shortcuts)

When the builder agent receives the hero spec, hard-code these rules in its prompt:

- **Never** use `relative w-full h-full` (or any pure-Tailwind generic) as the character parent container. Use the original's exact pixel dimensions: `w-[1241px] max-w-[110vw] h-[1506px]` (substitute the measured numbers). Container size is the load-bearing parameter — getting it wrong shrinks every child proportionally.
- **Never** simplify a non-trivial transform-matrix into `transform: none` or near-identity. If the original layer has `matrix(1.006, -0.077, 0.077, 1.001, ...)` (a meaningful skew), preserve those exact values, even if they look "almost zero".
- **Never** collapse multiple character layers (body / hair-left / hair-right / eye / mouth / etc.) into a single image. The layered structure is what enables the per-layer idle animation.
- **Never** center a layer with `left-1/2 -translate-x-1/2` if the original is offset. Many compositions place the character slightly right of center on purpose; record `left_pct` from measurement and use that.

### Step 4: Post-build verification (skill exit criterion)

After the builder produces the hero component and `npm run build` passes, re-measure the clone's hero with the same script as Step 1. Diff each layer:

- **Container size:** must match original within ±2%
- **Layer (x, y):** must match `left_pct` / `top_pct` within ±1 percentage point
- **Layer (w, h):** must match within ±2% of original size
- **Transform matrix:** values within ±10% of original (small skews matter)

If any layer fails the diff, the hero is wrong — fix the spec, regenerate, re-verify. Do **not** declare the hero "done" by visual inspection alone; the percentages catch shifts the eye misses.

## Phase 2.6: Full Animation & Behavior Inventory (mandatory)

Visual inspection misses what isn't currently animating, what only fires once, what fires on hover, and what fires on scroll. Past clones have shipped with the static state matched but the page feeling **dead** because every loop, intro and reveal animation was lost. Many of the failures are subtle on a screenshot but obvious in real use: the character doesn't blink, the KIRAHAPI background text doesn't breathe, the page doesn't have an intro sequence, sponsor tiles don't dim on hover, sections don't fade in on scroll.

**Do not infer animations.** Enumerate them.

### Step 1: Dump every `@keyframes` rule from the live CSS

In browser MCP run a script that walks `document.styleSheets`, finds every `CSSKeyframesRule`, and records each rule's name plus every keyframe selector and its `cssText`. Filter out third-party defaults (`fa-*` for Font Awesome, etc.) and keep everything else. Cross-reference against the set of `animation-name` values used by live elements (via `getComputedStyle().animationName`) to find which keyframes are actually wired up. Save the inventory to `docs/research/animations.md`.

```js
// Run in browser MCP:
const usedNames = new Set();
document.querySelectorAll('*').forEach(el => {
  const n = getComputedStyle(el).animationName;
  if (n && n !== 'none') n.split(',').forEach(x => usedNames.add(x.trim()));
});
const inventory = [];
for (const sheet of document.styleSheets) {
  try {
    for (const rule of sheet.cssRules) {
      if (rule instanceof CSSKeyframesRule && usedNames.has(rule.name)) {
        inventory.push({
          name: rule.name,
          frames: [...rule.cssRules].map(k => ({ key: k.keyText, css: k.style.cssText })),
        });
      }
    }
  } catch {}
}
return inventory;
```

For every animation found, also walk back to the elements using it and record:
- `animationDuration`, `animationDelay`, `animationTimingFunction`
- `animationIterationCount` — **critical**: `1` (or "1") indicates a one-time intro/entrance animation that must keep its `fillMode: both` so the element doesn't snap back. `infinite` is a loop.
- `animationFillMode`

### Step 2: Classify animations into three buckets

1. **Idle loops** (`iterationCount: infinite`) — character breathing, hair sway, blink, mouth talk, background pulse, line wobble, decoration scale, lightning flash, etc. Recreate keyframes verbatim. Match duration and easing exactly. Do not approximate `rotate(-5deg)` as `rotate(-1deg)`; the value is the value.
2. **One-time intro animations** (`iterationCount: 1` with delays staggered between elements) — `slideIn`, `scaleIn`, `fadeIn` chained at 0.35s / 0.5s / 1s etc. on hero layers. These produce the "loading → intro → stable" sequence the user sees on first paint. They must fire exactly once with `fillMode: both` so the final state holds.
3. **Scroll-triggered enters** — elements that start at `opacity: 0` (or `transform: translateY(40%)`) and animate in when an `inview` (or similar) class is added by IntersectionObserver. Detect this pattern: scroll the page programmatically and watch for elements whose computed style changes class membership (e.g., from `scroll-element` to `scroll-element inview`). Record the trigger threshold and enter animation.

### Step 3: Extract every `:hover` and other pseudo-state CSS

Find every interactive element (`a`, `button`, `[role=button]`, `[class*=card]`) and use Chrome DevTools' "force pseudo-state" via the protocol (or, if not available, scroll/visit each and inspect via `:hover` rule extraction from `document.styleSheets` filtering by `selectorText.includes(':hover')`). Record:
- The hover transform / opacity / color change
- The transition `duration` and `timing-function`
- Any cursor/scale change

Past clones have shipped with `hover:-translate-y-1 hover:shadow-xl` (a Tailwind generic) when the original was `transition-all duration-500 ease-[cubic-bezier(0.4,0,0.2,1)] hover:opacity-50`. The latter is what the brand designer chose; the former is the cloning agent's guess. Use the value, not the guess.

### Step 4: Inventory every asset, including inline base64 and CSS background-image URLs

The agent's natural reflex is to grab `<img src="...">` files from `/_nuxt/`, `/static/`, etc. That misses two big classes of assets:

- **Inline base64 in `<img src="data:...">`** — many sponsor logos, decorative icons, and small images are embedded directly in the page HTML rather than served as files. Walk every `<img>` and check if `src.startsWith('data:')`; if yes, decode the base64 with the JS snippet below and save as a `.webp` / `.png` / `.jpg` file in `public/images/` with a meaningful name.
- **`background-image: url(...)` on any element** — section backgrounds, decorative panels, even some buttons use CSS `background-image` instead of `<img>`. `getComputedStyle(el).backgroundImage` exposes the URL. If the URL is a `data:` payload, decode and save. If it's a remote URL, download.

```js
// Inventory all background-image and inline data URLs on the page:
const bgs = new Set(), inlineSrcs = [];
document.querySelectorAll('*').forEach(el => {
  const bg = getComputedStyle(el).backgroundImage;
  if (bg && bg !== 'none') bgs.add(bg);
});
document.querySelectorAll('img').forEach(img => {
  if (img.src.startsWith('data:')) inlineSrcs.push({ alt: img.alt, w: img.naturalWidth, h: img.naturalHeight, src: img.src });
});
return { backgroundUrls: [...bgs], inlineCount: inlineSrcs.length, inlineSrcs };
```

Save every asset as a real file in `public/images/`. **Do not** keep `data:` URLs as inline strings in the React components — bundle size aside, the next time someone modifies the component they will lose the asset. File-based is the only correct form.

### Step 4.5: Inventory every `<iframe>`, `<video>`, and `<svg>` (inline)

These three element types are how the brand often delivers its media and identity:

- **`<iframe>`** for YouTube / Vimeo / SoundCloud / Google Maps / Spotify / form embeds. Record `src`, `title`, `allow`, `allowfullscreen`. Recreate verbatim — never substitute a play-button-on-thumbnail placeholder. The video player IS the content for that section.
- **`<video>`** with `src` or `<source>` children. Download the .mp4/.webm. Preserve `poster`, `loop`, `muted`, `playsinline`, `autoplay` attributes.
- **Inline `<svg>`** (handwritten signatures, decorative shapes, logo letterforms). Extract `outerHTML` and save as `.svg` files. Capture the rendered fill/stroke color via `getComputedStyle()` — the source `<svg>` may have `fill="currentColor"` which resolves to the page's text color via inheritance; the saved standalone SVG must hard-code the rendered hex so it doesn't depend on parent context.

```js
// Run in browser MCP
const iframes = [...document.querySelectorAll('iframe')].map(f => ({ src: f.src, title: f.title, allow: f.allow, allowfullscreen: f.allowFullscreen }));
const videos = [...document.querySelectorAll('video')].map(v => ({ src: v.src, sources: [...v.querySelectorAll('source')].map(s => s.src), poster: v.poster, loop: v.loop, muted: v.muted, autoplay: v.autoplay }));
const inlineSvgs = [...document.querySelectorAll('svg')].filter(s => s.getBoundingClientRect().width > 30).map(s => {
  const path = s.querySelector('path');
  return { viewBox: s.getAttribute('viewBox'), w: s.getBoundingClientRect().width, h: s.getBoundingClientRect().height, fill: path ? getComputedStyle(path).fill : null, html: s.outerHTML.length };
});
return { iframes, videos, inlineSvgs };
```

### Step 5: Record the complete inventory in `docs/research/animations.md`

Format the file like:
```
# Animation & Behavior Inventory

## Loop animations (idle, infinite)
- `eyeOpen-bddfbcb6` 1.8s ease-out 1s infinite
  - 0%, 40%: scaleY(1); 0%, 50%: opacity 1
  - 57%: scaleY(0.4)
  - 52%, 58%: opacity 0
  - 60%, 100%: opacity 1
  - applied to: img.eye-open

## Intro animations (iter: 1, fillMode: both)
- `slideIn-506ee80e` 1.2s cubic-bezier(0,0,0,1) 0.35s 1 both
  - 0%: translateY(40%); 100%: translateY(0)
  - applied to: bg-text, conic, lines, building, decorations, miku-container

## Scroll-triggered enters
- `.scroll-element` starts at opacity:0, gains `.inview` class via IntersectionObserver (rootMargin -100px), animates in over 0.6s

## Hover behaviors
- Sponsor tiles: `hover:opacity-50` with `transition-all 0.5s cubic-bezier(0.4,0,0.2,1)`
- Banner images: `hover:opacity-70` with same transition

## Asset registry (inline data URLs + bg-images decoded)
- `corp_banner_nico.png` (224×93) — extracted from y=12784 x=308 inline base64
- `bg_skyblue.png` (downloaded from /_nuxt/bg_skyblue.B122LJLS.png) — Schedule section CSS background-image
- `eye-close.webp` (130×18) — extracted from y=204 x=506 inline base64
```

This file is your contract. Builders receive its relevant section inline. Without it, you will miss 60-80% of the animations and the page will feel dead.

## Phase 3: Component Specification & Dispatch

This is the core loop. For each section in your page topology (top to bottom), you do THREE things: **extract**, **write the spec file**, then **dispatch builders**.

### Step 1: Extract

For each section, use browser MCP to extract everything:

1. **Screenshot** the section in isolation (scroll to it, screenshot the viewport). Save to `docs/design-references/`.

2. **Extract CSS** for every element in the section. Use the extraction script below — don't hand-measure individual properties. Run it once per component container and capture the full output:

```javascript
// Per-component extraction — run via browser MCP
// Replace SELECTOR with the actual CSS selector for the component
(function(selector) {
  const el = document.querySelector(selector);
  if (!el) return JSON.stringify({ error: 'Element not found: ' + selector });
  const props = [
    'fontSize','fontWeight','fontFamily','lineHeight','letterSpacing','color',
    'textTransform','textDecoration','backgroundColor','background',
    'padding','paddingTop','paddingRight','paddingBottom','paddingLeft',
    'margin','marginTop','marginRight','marginBottom','marginLeft',
    'width','height','maxWidth','minWidth','maxHeight','minHeight',
    'display','flexDirection','justifyContent','alignItems','gap',
    'gridTemplateColumns','gridTemplateRows',
    'borderRadius','border','borderTop','borderBottom','borderLeft','borderRight',
    'boxShadow','overflow','overflowX','overflowY',
    'position','top','right','bottom','left','zIndex',
    'opacity','transform','transition','cursor',
    'objectFit','objectPosition','mixBlendMode','filter','backdropFilter',
    'whiteSpace','textOverflow','WebkitLineClamp'
  ];
  function extractStyles(element) {
    const cs = getComputedStyle(element);
    const styles = {};
    props.forEach(p => { const v = cs[p]; if (v && v !== 'none' && v !== 'normal' && v !== 'auto' && v !== '0px' && v !== 'rgba(0, 0, 0, 0)') styles[p] = v; });
    return styles;
  }
  function walk(element, depth) {
    if (depth > 4) return null;
    const children = [...element.children];
    return {
      tag: element.tagName.toLowerCase(),
      classes: element.className?.toString().split(' ').slice(0, 5).join(' '),
      text: element.childNodes.length === 1 && element.childNodes[0].nodeType === 3 ? element.textContent.trim().slice(0, 200) : null,
      styles: extractStyles(element),
      images: element.tagName === 'IMG' ? { src: element.src, alt: element.alt, naturalWidth: element.naturalWidth, naturalHeight: element.naturalHeight } : null,
      childCount: children.length,
      children: children.slice(0, 20).map(c => walk(c, depth + 1)).filter(Boolean)
    };
  }
  return JSON.stringify(walk(el, 0), null, 2);
})('SELECTOR');
```

3. **Extract multi-state styles** — for any element with multiple states (scroll-triggered, hover, active tab), capture BOTH states:

```javascript
// State A: capture styles at current state (e.g., scroll position 0)
// Then trigger the state change (scroll, click, hover via browser MCP)
// State B: re-run the extraction script on the same element
// The diff between A and B IS the behavior specification
```

Record the diff explicitly: "Property X changes from VALUE_A to VALUE_B, triggered by TRIGGER, with transition: TRANSITION_CSS."

4. **Extract real content** — all text, alt attributes, aria labels, placeholder text. Use `element.textContent` for each text node. For tabbed/stateful content, **click each tab and extract content per state**.

5. **Identify assets** this section uses — which downloaded images/videos from `public/`, which icon components from `icons.tsx`. Check for **layered images** (multiple `<img>` or background-images stacked in the same container).

6. **Assess complexity** — how many distinct sub-components does this section contain? A distinct sub-component is an element with its own unique styling, structure, and behavior (e.g., a card, a nav item, a search panel).

### Step 2: Write the Component Spec File

For each section (or sub-component, if you're breaking it up), create a spec file in `docs/research/components/`. This is NOT optional — every builder must have a corresponding spec file.

**File path:** `docs/research/components/<component-name>.spec.md`

**Template:**

```markdown
# <ComponentName> Specification

## Overview
- **Target file:** `src/components/<ComponentName>.tsx`
- **Screenshot:** `docs/design-references/<screenshot-name>.png`
- **Interaction model:** <static | click-driven | scroll-driven | time-driven>

## DOM Structure
<Describe the element hierarchy — what contains what>

## Computed Styles (exact values from getComputedStyle)

### Container
- display: ...
- padding: ...
- maxWidth: ...
- (every relevant property with exact values)

### <Child element 1>
- fontSize: ...
- color: ...
- (every relevant property)

### <Child element N>
...

## States & Behaviors

### <Behavior name, e.g., "Scroll-triggered floating mode">
- **Trigger:** <exact mechanism — scroll position 50px, IntersectionObserver rootMargin "-30% 0px", click on .tab-button, hover>
- **State A (before):** maxWidth: 100vw, boxShadow: none, borderRadius: 0
- **State B (after):** maxWidth: 1200px, boxShadow: 0 4px 20px rgba(0,0,0,0.1), borderRadius: 16px
- **Transition:** transition: all 0.3s ease
- **Implementation approach:** <CSS transition + scroll listener | IntersectionObserver | CSS animation-timeline | etc.>

### Hover states
- **<Element>:** <property>: <before> → <after>, transition: <value>

## Per-State Content (if applicable)

### State: "Featured"
- Title: "..."
- Subtitle: "..."
- Cards: [{ title, description, image, link }, ...]

### State: "Productivity"
- Title: "..."
- Cards: [...]

## Assets
- Background image: `public/images/<file>.webp`
- Overlay image: `public/images/<file>.png`
- Icons used: <ArrowIcon>, <SearchIcon> from icons.tsx

## Text Content (verbatim)
<All text content, copy-pasted from the live site>

## Responsive Behavior
- **Desktop (1440px):** <layout description>
- **Tablet (768px):** <what changes — e.g., "maintains 2-column, gap reduces to 16px">
- **Mobile (390px):** <what changes — e.g., "stacks to single column, images full-width">
- **Breakpoint:** layout switches at ~<N>px
```

Fill every section. If a section doesn't apply (e.g., no states for a static footer), write "N/A" — but think twice before marking States & Behaviors as N/A. Even a footer might have hover states on links.

### Step 3: Dispatch Builders

Based on complexity, dispatch builder agent(s) in worktree(s):

**Simple section** (1-2 sub-components): One builder agent gets the entire section.

**Complex section** (3+ distinct sub-components): Break it up. One agent per sub-component, plus one agent for the section wrapper that imports them. Sub-component builders go first since the wrapper depends on them.

**What every builder agent receives:**
- The full contents of its component spec file (inline in the prompt — don't say "go read the spec file")
- Path to the section screenshot in `docs/design-references/`
- Which shared components to import (`icons.tsx`, `cn()`, shadcn primitives)
- The target file path (e.g., `src/components/HeroSection.tsx`)
- Instruction to verify with `npx tsc --noEmit` before finishing
- For responsive behavior: the specific breakpoint values and what changes

**Don't wait.** As soon as you've dispatched the builder(s) for one section, move to extracting the next section. Builders work in parallel in their worktrees while you continue extraction.

### Step 4: Merge

As builder agents complete their work:
- Merge their worktree branches into main
- You have full context on what each agent built, so resolve any conflicts intelligently
- After each merge, verify the build still passes: `npm run build`
- If a merge introduces type errors, fix them immediately

The extract → spec → dispatch → merge cycle continues until all sections are built.

## Phase 4: Page Assembly

After all sections are built and merged, wire everything together in `src/app/page.tsx`:

- Import all section components
- Implement the page-level layout from your topology doc (scroll containers, column structures, sticky positioning, z-index layering)
- Connect real content to component props
- Implement page-level behaviors: scroll snap, scroll-driven animations, dark-to-light transitions, intersection observers, smooth scroll (Lenis etc.)
- Verify: `npm run build` passes clean

## Phase 5: Visual QA Diff

After assembly, do NOT declare the clone complete. Take side-by-side comparison screenshots:

1. Open the original site and your clone side-by-side (or take screenshots at the same viewport widths)
2. Compare section by section, top to bottom, at desktop (1440px)
3. Compare again at mobile (390px)
4. For each discrepancy found:
   - Check the component spec file — was the value extracted correctly?
   - If the spec was wrong: re-extract from browser MCP, update the spec, fix the component
   - If the spec was right but the builder got it wrong: fix the component to match the spec
5. Test all interactive behaviors: scroll through the page, click every button/tab, hover over interactive elements
6. Verify smooth scroll feels right, header transitions work, tab switching works, animations play

### Step 7: Behavior verification (mandatory; visual QA alone is not enough)

A static side-by-side screenshot at one moment in time hides every animation that's mid-cycle, every intro that has finished, every hover state that's at rest, every fade-in that hasn't been triggered. You must verify behaviors by scripting the browser, not by eyeballing one screenshot.

For each item in `docs/research/animations.md`, run a verification step in browser MCP and compare clone vs. original:

1. **Loop animations** — sample `getComputedStyle(el).opacity` and `.transform` over a 2-second window at 50ms intervals. The values should oscillate matching the original keyframe shape. If the eye stays at opacity 1 forever, blink is broken. If the hair stays at rotate(0) forever, the sway is broken.

2. **One-time intro animations** — reload the page in browser MCP and verify the entrance plays. At t=0.4s, hero bg layers should be in transit (translateY ≠ 0). At t=2.5s, all intro animations should have finished and `animation-fill-mode: both` should hold the final state. Capture screenshots at t=0.5s, t=1.5s, t=2.5s and compare to the same captures on the original.

3. **Scroll-trigger enters** — scroll the page from y=0 to y=12000 in 600px steps with 200ms pauses. After each step, count `document.querySelectorAll('.scroll-element.inview').length`. The count should monotonically grow and finish at the total `scroll-element` count (or close to it — observers may unobserve at threshold misses).

4. **Hover behaviors** — for each interactive class, programmatically dispatch a `mouseenter` event and read the resulting computed style. Compare the delta to the original's hover state. If clone uses `translate-y-1 shadow-xl` but original uses `opacity-50`, the spec is wrong.

5. **Production-mode access via non-localhost URL** (see "Why production-mode QA is mandatory" — already exists in this doc). Without this, hydration may stall and every JS-driven behavior silently fails.

If any of the above fails, **the clone is incomplete**. Update the spec, regenerate the relevant component, re-verify. Do not declare the clone done while behaviors mismatch.

Only after this visual QA pass — including the behavior verification step — is the clone complete.

## Pre-Dispatch Checklist

Before dispatching ANY builder agent, verify you can check every box. If you can't, go back and extract more.

- [ ] Spec file written to `docs/research/components/<name>.spec.md` with ALL sections filled
- [ ] Every CSS value in the spec is from `getComputedStyle()`, not estimated
- [ ] Interaction model is identified and documented (static / click / scroll / time)
- [ ] For stateful components: every state's content and styles are captured
- [ ] For scroll-driven components: trigger threshold, before/after styles, and transition are recorded
- [ ] For hover states: before/after values and transition timing are recorded
- [ ] All images in the section are identified (including overlays and layered compositions)
- [ ] Responsive behavior is documented for at least desktop and mobile
- [ ] Text content is verbatim from the site, not paraphrased
- [ ] The builder prompt is under ~150 lines of spec; if over, the section needs to be split

## What NOT to Do

These are lessons from previous failed clones — each one cost hours of rework:

- **Don't build click-based tabs when the original is scroll-driven (or vice versa).** Determine the interaction model FIRST by scrolling before clicking. This is the #1 most expensive mistake — it requires a complete rewrite, not a CSS fix.
- **Don't extract only the default state.** If there are tabs showing "Featured" on load, click Productivity, Creative, Lifestyle and extract each one's cards/content. If the header changes on scroll, capture styles at position 0 AND position 100+.
- **Don't miss overlay/layered images.** A background watercolor + foreground UI mockup = 2 images. Check every container's DOM tree for multiple `<img>` elements and positioned overlays.
- **Don't build mockup components for content that's actually videos/animations.** Check if a section uses `<video>`, Lottie, or canvas before building elaborate HTML mockups of what the video shows.
- **Don't approximate CSS classes.** "It looks like `text-lg`" is wrong if the computed value is `18px` and `text-lg` is `18px/28px` but the actual line-height is `24px`. Extract exact values.
- **Don't build everything in one monolithic commit.** The whole point of this pipeline is incremental progress with verified builds at each step.
- **Don't reference docs from builder prompts.** Each builder gets the CSS spec inline in its prompt — never "see DESIGN_TOKENS.md for colors." The builder should have zero need to read external docs.
- **Don't skip asset extraction.** Without real images, videos, and fonts, the clone will always look fake regardless of how perfect the CSS is.
- **Don't give a builder agent too much scope.** If you're writing a builder prompt and it's getting long because the section is complex, that's a signal to break it into smaller tasks.
- **Don't bundle unrelated sections into one agent.** A CTA section and a footer are different components with different designs — don't hand them both to one agent and hope for the best.
- **Don't skip responsive extraction.** If you only inspect at desktop width, the clone will break at tablet and mobile. Test at 1440, 768, and 390 during extraction.
- **Don't forget smooth scroll libraries.** Check for Lenis (`.lenis` class), Locomotive Scroll, or similar. Default browser scrolling feels noticeably different and the user will spot it immediately.
- **Don't dispatch builders without a spec file.** The spec file forces exhaustive extraction and creates an auditable artifact. Skipping it means the builder gets whatever you can fit in a prompt from memory.
- **Don't infer animations — enumerate them.** Past clones have shipped with the static state pixel-matched but the page feeling dead because every loop, intro and reveal animation was lost. Use the snippet in Phase 2.6 to dump all `@keyframes` from `document.styleSheets`, classify by `iterationCount`, record each element's `animation-*` properties, and recreate them verbatim. `rotate(-5deg)` is not "approximately the same" as `rotate(-1deg)` — the value is the value.
- **Don't round percentage-based positions to whole numbers.** `w-[12%]` produces a 3px overshoot when the correct value is `w-[11.76%]` (146/1241). Tailwind arbitrary values support 2 decimal places (`w-[11.76%]`, `left-[41.62%]`, `top-[12.42%]`); use them. The eye landing 3px off the face is visible. Layer percentages must be computed from actual measurement, not eyeballed.
- **Don't render `<button>` placeholders for `<iframe>` content.** If the original embeds YouTube / Vimeo / SoundCloud / map / form, clone the iframe — `<iframe src="https://www.youtube.com/embed/..." title="..." allow="..." allowFullScreen />`. A "play button on top of a thumbnail" is not the same as the actual video player.
- **Don't infer label-content pairs semantically.** When the original has labeled panels (e.g., 運営 / デザイン / Web / エール支援者様), the labels and contents are in the DOM in a specific order. Read them off the DOM in pairs; do not guess what should be under each label based on what makes sense. Past clones have shipped with labels and contents shifted by one position because the agent reasoned about meaning instead of reading from the source.
- **Don't extract only `<img src="...">` files; also extract inline base64 and CSS background-images.** Sponsor logos, decorative icons, and small images are often `<img src="data:image/...;base64,...">`. Section backgrounds are often `background-image: url(...)`. Walk every element's `getComputedStyle().backgroundImage` and every `<img>` whose `src.startsWith('data:')`; decode base64, save as files in `public/images/`, reference by file path. See Phase 2.6 step 4.
- **Don't skip the intro/loading sequence.** Look for `animationIterationCount: 1` with staggered `animationDelay` values. These produce the page's first-paint sequence (loading state → things slide/fade in → settle into idle). Clones that skip this feel like a CMS template; clones that include it feel like the original brand experience.
- **Don't simulate `:hover` by guessing.** Extract the exact `:hover` rule from `document.styleSheets` (filter `selectorText.includes(':hover')`), record `transition-duration`, `timing-function`, and the property changes. `hover:opacity-50` and `hover:-translate-y-1 shadow-xl` look superficially similar but feel completely different.
- **Don't miss section-bottom decorative blocks (marquees, dividers, banner rows).** A horizontal scrolling text band, a wave-shaped divider, or a row of alternate-year archive banners can sit between sections. They're often the part that defines the brand's rhythm. Look for `overflow: hidden` containers with very wide inner content (`white-space: nowrap` + animated `translateX`) and recreate them.
- **Don't accept "sections render at the same y-positions" as proof of completeness.** Section heights matching ±5% does not mean content matches — it means padding accidentally produced the same total. Verify content presence section-by-section: count list items, count cards, count links. Original SPONSORS has 9 logos; clone with 8 logos can still hit the same section height through padding.
- **Don't flatten 2-D card layouts into single-column lists.** A `grid-cols-2` polaroid layout with rotated photo-frames and decorative corners (e.g., a music discography section with 7 albums in a 2-col grid, each card tilted ±2deg with a pawprint corner overlay) is fundamentally different from a `grid-cols-1` flex-row list. The data may be the same but the visual rhythm is gone. Inspect the original's grid `template-columns` and per-card `transform: rotate()` — recreate exactly. The polaroid feel is in the white padding + box-shadow + tilt, not in the data.
- **Don't render layered logo containers (cloud bubble + stroke outline + logo image + side decorations) as a single image or generic flex.** When the original places a logo inside a hand-drawn cloud bubble (with `bg.webp` for the cloud fill and `stroke.webp` for the outline overlaid in the same box), the clone must reproduce the layering: absolute-positioned bg + stroke fills, with the logo absolutely positioned inside, plus any flanking ribbons / wing decorations as their own absolute-positioned siblings. A flat `<Image>` tag of just the logo loses the cloud and the stroke. Verify by counting `<img>` children of the logo container — original often has 4-5 images, not 1.
- **Don't drop hand-drawn cursive SVG scripts.** When the original has a stroke-rendered cursive script (e.g., a "hinata yuka" handwritten signature rendered as `<svg viewBox=... mask=...>` with polyline points), it is NOT a font and NOT a webp — it's an inline SVG. Extract its `outerHTML` from the live DOM via browser MCP, save as a standalone `.svg` file in `public/images/`, and replace its `mask`/`fill` references so it renders standalone. Set `fill` to the rendered color (extract via `getComputedStyle(path).fill` — usually NOT `currentColor` despite what the source says, because the page's `currentColor` resolves to a specific brand color via parent `color: ...`). White or transparent is almost always wrong.
- **Don't substitute a Tailwind glyph for a hand-drawn section header.** When the original shows "プロフィール" inside a cat-ear cloud-shape header banner (white rounded shape with two pointed ears poking up + flanking sunflower + leaf decorations), it's a multi-layer composition. Generic SectionHeader with a plain SVG glyph is not a match. Extract every layer (header silhouette, ears, flowers, leaves) as separate assets and reproduce the layout.
- **Don't drop section divider/transition decorations.** Between sections, the original often has hand-drawn dividers: a wave-shaped band, a row of leafs (`leafs.webp`), a curved top to the next section's background, etc. These are part of the brand identity. Inspect every section's top and bottom 100px for absolute-positioned decorative `<img>` tags or oversized `background-image` shapes; preserve them.

## Completion

When done, report:
- Total sections built
- Total components created
- Total spec files written (should match components)
- Total assets downloaded (images, videos, SVGs, fonts)
- Build status (`npm run build` result)
- Visual QA results (any remaining discrepancies)
- Any known gaps or limitations
