# HALLUCIGUARD API

**A planned verification layer for detecting unsupported claims in AI-agent output.**

HALLUCIGUARD is intended to sit between an AI system and the outside world, inspecting generated claims before they reach users, tools, databases, or automated workflows.

> **Status:** Concept repository. No working API implementation has been published here yet.

## The problem

Language models can produce fluent answers containing fabricated facts, stale information, invented citations, or unsupported certainty. That becomes more dangerous when an agent can send messages, modify records, spend money, or trigger downstream tools.

HALLUCIGUARD is being designed around a simple principle:

**A claim should not be treated as verified merely because a model stated it confidently.**

## Intended workflow

1. Receive a model response plus available source context.
2. Extract discrete factual claims.
3. Classify each claim by verification requirement.
4. Compare claims against supplied evidence or trusted retrieval sources.
5. Return claim-level support, contradiction, uncertainty, and provenance.
6. Block or route high-risk unsupported claims for human review.

## Planned response model

```json
{
  "status": "unsupported",
  "risk": "high",
  "claims": [
    {
      "text": "The transfer was reversed on June 4.",
      "verdict": "not_found_in_evidence",
      "confidence": 0.93,
      "citations": []
    }
  ],
  "recommended_action": "require_human_review"
}
```

## Design goals

- Claim-level analysis, not vague answer scoring
- Evidence-linked verdicts
- Clear separation of observed, inferred, and unknown information
- Configurable risk policies by domain and action
- Low-friction integration for agents and applications
- Audit logs suitable for debugging and evaluation
- Human approval gates for high-impact decisions

## Non-goals

HALLUCIGUARD will not guarantee truth, replace primary-source verification, or make unverified output safe by attaching a numerical confidence score. The system should expose uncertainty, not decorate it.

## Proposed API surface

- `POST /v1/check`
- `POST /v1/claims/extract`
- `POST /v1/evidence/verify`
- `POST /v1/policies/evaluate`
- `GET /v1/checks/{id}`

## Roadmap

- [ ] Define claim and evidence schemas
- [ ] Publish a minimal FastAPI or TypeScript service
- [ ] Add deterministic citation validation
- [ ] Add contradiction and temporal-staleness checks
- [ ] Create domain-specific risk policies
- [ ] Build an evaluation dataset with labeled claims
- [ ] Report precision, recall, latency, and failure modes
- [ ] Add SDKs and agent middleware examples

## Repository policy

Until runnable code, tests, and evaluation results are present, this repository should be considered a public product specification rather than a released hallucination-detection service.