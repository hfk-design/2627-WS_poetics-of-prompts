# Design System | 03.12.

_How do many editorials become one magazine?_ Every group designs and codes its own editorials – with its own concept, interactions and display typeface. What holds them together is a **shared design system**: a small set of colors, typefaces, sizes and rules that everyone uses.

→ back to [Kick-Off](kick-off.md) · continues in [Digital Editorial](digital-editorial.md)

---

## What is a design system?

A design system is a **shared language** for designing a product – or, in our case, a publication. It collects the decisions that should be made only once, so that everybody can build on them:

- **Foundations / tokens** – the smallest decisions, stored as named values: colors, typefaces, type sizes, spacing, line heights. Instead of “#0000EE” we say `--color-primary`; instead of “40px” we say `--size-l`.
- **Components** – reusable building blocks made from these tokens: title, lead, body text, footnote, navigation, link, button, AI disclosure, … (→ [our list of components](digital-editorial.md#exercise-2-components))
- **Rules & patterns** – how and when to use the tokens and components: _the highlight color is only used for links_, _the monospace always marks generated text_, …
- **Documentation** – a place where all of this is written down and shown with examples, so that new people (and future you) can follow it.

Design systems have a long history in **corporate design manuals** – from airline and transport identities of the 1960s and 70s to today’s web design systems like Google’s Material Design. On the web they live in two places at once: in a design tool (e.g. Figma _styles_ & _variables_) and in code (e.g. CSS _custom properties_).

**Why limitations?** A design system is not meant to make everything look the same. It sets a frame – and within that frame, each editorial can be as experimental as its text needs. Limitations make decisions visible and give us a shared ground: the magazine stays recognizable, even if every editorial reads differently.

**And with AI?** Design systems are also what code generators read and reproduce. Clearly named tokens and rules make it easier to check whether a generated suggestion still follows _our_ system – or the statistical average (→ [AI Traps: aesthetic homogenisation](critical-ai-literacy.md#ai-traps-for-designers)).

---

## Our design limitations

| Limitation        | What it means                                                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Color scheme**  | 3 options – each with a **primary color**, a **highlight**, **shadows** and **greytones**, stretched into tonal palettes. Each group chooses one.                     |
| **Typefaces**     | **Display / headline** typeface: free choice per group – custom or self-made headline fonts are welcome · **Body** typeface: sans or serif · **Monospace**            |
| **No images**     | No additional photographic or generated images. **Graphic elements are welcome:** shapes, lines, patterns, typographic ornaments, icons, SVG or code-generated forms. |
| **Components**    | Based on our shared list of components – designed once, used by all groups.                                                                                           |
| **AI disclosure** | A shared way to make visible where AI tools were used (→ [Making AI visible](research-journal.md#making-ai-visible)).                                                 |

_Question to think about:_ Our design system contains a monospace typeface. Could it become the voice of the machine?

---

## Typefaces

### Body: ABC Arizona

[ABC Arizona](https://abcdinamo.com/typefaces/arizona) by Dinamo (Elias Hanzer) is a variable family that moves between **Sans, Serif, Flare, Text and Mix** – serifs can grow in or out along one axis. Human ↔ machine as a continuum, not as two categories.

![ABC Arizona](https://eliashanzer.com/wp-content/uploads/2021/03/ABCArizona-News-Page17.jpg)

### Mono: HAL Timezone Mono

[HAL Timezone](https://haltypefaces.com/typeface/timezone#Mono-Regular) by HAL Typefaces – a grotesk family with a **Mono** style. Our voice for code, prompts and generated passages.

![HAL Timezone](https://typecache.com/image_news/5310_1.jpg)

### Display / headline

Free choice per group – a custom or self-made headline font is welcome, too. → [Finding typefaces](../cheat-sheet.md#finding-typefaces) · [Foundries](../cheat-sheet.md#foundries)

> **Licenses:** Trial fonts (e.g. [ABC Dinamo trial fonts](https://abcdinamo.com/form/request-trial-fonts)) may be used for sketches and tests, but **not for publishing** on the web. For the published magazine we need web licenses – or free / open-source fonts (→ [Use & Modify](https://usemodify.com), [Velvetyne](https://velvetyne.fr/), [Open Foundry](https://open-foundry.com/)). Please check the license of your display typeface, too.

### Type scale

The same sizes as in the [text hierarchy exercise](digital-editorial.md#exercise-3-text-hierarchy). Values are a starting point and can be adjusted together.

| Token       | Desktop | Mobile | e.g. used for             |
| ----------- | ------- | ------ | ------------------------- |
| `--size-xs` | 14px    | 12px   | footnotes, meta, captions |
| `--size-s`  | 18px    | 16px   | body text                 |
| `--size-m`  | 24px    | 20px   | lead, quotes              |
| `--size-l`  | 40px    | 28px   | headings                  |
| `--size-xl` | 96px    | 48px   | titles                    |

**Weights:** Medium / Bold / Black

---

## Color schemes

_Proposal – three options._ Each scheme has the same structure, so every editorial can switch between them by changing only the tokens.

### How the colors work

Like in [Material Design](https://m3.material.io/styles/color/system/how-the-system-works), every scheme is built in three layers:

1. **Key colors** – a few named colors that define the character of the scheme: a primary color, a highlight, a shadow and greytones – or, in the colorful schemes, several equal colors.
2. **Tonal palettes** – each key color is stretched into **tones from 10 (dark) to 95 (light)**. The hue stays the same, only the lightness changes. Darker tones become **shadows**, lighter tones become **surfaces** – so a shadow is never just black or grey, but a darker version of the color itself. Use tones to build contrast: e.g. text in tone 20 on a surface in tone 90.
3. **States** – interactive elements (links, buttons, footnotes, …) show their state with a semi-transparent **state layer** in the text color on top: _hover_ 8%, _focus_ 10%, _pressed_ 10%, _dragged_ 16%; _disabled_ elements use 38% opacity for text and 12% for the container (→ [Material: State layers](https://m3.material.io/foundations/interaction/states/state-layers)).

The tonal palettes below are generated in CIELAB lightness: same hue, tones 10–95.

### Option A: Signal – neon green, violet & purple shadows

![Color scheme Signal: key colors and tonal palettes](assets/colors/option-a.svg)

Bright, digital, a bit aggressive. Neon green works as a surface or highlight – not as text color on white. The shadows are purple, not black.

|     | Token | Color | Hex |
| --- | ----- | ----- | --- |
| ![#39FF14](assets/colors/39ff14.svg) | `--primary` | neon green | `#39FF14` |
| ![#7B2FFF](assets/colors/7b2fff.svg) | `--highlight` | violet | `#7B2FFF` |
| ![#2B1145](assets/colors/2b1145.svg) | `--shadow` | deep purple | `#2B1145` |
| ![#F4F4F0](assets/colors/f4f4f0.svg) | `--grey-light` | paper | `#F4F4F0` |
| ![#B5B5AE](assets/colors/b5b5ae.svg) | `--grey-mid` | grey | `#B5B5AE` |
| ![#141414](assets/colors/141414.svg) | `--grey-dark` | ink | `#141414` |

<details>
<summary>States of <code>--primary</code></summary>

![States](assets/colors/states-a.svg)

</details>

### Option B: Hypertext – hyperlink blue & coral

![Color scheme Hypertext: key colors and tonal palettes](assets/colors/option-b.svg)

The colors of the early web: pure link blue (`#0000FF`), with coral as a warmer highlight. Shadows come from the blue’s own darker tones.

|     | Token | Color | Hex |
| --- | ----- | ----- | --- |
| ![#0000FF](assets/colors/0000ff.svg) | `--primary` | hyperlink blue | `#0000FF` |
| ![#FF7657](assets/colors/ff7657.svg) | `--highlight` | coral | `#FF7657` |
| ![#0A0A4A](assets/colors/0a0a4a.svg) | `--shadow` | midnight blue | `#0A0A4A` |
| ![#FFFFFF](assets/colors/ffffff.svg) | `--grey-light` | white | `#FFFFFF` |
| ![#C0C0C0](assets/colors/c0c0c0.svg) | `--grey-mid` | system grey | `#C0C0C0` |
| ![#000000](assets/colors/000000.svg) | `--grey-dark` | black | `#000000` |

<details>
<summary>States of <code>--primary</code></summary>

![States](assets/colors/states-b.svg)

</details>

### Option C: Garden – forest, lavender, daisy, coral & sky

![Color scheme Garden: key colors and tonal palettes](assets/colors/option-c.svg)

Colorful and soft: several equal colors instead of one primary, always used in pairs (e.g. forest on lavender, charcoal on coral). After [sustainablepr.ie](https://sustainablepr.ie/work).

|     | Token | Color | Hex |
| --- | ----- | ----- | --- |
| ![#00563A](assets/colors/00563a.svg) | `--forest` | forest | `#00563A` |
| ![#AF70FF](assets/colors/af70ff.svg) | `--lavender` | lavender | `#AF70FF` |
| ![#FFFF8E](assets/colors/ffff8e.svg) | `--daisy` | daisy | `#FFFF8E` |
| ![#FF7657](assets/colors/ff7657.svg) | `--coral` | coral | `#FF7657` |
| ![#8EC1FF](assets/colors/8ec1ff.svg) | `--sky` | sky blue | `#8EC1FF` |
| ![#222B2D](assets/colors/222b2d.svg) | `--charcoal` | charcoal | `#222B2D` |

<details>
<summary>States of <code>--forest</code></summary>

![States](assets/colors/states-c.svg)

</details>

> **Contrast:** Check every text / background combination for readability, e.g. with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). Body text should reach at least 4.5 : 1. Rule of thumb for the tonal palettes: a difference of **50 tones or more** (e.g. 20 on 70, 30 on 90) is usually readable.

### In code

The tokens become CSS custom properties. Switching the scheme means switching the values – not the components. Tones and states can be mixed directly in CSS with [`color-mix()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix).

```css
:root {
  /* Option B: Hypertext */
  --primary: #0000ff;
  --highlight: #ff7657;
  --shadow: #0a0a4a;
  --grey-light: #ffffff;
  --grey-mid: #c0c0c0;
  --grey-dark: #000000;

  /* tones: lighter = mix with white, darker = mix with the shadow color */
  --primary-90: color-mix(in oklab, var(--primary) 15%, white);
  --primary-30: color-mix(in oklab, var(--primary) 60%, var(--shadow));

  --font-body: 'ABC Arizona', serif;
  --font-mono: 'HAL Timezone Mono', monospace;
  --font-display: 'Your Display Font', sans-serif;

  --size-xs: 14px;
  --size-s: 18px;
  --size-m: 24px;
  --size-l: 40px;
  --size-xl: 96px;
}

body {
  background: var(--grey-light);
  color: var(--grey-dark);
  font-family: var(--font-body);
  font-size: var(--size-s);
}

a {
  color: var(--primary);
}

/* states: a layer of the text color on top */
a:hover {
  background: color-mix(in srgb, var(--primary) 8%, transparent);
}
a:active {
  background: color-mix(in srgb, var(--primary) 10%, transparent);
}
a:focus-visible {
  outline: 2px solid var(--highlight);
}
```

---

## Session: Deciding on the design system

_Thu 03.12. | 13:00–13:45 | all together_

1. **Input [10min]** – what is a design system? Our limitations, typefaces and color schemes.
2. **Test [20min]** – in your groups, set the title, lead and one paragraph of one of your texts in the color schemes with the body typeface and the monospace (in Figma). _Which scheme fits your texts? Where does the monospace belong?_
3. **Choose & adjust [15min]** – each group chooses one of the three schemes. Together we adjust the schemes and fix the type scale.

Then document the decisions in a shared Figma file – our design system documentation.

---

## References

**Design systems & manuals**

- [Graphic Design: Design Manuals](https://www.are.na/jonathan-auch/graphic-design-design-manuals) – Are.na channel by Jonathan Auch
- [Material Design](https://m3.material.io/) – Google’s design system, e.g. [Design tokens](https://m3.material.io/foundations/design-tokens) and [Typography](https://m3.material.io/styles/typography)
- [Material: Color system](https://m3.material.io/styles/color/system/how-the-system-works) · [Color roles](https://m3.material.io/styles/color/roles) · [States](https://m3.material.io/foundations/interaction/states/overview) · [Theme Builder](https://m3.material.io/theme-builder) – key colors, tonal palettes & state layers
- [Understanding Typography](https://m2.material.io/design/typography/understanding-typography.html#type-properties) – Material Design 2
- [Figma: Design Systems](https://www.figma.com/design-systems/) – introduction & resources
- [Figma: Guide to variables](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) – how to store tokens (colors, sizes) in Figma
- [Atomic Design](https://atomicdesign.bradfrost.com/) – Brad Frost
- [MDN: Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

**Color & typography**

- [Colorama Workshops](https://colorama.space/public-program/workshops/) – color fields & one serif
- [Sustainable PR](https://sustainablepr.ie/work) – six colors, always used in pairs
- [Wada Sanzo | A Dictionary of Color Combinations](https://sanzo-wada.dmbk.io)
- [Coolors](https://coolors.co)
- [ABC Dinamo](https://abcdinamo.com/) – trial fonts on request

---

← [README](../README.md) · [Kick-Off](kick-off.md) · [Text Work](text-work.md) · [Digital Editorial](digital-editorial.md) · **Design System** · [Critical AI Literacy](critical-ai-literacy.md) · [Research Journal](research-journal.md) · [Cheat Sheet & References](../cheat-sheet.md)
