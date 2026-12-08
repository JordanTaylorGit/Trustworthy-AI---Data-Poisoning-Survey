# Table 3 reference

## Cell codes

- **T** = tested in the defense's own paper
- **X** = tested by a later paper (named)
- **C** = covered by a certificate (theory), not by an attack experiment
- **fail** = a paper reports the defense failing or only partly working
- **n/a** = outside what the defense was designed for
- **?** = no report found in this pass (not the same as "fails")

## Matrix

| Defense | Indiscriminate / label flip | Clean-label targeted | Patch backdoor | Label-consistent / hidden-trigger backdoor | LLM / instruction tuning | RAG |
|---|---|---|---|---|---|---|
| Steinhardt 2017 | T (MNIST-1-7, Dogfish, IMDB, Enron). X fail: Koh et al. 2018 stronger attacks | n/a | n/a | n/a | ? | ? |
| Spectral Signatures 2018 | n/a | X partial: DP-InstaHide and Geiping et al. 2021 re-implement it against gradient matching (results not read) | T (CIFAR-10 pixel/pattern backdoors). X works on BadNets/Trojan (ABL reproduction); fail at low poison counts (SPECTRE, check) | X fail: ABL reproduction (CL, SIG, Blend, Dynamic); Sleeper Agent leaves 37% attack success | ? | ? |
| Neural Cleanse 2019 | n/a | n/a | T (BadNets on 4 tasks, 2 Trojan models). Assumes one target label, input-agnostic trigger | X fail: Sleeper Agent (no anomaly score above 2); GDP (no ASR reduction) | ? | ? |
| Anti-Backdoor Learning 2021 | n/a | T as a backdoor-style attack: FC (feature collision) 88.5% to 0.08% on CIFAR-10 | T (BadNets, Trojan, Blend, Dynamic on CIFAR-10, GTSRB, ImageNet subset). Weaker on Blend and Dynamic | T (CL 99.8% to 0%, SIG 99.5% to 0.1%). X partial: GDP 47.7% to 27.6% | ? | ? |
| DPA 2021 | C (label flips via SS-DPA; MNIST, CIFAR-10, GTSRB) | C only if poisons fit the certified count (our inference) | C only if poisons fit the certified count (our inference) | C only if poisons fit the certified count (our inference) | ? | ? |
| TRIM 2018 | T (regression datasets) | n/a | n/a | n/a | n/a | n/a |

## Evidence behind the non-obvious cells

**Anti-Backdoor Learning (read in full).** Tested against 10 attacks: BadNets, Trojan, Blend, Dynamic, SIG, CL (Turner's label-consistent attack), and four feature-space attacks (FC, DFST, LBA, CBA). On CIFAR-10, ASR for CL drops from 99.83% to 0% and for FC from 88.52% to 0.08%. The authors say ABL is not best on every attack: Blend and SIG, which mix the trigger with image background, are harder to isolate, and Dynamic and CBA are the toughest (CBA still 29.81%). At a fixed 1% isolation rate it holds up to 70% poisoning for BadNets and 50% for Trojan, Blend, and Dynamic, and breaks at 70% for the latter. The authors state that adaptive attacks are not designed in the literature and leave them to future work. Their reproduction of Spectral Signatures and Activation Clustering found high detection on BadNets and Trojan but poor detection on Blend, Dynamic, SIG, and CL. **Caution:** that last finding is a competitor reproducing baselines, so labeled it "reported by ABL's authors."

**Steinhardt (snippets).** The certified bound applies to a defender doing outlier removal (sphere and slab) followed by a convex learner, with an "oracle" version where the outlier model is not affected by poison. MNIST-1-7 and Dogfish stayed within about 4% test error up to 30% poisoning; IMDB went from 12% to 23% error with 3% poison. When the defense estimates its statistics from poisoned data, MNIST-1-7 error rose from about 1% to 40% at 30% poison. Koh, Steinhardt, and Liang (arXiv 1811.00741) later showed stronger attacks that break these sanitization defenses on Enron and Dogfish.

**Spectral Signatures (snippets).** CIFAR-10 backdoors with as few as 250 poisoned examples (5% of a class); removing flagged examples and retraining brought backdoor success down to comparable to clean training. Sleeper Agent (Souri et al.) reports it leaving 37.17% attack success at a 1% budget. SPECTRE (Hayase et al., arXiv 2104.11315) reports a PCA-based defense failing for 64 to 256 poisons under the pixel attack; check whether its baseline is Tran et al.'s method.

**Neural Cleanse (authors' slides plus later papers).** Evaluated on four BadNets models (MNIST, GTSRB, YouTube Face, PubFig) and two Trojan models. Later papers report: Sleeper Agent finds no anomaly score above its threshold of 2 for the backdoored class; GDP (arXiv 2403.16365) shows no ASR reduction for its attack; DFST (arXiv 2012.11212) reports anomaly indices below the threshold on all its models. Another paper notes Neural Cleanse assumes a single target class and an input-agnostic trigger.

**DPA (abstract and result snippets).** Certifies over a general threat model (insert or delete a bounded number of samples) and, via SS-DPA, label flips. Reported numbers vary by version: the ICLR-era version says DPA certifies at least 50% of test images against over 500 insertions on MNIST but only nine on CIFAR-10, and SS-DPA median certified label flips are 392 on CIFAR-10 (vs 175 for the prior method) and 645 on MNIST. The earlier arXiv abstract gives different SS-DPA numbers, so cite one version. **Our inference:** nine insertions is far below the roughly 500 poisons (1% of CIFAR-10) that gradient-matching attacks use, so the certificate does not cover those attacks.

**Witches' Brew (authors' slides, snippet).** The slides claim robustness to "recently proposed defenses based on filtering and differential privacy," and an appendix details a DP defense. I did not confirm which filtering defenses it tested, so do not write "tested against Spectral Signatures" unless you see it in the paper.