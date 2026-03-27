# App Store Review Agent
**Slug**: `app-store-review-agent`
**File**: `pilot-agents/app_store_review_agent.py`
**Lifecycle**: blueprint
**Last generated**: 2026-03-26 | **Last verified**: 2026-03-26

## Purpose

The App Store Review Agent automates pre-submission review of mobile applications against Apple App Store and Google Play Store guidelines. Mobile teams routinely face costly rejections — each rejection cycle adds 1–3 days of delay, and the root causes are almost always checklistable issues (missing privacy policy, incomplete metadata, wrong screenshot dimensions, undeclared permissions) that could have been caught before submission.

The agent runs through a comprehensive checklist covering metadata, privacy, content, performance, design, legal, and in-app purchase requirements. It evaluates each item as pass/fail/warning and produces prioritized recommendations indicating which issues will cause rejection versus which are best-practice improvements. The checklist integrates with the `asc` CLI for automated validation workflows where available.

In dry-run mode, the agent evaluates a hardcoded DRY_RUN_APP representing a realistic mobile application with common pre-submission issues (missing privacy URL, oversized binary, incomplete screenshot set, undeclared background modes).

## Inputs

- **DRY_RUN_APP**: 1 hardcoded app submission record with:
  - `app_id`, `app_name`, `bundle_id`, `version`, `target_stores` (["apple", "google"])
  - `metadata`: name, subtitle, description, keywords, category, screenshots, privacy_url, support_url, marketing_url
  - `binary`: size_mb, min_os_version, architectures, entitlements, background_modes, permissions_used
  - `iap`: products list with type, price_tier, review_screenshot
  - `known_issues`: list of pre-coded issues for dry-run scoring
- **CHECKLIST_ITEMS**: 28 hardcoded checklist items grouped by category, each with:
  - `check_id` (slug), `check_label` (display name)
  - `category` (metadata, privacy, content, performance, design, legal, iap)
  - `applies_to` (["apple"], ["google"], or ["apple", "google"])
  - `rejection_risk` ("will_reject", "likely_reject", "may_reject", "best_practice")
- **Flags**:
  - `--dry-run`: Always enabled (`dry_run=args.dry_run or True` in entry point). Uses DRY_RUN_APP; skips live project analysis.
  - `--path <path>`: Path to the mobile app project root (live mode only).
  - `--store {apple|google|both}`: Target store(s) to check against. Default: `both`. Filters checklist to store-specific items.
  - `--client-profile <path>`: Optional path to client profile JSON. Loads `name` for output metadata only.

## Outputs

```json
{
  "agent": "app-store-review-agent",
  "run_at": "2026-03-26T09:00:00",
  "dry_run": true,
  "app_name": "DemoApp",
  "bundle_id": "com.example.demoapp",
  "version": "1.2.0",
  "target_stores": ["apple", "google"],
  "checks_performed": 28,
  "items": [
    {
      "check_id": "privacy-url-present",
      "check_label": "Privacy policy URL provided",
      "category": "privacy",
      "applies_to": ["apple", "google"],
      "result": "fail",
      "urgency": "critical",
      "rejection_risk": "will_reject",
      "detail": "Privacy policy URL is empty in app metadata. Both Apple and Google require a valid, publicly accessible privacy policy URL.",
      "recommended_action": "Add a publicly accessible privacy policy URL to App Store Connect metadata and Google Play Console listing"
    }
  ],
  "summary": {
    "pass": 18,
    "fail": 7,
    "warning": 3,
    "by_category": {
      "metadata": { "pass": 4, "fail": 2, "warning": 1 },
      "privacy": { "pass": 2, "fail": 2, "warning": 0 },
      "content": { "pass": 3, "fail": 0, "warning": 1 },
      "performance": { "pass": 3, "fail": 1, "warning": 0 },
      "design": { "pass": 2, "fail": 1, "warning": 1 },
      "legal": { "pass": 2, "fail": 0, "warning": 0 },
      "iap": { "pass": 2, "fail": 1, "warning": 0 }
    }
  },
  "recommendations": [
    {
      "rec_type": "submission_fix",
      "item_id": "privacy-url-present",
      "item_label": "Privacy policy URL provided",
      "urgency": "critical",
      "recommended_action": "Add a publicly accessible privacy policy URL to App Store Connect metadata and Google Play Console listing",
      "detail": {
        "category": "privacy",
        "rejection_risk": "will_reject",
        "applies_to": ["apple", "google"]
      }
    }
  ]
}
```

`items` contains all check results. `recommendations` contains only items with `result` = "fail" or "warning", sorted by urgency descending. Output is also written to `pilot-agents/outputs/app_store_review_agent_run_YYYYMMDD_HHMMSS.json`.

## Behavior

