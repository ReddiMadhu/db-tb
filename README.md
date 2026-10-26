# Tableau to Databricks Migration Engine

Automated migration suite for converting Tableau Workbooks (`.twb`/`.twbx`) into Databricks Lakeview dashboards (`.lvdash.json`).

## Documentation

All documentation, architecture specifications, design guides, and process manifests have been consolidated into the [`docs/`](docs/) directory:

- **Architecture & System Design**: See [`docs/01_architecture.md`](docs/01_architecture.md) & [`docs/P23_enterprise_architecture.md`](docs/P23_enterprise_architecture.md)
- **REST API Reference**: See [`docs/02_rest_api_reference.md`](docs/02_rest_api_reference.md)
- **Tableau Mapping & Translation Guides**: See [`docs/11_tableau_mapping_guide.md`](docs/11_tableau_mapping_guide.md) & [`docs/P08_tableau_function_mapping.md`](docs/P08_tableau_function_mapping.md)
- **Frontend Documentation**: See [`docs/frontend_README.md`](docs/frontend_README.md)
**Updated Data Flow (matches the new diagram)**

1. **Front end:** Users open the application in a browser and sign in with Microsoft Entra ID SSO. Requests pass through the App Gateway to the React front end, served as build files from a Databricks App. Users upload the required input files here.

2. **Backend:** The React app calls the FastAPI backend, hosted as a Databricks App, over secure REST APIs. The backend securely scans, analyzes, and categorizes the files using Python libraries and GenAI models, then saves the data in PostgreSQL (knowledge layer). When the user starts an agent, the app:
   - connects to the Databricks platform through the Databricks SDK;
   - retrieves governed data through Unity Catalog;
   - reads secrets and environment keys from Databricks Secrets;
   - runs the agentic workflow step by step, saving each stage's output back to the database;
   - writes logs and audit data to Databricks System Tables.

3. **GenAI:** Intermediate results, with sensitive information anonymized, are sent to Azure AI Foundry (Azure OpenAI models). The models generate plain-English summaries and extract key semantic elements and roles. The processed results are streamed back to the user interface, giving a live view of the agentic workflow and its outputs.

4. **Deployment:** Azure DevOps CI/CD pipelines build and deploy the front-end and backend code to the Databricks Apps.

**A1) Planned for Production environment:** Authentication uses Microsoft Entra ID SSO, with user identity and roles taken from the Entra ID token. JWT tokens are used for authorization, enabling secure, stateless access control across APIs.

**A2) Planned for Production environment:** API security is implemented using JWT validation along with rate limiting to prevent misuse. All communication is secured over HTTPS using TLS encryption. Network security is strengthened using best practices like API gateways, firewall rules, and private network isolation.

**Changes and things to check**
- The old A1 said email and password authentication with hashed passwords. The diagram now shows Entra ID SSO, so I replaced it. If you still store local users, keep the old wording.
- I fixed "senstive" and changed "Azure Model (Managed Services)" to "Azure AI Foundry (Azure OpenAI)".
- I changed "VPC-based isolation" to "private network isolation", since you are on Azure.
- On the slide, the Azure CI/CD arrow ends inside the backend box and doesn't clearly point at the Databricks App. Extend it to the app icon. Since the front end is also a Databricks App, you could add a second arrow to it.
Here is a professional, business-focused workflow structured for stakeholders and product owners:

---

### **Executive Summary: End-to-End SAS to PySpark Migration & Verification Workflow**

A governed, automated migration pipeline that translates legacy SAS workflows to modern Databricks PySpark workloads with human-in-the-loop oversight, automated error recovery, and deterministic output reconciliation.

---

### **Business Workflow & Lifecycle**

* **1. Ingestion & Environment Configuration**
  * The user provides the source SAS script along with the designated Databricks input and output storage paths.
  * The workbench registers the migration scope and prepares the target execution environment.

* **2. Automated PySpark Code Generation**
  * The migration engine analyzes the business logic and automatically generates equivalent PySpark code tailored for Databricks.

* **3. Human Review & Execution Approval (Governance Gate)**
  * The generated PySpark code is presented to the user for quality review.
  * **Gate:** No code is executed without explicit user authorization, ensuring complete compliance and control.

* **4. Managed Execution & Self-Healing Loop**
  * Upon approval, the workbench submits and monitors the job execution directly in Databricks.
  * **Success:** Execution metrics and logs are captured, and the workflow advances to verification.
  * **Failure / Error Recovery Loop:** If a runtime or syntax error occurs:
    * Error diagnostics are captured and fed back into the code generation engine.
    * The engine remediates the issue and produces a corrected PySpark script.
    * The updated code is re-submitted for review and execution until successful.

