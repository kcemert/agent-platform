# Design Review Agent
**Slug**: `design-review-agent`
**File**: `pilot-agents/design_review_agent.py`
**Lifecycle**: blueprint
**Last generated**: 2026-03-26 | **Last verified**: 2026-03-26

## Purpose

The Design Review Agent evaluates product concepts, feature specs, and existing products against a set of design principles rooted in the "insanely great products" philosophy — emphasizing simplicity, focus, user-experience-first thinking, and integration. Product teams often ship features that are technically sound but miss the mark on design coherence: too many options, unclear hierarchy, features that serve the org chart rather than the user, or surface-level polish that masks a disjointed experience.

The agent scores a product or feature across six design principle dimensions, computes a composite "design coherence" score, and produces prioritized recommendations for areas that need improvement. The target audience is product managers, designers, and engineering leads during planning or review phases.

In dry-run mode, the agent evaluates a hardcoded DRY_RUN_PRODUCT representing a realistic B2B SaaS dashboard with common design issues (feature bloat, inconsistent interaction patterns, weak information hierarchy, missing progressive disclosure).

## Inputs

- **DRY_RUN_PRODUCT**: 1 hardcoded product evaluation record with:
  - `product_id`, `product_name`, `product_type` ("B2B SaaS Dashboard")
  - `description`: product overview text
  - `features`: list of 8 feature descriptions with current design notes
  - `known_issues`: list of pre-coded design issues for dry-run scoring
- **PRINCIPLES**: 6 design principle dimensions, each with:
  - `principle_id` (slug), `principle_label` (display name)
  - `description` (what it means), `anti_patterns` (common violations)
  - `evaluation_criteria` (what to look for when scoring 1–5)
- **WEIGHTS** (hardcoded): `simplicity=0.25`, `user_experience_first=0.20`, `focus_and_restraint=0.20`, `innovation_and_vision=0.10`, `detail_perfection=0.10`, `integration_and_coherence=0.15`
- **Flags**:
  - `--dry-run`: Always enabled (`dry_run=args.dry_run or True` in entry point). Uses DRY_RUN_PRODUCT; skips live product analysis.
  - `--spec <path>`: Path to a product spec, PRD, or feature document (live mode only).
  - `--client-profile <path>`: Optional path to client profile JSON. Loads `name` for output metadata only.

## Outputs

```json
{
  "agent": "design-review-agent",
  "run_at": "2026-03-26T09:00:00",
  "dry_run": true,
  "product_name": "Acme Analytics Dashboard",
  "product_type": "B2B SaaS Dashboard",
  "principles_assessed": 6,
  "composite_score": 3.05,
  "design_coherence": "Needs Improvement",
  "items": [
    {
      "principle_id": "simplicity",
      "principle_label": "Simplicity",
      "score": 2,
      "urgency": "high",
      "narrative": "The dashboard presents 12 top-level navigation items and 3 levels of nested settings. Users report difficulty finding core features. Several configuration screens expose internal system concepts (batch IDs, pipeline stages) rather than user-meaningful language.",
      "anti_patterns_detected": [
        "Feature accumulation without pruning",
        "Internal system concepts exposed in UI"
      ],
      "recommended_action": "Reduce top-level navigation to 5-7 items using progressive disclosure. Audit all labels for internal jargon and replace with user-task language."
    }
  ],
  "recommendations": [
    {
      "rec_type": "design_improvement",
      "item_id": "simplicity",
      "item_label": "Simplicity",
      "urgency": "high",
      "recommended_action": "Reduce top-level navigation to 5-7 items using progressive disclosure. Audit all labels for internal jargon and replace with user-task language.",
      "detail": {
        "score": 2,
        "anti_patterns_detected": 2,
        "weight": 0.25
      }
    }
  ]
}
```

`items` contains all 6 principle assessments sorted by urgency descending. `recommendations` contains only principles with score < 4 (i.e., not yet "strong" or "exemplary"). Output is also written to `pilot-agents/outputs/design_review_agent_run_YYYYMMDD_HHMMSS.json`.

## Behavior

1. Load product data: DRY_RUN_PRODUCT in dry-run mode; in live mode, parse the document at `--spec` for product description, feature list, and design notes.
2. Load client context from `--client-profile` if provided. Default: `client="generic"`.
3. For each of the 6 PRINCIPLES, evaluate the product:

   **Simplicity** (weight: 0.25): Does the product do fewer things better? Is every feature essential? Are complex workflows decomposed into simple steps? Anti-patterns: feature bloat, settings overload, unnecessary configuration.

   **User-Experience-First** (weight: 0.20): Are decisions made from the user's perspective? Does the product solve a real problem elegantly? Is the learning curve appropriate? Anti-patterns: engineer-driven UI, exposing implementation details, requiring training for basic tasks.

   **Focus & Restraint** (weight: 0.20): Does the product say "no" to good ideas that dilute the core experience? Is there a clear primary use case? Anti-patterns: trying to serve every user segment, "just one more feature" creep, parity-driven roadmap.

   **Innovation & Vision** (weight: 0.10): Does the product introduce genuinely new ways to solve the problem, or is it a reskin of existing tools? Anti-patterns: copying competitors without understanding why, incremental improvement disguised as innovation.

   **Detail Perfection** (weight: 0.10): Are micro-interactions, transitions, error states, and edge cases polished? Does the product feel crafted? Anti-patterns: inconsistent spacing, jarring transitions, generic error messages, broken empty states.

   **Integration & Coherence** (weight: 0.15): Do all parts of the product feel like they belong together? Is there a consistent design language, interaction model, and information architecture? Anti-patterns: inconsistent patterns across screens, bolted-on features that feel separate, multiple navigation paradigms.

