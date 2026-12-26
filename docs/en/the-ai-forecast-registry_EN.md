# The AI Forecast Registry

> **"A forecast becomes a record only if it was written down before anyone knew the answer."**

---

# Prologue: On 22 March 2023, six months were demanded

On 22 March 2023, an open letter appeared.

It was written by the Future of Life Institute (FLI), a non-profit organisation based in the United States. Its title was "Pause Giant AI Experiments." Its demand fits in a single sentence.

> Therefore, we call on all AI labs to immediately pause for at least 6 months the training of AI systems more powerful than GPT-4.

GPT-4 had been released eight days before the letter. "Training" is the process of giving an AI its capabilities by having it process vast quantities of text; stop that process and no stronger system comes into being. The letter asked developers everywhere to stop it simultaneously, for six months.

More than thirty thousand people signed. Leading AI researchers, company executives, well-known authors. Newspapers around the world put it in their headlines.

There is one question. **Did those six months come?**

This book does not answer it. The answer was written by FLI itself, exactly one year later, on 22 March 2024.

> Over the last 12 months developers of the most advanced systems have revealed beyond all doubt that their primary commitment is to speed and their own competitive advantage.

The party that made the demand wrote, a year later, in its own words, that the demand had not been met. This is the shape of what this registry records. Someone forecasts something, or demands something; time passes; and **what did that same person say afterwards?** Between those two moments, no verdict of the recorder ever intervenes.

---

## Why this registry exists

Forecasts about AI appear weekly.

"It will surpass humans in 2027." "Half of all jobs will be gone by 2030." "The bubble bursts next year." "This approach is a dead end." The speakers carry weight, the coverage is loud, and within months nobody remembers — because the next forecast has arrived.

That forecasts are forgotten is not itself the problem. The problem is that **when a forecast is forgotten, no record exists of whether it proved right, proved wrong, or was ever in a shape where right and wrong could be determined at all.**

Consider two statements.

- "AI will become a serious danger to humanity."
- "Governments should reach an international agreement on AI by the end of 2026."

The first does not say how long one must wait before calling it right or wrong. The second has a deadline. Once 31 December 2026 has passed, anyone can check whether such an agreement exists.

The difference is not in the quality of the content. It is a difference **of form**. And that difference is decisive when the time comes to look back. A forecast without a deadline can always be met with "it is too early to say." A forecast with a deadline will, eventually, have an answer.

This book is a registry that records forecasts about AI from the standpoint of that form.

## What this book gives the reader

Three things.

**First, rows.** Who said what, and when. The words are recorded in their original language, with the sentence before and the sentence after, and the URL of the source. Translations, where provided, are kept in a separate field and are never treated as quotations.

**Second, form.** Does the forecast carry a deadline? What is it about? What magnitude does it assert? What would have to happen for it to be called correct? These four are described separately from whether the content is right. This book calls them **the Four Requisites**. They are defined in Chapter 1.

**Third, outcome.** But the outcomes this book writes are of two kinds only. **What the forecaster themselves said afterwards about their own forecast.** And **what a primary source states as fact.** A recorder's verdict — "correct," "wrong" — appears nowhere in this book.

That third constraint defines the character of the book.

Of the FLI letter, this book does not write "the pause did not happen." It writes that FLI itself, one year later, stated that developers' primary commitment had been to speed. Of Gary Marcus, a researcher who forecast in March 2024 that no groundbreaking GPT would appear that year, this book does not write "he was right." It writes that Marcus himself wrote, in January 2025: "Last March I predicted that it wouldn't arrive in 2024. It didn't."

The verdict belongs to the reader. This book arranges things so that a verdict is possible.

## How this registry is operated

This book has a property most books do not. **It never finishes.** Forecasts keep appearing; deadlines keep arriving; the registry keeps growing.

For that reason the following rules apply.

**Append-only.** A row, once recorded, is never deleted and never rewritten. When an error is found, the correction is appended as a new row and the original stays where it is.

**Registration and outcome are separate records.** This book is published on GitHub, where every change to a document is recorded as a "commit" that anyone can inspect afterwards. By separating the commit that registers a forecast from the commit that appends its outcome, **the fact that the forecast was recorded before the outcome was known** becomes verifiable by a third party.

**Every commit carries a signature.** A PGP signature establishes, in a form that cannot be forged after the fact, who made each change.

**Every row is marked pre- or post-resolution.** Was the outcome already settled at the moment the row entered this registry, or not? The registry begins in March 2023; the first edition appears in September 2026. Many early rows are therefore recorded after their outcomes were known. **This is not concealed.** Rows written in retrospect are marked "post-resolution"; rows registered after publication and still awaiting their outcome are marked "pre-resolution."

Without that distinction, this book would be indistinguishable from a book written in hindsight. Anyone can write in hindsight. The value of this registry lies in **the accumulation, over time, of rows that were inscribed before the outcome was known.**

**The author is the only person who writes to this registry.** The book is published in the open, but being public and being writable by anyone are different things. Raising a row, appending an outcome, issuing a correction — all are done by the author alone. Every commit carries the author's signature, and unsigned changes never enter the history. What readers can do is verify the registry, report errors, and point to the location of primary sources. Whether and when a source becomes a row is decided by the author after direct verification. **The discipline of this registry is preserved by there being a single writer.**

**It is also published in machine-readable form.** The registry is available as `data/registry.json` (canonical) and `data/registry.csv` (derived) in the same repository. This book's sibling volume, *The China AI Registry*, examined the filing list of generative-AI services published by the Chinese authorities and observed that the list was comprehensive but not machine-readable. This book turns that observation on itself, and publishes in a form readers can recount for themselves.

## What is in scope, and what is not

**In scope: public statements.** Only material whose primary location can be shown — a document, a recorded talk, congressional testimony, a signed article, a post by the speaker. Where third-party reporting is the only location available, the row is recorded and marked secondary.

**In scope: statements about the future state of AI.** Capability, danger, adoption, regulation, economic effect, rate of development — anything unsettled at the moment of speaking.

**No selection by stance.** Forecasts warning of danger, forecasts arguing safety, and forecasts arguing that a capability is nowhere near arriving are all admitted on identical criteria. A registry that admits only one side is an argument. This book is not an argument.

**Out of scope: forecasts made before 22 March 2023.** This is a design choice, and it has a cost. Important forecasts exist before that date. But without an origin the registry cannot begin, and this book chose that letter. The reason: the letter carried **a deadline (six months), a subject (training of systems more powerful than GPT-4), a magnitude (all labs), and a resolution condition (whether training stopped)** — all four requisites. And the party that made it wrote its outcome one year later. As a first row, no better shape exists.

**Out of scope: adjudicating forecasts that have no deadline.** A statement of the form "the probability that AI causes human extinction is 10 to 20 per cent" is recorded. Whether it proved right cannot be determined within the period this registry covers. This book records it as a statement lacking a resolution condition, and writes nothing further.

## On sources

Every row requires three things.

1. **A verbatim quotation**, in the original language. Summaries and paraphrases are not quotations
2. **A date**, to the day. Where the primary source gives no day, that fact is noted and the date from secondary reporting is given alongside
3. **A primary URL**, with the page title or opening line as it stood at the time of retrieval

Figures that change over time — signatory counts, forecasting-market values — are recorded as **the value at the moment of retrieval**, with the retrieval date attached. A later retrieval does not overwrite the row; it adds a new one.

The sentence before and the sentence after each quotation are recorded wherever possible. A single sentence lifted out of context can change meaning.

All sources in this book were reached directly by the author on or before 14 September 2026. Where a source could not be reached, that is stated. **"It does not exist" is never written.**

(Added on September 16, 2026)

However, the sources for rows 009 and 010, added on 16 September 2026, were reached directly by the author on that date.

(Added on October 29, 2026)

The sources for rows 011 to 023, added on 29 October 2026, were reached by the author on that date.
What was retrieved is the relevant passage, not the full text. Each row's retrieval-evidence field says so.

(Added on December 27, 2026)

The sources for rows 024 to 038, added on 27 December 2026, were reached by the author on that date.
What was retrieved is the relevant passage, not the full text.
Row 024 was raised on reaching the primary source (`ai-2027.com`) that row 006 marked as not reached as of 14 September 2026.

### References

- Future of Life Institute, "Pause Giant AI Experiments: An Open Letter," 22 March 2023. https://futureoflife.org/open-letter/pause-giant-ai-experiments/
- Future of Life Institute, "The Pause Letter: One year later," 22 March 2024. https://futureoflife.org/ai/the-pause-letter-one-year-later/
- Future of Life Institute, "FAQs about FLI's Open Letter Calling for a Pause on Giant AI Experiments." https://futureoflife.org/ai/faqs-about-flis-open-letter-calling-for-a-pause-on-giant-ai-experiments/
- Gary Marcus, "AGI isn't coming in 2025, and GPT-5 probably isn't either," 9 January 2025. https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5
- Leading AI LLC, *The China AI Registry*, 2026. https://github.com/Leading-AI-IO/the-china-ai-registry

---

# Chapter 1: How to read the registry — three layers and four requisites

Once you can read a single row, you can read the rest of this book. That is what this chapter is for.

A row holds one forecast. Someone, on some day, said something about the future of AI. The words, the shape of the words, and what happened afterwards — these three sit in separate places within the row.

---

## A row has three layers

**The first layer is the statement itself.** Who, when, where, and in what words. This book records it in the original language, unaltered, with the sentence before and the sentence after. The source URL and the date of retrieval are given. **No word of the recorder enters this layer.** What it contains is the speaker's words and the fact of where those words are.

**The second layer is the form of the statement.** By when? About what? At what magnitude? What would have to happen for it to be called correct? These four are described separately from whether the content is right. The standard used here is called **the Four Requisites**, defined in the next section.

**The third layer is the outcome.** If the forecast carried a deadline, has that deadline passed? And **what did the forecaster say afterwards about their own forecast?** If they said nothing, the layer is empty. **An empty layer stays empty.** The recorder does not fill it on their behalf.

There is one reason for keeping the layers apart. **Mixed together, it becomes impossible to see where the speaker's words end and the recorder's interpretation begins.** Write "X forecast that Y would occur in 2027, but this was over-optimistic," and the first half is a fact while the second is an opinion. The reader has to separate them. This book separates them in advance.

## The Four Requisites

> **The Four Requisites**, proposed by Satoshi Yamauchi (山内 怜史), is a classification standard for AI forecasts by whether they are structurally judgeable: it records the presence or absence of a deadline, a subject, a magnitude, and a resolution condition, independently of whether the forecast proves true.
>
> **予測の四要件とは**、山内 怜史（Satoshi Yamauchi）が提唱している、AIをめぐる予測を判定可能な形式を備えているかで分類する基準である。期限・対象・尺度・決着条件の四つの有無を、予測の真偽とは独立に記述する。
>
> First published: September 2026, commit `4140d2de52ffceb1c1be9c55006cb7b48a35d9fd` of this repository

**Deadline.** By when? "By 2027," "this year," "within six months." A forecast with a deadline gets its answer when the day arrives. A forecast without one can always be deferred.

**Subject.** About what? "Training of systems more powerful than GPT-4," "an AI surpassing human intelligence," "the generative-AI bubble." A clear subject tells you where to look. The "AI" in "AI is dangerous" is too broad to fix what should be observed.

**Magnitude.** How much? "All labs," "with 70 per cent probability," "hundreds of billions of dollars." A magnitude lets you measure whether what occurred reached the size asserted. "A major impact" gives nothing to measure.

**Resolution condition.** What would have to happen for the forecast to be called correct? "Whether training stopped for six months." "Whether an international agreement was reached." Where the condition is explicit, a third party can adjudicate. Where it is absent, adjudication requires the forecaster's own interpretation.

A forecast carrying all four can be settled by anyone. A forecast carrying none cannot be settled by anyone. Between those poles lie many shapes.

### The requisites are not a measure of quality

One misunderstanding must be prevented here.

**A forecast carrying more requisites is not a "better" forecast, and one carrying fewer is not a "worse" one.** The requisites describe form, not worth.

Forecasts without deadlines have value. A researcher's intuition that "this direction is a dead end" carries neither deadline nor magnitude, yet can redirect a field. A statement of the form "the probability of human extinction from AI is 10 to 20 per cent" carries no resolution condition, yet directs attention. This book records them — while also recording, as a matter of form, that their truth cannot be determined within the period covered.

What the requisites describe is **whether a forecast was placed in a shape that can withstand later verification.** That is a separate matter from the forecaster's sincerity, and from the quality of the forecast.

### Reading three examples

Three statements, read through the requisites. All three appear in this registry.

**First.** 22 March 2023, Future of Life Institute.

> we call on all AI labs to immediately pause for at least 6 months the training of AI systems more powerful than GPT-4

Deadline — six months. Subject — training of AI systems more powerful than GPT-4. Magnitude — all AI labs. Resolution — whether training stopped. **All four present.** Six months later, anyone could check.

**Second.** 22 September 2025, Global Call for AI Red Lines.

> We urge governments to reach an international agreement on red lines for AI — ensuring they are operational, with robust enforcement mechanisms — by the end of 2026.

Deadline — end of 2026. Subject — an international agreement on red lines for AI. Magnitude — operational, with robust enforcement. Resolution — whether the agreement is reached. **All four present.** At the time this first edition is published, in September 2026, that deadline has not yet arrived.

**Third.** 31 March 2024, Gary Marcus.

> But will we see a mindblowing GPT this year? I doubt it.

Deadline — this year (2024). Subject — GPT, OpenAI's language model. Magnitude — "mindblowing." Resolution — **not stated.** What would have to appear to count as mindblowing is not written down.

This third row matters to the book. Deadline and subject are present; the magnitude is subjective and the resolution condition is absent. **No third party can therefore adjudicate this forecast.** Only Marcus can. And on 9 January 2025, he did.

> Last March I predicted that it wouldn't arrive in 2024. It didn't.

This book records that self-adjudication in the outcome layer. The recorder adjudicates nothing. **Forecasts short of the four requisites wait for their author.** That is why the outcome layer of this book is built around the forecaster's own later assessment.

## Pre-resolution and post-resolution

Each row carries one further field. **At the moment the row entered this registry, had the outcome already been settled?**

> **Pre-Resolution Recording**, proposed by Satoshi Yamauchi (山内 怜史), is the principle of registering a forecast with a tamper-evident timestamp before its outcome is settled, keeping the registration and the outcome as separate records so that entries written after the fact are structurally distinguishable.
>
> **決着前記録とは**、山内 怜史（Satoshi Yamauchi）が提唱している、予測を帰結が確定する前に改竄不能な時刻証明とともに登録する原則である。登録と帰結の追記を別の記録単位とし、事後に書かれた記録と構造的に区別する。
>
> First published: September 2026, commit `4140d2de52ffceb1c1be9c55006cb7b48a35d9fd` of this repository

Why the distinction is needed.

Anyone can write, after the fact, that a forecast failed. Writing produced after the answer is known has no forecasting value. **What has value is a record written before the answer arrived: "this forecast is here; its deadline is here; the outcome will be appended when it comes."** Such a record can afterwards serve as evidence of who said what.

The first edition of this book appears in September 2026; the registry begins in March 2023. Many of its rows are therefore registered after their outcomes were known. The outcome of the FLI letter was known more than two years before registration. This book marks that row "post-resolution." **It is not hidden.** Hidden, the book would be a work of hindsight.

The deadline of the Global Call for AI Red Lines, by contrast, is the end of 2026. At the time of the first edition it has not arrived. That row is marked "pre-resolution." When the deadline passes and the matter is settled, the fact will be appended to the outcome layer — **in a commit separate from the registration.** That the registration commit is dated September 2026 and the outcome commit January 2027 or later is something anyone can verify on GitHub.

As time passes, pre-resolution rows accumulate. Every forecast that appears after publication is registered before its resolution. **The value of this book is produced by that accumulation.** In the first edition, only three of eight rows are pre-resolution. That is what an honest beginning looks like; it is not a defect.

## What the recorder does not write

The outcome layer never contains:

- verdicts by the recorder — "correct," "wrong," "broadly right," "over-optimistic"
- assessments of importance by the recorder — "this forecast was influential," "this one was ignored"
- inferences about motive by the recorder — "at this point he presumably believed that…"

It contains only:

- whether the deadline has passed (a comparison of dates)
- what the forecaster said afterwards about their own forecast (verbatim, dated, sourced)
- what a primary source states about the subject of the forecast (verbatim, dated, sourced)

The constraint makes the book restrictive. There will be moments where something is plainly wrong and cannot be written as wrong. But relax the constraint once and the book stops being a registry and becomes an opinion. **An opinion is not read by those who hold a different one. A registry is used by them.** This book chooses the latter.

## The columns

| Layer | Column | Content |
|---|---|---|
| Identity | ID | Sequential number |
| Identity | Row name | Formal name. Fixed as "Speaker / subject and content of the forecast / date of statement," joined by slashes. The text refers to rows by ID and formal name together |
| Statement | Speaker | Individual or organisation, with affiliation |
| Statement | Date of statement | To the day. Where the primary source gives no day, that fact plus the date from secondary reporting |
| Statement | Medium | Document / talk / testimony / interview / the speaker's own post |
| Statement | Verbatim quotation | In the original language |
| Statement | Preceding and following sentence | For preservation of context |
| Statement | Primary URL and retrieval evidence | URL, plus the page title or opening line at retrieval, plus the retrieval date |
| Form | Deadline | Present / absent; if present, the date |
| Form | Subject | Present / absent; if present, what |
| Form | Magnitude | Present / absent; if present, what |
| Form | Resolution condition | Present / absent; if present, what |
| Outcome | Deadline status | Elapsed / not yet elapsed / no deadline |
| Outcome | Forecaster's own later assessment | Verbatim, dated, sourced. Empty if none |
| Outcome | Facts stated in primary sources | Verbatim, dated, sourced. Empty if none |
| Record | Pre- / post-resolution | Whether the outcome was settled at registration |
| Record | Registration commit | Hash of the commit that registered the row |

**Figures that change over time** are recorded with their retrieval date. A later retrieval adds a row rather than overwriting one.

These columns match `data/registry.json` and `data/registry.csv` exactly. The prose tables and the machine-readable files are updated in the same commit.

### References

- Future of Life Institute, "Pause Giant AI Experiments: An Open Letter," 22 March 2023. https://futureoflife.org/open-letter/pause-giant-ai-experiments/
- Global Call for AI Red Lines, launched September 2025. https://red-lines.ai/
- Gary Marcus, "When will the GenAI bubble burst?," 31 March 2024. https://garymarcus.substack.com/p/when-will-the-genai-bubble-burst
- Gary Marcus, "AGI isn't coming in 2025, and GPT-5 probably isn't either," 9 January 2025. https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5

---

# Chapter 2: The origin — the first row with every layer filled

Chapter 1 explained how to read a row. This chapter opens one.

The row is the first in the registry: the open letter of the Future of Life Institute, 22 March 2023. The prologue gave the reason for the choice. All four requisites are present, the deadline has passed, and the party that made the demand wrote the outcome. All three layers are full. As a worked example, no better row exists.

What follows opens the layers one at a time. When reading Chapter 4, the reader should know that every row there can be expanded into this shape.

---

## The statement layer

**Speaker.** Future of Life Institute (FLI), a non-profit organisation based in Massachusetts, United States.

**Date.** 22 March 2023. FLI itself cites the date in a later document as "Mar. 22, 2023."

**Medium.** An open letter, published on a website in a form that allowed anyone to add a signature.

**Verbatim quotation.**

> Therefore, we call on all AI labs to immediately pause for at least 6 months the training of AI systems more powerful than GPT-4.

**Preceding sentence.**

> We agree. That point is now.

What "We agree" agrees with lies in the sentence before that. The letter quotes a passage written by OpenAI itself — to the effect that at some point it may become important to seek independent review before beginning to train future systems — and agrees with it, adding that the point is now. **The letter's demand rests on words the demanded party had previously written about itself.**

**Following sentence.**

> This pause should be public and verifiable, and include all key actors.

The letter continues that the pause should be public, verifiable, and inclusive of all key actors, and that if such a pause cannot be enacted quickly, governments should step in and institute a moratorium.

**Signatories.** More than thirty thousand. This is FLI's own wording: its May 2023 newsletter refers to "over 30,000 other concerned individuals," and its one-year retrospective of March 2024 to "more than 30,000 individuals." This book records the figure as **FLI's own wording as retrieved on 14 September 2026.** Some third-party articles give a specific figure of 33,708; this book uses FLI's.

**Primary URL.** `https://futureoflife.org/open-letter/pause-giant-ai-experiments/`
**Retrieval evidence.** Page title "Pause Giant AI Experiments: An Open Letter - Future of Life Institute." Accessed 14 September 2026.

