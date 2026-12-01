# Poisoning Attacks on LLMs Require a Near-constant Number of Poison Samples
Alexandra Souly et al., arXiv preprint 2025

- **Owner:** A (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/2510.07192
- **Category:** frontier (LLM pretraining, poison budget)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Attacker inserts a fixed number of poisoned documents into pretraining or fine-tuning data; simple trigger backdoors.

**Evaluation:** Models from 600M to 13B parameters on compute-optimal data; ablations on density and distribution (verify).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] What behaviors were backdoored, and are they realistic threats?
- [ ] Do the results hold for larger models or for more harmful behaviors?
- [ ] What defenses does it suggest?

## Connections
Budget argument. Pair with Carlini 2024 and Schwarzschild.

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
