# Digital Editorial | 03.12.

_How is a digital publication built? What is it made of – and how do we talk about it?_ Today we look at existing digital publications through the eyes of an editorial designer: we describe them, take them apart into their components and inspect their code. Along the way we notice how hard it is to translate a layout into language – which is exactly what we do when we write a prompt.

→ back to [Kick-Off](kick-off.md) · Continues with Lukas on 08.12. (HTML & CSS), 15.12. (layout) and 17.12. (interaction).

---

## Exercise 1: Describing Publications

_Thu 03.12. | 11:00–11:40 | in pairs_

1. **Choose & analyze [5min]**
   - In pairs, each of you chooses a digital publication from the [examples](#examples) – but don’t let your partner see it.
   - Choose one page of it, e.g. an article.
   - Copy the text into a text file, with a bit of hierarchical context, e.g.
     - Title: _Verlorene Sprachmodelle_ | Author: _Jenifer Becker_ | Lead: _…_ | Navigation: _Home, Issues, About_
2. **Describe [2 × 15min]**
   - Describe the page to your partner – with words only, no pointing, no gestures.
   - Your partner sketches the page by hand (marker, A5 – at least 2 versions).
   - After each version, compare it with the description: refine the description and try again.
   - Also describe what happens: _What moves when you scroll? What happens on hover or click? How does it look on a phone?_
3. **Reveal & compare [5min]**
   - Show each other the original. _What was easy to describe? What got lost? Which words did you lack?_

> **Describing is prompting.** Keep your description – in week #4 we’ll give the same description to an LLM and compare its interpretation with your partner’s sketch (→ [Outlook](critical-ai-literacy.md#outlook-using-ai-after-week-4)).

---

## Exercise 2: Components

_Thu 03.12. | 11:40–12:00 | in pairs_

1. **List the components [5min]**
   Break your publication down into its components – the building blocks that are used again and again. For example:
   - **Navigation:** logo / title of the magazine, menu, table of contents, breadcrumb, language switch, search
   - **Article header:** kicker / rubric, title, subtitle, author, date, reading time, lead / teaser
   - **Body:** body text, headings, quotes / pull quotes, lists, footnotes / endnotes, marginalia, links, captions, code, dialogue
   - **Meta:** author bio, tags, related articles, share buttons, comments
   - **Interaction:** buttons, progress bar, hover states, toggles, back-to-top, dark mode
   - **Footer:** imprint, privacy policy, contact, newsletter, credits / colophon
2. **Inspect the HTML [10min]**
   - Open the publication in your browser and use _Inspect_ (right-click → Inspect / `Cmd + Option + I`).
   - Find your components in the code: _Which HTML elements are used?_ (`<nav>`, `<header>`, `<article>`, `<h1>`, `<blockquote>`, `<aside>`, `<figure>`, `<footer>`, …)
   - In the _Computed_ styles: _Which typefaces, font sizes, line heights and colors are used?_ How many different sizes can you count?
   - _Is there anything that says how the page was made? A colophon, credits, a note on AI?_
3. **Shared list [5min]**
   - Add your components to the shared list. Mark the ones our magazine will need.
   - Use this list as a starting point for [your own components](design-system.md#exercise-your-own-components) – designed once, reused across your editorials.

---

## Exercise 3: Text Hierarchy

_Thu 03.12. | 13:45–14:45 | alone, in Figma_ – with the typefaces of our [design system](design-system.md)

A step-by-step variation exercise: take an excerpt of your text (title, author, lead, a few paragraphs, maybe a quote or a prompt) and set it again and again. In every step you may use **one more** setting or variable – everything else stays as in the start. The more limited the means, the more you see what each of them does.

→ _similar to [Typographic Basics](https://github.com/hfk-design/26-SS_text-type-tools/blob/main/input/01_introduction.md#131430-exercise-2-typographic-basics) in Text Type Tools_

**Setup**

- In Figma, create a frame (e.g. 1440 × 900 px, or a phone screen with 390 × 844 px).
- Paste your text excerpt as plain text: one typeface (body typeface of the design system), one size, regular, black on white, left aligned, everything in one block.
- Make 2–3 variations per step (≈ 5min per step). Duplicate the frame for each variation and name it by the step, e.g. `03_align_b`.

**Steps** – each step adds one more means:

1. **Paragraphs** – only line breaks and paragraphs.
2. **+ Indents** – paragraphs and indents [Tab].
3. **+ Align** – paragraphs, indents and alignment [left / center / right].
4. **+ Position** – place the text blocks freely in the frame.
5. **+ Size** – add sizes [XS / S / M / L / XL].
6. **+ Weight** – add weights [Medium / Bold / Black].
7. **+ Line height & spacing** – line height, letter spacing, kerning.
8. **+ Typeface** – combine [sans / serif / mono] from the design system.

**Settings & variables at a glance**

| Settings (Einstellungen)      | Variables (Variablen)          |
| ----------------------------- | ------------------------------ |
| Position                      | Size [XS / S / M / L / XL]     |
| Paragraphs (Absätze)          | Weight [Medium / Bold / Black] |
| Indents (Einzüge) [Tab]       | Typeface [sans / serif / mono] |
| Align [Left / Center / Right] |                                |
| Spacing, kerning              |                                |
| Line height                   |                                |

**Then compare** – lay out all variations next to each other:

- _In which step did the hierarchy become clear? Which means was enough?_
- _What is the most important element on the page? What’s the reading order?_
- _Is the machine’s voice distinguishable from the human voice?_
- Choose your 3 favorite variations for the pin-up.

---

## Examples

A growing collection of digital editorials – to describe, inspect and get inspired by.

### Forms of Digital Publication 2026

The [forms of digital publication](https://formsofpublication.org/fop2026/) award by the open book society recognises publications “whose design creates a convincing link between content, form and medium” in the digital world.

**Awards**

- [La Luce Alpina](https://lalucealpina.ch) – Data-Orbit, CH
- [You Can’t See Speed](https://youcantseespeed.acca.melbourne/) – Lloyd Mst & Jake Bonin, AU

**Shortlist**

- [DAE Code of Conduct](https://codeofconduct.designacademy.nl) – F451 (Domitille Debret & Quentin Creuzet), FR
- [The New Woman – How Female Artists and Designers shaped the Image of Modernism](https://die-neue-frau.hfbk.net) – Karla Krey, Amira Mostafa, Liudmila Savelyeva, DE
- [For a Safer Quảng Trị](https://landmines.education) – Behalf Studio (Giang Nguyen, Minh Nguyen, Jinny Dang, Chau Nguyen), VN
- [Politics of Love](https://politics-of-love.kunsthaushamburg.de/en) – Maja Redlin, Sarah Iller, Leoni Voltz, DE
- [Snake Oil](https://kishyn4086.github.io/SnakeOil/) – Su Kim, DE
- [Temperature check, how are we feeling today](https://tempcheckhowwefeelingtoday.netlify.app) – Sirui Liao, US
- [Tender Narratives Club](https://tender-narratives.club) – Sören Sandbothe, DE
- [the-documents.org](https://the-documents.org) – atelier Haegeman Temmerman, BE
- [un/learn ai – Integrating AI in Aesthetic Practices](https://unlearn.gestaltung.ai/de) – Jean Böhm, Maika Dieterich, Paul Eßer, Matthias Grund, Lars Hembacher, Markus Mau, Francesco Scheffczyk, DE
- [Who Are We Now?](https://whoarewenow.net) – James Goggin, Minkyoung Kim, Marie Otsuka, NZ

### Magazines & digital publications

- [&SHY; magazine](https://www.andshymagazine.com/) – digital literary magazine
- [Low-tech Magazine](https://solar.lowtechmagazine.com/) – a solar-powered website
- [The Pudding](https://pudding.cool/) – visual essays
- [e-flux Journal](https://www.e-flux.com/journal/)
- [Are.na Editorial](https://www.are.na/editorial)
- [The Creative Independent](https://thecreativeindependent.com/)
- [Rhizome](https://rhizome.org/editorial/)
- [Times New Arial](https://timesnewarial.liebermannkiepereddemann.de/)

---

## References

- [Digital Materiality](https://katharinanejdl.com/digital-materiality/) – interaction concepts for literary texts
- [Why Do All Websites Look the Same?](https://borism.medium.com/on-the-visual-weariness-of-the-web-8af1c969ce73) – Boris Müller
- [Designing Friction](https://designingfriction.com/) – on friction as a design strategy against seamless, frictionless interfaces
- [How to Build a Low-tech Website?](https://solar.lowtechmagazine.com/2018/09/how-to-build-a-low-tech-website/) – Low-tech Magazine
- [Understanding Typography](https://m2.material.io/design/typography/understanding-typography.html#type-properties) – Material Design
- [Pro Web Type](https://prowebtype.com) – Donny Truong
- [Web Typografie](https://www.webdesign-essentials.ch/kategorien/web-typografie) – Webdesign Essentials
- [HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) – MDN
- [Hover States](https://www.hoverstat.es/) · [Godly](https://godly.website/) · [Hallo Internet](https://hallointer.net/) – inspiration
- → more in the [Cheat Sheet](../cheat-sheet.md)

---

← [README](../README.md) · [Kick-Off](kick-off.md) · [Text Work](text-work.md) · **Digital Editorial** · [Design System](design-system.md) · [Critical AI Literacy](critical-ai-literacy.md) · [Research Journal](research-journal.md) · [Cheat Sheet & References](../cheat-sheet.md)
