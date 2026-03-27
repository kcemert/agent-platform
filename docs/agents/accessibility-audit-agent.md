# Accessibility Audit Agent
**Slug**: `accessibility-audit-agent`
**File**: `pilot-agents/accessibility_audit_agent.py`
**Lifecycle**: blueprint
**Last generated**: 2026-03-26 | **Last verified**: 2026-03-26

## Purpose

The Accessibility Audit Agent automates web accessibility auditing against WCAG 2.1 guidelines. Development teams routinely ship inaccessible UIs because manual accessibility checks are tedious, inconsistent, and typically deferred until late in the release cycle — when fixes are most expensive. The agent systematically evaluates a web project against a comprehensive checklist covering contrast, keyboard navigation, semantic HTML, ARIA usage, media alternatives, motion, and responsive design.

The agent runs through 20+ checklist items derived from the `accessibility-check` solved problem, scores each as pass/fail/warning, and produces prioritized recommendations with WCAG criterion references and specific remediation guidance. In dry-run mode, the agent evaluates a set of hardcoded DRY_RUN_PAGES representing common accessibility failure patterns (missing alt text, low contrast, keyboard traps, missing landmarks, etc.).

## Inputs

- **DRY_RUN_PAGES** (dry-run mode): 6 hardcoded page audit records representing realistic web application pages with known accessibility issues:
  - Homepage (contrast issues, missing skip link)
  - Dashboard (keyboard trap in modal, missing landmarks)
  - Settings form (missing labels, no error association)
  - Media gallery (missing alt text, no captions)
  - Data table (missing headers, no scope attributes)
  - Checkout flow (time limit without warning, no focus management)
- **CHECKLIST_ITEMS**: 22 hardcoded checklist items, each with:
  - `check_id` (slug), `check_label` (display name)
  - `wcag_criterion` (e.g., "1.4.3 Contrast (Minimum)")
  - `wcag_level` ("A", "AA", or "AAA")
  - `category` (contrast, keyboard, semantics, aria, media, motion, forms, responsive)
- **Flags**:
  - `--dry-run`: Always enabled (`dry_run=args.dry_run or True` in entry point). Uses DRY_RUN_PAGES; skips live page analysis.
  - `--url <url>`: URL of the web application to audit (live mode only).
  - `--path <path>`: Local project path for static analysis of HTML/JSX templates (live mode only).
  - `--level {A|AA|AAA}`: Target WCAG conformance level. Default: `AA`. Controls which checklist items are included.

## Outputs

```json
{
  "agent": "accessibility-audit-agent",
  "run_at": "2026-03-26T09:00:00",
  "dry_run": true,
  "target": "dry-run-sample-app",
  "wcag_level": "AA",
  "pages_audited": 6,
  "checks_performed": 132,
  "items": [
    {
      "page": "homepage",
      "check_id": "contrast-minimum",
      "check_label": "Sufficient contrast between foreground and background",
      "wcag_criterion": "1.4.3 Contrast (Minimum)",
      "wcag_level": "AA",
      "category": "contrast",
      "result": "fail",
      "urgency": "high",
      "detail": "Header text (#777) on white background has ratio 4.48:1; body text passes at 7.2:1",
      "recommended_action": "Darken header text to at least #767676 (4.5:1) for WCAG AA compliance"
    }
  ],
  "summary": {
    "pass": 98,
    "fail": 22,
    "warning": 12,
    "by_category": {
      "contrast": { "pass": 8, "fail": 4, "warning": 0 },
      "keyboard": { "pass": 14, "fail": 6, "warning": 2 },
      "semantics": { "pass": 18, "fail": 4, "warning": 3 },
      "aria": { "pass": 16, "fail": 2, "warning": 4 },
      "media": { "pass": 10, "fail": 4, "warning": 0 },
      "motion": { "pass": 12, "fail": 0, "warning": 2 },
      "forms": { "pass": 10, "fail": 2, "warning": 1 },
      "responsive": { "pass": 10, "fail": 0, "warning": 0 }
    }
  },
  "recommendations": [
    {
      "rec_type": "accessibility_fix",
      "item_id": "homepage:contrast-minimum",
      "item_label": "Homepage — Sufficient contrast between foreground and background",
      "urgency": "high",
      "recommended_action": "Darken header text to at least #767676 (4.5:1) for WCAG AA compliance",
      "detail": {
        "wcag_criterion": "1.4.3 Contrast (Minimum)",
        "wcag_level": "AA",
        "result": "fail"
      }
    }
  ]
}
```

`items` contains all check results across all pages. `recommendations` contains only items with `result` = "fail" or "warning", sorted by urgency descending. Output is also written to `pilot-agents/outputs/accessibility_audit_agent_run_YYYYMMDD_HHMMSS.json`.

## Behavior

