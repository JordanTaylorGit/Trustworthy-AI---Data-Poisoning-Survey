# Label-Consistent Backdoor Attacks
Alexander Turner et al., arXiv preprint 2019

- **Owner:** A (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/1912.02771
- **Category:** attack (backdoor, clean-label)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Attacker adds correctly-labeled target-class images modified to be hard to learn, then uses trigger at test time.

**Evaluation:** CIFAR-10; clean accuracy and attack success with and without the hardening step (verify).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] What fraction of the target class must be poisoned?
- [ ] Does the attack still work if the trigger is small or unobtrusive?
- [ ] Which later defense papers evaluate on this attack?

## Connections
Stealthier version of BadNets. Check which defenses (Spectral Signatures, ABL) were tested against label-consistent attacks in other papers.

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
