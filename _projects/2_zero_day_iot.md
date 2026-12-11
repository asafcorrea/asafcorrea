---
layout: page
title: Zero-Day Intrusion Detection for IoT and IIoT
description: Why unseen stealthy attacks pass as benign, and what helps. With Dr. Reucher Correa Morocho.
importance: 1
category: research
permalink: /projects/zero-day-iot/
---

_July 2026 – present · With Dr. Reucher Correa Morocho (Universidad Nacional de Piura) · Paper under review · Code and PDF available on request_

### The question

Intrusion detectors for the Internet of Things are usually tested only on attacks they saw during training, and on public datasets such as CICIoT2023
they often report accuracies close to 99%. A deployed detector faces a harder question: **what happens when an attack family it has never seen
appears?** If the new attack is labeled as some other attack, an alarm still goes off. If it is labeled as benign, it passes silently. Closed-set
accuracy cannot measure that failure, because a closed-set test set contains no unseen attacks.

### How we measured it

- **Leave-one-family-out protocol.** We train on six attack families plus benign traffic and test on the seventh, for every family, on two testbeds:
  CICIoT2023 (45M flows, 105 devices) and the newer industrial CIC IIoT 2025.
- **An operational metric.** The _evasion rate_ is the share of an unseen family that is classified as benign and not flagged, at a fixed budget of
  extra alarms on benign traffic. It answers the practical question: how much of a new attack gets through?
- **A robustness check.** Results are repeated on a time-ordered, deduplicated split.

### What we found

1. **Floods are easy, stealthy attacks are not.** Unseen flooding attacks are almost never accepted as benign. Unseen reconnaissance, spoofing,
   brute-force and web attacks pass as benign in **12–52%** of cases with a neural detector, and up to 98.5% with a random forest.
2. **Novelty scores barely help.** We benchmarked seven post-hoc out-of-distribution scores (MSP, energy, Mahalanobis, kNN and others). The best one
   lowers stealthy evasion by only **4–6 points**, and no score is best for every family.
3. **The cause is in the features.** The family that evades most is the one that overlaps most with benign traffic. Changing only the window length
   (1–10 s) moves overlap and evasion together (Spearman **ρ = 0.91** over 70 family–window pairs), which turns a correlation into a controlled test.
4. **Observing consequences helps.** Adding seven physical sensor readings, which see what an attack _does_ rather than what its traffic looks like,
   cuts evasion of unseen spoofing from **45.2% to 29.5%** without harming other families. A supervised contrastive embedding, a common remedy, brings
   no gain.

### Take-away

Zero-day IoT detection is limited more by **what the features observe** than by the detector. Better novelty scores alone will not close the gap for
quiet attacks; richer signals, such as device and sensor data, can.

**Tools:** Python, PyTorch, scikit-learn, pandas.
