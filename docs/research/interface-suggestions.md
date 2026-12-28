# What makes interface Suggestions helpful rather than annoying?

Research for [issue #3](https://github.com/ayaanmonappa/adaptive-ui/issues/3). Terms follow `GLOSSARY.md`.

## Short answer

A Suggestion is most likely to help when it is accurate, arrives at a natural break, is rare, sits quietly beside the work, and leaves the familiar interface where it was.

- **When:** after the Student finishes something, such as closing a note. Never while they are typing or drawing.
- **How often:** one at a time, and seldom. Research shows that too many suggestions, and repeated ones, go down badly. It does not give a correct number.
- **Wording:** say what would change and what prompted it, in one or two plain sentences. Put further explanation behind "Why this?".
- **Control:** offer a preview, an easy no, an undo, and a switch that turns Suggestions off.
- **After a decline:** stop, and do not rephrase and ask again. This is the least studied part, so the rules below are mostly our judgement.

Asking before changing anything, which is already settled for this product, fits the evidence. It does not make Suggestions free: each one still costs attention.

## How strong is this evidence?

- Most studies are small, short lab studies of menus, office software or programming. None tested a student note-taking app.
- The large-scale evidence comes from browser permission prompts and clinical alerts. Those are more intrusive or higher stakes than a Suggestion, so only the direction carries over.
- Few studies cover weeks of use, and we found none that directly tests how to behave after an interface suggestion is declined.

## What the evidence shows

### Asking versus changing automatically

- In a lab study of 27 people, 55% preferred menus they customised themselves, 30% preferred menus that adapted automatically, and 15% preferred fixed menus. Automatic menus were slower than fixed ones. ([Findlater and McGrenere, 2004](https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf))
- Leaving customisation entirely to people has a cost too. Five of those 27 did not customise effectively, and four of the five met the customisable menu first, before seeing why it might help. ([same study](https://www.cs.ubc.ca/labs/edapt/papers/findlater2004.pdf))
- The closest match to our design is MICA, which suggested toolbar changes in Microsoft Word that people could accept or ignore. Of the 8 people who customised both with and without suggestions, 7 preferred having them. Customising was faster (p = .046), while the gain in task time was marginal (p = .063). ([Bunt, Conati and McGrenere, 2007](https://www.cs.ubc.ca/~joanna/papers/IUI2007_Bunt.pdf))
- MICA has two important limits. It made suggestions only once the person had opened customisation, and the researchers gave it accurate information about the user in advance. It does not show that unprompted suggestions work. ([same study](https://www.cs.ubc.ca/~joanna/papers/IUI2007_Bunt.pdf))
- In a 64-person experiment, people who were made to try customising early began customising sooner than a control group (p = .005). A message saying the feature existed had a weaker effect that was not statistically significant (p = .065). ([Banovic et al., 2012](https://research.autodesk.com/app/uploads/2023/03/triggering-triggers-and-burying.pdf_recQmDHm7lgNUZAhp.pdf))

### Timing

- Interruptions at the best predicted moments, between larger steps of a task, caused 56% less annoyance than those at the worst moments. They also seemed more respectful of the person's work. The tasks included document editing. ([Adamczyk and Bailey, 2004](https://hci.rwth-aachen.de/materials/conferences/CHI2004/1p271.pdf))
- In a 16-person study using open-ended diagramming and programming tasks, waiting for a break reduced frustration by 20% and reaction time by 25%. The average wait was about 90 seconds. People wanted task-related messages while still in the task, and general ones after leaving it. ([Iqbal and Bailey, 2010](https://www.interruptions.net/literature/Iqbal-TOCHI10.pdf))
- In a five-day field study of professional developers, 52% of suggestions shown after a commit were engaged with. Suggestions shown after someone had just declined an AI edit did worst: 31% were engaged with and 62% dismissed. The type of trigger varied along with the timing, so timing alone may not explain the gap. The second figure rests on only 39 suggestions. ([IUI 2026 field study](https://arxiv.org/pdf/2601.10253))

### Frequency and repetition

- In a study of 65 students who program, 90% and 80% preferred a proactive assistant in its two moderate versions. Only 47% did in a more persistent version, which some called "distracting" and "annoying". The persistent version waited 5 seconds rather than 20, showed 5 suggestions rather than 3, and dropped some guidance, so frequency was not the only difference. ([Chen et al., 2025](https://arxiv.org/pdf/2410.04596))
- People in that persistent group still completed more of the task than the baseline group. **Better output does not mean people want the feature.** ([same study](https://arxiv.org/pdf/2410.04596))
- Among 112 clinicians, acceptance of reminders fell by 30% for each extra reminder in a visit, and fell further as more of them were repeats. This was observational, so it does not prove cause. ([Ancker et al., 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5387195/))
- Frequent change is itself a cost. Comparing earlier split-menu studies, Gajos et al. note that adapting once per session went well while adapting after every interaction did worse than no adaptation. They suspect that rapid change hurts predictability, but did not test this. ([Gajos et al., 2006](https://www.eecs.harvard.edu/~kgajos/papers/2006/kgajos-avi06.pdf))

### Accuracy, predictability and stability

- In a 23-person study, both accuracy and predictability strongly improved satisfaction. Accuracy had the larger effect on performance and use, but neither fully made up for the lack of the other. ([Gajos et al., 2008](https://kgajos.seas.harvard.edu/papers/kgajos-chi08-predictability.pdf))
- People strongly preferred a design that **copied** useful buttons into a separate, clearly marked area over an interface with no adaptation. A design that **moved** items did not bring a significant improvement, and highlighting items in place was found very distracting. The authors credit the stability of the familiar layout, as a hypothesis. ([Gajos et al., 2006](https://www.eecs.harvard.edu/~kgajos/papers/2006/kgajos-avi06.pdf))

### Explaining why

- When 16 people used MICA with and without its reasons, 60% of those asked would install the version with reasons and 40% the version without. Reasons mainly improved understanding and predictability, and had little measurable effect on what people accepted. Some found them unnecessary. The authors suggest making reasons available without disrupting people who do not want them. ([Bunt, McGrenere and Conati, 2007](https://www.cs.ubc.ca/~conati/my-papers/um2007.pdf))
- For everyday, low-stakes systems, people wanted more explanation in only 7% of diary entries (14 people, two weeks). ([Bunt, Lount and Lauzon, 2012](http://hci.cs.umanitoba.ca/assets/publication_files/2012-IUI-Andrea-Explanations.pdf))
- The kind of explanation matters. For film recommendations, simple evidence was persuasive, such as a grouped ratings chart or similarity to films the person had rated. Some poorly designed explanations did worse than none. These were ratings of a hypothetical recommendation. ([Herlocker, Konstan and Riedl, 2000](https://grouplens.org/site-content/uploads/explain-CSCW-20001.pdf))
- In a 103-person experiment on course grades, some explanation protected trust when a grade was disappointing, but too much detail eroded it again. *Read only in [abstract](https://archive.cps-vo.org/node/35263) and [third-party summary](https://nalinc.github.io/the-midnight-paper/papers/How_Much_Information_Effects_of_Transparency_on_Trust_in_an_Algorithmic_Interface.html) form; full paper not opened.* (Kizilcec, 2016)

### Wording

- Unrequested advice can backfire. Across four studies of consumer choices, advice against an option people already found clearly attractive made them **more** likely to choose it. ([Fitzsimons and Lehmann, 2004](https://people.duke.edu/~gavan/bio/GJF_articles/recommendations_mktgsci_04.pdf))
- Gentle phrasing is not a proven fix. A 521-person experiment comparing "could" style with "should" style health advice found no significant effect on resistance or on feeling free to choose. ([Altendorf et al., 2019](https://pure.uva.nl/ws/files/33032229/Published_article_Altendorf_et_al_2019_.pdf))
- Adding "but you are free to refuse" appears to increase agreement across 52 experiments. The seven with low risk of bias showed no significant effect. ([Fillon et al., pre-registered meta-analysis](https://open.lnu.se/index.php/metapsychology/article/view/2640))

### After a decline

- **No study we opened compares ways of behaving after an interface suggestion is declined.** The points below are related evidence.
- When clinicians overrode a reminder the first time, later repeats for the same patient were overridden 87.9% of the time, against 51.9% when the first was accepted. A first no is a strong sign of the next answer, though this does not show that repeating caused it. ([Ancker et al., 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5387195/))
- Chrome used a quieter prompt for people who refused three notification requests in a row within 28 days, and for sites whose requests were rarely granted. ([Harbach et al., 2024](https://www.ndss-symposium.org/wp-content/uploads/2024-108-paper.pdf)) Quieter prompts cut unnecessary actions by up to 30%, with less than a 5% effect on how often permission was granted. ([Bilogrevic et al., 2021](https://www.usenix.org/system/files/sec21-bilogrevic.pdf))

### Established design guidelines

These are expert guidance, not measured effects.

- Horvitz advises weighing the cost of interrupting, making suggestions easy to reject, and letting ignored ones time out. ([Horvitz, 1999](https://www.interruptions.net/literature/Horvitz-CHI99-p159-horvitz.pdf))
- Microsoft's 18 guidelines include timing by context, easy dismissal, access to reasons, cautious adaptation, showing how a user's action affects future behaviour, and global controls. ([Amershi et al., summarised by Microsoft Research](https://www.microsoft.com/en-us/research/blog/guidelines-for-human-ai-interaction-design))

## Recommended design for v1

**Everything in this section is our inference.** The "Basis" column says how closely the evidence supports it. All numbers are starting points to test in the pilot, not research findings.

### When a Suggestion may appear

| Rule | Basis |
| --- | --- |
| Show one only at a break: after closing a note, on returning to a Course page, or after finishing a Review. | Strong for breaks in general; these specific moments are our guess |
| Never show one during typing, drawing, a Review or a Side Chat, or straight after another Suggestion was declined. | Good |
| Require the same behaviour in at least 3 separate sessions before a Learning Rule can trigger. | Accuracy matters; the number is a guess |
| If the moment passes, drop it and wait for another break. | Expert guidance |

### How often

| Rule | Basis |
| --- | --- |
| Show one at a time, with no queue and no badge count. | Good |
| Show at most 1 per session and 2 per week across all Learning Rules. | Direction supported; the numbers are a guess |
| Show none in the first few sessions. First-use answers already set the starting interface. | Judgement |

### What it looks like and says

- Use a small card in one fixed place that never covers the note, takes keyboard focus or animates for attention.
- Follow the pattern **what we saw, what would change, choices**. For example:

  > You've opened the outline in most of your Biology notes this week. Keep it open for Biology?
  >
  > **Preview** · **Not now** · **Don't suggest this again** · Why this?

- "Why this?" gives the behaviour counted, the Learning Rule, a link to the finding behind it, and what the research does *not* show.
- Describe what the Student did, not what they are like. Avoid "you're struggling" and "you're a visual learner".
- Do not promise better learning or grades, invent popularity claims, or use guilt in the decline button.
- Do not suggest reversing something the Student explicitly chose, including through a Prompted Change.

### What happens on yes

- Preview first, then keep or cancel.
- Limit the change to the Course that prompted it unless the Student widens it.
- Add to the layout rather than rearranging it. If something must move, the preview should show that.
- Offer undo straight away, and list accepted changes in settings so they can be reversed later.

### What happens on no

| Student's action | App's response |
| --- | --- |
| **Not now** | Hide it for at least 30 days. Offer it once more only if the behaviour has continued. A second no retires it. |
| **Don't suggest this again** | Retire it for good, across all Courses. Allow it to be restored in settings. |
| **Ignores it** | Let it disappear at the next activity. Treat two ignores as one "Not now". |
| **Accepts, then undoes it** | Treat it as "Don't suggest this again". |
| **Declines 3 different Suggestions in a row** | Stop showing cards. Keep new ideas in a Suggestions list in settings, and tell the Student once. |

Do not ask for a reason, show a replacement, or repeat the same idea in new words. Confirm the effect briefly, for example "Okay, we won't suggest this again."

### Settings

- One switch turns all Suggestions off without affecting Prompted Changes.
- One page lists accepted, declined and retired Suggestions, and what behaviour is being tracked.

### What to measure in the pilot

- Share of accepted changes still in place after two weeks. Prefer this to raw acceptance, which rewards persuasion.
- Shares declined, ignored and undone for each Learning Rule. Retire rules that are mostly rejected.
- How many Students turn Suggestions off, plus one direct question about whether they are annoying.

With a small pilot, treat these as clues rather than proof.

## Open questions

1. Which moments in note-taking are real breaks? Lectures are continuous, so closing a note may be the only safe signal. The prototype should test this.
2. Can hand-written Learning Rules be accurate enough? Accuracy matters more than any wording choice, so each rule needs a check for false triggers.
3. Is 2 per week enough to learn from in a four-week pilot? It allows about 8 Suggestions per Student at most.
4. Should the app offer the Suggestions list on request, as well as showing cards? MICA's evidence covers only suggestions shown when people chose to customise.
5. How should decline history survive a cleared browser? With browser-only storage, a retired Suggestion could return.

## Limits of this review

- This was a targeted search, not a systematic review. Relevant studies may be missing.
- For the Ancker, Fillon and Microsoft sources, we read a tool's extract of the opened web page. For the other PDFs, we searched the full text and read the relevant passages, not every page.
- Iqbal and Bailey's 2008 notification paper could not be opened, so it is not used. Their 2010 paper is cited instead.
- The 2026 field study reports 15 participants in its abstract, but 18 in parts of its results.