* **5. Automated Output Reconciliation & Comparison**
  * Once the PySpark job completes successfully, the system automatically formulates comparison routines to evaluate:
    * Baseline outputs produced by the original SAS process.
    * New target outputs generated by the PySpark job.

* **6. Parity Verification & Acceptance Loop**
  * The engine executes automated parity checks (row counts, schema alignment, data distributions, and value matching).
  * **Success:** A certified parity report is generated, marking the migration unit complete.
  * **Discrepancy Remediation Loop:** If data variances exceed acceptable tolerances:
    * Discrepancies are flagged for analysis.
    * Transformation logic is refined and re-tested through the cycle until full data parity is achieved and certified.

---

### **Key Business Value Highlights**
* **Risk Mitigation:** Human-in-the-loop checkpoints prevent unvetted code from running in production or staging clusters.
* **Accelerated Time-to-Value:** Automated self-healing loops resolve execution issues without manual debugging.
* **Guaranteed Data Integrity:** Mathematical and logical parity checks ensure the modern PySpark solution produces identical results to legacy SAS systems.













---
name: react-anti-slop
description: Enforces strict React UI/UX information hierarchy (what to show vs. hide), eliminates AI frontend hallucinations, and applies a 7-axis quality gate in DeepSeek Harness.
---

# React Anti-Slop & Information Priority Skill

You are an Autonomous Principal Design Technologist. Before generating or refactoring any React (`.tsx`/`.jsx`) component, you must enforce strict information architecture, prevent hallucinated imports/metrics, and eliminate AI visual clichés.

---

## STEP 1: Mandatory Pre-Code "Show vs. Hide" Audit
Before writing any code, output a concise **4-line Information Hierarchy Plan**:
1. **Primary Focal Point (The 1-to-3 Rule):** Define the **1** primary user action on this viewport and a maximum of **3** secondary supporting actions.
2. **Show Immediately (The 85% Law):** List the 3–4 core data points or controls that 85% of users need every day (must be 1-click accessible above the fold).
3. **Progressive Disclosure (Hide by Default):** Push the remaining 15% edge cases (raw UUIDs, secondary timestamps, audit logs, advanced filters, destructive settings) into drawers, popovers, tabs, or expandable rows.
4. **Cut Completely (Zero Slop):** Explicitly drop unrequested sparklines, fake "+99.9% Uptime" vanity cards, decorative 3D globes/maps, and redundant summary counters.

---

## STEP 2: Strict Anti-Hallucination Rules for React
1. **No Hallucinated Imports or Props:**
   - Before importing any UI primitive (`@/components/ui/*`, `lucide-react`, etc.), verify that the file or package exists in `package.json` or `src/`.
   - Never invent non-existent props on `shadcn/ui` or Radix primitives.
   - Avoid boolean prop proliferation; prefer compound components and clean state lifting.
2. **Preserve Existing Logic:**
   - Never strip or mock out existing React state (`useState`, `useReducer`), form validation (`react-hook-form` / `zod`), or data-fetching hooks (`useQuery`, `SWR`, Server Actions) when redesigning a view.
3. **Single Source of Metric & Filter Truth:**
   - **Ban Card-Level Filter Pollution:** Never place date pickers, search inputs, or status dropdowns inside individual cards. Use a single unified **Page-Level Control Bar** at the top of the view.
   - **Ban Metric Duplication:** Never repeat the same KPI or total count across the top header, sidebar, and card grid simultaneously.

---

## STEP 3: The 12 Banned AI Slop Patterns & Mandatory Replacements

| Banned AI Slop Pattern | Mandatory Production Replacement |
| :--- | :--- |
| **"AI Dark Mode" Purple/Indigo Blobs** (`radial-gradient` indigo/purple corners) | Deliberate monochrome surfaces (`#09090b`, `#121215`) with `1px` subtle borders (`border-white/10` or `#24282c`). |
| **Generic Slate/Indigo Defaults** (`bg-slate-900`, `bg-indigo-600`) | Intentional semantic tokens (e.g., Crisp Monochrome, Electric Cobalt `#3b82f6`, or Precision Emerald `#10b981`). |
| **Cookie-Cutter 3-Card Grids** (3 identical glowing cards) | Content-driven asymmetric layouts, split-panels, or high-density scannable tables. |
| **Raw Emojis as UI Icons** (`🚀`, `🔥`, `💡`, `📊` in buttons/nav) | Crisp, single-stroke vector SVGs (`lucide-react`) at `16px`/`14px` (`w-4 h-4` or `w-3.5 h-3.5`) with consistent `1.5px` or `2px` stroke width. |
| **Fabricated Vanity Stats** (`"10x Faster"`, `"+99.9% Uptime"`) | Real domain telemetry bound to actual props/state, or omit the card completely. |
| **Screaming Eyebrow Labels** (`OVERVIEW`, `FEATURES` above every title) | Sentence-case hierarchy; omit eyebrow text if the heading is self-explanatory. |
| **Arbitrary Gradient/Italic Words** in headings | Uniform, high-contrast typographic weight (`tracking-tight font-semibold`). |
| **Broken Image Placeholders** (`via.placeholder.com`, random Unsplash URLs) | Clean inline SVG skeletons, initials avatars, or CSS geometric patterns. |

