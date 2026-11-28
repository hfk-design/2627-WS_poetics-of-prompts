# Critical AI Literacy | 01.12.

_How does AI work? And how do we work with AI?_ Whether as users of chatbots, as designers writing prompts or as developers vibe coding, we increasingly interact with large language models through text. Before we use them for our own work, we want to understand them: how they are made, what they can and can’t do, whose interests they serve – and how they change our writing, reading and designing.

Rather than aiming for efficiency, we focus on the process: _What should be automated, what should remain human – and how do we shape the way we interact with these tools?_

→ back to [Kick-Off](kick-off.md)

---

## Rules of Language

### Don’t say “the AI”.

> AI is a scientific discipline, like mathematics or biology. Because AI is a discipline, you shouldn’t say “an AI”, just like we don’t say “a biology”.
> ([Elements of AI](https://course.elementsofai.com/), as cited in [AI Myths](https://www.aimyths.org/ai-has-agency#how-to-do-things-better))

Instead, be specific: _an AI model, an AI-supported system, a large language model (LLM), an image generation model, a predictive model, machine learning, computational statistics, a computer program, an algorithm designed by humans_ – or name the actual product and company: _“I asked Le Chat (Mistral)”_.

→ Try the [terminology swap tool](https://www.aimyths.org/the-term-ai-has-a-clear-meaning#terminology-swap-tool): replace “AI” in a sentence with “computational statistics” and see what happens to the hype.

### Be critical of anthropomorphisation.

> [AI anthropomorphisation] leads to treating prediction machines as autonomous beings and hiding the agency of the ones that make them such as companies like OpenAI.
> ([Alexa Steinbrück](https://alexasteinbruck.medium.com/permaprompting-feral-ai-agents-summerschool-in-prague-july-2025-14ac61aa193e), 2025)

A model doesn’t “think”, “understand”, “know” or “want” – and it doesn’t “hallucinate” any more than it “tells the truth”: it predicts likely text. Notice when you (or the interface) talk about it like a person. The same goes for images: shiny humanoid robots and glowing blue brains mislead us about what AI-supported systems are (→ [Better Images of AI](https://betterimagesofai.org/)).

---

## Experiments

_Turing Test: Tue 01.12. | 11:15–12:00 · Continuation Story: Thu 03.12. | 10:00–10:30_

### 1. Continuation Story

_in groups of 4 | 15min_

A story written by probability. Write a story each word / sentence by a different person.

1. One person writes the first word / sentences of a story on a shared document.
2. The next person continues with the word / sentence that feels most probable to them.
3. Continue in turns until you reach the end of the paragraph.
4. Read the story out loud. What story did each of you plan to write? Why did you choose certain words?

**Bonus:** You can include an LLM in the loop that also add a word / sentence each turn.  
**Reference:** [Markov chain text generator](https://projects.haykranen.nl/markov/demo/)

### 2. Turing Test

_in pairs | 35min + 10min notes_

- **Research goal:** What gives away the machine – and what gives away the human?
- **Setup:** Sit back to back with your partner, each with a laptop. Communicate via text only, e.g. through a shared document or a messaging app.
- **Roles**
  - **Person 1** asks questions and wants to find out whether the answers come from a human or a chatbot.
  - **Person 2** answers – either in their own words, or by feeding the question into a chatbot (e.g. [Le Chat](https://chat.mistral.ai/), [Lumo](https://lumo.proton.me/guest)) and copying the answer. You can add prompts that help disguise the generated answers, e.g. _“Please misspell some words.”_ or _“Answer like a tired design student.”_
- **Rules**
  - After each answer, Person 1 guesses: human or machine?
  - A correct guess is a point for Person 1, otherwise a point for Person 2.
  - Play 5 rounds, then switch roles.
- **Notes & findings** → write them into your [research journal](research-journal.md).

**Bonus:** [AI or not?](https://sightengine.com/ai-or-not) – a quick game: is this image real or generated?  
**Reference:** [Turing’s Imitation Game](https://en.wikipedia.org/wiki/Turing_test)

---

## Input

_Tue 01.12. | 13:00–13:45 (KN)_

### How do large language models work?

- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) – 3Blue1Brown (video)
- [But how do AI images and videos actually work?](https://www.youtube.com/watch?v=iv-5mZ_9CPY) – Welch Labs for 3Blue1Brown (video)
- [Anatomy of an AI System](https://anatomyof.ai/) – Kate Crawford & Vladan Joler: the material, human and planetary costs behind one voice assistant

### AI myths

[AI Myths](https://www.aimyths.org/) collects the most common misconceptions:
[AI has agency](https://www.aimyths.org/ai-has-agency) · [AI = shiny humanoid robots](https://www.aimyths.org/ai-equals-shiny-humanoid-robots) · [Superintelligence is coming soon](https://www.aimyths.org/superintelligence-is-coming-soon) · [The term AI has a clear meaning](https://www.aimyths.org/the-term-ai-has-a-clear-meaning) · [Ethics guidelines will save us](https://www.aimyths.org/ethics-guidelines-will-save-us) · [We can’t regulate AI](https://www.aimyths.org/we-cant-regulate-ai) · [AI can be objective/unbiased](https://www.aimyths.org/ai-can-be-objective-or-unbiased) · [AI can solve any problem](https://www.aimyths.org/ai-can-solve-any-problem)

### AI traps for designers

[AI Traps](https://rasagy.in/ai-traps/) by Rasagy is “a hazard index for designing with AI” – sixteen ways in which designing with AI affects the output, the designer and design as a practice:

| Layer              | Damages …     | Traps                                                                                     |
| ------------------ | ------------- | ----------------------------------------------------------------------------------------- |
| Output risks       | the artifact  | Aesthetic homogenisation · Context collapse · Data hallucination                          |
| Process distortion | the project   | Anchoring · Satisficing · Prompt fixation · Speed–quality confusion                       |
| Overtrust          | your judgment | Competence illusion · Automation bias · The “looks right” trap · Sycophantic confirmation |
| Deskilling         | you           | Cognitive surrender · Skill atrophy · Creative learned helplessness                       |
| Accountability     | the field     | The black box excuse · Attribution erosion                                                |

→ see also: [Why Your AI Keeps Building the Same Purple Gradient Website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website)

### Process & criteria

> “Generative models deliver the statistical average. We deviate from it.”

In [On process, criteria and generative AI](https://letterror.com/ai), LettError argues that we develop our criteria – _when and why is something good enough?_ – through the process of making. If a tool skips the process, it also skips the criteria: we can no longer judge the outcome. And what education fails to pass on can hardly be reconstructed later by looking at artefacts.

### Centaurs & reverse centaurs

Cory Doctorow distinguishes between a _centaur_ – a human assisted by a machine – and a _reverse centaur_ – a human serving as an appendage to a machine, like a delivery driver whose van “uses the driver up”. Most AI products, he argues, are built to create reverse centaurs. _Ask of every tool: who does it work **for**, and who does it work **on**?_
→ [The Reverse-Centaur’s Guide to Criticizing AI](https://pluralistic.net/2025/12/05/pop-that-bubble/) (lecture, 2025)

### Problem dimensions

- **Environment** – energy and water consumption of training and use
- **Copyright** – training on authors’ works without consent; who owns generated output?
- **Labour** – underpaid clickwork for labelling and filtering; pressure on creative professions
- **Bias** – racism, sexism, stereotypes in training data and output
- **Power** – monopolies, platform and surveillance capitalism, and the politics of tech companies
- **Learning** – productivity vs. motivation, critical thinking and deskilling

### Use of AI in this course

- **Weeks #1–3 are AI-free** for design and code. Learn the basics first – you can only evaluate generated code if you can read and understand it.
- **We focus on the learning process, not on economic efficiency.**
- **Use LLMs as a mentor, not as an agent** – ask for explanations, not solutions (→ [prompt ideas](../cheat-sheet.md#prompt-ideas)).
- **We don’t debug AI-generated code.** Keep it so simple that you still understand it.
- **Have a vision before you start prompting.** Don’t make it look like ChatGPT.
- **Document, reflect and disclose your use of AI** → [research journal](research-journal.md).

On **Tue 08.12.** we’ll discuss and agree on shared guidelines together with Lukas, based on your group’s [first position](research-journal.md#exercise-a-first-position).

---

## Exercise: AI Traps & AI Myths

_Tue 01.12. | 14:15–15:00 | in small groups of 2–3_

1. **Read** [20min] – each group takes one layer of the [AI Traps](https://rasagy.in/ai-traps/) (see [table](#ai-traps-for-designers)) or two [AI Myths](#ai-myths).
   - _What does the trap / myth mean – in your own words?_
   - _Where have you experienced it yourself – in design, coding, writing or studying?_
   - _How could you avoid it in our project?_
2. **Share** [15min] – explain your traps / myths to the others in 2min, with one example.
3. **Back to your position** [10min] – add, change or cross out one point in your group’s [first position](research-journal.md#exercise-a-first-position).

---

## Deep-Dive: Demystifying AI

_Optional – for a longer session or later in the semester (approx. 90min + presentations)_

- **Research goal:** Gain a critical understanding of a topic – and of how AI tools affect research itself.
- **Setup:** In pairs. First solitary research, then discussion.
- **Roles**
  - **Person 1** researches **with AI tools only**, e.g. a chatbot in study mode or [Consensus](https://consensus.app/).
  - **Person 2** researches **without any AI tools**, e.g. with [DuckDuckGo](https://duckduckgo.com/) (AI summaries disabled), library, documentation, the references below.
- **Steps**
  1. **Choose a topic** from the list below and formulate a research question [5min].
  2. **Solitary research** [30min] – collect notes, sources, screenshots, chat protocols.
  3. **Discussion** [20min] – Share your research. Be each other’s devil’s advocate: _What is your source? Do you really understand what you are explaining?_
  4. **Reflection** [10min] – _How did researching with chatbots & summaries differ from researching without them?_
  5. **Glossary & presentation** [25min] – write 3–5 glossary entries together and prepare a 5min presentation.

### Topics

| #   | Topic                                 | Starting points                                                                                                                                                                                                                                                   |
| --- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | How do LLMs work?                     | [LLMs explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs), [Machine Learning Explained in 100 Seconds](https://www.youtube.com/watch?v=PeMlggyqz0Y)                                                                                                   |
| 2   | How do image generators work?         | [How AI images and videos work](https://www.youtube.com/watch?v=iv-5mZ_9CPY), [Learning to See](https://www.memo.tv/works/learning-to-see/) – Memo Akten                                                                                                          |
| 3   | Training data & bias                  | [Data Feminism](https://direct.mit.edu/books/book/4660/Data-Feminism), [Queersplaining AI](https://eu.boell.org/en/2024/05/28/queersplaining-ai), [AI can be objective/unbiased](https://www.aimyths.org/ai-can-be-objective-or-unbiased)                         |
| 4   | Copyright & authorship                | [Shield Font](https://shieldfont.org/), [Reverse-Centaur’s Guide](https://pluralistic.net/2025/12/05/pop-that-bubble/) (section on copyright)                                                                                                                     |
| 5   | Environment & material costs          | [Anatomy of an AI System](https://anatomyof.ai/), [How to Build a Low-tech Website?](https://solar.lowtechmagazine.com/2018/09/how-to-build-a-low-tech-website/)                                                                                                  |
| 6   | Labour, deskilling & reverse centaurs | [Reverse-Centaur’s Guide](https://pluralistic.net/2025/12/05/pop-that-bubble/), [AI Traps: Deskilling](https://rasagy.in/ai-traps/), [Five Years of Captured Captchas](http://five.yearsofcapturedcapt.ch/as)                                                     |
| 7   | AI myths (pick 2)                     | [AI Myths](https://www.aimyths.org/), [Better Images of AI](https://betterimagesofai.org/)                                                                                                                                                                        |
| 8   | AI traps for designers (pick 1 layer) | [AI Traps](https://rasagy.in/ai-traps/), [On process, criteria and generative AI](https://letterror.com/ai)                                                                                                                                                       |
| 9   | A short history of AI literature      | [AI-Labkit](https://ai-labkit.de/), [Handout AI-Writing-Lab](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Handout_AI-Writing-Lab.pdf) (ch. 3)                                                                                                 |
| 10  | Learning & thinking with AI           | [ChatGPT May Be Eroding Critical Thinking Skills](https://time.com/7295195/ai-chatgpt-google-learning-school/), [Gen AI Makes People More Productive and Less Motivated](https://hbr.org/2025/05/research-gen-ai-makes-people-more-productive-and-less-motivated) |

### Glossary entries

_Optional:_ the glossary can become material for an **AI glossary in the magazine**. Use this format:

```md
**Token**
A token is a small unit of text – a word, part of a word or a punctuation mark – that a
language model reads and predicts. …
Not to be confused with: …
Sources: [Title](link), …
Made: without AI / with AI (which tool, for what)
```

**Questions for your presentation:**

- _What did you find out? What surprised you?_
- _Which myth or misconception did you come across?_
- _How did researching with / without AI tools differ? Which sources did the chatbot use – and did they exist?_

---

## Writing Experiments

_Optional – approx. 60min_ – How were our texts made?

Many of our magazine texts were written with exercises from the [AI-Labkit](https://ai-labkit.de/) of the Literaturinstitut Hildesheim. Try one of them yourself – alone or in pairs – to understand the writing process of the texts you’ll be designing. Copy your results into a separate text document and keep editing there.

1. **Starter** – Ask an LLM for a poem by specific criteria, e.g. _“Write me an exhausted poem about jellyfish that ends with the view from a space station.”_ Continue writing yourself: _What interests you about the poem? What’s missing? Use one generated line as the first line of your own poem._
2. **Mixing** – Ask the model to mix two existing texts – or to write the _opposite_ of a poem. What is the opposite of “Shall I compare thee to a summer’s day?”
3. **Rewriting** – Let an LLM turn an everyday text into poetry: a package insert, an imprint, terms & conditions, an angry internet comment.
4. **Overwhelming the machine** – Write a short poem that would be hard to translate: rhythm, sound, puns, ambiguity, idioms. Then put it through a translation tool. _What was recognized? What got lost?_
5. **Translation chain** – Translate a text through at least 5 languages (e.g. with DeepL) and only then back into the original. _Can you still recognize it? What did it become?_
6. **Construction kit poetry** – Generate text by rules instead of probabilities, e.g. with the [plauder.app](https://plauder.app) by Gregor Weichbrodt or the [Automatengedichtautomat](https://www.hannesbajohr.de/automatengedichtautomat/) by Hannes Bajohr. Compare: _how is this different from prompting?_

→ All exercises: [Schreibaufgaben AI-Writing-Lab](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Schreibaufgaben_AI-Writing-Lab.pdf) (PDF, DE)

**Reflection** – read your results to each other:

- **Process:** _How did writing feel? Intuitive or tedious, helpful or obstructive, faster or slower?_
- **Text:** _What do you notice about the results? Which words, register and images are used? Does it remind you of an author you know?_
- **Revision:** _Which parts would you rewrite? Could the weak spots become a stylistic device?_
- **Context:** _Did you notice biases or stereotypes? Where do you see opportunities, where limitations?_

---

## Outlook: Using AI after week #4

_From week #4, AI support is allowed. How do we use it in a good way?_  
Here are some tips and some experimental exercises you could try out:

### Tips & Tricks

_→ see [Cheat Sheet](../cheat-sheet.md#using-llms) for more tips_

- **System prompts & specific prompts** – Give the model a role that supports your learning, e.g. a mentor who only asks questions, or a grumpy chatbot who doesn’t want to work.

### Experimental Exercises

_Here are some more experimental exercises, check out the workshop [Co-Creation with AI](https://auspicious-team-8fb.notion.site/KABK-Towards-Co-Creation-2e56816dc4818000aa32cd8b1cd0d96d) for more._

- **Describe again** – Give the description of your publication from the [describing exercise](digital-editorial.md#exercise-1-describing-publications) to an LLM and let it code the page. Compare it to your partner’s sketch and the original. _What is the difference between a human’s and a model’s interpretation?_
- **Forms of collaboration** – What kind of co-creation are you aiming for? And what communication are we getting by default by different chatbots? Try out some unproductive communication constraints, e.g. by using it as a system prompt:
  - _Design only through misunderstanding_ – misinterpret prompts on purpose, don’t correct them immediately.
  - _Say less than you want_ – all descriptions must be incomplete or deliberately vague.
  - _Antagonistic turn_ – oppose the current direction without proposing an alternative.
  - _Socratic dialogue_ – formulate directions only as “why” and “what if” questions.
  - _Introduce friction_ – by discomfort, time delay or being non-positive (→ [Designing Friction](https://designingfriction.com/)).
  - _Yes, and_ – always add something to the original direction.
  - _Make up your own constraint._

---

## References

**Critical AI literacy**

- [AI Myths](https://www.aimyths.org/)
- [AI Traps – A hazard index for designing with AI](https://rasagy.in/ai-traps/) – Rasagy
- [Anatomy of an AI System](https://anatomyof.ai/) – Kate Crawford & Vladan Joler: the material, human and planetary costs behind one voice assistant
- [On process, criteria and generative AI](https://letterror.com/ai) – LettError
- [The Reverse-Centaur’s Guide to Criticizing AI](https://pluralistic.net/2025/12/05/pop-that-bubble/) – Cory Doctorow (lecture, 2025); book: _The Reverse Centaur’s Guide to Life After AI_, Farrar, Straus and Giroux 2026
- [Emotional Glossary of Creative AI](https://slideslive.com/38994391/emotional-glossary-of-creative-al) – Alexa Steinbrück
- [Better Images of AI](https://betterimagesofai.org/)
- [Deconstructing AI Narratives](https://www.youtube.com/watch?v=OwbFj65yPNc) – Hanna Barakat, Slow AI Festival
- [Elements of AI](https://course.elementsofai.com/) – free online course
- [KITeGG – Integrating AI in design education](https://llp.kitegg.de/showcase)
- [Reclaiming the process](https://aid-lab.hfg-gmuend.de/articles/reclaiming-the-process/) – AID Lab, HfG Schwäbisch Gmünd (2025)

**Documentary**

- [Ghost in the Machine](https://notaidoc.com/) – Valerie Veatch (2026): traces artificial intelligence back to eugenics-era statistics and asks who really benefits from the AI boom. → [Trailer](https://www.youtube.com/watch?v=SdtcBRFqCGI)

**Books**

- Catherine D’Ignazio, Lauren F. Klein: [_Data Feminism_](https://direct.mit.edu/books/book/4660/Data-Feminism). MIT Press 2020.
- Cathy O’Neil: _Weapons of Math Destruction_. Crown 2016.
- Kate Crawford: _Atlas of AI_. Yale University Press 2021.
- Cory Doctorow: _The Reverse Centaur’s Guide to Life After AI_. Farrar, Straus and Giroux 2026.
- Jude Browne, Stephen Cave, Eleanor Drage, Kerry McInerney (eds.): _Feminist AI_. Oxford University Press 2024.
- Rainer Mühlhoff: [_Künstliche Intelligenz und der neue Faschismus_](https://www.reclam.de/produktdetail/kuenstliche-intelligenz-und-der-neue-faschismus-9783150146668). Reclam 2025.
- Claudia Hamm (ed.): _Automatensprache_. Akzente 06/24, Hanser.

**AI & writing**

- [AI-Labkit](https://ai-labkit.de/) – Literaturinstitut Hildesheim
- [Handout AI-Writing-Lab](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Handout_AI-Writing-Lab.pdf) – Jenifer Becker (PDF, DE)
- [Schreibaufgaben AI-Writing-Lab](https://ai-labkit.de/wp-content/themes/ailabkitrebrand/downloads/Schreibaufgaben_AI-Writing-Lab.pdf) – writing exercises (PDF, DE)
- [The Limits of Artificially Intelligent Poetry](https://clereviewofbooks.com/lillian-yvonne-bertram-a-black-story/) – on Lillian-Yvonne Bertram, Cleveland Review of Books

**Research**

- [ChatGPT May Be Eroding Critical Thinking Skills](https://time.com/7295195/ai-chatgpt-google-learning-school/) – Time
- [Gen AI Makes People More Productive and Less Motivated](https://hbr.org/2025/05/research-gen-ai-makes-people-more-productive-and-less-motivated) – Harvard Business Review
- [Why Your AI Keeps Building the Same Purple Gradient Website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website)
- [Software Developers Say AI Is Rotting Their Brains](https://archive.ph/2vjJm)
- [The Turing Test](https://plato.stanford.edu/entries/turing-test/) – Stanford Encyclopedia of Philosophy
- [Introducing the AI Mirror Test](https://www.theverge.com/23604075/ai-chatbots-bing-chatgpt-intelligent-sentient-mirror-test) – The Verge

**Art & design**

- [Prompt Battle](https://promptbattle.com/)
- [Learning to See](https://www.memo.tv/works/learning-to-see/) – Memo Akten
- [Using ChatGPT to implement Sol LeWitt’s Wall Drawings](https://www.amygoodchild.com/blog/chatgpt-sol-lewitt-wall-drawings) – Amy Goodchild
- [Playing Telephone with ChatGPT and DALL-E](https://blog.dagworks.io/p/playing-telephone-with-chatgpt-and)
- [Shield Font](https://shieldfont.org/) – an open-source typeface that protects written work by poisoning unauthorized AI training datasets

---

← [README](../README.md) · [Kick-Off](kick-off.md) · [Text Work](text-work.md) · [Digital Editorial](digital-editorial.md) · **Critical AI Literacy** · [Research Journal](research-journal.md) · [Cheat Sheet & References](../cheat-sheet.md)
