# PRD — Meta Creative Test Analyzer

## 1. Product Summary

**Product name:** Meta Creative Test Analyzer  
**Build URL:** `qingsu.xyz/tools/creative-test-analyzer`  
**Repo:** `sovee/creative-test-analyzer`  
**Stage:** MVP / internal validation  
**Primary CTA:** Comment `CREATIVE`

Meta Creative Test Analyzer is a narrow AI-assisted tool for ecommerce media buyers, growth teams, DTC founders, and agencies. It helps users turn Meta creative test data into clear creative decisions: **Winner / Watch / Kill / Retest**.

The MVP is intentionally simple: users paste or upload creative test data, set targets, and receive a structured decision report with reasoning, diagnosis, next actions, and iteration ideas.

## 2. Source Strategy

This tool is Tool 2 in QingSu Growth Tools' 30-day validation plan. The validation goal is not to build a complete SaaS product immediately. The goal is to test whether a small AI tool can solve a real ecommerce/ads workflow problem and generate attention, comments, DMs, user submissions, and repeat interest from X.

## 3. Problem

Creative testing decisions are often unclear and inconsistent.

Common user pain points:

- Media buyers rely on gut feeling instead of consistent test rules.
- Teams argue whether a creative should be scaled, watched, killed, or retested.
- Meta Ads Manager data is noisy and hard to translate into action.
- Creative strategists need a fast way to turn performance data into iteration direction.
- Founders and managers need a simple summary instead of raw campaign tables.

## 4. Target Users

### Primary users

- Ecommerce media buyers running Meta ads
- DTC growth teams
- Creative strategists
- Small agencies managing multiple ad accounts

### Secondary users

- DTC founders who review weekly creative testing reports
- Marketing managers who need to manage buyers and creative direction
- Freelancers who want to produce clearer client reports

## 5. User Jobs To Be Done

When I finish a creative test, I want to upload or paste performance data, so I can quickly decide which creatives to scale, watch, kill, or retest.

When I manage buyers or creative teams, I want a consistent decision framework, so I can reduce subjective arguments and improve weekly reporting.

When I find a promising creative, I want iteration ideas, so I can create the next batch of ads faster.

## 6. MVP Scope

### Must-have features

1. **Manual data input**
   - Users can paste a table or enter creative rows manually.
   - Required fields: creative name, spend, CPM, CTR, CPC, purchases, CPA, ROAS.

2. **CSV input**
   - Users can upload or paste CSV data.
   - App parses the CSV into editable rows.

3. **Target inputs**
   - Target CPA.
   - Target ROAS.
   - Optional minimum spend threshold.
   - Optional minimum purchase threshold.

4. **Creative classification**
   - Each creative is classified as: Winner, Watch, Kill, or Retest.

5. **Diagnosis and reasoning**
   - Explain why the creative received that classification.
   - Highlight performance signals: spend level, CTR, CPC, CPA, ROAS, conversion count.

6. **Next action recommendation**
   - Winner: scale / move to scale campaign / create variations.
   - Watch: continue test / wait for more spend / monitor CPA trend.
   - Kill: pause / replace angle / diagnose mismatch.
   - Retest: change hook / format / audience / landing page / budget.

7. **Iteration ideas**
   - Suggest new hooks, angles, or editing directions based on the performance diagnosis.

8. **Export summary**
   - Copy generated markdown report.
   - Export summary as markdown text.

### Nice-to-have, only if fast

- Sample data loader.
- Basic summary cards: winners count, kill count, average CPA, average ROAS.
- Lightweight table sorting.
- Password gate for internal MVP.

### Not in V1

- Meta Ads API integration.
- Auto campaign import.
- OAuth login.
- Billing.
- Team workspace.
- Saved history.
- Complex dashboards.
- Advanced attribution modeling.

## 7. Core Input Fields

### Global settings

| Field | Type | Required | Notes |
|---|---:|---:|---|
| Product / campaign name | Text | No | Used in report title |
| Target CPA | Number | Yes | Main CPA benchmark |
| Target ROAS | Number | Yes | Main ROAS benchmark |
| Minimum spend threshold | Number | No | Default: 1x target CPA |
| Minimum purchase threshold | Number | No | Default: 3 purchases |
| Notes | Textarea | No | Optional context about product, audience, test setup |

### Creative row fields

