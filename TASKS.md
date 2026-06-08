# TASKS — Meta Creative Test Analyzer

## Phase 0 — Setup

- [ ] Initialize Next.js + TypeScript project.
- [ ] Add Tailwind CSS.
- [ ] Set up basic app layout.
- [ ] Add QingSu-style green-accent design tokens.
- [ ] Add `.env.example` with required environment variables.
- [ ] Confirm app runs locally.

## Phase 1 — Core Data Model

- [ ] Create `lib/schema.ts`.
- [ ] Define `GlobalSettings` type.
- [ ] Define `CreativeRow` type.
- [ ] Define `CreativeDecision` type.
- [ ] Define `CreativeAnalysis` type.
- [ ] Define `AnalysisResult` type.
- [ ] Add validation for required settings.
- [ ] Add validation for creative rows.

## Phase 2 — CSV Input

- [ ] Create `lib/csv.ts`.
- [ ] Support pasted CSV text.
- [ ] Support flexible header mapping.
- [ ] Normalize percentage fields such as CTR.
- [ ] Normalize currency fields such as spend, CPA, CPM, CPC.
- [ ] Convert rows into `CreativeRow[]`.
- [ ] Show clear error messages for invalid CSV.
- [ ] Add sample CSV text.

## Phase 3 — Manual Input UI

- [ ] Build `GlobalSettingsForm.tsx`.
- [ ] Build `CsvPasteBox.tsx`.
- [ ] Build `CreativeInputTable.tsx`.
- [ ] Allow user to add a creative row.
- [ ] Allow user to delete a creative row.
- [ ] Allow user to edit parsed CSV rows.
- [ ] Add `SampleDataButton.tsx`.

## Phase 4 — Rule-Based Analyzer

- [ ] Create `lib/analyzer.ts`.
- [ ] Implement account median CTR calculation.
- [ ] Implement `classifyCreative()`.
- [ ] Add decision confidence logic.
- [ ] Generate rule-based signal list.
- [ ] Generate template-based reason.
- [ ] Generate template-based next action.
- [ ] Generate template-based iteration ideas.

## Phase 5 — AI Analysis API

- [ ] Create `app/api/analyze/route.ts`.
- [ ] Create `lib/prompt.ts`.
- [ ] Pass settings, creative rows, and rule-based output to the model.
- [ ] Request structured JSON output.
- [ ] Validate model response.
- [ ] Add timeout / fallback behavior.
- [ ] Return rule-based report if AI call fails.

## Phase 6 — Report Output

- [ ] Create `lib/report.ts`.
- [ ] Generate executive summary.
- [ ] Generate creative decision table.
- [ ] Group rows into Winners, Watch, Kill, Retest.
- [ ] Generate creative iteration plan.
- [ ] Generate manager notes.
- [ ] Generate final markdown report.
- [ ] Add copy-to-clipboard function.

## Phase 7 — Results UI

- [ ] Build `ResultsReport.tsx`.
- [ ] Display decision table.
- [ ] Use clear badges for Winner / Watch / Kill / Retest.
- [ ] Display executive summary.
- [ ] Display grouped sections.
- [ ] Display markdown preview.
- [ ] Add copy markdown button.
- [ ] Add basic loading state.
- [ ] Add error state.

## Phase 8 — Page Assembly

- [ ] Build main page.
- [ ] Add hero section.
- [ ] Add short explanation: input -> output.
- [ ] Add global settings form.
- [ ] Add CSV/manual input.
- [ ] Add analyze button.
- [ ] Add results output.
- [ ] Add footer with validation CTA: `Testing this tool. Comment CREATIVE or send test data.`

## Phase 9 — QA

- [ ] Test empty input.
- [ ] Test single creative row.
- [ ] Test 5 sample creatives.
- [ ] Test messy CSV headers.
- [ ] Test numeric values with `$`, `%`, and commas.
- [ ] Test AI failure fallback.
- [ ] Test copy markdown.
- [ ] Test mobile layout.
- [ ] Test deployed Vercel URL.

## Phase 10 — Demo and Content Validation

- [ ] Create one real or realistic demo dataset.
- [ ] Run the analyzer.
- [ ] Save screenshots of input and output.
- [ ] Create X post 1: build-in-public.
- [ ] Create X post 2: insight from creative test.
- [ ] Create X post 3: creative decision framework.
- [ ] Track likes, bookmarks, comments, DMs, submitted data.
- [ ] Fill weekly validation summary.

## Priority Build Order

1. Static page and form.
2. CSV paste parser.
3. Rule-based analyzer.
4. Markdown report generator.
5. Copy/export.
6. AI improvement layer.
7. Visual polish.
8. Demo content.

## Definition of Done for V1

- [ ] User can analyze creative test data without login.
- [ ] User can paste CSV or manually enter rows.
- [ ] User receives Winner / Watch / Kill / Retest for each creative.
- [ ] User receives reasoning and next actions.
- [ ] User receives iteration ideas.
- [ ] User can copy the markdown report.
- [ ] App is deployed and usable for validation.
