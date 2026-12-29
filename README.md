# Handmade Web

**One generic page. Twelve fixes. Drag the slider and watch it stop looking AI-generated.**

[**Open the live demo**](https://tanhoang0803.github.io/handmade-web/) and press "Apply next fix". Every step shows the CSS that changed.

| Before | After 12 fixes |
| --- | --- |
| ![A purple gradient landing page with a centered headline and three cards](before.png) | ![The same page as a bicycle workshop, with a huge left-aligned headline and a cropped wheel](after.png) |

There are already good rule lists for this. This repo shows the rules working, one at a time, on the same page, so you can judge which ones matter.

## The idea

A page looks generated when nobody decided anything. A purple gradient isn't bad. It's what you get when the question was never asked. So each technique below replaces a default with a decision.

**The swap test:** put a competitor's logo on your page. If it still makes sense, keep going.

## The 24 techniques

The first twelve are the steps in the demo.

### Say something

| | Default | Instead |
| --- | --- | --- |
| 1 | "Unlock the future of cycling" | Say what happens: "Bring it in squeaking. Ride it home by six." |
| 2 | 10K+ users, 99.9% satisfaction | Facts you can defend: hours, prices, limits, guarantees |
| 13 | "Submit", "Get started" | Name the result: "Book a repair", "Send invoice" |
| 14 | Invented quotes from Sarah J., CEO | A real review with its source, or no testimonials at all |

### Color and type

| | Default | Instead |
| --- | --- | --- |
| 3 | Purple to blue gradient | Colors taken from the subject: two calm ones and one accent |
| 4 | One neutral sans at safe sizes | One family with two widths, and a headline that feels too big |
| 10 | Digits that don't line up | `tabular-nums`, `text-wrap: balance`, real dashes and quotes |
| 15 | Pure grey text on a tinted page | Neutrals mixed from your own ink and ground |

```css
/* 15: every neutral belongs to the palette */
--soft: color-mix(in oklch, var(--ink) 72%, var(--ground));
--line: color-mix(in oklch, var(--ink) 18%, var(--ground));
```

### Layout

| | Default | Instead |
| --- | --- | --- |
| 5 | Everything centered | One strong left edge |
| 6 | Three equal cards with icons | The shape the content already has: a list, table, timeline or map |
| 7 | The same padding on every section | Tight inside a group, wide before a new subject |
| 16 | Icons and text aligned by their boxes | Aligned by eye: nudge until it looks level |
| 17 | Every section built the same way | Change the structure when the kind of information changes |

```css
/* 16: a play triangle centered by its box looks too far left */
.play svg { translate: 1px 0; }
/* icon beside text: match the text's cap height, then lower it slightly */
.label svg { height: .9em; vertical-align: -.08em; }
```

### Shape and detail

| | Default | Instead |
| --- | --- | --- |
| 8 | Glow blobs, floating shapes | One signature that could only belong to this subject |
| 9 | 16px radius on everything | Radius that follows role, with inner corners tighter than outer ones |
| 12 | Badge, second button, emoji icons | Take them off |
| 18 | One soft shadow everywhere | A hairline and a lit top edge, with shadow only on things that float |

```css
/* 9: nested corners share a center when inner = outer - gap */
.card { --r: 14px; --gap: 8px; border-radius: var(--r); padding: var(--gap); }
.card > img { border-radius: calc(var(--r) - var(--gap)); }
```

### Motion

| | Default | Instead |
| --- | --- | --- |
| 11 | Every section fades up on scroll | Movement that answers the visitor: press, drag, scroll |
| 19 | `ease-in`, 500ms | `ease-out`, 120 to 250ms for interface feedback |
| 20 | Menus that grow from nothing | Start near full size, from the edge nearest the trigger |
| 21 | Motion for everyone | Respect `prefers-reduced-motion`, and keep the meaning without it |

```css
/* 19 and 20: a menu that opens from its button */
.menu {
  transform-origin: top left;
  transition: opacity .16s ease-out, transform .16s ease-out;
}
.menu[data-closed] { opacity: 0; transform: scale(.96); }
```

### The parts nobody screenshots

| | Default | Instead |
| --- | --- | --- |
| 22 | "No data" | Say why it's empty and what to do next |
| 23 | "Something went wrong" | Say what failed, what was saved and how to retry |
| 24 | Browser-blue focus ring, or none | A focus ring in your accent, visible on every background |

```css
/* 24 */
:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
```

## Use it with an AI agent

[SKILL.md](SKILL.md) is a short version written for Claude Code, Cursor, Codex and similar tools. For Claude Code:

```bash
mkdir -p ~/.claude/skills/handmade-web
curl -o ~/.claude/skills/handmade-web/SKILL.md \
  https://raw.githubusercontent.com/tanhoang0803/handmade-web/main/SKILL.md
```

Then ask: *"Run the handmade-web pass on this page."*

## Two warnings

- **Tells go out of fashion.** Purple gradients became a tell because everyone used them. Cream paper with a serif headline is already going the same way. Copy the questions, not my green.
- **Sometimes the default is right.** A login form should look like a login form. Spend your oddness on one thing.

## Credits

Everything here is written from scratch, but the thinking owes a lot to these:

- [Emil Kowalski](https://emilkowal.ski/ui/7-practical-animation-tips): press feedback, easing and not scaling from zero (11, 19, 20)
- [Impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus: pairing each anti-pattern with a fix. It also has a proper automated detector.
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx: reading the brief before choosing a look
- [Hallmark](https://github.com/Nutlope/hallmark) by Nutlope and Together AI: varying structure, not only style (17)
- [unslop-ui](https://github.com/JCarterJohnson/vibecoded-design-tells) by JCarterJohnson: collecting the tells
- [MotionSites](https://motionsites.ai/): a reminder of how much a hero can carry

Yes, an AI helped build this repo. That's rather the point.

## Contributing

Found a default that deserves a better answer? Open an issue with a before, an after and one sentence on why. The demo is a single `index.html` with no build step.

[MIT](LICENSE) © TanQHoang