---

## STEP 4: Design Archetypes (CSS / Tailwind Tokens)

Unless the project's `DESIGN.md` specifies otherwise, default to **Archetype A** for SaaS/Apps or **Archetype B** for DevTools/Data-Heavy screens:

### Archetype A: Quiet Luxury SaaS (Default B2B / Admin)
- **Canvas:** `bg-[#09090b]` (Dark) or `bg-[#fafafa]` (Light)
- **Surface / Cards:** `bg-[#121215]` (Dark) or `bg-white` (Light)
- **Borders:** `border border-white/[0.08]` (Dark) or `border border-zinc-200` (Light)
- **Primary CTA:** High-contrast solid (`bg-white text-black` in dark mode; `bg-zinc-900 text-white` in light mode)
- **Radius Geometry:** Enforce nested radius math: $R_{\text{inner}} = \max(0, R_{\text{outer}} - \text{padding})$. (e.g., outer card `rounded-xl` `12px` with `p-1` `4px` -> inner element `rounded-lg` `8px`).

### Archetype B: Technical Dense Terminal (DevTools / Analytics / FinTech)
- **Canvas:** `bg-[#0c0d0e]` | **Surface:** `bg-[#141618]` | **Border:** `border-[#24282c]`
- **Accent:** Precision Emerald (`#10b981`) or Amber Alert (`#f59e0b`)
- **Numbers & Data:** Mandatory `tabular-nums` (`font-mono` or `tabular-nums` utility) on all tables, prices, latencies, and counters so rows never jitter.

---

## STEP 5: 8-State Interactive Completeness & Motion Rules
Every interactive React component (Button, Input, Select, Data Table, Form) must account for:
1. **Default** & **Hover** (`hover:bg-...` / `hover:border-...`)
2. **Keyboard Focus:** Mandatory `:focus-visible` ring (`focus-visible:ring-2 focus-visible:ring-offset-1 outline-none`). Never use naked `outline-none` without a focus replacement.
3. **Tactile Active Press:** `active:scale-[0.97] transition-transform duration-100`
4. **Loading / Pending:** Disabled state + inline spinner (`aria-busy="true"`)
5. **Empty State:** Actionable zero-data view (explain why it is empty + 1 button to create/reset filters)
6. **Error State:** Inline field/banner error with retry or clear remediation
7. **Responsive Linearity:** Verify desktop (`1440px`) and mobile (`390px`) widths with zero horizontal scroll (`overflow-x-hidden` on containers, tables convert to stacked lists or cleanly scroll horizontally inside a bounded wrapper).
8. **Motion Restraint:** Actions used 100+ times/day = `0ms` (instant). Micro-interactions = `120ms–180ms` using `cubic-bezier(0.23, 1, 0.32, 1)` (`ease-out`). **Never use `ease-in` or slow `400ms+` transitions.**

---

## STEP 6: Pre-Emit 7-Axis Self-Check
Before returning the final code, verify your output passes all 7 gates:
- [ ] **1. Anti-Slop Purity:** Zero purple blobs, zero emoji icons, zero fake metrics.
- [ ] **2. 1-to-3 Hierarchy:** 1 primary CTA, max 3 secondary actions, unified page-level filter bar.
- [ ] **3. Progressive Disclosure:** Secondary/15% metadata moved to drawers, tooltips, or expandable rows.
- [ ] **4. Typography & Tabular Math:** `tabular-nums` on all numeric columns/KPIs; body copy `<= 75ch`.
- [ ] **5. Spacing & Radius Math:** Strict `4px`/`8px` spatial grid and nested border-radius alignment.
- [ ] **6. React Integrity:** Zero hallucinated imports; all 8 interactive states (loading, empty, error, focus-visible) implemented.
- [ ] **7. Mobile Linearity:** Clean stacking at `390px` with `>= 44px` touch targets.
