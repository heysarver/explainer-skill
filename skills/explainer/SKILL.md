---
name: explainer
description: Generate a beautiful, non-technical HTML explainer with 3 self-contained color-coded sections. Works on any software project — scans the codebase to understand the topic, then produces a premium dark-themed standalone HTML file for non-technical stakeholders. Optionally publishes to explainers.fyi for an instant shareable public URL.
argument-hint: 'auth flow, checkout pipeline, CI/CD system, file upload, notification service, search feature'
allowed-tools: Bash, Read, Write, Glob, Grep, Agent
---

# explainer: Non-Technical HTML Explainer Generator

Turn any system, feature, or flow into a beautiful 3-column explainer page — premium dark aesthetic, no tangled arrows between sections, fully self-contained HTML. Works on any software project or concept.

---

## Phase 1 — Research the Topic

### 1a. Locate output directory

Check where to save the file:
```
IF docs/diagrams/ exists → save there
ELSE IF docs/           → save there
ELSE IF public/         → save there
ELSE                    → save to current working directory
```
Set `OUTPUT_DIR` to whichever path exists first.

### 1b. Scan the codebase

**Always scan the codebase first**, even if you think you understand the topic. This is mandatory — the explainer must reflect how the system actually works, not a generic description.

**Step 1 — Map the entry points relevant to this topic:**
```
Glob: **/*.{py,ts,js,rb,go,java,rs,cs,php,swift}  (find source files)
Glob: **/routes/**,**/controllers/**,**/handlers/**  (find request handlers)
Glob: **/services/**,**/workers/**,**/jobs/**         (find background work)
Glob: **/models/**,**/schema*,**/migrations/**        (find data structures)
Glob: docker-compose*.yml,**/Dockerfile*              (find service topology)
Grep: keyword from the topic (e.g. "checkout", "upload", "notify") across source
```

**Step 2 — Read the most relevant files** (up to 6-8 files):
- Entry point / route handler for this feature
- Main service/business logic class
- Any worker, queue consumer, or background job
- Database model or schema definition
- Config file that reveals limits, timeouts, or key parameters

**Step 3 — For large or unfamiliar codebases**, spawn a research subagent:
```
Agent(subagent_type="Explore", prompt="
  Thoroughly research how [TOPIC] works in this codebase at [CWD].

  Find and read:
  1. The entry point (route, CLI command, event trigger)
  2. The main processing logic (service, controller, worker)
  3. Any external integrations (APIs, queues, databases it touches)
  4. Error handling, retries, and failure modes
  5. Configuration values (limits, timeouts, thresholds)

  Return a structured summary:
  - What triggers this flow?
  - What are the 3 natural phases (e.g. Receive/Process/Deliver)?
  - What are the key components involved in each phase?
  - What are 4 impressive or meaningful numbers (counts, limits, thresholds, speeds)?
  - What can go wrong and how is it handled?
  - Any notable technical constraints or design decisions?
")
```

### 1c. Extract the narrative

From your research, extract these values. Write them out explicitly before writing any HTML.

**Find the 3 natural phases.** Look for the natural rhythm of the flow:
- Receive / Validate / Deliver
- Connect / Process / Respond
- Configure / Run / Report
- Detect / Decide / Act
- Upload / Transform / Serve
- Request / Authorize / Fulfill
- Ingest / Analyze / Alert

**Extract these values:**

```
OUTPUT_DIR:  (from 1a)
SLUG:        kebab-case filename, e.g. file-upload-pipeline

EYEBROW:     Short context, e.g. "Background Processing · Node.js"
TITLE:       2–4 word name, e.g. "File Upload Pipeline"
SUBTITLE:    1 sentence plain-English summary of what this does and why it matters

STAT_1:      val="< 2s"   label="upload time"
STAT_2:      val="5"      label="file formats"
STAT_3:      val="10 MB"  label="max file size"
STAT_4:      val="3x"     label="retry attempts"

SECTION A (col-a):  ← Input / ingestion phase
  color:     pick from palette below (no repeats)
  badge:     1-word verb, e.g. "Receive"
  title:     2–4 words, e.g. "Accept the Request"
  subtitle:  1 sentence
  live:      true if this runs continuously (e.g. a listener, daemon, consumer)
  content:   describe HOW the system actually ingests/receives the input

SECTION B (col-b):  ← Processing / decision phase
  color:     pick from palette below
  badge:     1-word verb, e.g. "Validate"
  title:     2–4 words, e.g. "9 Checks, No Exceptions"
  subtitle:  1 sentence
  content:   the rules, filters, or transformation steps from the actual code

SECTION C (col-c):  ← Output / delivery / execution phase
  color:     pick from palette below
  badge:     1-word verb, e.g. "Deliver"
  title:     2–4 words, e.g. "Store and Notify"
  subtitle:  1 sentence
  content:   what the system does with the result + error handling / guardrails

FOOTER:      e.g. "FileUploadPipeline · S3 + PostgreSQL · v2.4"
```

