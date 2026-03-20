# human-in-the-loop-causal-discovery

This project implements a Human-in-the-Loop (HITL) causal discovery pipeline that combines algorithmic graph construction with structured LLM interventions.

## What Is Implemented

The system builds and refines a directed acyclic graph (DAG) in staged steps:

1. Baseline graph construction
- Expands candidate relationships with a BFS-style discovery process.
- Supports a causal baseline path for comparison.

2. LLM-guided edge pruning
- Verifies whether candidate edges are direct vs indirect.
- Removes weak or mediator-driven links.

3. LLM-guided direction correction
- Checks whether each edge orientation should be kept, flipped, or removed.

4. Missing-edge suggestion
- Asks the LLM for important causal links not yet present.
- Adds suggestions only if DAG constraints are preserved.

5. Human-in-the-loop control
- Supports configurable HITL levels, including uncertainty-triggered review.

## Core Components

- src/run_experiment.py: Main orchestration entry point.
- src/intervention.py: HITL interventions (pruning, direction checks, missing edges).
- src/llm_interface.py: Gemini API wrapper with JSON validation and retries.
- src/llm_queue.py and src/rate_limiter.py: Request batching and rate limiting.
- src/graph.py: DAG operations, cycle checks, and graph utilities.
- src/cache.py: Local response cache to avoid repeated LLM calls.
- src/datasets.py: Dataset loading/generation helpers.
- src/metrics.py: Graph evaluation utilities.
- src/baseline_bfs.py and src/causal_baseline.py: Baseline discovery implementations.

## Setup

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Configure your Gemini API key in a .env file at the project root:

```bash
GEMINI_API_KEY=<your_api_key_here>
```

## Run

```bash
python -m src.run_experiment
```

## Notes

- The pipeline enforces DAG validity throughout graph updates.
- Prompt/response caching is enabled to speed up repeated runs.
- Batch LLM operations are used to reduce API overhead.
