# Lexicon: web design and front end

Seed vocabulary. For movement, also read `motion.md`.

## Layout

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| the big top part | hero section | |
| what you see before scrolling | above the fold | varies by screen; there is no single line |
| boxes of different sizes in a neat grid | bento grid | |
| Pinterest-style uneven columns | masonry layout | |
| menu stays at the top while scrolling | sticky header | fixed never moves; sticky starts in the flow |
| half picture, half text | split-screen layout | |
| picture goes all the way to the edges | full-bleed | |
| empty space so it can breathe | whitespace, negative space | need not be white |
| adapts to any screen | responsive design, breakpoints | |
| card adapts to its box, not the screen | container queries | |
| text grows smoothly with the screen | fluid typography, `clamp()` | |
| list on one side, details on the other | master-detail layout | |

## Look

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| frosted glass | glassmorphism, backdrop blur | check text contrast |
| soft, puffy, pressed-in buttons | neumorphism | weak contrast is its known flaw |
| raw, blocky, thick borders | neobrutalism | |
| looks like a real object | skeuomorphism | |
| blurry blobs of color | mesh gradient, aurora gradient | |
| slight grain, like film | noise texture, grain overlay | |
| which thing you notice first | visual hierarchy | set by size, weight, contrast, position |
| headings get bigger in steps | type scale | |
| space between lines, letters | line height (leading), letter spacing (tracking) | kerning is one pair of letters |
| same colors and spacing everywhere | design tokens, design system | tokens are the values; the system is values, components, and rules |
| dark version | dark mode, color scheme | needs its own tuning, not an inversion |

## Components and behavior

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| box pops up and blocks the page | modal dialog | non-modal leaves the page usable |
| panel slides from the side | drawer, side sheet | |
| small message that goes away | toast, snackbar | not for errors that need action |
| little text on hover | tooltip | a popover can hold controls |
| grey shapes while loading | skeleton screen | not a spinner |
| sections open and close | accordion, disclosure | |
| press a shortcut, type a command | command palette | |
| where am I in the site | breadcrumbs | |
| keeps loading as you scroll | infinite scroll | hides the footer; consider "load more" |
| only draws the rows you can see | virtualized list | performance, not a visual pattern |
| shows success before the server answers | optimistic update | needs a rollback on failure |
| screen when there is nothing yet | empty state | |
| reveal options only when needed | progressive disclosure | |
| filters stay when I share the link | URL state | |

## How it is built and judged

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| page jumps while loading | layout shift (CLS) | reserve space for media |
| main thing shows up fast | Largest Contentful Paint (LCP) | |
| click feels slow to respond | Interaction to Next Paint (INP) | |
| images load as you reach them | lazy loading | not for the hero image |
| pages built ahead of time | static site generation (SSG) | |
| page built on each request | server-side rendering (SSR) | |
| page shows but buttons don't work yet | hydration gap | |
| mostly static with small live parts | islands architecture | |
| works without a mouse | keyboard navigation, focus states | |
| works for blind users | screen reader support, semantic HTML, ARIA | prefer native elements before ARIA |
| nice preview when shared | Open Graph tags | |
