# AI_CONTEXT — Meta Creative Test Analyzer

## Project Context

You are helping build Tool 2 in QingSu Growth Tools: **Meta Creative Test Analyzer**.

This tool is part of a 30-day tool and content validation plan for ecommerce marketers, media buyers, and DTC founders. The goal is to build small, useful AI tools that create real workflow value and proof-of-work content for X.

The tool should live at:

```txt
qingsu.xyz/tools/creative-test-analyzer
```

Repo:

```txt
sovee/creative-test-analyzer
```

## Product Promise

Turn Meta creative test data into clear decisions:

```txt
Winner / Watch / Kill / Retest + reasoning + next action + iteration ideas
```

## Target User

Primary:

- Ecommerce media buyers
- DTC growth teams
- Creative strategists
- Agencies managing Meta ads

Secondary:

- DTC founders
- Marketing managers
- Freelancers preparing reports

## Core User Problem

Creative testing decisions are often unclear and inconsistent. Media buyers and managers need a simple framework to decide what to scale, what to monitor, what to kill, and what to retest.

## MVP Rule

Do not overbuild.

V1 should have:

- One clear input.
- One valuable output.
- No database.
- No billing.
- No workspace.
- No Meta API.
- No saved history.

Prioritize a working MVP over a perfect SaaS.

## Required Inputs

Global settings:

- Campaign or product name, optional.
- Target CPA, required.
- Target ROAS, required.
- Minimum spend threshold, optional.
- Minimum purchase threshold, optional.
- Context notes, optional.

Creative rows:

- Creative name.
- Spend.
- CPM.
- CTR.
- CPC.
- Purchases.
- CPA.
- ROAS.
- Notes.

## Required Outputs

For each creative:

- Decision: Winner / Watch / Kill / Retest.
- Confidence: Low / Medium / High.
- Reason.
- Key performance signals.
- Recommended next action.
- Iteration ideas.

Overall report:

- Executive summary.
- Creative decision table.
- Winners section.
- Watch list.
- Kill list.
- Retest ideas.
- Creative iteration plan.
- Manager notes.
- Copyable markdown.

## Decision Definitions

### Winner

A creative with enough spend and conversion signal that meets or beats target CPA and target ROAS. Recommended action: scale, move to scale campaign, or create close variations.

### Watch

A creative with promising but incomplete data. It may need more spend, more conversion data, or closer monitoring. Recommended action: continue testing with clear threshold.

### Kill

A creative with enough spend but poor performance. It has weak CPA, weak ROAS, no purchases, or poor engagement. Recommended action: pause and replace.

### Retest

A creative or angle with mixed signals. Example: strong CTR but poor CPA, or good engagement but weak conversion. Recommended action: keep the angle but change hook, format, proof, offer, audience, or landing-page alignment.

## Default Heuristics

Use these rules as a starting point:

- Enough spend: `spend >= targetCPA`.
- Enough purchases: `purchases >= 3`.
- Good CPA: `CPA <= targetCPA`.
- Borderline CPA: `CPA <= targetCPA * 1.2`.
- Good ROAS: `ROAS >= targetROAS`.
- Borderline ROAS: `ROAS >= targetROAS * 0.8`.
- If spend is at least target CPA and purchases are zero, classify as Kill unless there is strong reason to retest.
- If CTR is strong but CPA/ROAS is weak, classify as Retest rather than simple Kill.
- If data is too low, classify as Watch and explain what threshold is needed.

## Tone of Output

The output should feel like an experienced ecommerce media buying lead reviewing a creative test.

Style:

- Practical.
- Direct.
- Action-oriented.
- Not too academic.
- No vague advice.
- Do not overclaim when data is weak.

Avoid:

- Generic marketing fluff.
- Pretending weak data is statistically certain.
- Long essays.
- Telling users to use Meta API in V1.

## AI Prompt Guidance

The AI should receive deterministic rule-based classification first and then improve the explanation.

System prompt:

```txt
You are an expert ecommerce media buying analyst. You evaluate Meta creative testing data for DTC brands. Your job is to turn raw creative test metrics into clear decisions: Winner, Watch, Kill, or Retest. Be practical, concise, and action-oriented. Do not overclaim from weak data.
```

The AI should return JSON only. The app should validate the JSON and fall back to rule-based report if invalid.

## Sample CSV

```csv
creativeName,spend,cpm,ctr,cpc,purchases,cpa,roas,notes
A05_V2_UGC_Demo,500,35,1.8,1.2,6,83.33,2.8,Passed initial test
A05_V1_Hook_Test,250,38,2.1,1.0,2,125,1.9,Strong CTR but low purchases
A03_V3_Product_Demo,300,42,0.7,2.4,0,0,0,Weak engagement
A07_V1_Testimonial,120,30,1.5,1.1,1,120,2.1,Early signal
```

## Expected Sample Decisions

- `A05_V2_UGC_Demo`: Winner if target CPA is 100 and target ROAS is 2.5.
- `A05_V1_Hook_Test`: Retest or Watch depending on minimum purchase threshold.
- `A03_V3_Product_Demo`: Kill.
- `A07_V1_Testimonial`: Watch because spend and purchase data are still limited.

## UX Principles

- Make the tool feel like a report generator, not a dashboard.
- The user should get value in under 2 minutes.
- Copying the output into a weekly report should be easy.
- Input should support messy real-world CSV headers.
- The results should help both the buyer and the manager.

## Build Constraints

- Build with TypeScript.
- Keep functions small and testable.
- Put business logic in `lib/analyzer.ts`.
- Put CSV parsing in `lib/csv.ts`.
- Put report generation in `lib/report.ts`.
- Keep AI prompting in `lib/prompt.ts`.
- Do not store user data in V1.
- Do not add billing or auth unless explicitly requested.

## Validation Content Angle

The content hook for X:

```txt
Most media buyers do not have a creative testing problem.
They have a creative decision problem.

I built a small tool that turns Meta creative test data into:
Winner / Watch / Kill / Retest.

Comment CREATIVE and I will run your test data through it.
```

## Final Reminder

This is a validation MVP. Build the smallest version that can produce useful insight and screenshots for X.
