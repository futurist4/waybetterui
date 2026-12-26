# UI Markup Restrictions and Content Authenticity

The user interface must remain focused strictly on real content, real actions, and honest product evidence. Every rule in this specification eliminates stereotypical AI-generated filler markup, visual noise, and fragile DOM patterns.

## Allowed vs. Forbidden UI Elements

### Allowed by Default

- Semantic headings with clear hierarchy
- Direct, active-voice body copy
- Functional native controls (`<button>`, `<a>`, `<label>`, `<table>`)
- Real navigation aligned to the product surface
- Local media assets with intrinsic dimensions
- Consistent monochrome inline `<svg>` icons
- Clear forms with explicit labels and inline validation
- Honest user-facing summaries and real operational data
- Content supplied directly by the project requirements

### Forbidden by Default

- Pulse dots (including `<span class="pulse-dot"></span>` or decorative live indicators)
- Badges (including pill badges and rounded status capsules)
- Chips (category capsules or interactive filter chips unless explicitly required)
- Tags (metadata tags or decorative label containers)
- Eyebrows / Kickers (uppercase or mono sub-headers placed above section titles)
- Decorative status capsules
- Fake telemetry labels, operational labels, or simulated infrastructure status text
- AI / internal telemetry strips and developer debug bars surfaced in end-user views without an explicit diagnostics requirement
- Sequential numbering (`01 / 02 / 03`) on sections or cards whose order carries no operational meaning
- Arbitrary accent-italicized or differently colored single words inside display headings
- Routine trailing arrow characters (`->` or `→`) appended to every button or text link
- One-sided accent stripe borders along the edge of rounded cards or containers (`border-left` / inset edge bars used as decoration)
- Double-slash markers (`//`) anywhere in UI copy, headings, labels, decorative prefixes, or code blocks
- Decorative dash-separated text (` - `) inside headings, labels, buttons, or UI copy
- Uppercase monospace micro-labels with wide letter spacing
- Text overlays and fake captions over images, videos, or canvases unless explicitly required by product specs

## Prohibition of AI Decorative Micro-Containers

Strictly prohibit injecting **Badge**, **Chip**, **Tag**, and **Eyebrow** (Kicker) elements into sections, headings, or cards when no explicit functional requirement demands them.

Prohibited markup and CSS patterns include, but are not limited to:

- `<span class="pulse-dot"></span>`
- `<span class="badge">...</span>`
- `<div class="pill">...</div>`
- `<span class="chip">...</span>`
- `<div class="tag">...</div>`
- `<span class="eyebrow">...</span>`
- `<p class="kicker">...</p>`
- Pill-shaped decorative containers (`border-radius: 9999px` or `border-radius: 20px` wrapping static labels)
- Uppercase monospace micro-tags (`font-family: monospace`, `text-transform: uppercase`, `letter-spacing: 0.1em`)

Do not insert artificial contextual subheadings or category kickers above section titles (such as `Live Engine Telemetry`, `Continuous Execution Feed`, `Automated Inbound Monitor`, `Real-Time Data Layer`, or `System Performance`). Sections must open directly with their real title or content.

## Layout and Component Anti-Slop Restraint

Avoid generic, template-driven UI scaffolding that reads like unedited machine output:

- **No default icon-heading-text card rows:** Do not force every section into identical 3-column rounded cards or symmetrical bento grids when vertical flow, a clean list, split layout, or simple whitespace communicates the content better. Never nest cards inside cards.
- **No decorative fake chrome or placeholder charts:** Do not add fake browser/terminal frames, meaningless decorative sparklines, progress rings, or hero metric trios (`big number + small label`) standing in for real product evidence.
- **Declare elevation once per surface:** Separate surfaces using either subtle contrast, a `1px` border, or a soft shadow with real offset; never stack heavy borders under blurry drop shadows, hard neobrutalist offset shadows (outside an explicit brief), or unrequested frosted-glass `backdrop-filter` blur layers.
- **Avoid default AI palettes and textures:** Never fall back to unrequested cream-and-terracotta defaults, near-black backgrounds paired with single acid-neon accents, multi-color gradient heading text, blurry radial aura blobs, or decorative `repeating-linear-gradient` stripes and two-axis grid backgrounds without a technical canvas behind them.
- **Reserve monospace for technical values:** Use monospace fonts strictly for code snippets, CLI commands, file paths, versions, checksums, and aligned numeric data; never use monospace as a visual costume for marketing headlines or section labels.

