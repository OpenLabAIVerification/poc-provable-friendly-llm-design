# Gemma 4 12B: the initial step

The condensed record of the project's first step: 26 experiments on Gemma 4 12B with the weights unchanged, run in November 2026. This step is closed. The project continues on Qwen3.6-35B-A3B, with its own plan.

Each row below is one experiment: its question and its result. The full experiment write-ups, scripts and result files are not published here. They can be added on request: [open an issue](https://github.com/ai-verification-observatory/poc-provable-friendly-llm-design/issues).

## What this step showed

- **Replacing the nonlinear parts works on this model.** GELU and the softmax's exp run as piecewise polynomials in integers. The normalisation runs exactly in integers and needs no polynomial. The 30·tanh output cap is not replaced.
- **Quality barely moves.** With everything on a 2^-16 grid, perplexity changes by −0.05% and ARC-Challenge accuracy goes from 95.73% to 95.48%, which is not a significant difference.
- **The choice of polynomial matters.** A Chebyshev cubic stays about 80 times closer to the original than a Hermite cubic with the same pieces and degree.
- **Nothing is known yet about proof cost.** No proof was generated. The proof-side rows are readings of a prover's source and published figures.

## Terms

- **Original:** the unmodified model, with exact functions in floating point.
- **Distance:** the mean KL divergence, in nats, from the original's next-token distribution to the modified model's. It is measured on 64 web documents (C4) in chat format, 256 scored tokens each. Later experiments use 128 documents.
- **Reference distance:** the distance between two exact runs of the original that differ only in the attention code path: 3.67e-6 nats on 64 documents. A change smaller than this cannot be told apart from a change of code path.
- **ARC:** ARC-Easy (2,376 questions) and ARC-Challenge (1,172), answered at temperature 0. "All ARC" is the 3,548 together.

## Measuring quality

| # | Question | Result |
|---|---|---|
| 001 | Which benchmarks can the evaluation tool (Inspect) run on this model? | It scores generated answers only, not the likelihood of each choice. Shortlist: HellaSwag, ARC, BoolQ and an MMLU subset. |
| 002 | How do three polynomial GELUs score on 64 documents of raw text? | Perplexity appeared to drop by 18.5% (Hermite) and 9.3% (PUMA). Flagged as anomalies; 003 explains them. |
| 003 | Are those gains an artefact of scoring a chat model on raw text? | Yes. In chat format the original's perplexity goes from 260 to 17 and the gains vanish: Hermite +0.16%, PUMA +0.99%, DAPA-inspired −0.06%. |
| 004 | Can ARC be scored through the tool, and how fast? | Yes. On a 100-question pilot, 94 to 96 answers are correct across versions. |
| 005 | Do polynomial GELUs change ARC accuracy? | No. On all ARC: original 97.41%, Hermite 97.58%, PUMA 97.29%, DAPA-inspired 97.66%, Chebyshev 97.35%. A repeat of the original gives 97.46%. |
| 022 | Does the reference distance hold on 128 documents? | It is 2.77e-6 nats, 0.76 of the 64-document value. A few documents carry most of any distance, and they are a regular part of the distribution. |

## Choosing the GELU polynomial

In floating point, before any fixed point.

| # | Question | Result |
|---|---|---|
| 006 | Is a Chebyshev cubic closer to the original than a Hermite cubic? | Yes: 6.2e-5 nats against 5.2e-3, and closer on 64 of 64 documents. Chebyshev is carried forward. |
| 011 | How far does a DAPA-inspired piecewise linear GELU move the outputs? | 2.7e-3 nats, 43.7 times further than Chebyshev. Set aside. |

PUMA's polynomial is set aside for its perplexity increase of +0.99% [+0.77, +1.23] (003).

## Each function in integers

| # | Function | Question | Result |
|---|---|---|---|
| 008 | GELU | From how many fractional bits does the integer Chebyshev cubic hold? | It holds at 10, 12 and 16 bits and fails at 8. 12 bits are carried forward. |
| 009 | GELU | Does the integer cubic at 12 bits change ARC accuracy? | No: −0.08 percentage points [−0.27, +0.10] on all ARC. |
| 007 | exp | In float, how far do four replacements of the softmax's exp move the outputs? | As multiples of the reference distance: 256-entry table 0.86, cubic 1.13, I-BERT polynomial 1.69, 16-entry table 20. Perplexity stays within ±1% for all. |
| 012 | exp | How many bits does each need in integers? | The I-BERT polynomial passes with 8 fractional bits for the scores, 16 for exp and 16 for the probabilities (perplexity +0.011%). The cubic and the 256-entry table failed their control run, so they have no answer. |
| 016 | exp | Why does one document move under every integer softmax? | Not an artefact of the simulation. The softmax differences stay small everywhere; the difference then grows sharply at two positions, in layers 19 and 20. What amplifies it is unresolved. |
| 010 | GELU and exp | Do the two integer pieces together change ARC accuracy? | Their distances add (6.78e-5 nats with the I-BERT polynomial). All ARC: 97.29% against 97.41% for the original. The comparison mixes in a software update, so the softmax's own effect is not isolated. |
| 014 | Normalisation | Approximate 1/√, or let the prover supply the rounded result and check it? | Check it. The step fits a prover's existing inequality checks, so no approximation is needed. A reading of the prover's source. |
| 015 | Normalisation | What sizes do the values take? | The sums of squares fit 64 bits with at least 12 fractional bits everywhere. One scale per site suffices at 2 of 8 sites; the other 6 need a scale per layer. |
| 017 | Normalisation | How many bits do its three roundings need? | 16, 12 and 16 fractional bits pass at all 337 places on 128 documents, with a small margin. |
| 024 | Gains and scalar | Can the learned gains and the per-block learned scalar be integers? | Yes at both tested settings. The widest product needs 52 bits. |
| 019 | 30·tanh cap | What does a proof have to do with the output cap? | The cap keeps the order of the scores, so at temperature 0 the chosen token does not depend on it and it can stay outside the proof. A study, no run. |
| 020 | 30·tanh cap | With the cap removed, does the top token ever change? | At 0 of 32,768 positions. The scores before the cap range from −171 to 83. |

## Everything together

| # | Question | Result |
|---|---|---|
| 018 | Do the integer GELU, exp and normalisation together keep quality? | Their distances add (total = 1.01 times the sum of the parts). Perplexity −0.046% [−0.082, −0.012]. ARC-Challenge 95.39%, against 95.48% with GELU and exp only: −0.085 percentage points [−0.252, +0.082]. |
| 021 | What does a version that stays in integers need, operation by operation? | Two integer steps were missing: the learned gains at four normalisation sites and a per-block learned scalar (done in 024). The weights are no obstacle. FlashProve as published does not accept this model. A study, no run. |
| 025 | How far does naive fixed point move the outputs: the exact functions read from tables, no polynomial? | 1.56e-5 nats, against 7.59e-5 for the polynomials. ARC-Challenge is alike: 95.56% and 95.39%. |
| 026 | With every value between operations on a 2^-16 grid, is quality kept? | Yes for both. Naive fixed point: 1.62e-5 nats, ARC-Challenge 95.65%. Polynomials: 6.82e-5 nats, 95.48%. Original: 95.73%. |

## Proof side

Reading and arithmetic only. No prover was run.

| # | Question | Result |
|---|---|---|
| 013 | What would FlashProve have to check for the integer GELU and softmax? | Per element, a GELU as a 2^16-row table needs 3 lookup keys and the cubic needs 10. Counts of checks, not costs. |
| 023 | From FlashProve's published figures, what would proving this model with these pieces cost? | An estimate with no verdict: 82 to 1,655 prompt tokens per second, against 111 measured for the model FlashProve publishes. The published figures are end to end, so the range cannot be narrowed. |

## Limits

- One model file, one runtime, 64 to 128 documents and one task. Perplexity and ARC do not separate the versions.
- The sums inside matrix products run in float and are then rounded to the grid. The 30·tanh cap stays in float for perplexity and is removed for ARC.
- Numbers here are reported by the project and have not been reproduced by anyone else.