1. Load app data: DRY_RUN_APP in dry-run mode; in live mode, parse project config (`app.json`, `Info.plist`, `AndroidManifest.xml`, `build.gradle`) from `--path`.
2. Filter CHECKLIST_ITEMS to the target `--store` (apple-only, google-only, or both).
3. For each checklist item, evaluate the check:
   - **metadata**: App name length (≤30 chars), subtitle present, description quality, keyword optimization, screenshots per device size, category selection.
   - **privacy**: Privacy policy URL present and reachable, App Tracking Transparency implemented if IDFA used, privacy nutrition labels / Data Safety section complete, purpose strings for all permissions.
   - **content**: Age rating consistent with content, no placeholder/test content, user-generated content has reporting/blocking, objectionable content filtering.
   - **performance**: Binary size within limits, launch time acceptable, no crashes in critical paths, minimum OS version supported, required architectures included.
   - **design**: Follows platform HIG (Human Interface Guidelines / Material Design), no mimicking system UI, proper use of standard controls, supports current device sizes, Dark Mode support (iOS).
   - **legal**: EULA/Terms if required, export compliance declarations, COPPA compliance if applicable, proper trademark usage.
   - **iap**: All IAP products have review screenshots, subscription terms clearly displayed, restore purchases button present, no external payment links (Apple), proper pricing and tax setup.
4. Score each check result:
   - `"fail"` if the requirement is not met
   - `"warning"` if partially met or requires manual verification
   - `"pass"` if fully met
5. Map result + rejection_risk to urgency:
   - `rejection_risk = "will_reject"` + fail → `"critical"`
   - `rejection_risk = "likely_reject"` + fail → `"high"`
   - `rejection_risk = "may_reject"` + fail → `"medium"`
   - `rejection_risk = "best_practice"` or any warning → `"low"`
6. Build `recommended_action` string with specific fix guidance and store-specific notes.
7. Aggregate results into `summary` with counts by category.
8. Sort `recommendations` by urgency (critical → high → medium → low), then by category.
9. Write JSON output and print summary to stdout.

## HITL Decision Points

All outputs are recommendations — no automated submissions or metadata changes are made.

- **Critical (will cause rejection)**: Must fix before submitting. These are hard requirements that Apple/Google reviewers will flag every time. Examples: missing privacy policy, no restore purchases button, placeholder content in screenshots.
- **High (likely rejection)**: Fix before submitting unless you have a specific reason to believe an exception applies. Examples: binary exceeds 200MB without On Demand Resources, permission used without purpose string, IAP missing review screenshot.
- **Medium (may cause rejection)**: Fix recommended; outcome depends on the specific reviewer. Examples: app name too similar to existing app, borderline age rating, screenshots that don't reflect current UI.
- **Low (best practice)**: Won't cause rejection but improves discoverability, conversion, or user experience. Examples: keyword optimization, screenshot A/B testing suggestions, subtitle improvements.
- Some checks produce `"warning"` because they require subjective judgment (e.g., "description quality" or "HIG compliance"). A human reviewer must assess these.

## Limitations

- **Always dry-run**: Entry point hardcodes `dry_run=args.dry_run or True`. No live project analysis exists yet — the agent evaluates only the DRY_RUN_APP dataset.
- **Cannot test on real devices**: The agent performs static analysis of project configuration and metadata. It cannot verify launch time, crash behavior, or runtime performance.
- **Guidelines change frequently**: Apple and Google update review guidelines regularly. The checklist is based on guidelines as of March 2026 and may not reflect the latest changes.
- **No automated screenshot validation**: The agent checks that screenshots exist and have correct dimensions but cannot evaluate their visual content or accuracy.
- **No App Store Connect / Google Play Console integration**: The agent does not read or write metadata to the stores directly. The `asc` CLI integration is referenced but not implemented in the blueprint.
- **Subjective checks are approximate**: Design guideline compliance (HIG, Material Design) is flagged as warning rather than fail because full evaluation requires human design review.
- **No TestFlight / internal testing track validation**: The agent does not verify that the build has been tested through beta distribution channels.

## Example Run

```bash
python3 "pilot-agents/app_store_review_agent.py" --dry-run --store both
```

Condensed output:

```
[2026-03-26T09:00:00] === app-store-review-agent starting (dry_run=True, store=both) ===
[2026-03-26T09:00:00] Using DRY_RUN_APP (simulated data)
[2026-03-26T09:00:00] Reviewing DemoApp v1.2.0 against 28 checklist items...
[2026-03-26T09:00:00]   metadata: 4 pass, 2 fail, 1 warning
[2026-03-26T09:00:00]   privacy: 2 pass, 2 fail, 0 warning
[2026-03-26T09:00:00]   content: 3 pass, 0 fail, 1 warning
[2026-03-26T09:00:00]   performance: 3 pass, 1 fail, 0 warning
[2026-03-26T09:00:00]   design: 2 pass, 1 fail, 1 warning
[2026-03-26T09:00:00]   legal: 2 pass, 0 fail, 0 warning
[2026-03-26T09:00:00]   iap: 2 pass, 1 fail, 0 warning
[2026-03-26T09:00:00] === Run complete ===
[2026-03-26T09:00:00]   Checks performed:  28
[2026-03-26T09:00:00]   Pass:              18
[2026-03-26T09:00:00]   Fail:              7
[2026-03-26T09:00:00]   Warning:           3
[2026-03-26T09:00:00]   Critical issues:   3
[2026-03-26T09:00:00]   Submission ready:  NO
[2026-03-26T09:00:00]   Output: outputs/app_store_review_agent_run_20260326_090000.json
```