| Field | Type | Required | Example |
|---|---:|---:|---|
| Creative name | Text | Yes | `A05_V2_Hook1` |
| Spend | Number | Yes | `500` |
| CPM | Number | No | `35` |
| CTR | Number | Yes | `1.8` |
| CPC | Number | No | `1.2` |
| Purchases | Number | Yes | `6` |
| CPA | Number | Yes | `83.3` |
| ROAS | Number | Yes | `2.8` |
| Notes | Text | No | `UGC demo, 15s` |

## 8. Classification Logic

The MVP should combine deterministic rule-based scoring with AI-generated explanation.

### Baseline rules

A creative is likely **Winner** when:

- Spend is meaningful, ideally at least 1x target CPA.
- Purchases are meaningful, ideally 3+.
- CPA is at or below target CPA.
- ROAS is at or above target ROAS.
- CTR is not weak relative to other creatives.

A creative is likely **Watch** when:

- Data is promising but not enough.
- Spend is below threshold but early CPA/ROAS looks good.
- CTR is strong but purchases are still low.
- CPA is slightly above target but trending may still be acceptable.

A creative is likely **Kill** when:

- Spend is meaningful.
- CPA is far above target or purchases are zero.
- ROAS is clearly below target.
- CTR is weak and CPC is expensive.

A creative is likely **Retest** when:

- The angle has potential but execution is weak.
- CTR is high but conversion is poor.
- CPA is bad but engagement is strong.
- There are too few purchases but the hook or angle signal is worth another attempt.

### Suggested numeric framework

Use these as default heuristics, not absolute truth:

- `spend >= targetCPA` means the creative has enough spend for an initial read.
- `purchases >= 3` means the creative has enough conversion signal.
- `CPA <= targetCPA` is positive.
- `CPA <= targetCPA * 1.2` is borderline acceptable.
- `ROAS >= targetROAS` is positive.
- `ROAS >= targetROAS * 0.8` is borderline acceptable.
- `CTR >= accountMedianCTR` is positive if a median can be calculated.
- `spend >= targetCPA && purchases === 0` is usually Kill unless context says otherwise.

## 9. Output Report Structure

The generated report should use this structure:

```md
# Meta Creative Test Analysis

## Executive Summary
- Overall test read:
- Best creative:
- Biggest risk:
- Recommended next move:

## Creative Decision Table
| Creative | Decision | Reason | Next Action |
|---|---|---|---|

## Winners
...

## Watch List
...

## Kill List
...

## Retest Ideas
...

## Creative Iteration Plan
1. ...
2. ...
3. ...

## Manager Notes
- What to tell the buyer:
- What to tell the creative team:
- What to test next:
```

## 10. UX Flow

1. User opens `/tools/creative-test-analyzer`.
2. User sees a short explanation and sample CSV format.
3. User enters global targets: target CPA and target ROAS.
4. User pastes CSV or manually adds creative rows.
5. User clicks **Analyze Creatives**.
6. App validates missing fields and numeric values.
7. App classifies each creative and generates a report.
8. User reviews result and copies markdown report.

## 11. Success Metrics

### Product usage metrics

- Number of tool runs.
- Number of users who paste real data.
- Number of copied/exported reports.
- Number of repeat users during validation week.

### Validation metrics from X

- 20+ likes: 1 point.
- 5+ bookmarks: 1 point.
- 3+ meaningful comments: 2 points.
- 3+ DMs: 3 points.
- 3+ people submit data: 4 points.
- 1+ person asks to pay: 5 points.
- 1+ agency/team asks to use it: 5 points.

### Decision after validation

- 0-2: weak signal.
- 3-5: interesting but not enough.
- 6-8: worth improving.
- 9-12: strong candidate.
- 13+: potential product direction.

## 12. Acceptance Criteria

- User can enter target CPA and target ROAS.
- User can input at least 3 creative rows manually.
- User can paste CSV with the required fields.
- App validates obvious missing or invalid values.
- App classifies every row into Winner / Watch / Kill / Retest.
- App displays a decision table.
- App generates reasoning and next actions for each creative.
- App generates at least 3 iteration ideas.
- User can copy the markdown report.
- App works without auth and without database.

## 13. Open Questions

- Should CSV upload be implemented as file upload or paste-only for the first version?
- Should the AI call happen server-side only, or should V1 use rule-based output first?
- Should the tool include a password gate immediately or stay public for faster testing?
- Should the first demo data use DeerRun creative test examples or synthetic sample data?