## Prohibition of AI / Internal Telemetry Strips and Robotic Copy

End-user interfaces must communicate product-level value and actionable context, never internal engineering diagnostics or AI-generated technical clutter.

- **No internal telemetry or debug strips:** Never insert status bars, sub-headers, or pipe-delimited metric strips that expose internal engine names, execution timings, latency readouts, backend modes, or diagnostic counters unless the user explicitly asked for a developer diagnostics or profiling view. Surfacing internal mechanics adds visual noise, clips on smaller viewports, and makes finished software read like an unpolished prototype.
- **Decision-oriented summaries only:** Limit summary bars to concise, user-relevant context that directly informs the user's next action (such as selection count, affected size, or the clear outcome of a completed action).
- **Natural, human UI copy:** Write plain, active-voice language (`Save changes`, not `Changes will be saved`). Omit clauses or counters that do not apply to the current state rather than printing rigid template strings with irrelevant zero values, awkward singular/plural mismatches (`1 items`), or artificial infrastructure jargon.
- **Honest claims and evidence:** Never invent vanity metrics (`10,000+ customers`, `99.9% uptime`), fabricated testimonials, stock avatar stacks, or unpartnered logo walls. Omit empty proof blocks or mark missing assets clearly until supplied.
- **Reliable state signaling over fragile glyphs:** Never rely on decorative or system-dependent Unicode symbols that can fall back to missing-glyph boxes across fonts. Express active, toggled, and selected states through intentional surface color, border contrast, underline indicators, or verified vector icons.

## Typography, Numeric Precision, and Content Resilience

Every text surface must handle real-world content, long strings, and translations without breaking:

- **Tabular numbers for dynamic data:** Set `font-variant-numeric: tabular-nums` on counters, tables, sizes, timestamps, and prices so numerals align vertically and never jitter when values update.
- **Typographic hygiene:** Use the single ellipsis glyph (`…`) rather than three periods (`...`) in loading or truncated labels (`Loading…`), pair proper typographic quotes, and bind short units or keyboard shortcuts with non-breaking spaces.
- **Line measure and heading balance:** Keep prose line length within `65ch` to `75ch`, apply `text-wrap: balance` or `text-pretty` to headings to avoid lonely orphan words, and constrain flex/grid children (`min-width: 0`) so long text truncates or wraps cleanly instead of overflowing.
- **Anticipate real data and localization:** Design layouts for empty states, single items, very long unbroken strings (paths, URLs, emails), and `30%–40%` longer translated copy without shrinking font sizes below readable minimums.

## Strict DOM Minimalist Architecture, Media, and Interaction Polish

- **Clean media containers:** Present raw `<img>`, `<video>`, and `<canvas>` assets directly without injected title overlays, gradient scrims, or placeholder captions.
- **Zero layout shift and proper proportions:** Declare explicit `width`/`height` or `aspect-ratio` on media, keep avatars and icons non-squishable (`flex-shrink: 0`), and use genuine transparent assets or alpha mattes instead of crude geometric clip masks over photos.
- **Compositor-friendly motion:** Animate `transform` and `opacity` explicitly (never `transition: all`), scale active button presses subtly where appropriate, anchor popovers via `transform-origin`, keep keyboard/input responsiveness immediate (never blocking paste), gate hover effects with `@media (hover: hover)` on touch devices, and honor `prefers-reduced-motion`.
