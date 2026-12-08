<div align="center">

# Provable-friendly LLM design

**Can the nonlinear parts of an LLM be replaced by piecewise polynomials, how much does that change model quality, and is the result easier to prove?**

[![Status: polynomial question closed](https://img.shields.io/badge/status-polynomial%20question%20closed-lightgrey)](#status)
[![Proof cost: not measured](https://img.shields.io/badge/proof%20cost-not%20measured-lightgrey)](#3-is-it-easier-to-prove)
[![AI Verification Observatory](https://img.shields.io/badge/org-AI%20Verification%20Observatory-0a3d62)](https://github.com/ai-verification-observatory)

</div>

A proof system computes on integers, with additions, multiplications and table lookups. An LLM computes on floating-point numbers and uses functions such as GELU, exp and tanh. This repository changes the model side: it replaces each nonlinear function by a piecewise polynomial, puts the values on a fixed-point grid, and measures what changes.

## Status

The polynomial question is closed for now. Two steps were run, both with the weights unchanged:

- Gemma 4 12B, 26 experiments, condensed in [`gemma-4-12b/`](gemma-4-12b/README.md).
- Qwen3.6-35B-A3B, 7 experiments and 4 short checks, condensed in [`qwen3.6-35b-a3b/`](qwen3.6-35b-a3b/README.md).

On both models the nonlinear parts can be replaced by piecewise polynomials with no accuracy change detected. On Qwen, lookup tables do as well, and by an estimated count they need about 2.9 times fewer lookups than the polynomials in a FlashProve-style prover. No proof has been generated, so no proof cost has been measured. The next question is not chosen yet.

## The idea

A piecewise polynomial cuts the input range into pieces and uses one low-degree polynomial on each piece. Once the piece is chosen, the function costs a few additions and multiplications, which a proof system handles directly.

A proof system has no floating point either. Values are stored as integers with a fixed scale, here multiples of 2^-16, and every rounding step is explicit.

The weights stay unchanged. The model is converted after training and compared with the original on the same inputs.

Quality and proof cost are measured separately. One does not predict the other.

## Open questions

| # | Question | Answer |
|---|---|---|
| 1 | Claim | **Quality:** with the weights unchanged, replacing the nonlinear functions by piecewise polynomials in fixed point changes accuracy by no detected amount. Gemma 4 12B: perplexity moves by less than 0.1% and ARC-Challenge accuracy by no significant amount. Qwen3.6-35B-A3B: 62.7% on 1,000 benchmark questions, against 62.7% for the original. **Proof cost:** not measured. By an estimated count for a FlashProve-style prover, the polynomials need more lookups than lookup tables, not fewer. |
| 2 | Setting | `gemma-4-12B-it-QAT-Q4_0.gguf`, weights unchanged, run in a patched llama.cpp. Then `Qwen/Qwen3.6-35B-A3B` at revision `995ad96e`, BF16 weights unchanged, run through a research harness on the Hugging Face implementation. Each experiment card records the exact files, versions and commands. |
| 3 | Adversary | None in this repository. It measures a model, not a protocol. The trust model belongs to the proof system that would prove the converted model. |
| 4 | Mechanism | Replace each nonlinear function by a piecewise polynomial computed in integers, and round the other values to a 2^-16 grid. A naive fixed-point version, with the exact functions read from lookup tables, serves as the baseline: it shows what fixed point alone changes. On Qwen3.6-35B-A3B a version with 65,536-row lookup tables was also run next to the polynomial one. |
| 5 | Success criterion | **Quality:** as used in the experiments so far, a perplexity change inside ±1% and no significant change in task accuracy against the original, on a fixed evaluation set. The threshold and the tasks are still open. **Proof cost:** open; it needs a proof system that runs the converted model, and none does yet. |
| 6 | Out of scope | Training and provable training. Adapting a proof system. Any claim that the converted model is equivalent to the original. Inference speed. |

## Results so far

From the two steps. The record of each experiment is in [`gemma-4-12b/`](gemma-4-12b/README.md) and [`qwen3.6-35b-a3b/`](qwen3.6-35b-a3b/README.md).

### 1. Can the nonlinear parts be replaced?

Yes, on both models.

Qwen3.6-35B-A3B:

| Function | Where | Replacement | State |
|---|---|---|---|
| SiLU, sigmoid, softplus | experts, gates, Gated DeltaNet | Chebyshev cubics on 16 pieces, in integers | done |
| Decay exponential | Gated DeltaNet, 30 layers | Chebyshev cubic on 16 pieces, in integers | done |
| exp | attention softmax (10 layers) and router softmax (40 layers) | Chebyshev cubic on 16 pieces, in integers | done |
| Inverse square root | normalisation | computed exactly, then rounded; no polynomial | done |

Gemma 4 12B:

| Function | Where | Replacement | State |
|---|---|---|---|
| GELU | feed-forward block, 48 layers | Chebyshev cubic on 8 pieces, in integers | done |
| exp | attention softmax, 48 layers | I-BERT's degree-2 polynomial on pieces of width ln 2, in integers | done |
| Square root and division | normalisation | computed exactly in integers; no polynomial needed | done |
| 30·tanh | cap on the output scores | none yet; planned as a piecewise Chebyshev cubic | open |

### 2. How much does model quality change?

No accuracy change was detected on either model.

**Qwen3.6-35B-A3B**, weights unchanged. In the three converted versions every weight and every operation output is rounded to the 2^-16 grid, and the sums inside matrix products are exact.

| Version | Nonlinear functions | Accuracy on 1,000 questions [95% interval] | Distance from the fixed-point version (nats) | Perplexity on 8 web documents |
|---|---|---|---|---|
| Original | exact, float | 62.7% [59.7, 65.6] | | 11.312 |
| Fixed point | exact, then rounded | 62.2% [59.2, 65.2] | 0 | 11.378 |
| Piecewise polynomials | cubics on 16 pieces | 62.7% [59.7, 65.6] | 0.0332 [0.0277, 0.0393] | 11.523 |
| Lookup tables | 65,536-row tables | 62.8% [59.8, 65.7] | 0.0128 [0.0105, 0.0153] | 11.389 |

- **Questions:** every 8th question of a frozen set from MMLU-Pro, SuperGPQA, CodeMMLU and Belebele, 250 each, scored by the probability of each answer letter.
- **Fixed point alone** (fixed point against original): −0.5 points [−1.9, +1.0]. 55 answers flip, against 18 when the original is simply run at another batch size.
- **Polynomials on top of fixed point:** +0.5 points [−1.3, +2.2]. **Tables on top of fixed point:** +0.6 points [−0.8, +2.0]. **Tables against polynomials:** +0.1 points [−1.6, +1.8]. Every interval contains 0.
- **On text the two forms differ.** The tables stay closer to the fixed-point version than the polynomials on each of the 8 documents. The cubics run here are coarse: up to 51 grid steps from the true SiLU, against 17.5 for the table.

Limits: 1,000 of 8,000 questions, one model, one set of cubics. The pooled intervals still allow a loss of 0.8 to 1.9 points, depending on the comparison. Quality was measured by reading given text, not by generating.

**Gemma 4 12B**, weights unchanged. In both converted versions the other values (matrix products, position rotations, residuals, gains) are rounded to the 2^-16 grid.

| Version | Nonlinear functions | Distance from original (nats) | Perplexity change [95% interval] | ARC-Challenge, correct of 1,172 |
|---|---|---|---|---|
| Original | exact, float | 0 | 0 | 95.73% (1,122) |
| Naive fixed point (baseline) | exact values read from tables | 1.62e-5 | +0.02% [−0.01, +0.07] | 95.65% (1,121) |
| Piecewise polynomials | polynomials | 6.82e-5 | −0.05% [−0.09, −0.02] | 95.48% (1,119) |

- **Distance from original** is the mean KL divergence from the original's next-token distribution to the converted model's, over 16,384 scored tokens of 64 web documents (C4) in chat format. For scale, two exact runs of the original that differ only in the attention code path are 3.67e-6 nats apart.
- **Fixed point alone** (baseline against original): perplexity +0.02%, ARC −0.09 percentage points [−0.25, +0.08], which is 1 question.
- **Polynomials on top of fixed point** (polynomials against baseline): the outputs move 5.2e-5 nats further [3.2e-5, 7.2e-5]. ARC changes by −0.17 percentage points [−0.64, +0.30] (p = 0.73), which is 2 questions.
- **Polynomials against the original:** perplexity −0.05%, ARC −0.26 percentage points [−0.70, +0.19] (p = 0.45). No ARC difference is significant.

Limits for Gemma 4 12B:

- One model, 64 documents and one task. Perplexity and ARC do not separate the versions, so harder benchmarks are needed.
- Not everything runs in integers yet. The 30·tanh cap stays in float for perplexity and is removed for ARC, where removing it changed the top token at 0 of 32,768 tested positions. The sums inside matrix products run in float and are then rounded to the grid.
- The original's ARC score comes from an earlier run under a different software build, so comparisons with it are less controlled than polynomials against baseline.

Earlier results on the GELU alone, in float:

- The choice of polynomial matters. A Chebyshev cubic stays about 80 times closer to the original than a Hermite cubic with the same pieces and degree (6.2e-5 against 5.2e-3 nats).
- On all 3,548 ARC questions (Easy and Challenge), no polynomial GELU differs from the original in accuracy: every interval lies inside ±0.6 percentage points.
- **Negative.** Early perplexity gains of up to 18.5% came from scoring a chat model on untemplated text. In chat format the original's perplexity drops from 260 to 17 and the gains disappear.

### 3. Is it easier to prove?

Not measured. No proof system runs the converted model yet. The evidence is a set of counts, and they point the other way.

- **Per function** (read from FlashProve's source): a GELU as a 2^16-row lookup table needs 3 lookup keys per element and the cubic needs 10.
- **Per token on Qwen3.6-35B-A3B** (estimated with the same conventions): the six function families need 8.06 million lookup keys and 2.2 million products as cubics, against 2.82 million lookup keys and no products as tables. The cubics need 2.9 times the lookups.
- **Share of the functions:** they are roughly a tenth of the values the fixed-point model rounds per token (about 0.74 million of 6.5 million). The matrix products and the rounding of their outputs carry the rest.

These count checks in one prover. They are not measured costs, and a prover that prices lookups and products differently could change the order.

Two results on Qwen3.6-35B-A3B concern what a proof would accept, not what it costs:

- **Exact match rejects every reply the float model wrote.** Exact match requires each token of a reply to be the first choice of the model the proof recomputes. On 100 replies of about 4,000 tokens, the fixed-point model accepts 98.46% of tokens and 0 replies in full. The same float model at another batch size accepts 99.31% and also 0 replies.
- **It accepts the replies the fixed-point model writes itself.** On 4 replies of 40 tokens, the tokens and the output scores are identical alone, in a batch of 4, and when recomputed in one pass.

One change to the fixed-point model lowers a count without moving the outputs: adding the 8 expert outputs before rounding removes 16.5% of the roundings per token.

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
| 2026-12-02 | A lookup-table version of Qwen3.6-35B-A3B is run next to the polynomial one. | The count for Qwen estimated about three times fewer lookups for tables. The two forms had to be compared on the same questions. |
| 2026-12-08 | The comparison of polynomials with lookup tables stops. Piecewise polynomials are not pursued further as a way to lower the cost of proving inference. | On Qwen3.6-35B-A3B neither form changes accuracy detectably, the tables stay closer to the fixed-point model on text, and by count the cubics need 2.9 times the lookups. The functions are also about a tenth of what the model rounds. This rests on counts for one prover, not on a measured proving time. Training was not studied. |

## Repository

Maintained by [@linkofrivia](https://github.com/linkofrivia), in the [AI Verification Observatory](https://github.com/ai-verification-observatory). It complements [inference-proofs](https://github.com/ai-verification-observatory/inference-proofs), which measures today's provers on unmodified models. Each result is recorded as a finding in the [knowledge base](https://github.com/ai-verification-observatory/knowledge-base).

Code is licensed under [Apache-2.0](LICENSE). The organisation's default for text, data and results is CC BY 4.0; that licence file is not added here yet.

The most useful contribution right now is a measured proving time for one replaced function, as a cubic and as a lookup table, in any prover. [Open an issue](https://github.com/ai-verification-observatory/poc-provable-friendly-llm-design/issues).
