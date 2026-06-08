# TECH_SPEC — Meta Creative Test Analyzer

## 1. Technical Goal

Build a fast MVP web tool that accepts Meta creative test data, classifies each creative into **Winner / Watch / Kill / Retest**, and generates a markdown decision report.

The implementation should prioritize speed, clarity, and easy iteration. Avoid overengineering.

## 2. Recommended Stack

Use the QingSu tools default stack:

- **Framework:** Next.js App Router
- **Language:** TypeScript
- **UI:** React + Tailwind CSS
- **Deployment:** Vercel
- **AI:** OpenAI API or compatible LLM endpoint
- **Data:** No database in V1
- **Auth:** No auth or simple password gate in V1

## 3. App Route

Target route:

```txt
/tools/creative-test-analyzer
```

If this repo is deployed as a standalone app, the root route `/` can render the tool directly.

## 4. Suggested Project Structure

```txt
creative-test-analyzer/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── api/
│       └── analyze/
│           └── route.ts
├── components/
│   ├── CreativeInputTable.tsx
│   ├── CsvPasteBox.tsx
│   ├── GlobalSettingsForm.tsx
│   ├── ResultsReport.tsx
│   └── SampleDataButton.tsx
├── lib/
│   ├── analyzer.ts
│   ├── csv.ts
│   ├── prompt.ts
│   ├── report.ts
│   ├── schema.ts
│   └── utils.ts
├── public/
├── PRD.md
├── TECH_SPEC.md
├── TASKS.md
├── AI_CONTEXT.md
└── README.md
```

## 5. Core Types

```ts
export type CreativeDecision = 'Winner' | 'Watch' | 'Kill' | 'Retest';

export type GlobalSettings = {
  campaignName?: string;
  targetCPA: number;
  targetROAS: number;
  minSpend?: number;
  minPurchases?: number;
  notes?: string;
};

export type CreativeRow = {
  creativeName: string;
  spend: number;
  cpm?: number;
  ctr: number;
  cpc?: number;
  purchases: number;
  cpa: number;
  roas: number;
  notes?: string;
};

export type CreativeAnalysis = {
  creativeName: string;
  decision: CreativeDecision;
  confidence: 'Low' | 'Medium' | 'High';
  reason: string;
  nextAction: string;
  signals: string[];
  iterationIdeas: string[];
};

export type AnalysisResult = {
  executiveSummary: string;
  rows: CreativeAnalysis[];
  winners: CreativeAnalysis[];
  watch: CreativeAnalysis[];
  kill: CreativeAnalysis[];
  retest: CreativeAnalysis[];
  iterationPlan: string[];
  managerNotes: string[];
  markdownReport: string;
};
```

## 6. Validation Rules

Use `zod` or equivalent validation.

### Required global fields

- `targetCPA > 0`
- `targetROAS > 0`

### Required creative row fields

- `creativeName` non-empty
- `spend >= 0`
- `ctr >= 0`
- `purchases >= 0`
- `cpa >= 0`
- `roas >= 0`

### CSV accepted headers

Support flexible mapping:

| Canonical field | Accepted headers |
|---|---|
| creativeName | `creative`, `creative name`, `ad name`, `name` |
| spend | `spend`, `amount spent`, `cost` |
| cpm | `cpm`, `cost per 1000 impressions` |
| ctr | `ctr`, `link ctr`, `ctr %` |
| cpc | `cpc`, `cost per click` |
| purchases | `purchases`, `purchase`, `orders`, `conversions` |
| cpa | `cpa`, `cost per purchase`, `cost per result` |
| roas | `roas`, `purchase roas`, `return on ad spend` |
| notes | `notes`, `comment`, `description` |

## 7. Deterministic Analyzer

Implement a local rule-based analyzer first. This ensures the tool works even if the AI call fails.