4. Score each principle on 1–5 scale:
   - 5 = Exemplary (industry-leading execution)
   - 4 = Strong (meets high bar with minor gaps)
   - 3 = Adequate (functional but unremarkable)
   - 2 = Needs Improvement (notable gaps affecting user experience)
   - 1 = Poor (fundamental issues undermining the product)
5. Compute composite design coherence score:
   `composite = simplicity * 0.25 + user_experience_first * 0.20 + focus_and_restraint * 0.20 + innovation_and_vision * 0.10 + detail_perfection * 0.10 + integration_and_coherence * 0.15`
   Rounded to 2 decimal places.
6. Map composite to design coherence rating:
   - >= 4.5 → "Exemplary"
   - >= 3.5 → "Strong"
   - >= 2.5 → "Needs Improvement"
   - < 2.5 → "Fundamental Rethink Required"
7. Map individual principle scores to urgency:
   - Score 1–2 → `"high"` (core principle violation)
   - Score 3 → `"medium"` (adequate but should improve)
   - Score 4–5 → `"low"` (minor refinements only)
8. Build `recommended_action` for each principle with specific, actionable guidance.
9. Build `recommendations` list filtered to principles with score < 4.
10. Write JSON output and print to stdout.

## HITL Decision Points

All outputs are advisory for product and design teams — no automated changes are made.

- **High urgency (score 1–2)**: A core design principle is being violated. Schedule a design review session to address before the next release. These issues are likely visible to users and affecting satisfaction or adoption.
- **Medium urgency (score 3)**: The product is functional but unremarkable in this dimension. Plan improvements for upcoming sprints. These represent opportunities to differentiate.
- **Low urgency (score 4–5)**: The product performs well on this principle. Maintain current approach; consider minor refinements only.
- **"Fundamental Rethink Required" (composite < 2.5)**: Multiple core principles are weak. Consider a design sprint or external design review before continuing feature development.
- The `anti_patterns_detected` list names specific issues observed; use these as starting points for design discussion rather than as definitive verdicts.

## Limitations

- **Always dry-run**: Entry point hardcodes `dry_run=args.dry_run or True`. No live product analysis exists yet — the agent evaluates only the DRY_RUN_PRODUCT dataset.
- **Subjective assessment**: The 1–5 scores per principle are based on heuristic evaluation of the product description and feature list. Different evaluators may score differently.
- **No user research data**: The agent does not incorporate user feedback, analytics, NPS scores, or usability testing results. Scores reflect design-principle alignment, not measured user outcomes.
- **Scores are expert estimates**: In dry-run mode, scores are hardcoded by the agent author. In live mode, scores would be generated by LLM analysis of the spec document — still subjective.
- **No visual analysis**: The agent evaluates text descriptions of the product, not actual screenshots or prototypes. Visual design quality (typography, color, layout) is not assessed directly.
- **No competitive benchmarking**: The "Innovation & Vision" principle is scored in isolation without comparing to competitors' products.
- **Weights are fixed**: The composite score uses hardcoded weights. The agent does not model how the rating changes under different weight configurations.
- **B2B bias**: The DRY_RUN_PRODUCT and anti-pattern descriptions are oriented toward B2B SaaS products. Consumer app evaluation may require different anti-patterns and criteria.

## Example Run

```bash
python3 "pilot-agents/design_review_agent.py" --dry-run
```

Condensed output:

```
[2026-03-26T09:00:00] === design-review-agent starting (dry_run=True) ===
[2026-03-26T09:00:00] Using DRY_RUN_PRODUCT (simulated data)
[2026-03-26T09:00:00] Evaluating Acme Analytics Dashboard against 6 design principles...
[2026-03-26T09:00:00]   simplicity: score=2 → Needs Improvement (high)
[2026-03-26T09:00:00]   user-experience-first: score=3 → Adequate (medium)
[2026-03-26T09:00:00]   focus-and-restraint: score=2 → Needs Improvement (high)
[2026-03-26T09:00:00]   innovation-and-vision: score=4 → Strong (low)
[2026-03-26T09:00:00]   detail-perfection: score=3 → Adequate (medium)
[2026-03-26T09:00:00]   integration-and-coherence: score=3 → Adequate (medium)
[2026-03-26T09:00:00] Composite design coherence: 2.70 → Needs Improvement
[2026-03-26T09:00:00] === Run complete ===
[2026-03-26T09:00:00]   Principles assessed:    6
[2026-03-26T09:00:00]   Composite score:         2.70
[2026-03-26T09:00:00]   Design coherence:        Needs Improvement
[2026-03-26T09:00:00]   High-urgency principles: 2
[2026-03-26T09:00:00]   Output: outputs/design_review_agent_run_20260326_090000.json
```
