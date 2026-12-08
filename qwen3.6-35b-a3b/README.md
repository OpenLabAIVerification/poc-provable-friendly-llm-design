# Qwen3.6-35B-A3B: polynomials against lookup tables

The condensed record of the project's second step: 7 experiments and 4 short checks on Qwen3.6-35B-A3B with the weights unchanged, run from 25 November to 7 December 2026.

Each row below is one experiment or check: its question and its result. The full write-ups, scripts and result files are not published here. They can be added on request: [open an issue](https://github.com/ai-verification-observatory/poc-provable-friendly-llm-design/issues).

## What this step showed

- **The whole model runs in fixed point with no accuracy change detected.** With every weight and every operation output on a 2^-16 grid, accuracy on 1,000 benchmark questions is 62.2%, against 62.7% for the original.
- **Polynomials and lookup tables both keep that accuracy.** With the six nonlinear function families replaced by piecewise cubics: 62.7%. With 65,536-row lookup tables: 62.8%.
- **On text, the tables stay closer to the fixed-point model than the cubics tested.** 0.0128 nats per position against 0.0332, and closer on each of 8 documents.
- **By count, the cubics do not lower the proof work.** Under the conventions read from FlashProve's source, the cubics need about 2.9 times the lookups of the tables, plus 2.2 million products per token. This is an estimated count, not a proving time.
- **The nonlinear functions are a small part of the model.** They are roughly a tenth of the values the fixed-point model rounds per token, so changing their form can only move a small part of the work.
- **Under exact match, the model that is proved has to be the model that writes.** Exact match rejected all 100 replies written by the float model. The 4 short replies written by the fixed-point model were all accepted.
- **No proof was generated.** Nothing here is a measured proof cost.

On this evidence the project stops comparing polynomials with tables. See the decision of 2026-12-08 in the [main README](../README.md#decisions).

## Setting

- **Model:** `Qwen/Qwen3.6-35B-A3B`, revision `995ad96eacd98c81ed38be0c5b274b04031597b0`, BF16 weights, unchanged. 40 layers (30 Gated DeltaNet, 10 full attention), width 2,048, 8 experts chosen per token and layer.
- **Software:** the Hugging Face implementation (transformers 5.5.4, torch 2.14.1, CUDA 13.0) with a research harness that reimplements the forward pass on the grid. Not an integer kernel and not a prover.
- **Questions:** 1,000 multiple-choice questions, every 8th of a frozen set of 8,000 from MMLU-Pro, SuperGPQA, CodeMMLU and Belebele (250 each). Chat template, thinking off. A question is correct when the right letter has the highest probability among the answer letters.
- **Text:** 8 web documents of 2,048 tokens (16,376 scored positions). Experiments 027 and 028 use a larger frozen set of 500 items.

## Terms

- **Original:** the unmodified BF16 model, in floating point.
- **Fixed-point model:** every weight and every operation output is rounded once to a multiple of 2^-16. Sums inside an operation are exact integer arithmetic. Each nonlinear function is computed exactly, then rounded.
- **Cubic model:** the fixed-point model with six function families computed as integer Chebyshev cubics on 16 pieces: SiLU, sigmoid, softplus, the decay exponential of Gated DeltaNet, and the exponential in the attention softmax and in the router softmax. The inverse square root of the normalisation stays exact.
- **Table model:** the same six families read from 65,536-row lookup tables instead.
- **Distance:** the mean KL divergence between two models' next-token distributions, in nats per position, over the reference's 256 most likely tokens.
- **Batch-change scale:** the original model run again at another batch size. The weights and inputs are the same; only the order of floating-point additions changes. It shows how far a harmless change moves the outputs.
- **Flip:** a question answered correctly by one model and wrongly by the other.
- **W:** half the width of the 95% interval of a paired accuracy difference, in percentage points. It is about the smallest change the run could detect.
- **Rounding:** a value that the fixed-point model has to round to the grid. A FlashProve-style prover commits to each one and range-checks it.
- **Exact match:** the acceptance rule under which every token of a reply must be the first choice of the model that the proof recomputes.

## The original model and its noise

| # | Question | Result |
|---|---|---|
| 027 | Does a repeat give the same numbers, and how far does a harmless change move them? | A repeat in a new process, with the items in reverse order, is bitwise identical. A batch-size change moves the outputs by 0.0061 nats per position on 384 documents, changes 3.2% of expert choices, and flips 27 to 67 answers per 2,000-question benchmark with no significant accuracy change. |
| 031 | Why is the original's perplexity 64 on chat documents, against 2.4 to 9.7 on other text? | The frozen chat documents lacked the empty thinking block the model expects at the start of an answer. With it, perplexity on the answers is 2.68. The chat rows of 027 to 029 are read as malformed input, not as quality. |

## Fixed point

| # | Question | Result |
|---|---|---|
| 028 | How far does the model move when every value sits on a 2^-16 grid? | 0.034 nats per position [0.030, 0.040] on 384 documents, measured against the same code without rounding. That is 5.6 times the batch-change scale. Perplexity rises by 0.4% to 1.1% by kind of text, chat excluded. 9.8% of expert choices change, against 3.2% for a batch change. The difference does not grow along a 16,000-token text. The largest value needs 30 bits. Matrix products ran in float32 here. |
| 029 | Is that distance caused by the grid, or by float32 error in the matrix products? | By the grid. With exact matrix products the distance is the same on 8 web documents: 0.0156 against 0.0157 nats. The two versions are still different models: on those documents they sit 0.0115 nats from each other. Later experiments use the exact version. |
| 030 | Does the fixed-point model answer benchmark questions as well as the original? | 62.2% against 62.7%: −0.5 points [−1.9, +1.0], W 1.45. No accuracy change detected. 55 answers flip (30 right to wrong, 25 wrong to right), against 18 for a batch change. The model is perturbed, not measurably degraded. |

## Polynomials and tables

Experiment 032 ran the cubic model and 033 the table model, on the same 1,000 questions and the same 8 web documents.

Accuracy, with 95% intervals:

| Set | n | Original | Fixed point | Cubics | Tables |
|---|---|---|---|---|---|
| Pooled | 1,000 | 62.7% [59.7, 65.6] | 62.2% [59.2, 65.2] | 62.7% [59.7, 65.6] | 62.8% [59.8, 65.7] |
| MMLU-Pro | 250 | 55.6% | 56.4% | 54.0% | 55.6% |
| SuperGPQA | 250 | 38.0% | 38.4% | 39.2% | 39.6% |
| CodeMMLU | 250 | 67.6% | 65.6% | 67.6% | 67.2% |
| Belebele | 250 | 89.6% | 88.4% | 90.0% | 88.8% |

Paired differences, pooled, in percentage points:

| Comparison | Difference [95% interval] | W | Flips (right to wrong / wrong to right) |
|---|---|---|---|
| Cubics − fixed point | +0.5 [−1.3, +2.2] | 1.75 | 77 (36 / 41) |
| Tables − fixed point | +0.6 [−0.8, +2.0] | 1.40 | 50 (22 / 28) |
| Tables − cubics | +0.1 [−1.6, +1.8] | 1.70 | 73 (36 / 37) |
| Cubics − original | 0.0 [−1.6, +1.6] | 1.60 | |
| Tables − original | +0.1 [−1.5, +1.7] | 1.60 | 65 (32 / 33) |

Every interval contains 0, pooled and per benchmark. Accuracy does not separate the two forms.

On the 8 web documents:

| Measure | Cubics | Tables |
|---|---|---|
| Distance to the fixed-point model (nats) | 0.0332 [0.0277, 0.0393] | 0.0128 [0.0105, 0.0153] |
| Same first choice as the fixed-point model | 90.4% | 94.3% |
| Same first choice as the original | 91.0% | 93.5% |
| Perplexity (original 11.312, fixed point 11.378) | 11.523 (+1.27%) | 11.389 (+0.10%) |

The tables are closer on each of the 8 documents: the paired difference is −0.0205 nats [−0.0240, −0.0171].

Largest error of each form against the true function, in grid steps of 2^-16:

| Function | Cubic, 16 pieces (run) | 65,536-row table (run) | Tighter cubic (not run on the model) |
|---|---|---|---|
| SiLU | 51.0 | 17.5 | 0.54 |
| sigmoid | 39.6 | 4.4 | 0.51 |
| softplus | 20.9 | 16.0 | 0.51 |
| decay exponential | 14.5 | 8.0 | 0.51 |

## Proof side

Counts and arithmetic only. No prover was run.

| Check | Question | Result |
|---|---|---|
| Lookup count | For the six function families, how many lookups and products per token would a FlashProve-style proof need? | Estimated with the per-value conventions read from FlashProve's source, at a 1,024-token window. Cubics: 8,064,280 lookup keys and 2,221,800 products. Tables: 2,817,680 lookup keys and no products. The cubics need 2.9 times the lookups. The tighter cubics would need about 2.7 times. |
| Share of the functions | How much of the model do the six families represent? | About 0.74 million function values per token, against about 6.5 million roundings per token for the whole model. Roughly a tenth. The two counts come from different window lengths, so this is a scale, not a precise share. |
| Expert sum | Can the 8 expert outputs be added before rounding, instead of rounding each? | Yes. It removes 1,064,960 of 6,465,165 roundings per token (16.5%). The first choice matches the original at 93.42% of positions, against 93.50% before, with no direction across the 8 documents. A count, not a proving time. |

## Exact match

| Check | Question | Result |
|---|---|---|
| Acceptance | Would exact match accept the replies that the float model wrote? | No. On 100 replies of about 4,000 tokens, the fixed-point model of 028 has the written token as its first choice at 98.46% of positions and accepts 0 of 100 replies in full. The same float model at another batch size reaches 99.31% and also accepts 0 of 100. The rejected tokens are near-ties: the median gap is 0.20 nats. |
| Generation | If the table model writes the replies itself, does a recomputation give the same tokens? | Yes, on 4 replies of 40 tokens. Written alone or in a batch of 4, the 160 tokens are the same and the output scores are identical bit for bit. A one-pass recomputation of each reply picks the written token at 160 of 160 positions. The 8 web documents read at batch size 2 give files identical byte for byte to batch size 1. |

So under exact match a server would have to serve the fixed-point model itself. The public benchmark [inferenceproofs.ai](https://www.inferenceproofs.ai/) reports for FlashProve an overhead of 1,317 times the serving cost, of which 1,199 for generating the replies with its exact integer model (read on 2 December 2026, not rerun here). Nothing in this repository measures or lowers that cost.

## Limits

- One model, one machine and one software stack. Numbers here are reported by the project and have not been reproduced by anyone else.
- "No change detected" is not "no change". 1,000 of 8,000 questions were run. The pooled intervals still allow a loss of 0.8 points for the tables and 1.3 for the cubics against the fixed-point model, and up to 6 points on one benchmark.
- Accuracy hides changes in confidence. The margin is the log-probability of the right letter minus the best wrong one. The cubics lower it by 0.375 nats [0.287, 0.463] against the fixed-point model; the tables do not (−0.035 [−0.096, +0.030]).
- One set of cubics was run. The tighter set is more accurate than any 65,536-row table, but it was not run on the model.
- The proof side is counted, not measured, and follows one prover's conventions. A prover that prices lookups and products differently could change the order. Committed bytes, the functions' tails and table width were not counted.
- The models were measured by reading given text. Generation was tested on 4 short replies only, by recomputing the whole text at every token. A cached generation path was not built.
- A proof of the fixed-point model's execution would show that this model was run, not that it gives the same outputs as the original.
