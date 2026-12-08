# AGENTS.md

Instructions for coding agents and humans working in this repository. `CLAUDE.md` imports this file, so every agent reads the same rules.

## Project

A proof of concept for provable-friendly LLM design. Three questions: can the nonlinear parts of an LLM be replaced by piecewise polynomials, how much does that change model quality, and is the result easier to prove? On Gemma 4 12B, lookup tables appear only in the naive fixed-point baseline. On Qwen3.6-35B-A3B a lookup-table version was run next to the polynomial one, and the comparison is closed (README, Decisions). `README.md` holds the claim, setting, mechanism and success criterion. Where one is still open, ask the maintainer before building on an assumption.

## Rules

1. **Quality and proof cost are separate.** Never claim a proof-cost saving from perplexity, parameter count, polynomial degree, inference speed or a count of checks alone. A proof-cost result comes from a proof system that ran.
2. **A converted model is a different model.** A proof of the converted model's execution does not show that it gives the same outputs as the original. Quality numbers are empirical.
3. **Say which arithmetic a result is about.** Fixed-point encoding, finite-field constraints, simulated quantisation in float, and provable training are four different things. A step that still runs in float is named in the result.
4. **Name the exact model.** File name, hash, quantisation and runtime commit. Never swap in a similarly named model. Qwen3.6-35B-A3B is the model of the second step.
5. **Write the card before the run.** Each experiment states its question, what varies, what stays fixed, what is measured, and how each possible outcome will be read. Findings are reported against that reading. A result the card did not anticipate is labelled as such.
6. **Every comparison has its controls.** A repeat of the original model gives the noise. A run of the modified build with every change switched off must match the reference exactly before any modified run counts.
7. **Never fabricate or round away results.** A failed or stopped run is kept with its command, exit code and last lines. Report intervals and sample sizes, never a single best run.
8. **Every result is reproducible.** Record device model, operating system, compiler, runtime commit, model hash and the exact command.
9. **No secrets, hosts or personal data.** No keys, tokens, SSH aliases, IP addresses, hostnames, usernames, home-directory paths, account names or serial numbers in code, logs, results or commit messages. No personal data beyond GitHub handles. Strip them before committing.
10. **Large artifacts stay out of git.** Model files, builds, per-token score files and raw logs are referenced by SHA-256 with the command that regenerates them.
11. **Label the source of a claim.** Read in a primary source, claimed by its authors, measured here, or estimated. An estimate is never reported as a measurement.
12. **Precise language.** Say measured, estimated or counted, and state the conditions. No "proves" or "equivalent" without saying what and under which assumption.

## Commands

None yet. Each experiment card carries its own build and run commands.

## Layout

| Path | What |
|---|---|
| `README.md` | the idea, open questions, results, reporting rules, related work, decisions |
| `AGENTS.md` | this file |
| `CLAUDE.md` | imports this file |
| `gemma-4-12b/` | condensed record of the initial step on Gemma 4 12B; closed, do not extend |
| `qwen3.6-35b-a3b/` | condensed record of the second step on Qwen3.6-35B-A3B; closed, do not extend |

Add a row for each top-level folder you create.

## Knowledge base

Shared findings live in https://github.com/ai-verification-observatory/knowledge-base.

- Before starting a task, read `index.md`, the track this project is listed under, and the findings that name that track. Do not repeat an approach a finding already ruled out without saying what is different.
- When a run produces a result, positive or negative, draft a finding from `templates/finding.md` and open a pull request to the knowledge base, following its `AGENTS.md`. Link the commit and command that produced it. A human on the project reviews and merges it.

## Writing style

Plain, dense, active voice, short sentences. Numbers carry units and conditions. Define a term the first time it appears.
