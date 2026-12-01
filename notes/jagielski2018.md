# Manipulating Machine Learning: Poisoning Attacks and Countermeasures for Regression Learning
Matthew Jagielski et al., IEEE S&P 2018

- **Owner:** A (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/1804.00308
- **Category:** attack (indiscriminate, regression)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Attacker injects points; evaluates both white-box optimization attack and a lower-knowledge statistical attack (verify).

**Evaluation:** Health, loan, housing datasets; regression error metrics; also evaluates TRIM defense (verify).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] What poison fraction do the attacks need?
- [ ] What does TRIM assume about the fraction of poison?
- [ ] What was the bug noted on arXiv about TRIM's earlier results, and how did the numbers change?

## Connections
Contains a defense (TRIM) so appears in both tables. Compare TRIM with Steinhardt (what each assumes about clean data).

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
