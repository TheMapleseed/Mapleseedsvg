# Mapleseed SVG Watermarks

Optional, free-to-use Mapleseed watermark artwork. If you want to show that you
are part of, built with, or friendly to Mapleseed, these files are for you. If you
don't want to, that is completely fine too. Using the watermark is always your
choice.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

---

## Table of Contents

1. [What's in the box](#whats-in-the-box)
2. [Which file should I use?](#which-file-should-i-use)
3. [Quick start](#quick-start)
4. [Usage examples](#usage-examples)
5. [Customising the watermark](#customising-the-watermark)
6. [Accessibility](#accessibility)
7. [Security and integrity](#security-and-integrity)
8. [License (GPL-3.0-only)](#license-gpl-30-only)
9. [Trademark note](#trademark-note)
10. [Contributing](#contributing)
11. [Health and safety announcement](#health-and-safety-announcement)

---

## What's in the box

```
.
├── LICENSE                          GNU GPL v3, full text
├── README.md                        You are here
├── mapleseed-watermark.svg          Full brand colours, 35% opacity
├── mapleseed-watermark-white.svg    Solid white, 35% opacity
└── mapleseed-watermark-black.svg    Solid black, 35% opacity
```

Every SVG is:

- **Vector.** It scales to any size without losing quality.
- **Script-free.** It contains only `<svg>`, `<title>`, `<g>` and `<path>`
  elements. There is no JavaScript, no external references, no embedded fonts
  and no raster images.
- **Self-describing.** Each file starts with a GPL-3.0 header comment that
  includes an [SPDX](https://spdx.dev/) identifier, so the license travels with
  the file wherever it goes.
- **Derived from the Mapleseed logo.** The paths are unchanged. Only the colours
  and the group opacity differ.

## Which file should I use?

| Your background | Use this file | Why |
| --- | --- | --- |
| Light or white | `mapleseed-watermark-black.svg` | Black at 35% reads as a soft grey stamp. |
| Dark or black | `mapleseed-watermark-white.svg` | White at 35% reads as a soft frosted stamp. |
| Mid-tone, photos, or you want brand colour | `mapleseed-watermark.svg` | Keeps the maple red and the dark brown. |

If you aren't sure, put the watermark on your design, squint, and pick the
version that is visible but not shouting.

## Quick start

1. Clone or download this repository.
2. Copy the SVG you want into your project.
3. Reference it as an image, a CSS background, or inline it.
4. Keep the license header in the file if you redistribute it (see
   [License](#license-gpl-30-only)).

```sh
git clone https://github.com/TheMapleseed/Mapleseedsvg.git
cp Mapleseedsvg/mapleseed-watermark.svg path/to/your/project/
```

## Usage examples

### HTML image

```html
<img
  src="mapleseed-watermark.svg"
  alt="Mapleseed watermark"
  width="160"
  height="165"
/>
```

The viewBox is `640 237 1672 1723`, which is roughly 0.97 : 1. Set either
width or height and let the other follow, or use `height: auto` in CSS.

### Decorative watermark pinned to a page corner

Use `alt=""` and `aria-hidden="true"` when the watermark is purely decorative.
See [Accessibility](#accessibility).

```html
<img class="watermark" src="mapleseed-watermark.svg" alt="" aria-hidden="true" />
```

```css
.watermark {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  width: 120px;
  height: auto;
  pointer-events: none; /* never block clicks on the page beneath */
  user-select: none;
}
```

### Centred page background

```css
body {
  background-image: url("mapleseed-watermark-black.svg");
  background-repeat: no-repeat;
  background-position: center;
  background-size: 40vmin;
}
```

### Markdown

```markdown
![Mapleseed watermark](mapleseed-watermark.svg)
```

### Inline SVG

Paste the contents of the file straight into your HTML. This allows CSS to
override the colours. Keep the license header comment when you do.

### Over photos or video

Put the watermark in its own layer above your image and let the opacity do the
work. Don't apply the opacity twice. The files already include 35%, so
setting `opacity: 0.35` again results in about 12%.

### Print and design tools

Import the SVG into Inkscape, Illustrator, Affinity, Figma or Sketch like any
other vector. Opacity is stored on the outer group (`<g opacity="0.35">`), which
all of these tools understand.

## Customising the watermark

You may modify the files under the terms of the GPL. The most common changes
are small:

**Change how strong it is.** Edit the outer group:

```xml
<g opacity="0.35"> <!-- 0 is invisible, 1 is fully solid -->
```

Suggested range: `0.15` (barely there) to `0.60` (clearly present).

**Change the colours.** Edit the two `fill` attributes on the inner groups:

```xml
<g fill="#bf3a22"> ... </g>   <!-- maple red -->
<g fill="#2a211c"> ... </g>   <!-- dark brown -->
```

**Don't change the shape.** Please don't stretch the mark disproportionately,
rotate it, crop it, or redraw it. Scale it uniformly (keep the aspect ratio).
This isn't a GPL requirement. It just keeps the mark recognisable.

## Accessibility

- Each SVG has `role="img"`, an `aria-label` of "Mapleseed watermark", and a
  `<title>` element, so it is announced sensibly when used as meaningful
  content.
- If the watermark is **decorative** (a background stamp, a corner mark), hide
  it from assistive technology with `alt=""` and `aria-hidden="true"` on the
  `<img>`. A screen reader doesn't need to hear "Mapleseed watermark" on every
  page.
- Don't put essential content under the watermark. At 35% opacity it lowers the
  contrast of whatever is beneath it. Check your text contrast (WCAG 2.2 AA is
  4.5:1 for body text) with the watermark in place.

## Security and integrity

SVG is an XML format that can legally contain scripts and external links, which
makes it a common vector for abuse. These files contain neither. You can verify
that yourself, and you should do the same for any SVG you receive from anyone:

```sh
# Should print nothing
rg -i '<script|onload|onclick|onerror|href=|xlink:|<foreignObject|<image|<use|@import|data:' *.svg

# Should print "ok" for each file (xmllint ships with macOS and most Linux distros)
for f in *.svg; do xmllint --noout "$f" && echo "$f ok"; done
```

Recommended practice:

- Serve the files with `Content-Type: image/svg+xml`.
- Prefer `<img src>` or CSS `url()` over inlining. Images loaded this way can't
  run scripts, even if a file were tampered with later.
- Download from this repository's `main` branch or a signed release, not from a
  third-party mirror.
- If you find a version of these files with scripts, external references or
  unexplained changes, treat it as tampered with and report it (see
  [Contributing](#contributing)).

## License (GPL-3.0-only)

Copyright (C) 2026 The Mapleseed Project

These files are free software: you can redistribute them and/or modify them
under the terms of the **GNU General Public License as published by the Free
Software Foundation, version 3 of the License** (`GPL-3.0-only`). The full text
is in [LICENSE](LICENSE), and also at
<https://www.gnu.org/licenses/gpl-3.0.html>.

These files are distributed in the hope that they will be useful, but
**WITHOUT ANY WARRANTY**; without even the implied warranty of
**MERCHANTABILITY** or **FITNESS FOR A PARTICULAR PURPOSE**. See the GPL for
more details.

In plain language, and without being legal advice:

- You **can** use, copy, share and modify these files, including commercially.
- If you **redistribute** the files, modified or not, you must do so under
  GPL-3.0, keep the copyright and license notices, and make the corresponding
  source available. For an SVG, the file itself is the source.
- If you **modify** them, mark your changes clearly and keep the license header.
- You **can't** add extra restrictions or relicense them under incompatible
  terms.
- Whether showing the watermark inside a larger work (a website, a PDF, a
  video) causes that work to fall under the GPL depends on how the work is
  assembled. If it matters for your project, ask a lawyer. The authors are not
  giving legal advice here.

Each SVG carries `SPDX-License-Identifier: GPL-3.0-only` in its header.

## Trademark note

The Mapleseed name and logo may also be covered by trademark rights, which the
GPL typically does not grant. The watermark is offered so you can voluntarily
show an association with Mapleseed, but please don't use it in a way that
suggests Mapleseed has endorsed, certified or sponsored something when it
hasn't.

## Contributing

Issues and pull requests are welcome, particularly for:

- Additional colour variants (for example, a single-colour brand-red version).
- Optimised or minified variants that remain script-free.
- Fixes to documentation and usage examples.
- Accessibility improvements.

Ground rules:

1. Contributions are accepted under GPL-3.0-only, like the rest of the project.
2. Keep the license header at the top of every SVG.
3. No scripts, no external references, no embedded raster images, no fonts.
4. Don't alter the logo geometry.
5. Run the security check from [above](#security-and-integrity) before opening a
   pull request.

For anything that looks like tampering or a security concern, open an issue at
<https://github.com/TheMapleseed/Mapleseedsvg/issues> and describe what you
found.

---

## Health and safety announcement

You came here for a watermark. You are also getting some friendly advice, which
is free, like the license, and every bit as non-binding.

### Do not have unprotected sex with strangers

Seriously. Use protection, every time. Get tested regularly, talk honestly with
partners, and know your status. Condoms are cheap, widely available and
dramatically more effective than hope. A watermark on a logo is optional.
Protection is not.

### Use the buddy system

- Going somewhere new? Take a buddy.
- Meeting someone from the internet? Tell a friend where you are going, who you
  are meeting, and when you will check in. Meet in public first.
- At a party? Arrive together, check on each other, and leave together.
- Working on a risky project at 3 AM? Get a second pair of eyes on your code,
  your commit and your decisions. (Code review is the buddy system for
  software.)
- Swimming, hiking, climbing, or exploring anything with a cliff? Never go
  alone.

Nobody ever said "I wish I had gone alone" at the start of an incident report.

### Just say no: drugs

Drugs hurt. Addiction wrecks health, relationships, careers and lives, and a lot
of street supply is contaminated with potent synthetic opioids such as
fentanyl, so a single pill or line can be fatal. "It's just this once" is how a
lot of stories start.

- Don't take pills or powders you did not get from a pharmacist.
- Keep your own prescriptions in your own name and use them only as directed.
- If you or someone you love is struggling, **ask for help**. That is strength,
  not weakness.
- In the US, SAMHSA's National Helpline is free, confidential and open 24/7 at
  **1-800-662-HELP (4357)**. If you are in crisis, call or text **988**. In an
  emergency, call **911**. Outside the US, contact your local emergency number
  or health service.

### Stay away from alcohol (or, at the very least, be smart about it)

Alcohol impairs judgement, coordination and memory, and it is involved in a
large share of accidents, assaults and regrettable group texts.

- Under the legal drinking age? Don't drink. Full stop.
- Never drive after drinking. Never get in a car with someone who has been
  drinking. Use a taxi, a ride-share, a designated driver, or your buddy's
  couch.
- Never mix alcohol with other drugs or with prescription medication.
- Never leave a drink unattended, and never accept one you didn't see poured.
- Eat, drink water, and don't let anyone pressure you. "No thanks" is a
  complete sentence.

### Keep yourself in good company

Stay in school, exercise, sleep, drink water, call your mother, back up your
files, and keep your dependencies updated. Be the sort of person who looks out
for others. Don't be a statistic. Be a legend. Possibly with a subtle maple
leaf watermark in the corner.

*This announcement is offered with affection and a straight face. It is not
medical advice. For medical or mental-health concerns, speak to a qualified
professional.*

---

<p align="center">
  <sub>Made with care by The Mapleseed Project. Licensed GPL-3.0-only. Use
  responsibly. Bring a buddy.</sub>
</p>