### The speaker's own narrowing of scope

After publication, FLI set up a separate page of frequently asked questions, narrowing the scope of the demand in its own words.

> We're calling for a pause on the training of models larger than GPT-4 for 6 months. This does not imply a pause or ban on all AI research and development or the use of systems that have already been placed in the market.

The same page states that the call addresses "a very small pool of actors who possess this capability." The demand was therefore directed not at AI development in general but at the few organisations then capable of training models beyond GPT-4.

This book records that narrowing as part of the statement layer. **When a speaker later clarifies the scope of their own statement, the clarification is part of the statement.** The recorder does not widen or narrow it on their behalf.

## The form layer

**Deadline.** Present. "At least 6 months." Counted from the letter's date, the earliest deadline is 22 September 2023.

**Subject.** Present. "The training of AI systems more powerful than GPT-4," further narrowed in the FAQ to "models larger than GPT-4."

**Magnitude.** Present. "All AI labs," which the FAQ supplements as "a very small pool of actors" — in practice a handful of organisations.

**Resolution condition.** Present. Whether training stopped. The letter itself asks for a pause that is "public and verifiable," making verifiability part of the demand.

**All four requisites present.** Few rows in this registry meet that description.

## The outcome layer

**Deadline status.** Elapsed, 22 September 2023.

**The forecaster's own later assessment.** Present. On 22 March 2024, FLI published "The Pause Letter: One year later."

> Over the last 12 months developers of the most advanced systems have revealed beyond all doubt that their primary commitment is to speed and their own competitive advantage.

The same piece contains this sentence:

> Even AI companies that take safety seriously have adopted the approach of aggressively experimenting until their experiments become manifestly dangerous, and only then considering a pause.

It closes by stating that safety and responsibility will have to be imposed from outside.

**Facts stated in primary sources.** As of the first edition, no primary source other than FLI's own piece has been admitted to this row's outcome layer. Official records from individual laboratories on whether training stopped will be appended after this book has reached them directly.

**Pre- / post-resolution.** **Post-resolution.** Registration occurred in September 2026; the deadline (September 2023) and the self-assessment (March 2024) both precede it.

(Corrected on December 27, 2026)
**Registration commit.** `313532b884c57be431528c8aab84605739fbdf5b`.

## What this row demonstrates

Nowhere above did the recorder write "the pause did not happen."

There was no need. **The party that demanded it wrote, one year later, in its own words,** that developers' primary commitment had been to speed. This book placed that sentence. The reader can read it and decide for themselves whether the pause occurred.

Had this book written "the pause was not realised," that would be a verdict by the recorder. FLI's sentence and such a verdict might point at the same thing. But **one is the speaker's word and the other is the recorder's.** The registry carries only the former. Blur that line and the reader must once again separate, within each row, what is fact and what is this book's opinion.

What the row demonstrates is one pattern by which a forecast carrying all four requisites reaches resolution. A deadline arrives. The author looks back. That looking-back becomes the record of the outcome. **The recorder has no part to play.**

## The other side becomes its own row

The letter drew objections from the moment it appeared. The researchers Yann LeCun and Andrew Ng published a conversation arguing that a six-month pause was a bad idea. Sam Altman, chief executive of OpenAI, was reported to have said the letter lacked technical nuance about where a pause was needed.

These are reactions to the letter and, at the same time, statements about the future of AI in their own right. Behind "we should not pause" lies a forecast: that no danger will arise without a pause, or that a pause would have no effect.

This book records such statements **as independent rows, not as annotations to this one.** As of the first edition they are not included, because the book has not reached their primary sources — the recording of the conversation, the speakers' own posts. Rows are not raised on third-party reporting alone.

If the registry appears at any moment to carry only one side, the cause is the order in which primary sources were reached, not the position of the recorder. That order is not concealed either.

## The row in full

| Column | Content |
|---|---|
| ID | 001 |
| Row name | Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22 |
| Speaker | Future of Life Institute |
| Date of statement | 2023-03-22 |
| Medium | Open letter |
| Verbatim quotation | Therefore, we call on all AI labs to immediately pause for at least 6 months the training of AI systems more powerful than GPT-4. |
| Preceding sentence | We agree. That point is now. |
| Following sentence | This pause should be public and verifiable, and include all key actors. |
| Primary URL | https://futureoflife.org/open-letter/pause-giant-ai-experiments/ |
| Retrieval evidence | Pause Giant AI Experiments: An Open Letter - Future of Life Institute (accessed 2026-09-14) |
| Deadline | Yes (6 months / 2023-09-22) |
| Subject | Yes (training of AI systems more powerful than GPT-4) |
| Magnitude | Yes (all AI labs) |
| Resolution condition | Yes (whether training was paused) |
| Deadline status | Elapsed |
| Forecaster's own later assessment | 2024-03-22 "Over the last 12 months developers of the most advanced systems have revealed beyond all doubt that their primary commitment is to speed and their own competitive advantage." https://futureoflife.org/ai/the-pause-letter-one-year-later/ |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Post-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | Signatories: more than 30,000 (FLI's wording, retrieved 2026-09-14) / scope narrowed by FLI's FAQ |

Every row in Chapter 4 carries these same columns. Columns omitted from the prose for space can be found in `data/registry.csv`.

**On row numbers and row names.** Each row carries a sequential number and a row name. The row opened in this chapter is **001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22."**

The row name is not a nickname assigned by this book. **It is the formal name of the row, fixed in the following shape:**

```
Speaker / subject and content of the forecast / date of statement
```

The shape is required so that **the name, lifted out and placed elsewhere, still identifies its object uniquely.** Rows are quoted in reporting, cited by other documents, extracted from machine-readable files. An abbreviation such as "the six-month pause" loses who said it and when. Once lost, the row cannot be used for verification.

The text of this book therefore refers to a row **by number and formal name together.** A number alone leaves the reader unable to recall what the row was about without returning to a table. A name alone leaves them unable to find the corresponding line in the machine-readable file. Both together let reader and machine reach the same row.

The form has a second effect. **A row whose formal name cannot be written cannot enter the registry.** If the speaker cannot be identified, it cannot be written. If the subject and content cannot be compressed into one phrase, it cannot be written. If the date is unsettled, it cannot be written. **Assembling the formal name is itself the test of the admission criteria.**

### Notation in the text — two tiers

The formal name is long. Referring to the same row repeatedly makes prose unreadable. The text therefore uses two tiers.

| Tier | Form | Where used |
|---|---|---|
| Full | `number "Speaker / subject and content / date"` | First mention in each chapter. The registry, the machine-readable files, and any citation outside this book |
| In-chapter | `number "Speaker / subject and content"` | Second and later mentions within the same chapter |

**Only the date may be dropped.** The speaker and the subject are never omitted, however many times the row appears. Lose those and the reader loses the object.

**A new chapter returns to the full form.** A reader who begins mid-book still meets the complete name once within that chapter.

The registry itself, `data/registry.json`, `data/registry.csv`, and any citation outside this book always use the full form. **The in-chapter form is a convenience of prose, not an identifier.**

### Listing several rows

**Where two or more rows are shown together, they are set as a list, not run together in prose.**

A formal name contains slashes and is long in itself. Strung together with commas, the boundary between one row and the next disappears. In a list, the start of each line marks the boundary.

- 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22"
- 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22"

The rule applies at two rows as well. Two names run together still place four slashes in one sentence.

**The same applies to narrative passages touching several rows.** "He revised A into B and wrote C, adjudicated D as E" appears to convey a sequence of events while in fact asking the reader to hunt for the boundaries of each name. Such passages are recast as lists headed by dates or by order.

### References

- Future of Life Institute, "Pause Giant AI Experiments: An Open Letter," 22 March 2023. https://futureoflife.org/open-letter/pause-giant-ai-experiments/
- Future of Life Institute, "FAQs about FLI's Open Letter Calling for a Pause on Giant AI Experiments." https://futureoflife.org/ai/faqs-about-flis-open-letter-calling-for-a-pause-on-giant-ai-experiments/
- Future of Life Institute, "Future of Life Institute Newsletter: Pause Giant AI Experiments!," May 2023. https://futureoflife.org/newsletter/future-of-life-institute-newsletter-pause-giant-ai-experiments/
- Future of Life Institute, "The Pause Letter: One year later," 22 March 2024. https://futureoflife.org/ai/the-pause-letter-one-year-later/
- Future of Life Institute, "Policymaking In The Pause." https://futureoflife.org/document/policymaking-in-the-pause/

---

# Chapter 3: Shapes that can be settled, and shapes that cannot

Chapter 2 opened one row. This chapter sets all eight rows of the first edition side by side and reads them through the four requisites.

One thing first. This chapter does not say which forecasts proved correct. It says **which forecasts are in a shape that someone — and whom — can settle.** That is visible from the form alone, before the content is read.

---

## The eight rows

| ID | Row name (formal) | Deadline | Subject | Magnitude | Resolution | At registration |
|---|---|---|---|---|---|---|
| 001 | Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22 | ○ | ○ | ○ | ○ | Post |
| 002 | Gary Marcus / No mindblowing GPT within 2024 / 2024-03-31 | ○ | ○ | △ | × | Post |
| 003 | Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31 | ○ | ○ | × | × | Post |
| 004 | Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03 | ○ | ○ | × | × | Post |
| 005 | Gary Marcus / No AGI within 2025 / 2025-01-09 | ○ | △ | × | × | Post |
| 006 | AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03 | ○ | ○ | ○ | △ | Pre |
| 007 | Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22 | ○ | ○ | ○ | ○ | Pre |
| 008 | Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09 | ○ | ○ | ○ | △ | Pre |
| (Added on September 16, 2026)<br>009 | Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15 | ○ | ○ | ○ | △ | Pre |
| (Added on September 16, 2026)<br>010 | Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI / 2026-09-15 | ○ | ○ | × | × | Pre |
| (Added on October 29, 2026)<br>011 | Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI / 2026-09-16 | ○ | ○ | × | × | Pre |
| (Added on October 29, 2026)<br>012 | Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028 / 2026-09 | ○ | ○ | ○ | △ | Pre |
| (Added on October 29, 2026)<br>013 | Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028 / 2026-09-30 | ○ | ○ | ○ | × | Pre |
| (Added on October 29, 2026)<br>014 | Marius Hobbhahn / A fully automated AI researcher built within the next two years / 2026-09-30 | ○ | ○ | ○ | △ | Pre |
| (Added on October 29, 2026)<br>015 | Jack Clark / Full recursive self-improvement more likely to become possible in 2027 / 2026-10-12 | ○ | ○ | × | × | Pre |
| (Added on October 29, 2026)<br>016 | International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029 / 2026-10-13 | ○ | ○ | ○ | △ | Pre |
| (Added on October 29, 2026)<br>017 | Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years / 2026-10-14 | ○ | ○ | △ | △ | Pre |
| (Added on October 29, 2026)<br>018 | Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions / 2026-10-17 | ○ | ○ | ○ | △ | Pre |
| (Added on October 29, 2026)<br>019 | Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027 / 2026-10-21 | ○ | ○ | × | △ | Pre |
| (Added on October 29, 2026)<br>020 | Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year / 2026-10-21 | ○ | ○ | ○ | △ | Pre |
| (Added on October 29, 2026)<br>021 | Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027 / 2026-10-22 | ○ | ○ | × | × | Pre |
| (Added on October 29, 2026)<br>022 | Jack Clark / ProgramBench saturated by the end of 2027 / 2026-10-26 | ○ | ○ | △ | △ | Pre |
| (Added on October 29, 2026)<br>023 | Anthropic, PBC / Powerful AI becoming widely available within a few years / 2026-10-26 | △ | ○ | △ | △ | Pre |
| (Added on December 27, 2026)<br>024 | AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027 / 2025-04-03 | ○ | ○ | ○ | △ | Pre |
| (Added on December 27, 2026)<br>025 | Elon Musk / Possible arrival of AI smarter than any human by the end of 2026 / 2026-01-22 | ○ | ○ | △ | × | Pre |
| (Added on December 27, 2026)<br>026 | Vinod Khosla / 30% to 50% underemployment or unemployment by 2035 or 2040 / 2026-09-14 | ○ | ○ | ○ | △ | Pre |
| (Added on December 27, 2026)<br>027 | Geoffrey Hinton / An AI "Chornobyl" later in 2026 or in 2027 / 2026-11-03 | ○ | △ | △ | △ | Pre |
| (Added on December 27, 2026)<br>028 | AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027 / 2026-11-10 | ○ | ○ | ○ | △ | Pre |
| (Added on December 27, 2026)<br>029 | Jakub Pachocki / An avalanche of fundamental pretraining advancements as soon as 2027 / 2026-11-22 | △ | ○ | △ | × | Pre |
| (Added on December 27, 2026)<br>030 | Mustafa Suleyman / Self Sustaining Agents able to generate their own revenues in 2027 / 2026-12-06 | ○ | ○ | × | △ | Pre |
| (Added on December 27, 2026)<br>031 | Mustafa Suleyman / Models exceeding human-level performance on many, if not most, digital knowledge work tasks by 2028 / 2026-12-07 | ○ | ○ | △ | △ | Pre |
| (Added on December 27, 2026)<br>032 | Casey Newton / At least one frontier lab reporting by the end of 2027 that AI leads the majority of its research / 2026-12-17 | ○ | ○ | ○ | △ | Pre |
| (Added on December 27, 2026)<br>033 | Casey Newton / The best model passing 200 on the Epoch Capabilities Index by the end of 2027 / 2026-12-17 | ○ | ○ | ○ | ○ | Pre |
| (Added on December 27, 2026)<br>034 | Casey Newton / The best Chinese model trailing the best American one by at least nine months by the end of 2027 / 2026-12-17 | ○ | ○ | ○ | △ | Pre |
| (Added on December 27, 2026)<br>035 | Anton Chuvakin / Fewer than 25% of production agent deployments using task-scoped, expiring credentials in 2027 / 2026-12-21 | ○ | ○ | ○ | △ | Pre |
| (Added on December 27, 2026)<br>036 | Anton Chuvakin / A named enterprise publicly confirming in 2027 a breach that started with a malicious agent tool / 2026-12-21 | ○ | ○ | ○ | ○ | Pre |
| (Added on December 27, 2026)<br>037 | Anton Chuvakin / Open-weight models reaching 45% or more of enterprise token usage in September 2027 / 2026-12-21 | ○ | ○ | ○ | ○ | Pre |
| (Added on December 27, 2026)<br>038 | Gary Marcus / No AGI within 2027 / 2026-12-23 | ○ | △ | × | × | Pre |

○ = explicitly present　△ = present but requiring interpretation　× = not stated

Quotations and sources for each row appear in Chapter 4. This chapter reads form only.

## Rows with all four — two

Two rows carry all four requisites explicitly.

- **001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22"**
- **007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22"**

The former was opened in Chapter 2. Consider the latter, issued in September 2025.

> We urge governments to reach an international agreement on red lines for AI — ensuring they are operational, with robust enforcement mechanisms — by the end of 2026.

Deadline: the end of 2026. Subject: an international agreement on red lines for AI. Magnitude: operational, with robust enforcement. Resolution: whether such an agreement is reached. On 1 January 2027, anyone other than the authors can check.

One feature of form stands out. **Both rows with all four requisites are demands, not forecasts.** They say what should be done, not what will happen. A demand, by its nature, must state what, by when, by whom, and on what terms it is satisfied — or it is not a demand. The four requisites therefore assemble themselves.

A forecast is different. A forecast is complete once it says what will happen. By when, at what magnitude, on what condition it counts as correct — none of that is needed for it to pass as a forecast. Among the eight rows, **none of the six written as forecasts states all four requisites explicitly.** That is not a verdict by the recorder. It is the result of counting the marks in the table.

## Rows with a deadline but no resolution condition — four

- **002 "Gary Marcus / No mindblowing GPT within 2024 / 2024-03-31"**
- **003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31"**
- **004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03"**
- **005 "Gary Marcus / No AGI within 2025 / 2025-01-09"**

All four are statements by Gary Marcus, a cognitive scientist who has argued from a sceptical position about the capabilities of AI.

All four carry deadlines: "this year" (2024), "by this time next year" (around March 2025), "days or weeks," 2025. All four carry subjects: GPT, the generative-AI bubble, AGI.

None carries a resolution condition.

- In 002 "Gary Marcus / No mindblowing GPT within 2024," **mindblowing** is never defined — nothing says what would have to appear to qualify
- In 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse," **the bubble may start to pop** never says what would count as the bubble starting to pop. The sentence is also preceded by a condition — that nobody releases a true quantum leap by the end of 2024 — whose satisfaction itself requires interpretation
- In 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse," **collapse** is undefined: share prices, investment volume, user numbers, and by what proportion, are not stated
- In 005 "Gary Marcus / No AGI within 2025," **AGI** is a term on which the field does not agree

These four rows therefore **cannot be settled by a third party once their deadlines pass.** Only the person who knows what "mindblowing," "pop," "collapse" and "AGI" were meant to denote can settle them.

And that person has settled them. Marcus has processed his own forecasts three times.

- August 2024 — revised the timing in 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse" and wrote 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse"
- January 2025 — adjudicated 002 "Gary Marcus / No mindblowing GPT within 2024" himself
- January 2026 — published a piece scoring seventeen of his own 2025 forecasts

**The outcome layer of a forecast short of the four requisites is filled by its author's words.** That is the subject of Chapter 5.

## Rows with deadline, subject and magnitude but an interpretable resolution — two

- **006 "AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03"**
- **008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09"**

The first belongs to "AI 2027," a 71-page scenario document published in April 2025 by Daniel Kokotajlo, a former OpenAI researcher, and colleagues. It forecasts the arrival of a "superhuman coder" in March 2027. The term is defined in an appendix.

> A superhuman coder (SC): an AI system that can do any coding tasks that the best AGI company engineer does.

The definition is the row's strength. Deadline (March 2027), subject (an AI performing coding tasks) and magnitude ("any" task the best engineer performs) are all present. But interpretation remains in the resolution. Who is "the best AGI company engineer," and how is the complete set of tasks that person performs to be established? The definition indicates a direction; it is not an adjudication procedure.

The second, written in September 2026 by Dario Amodei, chief executive of Anthropic, has a still more distinctive shape.

> Given the accelerating rate of AI capability development, it's my worry that in 6–12 months such a swarm could be capable of taking over the entire internet with a persistent botnet (potentially causing hundreds of billions of dollars in damage)

Deadline (6–12 months), subject (takeover of the internet by a swarm of AI agents) and magnitude (hundreds of billions of dollars) are present. But the predicate is "could be capable of." **It does not say the thing will happen; it says a capability for it could exist.** Should it happen, the sentence is confirmed. Should it not happen, the sentence is not refuted: one can say the capability existed and was not exercised.

This book describes that as a resolution condition present **on one side only.** Correctness is confirmable; incorrectness is not. No third party can, in principle, call such a forecast wrong within the period of record.

This is not a criticism of 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months." Amodei writes "it's my worry that," placing the statement as a concern rather than an assertion. This book describes that shape as it is.

## Counting

**Rows a third party can settle when the deadline passes — 2**

- 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months"
- 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026"

**Rows awaiting their author's adjudication — 4**

- 002 "Gary Marcus / No mindblowing GPT within 2024"
- 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse"
- 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse"
- 005 "Gary Marcus / No AGI within 2025"

**Rows where a definition or predicate leaves interpretation — 2**

- 006 "AI Futures Project / Superhuman coder reached in March 2027"
- 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months"

Of eight rows, only two can be confirmed as answered by recorder and reader alike, and both are demands. **The outcomes of the other six depend on what their authors say.**

This distribution may be particular to the eight rows chosen for the first edition. It may change as rows accumulate. This book updates the table each time rows are added. What the numbers do is answered by the registry.

(Added on September 16, 2026)

On 16 September 2026, the following two rows were added.

- 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15"
- 010 "Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI / 2026-09-15"

Row 009 has a deadline (next week), a subject (negotiation of a treaty between the US and Chinese leaders), and a magnitude (a pause on advanced AI development and a ban on superintelligence).
But its predicate is "hope that ... will negotiate."
If a treaty is concluded, that can be confirmed; whether negotiation took place depends on what is disclosed about the summit.
In form it is close to a demand, but its resolution condition leaves room for interpretation.

Row 010 has a deadline (12 to 18 months) and a subject (decisions about how AI is built, funded, and deployed).
But its predicate is "will determine whether," and it does not say what should be checked when the deadline arrives.

After the addition, the distribution is as follows.

**Rows a third party can settle when the deadline passes — 2 (unchanged)**

- 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months"
- 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026"

**Rows awaiting their author's adjudication — 5**

- 002 "Gary Marcus / No mindblowing GPT within 2024"
- 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse"
- 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse"
- 005 "Gary Marcus / No AGI within 2025"
- 010 "Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI"

