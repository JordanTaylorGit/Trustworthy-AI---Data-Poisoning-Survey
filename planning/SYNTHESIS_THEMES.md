# Candidate synthesis themes (hypotheses to test, not conclusions)

These are threads we may be able to support with the 20 papers. For each, collect evidence from the notes, then keep it, change it, or drop it. Each theme should become one slide with a claim, evidence (cited), and our interpretation labeled as ours.

1. **Poison budgets are moving from percentages to absolute counts.** Supervised attacks are often described by fraction modified, while Souly et al., Carlini & Terzis, Wan et al., Nightshade, and PoisonedRAG report very small absolute numbers. Evidence needed: the exact figures, and whether they measure the same thing. Counterpoint: Schwarzschild et al. question budget metrics.
2. **Attacks became stealthier over time.** Label flipping and mislabeled triggers (Biggio, BadNets) vs. correctly labeled poisons (Poison Frogs, Label-Consistent, MetaPoison, Witches' Brew). Check which defenses assume visible inconsistencies.
3. **Defenses rest on assumptions about what the defender controls.** Training pipeline (ABL, DPA), trained model plus clean data (Neural Cleanse), poisoned dataset plus network (Spectral Signatures). Build a table of what each needs. Ask which assumptions fail in web-scale or crowdsourced settings.
4. **"Certified" means different things.** Steinhardt (specific defender, convex learners) vs. DPA (per-example, bounded count). Compare what each guarantees and what it costs.
5. **Evaluation inconsistency limits comparison.** Use Schwarzschild et al. and Table 4. Identify papers that evaluate against adaptive attackers and those that do not.
6. **The threat model shifts from the dataset to the pipeline.** Carlini 2024 (expired domains, snapshots), crowdsourced instruction data (Wan), knowledge bases (PoisonedRAG). Ask whether RAG corruption is still "training-time poisoning."
7. **Dual use.** Nightshade is both an attack and a tool for content owners. Discuss how that complicates defenses and the word "attack."
8. **Open problems.** Defenses at LLM scale, defenses against clean-label attacks at scale, adaptive evaluation, realistic threat models, and the gap between vision-era defenses and LLM/RAG settings.
