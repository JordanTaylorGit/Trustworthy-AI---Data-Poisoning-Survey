# Witches' Brew: Industrial Scale Data Poisoning via Gradient Matching
Jonas Geiping et al., ICLR 2021

- **Owner:** A (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/2009.02276
- **Category:** attack (gradient matching, targeted)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Attacker crafts clean-label poisons for a chosen target; assumes knowledge of a surrogate model and training setting (verify).

**Evaluation:** CIFAR-10 and ImageNet from-scratch; cloud vision service demo; tests several defenses (verify which).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] Which defenses were tested and what were the results?
- [ ] What is the perturbation budget and poison fraction on ImageNet?
- [ ] Does the attack need the victim's exact training setup?

## Connections
Compare with MetaPoison, Poison Frogs. Pair with the defense papers for the attack-vs-defense table.

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