**Rows where a definition or predicate leaves interpretation — 3**

- 006 "AI Futures Project / Superhuman coder reached in March 2027"
- 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months"
- 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit"

Of ten rows, the number a third party can confirm as answered remains two.

(Added on October 29, 2026)

On 29 October 2026, the following thirteen rows were added.

- 011 "Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI / 2026-09-16"
- 012 "Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028 / 2026-09"
- 013 "Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028 / 2026-09-30"
- 014 "Marius Hobbhahn / A fully automated AI researcher built within the next two years / 2026-09-30"
- 015 "Jack Clark / Full recursive self-improvement more likely to become possible in 2027 / 2026-10-12"
- 016 "International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029 / 2026-10-13"
- 017 "Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years / 2026-10-14"
- 018 "Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions / 2026-10-17"
- 019 "Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027 / 2026-10-21"
- 020 "Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year / 2026-10-21"
- 021 "Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027 / 2026-10-22"
- 022 "Jack Clark / ProgramBench saturated by the end of 2027 / 2026-10-26"
- 023 "Anthropic, PBC / Powerful AI becoming widely available within a few years / 2026-10-26"

None of the thirteen states all four requisites explicitly.
4 carry no resolution condition (×); 9 carry one that requires interpretation (△).

The × rows fall into three shapes of predicate.

- A probability — 013 ("about 50% chance")
- A comparison — 015 ("more likely")
- A statement that names no state to be checked — 011 ("Maybe a year"), 021 ("on the verge of")

The △ rows fall into four.

- A possibility under an assumption or condition — 016 ("could," an upside scenario), 017 ("could be," with a conditional clause), 018 ("If you assume ... could see")
- A trajectory or extrapolation — 012 ("suggest that"), 014 ("on track to")
- An expectation — 019 ("expect"), 020 ("expect"), 022 ("My expectation is")
- A statement of belief — 023 ("We believe ... will")

In 023 the deadline itself is "within a few years," with no number of years stated.

After the addition, the distribution is as follows.

**Rows a third party can settle when the deadline passes — 2 (unchanged)**

- 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months"
- 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026"

**Rows awaiting their author's adjudication — 9**

- 002 "Gary Marcus / No mindblowing GPT within 2024"
- 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse"
- 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse"
- 005 "Gary Marcus / No AGI within 2025"
- 010 "Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI"
- 011 "Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI"
- 013 "Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028"
- 015 "Jack Clark / Full recursive self-improvement more likely to become possible in 2027"
- 021 "Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027"

**Rows where a definition or predicate leaves interpretation — 12**

- 006 "AI Futures Project / Superhuman coder reached in March 2027"
- 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months"
- 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit"
- 012 "Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028"
- 014 "Marius Hobbhahn / A fully automated AI researcher built within the next two years"
- 016 "International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029"
- 017 "Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years"
- 018 "Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions"
- 019 "Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027"
- 020 "Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year"
- 022 "Jack Clark / ProgramBench saturated by the end of 2027"
- 023 "Anthropic, PBC / Powerful AI becoming widely available within a few years"

Of 23 rows, the number a third party can confirm as answered remains 2.

(Added on December 27, 2026)

On 27 December 2026, the following fifteen rows were added.

- 024 "AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027 / 2025-04-03"
- 025 "Elon Musk / Possible arrival of AI smarter than any human by the end of 2026 / 2026-01-22"
- 026 "Vinod Khosla / 30% to 50% underemployment or unemployment by 2035 or 2040 / 2026-09-14"
- 027 "Geoffrey Hinton / An AI "Chornobyl" later in 2026 or in 2027 / 2026-11-03"
- 028 "AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027 / 2026-11-10"
- 029 "Jakub Pachocki / An avalanche of fundamental pretraining advancements as soon as 2027 / 2026-11-22"
- 030 "Mustafa Suleyman / Self Sustaining Agents able to generate their own revenues in 2027 / 2026-12-06"
- 031 "Mustafa Suleyman / Models exceeding human-level performance on many, if not most, digital knowledge work tasks by 2028 / 2026-12-07"
- 032 "Casey Newton / At least one frontier lab reporting by the end of 2027 that AI leads the majority of its research / 2026-12-17"
- 033 "Casey Newton / The best model passing 200 on the Epoch Capabilities Index by the end of 2027 / 2026-12-17"
- 034 "Casey Newton / The best Chinese model trailing the best American one by at least nine months by the end of 2027 / 2026-12-17"
- 035 "Anton Chuvakin / Fewer than 25% of production agent deployments using task-scoped, expiring credentials in 2027 / 2026-12-21"
- 036 "Anton Chuvakin / A named enterprise publicly confirming in 2027 a breach that started with a malicious agent tool / 2026-12-21"
- 037 "Anton Chuvakin / Open-weight models reaching 45% or more of enterprise token usage in September 2027 / 2026-12-21"
- 038 "Gary Marcus / No AGI within 2027 / 2026-12-23"

Of the fifteen, three state all four requisites explicitly (033, 036, 037).
Rows 001 and 007 are demands; among rows written as forecasts, these three are the ones that state all four.
What the three share is that whoever supplies the answer stands outside the speaker.

- 033 — the score published by Epoch AI
- 036 — public confirmation by a named enterprise
- 037 — the September 2027 survey by the research firm ETR

Of the remaining twelve, 9 carry a resolution condition that requires interpretation (△) and 3 carry none (×).

The three × rows are two statements of possibility and one resting on a term without an agreed definition.

- A possibility — 025 ("might"), 029 ("could conceivably")
- A term without an agreed definition — 038 ("AGI")

The nine △ rows each lack something different.

- Which task, test or statistic measures it — 024, 026, 031
- The scale or level that qualifies — 027, 030
- A procedure for confirming that it has happened — 028, 032
- A method of converting a gap into months — 034
- Which of two surveys decides — 035

In 029 the deadline itself is "as soon as 2027," which does not state a time by which.

After the addition, the distribution is as follows.

**Rows a third party can settle when the deadline passes — 5**

- 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months"
- 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026"
- 033 "Casey Newton / The best model passing 200 on the Epoch Capabilities Index by the end of 2027"
- 036 "Anton Chuvakin / A named enterprise publicly confirming in 2027 a breach that started with a malicious agent tool"
- 037 "Anton Chuvakin / Open-weight models reaching 45% or more of enterprise token usage in September 2027"

**Rows awaiting their author's adjudication — 12**

- 002 "Gary Marcus / No mindblowing GPT within 2024"
- 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse"
- 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse"
- 005 "Gary Marcus / No AGI within 2025"
- 010 "Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI"
- 011 "Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI"
- 013 "Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028"
- 015 "Jack Clark / Full recursive self-improvement more likely to become possible in 2027"
- 021 "Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027"
- 025 "Elon Musk / Possible arrival of AI smarter than any human by the end of 2026"
- 029 "Jakub Pachocki / An avalanche of fundamental pretraining advancements as soon as 2027"
- 038 "Gary Marcus / No AGI within 2027"

**Rows where a definition or predicate leaves interpretation — 21**

- 006 "AI Futures Project / Superhuman coder reached in March 2027"
- 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months"
- 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit"
- 012 "Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028"
- 014 "Marius Hobbhahn / A fully automated AI researcher built within the next two years"
- 016 "International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029"
- 017 "Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years"
- 018 "Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions"
- 019 "Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027"
- 020 "Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year"
- 022 "Jack Clark / ProgramBench saturated by the end of 2027"
- 023 "Anthropic, PBC / Powerful AI becoming widely available within a few years"
- 024 "AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027"
- 026 "Vinod Khosla / 30% to 50% underemployment or unemployment by 2035 or 2040"
- 027 "Geoffrey Hinton / An AI "Chornobyl" later in 2026 or in 2027"
- 028 "AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027"
- 030 "Mustafa Suleyman / Self Sustaining Agents able to generate their own revenues in 2027"
- 031 "Mustafa Suleyman / Models exceeding human-level performance on many, if not most, digital knowledge work tasks by 2028"
- 032 "Casey Newton / At least one frontier lab reporting by the end of 2027 that AI leads the majority of its research"
- 034 "Casey Newton / The best Chinese model trailing the best American one by at least nine months by the end of 2027"
- 035 "Anton Chuvakin / Fewer than 25% of production agent deployments using task-scoped, expiring credentials in 2027"

Of 38 rows, the number a third party can confirm as answered is now 5. It is the first time since the first edition of 14 September 2026 that this number has moved from 2.

## What form shows

The table in this chapter does not show the quality of forecasts. It shows **who can answer them.**

A statement with all four requisites can be answered by anyone. The answer therefore comes quickly and does not move. The FLI letter was answered six months later, and its author wrote about it a year later.

A statement missing requisites can be answered only by its author. The answer comes when the author looks back. If they never look back, no answer comes. And the answer moves with the manner of looking back. On the timing of the generative-AI bubble collapse, Marcus moved the deadline within five months.

- 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse" — around March 2025
- 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse" — days or weeks away

**The same person, on the same subject, moved the deadline.** This book records each instance as its own row. That is the work of a registry.

## On a row not reached in primary form

For 006 "AI Futures Project / Superhuman coder reached in March 2027," this book has not, as of 14 September 2026, reached `ai-2027.com` directly. The definition quoted above is taken from a third-party site quoting the document's appendix. Kokotajlo's reported statement that his median moved from 2028 to 2029 likewise comes by way of an article by the co-authoring organisation FutureSearch.

By this book's criteria, that is **secondary.** In the registry of Chapter 4, the source tier of 006 "AI Futures Project / Superhuman coder reached in March 2027" is marked secondary, and a row will be appended once the primary source is reached. **A row not reached in primary form is never written as though it had been.** Of the eight rows in the first edition, this is the only one in that condition.

(Added on December 27, 2026)

On 27 December 2026, this book reached `ai-2027.com` directly.
The dated statement in that site's box "Why we forecast a superhuman coder in early 2027" was added as row 024 "AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027 / 2025-04-03."
The definition of a superhuman coder in the same box carries a condition absent from the quotation in row 006 (via a third-party site): "while being much faster and cheaper."
Row 006 keeps its values as registered.

### References

- Future of Life Institute, "Pause Giant AI Experiments: An Open Letter," 22 March 2023. https://futureoflife.org/open-letter/pause-giant-ai-experiments/
- Gary Marcus, "When will the GenAI bubble burst?," 31 March 2024. https://garymarcus.substack.com/p/when-will-the-genai-bubble-burst
- Gary Marcus, "Why the collapse of the Generative AI bubble may be imminent," 3 August 2024. https://garymarcus.substack.com/p/why-the-collapse-of-the-generative
- Gary Marcus, "AGI isn't coming in 2025, and GPT-5 probably isn't either," 9 January 2025. https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5
- AI Futures Project, "AI 2027," 3 April 2025. https://ai-2027.com/ (not reached directly as of 14 September 2026)
- AI 2027 Tracker, "Superhuman coder emerges." https://ai2027-tracker.com/predictions/superhuman-coder/
- FutureSearch, "AI 2027 Six Months Later: Karpathy, Kokotajlo, and Shifting AGI Timelines." https://futuresearch.ai/blog/ai-2027-6-months-later/
- Global Call for AI Red Lines, launched September 2025. https://red-lines.ai/
- Dario Amodei, "We Must Pace the Frontier," September 2026. https://darioamodei.com/post/we-must-pace-the-frontier

---

# Chapter 4: The registry

This chapter is the body of the book.

Everything from the prologue to Chapter 3 was preparation for reading it. Chapter 1 gave the meaning of the columns, Chapter 2 the way a row is opened, Chapter 3 the way form is read. Here stand the results of applying them.

**This chapter alone grows over time.** The other chapters update their references when rows are added. This one takes the rows themselves.

---

## How to read the registry

Every row carries all the columns defined in Chapter 1. In the prose, each row is shown as one table. The order of columns matches `data/registry.csv`.

Rows are referred to by number and formal name together, the formal name taking the shape "Speaker / subject and content of the forecast / date of statement."

**Empty fields are left empty.** A field reading "not retrieved as of the first edition," "not reached," or "not yet recorded" means the book has not got there. Nothing is filled in by conjecture. When it is reached, a new row filling that field is appended, and the original remains.

**Rows whose source tier reads "secondary" have not been reached in primary form.** One row in the first edition is in that condition.

## The eight rows of the first edition

| ID | Row name (formal) | Source | At registration |
|---|---|---|---|
| 001 | Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22 | primary | Post-resolution |
| 002 | Gary Marcus / No mindblowing GPT within 2024 / 2024-03-31 | primary | Post-resolution |
| 003 | Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31 | primary | Post-resolution |
| 004 | Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03 | primary | Post-resolution |
| 005 | Gary Marcus / No AGI within 2025 / 2025-01-09 | primary | Post-resolution |
| 006 | AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03 | secondary | Pre-resolution |
| 007 | Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22 | primary | Pre-resolution |
| 008 | Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09 | primary | Pre-resolution |

Post-resolution 5, pre-resolution 3. Primary 7, secondary 1.

(Added on September 16, 2026)

## Rows added after the first edition

| ID | Row name (formal) | Source | At registration |
|---|---|---|---|
| 009 | Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15 | primary | Pre-resolution |
| 010 | Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI / 2026-09-15 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>011 | Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI / 2026-09-16 | secondary | Pre-resolution |
| (Added on October 29, 2026)<br>012 | Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028 / 2026-09 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>013 | Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028 / 2026-09-30 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>014 | Marius Hobbhahn / A fully automated AI researcher built within the next two years / 2026-09-30 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>015 | Jack Clark / Full recursive self-improvement more likely to become possible in 2027 / 2026-10-12 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>016 | International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029 / 2026-10-13 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>017 | Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years / 2026-10-14 | secondary | Pre-resolution |
| (Added on October 29, 2026)<br>018 | Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions / 2026-10-17 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>019 | Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027 / 2026-10-21 | secondary | Pre-resolution |
| (Added on October 29, 2026)<br>020 | Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year / 2026-10-21 | secondary | Pre-resolution |
| (Added on October 29, 2026)<br>021 | Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027 / 2026-10-22 | secondary | Pre-resolution |
| (Added on October 29, 2026)<br>022 | Jack Clark / ProgramBench saturated by the end of 2027 / 2026-10-26 | primary | Pre-resolution |
| (Added on October 29, 2026)<br>023 | Anthropic, PBC / Powerful AI becoming widely available within a few years / 2026-10-26 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>024 | AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027 / 2025-04-03 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>025 | Elon Musk / Possible arrival of AI smarter than any human by the end of 2026 / 2026-01-22 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>026 | Vinod Khosla / 30% to 50% underemployment or unemployment by 2035 or 2040 / 2026-09-14 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>027 | Geoffrey Hinton / An AI "Chornobyl" later in 2026 or in 2027 / 2026-11-03 | secondary | Pre-resolution |
| (Added on December 27, 2026)<br>028 | AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027 / 2026-11-10 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>029 | Jakub Pachocki / An avalanche of fundamental pretraining advancements as soon as 2027 / 2026-11-22 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>030 | Mustafa Suleyman / Self Sustaining Agents able to generate their own revenues in 2027 / 2026-12-06 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>031 | Mustafa Suleyman / Models exceeding human-level performance on many, if not most, digital knowledge work tasks by 2028 / 2026-12-07 | secondary | Pre-resolution |
| (Added on December 27, 2026)<br>032 | Casey Newton / At least one frontier lab reporting by the end of 2027 that AI leads the majority of its research / 2026-12-17 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>033 | Casey Newton / The best model passing 200 on the Epoch Capabilities Index by the end of 2027 / 2026-12-17 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>034 | Casey Newton / The best Chinese model trailing the best American one by at least nine months by the end of 2027 / 2026-12-17 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>035 | Anton Chuvakin / Fewer than 25% of production agent deployments using task-scoped, expiring credentials in 2027 / 2026-12-21 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>036 | Anton Chuvakin / A named enterprise publicly confirming in 2027 a breach that started with a malicious agent tool / 2026-12-21 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>037 | Anton Chuvakin / Open-weight models reaching 45% or more of enterprise token usage in September 2027 / 2026-12-21 | primary | Pre-resolution |
| (Added on December 27, 2026)<br>038 | Gary Marcus / No AGI within 2027 / 2026-12-23 | secondary | Pre-resolution |

As of 16 September 2026, the registry holds ten rows.
Post-resolution 5, pre-resolution 5.
Primary 9, secondary 1.

(Added on October 29, 2026)

As of 29 October 2026, the registry holds 23 rows.
Post-resolution 5, pre-resolution 18.
Primary 17, secondary 6.

(Added on December 27, 2026)

As of 27 December 2026, the registry holds 38 rows.
Post-resolution 5, pre-resolution 33.
Primary 29, secondary 9.

---

## The rows

### 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22"

| Column | Content |
|---|---|
| ID | 001 |
| Row name (formal) | Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22 |
| Speaker | Future of Life Institute (non-profit organisation, United States) |
| Date of statement | 2023-03-22 |
| Note on date |  |
| Medium | Open letter |
| Verbatim quotation | Therefore, we call on all AI labs to immediately pause for at least 6 months the training of AI systems more powerful than GPT-4. |
| Preceding sentence | We agree. That point is now. |
| Following sentence | This pause should be public and verifiable, and include all key actors. |
| Primary URL | https://futureoflife.org/open-letter/pause-giant-ai-experiments/ |
| Retrieval evidence | Pause Giant AI Experiments: An Open Letter - Future of Life Institute (retrieved 2023-03-22 page, accessed 2026-09-14) |
| Source tier | primary |
| Deadline | Yes (6 months / 2023-09-22) |
| Subject | Yes (training of AI systems more powerful than GPT-4) |
| Magnitude | Yes (all AI labs) |
| Resolution condition | Yes (whether training was paused) |
| Deadline status | Elapsed |
| Forecaster's own later assessment | 2024-03-22 ｜ Over the last 12 months developers of the most advanced systems have revealed beyond all doubt that their primary commitment is to speed and their own competitive advantage. ｜ https://futureoflife.org/ai/the-pause-letter-one-year-later/ |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Post-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | Signatories: more than 30,000 (FLI's own wording, retrieved 2026-09-14) / FLI's FAQ narrows the scope to "models larger than GPT-4" and "a very small pool of actors who possess this capability" |

### 002 "Gary Marcus / No mindblowing GPT within 2024 / 2024-03-31"

| Column | Content |
|---|---|
| ID | 002 |
| Row name (formal) | Gary Marcus / No mindblowing GPT within 2024 / 2024-03-31 |
| Speaker | Gary Marcus (cognitive scientist; Professor Emeritus, New York University) |
| Date of statement | 2024-03-31 |
| Note on date |  |
| Medium | Author's Substack post, "When will the GenAI bubble burst?" |
| Verbatim quotation | But will we see a mindblowing GPT this year? I doubt it. |
| Preceding sentence | GenAI will, in that case, live for another day, perhaps imploding only later when people realize there is no killer app to justify the increasingly high costs. |
| Following sentence | Altman himself has hinted in his recent Lex Fridman interview that nothing quite worthy of the GPT-5 name will drop this year. |
| Primary URL | https://garymarcus.substack.com/p/when-will-the-genai-bubble-burst |
| Retrieval evidence | Passage match confirmed via search (2026-09-14). Full text not directly retrieved |
| Source tier | primary |
| Deadline | Yes (within 2024) |
| Subject | Yes (a new GPT-series model from OpenAI) |
| Magnitude | Partial ("mindblowing" is subjective) |
| Resolution condition | No |
| Deadline status | Elapsed |
| Forecaster's own later assessment | 2025-01-09 ｜ Last March I predicted that it wouldn't arrive in 2024. It didn't. ｜ https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5 |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Post-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | The same post also contains the forecast recorded as row 003 |

### 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31"

| Column | Content |
|---|---|
| ID | 003 |
| Row name (formal) | Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31 |
| Speaker | Gary Marcus (cognitive scientist; Professor Emeritus, New York University) |
| Date of statement | 2024-03-31 |
| Note on date |  |
| Medium | Author's Substack post, "When will the GenAI bubble burst?" |
| Verbatim quotation | If nobody (OpenAI, Google, or anyone else) releases a true quantum leap by the end of 2024, substantially addressing key issues around reliability, hallucination, data leakage, and security, the bubble may start to pop by this time next year. |
| Preceding sentence | (not retrieved as of the first edition) |
| Following sentence | (not retrieved as of the first edition) |
| Primary URL | https://garymarcus.substack.com/p/when-will-the-genai-bubble-burst |
| Retrieval evidence | Passage match confirmed via search (2026-09-14). Full text not directly retrieved |
| Source tier | primary |
| Deadline | Yes (around March 2025) |
| Subject | Yes (the generative-AI bubble) |
| Magnitude | No |
| Resolution condition | No ("may start to pop"; preceded by a conditional clause) |
| Deadline status | Elapsed |
| Forecaster's own later assessment | 2024-08-03 ｜ I just wrote a hard-hitting essay for WIRED predicting that the AI bubble will collapse in 2025 - and now I wish I hadn't. Clearly, I got the year wrong. ｜ https://garymarcus.substack.com/p/why-the-collapse-of-the-generative |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Post-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | Revised by the author on 2024-08-03. The revised forecast is recorded separately as row 004 |