**Color palette — pick one per section, no repeats:**
| Name   | `--x`      | `--x-mid`  | `--x-dim`                    | `--x-glow`                   |
|--------|------------|------------|------------------------------|------------------------------|
| Blue   | `#38bdf8`  | `#0ea5e9`  | `rgba(56,189,248,.12)`       | `rgba(56,189,248,.35)`       |
| Amber  | `#fbbf24`  | `#f59e0b`  | `rgba(251,191,36,.12)`       | `rgba(251,191,36,.35)`       |
| Green  | `#34d399`  | `#10b981`  | `rgba(52,211,153,.12)`       | `rgba(52,211,153,.35)`       |
| Purple | `#a78bfa`  | `#7c3aed`  | `rgba(167,139,250,.12)`      | `rgba(167,139,250,.35)`      |
| Rose   | `#fb7185`  | `#e11d48`  | `rgba(251,113,133,.12)`      | `rgba(251,113,133,.35)`      |
| Cyan   | `#22d3ee`  | `#06b6d4`  | `rgba(34,211,238,.12)`       | `rgba(34,211,238,.35)`       |

Ambient blob colors (`%%AMB_N%%`) = same rgba as `--x-glow` but at `.06` opacity.

---

## Phase 2 — Write the HTML

Use the COMPLETE template below. Replace every `%%TOKEN%%` with your planned values. Do NOT modify anything outside `%%TOKEN%%` markers — the CSS, JS, and layout are final.

Save to `OUTPUT_DIR/%%SLUG%%.html`.

