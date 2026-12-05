# Slide-by-slide outline (25 minutes, 17 slides + backups)

I could not see or edit your Google Slides, so this is a script you paste in. Put the "On the slide" text on the slide, put "Say" in the speaker notes pane, and build the visual described. If your deck has 15 slides, delete section-divider slides (they cost time) and use the section name as a small tag in each slide's corner instead.

## Rules for every slide

- One idea per slide, at most about 30 words of body text. The talk track lives in the notes.
- Cite the source (Author, venue, year) in small text at the bottom of every slide that uses a result.
- Two visual tags used consistently: **PAPER REPORTS** (a claim from a paper) and **OUR VIEW** (our interpretation). Never mix them in one bullet.
- Every mechanism slide has a diagram. You must be able to explain the idea out loud without reading.
- Numbers on slides come only from papers you have read in full. Items marked (check) below are not confirmed yet.

## Time budget and presenters

| Slides | Section | Minutes | Cumulative | Suggested presenter |
|---|---|---|---|---|
| 1 | Title and scope | 0.5 | 0.5 | A |
| 2-4 | Problem and framework | 4 | 4.5 | B |
| 5-8 | Attacks | 7 | 11.5 | A |
| 9-12 | Defenses | 6.5 | 18 | B |
| 13 | Comparison matrix | 2 | 20 | A |
| 14 | Evaluation problem | 1.5 | 21.5 | B |
| 15-16 | Critique and open problems | 3 | 24.5 | A |
| 17 | Contributions and AI disclosure | 0.5 | 25 | Both |

That is about 12.5 minutes for A and 12 for B. The presenter does not have to be the author of the slide: the attacks person writes the defenses critique and vice versa, to force cross-review.

---

## Slide 1: Title, scope, team (0.5 min)

**On the slide:** Data Poisoning: Attacks and Defenses. Names. Scope line: training-time poisoning of supervised models (availability, targeted, backdoor), defenses, and LLM / web-scale / RAG frontier. Not covered: adversarial examples, model extraction, privacy attacks. Website URL.

**Say:** Introduce yourselves and the scope in two sentences. Tell the class the talk is organized as problem, attacks, defenses, then comparison and critique.

## Slide 2: What is data poisoning? (1.5 min, B)

**On the slide:** Three goals: indiscriminate (lower overall accuracy), targeted (one input fails), backdoor (trigger causes attacker-chosen output). One sentence: the attacker influences training data, not the model at test time.

**Visual:** Training pipeline diagram (data sources, training, model, deployment) with arrows marking where an attacker can inject poison: scraped web data, crowdsourced labels, shared pretrained checkpoints.

**Say:** Contrast with adversarial examples: here the attack happens before deployment and the model may look normal on clean tests, especially for backdoors. Give a concrete picture of each goal, for example a sticker on a stop sign (BadNets).

**Label:** PAPER REPORTS for the BadNets example; the definitions are standard framing.
**Sources:** Gu et al. (IEEE Access 2019); Cinà et al. (ACM Computing Surveys 2023).

## Slide 3: Why it matters now (1.5 min, B)

**On the slide:** Practitioners rank poisoning as a top concern (as cited by Schwarzschild et al.). Web-scale datasets can be poisoned cheaply (Carlini et al., 2024). Poisoning now reaches LLMs and RAG.

**Visual:** A simple timeline: 2012 SVM poisoning, 2017-2021 deep networks, 2022-2025 web-scale, LLM, RAG. Or a screenshot-free diagram of the expired-domain attack (dataset lists URL, attacker buys domain, crawler downloads attacker content).

**Say:** Explain split-view poisoning in two sentences. Say that the threat model changed from "attacker controls the training set" to "attacker influences the pipeline." Keep numbers out unless confirmed from the paper.

