# Scrollytelling Playbook
## Lessons from the World's Best Data-Driven Visual Stories

*A practical blueprint for upgrading the HRF Bitcoin Development Fund dashboard, distilled from 20+ award-winning interactive journalism pieces.*

---

## Table of Contents

1. [The Reference Library: Top 20 Pieces](#the-reference-library)
2. [Narrative Structure](#1-narrative-structure)
3. [Visual Design](#2-visual-design)
4. [Data Presentation](#3-data-presentation)
5. [Scroll Mechanics](#4-scroll-mechanics)
6. [Mobile Experience](#5-mobile-experience)
7. [Emotional Resonance](#6-emotional-resonance)
8. [Technical Patterns](#7-technical-patterns)
9. [Applying This to the BDF Dashboard](#applying-this-to-the-bdf-dashboard)

---

## The Reference Library

### The 20 pieces that define the craft

| # | Publication | Title | Year | Why It Matters |
|---|-------------|-------|------|----------------|
| 1 | **NYT** | *Snow Fall: The Avalanche at Tunnel Creek* | 2012 | The piece that launched scrollytelling. Pulitzer winner. Seamless integration of video, 3D animation, and longform text. Proved multimedia could enhance rather than distract from narrative. |
| 2 | **NYT** | *How the Virus Got Out* | 2020 | Animated dot map showing COVID-19 spread from Wuhan. One single visualization, progressively annotated. Viewed 100M+ times. The gold standard for scroll-driven map storytelling. |
| 3 | **NYT** | *You Draw It: What Got Better or Worse During Obama's Presidency* | 2017 | Reader draws their prediction on a chart before the real data is revealed. Brilliant use of participation to shatter assumptions. Made readers *feel* their bias. |
| 4 | **NYT** | *Reshaping New York* | 2014 | 3D building extrusions on a scrolling map of NYC development. Pioneered the "sticky map with scroll-triggered annotations" pattern now standard in D3/scrollama work. |
| 5 | **NYT** | *342,000 Swings Later* (Derek Jeter) | 2014 | Every swing of Jeter's career visualized as scrolling dots. Small multiples meet scrollytelling. Data becomes poetic through sheer accumulation. |
| 6 | **Washington Post** | *2°C: Beyond the Limit* | 2019 | Pulitzer finalist. Global temperature data mapped to show warming beyond 2°C. Layered maps with scroll-triggered overlays. Made abstract climate data geographically personal. |
| 7 | **Washington Post** | *America's Racial Segregation* (mapped census data) | 2021 | Dot-density maps at block level. Zooms from national to neighborhood. The "zoom as revelation" pattern — each level of detail tells a different story. |
| 8 | **Reuters Graphics** | *The Korean Clusters* | 2020 | COVID contact-tracing visualized as network graphs. Each scroll step adds connections. One of the best examples of progressive complexity — starts simple, builds to overwhelming. |
| 9 | **Reuters Graphics** | *The Rohingya Crisis* | 2017 | Satellite imagery combined with scrolling narrative. Before/after sliders. Made invisible destruction visible. |
| 10 | **Bloomberg** | *What Is Code?* (Paul Ford) | 2015 | 38,000 words with inline interactive animations. Proved that interactive elements don't need to be the whole story — subtle animations within text can teach complex concepts. |
| 11 | **Financial Times** | *The Uber Game* | 2017 | Interactive newsgame. Reader makes choices as an Uber driver; data drives outcomes. Turned a data story into lived experience. Won multiple awards. |
| 12 | **The Guardian** | *NSA Files: Decoded* | 2013 | Edward Snowden revelations as scrolling explainer with embedded video interviews. Alternated between data visualizations and human testimony. Made surveillance tangible. |
| 13 | **The Pudding** | *Film Dialogue by Gender* | 2016 | Analyzed 2,000 screenplays. Scrolling through small multiples of dialogue breakdowns. Made systemic inequality visible through raw data accumulation. Peabody Award winner (as part of The Pudding's body of work). |
| 14 | **The Pudding** | *Colorism in High Fashion* | 2019 | Programmatically analyzed skin tones of Vogue cover models across 19 years. Scrolling through the visual spectrum made the trend undeniable. Data as confrontation. |
| 15 | **South China Morning Post** | *Infographics Lab* (various) | 2014–present | Consistently the best mobile-first scrollytelling in Asia. Their "Abalone" and "Plastic Ocean" pieces use illustrated scrollytelling — hand-drawn art meets data. SND Award winners. |
| 16 | **ProPublica** | *Dollars for Docs* | 2010–2019 | Searchable database of pharma payments to doctors. Not scrollytelling per se, but the gold standard for making institutional data personally relevant — "look up YOUR doctor." |
| 17 | **National Geographic** | *The Waydown* (Crystal Caves) | 2019 | Vertical scroll simulates descent into crystal caves. Scroll position = physical depth. The most literal use of scroll-as-metaphor ever published. |
| 18 | **FiveThirtyEight** | *How FiveThirtyEight's 2020 Presidential Forecast Works* | 2020 | Animated simulations showing probability distributions. Made uncertainty tangible. The "40,000 simulations" needle became iconic. |
| 19 | **Berliner Morgenpost** | *Uninhabitable* | 2022 | Interactive globe showing climate effects region by region. Scroll-driven guided tour with option to explore freely. Best "guided + exploratory" hybrid. |
| 20 | **NBC News** | *After the Flood* | 2019 | Segregation in America mapped and narrated. Webby Award winner. Scroll-driven maps with personal stories overlaid. Combined quantitative maps with qualitative oral histories. |

---

## 1. Narrative Structure

*How the best pieces hook, build tension, and deliver payoff*

### 1.1 Open with a Single, Grounding Image or Number

The best scrollytelling pieces don't start with "Welcome to our interactive visualization." They start with a punch.

- **Snow Fall** opens with wind sound and a slowly loading mountain landscape — you're *there* before you read a word.
- **How the Virus Got Out** starts with a single dot in Wuhan. One person. One city. The simplicity is the hook.
- **2°C: Beyond the Limit** opens with the single number "2°C" — the threshold everyone's heard of but few understand.

**Playbook rule:** Your first screen should contain ONE thing. One number, one image, one sentence. Make the reader stop.

> **For BDF:** Open with one number — total grants funded, or total countries reached. One sentence. Dark background. Big type. Let it breathe.

### 1.2 The "Zoom Out" Pattern

Most great data stories follow a zoom structure: **Personal → Local → Global → Back to Personal.**

- **After the Flood** starts with one family, zooms to neighborhood data, then city-wide segregation maps, then returns to the family.
- **Korean Clusters** starts with Patient #31, then expands to show the full contact network.
- **Film Dialogue** starts with one movie everyone knows, then reveals the pattern across 2,000 films.

**Playbook rule:** Start with a single story or data point the reader can hold in their head. Expand outward. Return to the personal at the end.

> **For BDF:** Start with one grantee's story. Zoom out to the global map. End with another grantee — a different person whose work was made possible by the fund.

### 1.3 Three-Act Structure Still Works

Even in data stories, the dramatic arc applies:

| Act | Purpose | Data Role | Example (Korean Clusters) |
|-----|---------|-----------|---------------------------|
| **Setup** | Establish context, make reader care | One data point, grounding fact | "On Feb 18, Patient #31 attended a church service" |
| **Confrontation** | Reveal complexity, build tension | Progressive data revelation | Network expands: 31 → 46 → 1,160 connected cases |
| **Resolution** | Deliver insight, call to action | The "so what" — the full picture | Full cluster map; "This is why contact tracing matters" |

**Playbook rule:** Every scroll scene should serve one of these three acts. If a scene doesn't advance the narrative, cut it.

### 1.4 Use "Scroll Cliffs" — Moments of Surprise

The best pieces have at least one moment where the data *shocks*:

- **You Draw It** — the moment your drawn line diverges from reality. Your assumption, visualized, was *wrong*.
- **Film Dialogue** — scrolling from individual films to the full dataset and seeing the overwhelming blue (male dialogue).
- **How the Virus Got Out** — the moment dots explode outward from China to every continent in seconds.

**Playbook rule:** Identify your most surprising data point and build the scroll to that reveal. Everything before is setup. The cliff is the moment people screenshot and share.

> **For BDF:** The "scroll cliff" could be the moment the map lights up showing every country with a Bitcoin developer funded by HRF — the global reach, visualized all at once.

---

## 2. Visual Design

*Color, typography, whitespace, and animation choices that separate great from good*

### 2.1 Dark Backgrounds for Data, Light for Text

Almost every top-tier scrollytelling piece uses a dark or deep-colored background for data visualizations and lighter tones for text-heavy sections.

- **How the Virus Got Out**: Deep navy background makes the bright dot animations pop.
- **Snow Fall**: White text sections alternate with full-bleed dark imagery.
- **Korean Clusters**: Dark background with bright node colors (orange, blue) for the network graph.

**Why it works:** Dark backgrounds increase perceived contrast for data marks (dots, lines, highlights), reduce eye strain during immersive sections, and create cinematic gravitas.

**Playbook rule:** Use a dark palette (not pure black — try `#0a0a0a` to `#1a1a2e`) for map/data scenes. Use light backgrounds for text-heavy explanatory sections. The contrast between sections creates rhythm.

> **For BDF:** The world map scenes should be dark. Transition to lighter backgrounds for explanatory text about what the grants accomplished.

### 2.2 Typography as Hierarchy

| Element | Size | Weight | Color | Example |
|---------|------|--------|-------|---------|
| Scene headline | 48–72px | Bold/Black | White or high contrast | "How the virus spread" |
| Supporting stat | 120–200px | Extra bold | Accent color | "2°C" |
| Body text | 18–22px | Regular/Book | ~80% white or dark gray | Narrative paragraphs |
| Annotation | 13–15px | Regular/Italic | Muted tone | Labels on charts |
| Source/credit | 11–13px | Light | 50% opacity | Data source citations |

The best pieces use **no more than 2 typefaces** — typically one serif for body text (NYT uses Georgia/Cheltenham; WaPo uses their custom serif) and one sans-serif for UI/annotations.

**Playbook rule:** Use a maximum of 2 font families. Make your headline stat ludicrously large. Body text at minimum 18px. Annotations should be discoverable but never compete with the narrative.

### 2.3 Whitespace Is Not Empty Space

The most common mistake in data dashboards is cramming too much into each viewport. Compare:

- **Bloomberg's What Is Code**: Generous margins, text blocks never exceed ~680px width, huge breathing room between interactive elements.
- **The Pudding essays**: Content area capped at ~800px, leaving 30%+ of the screen as margin on desktop.

**Playbook rule:** Cap your narrative text column at 600–700px. Let the map/visualization go full-width, but keep text narrow. The contrast between full-bleed visuals and narrow text creates visual rhythm.

### 2.4 Animation: Less Is More, But the Right Moment Is Everything

The pieces that use animation best use it **sparingly and purposefully**:

| Animation Type | When to Use | Example |
|---------------|-------------|---------|
| **Entrance (fade/slide)** | New data entering the viewport | Dots appearing on map |
| **Transition (morph/move)** | Data changing state | Bubbles reorganizing from map to bar chart |
| **Attention (pulse/glow)** | Highlighting a specific point | A single country pulsing when mentioned |
| **Background (parallax/drift)** | Creating depth/atmosphere | Subtle star field or gradient shift |

**Anti-patterns to avoid:**
- Animating everything simultaneously (sensory overload)
- Bouncy/springy easing on data elements (undermines credibility)
- Animations that replay every time you scroll back (use `once: true`)

**Playbook rule:** Each scroll scene gets ONE primary animation. If the map is animating, the text should be static (or gently fading in). Never compete for attention.

> **For BDF:** When a new scene activates, animate the relevant map markers appearing. Use a subtle pulse on the featured country. Don't animate text entry — let it be immediately readable.

---

## 3. Data Presentation

*Chart types, progressive disclosure, and the art of annotation*

### 3.1 Progressive Disclosure: The Core Technique

This is the single most important technique in data scrollytelling. Every top piece uses it:

**"Show one thing at a time. Add complexity with each scroll step."**

- **How the Virus Got Out**: Step 1 — dots in Wuhan. Step 2 — dots spread within China. Step 3 — dots reach airports. Step 4 — global explosion.
- **Korean Clusters**: Step 1 — Patient #31. Step 2 — church attendees. Step 3 — connected cases. Step 4 — full network.
- **2°C: Beyond the Limit**: Step 1 — global average. Step 2 — Arctic overlay. Step 3 — your region. Step 4 — projected future.

The pattern:

```
Scene 1: Base visualization (map, chart, empty canvas)
Scene 2: Add Layer A (first dataset)
Scene 3: Add Layer B (comparison data)
Scene 4: Add Layer C (the "aha" — full picture)
Scene 5: Annotate / explain what you're seeing
Scene 6: Transition to next visualization
```

**Playbook rule:** Never show the full, complex visualization first. Build to it. Each scroll step should add exactly ONE new piece of information.

> **For BDF:** Scene 1: Empty world map. Scene 2: First grants appear (early years). Scene 3: Grants expand to more countries. Scene 4: Full current picture. Scene 5: Annotate — "X grants across Y countries." Scene 6: Transition to category/theme breakdown.

### 3.2 Annotation Is Narrative

In static charts, annotations are labels. In scrollytelling, **annotations ARE the story.**

The Guardian's NSA Files piece and NYT's election graphics both demonstrate this: the visualization itself is just the canvas. The annotations that appear with each scroll step are what readers actually read and remember.

**Annotation hierarchy:**

1. **Contextual annotations** — appear with scroll, explain what you're seeing ("This cluster represents the church service")
2. **Highlight annotations** — draw attention to specific data points ("This grant funded the first Lightning implementation in Africa")
3. **Comparison annotations** — "That's more than X" or "Up 300% since Y"
4. **Source annotations** — small, bottom-corner, always present

**Playbook rule:** Write your annotations as complete thoughts, not labels. "3 grants → Nigeria" is a label. "In 2022, three HRF grants helped Nigerian developers build censorship-resistant tools used by 50,000 people" is a story.

### 3.3 Chart Type Selection for Scrollytelling

Not all chart types work well in scroll-driven contexts:

| Chart Type | Scroll Compatibility | Best For | Example |
|-----------|---------------------|----------|---------|
| **Dot/bubble map** | ★★★★★ | Geographic distribution, progressive reveal | How the Virus Got Out |
| **Annotated line chart** | ★★★★★ | Time series, trend revelation | You Draw It |
| **Network graph** | ★★★★☆ | Relationships, clusters | Korean Clusters |
| **Small multiples** | ★★★★☆ | Comparison across categories | Film Dialogue |
| **Treemap/waffle chart** | ★★★☆☆ | Part-to-whole | Budget breakdowns |
| **Bar chart** | ★★★☆☆ | Ranking (works best as final "reveal") | Grant amounts by category |
| **Sankey/alluvial** | ★★☆☆☆ | Flow (complex; better as standalone) | Funding flows |
| **Scatter plot** | ★★☆☆☆ | Correlation (hard to annotate narratively) | — |

**Playbook rule:** For the BDF dashboard, stick primarily to **dot maps** (geographic story) and **annotated bars/timelines** (quantitative story). Use small multiples for category comparisons.

### 3.4 The "One Chart, Many Stories" Pattern

The most elegant scrollytelling pieces use a SINGLE visualization that transforms through scroll steps, rather than replacing it with new charts.

- **How the Virus Got Out**: One map, many layers.
- **Reshaping New York**: One map, buildings growing and highlighting.
- **Uninhabitable** (Berliner Morgenpost): One globe, rotating and re-coloring.

**Playbook rule:** Your world map should be the persistent canvas. Scroll steps change what's ON the map (highlights, filters, annotations), not the map itself. Minimize the number of completely different visualizations.

---

## 4. Scroll Mechanics

*Trigger timing, transitions, pacing, and the physics of scroll-driven narrative*

### 4.1 Trigger Points and the Viewport

Most scrollytelling libraries (including scrollama, which the BDF dashboard uses) trigger events based on element position relative to the viewport. Key settings:

| Parameter | Recommended | Why |
|-----------|-------------|-----|
| **Offset** | 0.4–0.6 | Triggers when element is 40–60% visible — feels natural, gives reader time to see both text and visual |
| **Step height** | 75–100vh | Each text step should occupy roughly one full viewport height to give breathing room |
| **Progress** | Use for animations | `progress` events (0→1 as step scrolls through) enable smooth, scroll-linked animations |

### 4.2 Scroll Pacing: The Rhythm of Revelation

Analyze the pacing of top pieces:

```
Snow Fall (6 parts):
  [Text block] → [Full-bleed video] → [Text] → [Data graphic] → [Text] → [Photo]
  Rhythm: Slow → Immersive → Slow → Analytical → Slow → Emotional

How the Virus Got Out:
  [Title] → [Map step] → [Map step] → [Map step] → [Map step] → [Context]
  Rhythm: Fast buildup with minimal text, maximum visual progression

Korean Clusters:
  [Context] → [Node] → [Nodes] → [Network] → [Full graph] → [Explanation]
  Rhythm: Each step adds one layer. Never more than 2 sentences per step.
```

**Playbook rule:** Alternate between "dense" scenes (data-heavy) and "breathing" scenes (text or hero images). Never stack more than 3 data-heavy scenes without a pause.

> **For BDF:** Plan scenes in pairs: [Data reveal on map] → [Explanatory text with quote or photo from grantee]. This creates a **heartbeat rhythm** — tension, release, tension, release.

### 4.3 Transitions Between Scenes

How the visual changes between scroll steps matters enormously:

| Transition | Use When | Duration | Easing |
|-----------|----------|----------|--------|
| **Fade** | Switching overlays or annotations | 400–600ms | ease-in-out |
| **Morph/interpolate** | Data changing (e.g., bar heights, map projections) | 600–800ms | ease-out |
| **Fly to** (map zoom) | Focusing on a region | 800–1200ms | ease-in-out |
| **Slide** | Bringing in side panels or quotes | 300–500ms | ease-out |
| **None (cut)** | Scene change (totally different visualization) | Instant | — |

**Anti-pattern:** Transitions longer than 1.2 seconds feel sluggish. Transitions under 200ms feel jarring.

**Playbook rule:** Default to 600ms fade for most transitions. Use `flyTo` for map zooms at 1000ms. Let D3 transitions handle data element changes (enter/exit/update pattern).

### 4.4 Scroll Direction and Sticky Elements

The dominant pattern in 2024–2026 scrollytelling:

```
┌──────────────────────────────────────┐
│                                      │
│   ┌──────────┐  ┌──────────────┐     │
│   │          │  │              │     │
│   │  TEXT    │  │  STICKY      │     │
│   │  STEPS   │  │  VISUAL     │     │
│   │  (scroll)│  │  (fixed)    │     │
│   │          │  │              │     │
│   └──────────┘  └──────────────┘     │
│                                      │
└──────────────────────────────────────┘
```

**Text scrolls on the left (40% width). Visual stays sticky on the right (60% width).** Or text overlays on top of a full-screen sticky visual.

- **Reshaping New York**, **Korean Clusters**, and most Pudding essays use the side-by-side layout.
- **Snow Fall** and **How the Virus Got Out** use full-bleed sticky visuals with text overlay.

**Playbook rule:** For map-centric stories (like BDF), use **full-bleed sticky map** with text blocks floating on top (left-aligned, semi-transparent background). This maximizes the map's emotional impact.

---

## 5. Mobile Experience

*70%+ of readers will see this on a phone. Design for them first.*

### 5.1 Mobile-First Is Not a Suggestion

- **SCMP Infographics Lab** designs mobile-first and scales up. Their pieces consistently work better on phones than competitors.
- **The Pudding** builds responsive from the start — their D3 visualizations resize with `ResizeObserver`.

**Key mobile constraints:**
- Screen width: 320–428px
- Touch scrolling is less precise than mouse/trackpad
- No hover states (must use tap or scroll-triggered tooltips)
- Battery/CPU impact of heavy animations

### 5.2 Mobile Layout Adaptations

| Desktop Pattern | Mobile Adaptation |
|----------------|-------------------|
| Side-by-side (text + visual) | **Stack:** Visual on top (sticky), text below (scrolling) |
| Full-bleed map + floating text | **Same, but:** Text blocks get larger, darker backgrounds for readability |
| Hover tooltips | **Tap targets** or scroll-triggered info panels |
| Horizontal small multiples | **Vertical stack** or swipeable carousel |
| Complex network graph | **Simplified view** with key nodes only |

### 5.3 Touch and Scroll Behavior

- **Increase step height on mobile** (120vh instead of 75vh) — finger scrolling covers more distance per gesture
- **Disable pinch-to-zoom on map sections** — conflicts with page scrolling
- **Use `touch-action: pan-y`** on map containers to prevent accidental map panning
- **Add "Scroll to explore" indicator** with animated chevron — mobile users need explicit cues

**Playbook rule:** Test on an actual phone. If your annotations are unreadable at 375px width or your map can't be understood without hover, redesign.

> **For BDF:** On mobile, the world map should fill the top 50% of the screen (sticky), with text steps scrolling in the bottom 50%. Map labels should be hidden until a country is the focus of the current scroll step.

---

## 6. Emotional Resonance

*How data becomes human stories — the difference between information and impact*

### 6.1 The Human Gateway

Every piece in the reference library that achieved mass readership did one thing: **it connected data to a single human experience before showing the data.**

- **Snow Fall** doesn't start with avalanche statistics. It starts with Elyse Saugstad's experience of being buried.
- **How the Virus Got Out** doesn't open with R₀ values. It starts with "a dot — a single person who felt a cough."
- **The Uber Game** doesn't present gig economy data. It puts you in the driver's seat: "You have $100 in savings. Your shift starts at 4 AM."

**Playbook rule:** Before any data appears, introduce a human. A name. A place. A choice they faced.

> **For BDF:** Before the map lights up, tell the story of one developer. "In Togo, [Name] wanted to build a tool that would let journalists receive tips without surveillance. The problem: no funding existed for this kind of work."

### 6.2 Scale Through Accumulation

The most powerful emotional technique in data visualization is **showing individual data points accumulating into overwhelming quantity:**

- **342,000 Swings** — each dot is a real at-bat. By the end, you feel the weight of a career.
- **Film Dialogue** — each script analyzed individually. The scroll through 2,000 films makes systemic bias *visible* through sheer volume.
- **Iraq's Bloody Toll** (South China Morning Post) — each icon is a death. The scroll to see all of them takes *minutes*.

**For BDF:** Don't just show "159 grants." Show each grant appearing individually on the map — one at a time, with a brief label — then let them accumulate into the full picture. Make the reader *feel* the scale of the effort.

### 6.3 Let Silence Speak

Some of the most powerful moments in scrollytelling are **empty scroll steps** — pauses where nothing changes, creating a beat for the reader to absorb what they just saw.

- **Snow Fall** has moments where you scroll and only see falling snow — a visual breath.
- **How the Virus Got Out** pauses after the global explosion before adding text.

**Playbook rule:** After your most powerful data reveal, add one empty scroll step (a beat of silence). Let the visualization just sit there. Then add your annotation.

### 6.4 End with Agency, Not Despair

The best advocacy-oriented data stories end by showing what can be done:

- **2°C: Beyond the Limit** ends with pathways to mitigation.
- **NSA Files: Decoded** ends with tools for protecting your communications.
- **ProPublica's** investigations always end with "what you can do."

> **For BDF:** End with a forward-looking scene: "Here's what's next" — projects in the pipeline, developers applying, the growing movement. End with a donate button or a call to support the fund. Don't end on the map — end on the mission.

---

## 7. Technical Patterns

*Performance, accessibility, and engineering decisions from the best teams*

### 7.1 Architecture: Scrollama + D3.js Best Practices

Since the BDF dashboard uses scrollama and D3, here are patterns from the top newsrooms:

```javascript
// The canonical scrollytelling setup (Reuters/Pudding pattern)

// 1. Sticky container for visualization
const container = d3.select('#scroll-container');
const visual = d3.select('#sticky-visual');  // position: sticky

// 2. Scrollama instance
const scroller = scrollama();
scroller
  .setup({
    step: '.scroll-step',
    offset: 0.5,        // trigger at 50% viewport
    progress: true,      // enable progress events for smooth animation
    debug: false,
  })
  .onStepEnter(({ index, direction }) => {
    // Activate scene
    updateVisualization(index);
    highlightCurrentStep(index);
  })
  .onStepProgress(({ index, progress }) => {
    // Use for scroll-linked animations (parallax, opacity)
    animateProgress(index, progress);
  })
  .onStepExit(({ index, direction }) => {
    // Clean up if needed
  });

// 3. Responsive resize
window.addEventListener('resize', scroller.resize);
```

### 7.2 Performance Patterns

| Technique | What It Does | Priority |
|-----------|-------------|----------|
| **Canvas for 1000+ elements** | D3+SVG struggles above ~1000 marks. Use Canvas for dot maps with many points. | Critical for BDF if showing all grants simultaneously |
| **IntersectionObserver for lazy loading** | Don't load heavy assets until they're near the viewport. scrollama uses this internally. | High |
| **requestAnimationFrame for animations** | Never animate in scroll handlers directly. Use rAF. | High |
| **Debounce resize events** | Recalculating layouts on every pixel of resize is expensive. Debounce to 150ms. | Medium |
| **Preload adjacent scenes** | Load the next scene's assets when the current scene is 50% scrolled. | Medium |
| **Use `will-change: transform`** | On sticky elements to promote to GPU layer. | Medium |
| **Minimize reflows** | Batch DOM reads and writes. Avoid layout thrashing during scroll. | High |

**Performance budget from top newsrooms:**
- First paint: < 2 seconds
- Time to interactive: < 4 seconds
- Total page weight: < 5MB (including video, map data)
- JavaScript bundle: < 300KB gzipped
- Frame rate during scroll: 60fps (never drop below 30fps)

### 7.3 Map-Specific Optimizations

For the D3 world map in BDF:

```javascript
// Simplify topology for performance
// Use topojson.simplify() with a presimplification
// world-110m.json (~120KB) is fine for desktop
// Consider world-50m.json (~25KB) for mobile

// Projection choice matters:
// - Natural Earth (d3.geoNaturalEarth1) — best for "all countries matter equally"
// - Orthographic (d3.geoOrthographic) — best for "spinning globe" dramatic reveals
// - Robinson (d3.geoRobinson) — balanced compromise

// For BDF: Natural Earth is ideal — it doesn't distort Africa/South America
// where many grants are concentrated.

// Transition between projections for dramatic effect:
// Scene 1: Orthographic (globe) for opening — "cinematic"
// Scene 2-N: Natural Earth (flat) for data analysis — "informational"
```

### 7.4 Accessibility

Top newsrooms (especially NYT, WaPo, ProPublica) follow these accessibility patterns:

| Requirement | Implementation |
|------------|----------------|
| **Screen reader support** | Every scroll step has `aria-label` describing the data shown. Use `role="img"` on SVG with `aria-label`. |
| **Keyboard navigation** | Tab through scroll steps, Enter to activate. Don't rely solely on scroll. |
| **Reduced motion** | Respect `prefers-reduced-motion: reduce`. Replace animations with instant transitions. |
| **Color contrast** | All text meets WCAG AA (4.5:1 ratio). Data marks meet 3:1 against background. |
| **Alt text for visualizations** | Each scene should have a text equivalent. "Map showing 159 grants across 34 countries, with highest concentration in Sub-Saharan Africa and Southeast Asia." |
| **Focus management** | When a new scene activates, move focus if the reader is using keyboard nav. |

```css
@media (prefers-reduced-motion: reduce) {
  .scroll-transition {
    transition: none !important;
    animation: none !important;
  }
  .map-marker {
    animation: none !important;
  }
}
```

### 7.5 Loading and Perceived Performance

```javascript
// Skeleton loading pattern (NYT standard)
// Show the map outline immediately, then populate with data

// Phase 1: Instant (< 500ms)
// - Page structure, typography, hero text
// - Map paths (preloaded TopoJSON is small)

// Phase 2: Fast (< 2s) 
// - Grant data (small JSON)
// - Markers placed on map

// Phase 3: Deferred
// - Photos/images for later scenes
// - Any video content

// Use a loading indicator only if Phase 1 takes > 1 second
// Otherwise, the progressive loading IS the experience
```

---

## Applying This to the BDF Dashboard

### Scene-by-Scene Blueprint

Based on the patterns above, here's a recommended scene structure:

```
┌─────────────────────────────────────────────────────┐
│ SCENE 0: HERO                                        │
│ Dark background. One number: "159 grants."           │
│ One sentence: "Funding the future of freedom tech."  │
│ Animated subtle gradient or particle effect.         │
│ ↓ Scroll indicator                                   │
├─────────────────────────────────────────────────────┤
│ SCENE 1: THE HUMAN GATEWAY                           │
│ Brief story of one grantee (photo + 2 sentences).   │
│ "This is what a single grant can do."               │
│ Transition: fade to dark → map appears              │
├─────────────────────────────────────────────────────┤
│ SCENE 2: THE MAP — FIRST GRANTS                      │
│ Sticky full-bleed world map (dark).                  │
│ Year 1 grants appear as pulsing dots.               │
│ Text overlay: "It started with X grants in Y."      │
├─────────────────────────────────────────────────────┤
│ SCENE 3: THE MAP — EXPANSION                         │
│ Same map. More dots appear (year by year or batch).  │
│ Text: "By 2023, the fund had reached Z countries."  │
│ Annotations highlight key regions.                   │
├─────────────────────────────────────────────────────┤
│ SCENE 4: THE MAP — FULL PICTURE (Scroll Cliff)       │
│ All grants visible. The map is alive with dots.      │
│ [BEAT — empty scroll step. Let it sink in.]         │
│ Then: "159 grants. 34 countries. $X million."       │
├─────────────────────────────────────────────────────┤
│ SCENE 5: CATEGORIES / THEMES                         │
│ Transition from map to category breakdown.           │
│ Small multiples or animated bars: grants by type.    │
│ "Privacy tools. Lightning. Ecash. Education."       │
├─────────────────────────────────────────────────────┤
│ SCENE 6: IMPACT STORIES                              │
│ 2-3 featured grants with photos + quotes.            │
│ Alternating left/right layout with map highlights.  │
├─────────────────────────────────────────────────────┤
│ SCENE 7: THE FUTURE (Resolution)                     │
│ Map with "pipeline" grants (different color).        │
│ "Here's what's next."                               │
│ CTA: Support the fund.                              │
└─────────────────────────────────────────────────────┘
```

### Quick Wins (Things You Can Do This Week)

1. **Add a beat after the full map reveal** — one empty scroll step with no new text
2. **Increase text size to 20px minimum** for narrative text
3. **Add scroll-triggered annotations** to the map (country labels appear as they're mentioned)
4. **Implement `prefers-reduced-motion`** media query
5. **Add `aria-labels`** to each scroll step's visualization state
6. **Cap text column width** at 650px even on wide screens
7. **Test on an actual phone** and adjust step heights for touch scrolling
8. **Replace simultaneous dot appearance** with staggered, year-by-year entrance animation
9. **Add a scroll progress indicator** (thin bar at top of page showing % through the story)
10. **Open with one powerful number**, not a navigation menu or subtitle

### Color Palette Recommendations

Based on the reference pieces (dark backgrounds, high-contrast data marks):

```
Background:     #0f0f1a (near-black with slight blue)
Text (primary):  #e8e8e8 (off-white)
Text (muted):    #8a8a9a
Accent (grants): #f7931a (Bitcoin orange — on brand)
Accent (hover):  #fdb347 (lighter orange)
Highlight:       #00d4aa (teal — for callouts)
Negative space:  #1a1a2e (slightly lighter than BG for cards)
```

---

## Summary: The 10 Commandments of Scrollytelling

1. **Open with one thing.** One number. One person. One image. Never a paragraph.
2. **Build progressively.** Show data one layer at a time. Never dump the full visualization first.
3. **Create a scroll cliff.** Identify your most surprising data point and make the reader scroll TO the revelation.
4. **Use the sticky pattern.** Visual stays fixed; text scrolls through it. The visual is the constant; narrative is the variable.
5. **Alternate rhythm.** Data scene → breathing scene → data scene. Never stack complexity without pause.
6. **Annotate as narrative.** Don't label. Tell. "3 grants → Nigeria" is waste. "In Lagos, three grants built tools protecting 50,000 users" is story.
7. **Design for mobile first.** If it doesn't work at 375px, it doesn't work.
8. **Respect motion preferences.** `prefers-reduced-motion` isn't optional — it's a human rights consideration for an HRF site.
9. **End with agency.** Don't end on "here's what happened." End on "here's what's next" and "here's how you help."
10. **Test with someone who doesn't care about the topic.** If they keep scrolling, you've won.

---

*Compiled April 2026. Reference pieces span 2012–2026. Techniques are current as of scrollama v3.x and D3 v7.x.*
