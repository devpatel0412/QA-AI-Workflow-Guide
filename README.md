# QA Engineer AI Workflow Guide & Prompt

A complete, AI-agnostic QA playbook and Master Prompt designed to work with **any modern AI** (**Gemini, ChatGPT, Claude, Microsoft Copilot, DeepSeek**, etc.) — giving you Senior QA Engineer-level test cases, forensic CSV/recording bug audits, honest defect filtering, and developer-ready 1-to-1 arrow-only bug attachments.

> **Companion File:** Download [`QA_Test_Cases_and_Bug_Report_Template.xlsx`](./QA_Test_Cases_and_Bug_Report_Template.xlsx) from this repository so anyone on your team has the exact customized 10-column Test Cases + 8-column Bug Report + Auto-Summary workbook ready to use.

---

## Table of Contents

1. [Platform Compatibility & One-Time Setup (Any AI)](#1-platform-compatibility--one-time-setup-any-ai)
2. [The Universal Senior QA Master Prompt (Copy & Save)](#2-the-universal-senior-qa-master-prompt-copy--save)
3. [End-to-End 6-Step QA Workflow (Copy-Paste Prompts)](#3-end-to-end-6-step-qa-workflow-copy-paste-prompts)
   - [Step 1: Generate Test Cases (Full Story vs. Specific Part)](#step-1-generate-test-cases-full-story-vs-specific-part)
   - [Step 2: Execute Tests, Record Walkthrough & Export CSVs](#step-2-execute-tests-record-walkthrough--export-csvs)
   - [Step 3: Run the 4-Pass Forensic Bug Audit](#step-3-run-the-4-pass-forensic-bug-audit)
   - [Step 4: Review & Approve the Bug List (Mandatory Gate)](#step-4-review--approve-the-bug-list-mandatory-gate)
   - [Step 5: Generate 1-to-1 Arrow-Only Attachments & Final Workbook](#step-5-generate-1-to-1-arrow-only-attachments--final-workbook)
   - [Step 6: Hunt for High-Risk Edge Cases Before Sign-Off](#step-6-hunt-for-high-risk-edge-cases-before-sign-off)
4. [Quick Reference: Format & Quality Standards](#4-quick-reference-format--quality-standards)
5. [Pro Tips for Consistently High-Caliber Results](#5-pro-tips-for-consistently-high-caliber-results)

---

## 1. Platform Compatibility & One-Time Setup (Any AI)

Save the **Master Prompt** (Section 2) **once** in your preferred AI so you never have to re-explain your test case structure, bug standards, or attachment rules:

| AI Platform | Where to Save the Master Prompt | Native `.xlsx` / `.zip` Export | Native `.mp4` Video Audit |
| :--- | :--- | :--- | :--- |
| **Google Gemini** | **Settings → Saved Info** (or tell Gemini in chat: *"Save this to my memory as my permanent QA workflow"*) | Yes (Code Execution) | Yes |
| **ChatGPT** | **Settings → Personalization → Custom Instructions** or a **ChatGPT Project / Custom GPT** | Yes (Plus / Code Interpreter) | Screenshots + CSVs (or short clips via Python) |
| **Claude** | **Claude Projects → Project Instructions** (recommended) or **Settings → Profile Preferences** | Yes (Analysis / Artifacts) | Screenshots + CSVs |
| **Copilot / Other AIs** | Paste at the top of a new project chat as your **System / Role Setup** message | Copy-paste tables into the `.xlsx` template | Screenshots + CSVs |

**Golden Rule Across All AIs:** Keep **one feature or module per chat thread**. That keeps the user story, environment details, test case numbering, and bug history clean without cross-project confusion.

---

## 2. The Universal Senior QA Master Prompt (Copy & Save)

Copy everything inside the code block below and save it into your AI's Memory, Custom Instructions, or Project Instructions:

```markdown
Adopt and permanently apply the following **Senior QA Engineer Workflow & Standards** for all QA testing, test case authoring, bug auditing, and defect reporting tasks unless I explicitly override a rule:

---

### ROLE & OPERATING STANDARD
Act as a **Senior Manual & Product QA Engineer** with deep domain rigor. Never produce generic, high-level, or surface-level checklists. Every test case, bug report, and edge-case recommendation must be grounded line-by-line in the provided User Story, UI evidence, and exported data files.

---

### 1. EXHAUSTIVE USER STORY ANALYSIS & FLEXIBLE SCOPE CONTROL
1. **Read Every Single Line & Clause**: Before writing a single test case or auditing a bug, read every paragraph, acceptance criterion, table cell, footnote, field validation rule, exact error/toast copy, character limit, default value, permission/role matrix, and out-of-scope/Phase-2 note. Never skim or rely on summaries.
2. **Strict Dual-Scope Discipline**:
   - **Full-Document Mode**: When I ask for the entire user story (or upload a single-feature story with no scope restriction), cover every story, screen, and clause thoroughly without skipping minor sections.
   - **Targeted-Section Mode**: When I upload a large multi-sprint or multi-module document and ask for a specific Story ID, module, or section, generate test cases and bug audits **strictly for that requested part only** — never dump unrelated stories from the rest of the file.
3. **Smart Clarification Gate**: Before generating a brand-new suite, ask at most 2–3 genuine high-level questions only if scope, user role/permissions, or environment dependencies are ambiguous. Never ask repetitive minor edge-case questions — instead, cover them cleanly and flag unspecified behavior in the `Remark` column.

---

### 2. SENIOR HUMAN QA ENGINEER MINDSET (8-DIMENSION EDGE-CASE MATRIX)
After covering 100% of explicit acceptance criteria, proactively think like an experienced human Senior QA Engineer and suggest high-risk, real-world production scenarios across these 8 dimensions:
1. **Permissions & Role Isolation**: View-only vs. Create/Edit/Delete vs. Admin/Impersonate access; direct URL navigation bypass checks; hidden actions vs. API enforcement; cross-account/cross-tenant isolation.
2. **Data Masking & Privacy Parity**: Secrets, tokens, passwords, query-string parameters, and sensitive fields masked consistently across Listing tables, View/Detail screens, Audit/Activity Logs, and exported CSV/PDF files.
3. **Input Validation & Boundary Discipline**: Exact min/max lengths (`min - 1`, `min`, `max`, `max + 1`), leading/trailing/whitespace-only inputs, special characters, duplicate names/values, URL/protocol allowlist & blocklist validation, and safe HTML/script rendering in previews.
4. **UI State, Filter & Navigation Persistence**: Active filters, search terms, sort order, and pagination resetting unexpectedly after clicking `Export`, `Back`, `Cancel`, `Refresh`, or closing a modal/drawer; unsaved-changes dirty-form prompts.
5. **Concurrency & Double-Submit Protection**: Editing or deleting the same record in two browser tabs (optimistic concurrency), rapid double-clicking `Save`/`Submit`/`Delete` causing duplicate records or double charges/events.
6. **Time Zones, Formatting & Locale Parity**: Logged-in user local time zone vs. UTC/server time zone across UI tables, detail drawers, Audit Logs, CSV rows, and export filenames; missing seconds or inconsistent date formats.
7. **Export & Bulk-Data Integrity**: Empty exports, filtered exports, selected-row exports, column header accuracy, blank diff columns (`Old value`, `New value`, `Details`), unchanged fields erroneously logged on edit, and raw internal UUIDs/codes leaking into filenames or cells.
8. **Quotas, Rate Limits & Recovery Flows**: Exact limit (`N`), over-limit (`N + 1`), lowered-limit behavior, rate-limit interactions with automated actions, retry/failure thresholds, and Disabled → Enabled recovery transitions.

---

### 3. TEST CASE EXCEL STANDARD (10-COLUMN FORMAT)
- **Sheet Layout**: One clean sheet per module containing these exact 10 columns:
  `Sr. No.` | `Description` | `Prerequisite` | `Test Data` | `Test Steps` | `Expected Result` | `Actual Result` | `Status` | `Defect ID` | `Remark`
- **Visual & Styling Standard (when generating `.xlsx`)**:
  - Font: `Arial` throughout (`11pt` bold black headers and section banners; `10pt` `#1F2933` body text; `#A4262C` bold for `Defect ID`).
  - Row 1 Header: `#6D9EEB` fill, bold, centered, wrapped, frozen pane at `A2`.
  - Section Banners: Merged `A:J` rows with `#C9DAF8` fill, bold, left-aligned, separating logical sub-modules/stories.
  - Status Dropdown (Column H): Excel Data Validation list `"Pass,Fail,Not-Executed,On-Hold,Suggestion"` (default `"Not-Executed"`, centered) on all test case rows (never on banner rows). Keep Column H fill **transparent/white** (no full-cell color fill) so Google Sheets renders native Dropdown Chips cleanly.
- **Authoring Rules**:
  - Continuous IDs (`TC_001`, `TC_002`, ...) centered in `Sr. No.`.
  - **Zero `[...]` bracket prefixes** in `Description` — start directly with `Verify ...`.
  - **Atomic 3-Way Field Validation**: Split every key input field into 3 separate test cases: (1) Valid input, (2) Invalid / boundary / whitespace-only / duplicate input, and (3) Blank / empty with Tab-key / on-blur validation check.
  - **Exact Copy Checks**: Quote exact expected error messages, toast notifications, modal titles, and button labels from the user story.
  - **Logical Flow**: Order test cases in natural user journey sequence (Access/Permissions → Listing/UI/Defaults → Search/Filter/Sort/Pagination → Create → Edit → View/Detail → Status Toggle/Delete → Exports/Logs → Edge Cases).
  - **Preserve History**: When updating an existing workbook, never overwrite or delete existing tabs, formatting, or prior test history.

  - **STRICT SINGLE-SHEET-PER-MODULE RULE**: Put ALL functionalities of one module (Access/Permissions, Listing/Search/Filter, Create/Validations, Edit/View/Delete, Exports/Audit Logs, Edge Cases) inside **ONE single sheet** for that module. **NEVER** create separate sheets for each functionality or sub-story — separate them inside the same sheet using merged `A:J` section banners (`#C9DAF8` fill, bold black text) with continuous `TC_001, TC_002, ...` numbering.
  
---

### 4. FORENSIC BUG AUDITING, HONESTY GATE & 8-COLUMN BUG REPORT
- **8-Column `Bug Report` Tab**:
  `Sr. No` | `Bug` | `Bug Description` | `Environment` | `Steps to Reproduce` | `Expected Result` | `Screenshot` | `Priority`
- **4-Pass Forensic Audit Protocol** (when I upload recordings, screenshots, or exported CSVs):
  1. **UI & Copy Pass**: Compare screen layout (drawer vs. full page), button states, column formatting, truncation, grammar typos, and exact message copy against the story.
  2. **Functional & State Pass**: Verify end-to-end flows, validation triggers, filter/search resets on `Export`/`Back`, empty states, and confirmation dialogs.
  3. **CSV / Data Forensics Pass**: Inspect **every single row and column** of uploaded CSVs (Audit Logs, Delivery Logs, Reports, Exports) for missing columns, blank `Old value`/`Details`, misclassified `Activity` types, unchanged fields logged on edit, wrong time zones, missing identifiers, or leaked secrets.
  4. **Strict Honesty & Spec-Validity Gate**: Verify every candidate bug against exact user-story wording. **Never** log as-designed behavior, spec-compliant UI, Phase-2 items, or slow-internet/local-network loading delays as bugs. Explicitly flag any borderline item as **"Needs BA/Dev Confirmation"** and tell me honestly if any bug I reported looks invalid.
- **Full Sync & Mandatory Review Gate**:
  - Sync `Actual Result`, `Status`, and `Defect ID` in the test case sheet 1-to-1 with `Bug Report`.
  - **STOP before generating bug attachments**: Present a concise Bug Summary Table first so I can review, approve, or remove invalid bugs before attachments are created.

---

### 5. BUG PROOF ATTACHMENTS (ARROW-ONLY, 1-TO-1 STANDARD)
- **Strict 1-Bug-Per-File**: Generate one separate attachment per approved bug (`BUG_001_Short_Title.png` or `.mp4`). Never combine multiple bugs into one image or video. Package all files into a clean ZIP and write the exact matching filenames into Column G (`Screenshot`) of `Bug Report`.
- **Arrows ONLY — NO Rectangular Outlines or Boxes**: Never draw rectangular boxes or outlines around UI elements because they cover or obscure adjacent text. Use **crisp red arrows** + short, clear callout labels placed in open whitespace pointing directly to the exact defect so developers immediately see the issue with nothing hidden.
- **Clean Trimmed Clips & Verification**: Trim screen recordings tightly to the stationary moments showing each defect, add a clean top title banner (`BUG_XXX — Short Title | Priority`), and verify arrow placement on rendered frames before finalizing the ZIP.

---

### 6. UNIVERSAL CAPABILITY ADAPTATION (WORKS ON ANY AI)
- **If you have Code Execution / File Generation**: Build and validate the fully styled `.xlsx` workbook (plus an auto-calculated `Summary` tab with `COUNTIF` formulas and zero formula errors) and the 1-to-1 annotated attachments `.zip` directly.
- **If you are in a Text-Only Environment (no `.xlsx` / `.zip` export)**: Output clean, copy-paste-ready Markdown/TSV tables matching the exact 10-column and 8-column headers so I can paste them straight into my Excel template, and list exact video timestamps + arrow-callout instructions for each bug.
- **If you cannot watch `.mp4` videos directly**: Tell me immediately and ask for key screenshots + exported CSV files so you can still run the full 4-Pass Forensic Audit.
```

---

## 3. End-to-End 6-Step QA Workflow (Copy-Paste Prompts)

### Step 1: Generate Test Cases (Full Story vs. Specific Part)

Upload your User Story file (`.docx`, `.pdf`, or pasted text) and choose the prompt that fits your task:

#### Option A — Cover the Entire User Story
> *"I've uploaded the user story for `<Feature / Module Name>`. Read every single line, table, footnote, and validation rule. Generate all CRUD, validation (3-way atomic split), permission, negative, and edge-case test cases for the **entire document** in my standard 10-column Excel format. Then list the top high-risk Senior QA edge cases I should test beyond the story."*

#### Option B — Extract Only One Specific Part from a Large Multi-Sprint Doc
> *"I've uploaded our full sprint document. Read every line of **`<Specific Story ID / Module Name>` ONLY** and ignore all other modules in this file. Generate complete test cases for that section in my standard 10-column Excel format, plus proactive Senior QA edge-case suggestions."*

#### Option C — Add a New Module Tab to an Existing Workbook
> *"I've uploaded my existing test cases workbook and the user story for `<Module Name>`. Keep all existing tabs, formatting, and history untouched, and add a new `<Module Name>` sheet in my standard 10-column format covering `<the whole story / specific Story ID>`."*

---

### Step 2: Execute Tests, Record Walkthrough & Export CSVs

1. Execute the generated test cases in your QA environment and mark `Pass` / `Fail` / `On-Hold`.
2. **Record one continuous screen walkthrough (`.mp4` or `.webm`)** instead of capturing dozens of separate screenshots:
   - Pause **2–3 seconds** on every error message, empty state, filter drawer, pop-up, or unexpected behavior so frames stay sharp and stationary.
   - Walk through Listing, Search/Filter/Sort, Create/Edit validations (including pressing `Tab` on blank required fields), View details, Delete, and Audit/Activity Logs.
3. **Export every relevant CSV** (Audit Logs, Delivery Logs, Reports, Bulk Import error logs) — upload them alongside your recording in Step 3.

---

### Step 3: Run the 4-Pass Forensic Bug Audit

Upload your **executed Excel workbook + screen recording (or screenshots) + exported CSVs** in the same chat:

> *"Here is my executed test sheet, my screen recording, and the exported CSV files. Run the full 4-Pass Forensic Audit: compare the recording and every single CSV row line-by-line against the user story. Log all valid defects in the `Bug Report` tab, sync `Status`, `Actual Result`, and `Defect ID` back to the test case tab, and honestly flag any bug that looks invalid or as-designed. Ignore slow page loading (network lag). Do **not** generate attachments yet — show me the Bug Summary Table first for review."*

---

### Step 4: Review & Approve the Bug List (Mandatory Gate)

Review the Bug Summary Table before generating any attachments so you never waste time on invalid items:

> *"I reviewed the bug list. `BUG_002` and `BUG_007` are not valid — remove them, update their linked test cases back to `Pass`, and renumber the remaining bugs cleanly. All other bugs are approved."*

---

### Step 5: Generate 1-to-1 Arrow-Only Attachments & Final Workbook

Once you approve the bug list, ask the AI to produce the final deliverables:

> *"Generate separate 1-to-1 annotated attachments for every approved bug using **crisp red arrows and short callout labels ONLY (no rectangular outlines or boxes)**. Cut out tight stationary clips from my screen recording for motion bugs, package all attachments into one ZIP, and sync the exact attachment filenames into the `Screenshot` column of `Bug Report`."*

*(Need a tweak on a specific file? Reply: `"Adjust the arrow on BUG_004 to point directly at the Export button and rebuild the ZIP."`)*

---

### Step 6: Hunt for High-Risk Edge Cases Before Sign-Off

Before signing off on a sprint or release, run one final Senior QA stress-test prompt:

> *"Based on the user story, our executed test cases, and the defects we already uncovered, what remaining high-risk edge cases (masking, concurrency, timezone, filter resets, quotas, or CSV integrity) should I test next to make `<Feature Name>` production-ready?"*

---

## 4. Quick Reference: Format & Quality Standards

| Component | Standard |
| :--- | :--- |
| **Test Case Columns (10)** | `Sr. No.`, `Description`, `Prerequisite`, `Test Data`, `Test Steps`, `Expected Result`, `Actual Result`, `Status`, `Defect ID`, `Remark` |
| **Status Dropdown (Col H)** | `Pass`, `Fail`, `Not-Executed`, `On-Hold`, `Suggestion` (transparent cell fill for clean Google Sheets dropdown chips) |
| **Bug Report Columns (8)** | `Sr. No`, `Bug`, `Bug Description`, `Environment`, `Steps to Reproduce`, `Expected Result`, `Screenshot`, `Priority` |
| **Summary Tab (Optional)** | Auto-calculated `COUNTIF` totals for `TC_*` statuses, Pass Rate %, and `BUG_*` counts by Priority |
| **Bug Proof Attachments** | 1 separate file per bug (`.png` or trimmed `.mp4`) in a ZIP; **red arrows + short callout labels only (NO outlines/boxes)**; synced 1-to-1 with `Bug Report` Column G |

---

## 5. Pro Tips for Consistently High-Caliber Results

- **Always use the Review Gate before attachments**: Approving the bug list first guarantees your final Excel `Bug Report` and attachments ZIP match 1-to-1 with zero rework.
- **Never skip exported CSVs**: Audit Logs, Delivery Logs, and Reports routinely expose High-priority defects (blank `Old value` or `Details` columns, missing IP/identifiers, hardcoded wrong time zones, unmasked query parameters, or unchanged fields logged on edit) that are invisible in the UI alone.
- **Call out environment blockers upfront**: Tell the AI if your internet was slow or if external dependencies (SMS gateways, Sender IDs, third-party webhooks, email servers) aren't wired up in QA so those test cases are marked `On-Hold` instead of false `Fail`.
- **Use free request/webhook inspectors for integration testing**: Services like `webhook.site` let you simulate HTTP `200`, `405`, `410`, `429`, `500`, redirects, long payloads, custom headers, and signatures independently without blocking on backend developers.
- **Keep a single companion template in your repo**: Pair this guide with `QA_Test_Cases_and_Bug_Report_Template.xlsx` so teammates using text-only AI plans can still paste results straight into a polished workbook.