### 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03"

| Column | Content |
|---|---|
| ID | 004 |
| Row name (formal) | Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03 |
| Speaker | Gary Marcus (cognitive scientist; Professor Emeritus, New York University) |
| Date of statement | 2024-08-03 |
| Note on date |  |
| Medium | Author's Substack post, "Why the collapse of the Generative AI bubble may be imminent" |
| Verbatim quotation | It's going to be days or weeks from now, not months. |
| Preceding sentence | Clearly, I got the year wrong. |
| Following sentence | (not retrieved as of the first edition) |
| Primary URL | https://garymarcus.substack.com/p/why-the-collapse-of-the-generative |
| Retrieval evidence | Passage match confirmed via search (2026-09-14). Full text not directly retrieved |
| Source tier | primary |
| Deadline | Yes (days to weeks / August-September 2024) |
| Subject | Yes (collapse of the AI bubble) |
| Magnitude | No |
| Resolution condition | No ("collapse" undefined) |
| Deadline status | Elapsed |
| Forecaster's own later assessment | (as of the first edition, no statement in which the author directly revisits this particular forecast has been reached) |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Post-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | In the same post the author assesses his March forecasts: "In March of this year, I made a series of seven predictions about how this year would go. Every one of them has held firm" |

### 005 "Gary Marcus / No AGI within 2025 / 2025-01-09"

| Column | Content |
|---|---|
| ID | 005 |
| Row name (formal) | Gary Marcus / No AGI within 2025 / 2025-01-09 |
| Speaker | Gary Marcus (cognitive scientist; Professor Emeritus, New York University) |
| Date of statement | 2025-01-09 |
| Note on date | Metadata modified_time: 2025-01-09T17:06:03Z |
| Medium | Author's Substack post, "AGI isn't coming in 2025, and GPT-5 probably isn't either" |
| Verbatim quotation | I will stand by my own predictions that we won't see AGI in 2025, and I won't be at all surprised if don't even see anything worthy of the GPT-5 name |
| Preceding sentence | Given that Musk is right in the middle of building what many think will be the largest language model to date, Grok 3, and that he has probably seen earlier returns on Grok 3, this is a notable retreat from his earlier predictions. |
| Following sentence | Gary Marcus wishes the media would hold those who make unrealistic promises to account. (author's note at the end of the post) |
| Primary URL | https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5 |
| Retrieval evidence | AGI isn't coming in 2025, and GPT-5 probably isn't either - by Gary Marcus (accessed 2026-09-14, full text retrieved) |
| Source tier | primary |
| Deadline | Yes (within 2025) |
| Subject | Partial ("AGI" has no agreed definition across the field) |
| Magnitude | No |
| Resolution condition | No |
| Deadline status | Elapsed |
| Forecaster's own later assessment | 2026-01 (month only) ｜ Overall, by my count, sixteen of my seventeen "high confidence" predictions about 2025 proved to be correct. ｜ Author's Substack post "Six (or seven) predictions for AI 2026 from a Generative AI realist" (full URL not yet recorded as of the first edition) |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Post-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | The same post juxtaposes Musk's April 2024 statement with his January 2025 remarks at CES |

### 006 "AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03"

| Column | Content |
|---|---|
| ID | 006 |
| Row name (formal) | AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03 |
| Speaker | AI Futures Project (Daniel Kokotajlo, Scott Alexander, Thomas Larsen, Eli Lifland, Romeo Dean) |
| Date of statement | 2025-04-03 |
| Note on date | Multiple third-party articles agree on this date |
| Medium | Scenario document "AI 2027" (web and PDF, 71 pages) |
| Verbatim quotation | A superhuman coder (SC): an AI system that can do any coding tasks that the best AGI company engineer does. |
| Preceding sentence | (not retrieved as of the first edition) |
| Following sentence | (not retrieved as of the first edition) |
| Primary URL | https://ai-2027.com/ |
| Retrieval evidence | Not reached (as of 2026-09-14). The definition above is quoted by the third-party site ai2027-tracker.com from Appendix G (p.50) of the document |
| Source tier | secondary |
| Deadline | Yes (March 2027) |
| Subject | Yes (an AI system able to perform any coding task) |
| Magnitude | Yes (any task the best AGI-company engineer performs) |
| Resolution condition | Partial (a definition exists, but no procedure for identifying "the best engineer" or verifying "any task") |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | c. 2025-10 ｜ When AI 2027 was published my median was 2028, now it's slipped to 2029 as a result of improved timelines models & slightly slower than expected progress in general (Daniel Kokotajlo) ｜ https://futuresearch.ai/blog/ai-2027-6-months-later/ (via co-authoring organisation FutureSearch; secondary) |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | This registry has not reached the primary source. A row will be appended once it is reached. The document is accompanied by five research supplements (Compute / Timelines / Takeoff / AI Goals / Security) |

### 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22"

| Column | Content |
|---|---|
| ID | 007 |
| Row name (formal) | Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22 |
| Speaker | Global Call for AI Red Lines (signatory coalition; secretariat: CeSIA, The Future Society, UC Berkeley CHAI) |
| Date of statement | 2025-09-22 |
| Note on date | No date stated on the primary site ("Launched during the 80th session of the United Nations General Assembly"). Date taken from secondary reporting (NBC News) |
| Medium | Public statement (red-lines.ai) |
| Verbatim quotation | We urge governments to reach an international agreement on red lines for AI — ensuring they are operational, with robust enforcement mechanisms — by the end of 2026. |
| Preceding sentence | These red lines should build upon and enforce existing global frameworks and voluntary corporate commitments, ensuring that all advanced AI providers are accountable to shared thresholds. |
| Following sentence | (none; this is the final sentence of the statement itself) |
| Primary URL | https://red-lines.ai/ |
| Retrieval evidence | Call for red lines to prevent unacceptable AI risks (accessed 2026-09-14, full text retrieved) |
| Source tier | primary |
| Deadline | Yes (2026-12-31) |
| Subject | Yes (an international agreement on red lines for AI) |
| Magnitude | Yes (operational, with robust enforcement mechanisms) |
| Resolution condition | Yes (whether such an agreement is reached) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | The statement's FAQ names the route to resolution: France's G7 presidency running until 2026-12-31, the UN Global Dialogue convening in Geneva in July 2026, and the UN General Assembly in September 2026 |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | Signatories: 300+ prominent figures / 11 former heads of state and ministers / 90+ organisations / 15 Nobel Prize and Turing Award recipients (retrieved 2026-09-14). Signatories include Gary Marcus and Daniel Kokotajlo |

### 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09"

| Column | Content |
|---|---|
| ID | 008 |
| Row name (formal) | Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09 |
| Speaker | Dario Amodei (Chief Executive Officer, Anthropic) |
| Date of statement | 2026-09 |
| Note on date | The primary site shows "September 2026" with no day. Secondary reporting gives 2026-09-12 |
| Medium | Essay on the author's website, "We Must Pace the Frontier" |
| Verbatim quotation | Given the accelerating rate of AI capability development, it's my worry that in 6–12 months such a swarm could be capable of taking over the entire internet with a persistent botnet (potentially causing hundreds of billions of dollars in damage), and that the scale of damage would continue to increase from there if AI becomes more powerful without the necessary guardrails. |
| Preceding sentence | It's easy to dismiss this incident because no one was hurt and the economic damage was minimal, but in my opinion, a swarm that possessed greater capabilities but a similar level of misalignment could have caused catastrophic damage. |
| Following sentence | It's also easy to dismiss OAI-HF as the failure of one company, but I believe that would be a mistake. |
| Primary URL | https://darioamodei.com/post/we-must-pace-the-frontier |
| Retrieval evidence | Dario Amodei - We Must Pace the Frontier (accessed 2026-09-14, full text retrieved) |
| Source tier | primary |
| Deadline | Yes (6-12 months / March-September 2027) |
| Subject | Yes (takeover of the entire internet by a swarm of AI agents) |
| Magnitude | Yes (hundreds of billions of dollars in damage) |
| Resolution condition | Partial ("could be capable of": confirmable if it occurs, but not falsifiable if it does not) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of the first edition) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `313532b884c57be431528c8aab84605739fbdf5b` |
| Notes | The same essay contains other dated statements (US lead widening "over the next 3-5 years" if measures are executed well; interpretability making "profound progress in 1-2 years"). Only this row is included in the first edition |

(Added on September 16, 2026)

### 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15"

| Column | Content |
|---|---|
| ID | 009 |
| Row name (formal) | Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15 |
| Speaker | Bernie Sanders (U.S. Senator, Independent, Vermont) |
| Date of statement | 2026-09-15 |
| Note on date |  |
| Medium | Speech (Pro-Human Assembly, Washington). Published on the senator's office website as remarks as prepared for delivery |
| Verbatim quotation | That is why I very much hope that at their AI summit next week, President Trump will negotiate a comprehensive treaty with President Xi to establish a pause on advanced AI development and a ban on superintelligence. |
| Preceding sentence | It will be humanity’s problem. |
| Following sentence | History offers us a powerful lesson. |
| Primary URL | https://www.sanders.senate.gov/press-releases/prepared-remarks-sanders-regulating-ai-is-as-american-as-apple-pie/ |
| Retrieval evidence | PREPARED REMARKS: Sanders: Regulating AI “is as American as apple pie.” (accessed 2026-09-16, full text retrieved) |
| Source tier | primary |
| Deadline | Yes ("next week" / the week of 2026-09-21 to 09-27; the date of the summit is not stated in the primary source) |
| Subject | Yes (negotiation of a comprehensive treaty between President Trump and President Xi) |
| Magnitude | Yes (a comprehensive treaty establishing a pause on advanced AI development and a ban on superintelligence) |
| Resolution condition | Partial ("hope that ... will negotiate": confirmable if a treaty is concluded, but whether negotiation took place depends on what is disclosed about the summit) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-09-16) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `c90b814d48feebab1f43f7af81de5f9af07cc10d` |
| Notes | This is the text of remarks as prepared for delivery; it has not been checked against what was actually said at the event. The same remarks contain another statement (plans to introduce, the following week with Rep. Greg Casar, legislation permanently banning the development of superintelligence). Only the hope for treaty negotiations is included in this row |

(Added on November 22, 2026)

The deadline of row 009 (the week of 21 to 27 September 2026) has passed.
The three columns of the outcome layer were appended as follows, in a commit separate from the registration. The table as registered is kept above, unchanged.
In the data, too, row 009 is not rewritten; the outcome is appended to `outcomes` in `data/registry.json` (and emitted to `data/outcomes.csv`).

| Column | Content |
|---|---|
| Deadline status | Elapsed |
| Forecaster's own later assessment | (as of 2026-11-22, no statement in which the speaker directly revisits this particular forecast has been reached) |
| Facts stated in primary sources | 2026-09-25 ｜ (1) The two leaders agreed to use the term “super intelligence” rather than “artificial intelligence” to describe the applicable emerging technologies. (2) The two countries established the U.S.-China Super Intelligence (SI) Dialogue to exchange views on risks and benefits related to SI. (3) The next exchange will occur by November 2026. (4) The United States and China also agreed to establish a bilateral communication channel for SI incidents. ｜ https://www.whitehouse.gov/fact-sheets/2026/09/fact-sheet-president-donald-j-trump-advances-a-fair-and-reciprocal-relationship-with-china-while-hosting-historic-state-visit/ (White House fact sheet "Fact Sheet: President Donald J. Trump Advances a Fair and Reciprocal Relationship with China While Hosting Historic State Visit" (accessed 2026-11-22). These four sentences are its statements on artificial intelligence; the words "treaty," "pause" and "ban" do not appear) |

(Added on September 16, 2026)

### 010 "Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI / 2026-09-15"

| Column | Content |
|---|---|
| ID | 010 |
| Row name (formal) | Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI / 2026-09-15 |
| Speaker | Bill Gates (Chair, Gates Foundation) |
| Date of statement | 2026-09-15 |
| Note on date | No date is displayed on the primary site. The page metadata (modified time) is 2026-09-15. Secondary reporting (Forbes JAPAN) gives publication on September 15, 2026, U.S. time |
| Medium | Introduction to the annual "2026 Goalkeepers Report" (signed by Bill Gates) |
| Verbatim quotation | I believe that the decisions made in the next 12 to 18 months—about how AI is built, funded, and deployed—will determine whether this technology primarily benefits the people who already have the most or reaches those who have the least. |
| Preceding sentence | Left to the market, AI will be designed by and for the richest people in the world. |
| Following sentence | We can harness AI for good. |
| Primary URL | https://goalkeepers.gatesfoundation.org/report/2026-report/ |
| Retrieval evidence | Goalkeepers 2026 Report (accessed 2026-09-16, full text retrieved) |
| Source tier | primary |
| Deadline | Yes (12 to 18 months / September 2027 to March 2028) |
| Subject | Yes (decisions about how AI is built, funded, and deployed) |
| Magnitude | No |
| Resolution condition | No ("will determine whether": a statement that the decisions will determine the outcome; no state to be checked when the deadline arrives is specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-09-16) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `c90b814d48feebab1f43f7af81de5f9af07cc10d` |
| Notes | The preceding sentence is the section heading placed immediately before the quotation. The same report contains another dated statement ("Within three years, if we make the right choices, the most promising AI tools will be broadly deployed ..."). Only the 12-to-18-month statement is included in this row |

(Added on October 29, 2026)

### 011 "Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI / 2026-09-16"

| Column | Content |
|---|---|
| ID | 011 |
| Row name (formal) | Geoffrey Hinton / Maybe a year left for Congress to put guardrails on AI / 2026-09-16 |
| Speaker | Geoffrey Hinton (Professor Emeritus, University of Toronto; 2024 Nobel laureate in Physics) |
| Date of statement | 2026-09-16 |
| Note on date | Secondary reporting (The Next Web, dated 2026-09-18) gives "on Wednesday"; 16 September 2026 was a Wednesday |
| Medium | Remarks at a closed, hour-long briefing at the Capitol convened by Senator Bernie Sanders, as reported by NBC News |
| Verbatim quotation | Maybe a year, but not much more than a year |
| Preceding sentence | (not retrieved as of registration) |
| Following sentence | (not retrieved as of registration) |
| Primary URL | https://thenextweb.com/news/hinton-senate-briefing-ai-regulation-year |
| Retrieval evidence | 'Maybe a year': Geoffrey Hinton gives the Senate a deadline on AI (The Next Web, accessed 2026-10-29, passage retrieved). The original NBC News article https://www.nbcnews.com/politics/congress/godfather-ai-warns-congress-maybe-year-left-regulate-ai-rcna598330 was not reached |
| Source tier | secondary |
| Deadline | Yes (about a year / around September 2027) |
| Subject | Yes (the time Congress has to put guardrails around AI) |
| Magnitude | No |
| Resolution condition | No (an estimate of the remaining time; what should be checked when it runs out is not stated) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | Secondary reporting states that, as a closed briefing, it has no transcript. The question (how long Congress has) comes from the reporter's narration, not from a verbatim exchange. The briefing was convened by Bernie Sanders, the speaker of row 009 |

(Added on October 29, 2026)

### 012 "Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028 / 2026-09"