```ts
export function classifyCreative(
  row: CreativeRow,
  settings: GlobalSettings,
  accountMedianCTR?: number
): CreativeDecision {
  const minSpend = settings.minSpend ?? settings.targetCPA;
  const minPurchases = settings.minPurchases ?? 3;

  const hasEnoughSpend = row.spend >= minSpend;
  const hasConversionSignal = row.purchases >= minPurchases;
  const cpaGood = row.cpa > 0 && row.cpa <= settings.targetCPA;
  const cpaBorderline = row.cpa > 0 && row.cpa <= settings.targetCPA * 1.2;
  const roasGood = row.roas >= settings.targetROAS;
  const roasBorderline = row.roas >= settings.targetROAS * 0.8;
  const ctrStrong = accountMedianCTR ? row.ctr >= accountMedianCTR : row.ctr >= 1;

  if (hasEnoughSpend && row.purchases === 0) return 'Kill';
  if (hasEnoughSpend && hasConversionSignal && cpaGood && roasGood) return 'Winner';
  if (!hasEnoughSpend && (cpaGood || roasGood || ctrStrong)) return 'Watch';
  if (hasEnoughSpend && !cpaBorderline && !roasBorderline && !ctrStrong) return 'Kill';
  if (ctrStrong && (!cpaGood || !roasGood)) return 'Retest';
  return 'Watch';
}
```

## 8. AI Layer

### Purpose

The AI should not replace the core classification logic. It should improve:

- explanation quality
- diagnosis language
- next-action clarity
- creative iteration ideas
- manager-friendly summary

### API route

`POST /api/analyze`

Request body:

```json
{
  "settings": {},
  "rows": []
}
```

Response body:

```json
{
  "result": {},
  "error": null
}
```

### AI fallback behavior

If AI fails:

- Still return deterministic classifications.
- Generate template-based reasoning.
- Show a soft warning: `AI explanation failed, using rule-based report.`

## 9. Prompt Design

System role:

```txt
You are an expert ecommerce media buying analyst. You evaluate Meta creative testing data for DTC brands. Your job is to turn raw creative test metrics into clear decisions: Winner, Watch, Kill, or Retest. Be practical, concise, and action-oriented. Do not overclaim from weak data.
```

User prompt should include:

- Global settings.
- Creative rows.
- Deterministic classification results.
- Required output JSON schema.

The model must return structured JSON. Do not ask the model to invent missing metrics.

## 10. Report Generation

Create `lib/report.ts` to convert `AnalysisResult` into markdown.

Report sections:

1. Executive Summary
2. Creative Decision Table
3. Winners
4. Watch List
5. Kill List
6. Retest Ideas
7. Creative Iteration Plan
8. Manager Notes

## 11. UI Requirements

### Page layout

- Header: tool name + one-line promise.
- Short instruction card.
- Target settings form.
- CSV paste/upload area.
- Editable creative table.
- Analyze button.
- Results section.
- Copy markdown button.

### Design direction

Follow QingSu tool design system:

- Clean, calm, professional.
- Green-accent direction connected to Qing / 青.
- Use spacious cards, clear labels, and subtle borders.
- Make output easy to copy and paste into weekly reports.

## 12. Error Handling

Handle:

- Empty data.
- Missing required headers.
- Non-numeric values.
- CPA or ROAS missing.
- Too many rows.
- AI API timeout.

Recommended row limit for V1: 50 rows.

## 13. Environment Variables

```txt
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4.1-mini
APP_PASSWORD=
```

`APP_PASSWORD` is optional for MVP password gate.

## 14. Testing Plan

### Unit tests

- CSV parsing.
- Header mapping.
- Number normalization.
- Rule-based classification.
- Markdown report generation.

### Manual QA

- Paste valid CSV.
- Paste CSV with messy headers.
- Add rows manually.
- Run with AI enabled.
- Run with AI disabled.
- Copy markdown.
- Test mobile layout.

## 15. Deployment Notes

- Deploy to Vercel.
- Add environment variables.
- Start without database.
- Use console logs only during MVP; remove sensitive logs before public beta.
- Do not store user data in V1.