> Note: Uses Google Fonts (Syne, Figtree, IBM Plex Mono) via CDN — requires internet to render with intended fonts. Degrades gracefully to system fonts offline.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>%%TITLE%% — How It Works</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Figtree:ital,wght@0,300;0,400;0,500;0,600;1,400&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      /* ── layout & surface ── */
      --bg:          #07090f;
      --surface:     #0c1018;
      --surface-2:   #131824;
      --surface-3:   #1a2235;
      --text:        #e8f0fe;
      --text-soft:   #8899b8;
      --text-muted:  #3d4f70;
      --border:      rgba(255,255,255,.06);
      --border-soft: rgba(255,255,255,.04);
      --danger:      #f87171;
      --warn:        #fb923c;
      --r:           14px;
      --r-sm:        8px;
      --font-head:   'Syne', sans-serif;
      --font-body:   'Figtree', sans-serif;
      --font-mono:   'IBM Plex Mono', monospace;

      /* ── section A color (%%COL_A_BADGE%%) ── */
      --a:     %%COL_A%%;
      --a-mid: %%COL_A_MID%%;
      --a-dim: %%COL_A_DIM%%;
      --a-glow:%%COL_A_GLOW%%;

      /* ── section B color (%%COL_B_BADGE%%) ── */
      --b:     %%COL_B%%;
      --b-mid: %%COL_B_MID%%;
      --b-dim: %%COL_B_DIM%%;
      --b-glow:%%COL_B_GLOW%%;

      /* ── section C color (%%COL_C_BADGE%%) ── */
      --c:     %%COL_C%%;
      --c-mid: %%COL_C_MID%%;
      --c-dim: %%COL_C_DIM%%;
      --c-glow:%%COL_C_GLOW%%;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: var(--font-body);
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
    }

    body::before {
      content: '';
      position: fixed; inset: 0; z-index: 0;
      background-image: radial-gradient(circle, rgba(255,255,255,.025) 1px, transparent 1px);
      background-size: 28px 28px;
      pointer-events: none;
    }

    .ambient {
      position: fixed; border-radius: 50%;
      filter: blur(120px); pointer-events: none; z-index: 0;
    }
    .amb-a { width:600px; height:600px; top:-200px; left:-200px;  background: radial-gradient(circle, %%AMB_A%% 0%, transparent 70%); }
    .amb-b { width:400px; height:400px; top:40%;   left:35%;      background: radial-gradient(circle, %%AMB_B%% 0%, transparent 70%); }
    .amb-c { width:500px; height:500px; bottom:-150px; right:-100px; background: radial-gradient(circle, %%AMB_C%% 0%, transparent 70%); }

    .wrapper {
      position: relative; z-index: 1;
      max-width: 1280px; margin: 0 auto;
      padding: 0 24px 80px;
    }

    /* ── header ── */
    .site-header {
      padding: 60px 0 48px; text-align: center;
      animation: riseIn .7s cubic-bezier(.22,1,.36,1) both;
    }
    .header-eyebrow {
      display: inline-flex; align-items: center; gap: 8px;
      font-family: var(--font-mono); font-size: 11px; letter-spacing: .12em;
      text-transform: uppercase; color: var(--text-soft);
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: 100px; padding: 6px 14px; margin-bottom: 20px;
    }
    .live-dot {
      width: 7px; height: 7px; border-radius: 50%;
      background: var(--c); box-shadow: 0 0 6px var(--c-glow);
      animation: livePulse 2s ease-in-out infinite;
    }
    .site-header h1 {
      font-family: var(--font-head); font-size: clamp(36px,6vw,72px);
      font-weight: 800; letter-spacing: -.02em; line-height: 1;
      background: linear-gradient(135deg, #e8f0fe 0%, var(--a) 45%, var(--c) 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      background-clip: text; margin-bottom: 16px;
    }
    .site-header p {
      font-size: clamp(15px,2vw,18px); color: var(--text-soft);
      font-weight: 400; max-width: 540px; margin: 0 auto; line-height: 1.6;
    }

    /* ── stats strip ── */
    .stats-strip {
      display: flex; flex-wrap: wrap; justify-content: center;
      gap: 10px; margin: 40px 0 56px;
      animation: riseIn .7s .12s cubic-bezier(.22,1,.36,1) both;
    }
    .stat-chip {
      display: flex; align-items: center; gap: 8px;
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: 100px; padding: 8px 18px;
      font-family: var(--font-mono); font-size: 12px;
    }
    .stat-chip .sv { color: var(--text); font-weight: 500; }
    .stat-chip .sl { color: var(--text-soft); }
    .stat-chip .sd { width:5px; height:5px; border-radius:50%; }
    .stat-chip:nth-child(1) .sd { background: var(--a); }
    .stat-chip:nth-child(2) .sd { background: var(--b); }
    .stat-chip:nth-child(3) .sd { background: var(--c); }
    .stat-chip:nth-child(4) .sd { background: var(--warn); }

    /* ── columns ── */
    .columns {
      display: grid; grid-template-columns: 1fr 1fr 1fr;
      gap: 20px; align-items: start;
    }
    @media (max-width: 900px) { .columns { grid-template-columns: 1fr; } }

    /* ── column card ── */
    .col {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: var(--r); overflow: hidden; position: relative;
      opacity: 0; transform: translateY(32px);
      transition: box-shadow .3s ease, transform .3s ease;
    }
    .col:hover { transform: translateY(-2px); }
    .col.visible { animation: cardIn .65s cubic-bezier(.22,1,.36,1) both; }
    .col:nth-child(1).visible { animation-delay: .1s; }
    .col:nth-child(2).visible { animation-delay: .22s; }
    .col:nth-child(3).visible { animation-delay: .34s; }

    .col-bar { height: 3px; position: relative; z-index: 2; }
    .col-a .col-bar { background: linear-gradient(90deg, var(--a-mid), var(--a)); }
    .col-b .col-bar { background: linear-gradient(90deg, var(--b-mid), var(--b)); }
    .col-c .col-bar { background: linear-gradient(90deg, var(--c-mid), var(--c)); }

    .col-bg-num {
      position: absolute; top: -10px; right: -5px;
      font-family: var(--font-head); font-size: 160px; font-weight: 800;
      line-height: 1; letter-spacing: -.04em;
      pointer-events: none; user-select: none; opacity: .04;
    }
    .col-a .col-bg-num { color: var(--a); }
    .col-b .col-bg-num { color: var(--b); }
    .col-c .col-bg-num { color: var(--c); }

    .col-inner { padding: 28px 28px 32px; position: relative; z-index: 1; }

    /* ── col header ── */
    .col-header {
      display: flex; align-items: flex-start;
      justify-content: space-between; margin-bottom: 28px;
    }
    .col-badge {
      display: inline-flex; align-items: center; gap: 7px;
      border-radius: 100px; padding: 5px 12px 5px 8px;
      font-family: var(--font-mono); font-size: 10px;
      font-weight: 500; letter-spacing: .1em; text-transform: uppercase;
    }
    .col-a .col-badge { background: var(--a-dim); color: var(--a); }
    .col-b .col-badge { background: var(--b-dim); color: var(--b); }
    .col-c .col-badge { background: var(--c-dim); color: var(--c); }
    .badge-num {
      width: 20px; height: 20px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 10px; font-weight: 700;
    }
    .col-a .badge-num { background: var(--a); color: #020a12; }
    .col-b .badge-num { background: var(--b); color: #0d0800; }
    .col-c .badge-num { background: var(--c); color: #011a0e; }

    .live-badge {
      display: inline-flex; align-items: center; gap: 6px;
      background: rgba(52,211,153,.1); border: 1px solid rgba(52,211,153,.25);
      border-radius: 100px; padding: 4px 10px;
      font-family: var(--font-mono); font-size: 10px;
      color: var(--c); letter-spacing: .1em;
    }

    .col-title {
      font-family: var(--font-head); font-size: 26px;
      font-weight: 800; letter-spacing: -.01em; margin-bottom: 6px;
    }
    .col-subtitle { font-size: 13px; color: var(--text-soft); line-height: 1.55; }

    .col-divider { height: 1px; background: var(--border-soft); margin: 22px 0; }

    /* ── step cards ── */
    .steps { display: flex; flex-direction: column; gap: 12px; }
    .step {
      display: flex; gap: 14px; align-items: flex-start;
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: var(--r-sm); padding: 14px 16px;
    }
    .step-icon {
      width: 34px; height: 34px; border-radius: 8px;
      display: flex; align-items: center; justify-content: center;
      flex-shrink: 0; font-size: 16px;
      background: var(--a-dim);
    }
    .col-b .step-icon { background: var(--b-dim); }
    .col-c .step-icon { background: var(--c-dim); }
    .step-name { font-size: 13px; font-weight: 600; color: var(--text); margin-bottom: 2px; }
    .step-desc { font-size: 12px; color: var(--text-soft); line-height: 1.5; }

    /* ── check rows (yes/no fact checks) ── */
    .checks { display: flex; flex-direction: column; gap: 8px; margin-top: 12px; }
    .check-row {
      display: flex; align-items: center; gap: 10px;
      background: var(--surface-3); border-radius: var(--r-sm); padding: 9px 12px;
    }
    .check-icon {
      width: 20px; height: 20px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center; font-size: 11px; flex-shrink: 0;
    }
    .ci-pass { background: rgba(52,211,153,.15); color: var(--c); }
    .ci-fail { background: rgba(248,113,113,.15); color: var(--danger); }
    .ci-warn { background: rgba(251,146,60,.15);  color: var(--warn); }
    .ci-info { background: var(--a-dim);           color: var(--a); }
    .check-text { font-size: 12px; color: var(--text-soft); }
    .check-text strong { color: var(--text); font-weight: 500; }

    /* ── inline flow divider ── */
    .flow-arrow {
      display: flex; align-items: center; justify-content: center; gap: 8px;
      padding: 10px 0; font-family: var(--font-mono); font-size: 11px; color: var(--a);
    }
    .col-b .flow-arrow { color: var(--b); }
    .col-c .flow-arrow { color: var(--c); }
    .flow-arrow::before, .flow-arrow::after {
      content: ''; flex: 1; height: 1px;
    }
    .col-a .flow-arrow::before { background: linear-gradient(90deg, transparent, var(--a-dim)); }
    .col-a .flow-arrow::after  { background: linear-gradient(90deg, var(--a-dim), transparent); }
    .col-b .flow-arrow::before { background: linear-gradient(90deg, transparent, var(--b-dim)); }
    .col-b .flow-arrow::after  { background: linear-gradient(90deg, var(--b-dim), transparent); }
    .col-c .flow-arrow::before { background: linear-gradient(90deg, transparent, var(--c-dim)); }
    .col-c .flow-arrow::after  { background: linear-gradient(90deg, var(--c-dim), transparent); }

    /* ── filter / numbered gate list ── */
    .filters { display: flex; flex-direction: column; gap: 6px; }
    .filter-row {
      display: flex; align-items: center; gap: 10px;
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: var(--r-sm); padding: 10px 14px;
      transition: background .2s;
    }
    .filter-row:hover { background: var(--surface-3); }
    .filter-num {
      width: 22px; height: 22px; border-radius: 50%;
      background: var(--b-dim); color: var(--b);
      font-family: var(--font-mono); font-size: 10px; font-weight: 500;
      display: flex; align-items: center; justify-content: center; flex-shrink: 0;
    }
    .col-a .filter-num { background: var(--a-dim); color: var(--a); }
    .col-c .filter-num { background: var(--c-dim); color: var(--c); }
    .filter-text { flex: 1; font-size: 12.5px; color: var(--text); line-height: 1.4; }
    .filter-sub  { font-size: 10.5px; color: var(--text-soft); display: block; margin-top: 1px; }
    .filter-tag {
      font-family: var(--font-mono); font-size: 9px; letter-spacing: .08em;
      border-radius: 4px; padding: 2px 6px; flex-shrink: 0;
    }
    .tag-skip  { background: rgba(248,113,113,.1);  color: var(--danger); }
    .tag-pass  { background: rgba(52,211,153,.1);   color: var(--c); }
    .tag-error { background: rgba(251,146,60,.1);   color: var(--warn); }

    /* ── outcome cards (pass/fail summary) ── */
    .outcomes { display: flex; gap: 8px; margin-top: 14px; }
    .outcome {
      flex: 1; border-radius: var(--r-sm); padding: 12px 14px;
      display: flex; flex-direction: column; gap: 3px;
    }
    .outcome-pass { background: rgba(52,211,153,.08); border: 1px solid rgba(52,211,153,.2); }
    .outcome-fail { background: rgba(248,113,113,.06); border: 1px solid rgba(248,113,133,.15); }
    .outcome-label { font-family: var(--font-mono); font-size: 9px; letter-spacing: .1em; text-transform: uppercase; }
    .outcome-pass .outcome-label { color: var(--c); }
    .outcome-fail .outcome-label { color: var(--danger); }
    .outcome-desc { font-size: 11px; color: var(--text-soft); }

    /* ── phase header (sub-section within column) ── */
    .phase-title {
      font-family: var(--font-mono); font-size: 10px; font-weight: 500;
      letter-spacing: .12em; text-transform: uppercase;
      color: var(--text-soft); margin-bottom: 10px;
    }
    .phase { margin-bottom: 22px; }
    .phase:last-child { margin-bottom: 0; }

    /* ── exec flow (compact numbered steps) ── */
    .exec-flow { display: flex; flex-direction: column; gap: 6px; }
    .exec-step {
      display: flex; align-items: center; gap: 10px;
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: var(--r-sm); padding: 10px 14px;
    }
    .exec-icon {
      width: 28px; height: 28px; border-radius: 6px;
      background: var(--c-dim); display: flex;
      align-items: center; justify-content: center; font-size: 14px; flex-shrink: 0;
    }
    .exec-name { font-size: 12.5px; color: var(--text); }
    .exec-sub  { font-size: 11px; color: var(--text-soft); display: block; }

    /* ── priority ladder (escalation or exit priority) ── */
    .ladder { display: flex; flex-direction: column; gap: 7px; }
    .ladder-row {
      display: flex; align-items: center; gap: 12px;
      border-radius: var(--r-sm); padding: 11px 14px; border-left: 3px solid;
    }
    .p1 { background: rgba(248,113,113,.07); border-color: var(--danger); }
    .p2 { background: rgba(251,146,60,.07);  border-color: var(--warn); }
    .p3 { background: var(--a-dim);          border-color: var(--a); }
    .p4 { background: var(--b-dim);          border-color: var(--b); }
    .p5 { background: var(--c-dim);          border-color: var(--c); }
    .ladder-priority {
      font-family: var(--font-mono); font-size: 9px; letter-spacing: .08em;
      text-transform: uppercase; border-radius: 4px; padding: 2px 6px;
      flex-shrink: 0; font-weight: 500;
    }
    .p1 .ladder-priority { background: rgba(248,113,113,.15); color: var(--danger); }
    .p2 .ladder-priority { background: rgba(251,146,60,.15);  color: var(--warn); }
    .p3 .ladder-priority { background: var(--a-dim);          color: var(--a); }
    .p4 .ladder-priority { background: var(--b-dim);          color: var(--b); }
    .p5 .ladder-priority { background: var(--c-dim);          color: var(--c); }
    .ladder-icon    { font-size: 16px; }
    .ladder-trigger { font-size: 12.5px; color: var(--text); font-weight: 500; }
    .ladder-action  { font-size: 11px; color: var(--text-soft); }

    /* ── guardrail chips (hard limits / constraints) ── */
    .guardrails { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 4px; }
    .guardrail {
      display: flex; align-items: center; gap: 6px;
      background: var(--surface-3); border: 1px solid var(--border);
      border-radius: 100px; padding: 5px 12px; font-size: 11.5px;
    }
    .gv { font-weight: 600; font-family: var(--font-mono); color: var(--c); }
    .gl { color: var(--text-soft); }
    .guardrail-alert {
      width: 100%; justify-content: center;
      background: rgba(248,113,113,.07); border: 1px solid rgba(248,113,113,.15);
      border-radius: var(--r-sm); padding: 9px 14px;
    }
    .guardrail-alert .gv { color: var(--danger); }

    /* ── animations ── */
    @keyframes riseIn {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes cardIn {
      from { opacity: 0; transform: translateY(32px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes livePulse {
      0%, 100% { box-shadow: 0 0 4px var(--c-glow); }
      50%       { box-shadow: 0 0 10px var(--c-glow), 0 0 18px rgba(52,211,153,.2); }
    }

    /* ── footer ── */
    .site-footer {
      text-align: center; padding: 48px 0 24px;
      font-family: var(--font-mono); font-size: 11px;
      color: var(--text-muted); letter-spacing: .06em;
    }
    ::-webkit-scrollbar { width: 6px; background: var(--bg); }
    ::-webkit-scrollbar-thumb { background: var(--surface-3); border-radius: 3px; }
  </style>
</head>
<body>
  <div class="ambient amb-a"></div>
  <div class="ambient amb-b"></div>
  <div class="ambient amb-c"></div>

  <div class="wrapper">

    <header class="site-header">
      <div class="header-eyebrow">
        <span class="live-dot"></span>
        %%EYEBROW%%
      </div>
      <h1>%%TITLE%%</h1>
      <p>%%SUBTITLE%%</p>
    </header>

    <div class="stats-strip">
      <div class="stat-chip"><span class="sd"></span><span class="sv">%%STAT_1_VAL%%</span><span class="sl">%%STAT_1_LABEL%%</span></div>
      <div class="stat-chip"><span class="sd"></span><span class="sv">%%STAT_2_VAL%%</span><span class="sl">%%STAT_2_LABEL%%</span></div>
      <div class="stat-chip"><span class="sd"></span><span class="sv">%%STAT_3_VAL%%</span><span class="sl">%%STAT_3_LABEL%%</span></div>
      <div class="stat-chip"><span class="sd"></span><span class="sv">%%STAT_4_VAL%%</span><span class="sl">%%STAT_4_LABEL%%</span></div>
    </div>

    <div class="columns">

      <!-- ═══════════════════════════════════ -->
      <!-- COLUMN A                            -->
      <!-- ═══════════════════════════════════ -->
      <div class="col col-a">
        <div class="col-bar"></div>
        <div class="col-bg-num">01</div>
        <div class="col-inner">
          <div class="col-header">
            <div class="col-badge"><span class="badge-num">1</span>%%COL_A_BADGE%%</div>
            %%COL_A_LIVE_BADGE%%
          </div>
          <div class="col-title">%%COL_A_TITLE%%</div>
          <div class="col-subtitle">%%COL_A_SUBTITLE%%</div>
          <div class="col-divider"></div>
          %%COL_A_BODY%%
        </div>
      </div>

      <!-- ═══════════════════════════════════ -->
      <!-- COLUMN B                            -->
      <!-- ═══════════════════════════════════ -->
      <div class="col col-b">
        <div class="col-bar"></div>
        <div class="col-bg-num">02</div>
        <div class="col-inner">
          <div class="col-header">
            <div class="col-badge"><span class="badge-num">2</span>%%COL_B_BADGE%%</div>
            %%COL_B_LIVE_BADGE%%
          </div>
          <div class="col-title">%%COL_B_TITLE%%</div>
          <div class="col-subtitle">%%COL_B_SUBTITLE%%</div>
          <div class="col-divider"></div>
          %%COL_B_BODY%%
        </div>
      </div>

      <!-- ═══════════════════════════════════ -->
      <!-- COLUMN C                            -->
      <!-- ═══════════════════════════════════ -->
      <div class="col col-c">
        <div class="col-bar"></div>
        <div class="col-bg-num">03</div>
        <div class="col-inner">
          <div class="col-header">
            <div class="col-badge"><span class="badge-num">3</span>%%COL_C_BADGE%%</div>
            %%COL_C_LIVE_BADGE%%
          </div>
          <div class="col-title">%%COL_C_TITLE%%</div>
          <div class="col-subtitle">%%COL_C_SUBTITLE%%</div>
          <div class="col-divider"></div>
          %%COL_C_BODY%%
        </div>
      </div>

    </div><!-- end .columns -->

    <footer class="site-footer">%%FOOTER%%</footer>

  </div>

  <script>
    const cols = document.querySelectorAll('.col');
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
    }, { threshold: 0.08 });
    cols.forEach(c => io.observe(c));

    // stagger .filter-row and .ladder-row children on column enter
    document.querySelectorAll('.col').forEach(col => {
      const colIo = new IntersectionObserver(entries => {
        if (!entries[0].isIntersecting) return;
        col.querySelectorAll('.filter-row').forEach((r, i) => {
          r.style.cssText = 'opacity:0;transform:translateX(-10px);transition:opacity .35s ease,transform .35s ease';
          setTimeout(() => r.style.cssText += ';opacity:1;transform:translateX(0)', 300 + i * 60);
        });
        col.querySelectorAll('.ladder-row').forEach((r, i) => {
          r.style.cssText = 'opacity:0;transform:translateX(10px);transition:opacity .35s ease,transform .35s ease';
          setTimeout(() => r.style.cssText += ';opacity:1;transform:translateX(0)', 350 + i * 90);
        });
        colIo.unobserve(col);
      }, { threshold: 0.15 });
      colIo.observe(col);
    });
  </script>
</body>
</html>
```

---

## Token Reference

| Token | What to put there |
|---|---|
| `%%SLUG%%` | kebab-case filename, e.g. `file-upload-pipeline` |
| `%%TITLE%%` | 2–4 word name |
| `%%EYEBROW%%` | Short context, e.g. `Background Worker · Node.js + S3` |
| `%%SUBTITLE%%` | 1-sentence plain description |
| `%%STAT_N_VAL%%` | Metric value, e.g. `< 2s` |
| `%%STAT_N_LABEL%%` | Metric label, e.g. `average upload time` |
| `%%COL_A%%` | Hex color from palette, e.g. `#38bdf8` |
| `%%COL_A_MID%%` | Mid hex, e.g. `#0ea5e9` |
| `%%COL_A_DIM%%` | rgba at .12, e.g. `rgba(56,189,248,.12)` |
| `%%COL_A_GLOW%%` | rgba at .35, e.g. `rgba(56,189,248,.35)` |
| `%%AMB_A%%` | Same rgba as glow but at `.06`, e.g. `rgba(56,189,248,.06)` |
| `%%COL_A_BADGE%%` | 1-word verb, e.g. `Receive` |
| `%%COL_A_LIVE_BADGE%%` | `<span class="live-badge"><span class="live-dot"></span>LIVE</span>` or empty string |
| `%%COL_A_TITLE%%` | 2–4 words, use `<br>` for 2 lines |
| `%%COL_A_SUBTITLE%%` | 1 sentence |
| `%%COL_A_BODY%%` | HTML built from component snippets below |
| `%%FOOTER%%` | e.g. `FileUpload · S3 + PostgreSQL · v2.4` |

*(Same B/C pattern for columns 2 and 3)*

---

## Body Component Snippets

Copy-paste into `%%COL_N_BODY%%`. Mix and match as needed. Use content from your actual codebase scan — not generic placeholders.

**Step cards** — sequential process steps:
```html
<div class="steps">
  <div class="step">
    <div class="step-icon">📥</div>
    <div>
      <div class="step-name">Step name from the code</div>
      <div class="step-desc">What this step does in plain English, based on what you found in the source.</div>
    </div>
  </div>
</div>
```

**Check rows** — yes/no fact checks or validations:
```html
<div class="checks">
  <div class="check-row">
    <div class="check-icon ci-pass">✓</div>
    <div class="check-text"><strong>Validation name</strong> What it checks and why it matters.</div>
  </div>
  <div class="check-row">
    <div class="check-icon ci-fail">✕</div>
    <div class="check-text"><strong>Rejection condition</strong> What causes this to be rejected.</div>
  </div>
</div>
```
*(Icon classes: `ci-pass` ✓ green, `ci-fail` ✕ red, `ci-warn` ⚠ orange, `ci-info` ℹ blue)*

**Inline flow arrow** — visual break between sub-sections:
```html
<div class="flow-arrow">passes to next stage</div>
```

**Numbered filter / gate list** — sequential validation rules:
```html
<div class="filters">
  <div class="filter-row">
    <div class="filter-num">1</div>
    <div class="filter-text">
      Rule name from the actual code
      <span class="filter-sub">Threshold or detail value discovered in the source</span>
    </div>
    <span class="filter-tag tag-skip">→ REJECT</span>
  </div>
</div>
```
*(Tag classes: `tag-skip` red, `tag-pass` green, `tag-error` orange)*

**Outcome cards** — pass/fail summary at end of filter section:
```html
<div class="outcomes">
  <div class="outcome outcome-pass">
    <div class="outcome-label">✓ All pass</div>
    <div class="outcome-desc">Describe what happens next</div>
  </div>
  <div class="outcome outcome-fail">
    <div class="outcome-label">✕ Any fail</div>
    <div class="outcome-desc">Describe the failure path</div>
  </div>
</div>
```

**Phase block** — group related content under a sub-label:
```html
<div class="phase">
  <div class="phase-title">Sub-section heading from the flow</div>
  <!-- steps, exec-flow, or filters here -->
</div>
```

**Exec flow** — compact numbered steps (good for multi-step operations):
```html
<div class="exec-flow">
  <div class="exec-step">
    <div class="exec-icon">🔄</div>
    <div>
      <div class="exec-name">Operation name</div>
      <span class="exec-sub">What the system does at this step</span>
    </div>
  </div>
</div>
```

**Priority ladder** — escalation rules, retry logic, or priority ordering:
```html
<div class="ladder">
  <div class="ladder-row p1">
    <span class="ladder-priority">P1 · Immediate</span>
    <span class="ladder-icon">🚨</span>
    <div>
      <div class="ladder-trigger">Condition from the code</div>
      <div class="ladder-action">What the system does in response</div>
    </div>
  </div>
</div>
```
*(Row classes: `p1` red · `p2` orange · `p3` col-a · `p4` col-b · `p5` col-c)*

**Guardrail chips** — hard limits, rate limits, quotas:
```html
<div class="guardrails">
  <div class="guardrail"><span class="gv">10 MB</span><span class="gl">max file size</span></div>
  <div class="guardrail"><span class="gv">100/min</span><span class="gl">rate limit</span></div>
  <div class="guardrail guardrail-alert"><span class="gv">⚡ Circuit Breaker</span><span class="gl">— pauses on repeated failures</span></div>
</div>
```

---

## Phase 3 — Open & Confirm

After writing the file:
```bash
open OUTPUT_DIR/%%SLUG%%.html
```

### Publish to explainers.fyi (optional)

Check whether an API key is configured:

```
IF env var EXPLAINERS_FYI_API_KEY is set
OR .env file in CWD contains EXPLAINERS_FYI_API_KEY
  → publish to explainers.fyi
ELSE
  → skip publish, show local path only
```

If an API key is found, upload the file:

```bash
curl -s -X POST https://explainers.fyi/api/v1/upload \
  -H "Authorization: Bearer $EXPLAINERS_FYI_API_KEY" \
  -F "file=@OUTPUT_DIR/%%SLUG%%.html" \
  -F "title=%%TITLE%%"
```

Parse the JSON response and extract `url` and `expires_at`.

**If published successfully:**
```
Explainer published!

  Public URL:  https://explainers.fyi/e/<slug>
  Expires:     <expires_at> (30 days · free tier)
  Local copy:  OUTPUT_DIR/%%SLUG%%.html

  Sections:
  01  %%COL_A_BADGE%% — %%COL_A_TITLE%%
  02  %%COL_B_BADGE%% — %%COL_B_TITLE%%
  03  %%COL_C_BADGE%% — %%COL_C_TITLE%%

  Share the URL with your team — no login required to view.
  Get an API key at https://explainers.fyi
```

**If no API key configured:**
```
Explainer saved to OUTPUT_DIR/%%SLUG%%.html and opened in your browser.

  01  %%COL_A_BADGE%% — %%COL_A_TITLE%%
  02  %%COL_B_BADGE%% — %%COL_B_TITLE%%
  03  %%COL_C_BADGE%% — %%COL_C_TITLE%%

  To publish instantly and get a shareable public URL, set EXPLAINERS_FYI_API_KEY.
  Get a free key at https://explainers.fyi
```