1. Load target pages: DRY_RUN_PAGES in dry-run mode; in live mode, crawl `--url` or scan `--path` for HTML/JSX templates.
2. Filter CHECKLIST_ITEMS to the target `--level` (A includes only Level A checks; AA includes A + AA; AAA includes all).
3. For each page × checklist item, evaluate the check:
   - **contrast**: Compute foreground/background contrast ratios; fail if below 4.5:1 for normal text or 3:1 for large text (AA).
   - **keyboard**: Verify all interactive elements are focusable, tab order is logical, no keyboard traps exist, focus is visible.
   - **semantics**: Check for proper heading hierarchy, landmark regions, semantic HTML elements, meaningful link text.
   - **aria**: Validate ARIA roles, states, and properties; check for redundant or conflicting ARIA; verify live regions.
   - **media**: Check images for alt text, videos for captions/transcripts, audio for transcripts.
   - **motion**: Verify `prefers-reduced-motion` support, no auto-playing animations > 5 seconds, pause/stop controls.
   - **forms**: Check for associated labels, error identification, input purpose (`autocomplete`), grouped controls.
   - **responsive**: Verify content reflows at 320px, no horizontal scrolling, touch targets >= 44px.
4. Score each check result:
   - `"fail"` if the criterion is not met
   - `"warning"` if partially met or requires manual verification
   - `"pass"` if fully met
5. Map result + WCAG level to urgency:
   - Level A failure → `"critical"`
   - Level AA failure → `"high"`
   - Level AAA failure or any warning → `"medium"`
   - Enhancement suggestion → `"low"`
6. Build `recommended_action` string with specific remediation guidance and WCAG criterion reference.
7. Aggregate results into `summary` with counts by category.
8. Sort `recommendations` by urgency (critical → high → medium → low), then by category.
9. Write JSON output and print summary to stdout.

## HITL Decision Points

All outputs are recommendations for developers — no automated code changes are made.

- **Critical (Level A failures)**: These represent fundamental barriers to access. Fix immediately — users with disabilities cannot use the affected functionality at all. Examples: missing alt text on informative images, keyboard traps, no page language declared.
- **High (Level AA failures)**: Required for most compliance targets (ADA, Section 508, EN 301 549). Schedule fixes within the current sprint. Examples: insufficient contrast, missing form labels, no skip navigation.
- **Medium (warnings / Level AAA)**: Best practice improvements that enhance usability. Schedule for upcoming sprints. Examples: target size below 44px, complex data tables without full markup.
- **Low (enhancements)**: Opportunities to exceed compliance and improve UX for all users. Add to backlog. Examples: adding `prefers-reduced-motion` support, enhancing focus indicator styles.
- Some checks produce `"warning"` because they require manual verification (e.g., "alt text is present but may not be meaningful"). A human reviewer must confirm these.

## Limitations

- **Always dry-run**: Entry point hardcodes `dry_run=args.dry_run or True`. No live page analysis exists yet — the agent evaluates only the DRY_RUN_PAGES dataset.
- **Static analysis only**: The agent cannot interact with dynamic UI (modals, dropdowns, SPAs) in its current form. Many keyboard and focus management checks require runtime evaluation.
- **No screen reader emulation**: The agent cannot verify screen reader announcement order, live region behavior, or virtual cursor navigation.
- **No automated contrast extraction**: In dry-run mode, contrast ratios are pre-coded. Live mode would require headless browser rendering to extract computed colors.
- **Manual verification required**: Several checklist items (meaningful alt text, logical reading order, appropriate link text) cannot be fully automated and are flagged as warnings.
- **No PDF or document accessibility**: The agent checks web pages only, not PDFs, Office documents, or other non-HTML content.
- **WCAG version**: Checklist is based on WCAG 2.1. WCAG 2.2 and 3.0 criteria are not yet included.

## Example Run

```bash
python3 "pilot-agents/accessibility_audit_agent.py" --dry-run --level AA
```

Condensed output:

```
[2026-03-26T09:00:00] === accessibility-audit-agent starting (dry_run=True, level=AA) ===
[2026-03-26T09:00:00] Using DRY_RUN_PAGES (simulated data)
[2026-03-26T09:00:00] Auditing 6 pages against 22 checklist items (Level A + AA)...
[2026-03-26T09:00:00]   homepage: 18 pass, 3 fail, 1 warning
[2026-03-26T09:00:00]   dashboard: 15 pass, 5 fail, 2 warning
[2026-03-26T09:00:00]   settings-form: 16 pass, 4 fail, 2 warning
[2026-03-26T09:00:00]   media-gallery: 14 pass, 6 fail, 2 warning
[2026-03-26T09:00:00]   data-table: 17 pass, 2 fail, 3 warning
[2026-03-26T09:00:00]   checkout-flow: 18 pass, 2 fail, 2 warning
[2026-03-26T09:00:00] === Run complete ===
[2026-03-26T09:00:00]   Pages audited:     6
[2026-03-26T09:00:00]   Checks performed:  132
[2026-03-26T09:00:00]   Pass:              98
[2026-03-26T09:00:00]   Fail:              22
[2026-03-26T09:00:00]   Warning:           12
[2026-03-26T09:00:00]   Critical issues:   8
[2026-03-26T09:00:00]   Output: outputs/accessibility_audit_agent_run_20260326_090000.json
```
