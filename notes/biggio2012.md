# Poisoning Attacks against Support Vector Machines
Battista Biggio et al., ICML 2012

- **Owner:** A (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/1206.6389
- **Category:** attack (indiscriminate, classic ML)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** White-box: attacker knows training data and learner, can inject points into training set.

**Evaluation:** Digit-classification experiments with SVMs (linear and kernel); metric is test/validation error (verify datasets).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] Is the injected point's label chosen by the attacker, and is it realistic?
- [ ] How strong is the knowledge assumption, and what happens with less knowledge?
- [ ] Does the gradient-ascent idea carry over to deep networks, and what breaks?

## Connections
Foundation for Muñoz-style and later bilevel attacks; compare mechanism with Witches' Brew and MetaPoison.

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
