# Meta Creative Test Analyzer

Meta Creative Test Analyzer is a small AI-assisted tool for ecommerce media buyers, growth teams, DTC founders, and agencies.

It turns Meta creative test data into clear decisions:

```txt
Winner / Watch / Kill / Retest
```

Then it generates reasoning, next actions, and creative iteration ideas.

## Why This Tool Exists

Creative testing decisions are often unclear and inconsistent. A creative may have strong CTR but weak CPA. Another may have low spend but promising early ROAS. Teams need a simple way to decide:

- What should we scale?
- What should we keep watching?
- What should we kill?
- What should we retest with a new hook, format, or angle?

This tool is built as Tool 2 in the QingSu Growth Tools 30-day validation plan.

## MVP Scope

### Input

Manual table or CSV with:

- Creative name
- Spend
- CPM
- CTR
- CPC
- Purchases
- CPA
- ROAS
- Optional notes

Global settings:

- Target CPA
- Target ROAS
- Optional minimum spend threshold
- Optional minimum purchase threshold

### Output

- Executive summary
- Creative decision table
- Winner / Watch / Kill / Retest classification
- Reasoning for each creative
- Recommended next action
- Iteration ideas
- Manager notes
- Copyable markdown report

## Not in V1

- Meta API integration
- Auto campaign import
- Billing
- Team workspace
- Saved history
- Complex visualization

## Suggested Local Setup

```bash
npm install
npm run dev
```

Create `.env.local`:

```txt
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1-mini
APP_PASSWORD=
```

`APP_PASSWORD` is optional for an MVP password gate.

## Sample CSV

```csv
creativeName,spend,cpm,ctr,cpc,purchases,cpa,roas,notes
A05_V2_UGC_Demo,500,35,1.8,1.2,6,83.33,2.8,Passed initial test
A05_V1_Hook_Test,250,38,2.1,1.0,2,125,1.9,Strong CTR but low purchases
A03_V3_Product_Demo,300,42,0.7,2.4,0,0,0,Weak engagement
A07_V1_Testimonial,120,30,1.5,1.1,1,120,2.1,Early signal
```

## Recommended Build Order

1. Static page and form.
2. CSV paste parser.
3. Rule-based analyzer.
4. Markdown report generator.
5. Copy/export.
6. AI improvement layer.
7. Visual polish.
8. Demo content.

## Core Decision Labels

### Winner

Enough spend and conversion signal. CPA and ROAS meet or beat target. Scale or create close variations.

### Watch

Promising but incomplete data. Continue testing until it reaches the minimum spend or purchase threshold.

### Kill

Enough spend with poor performance. Pause and replace.

### Retest

Mixed signal. The idea may be good but execution needs to change: hook, format, offer, proof, audience, or landing-page match.

## Validation CTA

```txt
Comment CREATIVE and I will run your Meta creative test data through it.
```
