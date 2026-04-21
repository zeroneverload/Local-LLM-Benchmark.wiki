# Home (EN)

[Deutsch](Startseite-DE) | [English](Home-EN)

Welcome to the **Local LLM Benchmark** documentation.

## Quick Start

1. [Installation (EN)](Installation-EN)
2. [Systems Configuration](Systems-Configuration)
3. [Prompts and Profiles](Prompts-and-Profiles)
4. [Tests, Analysis, and Meta Evaluation](Tests-Analysis-and-Meta-Evaluation)
5. [Privacy and Git Hygiene](Privacy-and-Git-Hygiene)
6. [FAQ (EN)](FAQ-EN)

## What is this?

Local LLM Benchmark is a local benchmarking tool for reproducible comparison of multiple LLM systems:

- runtime metrics (walltime, TTFT, tokens/s)
- response quality per prompt
- cross-system/model comparison
- meta evaluation (local judge or cloud exposure)

## Important Recommendations

- **Do not use default prompts as your personal workspace**: avoid turning `data/Default_promt.json` into your custom prompt library.
- **Default prompts are app benchmark seeds** and will be refined over time.
- **Measurement vs. metadata**: CPU/GPU/RAM/notes are optional metadata and do not affect benchmark measurements.
