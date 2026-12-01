# Deep Partition Aggregation: Provable Defense against General Poisoning Attacks
Alexander Levine et al., ICLR 2021

- **Owner:** B (A = attacks + frontier, B = defenses + surveys; change if needed)
- **Link:** https://arxiv.org/abs/2006.14768
- **Category:** defense (certified, partition)
- **Read in full:** [ ]   **Summary on site checked against paper:** [ ]

> Everything under "Paper claims" was pre-filled from the abstract and general knowledge by an AI tool. Items marked (verify) are guesses. Check each one against the paper and correct it.

## Paper claims
**Threat model:** Poisoning of up to a bounded number of training samples (insertion, deletion, modification); defender controls training.

**Evaluation:** MNIST and CIFAR-10; certified accuracy vs number of poisoned samples (verify).

**Poison budget (as reported):** TODO
**Key results (numbers with table/figure reference):** TODO
**Stated limitations (authors' own):** TODO

## Questions to answer from the paper
- [ ] How does certified accuracy trade off with the number of partitions?
- [ ] Does it scale to large datasets or LLMs?
- [ ] How does the certificate count poisons (samples vs fraction)?

## Connections
Certified family. Compare with Steinhardt; discuss scalability.

## Our interpretation (write this yourselves; keep it separate from the paper's claims)
Strengths:

Limitations / what the evaluation does not show:

How it would fare against the other side (which attacks or defenses it breaks or is broken by):

Slide-worthy takeaway (one sentence):
