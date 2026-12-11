---
layout: page
title: Noisy Grover Search vs. QAOA for 3-SAT
description: When does quantum search stop beating random guessing on real IBM hardware? With Dr. Reucher Correa Morocho.
importance: 4
category: research
permalink: /projects/noisy-grover/
---

_November – December 2026 · With Dr. Reucher Correa Morocho · Paper under review · Code and PDF available on request_

We measured the expected cost to reach a **verified** solution for random 3-SAT instances (4–10 variables) with Grover search and QAOA, using exact
density-matrix simulation of circuits compiled for IBM Heron and runs on the **ibm_fez** and **ibm_marrakesh** processors.

- **On hardware,** Grover beat random guessing by 2.6×, 1.7× and 1.2× at 4, 5 and 6 variables, and lost from 7 variables on. A one-parameter noise model
  reproduced all simulations.
- **A rule you can check before running.** We derived a closed-form, calibration-based rule for when one Grover iteration beats guessing. It predicted
  all 84 cases tested, including 16 hardware outcomes that we wrote down before running them.

**Tools:** Qiskit, Qiskit Runtime, IBM Quantum, NumPy.
