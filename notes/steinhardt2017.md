# Certified Defenses for Data Poisoning Attacks
Jacob Steinhardt et al., NeurIPS 2017

- **Owner:** B (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/1706.03691
- **Category:** defense (certified, bounds)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Defender removes outliers then trains a convex model; attacker adds a fraction of arbitrary poisoned points.

**Evaluation:** Convex learners (SVM, logistic regression) on image and text datasets; certified upper bound plus attacks near the bound (verify).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] What exactly is certified, and against which defender?
- [ ] Why are some datasets resilient and others not?
- [ ] Does it extend to deep networks?

## Connections
Compare 'certified' here with DPA's certificate. Different attacker, different guarantee.

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
