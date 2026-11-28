# Critical AI Literacy | 01.12.

_How does AI work – and how do we work with it?_ Before we use language models, we want to understand how they are made, whose interests they serve and how they change our writing and designing. Not efficiency, but process: _What should be automated – and what should remain ours?_

→ back to [Kick-Off](kick-off.md)

---

## Rules of Language

### Don’t say “the AI”.

> AI is a scientific discipline, like mathematics or biology. Because AI is a discipline, you shouldn’t say “an AI”, just like we don’t say “a biology”.
> ([Elements of AI](https://course.elementsofai.com/), via [AI Myths](https://www.aimyths.org/ai-has-agency#how-to-do-things-better))

Be specific: _a large language model, an image generation model, an AI-supported system_ – or name product and company: _“I asked Le Chat (Mistral)”_. → Try the [terminology swap tool](https://www.aimyths.org/the-term-ai-has-a-clear-meaning#terminology-swap-tool).

### Be critical of anthropomorphisation.

> [AI anthropomorphisation] leads to treating prediction machines as autonomous beings and hiding the agency of the ones that make them such as companies like OpenAI.
> ([Alexa Steinbrück](https://alexasteinbruck.medium.com/permaprompting-feral-ai-agents-summerschool-in-prague-july-2025-14ac61aa193e), 2025)

A model doesn’t “think” or “know” – it predicts likely text. Same for images: no humanoid robots and glowing brains (→ [Better Images of AI](https://betterimagesofai.org/)).

---

## Experiments

### 1. Continuation Story

_Thu 03.12. | in groups of 4 | 15min_ – a story written by probability.

1. One person writes the first word / sentence in a shared document.
2. The next continues with what feels most probable – and so on.
3. Read it out loud: _What did each of you plan? Why these words?_

**Bonus:** add an LLM to the loop. → [Markov chain text generator](https://projects.haykranen.nl/markov/demo/)

### 2. Turing Test

_Tue 01.12. | in pairs, back to back | 35min + 10min notes_

- **Person 1** asks questions and guesses: human or machine?
- **Person 2** answers – in their own words or via a chatbot (e.g. [Le Chat](https://chat.mistral.ai/), [Lumo](https://lumo.proton.me/guest)), disguised if you like: _“Answer like a tired design student.”_
- 5 rounds, then switch. Notes → [research journal](research-journal.md).

**Bonus:** [AI or not?](https://sightengine.com/ai-or-not) · **Reference:** [Turing’s Imitation Game](https://en.wikipedia.org/wiki/Turing_test)

---

## Input

_Tue 01.12. | 14:15–15:00 · short input on LLMs: Thu 03.12. | 10:30–11:00_

### How do large language models work?

- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&index=10) – 3Blue1Brown
- [Conditions for Emotions](https://liutingchun.com/workshops/conditions-for-emotions/) – Ting-Chun Liu: tokens & small language models on your own laptop
- [How LLMs Actually Generate Text](https://www.youtube.com/watch?v=NKnZYvZA7w4) – LearnThatStack: transformers
- [But how do AI images and videos actually work?](https://www.youtube.com/watch?v=iv-5mZ_9CPY) – Welch Labs
- [Anatomy of an AI System](https://anatomyof.ai/) – Kate Crawford & Vladan Joler

### AI myths

[AI has agency](https://www.aimyths.org/ai-has-agency) · [AI = shiny humanoid robots](https://www.aimyths.org/ai-equals-shiny-humanoid-robots) · [Superintelligence is coming soon](https://www.aimyths.org/superintelligence-is-coming-soon) · [The term AI has a clear meaning](https://www.aimyths.org/the-term-ai-has-a-clear-meaning) · [Ethics guidelines will save us](https://www.aimyths.org/ethics-guidelines-will-save-us) · [We can’t regulate AI](https://www.aimyths.org/we-cant-regulate-ai) · [AI can be objective/unbiased](https://www.aimyths.org/ai-can-be-objective-or-unbiased) · [AI can solve any problem](https://www.aimyths.org/ai-can-solve-any-problem) – [AI Myths](https://www.aimyths.org/)

### AI traps for designers

[AI Traps](https://rasagy.in/ai-traps/) – “a hazard index for designing with AI” by Rasagy:

| Layer              | Damages …     | Traps                                                                                     |
| ------------------ | ------------- | ----------------------------------------------------------------------------------------- |
| Output risks       | the artifact  | Aesthetic homogenisation · Context collapse · Data hallucination                          |
| Process distortion | the project   | Anchoring · Satisficing · Prompt fixation · Speed–quality confusion                       |
| Overtrust          | your judgment | Competence illusion · Automation bias · The “looks right” trap · Sycophantic confirmation |
| Deskilling         | you           | Cognitive surrender · Skill atrophy · Creative learned helplessness                       |
| Accountability     | the field     | The black box excuse · Attribution erosion                                                |

→ [Why Your AI Keeps Building the Same Purple Gradient Website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website)

### Process & criteria

We develop our criteria – _when is something good enough?_ – by making. Skip the process, and you skip the criteria. → [On process, criteria and generative AI](https://letterror.com/ai) – LettError

### Centaurs & reverse centaurs

A _centaur_ is a human assisted by a machine; a _reverse centaur_ is a human serving a machine. _Who does a tool work **for** – and **on**?_ → [The Reverse-Centaur’s Guide to Criticizing AI](https://pluralistic.net/2025/12/05/pop-that-bubble/) – Cory Doctorow

### Problem dimensions

Environment · copyright · labour · bias · power · learning

### Use of AI in this course

- **Weeks #1–3 are AI-free** for design and code – learn the basics first.
- **Learning process over efficiency.**
- **LLMs as mentor, not agent** – ask for explanations (→ [prompt ideas](../cheat-sheet.md#prompt-ideas)).
- **Keep it simple enough to understand.** We don’t debug generated code.
- **Vision before prompting.**
- **Document & disclose** → [research journal](research-journal.md)

Shared guidelines with Lukas on Tue 08.12., based on your [first position](research-journal.md#exercise-a-first-position).

---

## Exercise: AI Traps & AI Myths

_Tue 01.12. | 15:30–16:10 | groups of 2–3_

1. **Research** [20min] – one of the [AI Traps](#ai-traps-for-designers) or [AI Myths](#ai-myths), a topic from the [deep-dive](#deep-dive-demystifying-ai) or a reference from the [input](#input): _What is it about – in your own words? Where do you see it in your own work, studies or everyday life?_
2. **Share** [20min] – 2min per group, with an example. Take notes for your [first position](research-journal.md#exercise-a-first-position).

---

## Deep-Dive: Demystifying AI

_Optional – approx. 90min_ – in pairs: **person 1** researches with AI tools only (e.g. study mode, [Consensus](https://consensus.app/)), **person 2** without (e.g. [DuckDuckGo](https://duckduckgo.com/), library). Research [30min] → discuss [20min] → reflect: _How did it differ?_ → glossary & 5min presentation.

| #   | Topic                                 | Starting points                                                                                                                                                                                                                                                   |
| --- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | How do LLMs work?                     | [LLMs explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs), [Machine Learning Explained in 100 Seconds](https://www.youtube.com/watch?v=PeMlggyqz0Y)                                                                                                   |
| 2   | How do image generators work?         | [How AI images and videos work](https://www.youtube.com/watch?v=iv-5mZ_9CPY), [Learning to See](https://www.memo.tv/works/learning-to-see/) – Memo Akten                                                                                                          |
| 3   | Training data & bias                  | [Data Feminism](https://direct.mit.edu/books/book/4660/Data-Feminism), [Queersplaining AI](https://eu.boell.org/en/2024/05/28/queersplaining-ai), [AI can be objective/unbiased](https://www.aimyths.org/ai-can-be-objective-or-unbiased)                         |
| 4   | Copyright & authorship                | [Shield Font](https://shieldfont.org/), [Reverse-Centaur’s Guide](https://pluralistic.net/2025/12/05/pop-that-bubble/)                                                                                                                                            |
| 5   | Environment & material costs          | [Anatomy of an AI System](https://anatomyof.ai/), [How to Build a Low-tech Website?](https://solar.lowtechmagazine.com/2018/09/how-to-build-a-low-tech-website/)                                                                                                  |
| 6   | Labour, deskilling & reverse centaurs | [Reverse-Centaur’s Guide](https://pluralistic.net/2025/12/05/pop-that-bubble/), [AI Traps: Deskilling](https://rasagy.in/ai-traps/), [Five Years of Captured Captchas](http://five.yearsofcapturedcapt.ch/as)                                                     |
| 7   | AI myths (pick 2)                     | [AI Myths](https://www.aimyths.org/), [Better Images of AI](https://betterimagesofai.org/)                                                                                                                                                                        |
| 8   | AI traps for designers (pick 1 layer) | [AI Traps](https://rasagy.in/ai-traps/), [On process, criteria and generative AI](https://letterror.com/ai)                                                                                                                                                       |
| 9   | A short history of AI literature      | [AI-Labkit](https://ai-labkit.de/), [Handout AI-Writing-Lab](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Handout_AI-Writing-Lab.pdf) (ch. 3)                                                                                                 |
| 10  | Learning & thinking with AI           | [ChatGPT May Be Eroding Critical Thinking Skills](https://time.com/7295195/ai-chatgpt-google-learning-school/), [Gen AI Makes People More Productive and Less Motivated](https://hbr.org/2025/05/research-gen-ai-makes-people-more-productive-and-less-motivated) |

### Glossary entries

_Optional_ – material for an AI glossary in the magazine:

```md
**Token**
A small unit of text that a language model reads and predicts. …
Sources: [Title](link), …
Made: without AI / with AI (which tool, for what)
```

---

## Writing Experiments

_Optional – approx. 60min_ – try exercises from the [AI-Labkit](https://ai-labkit.de/), where many of our texts were written:

1. **Starter** – ask for a poem by odd criteria, then continue it yourself.
2. **Mixing** – mix two texts, or write the _opposite_ of a poem.
3. **Rewriting** – turn terms & conditions or a package insert into poetry.
4. **Overwhelming the machine** – translate a pun-heavy poem. _What got lost?_
5. **Translation chain** – through 5 languages and back.
6. **Construction kit poetry** – rules instead of probabilities: [plauder.app](https://plauder.app), [Automatengedichtautomat](https://www.hannesbajohr.de/automatengedichtautomat/).

→ [Schreibaufgaben AI-Writing-Lab](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Schreibaufgaben_AI-Writing-Lab.pdf) (PDF, DE) · _Reflect: How did writing feel? What do you notice in the text? What would you rewrite?_

---

## Outlook: Using AI after week #4

- **Tips** → [Cheat Sheet: Using LLMs](../cheat-sheet.md#using-llms) – e.g. a system prompt that makes the model a mentor, or a grumpy chatbot.
- **Describe again** – give your [publication description](digital-editorial.md#exercise-1-describing-publications) to an LLM and compare its code with your partner’s sketch.
- **Forms of collaboration** – try unproductive constraints as a system prompt: design through misunderstanding · say less than you want · antagonistic turn · Socratic dialogue · introduce friction (→ [Designing Friction](https://designingfriction.com/)) · yes, and … → more in [Co-Creation with AI](https://auspicious-team-8fb.notion.site/KABK-Towards-Co-Creation-2e56816dc4818000aa32cd8b1cd0d96d)

---

## References

**Critical AI literacy**

- [AI Myths](https://www.aimyths.org/) · [AI Traps](https://rasagy.in/ai-traps/) – Rasagy · [Better Images of AI](https://betterimagesofai.org/)
- [Anatomy of an AI System](https://anatomyof.ai/) – Kate Crawford & Vladan Joler
- [On process, criteria and generative AI](https://letterror.com/ai) – LettError
- [The Reverse-Centaur’s Guide to Criticizing AI](https://pluralistic.net/2025/12/05/pop-that-bubble/) – Cory Doctorow
- [Emotional Glossary of Creative AI](https://slideslive.com/38994391/emotional-glossary-of-creative-al) – Alexa Steinbrück
- [Deconstructing AI Narratives](https://www.youtube.com/watch?v=OwbFj65yPNc) – Hanna Barakat
- [Elements of AI](https://course.elementsofai.com/) – free online course
- [KITeGG](https://llp.kitegg.de/showcase) · [Reclaiming the process](https://aid-lab.hfg-gmuend.de/articles/reclaiming-the-process/) – AID Lab, HfG Schwäbisch Gmünd
- [Ghost in the Machine](https://notaidoc.com/) – documentary, Valerie Veatch (2026) → [Trailer](https://www.youtube.com/watch?v=SdtcBRFqCGI)

**Books**

- Catherine D’Ignazio, Lauren F. Klein: [_Data Feminism_](https://direct.mit.edu/books/book/4660/Data-Feminism). MIT Press 2020.
- Cathy O’Neil: _Weapons of Math Destruction_. Crown 2016.
- Kate Crawford: _Atlas of AI_. Yale University Press 2021.
- Cory Doctorow: _The Reverse Centaur’s Guide to Life After AI_. FSG 2026.
- Jude Browne et al. (eds.): _Feminist AI_. Oxford University Press 2024.
- Rainer Mühlhoff: [_Künstliche Intelligenz und der neue Faschismus_](https://www.reclam.de/produktdetail/kuenstliche-intelligenz-und-der-neue-faschismus-9783150146668). Reclam 2025.
- Claudia Hamm (ed.): _Automatensprache_. Akzente 06/24, Hanser.

**AI & writing**

- [AI-Labkit](https://ai-labkit.de/) · [Handout](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Handout_AI-Writing-Lab.pdf) · [Schreibaufgaben](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Schreibaufgaben_AI-Writing-Lab.pdf) – Literaturinstitut Hildesheim
- [The Limits of Artificially Intelligent Poetry](https://clereviewofbooks.com/lillian-yvonne-bertram-a-black-story/) – Cleveland Review of Books

**Research**

- [ChatGPT May Be Eroding Critical Thinking Skills](https://time.com/7295195/ai-chatgpt-google-learning-school/) – Time
- [Gen AI Makes People More Productive and Less Motivated](https://hbr.org/2025/05/research-gen-ai-makes-people-more-productive-and-less-motivated) – HBR
- [Why Your AI Keeps Building the Same Purple Gradient Website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website)
- [Software Developers Say AI Is Rotting Their Brains](https://archive.ph/2vjJm)
- [The Turing Test](https://plato.stanford.edu/entries/turing-test/) – Stanford Encyclopedia of Philosophy
- [Introducing the AI Mirror Test](https://www.theverge.com/23604075/ai-chatbots-bing-chatgpt-intelligent-sentient-mirror-test) – The Verge

**Art & design**

- [Prompt Battle](https://promptbattle.com/) · [Learning to See](https://www.memo.tv/works/learning-to-see/) – Memo Akten
- [Using ChatGPT to implement Sol LeWitt’s Wall Drawings](https://www.amygoodchild.com/blog/chatgpt-sol-lewitt-wall-drawings) – Amy Goodchild
- [Playing Telephone with ChatGPT and DALL-E](https://blog.dagworks.io/p/playing-telephone-with-chatgpt-and)
- [Shield Font](https://shieldfont.org/) – protects text against AI training

---

← [README](../README.md) · [Kick-Off](kick-off.md) · [Text Work](text-work.md) · [Digital Editorial](digital-editorial.md) · [Design System](design-system.md) · **Critical AI Literacy** · [Research Journal](research-journal.md) · [Cheat Sheet & References](../cheat-sheet.md)
