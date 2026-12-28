# Which learning findings can support a Learning Rule?

Research for [issue #2](https://github.com/ayaanmonappa/adaptive-ui/issues/2). Terms follow [GLOSSARY.md](../../GLOSSARY.md). Researched December 2026.

## Short answer

**Strong enough to base a Learning Rule on:**

1. **Spacing:** come back to material on a later day. This is the best-supported finding that does not need Review.
2. **Self-explanation:** say why or how, in your own words.
3. **Making a diagram or concept map** from the material, when it has relationships worth mapping.
4. **Keeping a diagram beside the text that explains it.**
5. **Retrieval practice:** strong evidence, but only relevant to Students who opt in to Review.

**Usable with weaker wording:** revising notes soon after taking them, worked examples in maths-heavy Courses, and writing your own summary.

**Not strong enough:** telling Students to handwrite instead of type, matching the interface to a learning style, discouraging highlighting, or mixing topics within notes.

**Subject differences:** the evidence does not support separate rule sets for biology and engineering. The clearest split is between maths-style problem solving, where spacing and retrieval effects are smaller, and factual or conceptual material. Course should set starting layouts and which blocks are easy to reach. It should not support claims that "biology students learn best by X".

**The main limit:** these studies tested *doing an activity*, usually when told to. None of the sources below tested an app that notices behaviour, proposes an interface change and thereby improves learning. A Suggestion can truthfully say "studies found that people who did X remembered more on average". It cannot say "this will help you" or "you are learning badly".

## How to read the evidence

- `g` and `d` are standardised differences between groups. About 0.2 is conventionally small, 0.5 medium and 0.8 large. Figures from different reviews are not a league table, because their comparison groups and tests differ.
- **Source depth:** `[A]` means I read the abstract or database record only. `[T]` means I read parts of the full text, directly or through a page-reading tool. Most sources are `[A]`, so their moderators and bias checks still need a full-text read before a rule quotes them.
- The "observe" and "propose" columns are **my design inferences**, not findings. No source gives a trigger threshold, such as "after 5 days" or "over 40% highlighted".

## Candidate findings

### Strong enough for a rule

| Finding | Evidence | Limits | Who was studied | App could observe | App could propose |
|---|---|---|---|---|---|
| **Spacing** study over days beats massing it | [317 experiments on verbal recall](https://doi.org/10.1037/0033-2909.132.3.354) `[A]`. In classrooms, [d = 0.54, 22 reports](https://pmc.ncbi.nlm.nih.gov/articles/PMC12189222/) `[T]`. Rated [high utility](https://scholars.duke.edu/publication/954654) `[A]`. Works for plain rereading: [a week's gap helped on a delayed test but not an immediate one](https://eric.ed.gov/?id=EJ688037) `[A]` | Smaller in maths. The classroom review showed small-study asymmetry and found few university studies. [The best gap depends on how far off the test is](https://doi.org/10.1111/j.1467-9280.2008.02209.x) `[A]`, and we do not ask for exam dates | All ages; the rereading study used 423 college students | Days since a note was opened; many notes opened in one sitting | A "not visited lately" list, or a Course home sorted by last visit. Do not claim an optimal date |
| **Self-explanation** prompts | [g = 0.55, 69 effects](https://eric.ed.gov/?id=EJ1186664) `[A]`. Rated [moderate utility](https://scholars.duke.edu/publication/954654) `[A]` | In maths, evidence for [classroom use and lasting retention is much more limited](https://eric.ed.gov/?id=EJ1149060) `[A]`. Most prompts were written by instructors | Mixed levels of education | Long notes with no margin notes or "why" blocks; equations or code with no text beside them | An empty "Why does this work?" block or margin column. No AI is needed |
| **Making concept maps or graphic organisers** | Concept maps: [creating g = 0.72, studying g = 0.43](https://eric.ed.gov/?id=EJ1179084) `[A]`. Graphic organisers made by learners: [g = 0.59 memory, 0.63 comprehension](https://eric.ed.gov/?id=EJ1496202) `[A]` | The organiser review reports publication bias, so effects may be inflated. Comparison conditions vary | Primary school to college | Long linear notes, many cross-links, no diagram blocks | Open a diagram or table beside the note |
| **Drawing** the material | [g = 0.69 overall, falling to 0.44 for inference and 0.22 for transfer](https://eric.ed.gov/?id=EJ1250758) `[A]` | The pooled figure mixes drawing-versus-none with one type of drawing versus another. Recent results [conflict](https://doi.org/10.1007/s10648-025-10026-2) `[A]`. In two experiments on animated lessons, [summaries helped (d ≈ 0.5) and drawing did not](https://doi.org/10.3389/fpsyg.2024.1452385) `[A]`. Drawing support [did not generally help](https://eric.ed.gov/?id=EJ1483921) `[A]` | Many domains, mostly science | Text-only notes in a Course where the Student has drawn before | Put the drawing tool within reach. Say it helps "for some material" |
| **Related text and pictures close together** | [g = 0.63, 58 comparisons](https://eric.ed.gov/?id=EJ1186641) `[A]`; an [earlier review of 50 studies](https://eric.ed.gov/?id=EJ747512) `[A]` agrees, especially for complex material | Tested on designed teaching materials, not Students' own notes | Mixed | A diagram far from the text that refers to it; repeated scrolling between the two | A side-by-side layout, or pinning the diagram. This is the most direct match to an *interface* change |
| **Retrieval practice** (Review only) | [g = 0.50 in classrooms, 222 studies, 48,478 students](https://doi.org/10.1037/bul0000309) `[A]`. Transfers to new uses at [d = 0.40](https://doi.org/10.1037/bul0000151) `[A]` | Transfer shrinks sharply after bias correction unless conditions are favourable. In maths, [g = 0.18 and not reliable](https://eric.ed.gov/?id=EJ1478558) `[A]` | School to university | Only whether Review is on, and its results | Mention Review once as an option. If on, space it: [g = 0.74 against massed retrieval, with no overall gain from expanding intervals](https://eric.ed.gov/?id=EJ1310148) `[A]` |

### Usable with weaker wording

| Finding | Evidence | Limits | App could observe | App could propose |
|---|---|---|---|---|
| **Taking and reviewing notes** beats doing neither | [Substantial combined effect, 33 studies](https://doi.org/10.1080/01443410500342070) `[A]`. Taking notes without reviewing them has a [modest effect](https://eric.ed.gov/?id=EJ697806) `[A]` | Old studies, mostly before laptops. A framework or instructor's notes helped more than advice alone | Notes never reopened | Offer an outline template at the start; make old notes easy to find |
| **Revising notes** | [Modest gain on relationship questions over recopying; revising during pauses beat revising afterwards](https://eric.ed.gov/?id=EJ1090403) `[A]` | One paper, two experiments. The app cannot see lecture pauses | A note left untouched after its first session | A "tidy up" view with room to fill gaps |
| **Worked examples** | [g = 0.48 in maths, 55 studies](https://eric.ed.gov/?id=EJ1364058) `[A]` | Maths only. Adding self-explanation prompts *reduced* the benefit, so do not stack these two rules | Many equation blocks in a Course | A "worked example" template with steps beside reasons |
| **Writing your own summary** | [d = 0.44](https://www.frontiersin.org/articles/10.3389/feduc.2021.581216/full) `[T]`, and the experiments above. For school pupils, [writing about content: 0.30](https://eric.ed.gov/?id=EJ1249514) `[A]` | Rated [low utility](https://scholars.duke.edu/publication/954654) `[A]` because benefits depend on narrow conditions | A long note with no summary block | An empty summary block. An app-written Recap is **not** the activity that was tested |

### Do not base a rule on these

| Claim | Why not |
|---|---|
| **Handwriting beats typing** | Contested. See the next section |
| **Highlighting is bad** | It is weak, not harmful: learner highlighting [helped memory (0.36) but not comprehension (0.20)](https://eric.ed.gov/?id=EJ1334669) `[A]`. A rule could offer a next step after highlighting but should not discourage it |
| **Mix topics (interleaving)** | [g = 0.42 overall, but unclear for expository text and negative for word lists](https://doi.org/10.1037/bul0000209) `[A]`. Notes are mostly expository text |
| **Match the Student's learning style** | See below |

## Longhand versus laptop

The well-known [2014 paper](https://doi.org/10.1177/0956797614524581) `[A]` found that laptop note-takers did worse on conceptual questions. Follow-ups disagree:

- A [direct replication](https://doi.org/10.1177/0956797620965541) `[A]` (74 laptop, 68 longhand) found no longhand advantage on an immediate quiz. Its small meta-analyses of eight studies agreed.
- [Another replication](https://eric.ed.gov/?id=EJ1225471) `[A]` found no consistent difference, and only small, nonsignificant pooled effects.
- A [2024 meta-analysis of college students](https://eric.ed.gov/?id=EJ1430416) favours handwriting: g = 0.25, or 0.42 when a formal review period was given. I read parts of the [full text](https://utstat.toronto.edu/reid/sta2212s/lecturenotesmeta.pdf) `[T]`.
- That paper's own comparison table shows the disagreement. Three of five meta-analyses are significant; the other two are near zero (0.04 and 0.008). One of the significant ones found that the advantage *disappeared* after review, the opposite of the 2024 result.

So "handwriting may have a small advantage" is fair, and "typing harms learning" is not. The popular explanation, that verbatim typing is the problem, was not robust in the direct replication. The app also could not detect verbatim notes without a lecture transcript.

**The useful part for this product is images.** In the few studies that counted, the 2024 paper reports that typists recorded no lecture images, and that students overall captured about 10–20% of them. That supports making drawing easy on a laptop, though it does not prove that doing so improves learning.

## Differences by subject

| Question | What the evidence says |
|---|---|
| Is there a biology/engineering split? | I found no meta-analysis comparing them. Treat any such split as a design assumption |
| Spacing | Maths is smaller: [g = 0.28 overall and 0.24 within courses](https://eric.ed.gov/?id=EJ1478558) `[A]`. One [study of 235 university students](https://doi.org/10.3389/fpsyg.2020.00811) `[A]` found no effect for a maths procedure. The classroom review found [no significant difference among nine domains](https://pmc.ncbi.nlm.nih.gov/articles/PMC12189222/) `[T]`, but results varied widely |
| Spaced retrieval in college STEM | Helped [precalculus for engineering students, carrying into calculus](https://eric.ed.gov/?id=EJ1120461) `[A]`. Across [nine introductory STEM courses](https://eric.ed.gov/?id=EJ1411400) `[A]` it was significant in only two, and the pooled effect vanished without calculus |
| Concept maps | [Effective in STEM and non-STEM](https://eric.ed.gov/?id=EJ1179084) `[A]` |
| Drawing in biology | Depends on the topic: in [one intro cell biology study](https://doi.org/10.1002/bmb.70018) `[A]`, student drawing beat a provided drawing on one topic of four, and very complex drawings helped less |
| Drawing in engineering | I found no strong quantitative evidence for note-taking. Free-body diagrams are normal practice in the subject, which is a reason to support them but not a learning claim |
| Worked examples | The evidence I found is for maths |

One review breaks all ten techniques down [by subject](https://www.frontiersin.org/articles/10.3389/feduc.2021.581216/full) `[T]` (for example, practice testing 0.13 in maths and 0.64 in science). Do not build rules on those cells: the table gives no sample sizes, and some values are implausibly large (2.98 for imagery in languages). The same review notes that most outcomes were surface-level facts.

## Learning styles

**Do not assign Students a style or adapt to one.**

- The [2008 review](https://doi.org/10.1111/j.1539-6053.2009.01038.x) `[A]` set the required test: people with different styles must each do better with their own matching format.
- A [2024 meta-analysis](https://www.frontiersin.org/articles/10.3389/fpsyg.2024.1428732/full) `[T]` did find a small average benefit from matching (g = 0.31). But only 26% of measures showed the required pattern, study quality was low, and the authors judge it too small and infrequent to justify adoption. **"There is zero evidence" is therefore too strong. "Not good enough to build on" is accurate.**
- A [2025 review of 17 meta-analyses](https://doi.org/10.1007/s10648-025-10002-w) `[A]` puts the matching effect at d = 0.04 and says larger figures confuse styles with strategies.
- Among [426 anatomy students](https://doi.org/10.1002/ase.1777) `[A]`, studying in line with one's style was unrelated to course results. An [experiment with college-educated adults](https://doi.org/10.1037/a0037478) `[A]` found no matching effect for audio versus text.

A Format Preference is still worth honouring for comfort and control. Setup questions should ask what Students *do* and *like*, not what kind of learner they are.

## What this means for Suggestions

1. **Feeling is not learning.** In [college physics classes](https://doi.org/10.1073/pnas.1821936116) `[A]`, students in active sessions learned more but felt they learned less. Accepting or keeping a Suggestion shows that a Student likes it, not that it works.
2. **Offer an empty space, not a finished product.** The tested activities are ones the Student performs. In a [randomised study of 405 pupils aged 14–15](https://scale.stanford.edu/ai/repository/effects-llm-use-and-note-taking-reading-comprehension-and-memory-randomised) `[A]`, note-taking, with or without a chatbot, beat the chatbot alone on later tests, yet most pupils preferred the chatbot. This matters for Explain and Recap, though these were not college students.
3. **Record with each rule:** its source, strength label, population, trigger (marked as our guess) and exact Student-facing wording.

Example wording: *"You haven't opened these notes in a while. Studies find that returning to material on a later day usually helps people remember it. Show a 'not visited lately' list?"*

## Open questions

- What trigger thresholds are sensible? The research does not say, so the pilot has to set them.
- Without exam dates, is a simple "not visited lately" list enough, or should Students be able to choose their own return interval?
- Should v1 rules cover only layout, or also prompts such as an empty "why?" block?
- Does a Suggestion change what Students do at all? The pilot can measure this; it cannot show learning gains without Review.
- Should Explain ask for the Student's own attempt first?

## Not verified

- Springer pages refused automated access, so those papers were read as ERIC or OpenAlex records.
- The original paper for one longhand/laptop meta-analysis (Voyer et al., 2022) was not opened. Its result is reported as the 2024 meta-analysis describes it.
- A [meta-analysis of guided notes in college](https://eric.ed.gov/?id=EJ1016535) `[A]` reports a "moderate" benefit, but its abstract gives no figure.
- This was a targeted search, not a systematic review. Newer or contrary studies may be missing.
