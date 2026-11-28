# Design System | 03.12.

Every group designs its own editorials – a **shared design system** holds them together as one magazine: named values for colors, typefaces and sizes that everybody uses (e.g. `--primary`, `--size-l`).

→ back to [Kick-Off](kick-off.md) · continues in [Digital Editorial](digital-editorial.md)

---

## Limitations

- **Colors** – one of two color schemes (we decide together)
- **Typefaces** – ABC Arizona & HAL Timezone Mono
- **No images** – no photographic or generated images; graphic elements (shapes, lines, patterns, SVG, code) are welcome
- **AI disclosure** – each group shows its own use of AI (→ [Making AI visible](research-journal.md#making-ai-visible))

---

## Typefaces

<table>
<tr>
<td width="50%" valign="top">

**Headline / Body: [ABC Arizona](https://abcdinamo.com/typefaces/arizona)**  
variable, from sans to serif

<img src="https://eliashanzer.com/wp-content/uploads/2021/03/ABCArizona-News-Page17.jpg" alt="ABC Arizona">

</td>
<td width="50%" valign="top">

**Mono: [HAL Timezone Mono](https://haltypefaces.com/typeface/timezone#Mono-Regular)**  
for code, prompts and generated text

<img src="https://typecache.com/image_news/5310_1.jpg" alt="HAL Timezone">

</td>
</tr>
</table>

**Sizes** – _just an example: every group can define its own sizes._

| Token       | Desktop | Mobile | Use             |
| ----------- | ------- | ------ | --------------- |
| `--size-xs` | 14px    | 12px   | footnotes, meta |
| `--size-s`  | 18px    | 16px   | body text       |
| `--size-m`  | 24px    | 20px   | lead, quotes    |
| `--size-l`  | 40px    | 28px   | headings        |
| `--size-xl` | 96px    | 48px   | titles          |

---

## Color schemes

We decide between **two options**. Key colors on top, below their shades (← darker) and tints (lighter →), after [Shadowlord](https://noeldelgado.github.io/shadowlord/). Shades are our shadows, tints our surfaces.

<table>
<tr>
<td width="50%" valign="top">

**A: Signal** – neon green & violet

![Signal](assets/colors/option-a.svg)

- `--primary` `#39FF14`
- `--highlight` `#7B2FFF`
- `--grey-light` `#F4F4F0`
- `--grey-mid` `#B5B5AE`
- `--grey-dark` `#2B2B2B`

</td>
<td width="50%" valign="top">

**B: Hypertext** – hyperlink blue & coral

![Hypertext](assets/colors/option-b.svg)

- `--primary` `#0000FF`
- `--highlight` `#FF7657`
- `--grey-light` `#FFFFFF`
- `--grey-mid` `#C0C0C0`
- `--grey-dark` `#000000`

</td>
</tr>
</table>

> Check contrast with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) (body text min. 4.5 : 1).

**In code**

```css
:root {
  --primary: #0000ff;
  --primary-shade-60: color-mix(in srgb, var(--primary), black 60%);
  --primary-tint-80: color-mix(in srgb, var(--primary), white 80%);
  --font-body: 'ABC Arizona', serif;
  --font-mono: 'HAL Timezone Mono', monospace;
  --size-s: 18px;
}
```

---

## Exercise: Your own components

_optional, in your group_ – Design the building blocks you’ll reuse across your editorials once: title, lead, body text, footnote, link, quote, AI disclosure, … (→ [list of components](digital-editorial.md#exercise-2-components)). Define their sizes, colors and states (hover, active) – and use them everywhere.

---

## Session: Deciding on the design system

_Thu 03.12. | 13:00–13:30_

1. **Input** [10min] – design systems
2. **Discuss** [10min] – limitations, typefaces
3. **Choose** [10min] – between the two color options

---

## References

- [Design Manuals](https://www.are.na/jonathan-auch/graphic-design-design-manuals) – Are.na, Jonathan Auch
- [Material Design](https://m3.material.io/) – [Design tokens](https://m3.material.io/foundations/design-tokens) · [Color system](https://m3.material.io/styles/color/system/how-the-system-works) · [Color roles](https://m3.material.io/styles/color/roles) · [States](https://m3.material.io/foundations/interaction/states/overview) · [Theme Builder](https://m3.material.io/theme-builder)
- [Figma: Design Systems](https://www.figma.com/design-systems/) · [Variables](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma)
- [Atomic Design](https://atomicdesign.bradfrost.com/) – Brad Frost
- [Shadowlord](https://noeldelgado.github.io/shadowlord/) – tints & shades
- [Coolors](https://coolors.co) – color palettes
- [Wada Sanzo | A Dictionary of Color Combinations](https://sanzo-wada.dmbk.io/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Firefox Accessibility Inspector: Color vision simulation](https://firefox-source-docs.mozilla.org/devtools-user/accessibility_inspector/simulation/) · [Auditing for accessibility](https://hacks.mozilla.org/2019/10/auditing-for-accessibility-problems-with-firefox-developer-tools/) – check contrast & simulate color blindness in the browser
- [MDN: CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

---

← [README](../README.md) · [Kick-Off](kick-off.md) · [Text Work](text-work.md) · [Digital Editorial](digital-editorial.md) · **Design System** · [Critical AI Literacy](critical-ai-literacy.md) · [Research Journal](research-journal.md) · [Cheat Sheet & References](../cheat-sheet.md)