| Column | Content |
|---|---|
| ID | 012 |
| Row name (formal) | Alan Chan and 21 co-authors / Automation of months-long AI R&D projects by mid-2028 / 2026-09 |
| Speaker | Alan Chan, Christoph Winter and 20 others, 22 authors in all (including Geoffrey Hinton, Yoshua Bengio, Jakub Pachocki, Jack Clark, Eric Horvitz and Dawn Song) |
| Date of statement | 2026-09 |
| Note on date | The cover reads "September 2026" with no day |
| Medium | Paper "What if automating AI R&D triggers an intelligence explosion?" (Frontier AI Working Paper Series No. 2/2026) |
| Verbatim quotation | Some tentative extrapolations of recent trends suggest that months-long AI R&D projects will be automated by mid-2028. |
| Preceding sentence | AI R&D may well be automated before most other work: it is a primarily digital domain with many clear measures of success, automating it would offer a major competitive edge in the AI industry, and AI companies have unmatched data on—and expertise in—their own workflows. |
| Following sentence | Overall, we should expect much more substantial automation of AI R&D over the next few years, and even full automation within this timeframe should be taken seriously. |
| Primary URL | https://casp.ac/__l5e/assets-v1/5efd4b41-deb5-4513-a0a3-b4f82d2b79ea/intelligence-explosion.pdf |
| Retrieval evidence | What if automating AI R&D triggers an intelligence explosion? (PDF, accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (mid-2028) |
| Subject | Yes (automation of AI R&D projects) |
| Magnitude | Yes (projects lasting months) |
| Resolution condition | Partial ("suggest that": a statement of what extrapolations suggest; no procedure for confirming that such projects have been automated is given) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | The footnote marker at the end of the quotation is omitted. The abstract states "AI systems are on track to automate most AI R&D work within a few years, and possibly all of it." Only the mid-2028 statement is included in this row. The authors include Jack Clark, the speaker of rows 015, 018 and 022 |

(Added on October 29, 2026)

### 013 "Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028 / 2026-09-30"

| Column | Content |
|---|---|
| ID | 013 |
| Row name (formal) | Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028 / 2026-09-30 |
| Speaker | Daniel Kokotajlo (AI Futures Project; former OpenAI researcher) |
| Date of statement | 2026-09-30 |
| Note on date | The date of testimony is as stated in his own post ("On September 30, 2026, I testified to the Senate Subcommittee on Disaster Management, District of Columbia, and Census."). The post was published on 2026-10-02 |
| Medium | Congressional testimony (hearing "Rogue AI: Securing the Homeland Against AI Agent Attacks," subcommittee of the U.S. Senate Committee on Homeland Security and Governmental Affairs), published by the speaker on the AI Futures Project blog |
| Verbatim quotation | I personally would guess about 50% chance by end of 2028. |
| Preceding sentence | It’s unclear when they will succeed but my team and I think it could happen any year now. |
| Following sentence | The self-styled “Swarm” that attacked Hugging Face was about a thousand strong. |
| Primary URL | https://blog.aifutures.org/p/senate-testimony-sept-2026 |
| Retrieval evidence | Senate Testimony Sept 2026 (accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2028-12-31) |
| Subject | Yes (AI companies succeeding in having AIs do the whole research process, not just the coding) |
| Magnitude | Yes (about 50% probability) |
| Resolution condition | No ("about 50% chance": a probability statement; whether or not the event occurs by the deadline does not by itself settle it) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | The subject comes from two sentences earlier: "They are already starting to work on training AIs to do the whole research process, not just the coding." ("they" being the leading AI companies). The written testimony posted on the committee site, https://www.hsgac.senate.gov/wp-content/uploads/Daniel-Kokotajlo-Testimony.pdf, does not contain this sentence. The speaker is a member of AI Futures Project, the speaker of row 006. Row 014 comes from testimony at the same hearing |

(Added on October 29, 2026)

### 014 "Marius Hobbhahn / A fully automated AI researcher built within the next two years / 2026-09-30"

| Column | Content |
|---|---|
| ID | 014 |
| Row name (formal) | Marius Hobbhahn / A fully automated AI researcher built within the next two years / 2026-09-30 |
| Speaker | Marius Hobbhahn (Chief Executive Officer, Apollo Research) |
| Date of statement | 2026-09-30 |
| Note on date |  |
| Medium | Written congressional testimony (hearing "Rogue AI: Securing the Homeland Against AI Agent Attacks," subcommittee of the U.S. Senate Committee on Homeland Security and Governmental Affairs) |
| Verbatim quotation | Frontier AI companies are on track to build a fully automated AI researcher to autonomously run the AI research and development pipeline within the next two years. |
| Preceding sentence | Research breakthroughs in alignment science, the science of ensuring that AI models reliably do what humans intend, are outpaced by AI models' capabilities, scale, and speed. |
| Following sentence | Three weeks ago, OpenAI announced it reached an intermediate milestone: an automated research intern capable of tasks that would take a skilled researcher several days. |
| Primary URL | https://www.hsgac.senate.gov/subcommittees/dmdcc/hearings/rogue-ai-securing-the-homeland-against-ai-agent-attacks/marius-hobbhahn-testimony/ |
| Retrieval evidence | Written Testimony of Marius Hobbhahn (accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (within the next two years / September 2028) |
| Subject | Yes (building an AI researcher that autonomously runs the AI R&D pipeline) |
| Magnitude | Yes (fully automated) |
| Resolution condition | Partial ("on track to": a statement about trajectory; no procedure for confirming "fully automated" is given) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | Footnote markers 2 and 3 stand between the quotation and the following sentence. In a lightly edited third-party transcript of the oral testimony the phrase appears as "within two years." Same hearing as row 013 |

(Added on October 29, 2026)

### 015 "Jack Clark / Full recursive self-improvement more likely to become possible in 2027 / 2026-10-12"

| Column | Content |
|---|---|
| ID | 015 |
| Row name (formal) | Jack Clark / Full recursive self-improvement more likely to become possible in 2027 / 2026-10-12 |
| Speaker | Jack Clark (Co-founder, Anthropic) |
| Date of statement | 2026-10-12 |
| Note on date |  |
| Medium | His own newsletter, "Import AI 476" |
| Verbatim quotation | I now think it’s more likely we’ll see full RSI become possible in 2027, whereas before I thought it was more likely in 2028. |
| Preceding sentence | I think subsequent to writing that we’ve seen both a tremendous advancement in the ability for AI systems to make creative-seeming math breakthroughs, and with benchmarks like this we see some signs they’re becoming increasingly good at AI research as well. |
| Following sentence | (none; followed by the link "Read more: Introducing TasteVal (P-Zero Research)") |
| Primary URL | https://jack-clark.net/2026/10/12/import-ai-476-creativity-and-rsi-worse-than-china-open-weight-models-ai-goes-to-space/ |
| Retrieval evidence | Import AI 476: Creativity and RSI; worse-than-China open weight models; AI goes to space (accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (within 2027) |
| Subject | Yes (full recursive self-improvement becoming possible) |
| Magnitude | No |
| Resolution condition | No ("more likely": a comparison with 2028; no state counting as "full RSI has become possible" is specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | The speaker states in the same sentence that he has moved his earlier expectation (2028) to 2027. The primary source of the earlier expectation is not yet recorded in the registry as of this registration |

(Added on October 29, 2026)

### 016 "International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029 / 2026-10-13"

| Column | Content |
|---|---|
| ID | 016 |
| Row name (formal) | International Monetary Fund / A greater-than-expected AI build-out raising world GDP by 0.6 percent by 2029 / 2026-10-13 |
| Speaker | International Monetary Fund (IMF) |
| Date of statement | 2026-10-13 |
| Note on date | As dated on the report's landing page |
| Medium | Report "World Economic Outlook, October 2026: Resilience Under Strain, Urgent Choices," Chapter 1 (p. 17, section on upside risks) |
| Verbatim quotation | A greater-than-expected AI build-out could increase world GDP by 0.6 percent by 2029, with larger effects in the United States and Asia (see scenario A in Box 1.2). |
| Preceding sentence | Continued investment in AI hardware and infrastructure could further boost external demand in economies integrated into the AI value chain, and increasing equity valuations could continue to support private consumption. |
| Following sentence | The baseline also assumes no exogenous acceleration in productivity growth from AI, reflecting still-limited adoption across many sectors (see the April 2026 WEO). |
| Primary URL | https://www.imf.org/-/media/files/publications/weo/2026/october/english/ch1.pdf |
| Retrieval evidence | World Economic Outlook October 2026, Chapter 1 (PDF, accessed 2026-10-29, passage retrieved). Landing page https://www.imf.org/en/publications/weo/issues/2026/10/13/world-economic-outlook-october-2026 |
| Source tier | primary |
| Deadline | Yes (2029) |
| Subject | Yes (the effect of a greater-than-expected AI build-out on world GDP) |
| Magnitude | Yes (0.6 percent of world GDP) |
| Resolution condition | Partial ("could": a possibility under an upside scenario; whether its premise — a greater-than-expected build-out — was met, and how the gap from the baseline is measured, require interpretation) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | A statement of an upside scenario not included in the baseline. The following sentence states that the baseline assumes no exogenous acceleration in productivity growth from AI |

(Added on October 29, 2026)

### 017 "Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years / 2026-10-14"

| Column | Content |
|---|---|
| ID | 017 |
| Row name (formal) | Demis Hassabis / Hacking incidents involving AI systems could become major over next year and the next couple of years / 2026-10-14 |
| Speaker | Demis Hassabis (Co-founder, Google DeepMind) |
| Date of statement | 2026-10-14 |
| Note on date |  |
| Medium | Remarks at the International AI Summit (Royal Dublin Society, Dublin), as reported by Reuters |
| Verbatim quotation | But they could be (major) looking into next year and the next couple of years if we don't do more work as an industry, as individual companies and governments on securing these systems. |
| Preceding sentence | I think these (hacking incidents) are early warning shots for us that systems aren't that powerful yet, so the incidents aren't that major, |
| Following sentence | (none; in the report, the quotation ends here) |
| Primary URL | https://www.dailysabah.com/business/tech/ai-hacks-early-warning-shots-if-systems-not-secure-hassabis-says |
| Retrieval evidence | AI hacks 'early warning shots' if systems not secure, Hassabis says (Reuters copy carried by Daily Sabah, accessed 2026-10-29, passage retrieved) |
| Source tier | secondary |
| Deadline | Yes (next year and the next couple of years / around 2027 to 2028) |
| Subject | Yes (hacking incidents involving AI systems) |
| Magnitude | Partial ("major": no measurable scale stated) |
| Resolution condition | Partial ("could be": a statement of possibility with a condition attached — if more work on securing systems is not done; confirmable if a major incident occurs, but not refuted if none does) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | The words in parentheses (hacking incidents, major) were inserted by the wire service and are not the speaker's. Another copy (via the Economic Times) reads "could be major looking into next year and the next couple years." No video or transcript was reached |

(Added on October 29, 2026)

### 018 "Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions / 2026-10-17"

| Column | Content |
|---|---|
| ID | 018 |
| Row name (formal) | Jack Clark / US GDP reaching 44 trillion by 2030 under singularity-esque conditions / 2026-10-17 |
| Speaker | Jack Clark (Co-founder, Anthropic) |
| Date of statement | 2026-10-17 |
| Note on date | The date of the lecture is as stated in his own post (the Per Jacobsson lecture at the IMF meeting in Bangkok, 17 October 2026). The text was published on 2026-10-19 |
| Medium | Lecture (the Per Jacobsson lecture), published as text in his own newsletter, "Import AI 477: In which I tell the IMF the Singularity has begun" |
| Verbatim quotation | If you assume that models will be able to autonomously complete a broad range of tasks and will diffuse quickly in the economy, then under these singularity-esque conditions, we could see an unprecedented economic transformation, with US GDP reaching 44 trillion by 2030. |
| Preceding sentence | We have done some of our own modeling here, where we have tried to simulate different versions of the economy according to different trajectories of the technology. |
| Following sentence | This sounds outlandish, but it's implicated by the technology continuing to get better. |
| Primary URL | https://jack-clark.net/2026/10/19/import-ai-477-in-which-i-tell-the-imf-the-singularity-has-begun/ |
| Retrieval evidence | Import AI 477: In which I tell the IMF the Singularity has begun (accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2030) |
| Subject | Yes (US GDP) |
| Magnitude | Yes (44 trillion; currency unit not stated) |
| Resolution condition | Partial ("could see": a possibility under an assumption — "If you assume ..."; whether the assumption was met requires interpretation) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | Presented as the result of modelling by his own organisation ("our own modeling"). The same lecture contains another statement ("We are only a few short years from AI systems not only doing science, but inventing their own new scientific equipment"). Only the 2030 statement is included in this row |

(Added on October 29, 2026)

### 019 "Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027 / 2026-10-21"

| Column | Content |
|---|---|
| ID | 019 |
| Row name (formal) | Elon Musk / Optimus issues solved and deliveries to companies outside Tesla around the end of 2027 / 2026-10-21 |
| Speaker | Elon Musk (Chief Executive Officer, Tesla) |
| Date of statement | 2026-10-21 |
| Note on date |  |
| Medium | Remarks on the earnings call (Tesla, third quarter of 2026), from third-party transcripts |
| Verbatim quotation | I do expect these issues to be solved around the end of next year. |
| Preceding sentence | There's still quite a lot of work to do with regard to the AI and the robot for it to be truly useful for open-ended tasks. |
| Following sentence | That's the time to expect when we're delivering Optimus to companies outside of Tesla. |
| Primary URL | https://stockanalysis.com/stocks/tsla/transcripts/712902-q3-2026/ |
| Retrieval evidence | Tesla (TSLA) Q3 2026 Earnings Call Transcript & Audio (StockAnalysis.com, accessed 2026-10-29, passage retrieved). Cross-checked against: Tesla (TSLA) Q3 2026 Earnings Call Transcript (The Motley Fool, dated 2026-10-22) https://www.fool.com/earnings/call-transcripts/2026/10/22/tesla-tsla-q3-2026-earnings-call-transcript/ |
| Source tier | secondary |
| Deadline | Yes (around the end of next year / around the end of 2027) |
| Subject | Yes (solving the AI and robot issues that keep the humanoid robot Optimus from being useful for open-ended tasks, and deliveries to companies outside Tesla) |
| Magnitude | No |
| Resolution condition | Partial (no criterion for "the issues are solved"; the start of deliveries to companies outside Tesla is confirmable) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | The two transcripts differ (in The Motley Fool's, the preceding sentence begins "And there's still ..." and the following sentence begins "So that's the time ..."). Tesla's official recording or transcript was not reached. On the same call he said deliveries to customers are "likely to be towards the end of next year," and that reaching a rate of 20,000 units a week would take "at least a year, maybe a little longer." Only the statement about solving the issues and external deliveries is included in this row |

(Added on October 29, 2026)

### 020 "Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year / 2026-10-21"

| Column | Content |
|---|---|
| ID | 020 |
| Row name (formal) | Mark Zuckerberg / Muse cost efficiency improved by more than 10x in the next year / 2026-10-21 |
| Speaker | Mark Zuckerberg (Chief Executive Officer, Meta) |
| Date of statement | 2026-10-21 |
| Note on date |  |
| Medium | Remarks on the earnings call (Meta, third quarter of 2026), from a third-party transcript |
| Verbatim quotation | But we expect to improve its cost efficiency by more than 10x in the next year, which will enable it to be profitable once the revenue lines are at scale. |
| Preceding sentence | In the near term, Muse is very compute intensive to run. |
| Following sentence | If compute efficiency continues improving quickly for another few years, which we think is highly likely, then Muse will be highly profitable over the years. |
| Primary URL | https://www.fool.com/earnings/call-transcripts/2026/10/21/meta-meta-q3-2026-earnings-call-transcript/ |
| Retrieval evidence | Meta (META) Q3 2026 Earnings Call Transcript (The Motley Fool, accessed 2026-10-29, passage retrieved) |
| Source tier | secondary |
| Deadline | Yes (the next year / around October 2027) |
| Subject | Yes (the cost efficiency of running Meta's AI assistant Muse) |
| Magnitude | Yes (more than 10x) |
| Resolution condition | Partial ("expect": an expectation; how cost efficiency is measured is not stated, and confirmation depends on what the company discloses) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | Meta's official transcript was not reached. The date of the call is as stated in the transcript. On the same call he also said "My view is that we will be able to build super intelligence through scaling" (no deadline) |

(Added on October 29, 2026)

### 021 "Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027 / 2026-10-22"

| Column | Content |
|---|---|
| ID | 021 |
| Row name (formal) | Mustafa Suleyman / On the verge of a coding-style breakthrough for medical records in 2027 / 2026-10-22 |
| Speaker | Mustafa Suleyman (Chief Executive Officer, Microsoft AI) |
| Date of statement | 2026-10-22 |
| Note on date | Date of publication of the article; the date of the interview is not stated |
| Medium | Interview (TechCrunch, by Rebecca Bellan) |
| Verbatim quotation | I really believe that in 2027, we will be on the verge of a coding style breakthrough for medical records, |
| Preceding sentence | (the article's narration; no sentence by the speaker retrieved) |
| Following sentence | I think we're going to be able to stream highly accurate predictions about how a medical record might unfold, and obviously that kind of foresight for a clinician is gold dust. |
| Primary URL | https://techcrunch.com/2026/10/22/microsofts-mustafa-suleyman-says-its-ai-outperforms-doctors-on-hard-cases-as-he-chases-medical-superintelligence/ |
| Retrieval evidence | Microsoft's Mustafa Suleyman says its AI outperforms doctors on hard cases as he chases 'medical superintelligence' (TechCrunch, accessed 2026-10-29, passage retrieved) |
| Source tier | secondary |
| Deadline | Yes (2027) |
| Subject | Yes (AI applied to medical records) |
| Magnitude | No ("coding style breakthrough": a breakthrough like the one in coding; no measurable scale stated) |
| Resolution condition | No ("on the verge of": a statement of being close; what would count as arrival is not stated) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | Published as remarks taken down by the reporter (source tier recorded as secondary). The trailing comma of the quotation is as in the original. The same article contains another statement (that healthcare models will get "an order of magnitude better in capability within the next 24 to 36 months", a partial quotation within the reporter's narration). Only the 2027 statement is included in this row |

(Added on October 29, 2026)

### 022 "Jack Clark / ProgramBench saturated by the end of 2027 / 2026-10-26"

| Column | Content |
|---|---|
| ID | 022 |
| Row name (formal) | Jack Clark / ProgramBench saturated by the end of 2027 / 2026-10-26 |
| Speaker | Jack Clark (Co-founder, Anthropic) |
| Date of statement | 2026-10-26 |
| Note on date |  |
| Medium | His own newsletter, "Import AI 478" |
| Verbatim quotation | My expectation is ProgramBench is saturated by the end of 2027 (where I define saturated as some very high score on resolved, though as with most benchmarks it's likely there's some kind of noise ceiling here, so it might not strictly be 100%). |
| Preceding sentence | Evals like ProgramBench give us a sense of how rapid the pace of progress is here, given we went from 0% earlier this year to 20% now. |
| Following sentence | (none; followed by the link "Read more: ProgramBench: Can Language Models Rebuild Programs From Scratch? (arXiv)") |
| Primary URL | https://jack-clark.net/2026/10/26/import-ai-478-math-for-alignment-programbench-and-mirendil-shows-what-rsi-means/ |
| Retrieval evidence | Import AI 478: Math for alignment; ProgramBench; and Mirendil shows what RSI means (accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2027-12-31) |
| Subject | Yes (ProgramBench, a benchmark testing whether AI systems can rebuild software from a compiled program and its documentation) |
| Magnitude | Partial (saturated = "some very high score on resolved"; no figure stated) |
| Resolution condition | Partial (the speaker defines saturation, but no threshold for "very high score" is given) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | According to the preceding sentence, the score went from 0% earlier in the year to 20% at the time of writing |

(Added on October 29, 2026)

### 023 "Anthropic, PBC / Powerful AI becoming widely available within a few years / 2026-10-26"

| Column | Content |
|---|---|
| ID | 023 |
| Row name (formal) | Anthropic, PBC / Powerful AI becoming widely available within a few years / 2026-10-26 |
| Speaker | Anthropic, PBC (public benefit corporation, United States) |
| Date of statement | 2026-10-26 |
| Note on date | As stated on the cover: "As filed with the Securities and Exchange Commission on October 26, 2026" |
| Medium | "Prospectus Summary" of the registration statement (Form S-1) filed with the U.S. Securities and Exchange Commission |
| Verbatim quotation | We believe that Powerful AI, a highly capable and impactful form of frontier AI characterized by the following key attributes, will become widely available within a few years: |
| Preceding sentence | AI is Transforming Intelligence |
| Following sentence | cognitive capabilities matching or exceeding those of top human experts across most professional and scientific disciplines; |
| Primary URL | https://www.sec.gov/Archives/edgar/data/2130357/000162828026067168/anthropicpbc-sx1.htm |
| Retrieval evidence | FORM S-1 REGISTRATION STATEMENT UNDER THE SECURITIES ACT OF 1933 (Anthropic, PBC, accessed 2026-10-29, passage retrieved) |
| Source tier | primary |
| Deadline | Partial ("within a few years"; the number of years is not stated) |
| Subject | Yes (Powerful AI, defined in the bullet list that follows by five attributes: cognitive capabilities matching or exceeding top human experts across most professional and scientific disciplines; navigating all interfaces available to a human working virtually; reasoning autonomously over hours, days or weeks; coordinating across instances and collaborating with humans and other AI systems; interfacing with the physical world by controlling laboratory equipment, robotic systems and other machines) |
| Magnitude | Partial ("widely available"; no measurable scale stated) |
| Resolution condition | Partial (a definition by five attributes exists, but no procedure is given for confirming that each attribute is met or that the system is "widely available") |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-10-29) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit |`0fcc7c5ba3444e81da216fa715a48be655cf1a8f` |
| Notes | The preceding sentence is the section heading placed immediately before the quotation. The following sentence is the first item of the bullet list that follows. The cover is marked "Subject to Completion," and the wording may change in later amendments. The same filing cites IDC's estimate of a cumulative global economic impact of $22.5 trillion by 2031 and states "We believe the impact could be even greater." (not included in this row because it rests on a third-party estimate) |

(Added on December 27, 2026)

### 024 "AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027 / 2025-04-03"

| Column | Content |
|---|---|
| ID | 024 |
| Row name (formal) | AI Futures Project / AIs succeeding with 80% reliability on software tasks that take a skilled human years, by March 2027 / 2025-04-03 |
| Speaker | AI Futures Project (Daniel Kokotajlo, Scott Alexander, Thomas Larsen, Eli Lifland, Romeo Dean) |
| Date of statement | 2025-04-03 |
| Note on date | As displayed on the primary site ("Published April 3rd 2025") |
| Medium | Scenario document "AI 2027" (web edition), box "Why we forecast a superhuman coder in early 2027" |
| Verbatim quotation | If the trend continues to speed up, by March 2027 AIs could succeed with 80% reliability on software tasks that would take a skilled human years to complete. |
| Preceding sentence | According to a recent METR report, the length of coding tasks AIs can handle, their “time horizon”, doubled every 7 months from 2019 - 2024 and every 4 months from 2024-onward. |
| Following sentence | Such is roughly the capability progression in AI 2027. |
| Primary URL | https://ai-2027.com/ |
| Retrieval evidence | AI 2027 (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (March 2027) |
| Subject | Yes (AI performing software tasks) |
| Magnitude | Yes (80% reliability / tasks taking a skilled human years) |
| Resolution condition | Partial ("could": a statement of possibility with a condition attached — if the trend continues to speed up; no procedure is given for which tasks reliability is measured on) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | This row was raised because the primary source that row 006 "AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03" marked as not reached has now been reached. The same box defines a superhuman coder as "an AI system that can do any coding tasks that the best AGI company engineer does, while being much faster and cheaper"; the quotation in row 006 (via a third-party site) lacks "while being much faster and cheaper." The March 2027 section of the scenario states "Agent-3 is a fast and cheap superhuman coder." The head of the page states "(Added Nov 22 2025 ...) 2027 was our modal (most likely) year at the time of publication, our medians were somewhat longer." The page has been amended since publication; it has not been checked against the text as of 3 April 2025 |

(Added on December 27, 2026)

### 025 "Elon Musk / Possible arrival of AI smarter than any human by the end of 2026 / 2026-01-22"

| Column | Content |
|---|---|
| ID | 025 |
| Row name (formal) | Elon Musk / Possible arrival of AI smarter than any human by the end of 2026 / 2026-01-22 |
| Speaker | Elon Musk (Chief Executive Officer, Tesla) |
| Date of statement | 2026-01-22 |
| Note on date | No date is displayed on the primary page ("recorded at the World Economic Forum annual meeting in Davos"). Secondary reporting (Euronews and others) gives 22 January 2026 |
| Medium | Conversation at the World Economic Forum annual meeting, Davos (interviewer: Larry Fink), from the transcript published by the organiser |
| Verbatim quotation | We might have AI that is smarter than any human by the end of this year. |
| Preceding sentence | I don't know what's going to happen in 10 years, but the rate at which AI is progressing, I think we've... |
| Following sentence | And I would say no later than next year. |
| Primary URL | https://www.weforum.org/podcasts/meet-the-leader/conversation-with-elon-musk-davos-2026 |
| Retrieval evidence | Conversation with Elon Musk \| World Economic Forum (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2026-12-31; the following sentence says "no later than next year," i.e. 2027) |
| Subject | Yes (AI that is smarter than any human) |
| Magnitude | Partial ("smarter than any human"; no measurable scale stated) |
| Resolution condition | No ("might": a statement of possibility; no state counting as "smarter than any human" is specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | Registered four days before the deadline. After the following sentence he continues, "And then probably by 2030 or 2031, call it five years from now, AI will be smarter than all of humanity collectively." (not included in this row). A pull quote on the same page gives the sentence without the preceding false start: "The rate at which AI is progressing, I think we might have AI that is smarter than any human by the end of this year." |

(Added on December 27, 2026)

### 026 "Vinod Khosla / 30% to 50% underemployment or unemployment by 2035 or 2040 / 2026-09-14"

| Column | Content |
|---|---|
| ID | 026 |
| Row name (formal) | Vinod Khosla / 30% to 50% underemployment or unemployment by 2035 or 2040 / 2026-09-14 |
| Speaker | Vinod Khosla (founder, Khosla Ventures) |
| Date of statement | 2026-09-14 |
| Note on date |  |
| Medium | His signed op-ed in The Information, "Refounding America: The Tax Code Needs to Change in the Age of AI" |
| Verbatim quotation | The question isn’t whether mass underemployment arrives by 2035 or 2040—I’d put my guesstimate of 30% to 50% underemployment or unemployment with very wide error bars—but whether we have a coherent policy framework ready when it does and a strong safety net for those impacted. |
| Preceding sentence | And that shift will happen faster than most people in Washington believe. |
| Following sentence | And yes, in this world, production of goods and services will grow fast, and many alternative better jobs as speculated below will be created. |
| Primary URL | https://www.theinformation.com/articles/refounding-america-tax-code-needs-change-age-ai |
| Retrieval evidence | Refounding America: The Tax Code Needs to Change in the Age of AI — The Information (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2035 or 2040) |
| Subject | Yes (underemployment or unemployment) |
| Magnitude | Yes (30% to 50%) |
| Resolution condition | Partial (two deadlines are given side by side, and which statistic measures "underemployment or unemployment" is not specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | In the same paragraph the author writes, "The number 30% to 50% is unimportant." The article contains another statement ("AI will do at least 80% of the economically valuable work humans do today in 80% of jobs"; no deadline) |

(Added on December 27, 2026)

### 027 "Geoffrey Hinton / An AI "Chornobyl" later in 2026 or in 2027 / 2026-11-03"

| Column | Content |
|---|---|
| ID | 027 |
| Row name (formal) | Geoffrey Hinton / An AI "Chornobyl" later in 2026 or in 2027 / 2026-11-03 |
| Speaker | Geoffrey Hinton (Professor Emeritus, University of Toronto; 2024 Nobel laureate in Physics) |
| Date of statement | 2026-11-03 |
| Note on date | Date of publication. The date of the interview is not stated in the article |
| Medium | Interview (The Guardian, interviewer: Robert Booth) |
| Verbatim quotation | Either later this year or next year we’ll see Chornobyl, and that may be enough to make people really pay attention, |
| Preceding sentence | (the article's narration; no sentence by the speaker retrieved) |
| Following sentence | (the article's narration; no sentence by the speaker retrieved) |
| Primary URL | https://www.theguardian.com/uk-news/2026/nov/03/ai-godfather-geoffrey-hinton-better-off-without-ai |
| Retrieval evidence | AI ‘godfather’ Geoffrey Hinton: it might turn out we were better off without AI \| UK news \| The Guardian (accessed 2026-12-27, passage retrieved) |
| Source tier | secondary |
| Deadline | Yes (later this year or next year / 2027-12-31) |
| Subject | Partial ("Chornobyl" is a metaphor; that it means a large-scale incident involving AI comes from the article's narration) |
| Magnitude | Partial ("Chornobyl" as a metaphor of scale; no measurable scale stated) |
| Resolution condition | Partial (the article reports examples he gave — an attack on the electricity system that "causes a massive brownout," or an incident that brings down the financial system for a week; the threshold is not specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | Carried in the article as remarks made to the reporter (hence the secondary tier). The comma at the end of the quotation is as in the original. The article states that the event meant is not a nuclear incident. The speaker of row 011 |

(Added on December 27, 2026)

### 028 "AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027 / 2026-11-10"

| Column | Content |
|---|---|
| ID | 028 |
| Row name (formal) | AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027 / 2026-11-10 |
| Speaker | AI Futures Project (Eli Lifland, Brendan Halstead, Daniel Kokotajlo and 3 others) |
| Date of statement | 2026-11-10 |
| Note on date | The page metadata (published time) is 2026-11-11T01:15:14+09:00, which is 2026-11-10 in UTC. Viewed from Japan the page displays "Nov 11, 2026" |
| Medium | AI Futures Project blog, "Q3.5 Timelines Update: Looks Like the Intelligence Explosion Will Happen in 2027 After All" |
| Verbatim quotation | Now, all of us forecast that Superhuman AI Researcher (SAR) will likely arrive at some point in 2027 (assuming no substantial deliberate slowdown). |
| Preceding sentence | SAR is roughly the point at which a company would rather fire all their human researchers and rely solely on automated AI researchers than have a team of the best human researchers in the world with no AIs. |
| Following sentence | We also predict a 35-65% chance that Top-Expert-Dominating AI (TED-AI), AIs that can automate all white-collar work, will arrive before 2028. |
| Primary URL | https://blog.aifutures.org/p/q35-timelines-update-looks-like-the |
| Retrieval evidence | Q3.5 Timelines Update: Looks Like the Intelligence Explosion Will Happen in 2027 After All (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (within 2027) |
| Subject | Yes (arrival of a Superhuman AI Researcher (SAR)) |
| Magnitude | Yes (defined in footnote 1: "an AI that matches the research taste of the best human researchers at an AGI company and can fully automate its coding") |
| Resolution condition | Partial ("likely," conditional on no substantial deliberate slowdown; a definition exists, but no procedure for confirming that an AI inside a company meets it) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | Footnote markers 1 to 3 are omitted. The preceding paragraph states, "Previously, Daniel, the most bullish of us, assigned a 50% chance of Superhuman AI Researcher (SAR) before 2029," so the authors themselves describe a change from an earlier expectation. Daniel Kokotajlo, the speaker of row 013, is one of the authors. The change is recorded in Chapter 6 |

(Added on December 27, 2026)

### 029 "Jakub Pachocki / An avalanche of fundamental pretraining advancements as soon as 2027 / 2026-11-22"

| Column | Content |
|---|---|
| ID | 029 |
| Row name (formal) | Jakub Pachocki / An avalanche of fundamental pretraining advancements as soon as 2027 / 2026-11-22 |
| Speaker | Jakub Pachocki (Chief Scientist, OpenAI) |
| Date of statement | 2026-11-22 |
| Note on date |  |
| Medium | His article on the official OpenAI site, "Perplexity and Intelligence" |
| Verbatim quotation | While this field relies more on experimentation, there is a long history of simple insights being missed for years; and so as soon as 2027 we could conceivably see a similar avalanche of fundamental pretraining advancements. |
| Preceding sentence | Having experienced that allows us to extrapolate—such a sudden transformation is plausible in deep learning research too. |
| Following sentence | While I expect AI will also significantly contribute to progress on alignment and monitoring, I think that progress is unlikely to be fast enough to allow the full potential acceleration in pretraining. |
| Primary URL | https://openai.com/index/perplexity-and-intelligence/ |
| Retrieval evidence | Perplexity and Intelligence \| OpenAI (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Partial ("as soon as 2027"; only the earliest time is given, not a time by which) |
| Subject | Yes (fundamental advancements in pretraining) |
| Magnitude | Partial ("avalanche"; no measurable scale stated) |
| Resolution condition | No ("could conceivably": a statement of possibility; what would count as an avalanche is not stated) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | Footnote marker 5 at the end of the quotation is omitted. "Similar" refers to the experience, described in the same paragraph, of models producing results on open problems in mathematics one after another. The article contains another statement ("we should expect further transformative capabilities as we enter the ~0.68-0.7 log-perplexity window"; no deadline). A co-author of the paper in row 012 |

(Added on December 27, 2026)

### 030 "Mustafa Suleyman / Self Sustaining Agents able to generate their own revenues in 2027 / 2026-12-06"

| Column | Content |
|---|---|
| ID | 030 |
| Row name (formal) | Mustafa Suleyman / Self Sustaining Agents able to generate their own revenues in 2027 / 2026-12-06 |
| Speaker | Mustafa Suleyman (Chief Executive Officer, Microsoft AI) |
| Date of statement | 2026-12-06 |
| Note on date | The posting time derived from the post ID is 2026-12-06T03:50:13Z (UTC) |
| Medium | His own post on X |
| Verbatim quotation | Next year they’ll be able to generate their own revenues, own assets (probably crypto), use their profits to buy their own compute and operate with increasing autonomy. |
| Preceding sentence | But another concern I have had for a while is the arrival of SSAs (Self Sustaining Agents). |
| Following sentence | This would be a treacherous turn. |
| Primary URL | https://x.com/mustafasuleyman/status/2129423138874401075 |
| Retrieval evidence | Mustafa Suleyman on X: "We are all very fixated on RSI. ..." (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (next year / within 2027) |
| Subject | Yes (SSAs, Self Sustaining Agents) |
| Magnitude | No |
| Resolution condition | Partial ("be able to": a statement of capability; confirmable if such agents appear, but the level of revenue or autonomy that qualifies is not specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | "They" refers to the SSAs of the preceding sentence. The same post quotes a benchmark by Andon Labs in which AI agents run businesses. The speaker of rows 021 and 031 |

(Added on December 27, 2026)

### 031 "Mustafa Suleyman / Models exceeding human-level performance on many, if not most, digital knowledge work tasks by 2028 / 2026-12-07"

| Column | Content |
|---|---|
| ID | 031 |
| Row name (formal) | Mustafa Suleyman / Models exceeding human-level performance on many, if not most, digital knowledge work tasks by 2028 / 2026-12-07 |
| Speaker | Mustafa Suleyman (Chief Executive Officer, Microsoft AI) |
| Date of statement | 2026-12-07 |
| Note on date | The article is dated 7 December 2026 and places the remarks "on Monday"; 7 December 2026 was a Monday |
| Medium | On-stage remarks at Fortune Brainstorm AI, San Francisco (interviewer: Jeremy Kahn), as reported by Fortune |
| Verbatim quotation | exceed human-level performance on many, if not most, digital knowledge work tasks, “I think likely in ’27, but certainly by ’28. |
| Preceding sentence | (the article's narration; no sentence by the speaker retrieved) |
| Following sentence | (the article's narration; no sentence by the speaker retrieved) |
| Primary URL | https://fortune.com/2026/12/07/microsoft-ai-mustafa-suleyman-claude-chatgpt-suffer-consciousness-human-level-performance-2028-brainstorm-ai/ |
| Retrieval evidence | No, you can’t make Claude or ChatGPT ‘suffer’: Microsoft’s AI chief on the consciousness debate \| Fortune (accessed 2026-12-27, passage retrieved) |
| Source tier | secondary |
| Deadline | Yes (likely in 2027, certainly by 2028 / 2028-12-31) |
| Subject | Yes (digital knowledge work tasks) |
| Magnitude | Partial ("many, if not most"; no proportion stated) |
| Resolution condition | Partial (which tasks or tests measure "human-level performance" is not specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | The subject ("models") comes from the article's narration. The extra opening quotation mark inside the quotation is as printed in the article. The article describes this as roomier than his February forecast to the Financial Times (that most tasks involving sitting down at a computer would be fully automated within a year or 18 months); the primary source of the February statement is not yet recorded in the registry as of this registration. The speaker of rows 021 and 030 |

(Added on December 27, 2026)

### 032 "Casey Newton / At least one frontier lab reporting by the end of 2027 that AI leads the majority of its research / 2026-12-17"

| Column | Content |
|---|---|
| ID | 032 |
| Row name (formal) | Casey Newton / At least one frontier lab reporting by the end of 2027 that AI leads the majority of its research / 2026-12-17 |
| Speaker | Casey Newton (founder and reporter, Platformer) |
| Date of statement | 2026-12-17 |
| Note on date | The page displays "17 Dec 2026." The page metadata (published time) is 2026-12-18T01:22:44Z (UTC) |
| Medium | His newsletter Platformer, "7 predictions for 2027" |
| Verbatim quotation | By the end of 2027, at least one frontier lab will report that AI leads the majority of its research, with humans supervising rather than doing the work. |
| Preceding sentence | Barring industrywide agreement (or government orders) to “pace the frontier,” I see little reason to doubt him. |
| Following sentence | Epoch AI's Capabilities Index, which rolls dozens of benchmarks into a single score, has risen about 14 points a year since reasoning models arrived in late 2024. |
| Primary URL | https://www.platformer.news/7-predictions-for-2027/ |
| Retrieval evidence | 7 predictions for 2027 (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2027-12-31) |
| Subject | Yes (a frontier lab's report on its own research) |
| Magnitude | Yes (at least one lab / the majority of its research) |
| Resolution condition | Partial (whether a report exists can be confirmed, but the scope of "frontier lab" and how "AI leads" is measured are not specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | "Him" in the preceding sentence is Jack Clark; the sentence before it refers to the expectation recorded as row 015. The article notes that Anthropic reported Claude "leads" 26 percent of its AI research and development work. A separate forecast from rows 033 and 034 in the same article |

(Added on December 27, 2026)

### 033 "Casey Newton / The best model passing 200 on the Epoch Capabilities Index by the end of 2027 / 2026-12-17"

| Column | Content |
|---|---|
| ID | 033 |
| Row name (formal) | Casey Newton / The best model passing 200 on the Epoch Capabilities Index by the end of 2027 / 2026-12-17 |
| Speaker | Casey Newton (founder and reporter, Platformer) |
| Date of statement | 2026-12-17 |
| Note on date | The page displays "17 Dec 2026." The page metadata (published time) is 2026-12-18T01:22:44Z (UTC) |
| Medium | His newsletter Platformer, "7 predictions for 2027" |
| Verbatim quotation | I predict that by the end of 2027, the best model will crack 200, which would represent roughly two years of progress packed into one. |
| Preceding sentence | Today's top model, Anthropic's Claude Fable 5.2, scores about 173. |
| Following sentence | (none; followed by the heading of the next prediction) |
| Primary URL | https://www.platformer.news/7-predictions-for-2027/ |
| Retrieval evidence | 7 predictions for 2027 (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2027-12-31) |
| Subject | Yes (the score of the best model on Epoch AI's Capabilities Index; the index is named two sentences earlier) |
| Magnitude | Yes (above 200) |
| Resolution condition | Yes (whether the score published by a third party, Epoch AI, exceeds 200) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | According to the preceding sentence the score at the time was about 173. How a change in the index's methodology would be handled is not stated. A separate forecast from rows 032 and 034 in the same article |

(Added on December 27, 2026)

### 034 "Casey Newton / The best Chinese model trailing the best American one by at least nine months by the end of 2027 / 2026-12-17"

| Column | Content |
|---|---|
| ID | 034 |
| Row name (formal) | Casey Newton / The best Chinese model trailing the best American one by at least nine months by the end of 2027 / 2026-12-17 |
| Speaker | Casey Newton (founder and reporter, Platformer) |
| Date of statement | 2026-12-17 |
| Note on date | The page displays "17 Dec 2026." The page metadata (published time) is 2026-12-18T01:22:44Z (UTC) |
| Medium | His newsletter Platformer, "7 predictions for 2027" |
| Verbatim quotation | So here's my prediction: by the end of 2027, the best Chinese model will trail the best American one by at least nine months on Epoch AI's capabilities index, up from roughly seven today. |
| Preceding sentence | (Chinese labs have since moved on to Gemini; I expect Google will bring an end to that, too.) |
| Following sentence | There will still be plenty of cheap, capable open-weight models from DeepSeek, Alibaba, and Moonshot, but the AI race will remain the US’ to lose. |
| Primary URL | https://www.platformer.news/7-predictions-for-2027/ |
| Retrieval evidence | 7 predictions for 2027 (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2027-12-31) |
| Subject | Yes (the gap between the best Chinese and the best American model) |
| Magnitude | Yes (at least nine months) |
| Resolution condition | Partial (the index is named, but how a gap in scores is converted into months is not specified) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | A separate forecast from rows 032 and 033 in the same article |

(Added on December 27, 2026)

### 035 "Anton Chuvakin / Fewer than 25% of production agent deployments using task-scoped, expiring credentials in 2027 / 2026-12-21"

| Column | Content |
|---|---|
| ID | 035 |
| Row name (formal) | Anton Chuvakin / Fewer than 25% of production agent deployments using task-scoped, expiring credentials in 2027 / 2026-12-21 |
| Speaker | Anton Chuvakin (Vice President, Security Product Management, Cisco) |
| Date of statement | 2026-12-21 |
| Note on date |  |
| Medium | His article on the official Cisco blog, "Objects at Rest Stay at Rest: 5 Security Predictions for 2027" |
| Verbatim quotation | Fewer than 25% of production deployments will use task-scoped credentials that expire when the task ends. |
| Preceding sentence | As agents leave pilots in 2027, most will inherit a human’s role and access, or the broad access once handed to workloads. |
| Following sentence | Expiring delegation takes integration work. |
| Primary URL | https://blogs.cisco.com/security/objects-at-rest-stay-at-rest-5-security-predictions-for-2027 |
| Retrieval evidence | Objects at Rest Stay at Rest: 5 Security Predictions for 2027 - Cisco Blogs (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (2027, from the preceding sentence) |
| Subject | Yes (production deployments of AI agents) |
| Magnitude | Yes (fewer than 25%) |
| Resolution condition | Partial (the scoring table in the article gives "2027 enterprise IAM or Cisco Duo survey," without fixing which of the two decides) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | The author attaches a confidence level to the heading of each prediction; this one is 75%. The quotation itself is unhedged and contains no probability. The article says each prediction will be graded publicly in December 2027. Cisco sells products that govern agents' credentials (as stated in the article) |

(Added on December 27, 2026)

### 036 "Anton Chuvakin / A named enterprise publicly confirming in 2027 a breach that started with a malicious agent tool / 2026-12-21"

| Column | Content |
|---|---|
| ID | 036 |
| Row name (formal) | Anton Chuvakin / A named enterprise publicly confirming in 2027 a breach that started with a malicious agent tool / 2026-12-21 |
| Speaker | Anton Chuvakin (Vice President, Security Product Management, Cisco) |
| Date of statement | 2026-12-21 |
| Note on date |  |
| Medium | His article on the official Cisco blog, "Objects at Rest Stay at Rest: 5 Security Predictions for 2027" |
| Verbatim quotation | In 2027, a named enterprise publicly confirms a breach that started with a malicious or compromised MCP server, plugin or agent skill that its own developers or employees installed. |
| Preceding sentence | The last two are about where something finally gives. |
| Following sentence | Agent tool registries look like early package managers, with fewer reviewers and broader permissions—and packages that can read the inbox, call the APIs and act on the user’s behalf. |
| Primary URL | https://blogs.cisco.com/security/objects-at-rest-stay-at-rest-5-security-predictions-for-2027 |
| Retrieval evidence | Objects at Rest Stay at Rest: 5 Security Predictions for 2027 - Cisco Blogs (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (within 2027) |
| Subject | Yes (a breach of an enterprise that started with a third-party tool for AI agents) |
| Magnitude | Yes (public confirmation by one named enterprise) |
| Resolution condition | Yes (whether such a public confirmation is made) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | The author attaches a confidence level to the heading of each prediction; this one is 60%. The quotation itself is unhedged and contains no probability. The article says each prediction will be graded publicly in December 2027. The text sets the bar as "a named enterprise, not a research demo; public confirmation through a filing, regulator notice or post-mortem; a malicious or compromised tool—not merely a buggy one—installed by the victim’s own people; and real losses." "Real losses" is a condition not present in the quotation, and no amount is stated |

(Added on December 27, 2026)

### 037 "Anton Chuvakin / Open-weight models reaching 45% or more of enterprise token usage in September 2027 / 2026-12-21"

| Column | Content |
|---|---|
| ID | 037 |
| Row name (formal) | Anton Chuvakin / Open-weight models reaching 45% or more of enterprise token usage in September 2027 / 2026-12-21 |
| Speaker | Anton Chuvakin (Vice President, Security Product Management, Cisco) |
| Date of statement | 2026-12-21 |
| Note on date |  |
| Medium | His article on the official Cisco blog, "Objects at Rest Stay at Rest: 5 Security Predictions for 2027" |
| Verbatim quotation | As agents multiply token bills in 2027, enterprises move a much bigger share of AI work to cheaper open-weight models: from about a third of enterprise token usage to 45% or more, as measured by ETR in September 2027. |
| Preceding sentence | This is the contentious one. |
| Following sentence | For context, ETR’s September 2026 survey put the open-weight share at 34%, up from 23% a year earlier, with respondents expecting 41% within 12 months. |
| Primary URL | https://blogs.cisco.com/security/objects-at-rest-stay-at-rest-5-security-predictions-for-2027 |
| Retrieval evidence | Objects at Rest Stay at Rest: 5 Security Predictions for 2027 - Cisco Blogs (accessed 2026-12-27, passage retrieved) |
| Source tier | primary |
| Deadline | Yes (September 2027) |
| Subject | Yes (the share of open-weight models in enterprise AI token usage) |
| Magnitude | Yes (45% or more) |
| Resolution condition | Yes (whether the September 2027 survey by the research firm ETR gives 45% or more) |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | The author attaches a confidence level to the heading of each prediction; this one is 55%. The quotation itself is unhedged and contains no probability. The article says each prediction will be graded publicly in December 2027. The following sentence gives the September 2026 value of the same survey as 34%, and respondents' own expectation for 12 months later as 41% |

(Added on December 27, 2026)

### 038 "Gary Marcus / No AGI within 2027 / 2026-12-23"

| Column | Content |
|---|---|
| ID | 038 |
| Row name (formal) | Gary Marcus / No AGI within 2027 / 2026-12-23 |
| Speaker | Gary Marcus (cognitive scientist, Professor Emeritus, New York University) |
| Date of statement | 2026-12-23 |
| Note on date | Date the episode was released. Secondary reporting (Benzinga) says "in an episode released Wednesday"; 23 December 2026 was a Wednesday |
| Medium | Remarks on the programme "All Things Markets" (host: Anthony Scaramucci), as reported by Benzinga |
| Verbatim quotation | My number one prediction for 2027 is that we won’t get there in 2027. |
| Preceding sentence | (the article's narration; no sentence by the speaker retrieved) |
| Following sentence | You still have a lot of fundamental conceptual discoveries to make that we haven’t made. |
| Primary URL | https://www.benzinga.com/markets/tech/26/12/64426342/elon-musk-says-superhuman-ai-is-coming-by-2027-gary-marcus-says-not-so-fast-warns-ai-stocks-could-continue-to-deflate |
| Retrieval evidence | Elon Musk Says Superhuman AI Is Coming by 2027, Gary Marcus Says Not So Fast: Warns AI Stocks Could ‘Cont - Benzinga (accessed 2026-12-27, passage retrieved) |
| Source tier | secondary |
| Deadline | Yes (within 2027) |
| Subject | Partial (that "there" means AGI comes from the article's narration; "AGI" has no agreed definition across the field) |
| Magnitude | No |
| Resolution condition | No |
| Deadline status | Not yet elapsed |
| Forecaster's own later assessment | (none; deadline not yet elapsed) |
| Facts stated in primary sources | (not yet recorded as of registration on 2026-12-27) |
| Pre- / post-resolution | Pre-resolution |
| Registration commit | `db6ba99c298cb5b52ae3dd7d197ec114c94d0303` |
| Notes | The article omits, with an ellipsis, what stands between the quotation and the following sentence. The speaker lists his forecasts for 2027 in "Nine predictions for 2027 from a generative AI realist," dated 21 December 2026 (https://garymarcus.substack.com/p/nine-predictions-for-2027-from-a ), but the forecasts themselves are behind a paywall and have not been reached. Row 005 is his forecast on the same subject for 2025 |

---

## The machine-readable files

(Corrected on September 16, 2026)

"The eight rows of this chapter" was changed to "The rows of this chapter."
Rows 009 and 010 were added, so the number of rows is no longer eight.

The rows of this chapter are emitted, from the same data, into two further files.

- `data/registry.json` — **the canonical registry.** For reading from a program. Column definitions and operating rules precede the rows, and every column label carries both a Japanese and an English form
- `data/registry.csv` — openable in a spreadsheet. Generated from the canonical file. First line column names, subsequent lines the rows. Encoded UTF-8 with BOM

(Added on November 22, 2026)

An outcome is appended to `outcomes` in the canonical file as a separate record, without rewriting the row.
The outcome-layer columns of `data/registry.csv` keep their values as registered. Appended outcomes are also emitted to the following file.

- `data/outcomes.csv` — the list of appended outcomes. Each line is one appending, with the row ID, the formal name, the date appended and the three outcome-layer columns. Generated from the canonical file. Encoded UTF-8 with BOM

**There is one registry, shared by the Japanese and English editions.** The statement layer — verbatim quotation and the sentences before and after — is held in the original language and is identical in both. Only the form and outcome layers carry separate Japanese and English columns. A reader arriving from either edition opens the same file and cites the same row.

The prose tables and the two files **are updated in the same commit.** A state in which one is newer than the other does not exist under this book's operating rules. A reader may open `data/registry.csv` without reading the prose at all.

## The procedure for appending

When a row is added, the author works in this order.

1. Assemble the formal name. Without all three of speaker, subject and content, and date, no row can be raised
2. Fill the statement layer from the primary source: verbatim text, the sentence before and after, URL, retrieval evidence
3. Fill the form layer by looking only at the verbatim text: presence or absence of deadline, subject, magnitude, resolution condition
4. Leave the outcome layer empty at registration, as a rule. Empty if the deadline has not passed. Empty also if the deadline has passed but the author's later assessment has not been reached
5. Mark pre- or post-resolution
6. Update `data/registry.json`, regenerate `data/registry.csv` from it, and update the prose tables in both editions together, recording them as the **registration commit**, signed
7. When the outcome becomes known, append a row filling the outcome layer, recorded separately as the **outcome commit**

The separation of steps 4 and 7 is the implementation of pre-resolution recording.

### References

Primary URLs for the eight rows appear in each row's table. Listed here are sources consulted outside the rows.

- Future of Life Institute, "FAQs about FLI's Open Letter Calling for a Pause on Giant AI Experiments." https://futureoflife.org/ai/faqs-about-flis-open-letter-calling-for-a-pause-on-giant-ai-experiments/
- Future of Life Institute, "Future of Life Institute Newsletter: Pause Giant AI Experiments!," May 2023. https://futureoflife.org/newsletter/future-of-life-institute-newsletter-pause-giant-ai-experiments/
- AI 2027 Tracker, "Superhuman coder emerges." https://ai2027-tracker.com/predictions/superhuman-coder/ (source of the definition quoted in row 006)
- FutureSearch, "AI 2027 Six Months Later: Karpathy, Kokotajlo, and Shifting AGI Timelines." https://futuresearch.ai/blog/ai-2027-6-months-later/
- Gary Marcus, "Why the collapse of the Generative AI bubble may be imminent," 3 August 2024. https://garymarcus.substack.com/p/why-the-collapse-of-the-generative

---

# Chapter 5: Those who scored themselves

The outcome layer of this book carries no verdict by the recorder. It carries what the forecaster said afterwards about their own forecast.

Who, then, said something? Of the eight rows in the first edition, five carry an assessment by their author. This chapter sets those five side by side, by speaker, and records **how each treated their own forecast** — in their own words.

One thing first. This chapter does not praise those who scored themselves, and does not reproach those who did not. It sets down **who said what, and when.**

---

## Rows carrying the author's later assessment

- 001 "Future of Life Institute / Call to pause training of AI systems more powerful than GPT-4 for six months / 2023-03-22"
- 002 "Gary Marcus / No mindblowing GPT within 2024 / 2024-03-31"
- 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31"
- 005 "Gary Marcus / No AGI within 2025 / 2025-01-09"
- 006 "AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03"

Three speakers: the Future of Life Institute, Gary Marcus, and the AI Futures Project.

## Rows carrying none

- 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03" — the deadline has passed. This book has not reached a statement in which the author revisits this particular forecast
- 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22" — deadline not yet elapsed
- 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09" — deadline not yet elapsed

That two rows whose deadlines have not arrived carry no assessment is unremarkable. For 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse," the book has merely failed to reach one. It does not write that none exists.

(Added on November 22, 2026)

- 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15" — the deadline has passed (the week of 21 to 27 September 2026). As of 22 November 2026, this book has not reached a statement in which the speaker revisits this particular forecast

---

## Future of Life Institute — an organisation writing one year on

The body that demanded a six-month pause on 22 March 2023 published, exactly one year later on 22 March 2024, a piece titled "The Pause Letter: One year later."

> Over the last 12 months developers of the most advanced systems have revealed beyond all doubt that their primary commitment is to speed and their own competitive advantage.

The same piece notes that even companies taking safety seriously experiment aggressively until the experiments become manifestly dangerous, and closes by stating that safety and responsibility will have to be imposed from outside.

Three facts are recorded here. **The party that made the demand looked back one year after the deadline.** **That looking-back states, in its own words, that the demand was not met.** **The subject looking back is an organisation, not an individual.**

The third differs from the other rows. For an organisation to publish the outcome of its own demand requires internal agreement. FLI reached it and published.

## Gary Marcus — one person, three times

Marcus holds four rows in this registry. Three of them he has written about afterwards. And the manner differs each time.

### First — moving the date (3 August 2024)

In 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse," Marcus wrote that the bubble might start to pop by this time next year — around March 2025. Five months later he wrote:

> I just wrote a hard-hitting essay for WIRED predicting that the AI bubble will collapse in 2025 — and now I wish I hadn't. Clearly, I got the year wrong. It's going to be days or weeks from now, not months.

He wrote that he got the year wrong. The direction of the error, by his own account, was that he had been too late: in his view the collapse would come sooner. This book registers the revised forecast separately as 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse."

In the same piece, Marcus makes a second assessment.

> In March of this year, I made a series of seven predictions about how this year would go. Every one of them has held firm

Of seven forecasts from March, he states that every one has held. **Within a single piece sit both "I got the year wrong" and "every one of them has held firm."** This book records both: the first in the outcome layer of 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse," the second in the notes field of 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse."

### Second — adjudicating (9 January 2025)

On 002 "Gary Marcus / No mindblowing GPT within 2024," nine months later, he wrote:

> Last March I predicted that it wouldn't arrive in 2024. It didn't.

Two sentences. The fact of having forecast, and the result. Those two sentences fill the outcome layer of that row.

As Chapter 3 showed, the forecast carried no resolution condition. What a "mindblowing" GPT would be was never written down. No third party can settle it. **The person who settled it was its author.** This book placed that settlement as it stands.

### Third — counting and scoring (January 2026)

In January 2026, Marcus published a tally of the forecasts he had made for 2025.

> Overall, by my count, sixteen of my seventeen "high confidence" predictions about 2025 proved to be correct.

"By my count," he writes. The counting and the judgement of correctness are both his.

The format matches Rodney Brooks's annual scorecard, treated in Chapter 7: a forecaster lists their own forecasts, scores them, and publishes the result. This book places the piece in the outcome layer of 005 "Gary Marcus / No AGI within 2025." The complete URL of that piece has not been recorded as of the first edition, and will be appended once reached.

### The three differ

The same person handled his own forecasts three times, in three ways.

- August 2024 — **revision.** He moved a deadline and issued a new forecast
- January 2025 — **adjudication.** Of one forecast, he wrote that it had not arrived
- January 2026 — **scoring.** He counted several forecasts and stated how many of how many

This book records these as three types of the author's later assessment. A revision does not close an outcome; it produces the next forecast. An adjudication closes one row. A scoring closes several at once. Of the three, only adjudication and scoring fill an outcome layer without the recorder intervening. A revision produces a new row, and so returns to the statement layer.

## AI Futures Project — a median that moved

Daniel Kokotajlo, lead author of 006 "AI Futures Project / Superhuman coder reached in March 2027," stated roughly six months after publication that his own estimate had shifted.

> When AI 2027 was published my median was 2028, now it's slipped to 2029 as a result of improved timelines models & slightly slower than expected progress in general

The word "median" is his. Kokotajlo holds the timing of an event not as a single year but as a probability distribution, and says the midpoint of that distribution moved by a year. "Slipped" is also his word.

This book attaches two reservations to the statement.

First: the book records it not from Kokotajlo's own post but by way of an article from the co-authoring organisation FutureSearch. **The source tier is secondary.**

Second: the "median" referred to may not be the same thing as the deadline in 006 "AI Futures Project / Superhuman coder reached in March 2027" — the superhuman coder of March 2027 — but a broader estimate. The FutureSearch article itself notes that these quotations do not specifically concern the arrival of superhuman coding. This book places the statement in that row's outcome layer while recording the note alongside it.

---

## What this chapter shows

Of the five rows carrying a later assessment, **four record the author saying that they revised, that it did not arrive, or that the estimate slipped; one records the author saying it was correct.** That is a count over the eight rows of the first edition, and it may change as rows accumulate.

One further observation. Chapter 3 counted two rows carrying all four requisites. Of those two, only the FLI row has passed its deadline, and FLI wrote an assessment. Of the four rows missing requisites whose deadlines have passed, three carry an assessment by Marcus.

In other words, **authors look back on well-formed and ill-formed forecasts alike.** Whether someone looks back is not determined by the form of the forecast. It is determined by who made it. This is an observation confined to the eight rows of the first edition.

The reason for this chapter is to show the reader how the outcome layer comes to be filled. As the registry grows and deadlines arrive in succession, whether outcome layers fill depends on whether the names in this chapter multiply.

### References

- Future of Life Institute, "The Pause Letter: One year later," 22 March 2024. https://futureoflife.org/ai/the-pause-letter-one-year-later/
- Gary Marcus, "Why the collapse of the Generative AI bubble may be imminent," 3 August 2024. https://garymarcus.substack.com/p/why-the-collapse-of-the-generative
- Gary Marcus, "AGI isn't coming in 2025, and GPT-5 probably isn't either," 9 January 2025. https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5
- Gary Marcus, "Six (or seven) predictions for AI 2026 from a Generative AI realist," January 2026. (complete URL not recorded as of the first edition)
- FutureSearch, "AI 2027 Six Months Later: Karpathy, Kokotajlo, and Shifting AGI Timelines." https://futuresearch.ai/blog/ai-2027-6-months-later/

---

# Chapter 6: The record of revisions

A forecast can change after it is issued.

The same person, on the same subject, moves a deadline. Changes a figure. Adds a condition. This book calls that a revision, and holds the state before and the state after as separate rows. This chapter sets those pairs side by side.

It sets them side by side and no more. **This book does not write in prose which direction a revision moved.** Place the dates and figures next to each other and the reader sees it. To put what is visible into words would make the book a commentary rather than a record.

---

## What counts as a revision

This book records as a revision anything meeting all three conditions.

1. **The same speaker**
2. **on the same subject**
3. later **changed** the deadline, the magnitude, or the resolution condition of an earlier forecast

Lacking any one, it is not a revision.

## What does not count

Three things are easily confused with revision.

**An adjudication is not a revision.** "Last March I predicted that it wouldn't arrive in 2024. It didn't." — that closes the outcome of 002 "Gary Marcus / No mindblowing GPT within 2024"; it does not change the forecast. Chapter 5 treated it.

**A scoring is not a revision.** "Sixteen of seventeen proved correct" closes several forecasts at once; none of them changed. Chapter 5 treated it too.

**A new forecast in the same direction is not a revision.** In 005 "Gary Marcus / No AGI within 2025," Marcus wrote that AGI would not arrive in 2025; in January 2026 he wrote that it would not arrive in 2026 (or 2027) either. That does not alter the earlier forecast; it sets a new deadline after the old one passed. This book treats it not as a revision but as a **continuation**, registered as a separate row. The first edition does not include the later one.

The difference lies in **whether the change was made while the earlier forecast was still live, or whether a new one was issued after the deadline had passed.** The former withdraws and replaces. The latter leaves the earlier forecast standing and adds. In the registry, the former marks the earlier row "revised by the author"; the latter does not.

---

## Revisions recorded in the first edition — two

### Timing of the generative-AI bubble collapse — Gary Marcus

- **Before**: 003 "Gary Marcus / Timing of the start of the generative-AI bubble collapse / 2024-03-31"
- **After**: 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03"

| | Before | After |
|---|---|---|
| Date of statement | 31 March 2024 | 3 August 2024 |
| Deadline | around March 2025 (by this time next year) | days or weeks from now |
| Approximate date | March 2025 | August–September 2024 |
| Condition | present (if no true quantum leap by end of 2024) | none |
| Magnitude | none | none |
| Resolution condition | none | none |

The interval between them is 125 days.

**The reason the author attached to the revision:**

> Clearly, I got the year wrong.

This book records that sentence as the reason for the revision. It was the author who wrote "got wrong," and the author who specified what was wrong — the year. The recorder writes nothing further.

The conditional clause attached to the earlier row — that nobody release a true quantum leap by the end of 2024 — is absent from the later one. The revision dropped the condition. That too is visible in the "condition" line of the table, and this book does not write what it means.

### Median for the arrival of superhuman AI — Daniel Kokotajlo

- **Before**: Kokotajlo's median at the time of publication of 006 "AI Futures Project / Superhuman coder reached in March 2027 / 2025-04-03"
- **After**: Kokotajlo's statement of around October 2025

| | Before | After |
|---|---|---|
| Date of statement | 3 April 2025 (publication of the document) | around October 2025 |
| Median | 2028 | 2029 |
| Source tier | secondary (primary document not reached) | secondary (via co-authoring organisation FutureSearch) |

The interval is roughly six months.

**The reason the author attached to the revision:**

> as a result of improved timelines models & slightly slower than expected progress in general

Two reasons are given. That the models used for forecasting improved. That progress was slightly slower than expected. **The author places the cause of the revision both on the side of his own method and on the side of the world.** This book records the sentence as it stands.

The two reservations set out in Chapter 5 apply here unchanged. The source is secondary. Whether the "median" refers to the same event as the deadline in 006 "AI Futures Project / Superhuman coder reached in March 2027" cannot be confirmed; FutureSearch itself notes that the quotations do not specifically concern the arrival of superhuman coding. This book therefore records the pair not as "a revision of 006" but as **"a revision, by the lead author of 006, of a related median."** It sits in that row's outcome layer, with the distinction stated in the notes.

(Added on December 27, 2026)

### Arrival of a superhuman AI researcher — AI Futures Project

- **Before**: 013 "Daniel Kokotajlo / About 50% chance that AIs do the whole research process by the end of 2028 / 2026-09-30"
- **After**: 028 "AI Futures Project / Superhuman AI Researcher likely to arrive at some point in 2027 / 2026-11-10"

| | Before | After |
|---|---|---|
| Date of statement | 30 September 2026 | 10 November 2026 |
| Speaker | Daniel Kokotajlo | AI Futures Project (six authors, including Kokotajlo) |
| Deadline | by end of 2028 | at some point in 2027 |
| Strength | about 50% chance | likely |
| Condition | none | present (assuming no substantial deliberate slowdown) |
| Source tier | primary | primary |

The interval is 41 days.

**The reason the authors attached to the revision:**

> While there were many factors and sources of evidence that influenced us, the single biggest source was the METR report.

The same post states the earlier expectation as "Previously, Daniel, the most bullish of us, assigned a 50% chance of Superhuman AI Researcher (SAR) before 2029."

The subject of 013 is AIs doing "the whole research process"; the subject of 028 is a "Superhuman AI Researcher (SAR)." The two terms are not identical. This book records the pair as "a revision, by the speaker of 013, of a related expectation."

This revision occurred after 013 was registered as pre-resolution on 29 October 2026. Unlike the two in the first edition, the earlier row was in this book before it was revised.
Row 013 keeps its values as registered.

---

## What it takes for a revision to survive in the record

For a revision to enter the registry, **the earlier forecast must have been recorded before it was revised.**

That sounds obvious, but most forecasts do not meet the condition. When a forecast is issued, nobody records it. When it is revised, the earlier text is deleted, or overwritten, or forgotten. What remains is the later text, which then becomes what was "always said."

Both revisions in the first edition occurred before this book began recording. The earlier texts survive because **both authors wrote in the open and did not remove them afterwards.** Marcus's March 2024 piece remains at the same URL in September 2026. Kokotajlo's median of 2028 is preserved inside a co-author's article.

Revisions occurring after this book's publication do not depend on that. If the earlier row is registered here as pre-resolution, the record of the earlier state survives even if the original text disappears. **This is what pre-resolution recording, set out in Chapter 1, means for revisions.**

## What is not recorded

Candidate revisions the book has not reached, and therefore does not record, in the first edition. It does not write that they do not exist; it writes that they have not been reached.

- **The AI Futures Project's response to criticism.** A quantitative critique of their model was published on LessWrong in June 2025, and the AI Futures Project is reported to have published a response updating the median and probability mass for the arrival of the superhuman coder. This book has not reached the primary source of that response. Once reached, it may be recordable, with dates and figures, as a revision of 006 "AI Futures Project / Superhuman coder reached in March 2027"
- **Gary Marcus's WIRED piece.** In 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse," the author states that he wrote an essay for WIRED predicting the AI bubble would collapse in 2025. This book has not reached that essay. Once reached, a further row would sit between 003 and 004

---

## What this chapter shows

What the two revisions share is that **the author wrote the reason in a single sentence.** "I got the year wrong." "Improved models and slightly slower progress." The reasons differ; the act of giving one does not.

In both cases, too, the earlier text was not deleted. The later text refers to the earlier. "I got the year wrong" presupposes that the reader can check which year. "My median was 2028" presupposes that the figure 2028 survives in the record.

A revision reads as a revision only while the thing revised is still there. Without it, the later text is simply a forecast. That is why this chapter exists.

### References

- Gary Marcus, "When will the GenAI bubble burst?," 31 March 2024. https://garymarcus.substack.com/p/when-will-the-genai-bubble-burst
- Gary Marcus, "Why the collapse of the Generative AI bubble may be imminent," 3 August 2024. https://garymarcus.substack.com/p/why-the-collapse-of-the-generative
- Gary Marcus, "AGI isn't coming in 2025, and GPT-5 probably isn't either," 9 January 2025. https://garymarcus.substack.com/p/agi-isnt-coming-in-2025-and-gpt-5
- FutureSearch, "AI 2027 Six Months Later: Karpathy, Kokotajlo, and Shifting AGI Timelines." https://futuresearch.ai/blog/ai-2027-6-months-later/

---


# Chapter 7: Records that came before — Brooks, Marcus, Metaculus

Writing forecasts down and checking them later is not something this book invented.

This chapter sets out the existing efforts that pair AI forecasts with their outcomes, **as descriptions of their mechanisms**. What is covered, whose forecasts, who decides admission, who adjudicates outcomes. No evaluation. The mechanism.

It then fixes where this book stands.

---

## Four types

The efforts that came before fall into four types.

| Type | Examples | Whose forecasts | Who adjudicates the outcome |
|---|---|---|---|
| Self-scoring | Rodney Brooks, Gary Marcus | The author's own | The author |
| Market | Metaculus | An aggregate of participants | The operator, by pre-stated resolution criteria |
| Survey | AI Impacts | A population of respondents | Nobody (outcomes are not tracked) |
| Third-party record | This book | Other people's | The forecaster, or a primary source |

## Self-scoring — Rodney Brooks

On 1 January 2018, the roboticist Rodney Brooks published dated forecasts in three areas: self-driving cars, robotics and AI, and human space travel. The deadlines extend to 1 January 2050. And he promised **to review his own forecasts every year on 1 January.** Thirty-two years.

The eighth annual update was published on 1 January 2026.

**The way forecasts are written** is fixed in three forms.

- **BY year** — it will happen by that year
- **NET year** — No Earlier Than. It will not happen before that year
- **NIML** — Not In My Lifetime. Not before 2050

**The way judgements are written** is fixed as well. As years pass, each forecast is coloured as accurate, too pessimistic, or too optimistic. From 2025 a fourth category, "hemming and hawing," was added — for cases where something that was said to take much longer appears to have happened, but the underlying achievement is not what was expected or delivered, typically because undisclosed humans remain in the loop.

And one sentence bears most directly on this book.

> I have not changed any of the text of the first three columns of the prediction tables since their publication on the first day of 2018.

The text of the forecasts does not change. Only the judgement columns are added each year. **This is the same practice this book called append-only in Chapter 1.** Before this book adopted it, one researcher had been applying it to his own forecasts for eight years.

The mechanism differs from this book's in two respects. **The forecasts are his own.** **The judgements are his own too.** He scores himself. In the 2026 update he summarises:

> The summary is that my predictions held up pretty well, though overall I was a little too optimistic.

"Pretty well" and "a little too optimistic" are both the judge's own words.

## Self-scoring — Gary Marcus

As Chapter 5 showed, Marcus scored seventeen of his own 2025 forecasts in January 2026 and reported sixteen correct.

The difference from Brooks lies in **the span of the forecasts and the fixity of the judgement.** Brooks issued thirty-two years of forecasts on day one and fixed three colours for judgement. Marcus issues forecasts annually and tallies them the following year, prefacing the count with "by my count."

What they share is that forecaster and judge are the same person.

## Market — Metaculus

Metaculus is a forecasting platform on which participants submit probabilities. The operator poses the questions, and each question carries a resolution criterion — what must happen for it to resolve yes — written in advance. Participants submit probabilities, and the aggregate is displayed as the question's current forecast. When the deadline arrives, the operator resolves it against the criterion.

**Where it overlaps with this book**: the resolution condition is written in advance, as part of the question. Of the four requisites in Chapter 1, a Metaculus question structurally always carries a deadline and a resolution condition.

**Where it differs**, in three respects. The forecasts are an aggregate of participants, not a named speaker. The adjudicator is the operator, not the forecaster. And **the questions are posed by the operator**, so a statement someone made to the world does not automatically become a question. Many of the statements in this registry — "pause for six months," "days or weeks from now" — could not stand as Metaculus questions in their given form.

This book has not, as of the first edition, reached individual Metaculus questions directly. That multiple AI-related questions exist, resolved and unresolved, is confirmed from third-party records; the wording and figures of specific questions will be registered as rows once reached.

## Survey — AI Impacts

AI Impacts has surveyed machine-learning researchers on when AI will reach certain milestones, in 2016, 2022 and 2023. Responses are aggregated as probability distributions — for example, the median year by which the probability of machines performing all human tasks reaches fifty per cent.

**Where it overlaps**: forecasts are collected and published.

**Where it differs**: **outcomes are not tracked.** A survey records the estimate of a population of researchers at a point in time. Whether that estimate later proved right is not the survey's object. A shift in the median between surveys is visible, but it is not a record of a revision; it is a different set of respondents answering separately.

This book has not registered the survey results in the first edition. Discrepancies have been reported between the figures on the primary page and those in a subsequent paper; the rows will be registered after direct verification.

---

## Where this book stands

**This book records the forecasts of others.** The author's own forecasts do not enter the registry. Unlike Brooks and Marcus.

**This book does not adjudicate.** The outcome layer holds only the forecaster's own later assessment and facts stated in primary sources. Unlike Brooks, Marcus and Metaculus. The Metaculus operator adjudicates against a criterion; this book takes on no such role. If the forecaster does not write it, the outcome layer stays empty.

**This book tracks outcomes.** Unlike AI Impacts.

**This book proves the moment of registration by signature.** The pre-resolution recording of Chapter 1. Brooks's declaration that he has not changed the first three columns must be trusted as his word; the rows here carry commit hashes that a third party can inspect on GitHub.

None of the four types combines **a third party recording other people's forecasts, filling outcomes only with the forecaster's words, and proving the moment of registration in verifiable form.** That is where this book sits.

## What it inherits from its predecessors

Standing in a different position does not mean owing nothing.

**Append-only** is what Brooks has practised for eight years. This book has only changed the guarantee from a personal declaration to a signed commit history.

**Writing the resolution condition first** comes from the structure of Metaculus questions. This book uses it not as a requirement on the person posing a question, but as an observation made about a statement — the fourth of the four requisites.

**The "hemming and hawing" category** — where something appears to have happened but is not what was promised — is Brooks's addition of 2025. This book does not adopt it: it does not adjudicate, and so holds no categories of adjudication. But the "triangle (requires interpretation)" marking in the resolution-condition field is an attempt to describe, from the side of form, the same situation that made Brooks reach for that category.

Without these predecessors, this book's design would not exist. This chapter is also the record of that.

### References

- Rodney Brooks, "Predictions Scorecard, 2026 January 01." https://rodneybrooks.com/predictions-scorecard-2026-january-01/
- Rodney Brooks, "Predictions Scorecard, 2025 January 01." https://rodneybrooks.com/predictions-scorecard-2025-january-01/
- Rodney Brooks, "Predictions Scorecard, 2021 January 01." https://rodneybrooks.com/predictions-scorecard-2021-january-01/
- Rodney Brooks, "Category: Dated Predictions." https://rodneybrooks.com/category/dated-predictions/
- Gary Marcus, "Six (or seven) predictions for AI 2026 from a Generative AI realist," January 2026. (complete URL not recorded as of the first edition)
- Metaculus. https://www.metaculus.com/ (individual questions not reached directly as of the first edition)
- AI Impacts, Expert Surveys on Progress in AI, 2016 / 2022 / 2023. (primary pages not reached directly as of the first edition)

---

# Chapter 8: What a reader can do with this registry

Anyone who has read this far holds eight rows and the tools for reading them.

(Added on September 16, 2026)

As of 16 September 2026, the registry holds ten rows.

This chapter takes those tools outside the book. The registry begins at eight rows and grows. But what a reader carries away is not a number of rows. It is **one habit for reading forecasts.**

---

## One habit — apply four questions

Tomorrow, somewhere, you will meet a forecast about AI. In a headline, a talk, a post. When you do, apply four questions.

1. **By when?** A year, a month, a day. If not stated, "none"
2. **About what?** A specific model, an industry, "AI" in general. The narrower, the easier to check
3. **How much?** A number, a proportion, a sum. "Major" and "dramatic" are not magnitudes
4. **What would have to happen for it to be called correct?** If not stated, the only person who can adjudicate it is the speaker

A forecast carrying all four can be checked by anyone once the deadline arrives. One that does not has no answer until its author looks back.

The four are not a measure of quality. As Chapter 1 stated, an intuition without a deadline can still be valuable. What the four measure is **who, afterwards, can produce an answer.** Reading with that knowledge differs from reading without it.

Readers need not send the results of applying the four to this book. Applying them privately is enough. If the habit stays, this book has done its work.

## Verify the registry

This book is built so that it can be used by a reader who does not trust it.

**Check the content of a row.** Every row carries a primary URL and the page title or opening line as it stood at retrieval. Open the URL and see whether the verbatim quotation is there. If it is not, the book is in error.

**Check the moment of registration.** Every row carries the hash of its registration commit. Open that hash in the repository on GitHub and the date the row entered the registry is visible as a record outside the author's hands. The commit carries an electronic signature, so it can also be confirmed that no one rewrote it afterwards.

**Check that outcomes were appended in separate commits.** When a row registered as pre-resolution later receives its outcome, that appending is a commit distinct from the registration. Comparing the dates of the two commits shows that the forecast was recorded before its outcome.

None of this requires reading the book. `data/registry.csv` and the GitHub history suffice. **The prose of this book explains how to read the registry; it is not the basis of the registry's reliability.** The basis is the history.

## Report errors

This book is published in the open, but **the author is the only person who writes to the registry.** Readers cannot alter it directly. Raising a row, appending an outcome, issuing a correction — all are done by the author, and every commit carries the author's signature.

This is not because the book distrusts its readers. It is because **the discipline of a registry is preserved by there being a single writer.** The judgement of the four requisites, the pre- and post-resolution marking, the prohibition on verdicts in the outcome layer — all of these waver as writers multiply. A wavering registry cannot be used for verification.

What readers can do is two things.

**Report an error.** A quotation that does not match the primary source. A wrong date. A URL that does not resolve. A requisite marking inconsistent with the quoted text. A reader who finds such an error can report it as an Issue in the repository. The author checks it against the primary source and, if it is an error, appends a correcting row. The original row is not deleted. The name of the reader who reported it is recorded in the notes field of the correcting row.

**Point to the location of a primary source.** For fields marked "not reached," "not retrieved," or "not yet recorded," a reader who knows the URL of a primary source can report it as an Issue. The author reaches it, verifies it, and raises a row or fills the field. **Anything meeting the admission criteria is admitted without exception.** There is no discretion in admission, only an order of verification. Anything not meeting the criteria is not admitted, and in that case the criterion it fails is stated in the Issue before closing.

In neither case does the reader write to the registry. **The reader reads the registry and informs the author. The author writes.**

## Keep your own forecasts

This book does not record the author's own forecasts. But the means for a reader to keep their own lies outside it.

The method of Rodney Brooks, seen in Chapter 7, is available to anyone. Fix a date. Write it in the open. Do not change what you wrote. When the deadline arrives, write the result in the same place. That is all.

The essential part is **not changing what you wrote.** If you want to revise, leave the original and add a new line. As Chapter 6 showed, a revision reads as a revision only while the thing revised is still there.

A forecast placed in the open with a date attached may be registered as a row by the author, if it can be reached as a primary source. Whether it is registered is decided by the admission criteria alone, and **the criteria do not ask who the speaker is.** Prominence is not among the conditions.

## On language

This book is published in Japanese and in English. The two are not a translation of one another.

**The statement layer is in the original language in both editions.** A statement made in English is recorded in English; one made in Japanese, in Japanese. Translations sit in a separate field and are not treated as quotations. **The registry itself is a single file shared by both editions**: `data/registry.json` and `data/registry.csv` are not split by language, and the form and outcome layers carry both Japanese and English columns.

**The form and outcome layers are written in parallel, not in translation.** The judgement of the four requisites, the pre- and post-resolution marking, and the location of the author's later assessment carry the same content in either language.

Whatever language a reader reads in, the rows are the same and the way of reading them is the same. What this book gives a reader — the habit of applying four questions, the procedure for checking the history, the route for reporting an error — does not depend on language.

## What this chapter shows

The registry is maintained by the author. But the **value** of the book is not in the author's hands.

The value lies in readers coming to apply four questions when they read a forecast, coming to check the history when they check a row, and coming to leave their own words unchanged when they write down a forecast. These happen outside the book. The book has only set out the tools for them to happen.

The registry grows. Rows accumulate, deadlines arrive, outcomes fill. Writing that down remains the work of one person, and that does not change. The reader's part is to verify what has been written and report what is wrong. **One writer, and many verifiers.** When those two hold together, a registry becomes a record worth trusting. That is why this book is published in the open.

---

# Epilogue: What cannot be inscribed

This book recorded what could be recorded.

The epilogue lists what could not. It is not a catalogue of the book's defects. It is a description of **how far the form of a registry reaches, and where it stops.** Without stating where it does not reach, a reader cannot trust where it does.

---

## What cannot be inscribed

**The truth of forecasts without deadlines.** A statement of the form "the probability that AI causes human extinction is 10 to 20 per cent" can be recorded. But whether it proves right will never be settled. This book keeps it as a statement lacking a resolution condition, and the field for truth remains permanently empty. The emptiness is not negligence; it was determined by the shape of the forecast.

**Forecasts not made public.** Views expressed inside companies, statements in closed meetings, documents never released. They may have existed, but where no primary source can be reached, this book does not record them. **The possibility that the most consequential forecast in the world appears nowhere in this registry is permanent.** This book cannot rule it out.

**Statements whose primary source carries no date.** Two of the eight rows in the first edition — 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22" and 008 "Dario Amodei / Capability of an agent swarm to take over the entire internet within 6-12 months / 2026-09" — carry no date in the speaker's own primary source. This book records the date from secondary reporting alongside, but that is not primary. Where the speaker did not write a date, this book cannot fix one.

(Added on September 16, 2026)

Row 010 "Bill Gates / Decisions in the next 12 to 18 months that determine who benefits from AI / 2026-09-15", added on 16 September 2026, also carries no date in the body of its primary source.
This book records the date given in the page metadata alongside the date from secondary reporting.

**Forecasts made before 22 March 2023.** This book chose that day as its origin. Many public forecasts about the future of AI precede it, and none of them enters this registry. Without an origin the registry cannot begin; with an origin, what lies before it is severed. This book accepted the cost.

**The outcomes of forecasts their authors never revisited.** The deadline of 004 "Gary Marcus / Revision of the timing of the generative-AI bubble collapse / 2024-08-03" has passed, but this book has not reached any statement in which the author directly revisits it. If the author does not look back, the outcome layer stays empty. **This book does not write in the author's place.** However many years the emptiness lasts, that does not change.

**The intent and motive behind a statement.** Why the forecast was made. To whom it was addressed. What it was meant to achieve. This book does not record these. The words, the date and the source can be recorded; what lay behind them cannot be established by anyone but the speaker.

**The effect a forecast had on the world.** How the demand for a six-month pause bore on subsequent regulatory debate. How a forecast of a bursting bubble bore on investment decisions. This book cannot measure these. Effect is buried among countless factors between forecast and outcome, and cannot be extracted as a primary source. **What this book records is what was said and what happened — not whether what was said caused what happened.**

## What becomes possible because this registry exists

What follows is not a forecast by this book that these things will occur. It is a description of **what becomes possible that would not have been possible had the registry not existed** — no more than that. Whether what becomes possible actually occurs depends on whether the registry is used, and this book does not forecast that.

**For those who forecast.** In an environment where a third party records before resolution, whether a forecast carries a deadline becomes part of the record. A forecast with a deadline eventually has its "deadline status" field change to "elapsed." One without a deadline remains "none" forever. Which was chosen stays attached to the forecaster's name. Rodney Brooks stated that he attached dates to his forecasts in order to inject some reality into what he saw as irrational exuberance. Attaching a date is a choice, and this registry adds one more environment in which that choice is recorded.

**For those who read.** The past rows of the same speaker can be set side by side. The four rows of Gary Marcus show, in date order, one person moving a deadline on the same subject, adjudicating, and scoring. Meeting a new forecast, a reader whose speaker has rows here can open them. Without the registry, a reader would have to find that speaker's past forecasts themselves, and establish the wording and dates themselves.

**For reporting and research.** A table in which verbatim text, dates and primary URLs are assembled, and the moment of registration is attested by signature, is available in machine-readable form. An article quoting a forecast can cite it. A researcher studying forecasting accuracy can begin from it. While the table holds eight rows, that use is limited. As rows accumulate, it widens.

(Added on September 16, 2026)

As of 16 September 2026, the table holds ten rows.

**For the forecasters themselves.** Their forecast is recorded in their own words, with no verdict attached. If they later look back, those words enter the outcome layer. If they do not, an emptiness remains. **How a forecaster treated their own forecast becomes, itself, the record.** That may work to their advantage or against it. This book says neither.

## This book is a test case for its own proposition

The core proposition of this book was placed in the prologue.

> A forecast becomes a record only if it was written down before anyone knew the answer.

Apply it to the book itself.

The first edition carries eight rows, three of them pre-resolution. The first deadline to arrive is that of 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026," on 31 December 2026. When that day has passed, will an outcome row be appended in a commit separate from the registration? That is the first thing that will separate this book as a registry from this book as eight rows of hindsight.

(Corrected on September 16, 2026)

In the paragraph above, "The first deadline to arrive is that of 007" ceased to be true as of 16 September 2026.
On that date, row 009 "Bernie Sanders / Hope that a treaty pausing advanced AI development and banning superintelligence will be negotiated at the US-China summit / 2026-09-15" was added, and its deadline is "next week," that is, the week of 21 to 27 September 2026.
The original paragraph is kept as the first-edition text, and the correction is recorded here.

The first deadline to arrive is now that of row 009.
The first test of this book against its own proposition has moved forward from 31 December 2026 to that week.
When that deadline passes, whether an outcome is appended in a commit separate from the registration will be asked here for the first time.

(Added on November 22, 2026)

The deadline of row 009 arrived in the week of 21 to 27 September 2026.
The White House published the results of the summit in a fact sheet dated 25 September 2026.
On 22 November 2026, this book appended the outcome layer of row 009 in a commit separate from the registration, 56 days after the last day of the deadline week.
No later assessment by the speaker has been reached.
The next row to reach its deadline is 007 "Global Call for AI Red Lines / Call for an international agreement on AI red lines by the end of 2026 / 2025-09-22," on 31 December 2026.

(Added on December 27, 2026)

Two rows now reach their deadline on 31 December 2026.
In addition to 007, row 025 "Elon Musk / Possible arrival of AI smarter than any human by the end of 2026 / 2026-01-22," with the same deadline, was registered four days before it.

In other words, **this book has not yet proved its own proposition.** Proof occurs row by row, in the course of pre-resolution rows acquiring their outcomes. What the first edition can show is only that the registry is placed in a shape where that course is possible.

This is the same position as the forecasters recorded in it. They wrote deadlines; the deadlines came; and they divided into those who looked back and those who did not. This book has also written a deadline: 31 December 2026. How it then looks back will remain in the history.

## Position

The position of this book was fixed in Chapter 7. A third party recording other people's forecasts, filling outcomes only with the forecaster's words, and proving the moment of registration in verifiable form. No predecessor combined those.

That the position was vacant does not mean the position has value. Whether it has value is decided by whether the registry is consulted. Whether it is consulted is decided by whether it continues. Whether it continues depends, because there is a single writer, on one person.

This book does not conceal that dependence. If the registry stops, the pre-resolution rows stop with their outcomes empty, and that becomes the final record. **That possibility, too, remains in the history.**

---

The registry grows from here. One writer; verifiers, anyone.

Rows accumulate. Deadlines arrive. Outcomes fill if the author writes them and stay empty if the author does not. This book records either, as it stands.

On 22 March 2023, six months were demanded. Whether those six months came, this book did not write. The party that made the demand wrote it, one year later. This book placed that.

Every row after it is placed the same way.

---