**Label:** PAPER REPORTS (the survey statement is Schwarzschild's, reporting earlier work); mark the timeline as a simplification, OUR VIEW.
**Sources:** Schwarzschild et al. (ICML 2021); Carlini et al. (IEEE S&P 2024).

## Slide 4: Our framework (1 min, B)

**On the slide:** Attacks by goal, mechanism, setting. Defenses in four families: sanitization/detection, robust training, model inspection and repair, certified.

**Visual:** One two-column graphic, attacks on the left and defenses on the right, with the papers placed inside each box. Reuse it as a small "you are here" marker on later slides.

**Say:** Preview the structure. Say the framework is ours, built from the surveys by Cinà et al. and others.

**Label:** OUR VIEW.

---

## Slide 5: Indiscriminate attacks (1.5 min, A)

**On the slide:** Poison as optimization: choose injected points that maximize the model's error. Biggio et al. (SVM). Jagielski et al. (regression). Assumes the attacker knows the data and learner.

**Visual:** 2D plot of an SVM decision boundary before and after one injected point shifts it (draw this yourself).

**Say:** Explain the bilevel idea: the attacker picks a point, the learner retrains, the attacker measures the damage, and gradients flow through the learner's solution. Say these assumptions are strong and the models are small.

**Label:** PAPER REPORTS for the method; OUR VIEW for the limitation on scale.
**Sources:** Biggio et al. (ICML 2012); Jagielski et al. (IEEE S&P 2018).

## Slide 6: Targeted clean-label attacks (2 min, A)

**On the slide:** Poison Frogs: feature collision. MetaPoison: bilevel via unrolled training. Witches' Brew: gradient matching. Clean-label: poisons keep plausible correct labels.

**Visual:** A feature-space sketch. Left: Poison Frogs, a poison that looks like the base class but sits next to the target in feature space. Right: Witches' Brew, the gradient of the poison's training loss aligned with the gradient that would misclassify the target.

**Say:** Walk through the three ideas as one progression: from collision at one layer, to optimizing through the whole training run, to matching gradients so it scales to ImageNet-sized training. Mention that success is judged on a few chosen targets.

**Label:** PAPER REPORTS for mechanisms. Add one OUR VIEW line: the progression is about making the attack work under weaker assumptions about the victim (check what each paper assumes before saying this).
**Sources:** Shafahi et al. (NeurIPS 2018); Huang et al. (NeurIPS 2020); Geiping et al. (ICLR 2021).

## Slide 7: Backdoor attacks (1.5 min, A)

**On the slide:** BadNets: patch trigger plus relabeling, supply-chain risk. Label-Consistent: correct labels, hardened images, trigger. Evaluation: clean accuracy versus trigger success rate.

**Visual:** Three images: clean stop sign, stop sign with sticker, and the model output "speed limit". For Label-Consistent, a small diagram of an image made harder to learn plus a corner patch.

**Say:** Why correct labels matter: a person or script inspecting labels can spot BadNets-style poison, but not label-consistent poison. Say that this is why defenses that look for inconsistency are the ones that struggle.

**Label:** PAPER REPORTS for mechanism; the last sentence is OUR VIEW unless a paper you read states it.
**Sources:** Gu et al. (IEEE Access 2019); Turner et al. (arXiv 2019).

## Slide 8: Frontier attacks and the poison budget (2 min, A)

**On the slide:** A small table: Setting, what is poisoned, reported number of poisons. Rows: contrastive image-text, instruction tuning, text-to-image, RAG, LLM pretraining. Footer line: counts, not percentages.

**Visual:** The table, with the reported counts in large type (fill only confirmed numbers: Souly et al., about 250 documents across 600M to 13B parameters; others (check)).

**Say:** The key point is that Souly et al. kept the number of poisoned documents fixed while model and dataset size grew. Say that PoisonedRAG is retrieval-time, so it is arguably not training-time poisoning, which is itself a discussion point. Mention that Nightshade is also positioned as a tool for content owners (dual use).

**Label:** PAPER REPORTS for the numbers; OUR VIEW for "counts, not percentages," and for the dual-use remark.
**Sources:** Carlini & Terzis (ICLR 2022); Wan et al. (ICML 2023); Shan et al. (IEEE S&P 2024); Zou et al. (USENIX Security 2025); Souly et al. (arXiv 2025).

---

## Slide 9: Defenses and what they assume (1 min, B)

**On the slide:** Table: defense, family, what the defender needs. Spectral Signatures: poisoned data plus network. ABL: control of training. Neural Cleanse: trained model plus clean samples. Steinhardt and DPA: control of training / convex learner.

**Visual:** The table, using the "Defenses at a glance" content from the website.

**Say:** Frame defenses by what they assume the defender controls. Say we will look at one idea from each family, and that assumptions will come back in the comparison.

**Label:** OUR VIEW for the framing.

## Slide 10: Sanitization and robust training (2 min, B)

**On the slide:** Spectral Signatures: poisoned examples separate along the top singular direction of the representations; remove and retrain. ABL: backdoor examples are learned faster; isolate low-loss samples, later unlearn.

**Visual:** Left: a scatter plot of clean versus poisoned points projected on one axis. Right: a loss-versus-epoch curve where poisoned examples drop faster.

**Say:** Explain each in two sentences using the diagrams. Then ask the class which attack would break each assumption (a label-consistent or stealthier attack). Leave the answer as a question unless a paper you read reports it.

**Label:** PAPER REPORTS for mechanisms; OUR VIEW for the speculation.
**Sources:** Tran et al. (NeurIPS 2018); Li et al. (NeurIPS 2021).

## Slide 11: Model inspection and repair (1.5 min, B)

**On the slide:** Neural Cleanse: for each label find the smallest trigger that flips inputs to it; flag labels with an unusually small trigger. Mitigate by filtering inputs or patching the model. Needs the model and some clean data.

**Visual:** A bar chart sketch of trigger sizes per label with one label clearly smaller than the rest.

**Say:** Explain the intuition: a backdoor is a shortcut, so the infected label needs a much smaller change to reach. Note that it is designed for backdoors, not clean-label targeted attacks, and mention TrojAI as a large-scale evaluation of this model-level setting.

**Label:** PAPER REPORTS.
**Sources:** Wang et al. (IEEE S&P 2019); NIST TrojAI.

## Slide 12: Certified defenses (2 min, B)

**On the slide:** Two kinds of certificate. Steinhardt et al.: bound on worst-case loss for outlier removal plus a convex learner. DPA: partition, train, vote; prediction is certified against a bounded number of poisoned samples.

**Visual:** DPA diagram: training set split into k parts, k models, vote, margin. A small box beside it: what each certificate covers and what it costs.

**Say:** Stress that "certified" is not one thing here. Explain DPA's trade-off: each model sees less data. Say that in the papers we reviewed, neither is shown at LLM scale.

**Label:** PAPER REPORTS for the mechanisms; the scale remark is OUR VIEW based on the reviewed papers.
**Sources:** Steinhardt et al. (NeurIPS 2017); Levine and Feizi (ICLR 2021).

---

## Slide 13: Which defenses were tested against which attacks (2 min, A)

**On the slide:** The matrix from `planning/COMPARISON_TABLE.md` (Table 3), one row per defense and one column per attack type, with filled and empty cells. Title: "Most defenses are only tested against some attacks."

**Visual:** Colored matrix: filled cell means the paper reports a test; empty means no reported test; mark any reported failure.

**Say:** Point out the gaps. An empty cell means we found no report in the papers, not that the defense fails. Mention the benchmarks that exist to fill the gaps (BackdoorBench).

**Label:** PAPER REPORTS for filled cells; OUR VIEW for the reading of the gaps.
**Before you present:** fill this from the papers' own experiments. If most cells are still empty, say so honestly on the slide.

## Slide 14: The evaluation problem (1.5 min, B)

**On the slide:** Schwarzschild et al.: attack results depend heavily on setup and many fail in more realistic settings. TrojanZoo: defense evaluations assume non-adaptive attackers. OpenBackdoor: attack success can look over-estimated in some text settings. Toolkits: BackdoorBench, BackdoorBox.

**Visual:** A simple three-box graphic: inconsistent datasets/models/budgets, non-adaptive attackers, ad-hoc metrics. Arrow to "benchmarks".

**Say:** Say that it is hard to rank methods by reading papers one at a time, and that this affects every comparison in the talk.

**Label:** PAPER REPORTS (each claim attributed); OUR VIEW for the conclusion.
**Sources:** Schwarzschild et al. (ICML 2021); Pang et al. (EuroS&P 2022); Cui et al. (NeurIPS 2022 D&B); Wu et al. (NeurIPS 2022 D&B).

## Slide 15: Critical assessment (1.5 min, A)

**On the slide:** Four takeaways, each tagged OUR VIEW: (1) defenses depend on assumptions that web-scale data may not satisfy; (2) stealthier attacks target the signals defenses rely on; (3) budgets are reported inconsistently; (4) certified defenses trade accuracy and scale. Each takeaway has a paper in small text.

**Visual:** Four short rows with an icon each. No paragraphs.

**Say:** Give the reasoning for each in one sentence, pointing back to the earlier slides. Be explicit that these are your conclusions, not the papers'.

**Label:** OUR VIEW throughout.

## Slide 16: Open problems (1.5 min, A)

**On the slide:** Defenses at LLM scale. Adaptive evaluation on a shared benchmark. Realistic threat models and budgets. Clean-label and stealthy attacks without losing accuracy. Poisoning of retrieval and agent memory.

**Visual:** Five items, one line each.

**Say:** Pick two to discuss for 30 seconds each, the ones you can best justify from the papers.

**Label:** OUR VIEW.

## Slide 17: Contributions and AI disclosure (0.5 min, both)

**On the slide:** Contribution table (who did what). AI disclosure: Claude (Anthropic) used for planning, site code, candidate papers and citation search, first-draft summaries; how we checked it. Website URL or QR code.

**Say:** Read the disclosure aloud briefly. Thank the audience and invite questions.

**Before you present:** the contribution table comes from `planning/CONTRIBUTIONS.md`; the disclosure text from the website, edited to match what you actually did.

---

## Backup slides (after slide 17, not presented unless asked)

- **B1:** Adaptive attackers: what is known from the papers; mark gaps as unknown.
- **B2:** Why certified defenses do not scale (DPA's partition cost, Steinhardt's convex scope).
- **B3:** Nightshade and dual use.
- **B4:** Phantom Transfer (arXiv 2026): reports an attack that survives data-level defenses; preprint, say so.
- **B5:** BackdoorBench and Sleeper Agent evidence for Table 3, if you read them.
- **B6:** Poisoning versus retrieval corruption: is PoisonedRAG training-time poisoning?

## Likely questions (practice answers aloud)

1. Which defense would you deploy and why? (Answer from assumptions: what do you control?)
2. Does a clean-label attack beat label inspection, and which defenses still apply?
3. Is 250 documents a lot, and does it hold for harmful behaviors? (Answer from Souly's own caveats.)
4. Why is DPA not used on large models?
5. Is PoisonedRAG really data poisoning?
6. How do you know a benchmark is fair to all attacks?
7. What would an adaptive attacker do to Spectral Signatures or Neural Cleanse? (Say what the papers report; do not speculate beyond that without saying so.)

## Rehearsal plan

- Rehearsal 1: read the notes aloud and time each section against the table above.
- Rehearsal 2: no notes, one person plays the instructor and asks the questions above.
- Checkpoints: slide 4 at 4.5 minutes, slide 8 at 11.5, slide 12 at 18, slide 16 at 24.5. Cut backup content, never the comparison and critique slides.