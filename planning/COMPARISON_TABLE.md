# Comparison Tables (core of the presentation)

Legend: `D` designed for / evaluated in the paper (verify), `?` unknown, check the paper or later work, `X` paper reports failure (verify).

## Table 1. Attacks

| Attack | Goal | Mechanism | Setting | Attacker knowledge | Labels correct (clean-label)? | Poison budget (reported) | Tested vs defenses? |
|---|---|---|---|---|---|---|---|
| Biggio 2012 | indiscriminate | gradient-based point injection | SVM | white-box | no (attacker chooses) | TODO | ? |
| Jagielski 2018 | indiscriminate / targeted-ish | optimization + statistical | linear regression | white-box and lower-knowledge | no | TODO | TRIM (own defense) |
| Poison Frogs (Shafahi 2018) | targeted | feature collision | transfer learning; CIFAR-10 end-to-end | white-box feature extractor | yes | single poison in transfer setting (verify); more end-to-end | TODO |
| BadNets (Gu 2019) | backdoor | patch trigger + relabel | outsourced training, transfer | controls training | no | TODO | ? |
| Label-Consistent (Turner 2019) | backdoor | hardened target-class images + trigger | CIFAR-10 | knows model/data | yes | TODO | ? |
| MetaPoison (Huang 2020) | targeted | bilevel, meta-learning, ensemble | CIFAR-10 from scratch; cloud service demo | surrogate/ensemble | yes | TODO | TODO |
| Witches' Brew (Geiping 2021) | targeted | gradient matching | CIFAR-10, ImageNet from scratch | surrogate model | yes | TODO | several defenses (verify) |
| Carlini & Terzis 2022 | backdoor + targeted | caption-paired poisons | contrastive image-text | adds web data | n/a | tiny fraction of data (verify exact) | TODO |
| Wan 2023 | backdoor-like (trigger phrase) | crafted instruction-tuning examples | LLM instruction tuning | contributes data | mixed (verify) | about 100 examples (verify) | simple defenses |
| Nightshade 2024 | targeted (prompt-specific) | image features shifted toward other concept | text-to-image diffusion | adds image-text pairs | yes (looks aligned) | under 100 per concept (verify) | TODO |
| PoisonedRAG 2025 | targeted | injected knowledge-base texts | RAG | black-box and white-box | n/a | few texts per question (verify) | several defenses (verify) |
| Souly 2025 | backdoor | trigger documents in pretraining | LLM pretraining/fine-tuning | contributes data | n/a | about 250 documents (verify) | n/a |
| Carlini 2024 (vector, not an algorithm) | enables any of the above | expired domains, snapshot timing | web-scale datasets | none on training | n/a | cost estimates (verify) | proposes integrity checks |

## Table 2. Defenses

| Defense | Family | Targets | Defender needs | Guarantee | Assumption that could break it (verify) |
|---|---|---|---|---|---|
| Steinhardt 2017 | certified (for outlier removal + ERM) | indiscriminate | convex learner | bound on worst-case loss for that defender | specific defender; convex models |
| Spectral Signatures (Tran 2018) | sanitization | backdoor | poisoned dataset + trained network | none (theory under simple model) | poison separable in representation space |
| Neural Cleanse (Wang 2019) | model inspection | backdoor | trained model + clean samples | none | small patch-like triggers, single target label |
| Anti-Backdoor Learning (Li 2021) | robust training | backdoor | controls training | none | poison learned faster than clean |
| Deep Partition Aggregation (Levine 2021) | certified | general poisoning | controls training | certificate on number of poisoned samples | accuracy loss; scalability |
| TRIM (in Jagielski 2018) | robust training | regression poisoning | knows rough poison fraction (verify) | analysis under assumptions | verify |

## Table 3. Which defenses were tested against which attacks (to fill and critique)

Rows are defenses, columns are attack types. Fill from the papers' own experiments first, then from later papers (Schwarzschild, Geiping, Phantom Transfer). A column full of `?` is itself a finding.

| Defense | Indiscriminate / label flip | Clean-label targeted | Patch backdoor | Label-consistent backdoor | LLM / instruction tuning | RAG |
|---|---|---|---|---|---|---|
| Steinhardt 2017 | D (MNIST 1-7, Dogfish, IMDB Enron); X (Koh et all. 2018) | n/a | n/a | n/a | ? | ? |
| Spectral Signatures | n/a | ? | D (CIFAR-10 pixel/pattern backdoors) | X (ABL, SleeperAgent) | ? | ? |
| Neural Cleanse | n/a | n/a | D (BadNets on 4 tasks, 2 Trojan models) | X (SleeperAgent, GDP) | ? | ? |
| Anti-Backdoor Learning | n/a | D as backdoor style attack(CIFAR-10 88.5% to 0.08%) | D (BadNets, Trojan, Blend, CIFAR-10, GTSRB, ImageNet subset) | D | ? | ? |
| Deep Partition Aggregation | certificate | certificate | certificate | certificate | ? | ? |
| TRIM | D (regression) | D | n/a | n/a | n/a | n/a |

## Table 4. Evaluation setup (for the "results are not comparable" slide)

| Paper | Datasets | Models | Metrics | Poison budget measure | Adaptive attacker? | Code released? |
|---|---|---|---|---|---|---|
| (fill one row per paper from its experiments section) | | | | | | |

## Critical-assessment prompts

- Are budgets realistic? A fraction of a web-scale dataset can still be millions of items. Compare with Carlini 2024's cost estimates.
- Was any defense evaluated against an attacker who knows the defense (adaptive)? Which papers did this?
- Do the papers share datasets, architectures, metrics? What did Schwarzschild et al. find?
- Do vision results transfer to LLMs and RAG?
- Is the guarantee certified or empirical, and what exactly does it cover?
- Does the threat model match a real pipeline (web scraping, crowdsourced fine-tuning data, shared checkpoints)?

## Leads for filling Table 3 (found while checking software; verify each)

- **BackdoorBench** implements Spectral Signatures and Anti-Backdoor Learning and reports evaluations of many attack-defense pairs. Use it as evidence for which defenses hold against which attacks, and as a tool if you want to run a small experiment.
- **Sleeper Agent (Souri et al., NeurIPS 2022, arXiv 2106.08970)** is a hidden-trigger backdoor attack that, per its defenses section, was tested against Spectral Signatures, Activation Clustering, and DP-SGD. It reports that Neural Cleanse did not flag the backdoored class in its experiments, and that defenses showed a robustness-accuracy trade-off. Read it, then decide whether to add it as an extra evidence source (it is not one of your 20 papers).
- **Phantom Transfer (Draganov et al., arXiv 2602.04899)** reports an LLM poisoning attack that survives 11 data-level defenses. Cite it in the critical-assessment slides as recent evidence about adaptive attackers, with its preprint status noted.
- **TrojanZoo and OpenBackdoor** both argue that earlier evaluations were non-unified and non-adaptive (TrojanZoo) or over-estimated attack success in some settings (OpenBackdoor). These support your "results are not comparable" slide alongside Schwarzschild et al.
