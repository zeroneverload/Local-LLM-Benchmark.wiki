# FAQ (EN)

[Deutsch](FAQ-DE) | [English](FAQ-EN)

## Why are no models shown in Check Models?

- verify base URL and API type
- endpoint may be unreachable or use a different format
- API key might be missing/invalid (if required)

## Why can TTFT be empty?

TTFT depends on proper streaming behavior. If stream chunks are not compatible, TTFT may stay empty.

## Do CPU/GPU/RAM fields affect benchmark results?

No. They are optional metadata for context/details only.

## Should I edit `Default_promt.json`?

Recommended: not for personal prompt libraries. Create your own profiles/prompts in the UI instead.

## Which test modes exist?

- single test
- profile run
- batch matrix (multiple systems x multiple profiles)

## What can I filter in Analysis?

System, model, and prompt. Use detail views for deeper inspection.

## What can I export in Runs?

Selected runs, system-scoped runs, or all runs.

## Is the live speed gauge exact?

It is intentionally dynamic and can differ slightly from final stored values. Use saved run metrics for evaluation.

## How to use Meta Evaluation safely?

- prefer token-protected exposure
- configure port forwarding carefully
- close exposure when done
- evaluator quality strongly depends on judge model quality
