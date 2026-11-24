<div align="center">

# Provable-friendly LLM design

**Can the nonlinear parts of an LLM be replaced by piecewise polynomials, how much does that change model quality, and is the result easier to prove?**

[![Status: active](https://img.shields.io/badge/status-active-2EA44F)](#status)
[![Proof cost: not measured](https://img.shields.io/badge/proof%20cost-not%20measured-lightgrey)](#3-is-it-easier-to-prove)
[![AI Verification Observatory](https://img.shields.io/badge/org-AI%20Verification%20Observatory-0a3d62)](https://github.com/ai-verification-observatory)

</div>

A proof system computes on integers, with additions, multiplications and table lookups. An LLM computes on floating-point numbers and uses functions such as GELU, exp and tanh. This repository changes the model side: it replaces each nonlinear function by a piecewise polynomial, puts the values on a fixed-point grid, and measures what changes.

## Status

Active. The initial step, on Gemma 4 12B with the weights unchanged, is closed: its 26 experiments are condensed in [`gemma-4-12b/`](gemma-4-12b/README.md). The project continues on Qwen3.6-35B-A3B. No proof has been generated, so nothing here says yet whether the converted model is easier to prove.

## The idea

A piecewise polynomial cuts the input range into pieces and uses one low-degree polynomial on each piece. Once the piece is chosen, the function costs a few additions and multiplications, which a proof system handles directly.

A proof system has no floating point either. Values are stored as integers with a fixed scale, here multiples of 2^-16, and every rounding step is explicit.

The weights stay unchanged. The model is converted after training and compared with the original on the same inputs.

Quality and proof cost are measured separately. One does not predict the other.

## Open questions

| # | Question | Answer |
|---|---|---|
| 1 | Claim | **Quality:** with the weights unchanged, Gemma 4 12B with its GELU and softmax exp replaced by piecewise polynomials, in fixed point, changes its perplexity by less than 0.1% and its ARC-Challenge accuracy by no significant amount. **Proof cost:** open. |
| 2 | Setting | `gemma-4-12B-it-QAT-Q4_0.gguf`, weights unchanged, run in a patched llama.cpp. Each experiment card records the exact files, versions and commands. Next model: Qwen3.6-35B-A3B. |
| 3 | Adversary | None in this repository. It measures a model, not a protocol. The trust model belongs to the proof system that would prove the converted model. |
| 4 | Mechanism | Replace each nonlinear function by a piecewise polynomial computed in integers, and round the other values to a 2^-16 grid. A naive fixed-point version, with the exact functions read from lookup tables, serves as the baseline: it shows what fixed point alone changes. |
| 5 | Success criterion | **Quality:** as used in the experiments so far, a perplexity change inside ±1% and no significant change in task accuracy against the original, on a fixed evaluation set. The threshold and the tasks are still open. **Proof cost:** open; it needs a proof system that runs the converted model, and none does yet. |
| 6 | Out of scope | Training and provable training. Adapting a proof system. Any claim that the converted model is equivalent to the original. Inference speed. |

## Results so far

All from the initial step on Gemma 4 12B. The record of each experiment is in [`gemma-4-12b/`](gemma-4-12b/README.md).

### 1. Can the nonlinear parts be replaced?

| Function | Where | Replacement | State |
|---|---|---|---|
| GELU | feed-forward block, 48 layers | Chebyshev cubic on 8 pieces, in integers | done |
| exp | attention softmax, 48 layers | I-BERT's degree-2 polynomial on pieces of width ln 2, in integers | done |
| Square root and division | normalisation | computed exactly in integers; no polynomial needed | done |
| 30·tanh | cap on the output scores | none yet; planned as a piecewise Chebyshev cubic | open |

### 2. How much does model quality change?

Gemma 4 12B, weights unchanged. In both converted versions the other values (matrix products, position rotations, residuals, gains) are rounded to the 2^-16 grid.

| Version | Nonlinear functions | Distance from original (nats) | Perplexity change [95% interval] | ARC-Challenge, correct of 1,172 |
|---|---|---|---|---|
| Original | exact, float | 0 | 0 | 95.73% (1,122) |
| Naive fixed point (baseline) | exact values read from tables | 1.62e-5 | +0.02% [−0.01, +0.07] | 95.65% (1,121) |
| Piecewise polynomials | polynomials | 6.82e-5 | −0.05% [−0.09, −0.02] | 95.48% (1,119) |

- **Distance from original** is the mean KL divergence from the original's next-token distribution to the converted model's, over 16,384 scored tokens of 64 web documents (C4) in chat format. For scale, two exact runs of the original that differ only in the attention code path are 3.67e-6 nats apart.
- **Fixed point alone** (baseline against original): perplexity +0.02%, ARC −0.09 percentage points [−0.25, +0.08], which is 1 question.
- **Polynomials on top of fixed point** (polynomials against baseline): the outputs move 5.2e-5 nats further [3.2e-5, 7.2e-5]. ARC changes by −0.17 percentage points [−0.64, +0.30] (p = 0.73), which is 2 questions.
- **Polynomials against the original:** perplexity −0.05%, ARC −0.26 percentage points [−0.70, +0.19] (p = 0.45). No ARC difference is significant.

Limits:

- One model, 64 documents and one task. Perplexity and ARC do not separate the versions, so harder benchmarks are needed.
- Not everything runs in integers yet. The 30·tanh cap stays in float for perplexity and is removed for ARC, where removing it changed the top token at 0 of 32,768 tested positions. The sums inside matrix products run in float and are then rounded to the grid.
- The original's ARC score comes from an earlier run under a different software build, so comparisons with it are less controlled than polynomials against baseline.

Earlier results on the GELU alone, in float:

- The choice of polynomial matters. A Chebyshev cubic stays about 80 times closer to the original than a Hermite cubic with the same pieces and degree (6.2e-5 against 5.2e-3 nats).
- On all 3,548 ARC questions (Easy and Challenge), no polynomial GELU differs from the original in accuracy: every interval lies inside ±0.6 percentage points.
- **Negative.** Early perplexity gains of up to 18.5% came from scoring a chat model on untemplated text. In chat format the original's perplexity drops from 260 to 17 and the gains disappear.

### 3. Is it easier to prove?

Not measured. No proof system runs the converted model yet.

The only evidence so far is a count read from FlashProve's source: per element, a GELU as a 2^16-row lookup table needs 3 lookup keys and the cubic needs 10. This counts checks for one function in one prover. It is not a measured cost.

## How results are reported

- Each experiment is written as a card before it runs: the question, what varies, what stays fixed, what is measured, and how each possible outcome will be read. A result the card did not anticipate is labelled as such.
- Each result comes with its noise: a repeat of the original model, and an interval with its sample size. Failed and stopped runs are kept.
- Quality numbers are empirical. A proof of the converted model's execution would show that the converted model was run, not that it gives the same outputs as the original.

The full rules for contributors and coding agents are in [AGENTS.md](AGENTS.md).

## Related work

| Work | Why it matters here |
|---|---|
| Anthropic, [Provable inference](https://www.anthropic.com/research/provable-inference) and [FlashProve](https://github.com/anthropics/FlashProve) | A candidate proof system for the converted model, not selected. Its nonlinear functions use lookup tables. |
| [zkLLM](https://arxiv.org/abs/2404.16109) | Zero-knowledge proofs for LLM inference, with a dedicated argument for attention. |
| Kim et al., [I-BERT](https://proceedings.mlr.press/v139/kim21d.html) (ICML 2021) | Integer-only polynomial approximations of GELU and exp. Source of the exp polynomial used here. |
| [PUMA](https://arxiv.org/html/2307.12533v3) (2023) | A piecewise polynomial GELU. Tested here and set aside: the only candidate with a measurable perplexity increase (+0.99%). |
| [DAPA](https://arxiv.org/html/2603.19338v1) (DAC 2026) | Distribution-weighted piecewise linear activations. A candidate inspired by it was tested and set aside. |

## Decisions

| Date | Decision | Why |
|---|---|---|
| 2026-11-09 | Chebyshev cubic for the GELU. | Same pieces and degree as the Hermite cubic, outputs about 80 times closer to the original. |
| 2026-11-10 | Piecewise polynomials are the focus. Lookup tables appear only in the naive fixed-point baseline. | Existing provers already use lookup tables. Polynomials are expected to be more versatile and reusable for training. This is a rationale, not a measured result. |

## Repository

Maintained by [@linkofrivia](https://github.com/linkofrivia), in the [AI Verification Observatory](https://github.com/ai-verification-observatory). It complements [inference-proofs](https://github.com/ai-verification-observatory/inference-proofs), which measures today's provers on unmodified models. Each result is recorded as a finding in the [knowledge base](https://github.com/ai-verification-observatory/knowledge-base).

Code is licensed under [Apache-2.0](LICENSE). The organisation's default for text, data and results is CC BY 4.0; that licence file is not added here yet.

The most useful contributions right now are a benchmark that separates the converted model from the original, or a proof-cost measurement for one replaced function. [Open an issue](https://github.com/ai-verification-observatory/poc-provable-friendly-llm-design/issues).
