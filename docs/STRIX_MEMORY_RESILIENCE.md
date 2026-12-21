# Strix memory resilience: skry-kg

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

Evidence: [README.md](https://github.com/hrabanazviking/skry-kg/blob/38223bbad46b496c0f10326d204642e21f07525e/README.md) at `38223bbad46b496c0f10326d204642e21f07525e`.

Enforce request-token, returned-text-byte and candidate-entity limits independently from top-K document count; cap concurrent vector/NER projections. Deterministic ordering and explicit truncation preserve meaning in limited mode. Replay rare entity queries at different caps; measure p95, memory peak and evidence recall against full mode.
