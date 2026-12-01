# Poison Frogs! Targeted Clean-Label Poisoning Attacks on Neural Networks
Ali Shafahi et al., NeurIPS 2018

- **Owner:** A (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/1804.00792
- **Category:** attack (clean-label, targeted)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Attacker knows the feature extractor (white-box) and can add correctly-labeled poisons; does not control labels or the target.

**Evaluation:** Transfer learning with a pretrained network; end-to-end training on CIFAR-10 with watermarking (verify); metric is success on a single chosen target.

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] How many poisons are needed in each setting?
- [ ] Why does it work in transfer learning but need a trick end-to-end?
- [ ] What did Schwarzschild et al. find when re-running this attack?

## Connections
Compare mechanism (feature collision) with Witches' Brew (gradient matching) and MetaPoison (bilevel).

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
