# Confluence Section-Level Patch Engine — POC

## 1. Objective

Build a working Proof of Concept for safely modifying an existing Confluence Specification page with AI/automation **without regenerating or damaging the rest of the document**.

The core requirement is:

> If a Confluence Specification contains 10 sections and the user asks to modify only Section 6, the system must modify only Section 6. Sections 1–5 and 7–10 must remain byte-for-byte unchanged whenever technically possible.

The POC must specifically prove that existing:

* images
* attachments
* Confluence links
* external links
* tables
* macros
* formatting
* unknown Confluence-specific XML nodes

are preserved when they are outside the target section.

Do NOT solve this by converting the entire page to Markdown and generating the entire page again.

---

# 2. Problem

A Confluence page may contain complex Confluence Storage Format such as:

```xml
<h1>Specification</h1>

<h2>Section 1</h2>
...
<h2>Section 2</h2>
...
<h2>Section 3</h2>
...
<h2>Section 4</h2>
...
<h2>Section 5</h2>
...

<h2>Section 6</h2>
...
<ac:image>
    <ri:attachment ri:filename="architecture.png"/>
</ac:image>
...
<ac:structured-macro ... />
...

<h2>Section 7</h2>
...
<h2>Section 8</h2>
...
<h2>Section 9</h2>
...
<h2>Section 10</h2>
...
```

A normal GET → modify HTML → PUT approach can unintentionally alter or destroy:

* Confluence image references
* attachment references
* macro structures
* links
* formatting
* namespaces
* Confluence-specific attributes

Therefore, the POC must use **targeted patching**, not full-document regeneration.

---

# 3. Core Architecture

Implement this pipeline:

```text
Confluence
    │
    ▼
Get Original Page
    │
    ▼
Raw Storage Representation
    │
    ▼
Section Indexer
    │
    ▼
Identify Target Section
    │
    ▼
AI / Mock AI produces Change Set
    │
    ▼
Section-Level Patch Engine
    │
    ▼
Patched Raw Document
    │
    ▼
Validation / Diff
    │
    ▼
Optional Confluence Update
```

The important principle is:

> The original Confluence document is the source of truth. AI produces a change, not a replacement document.

---

# 4. POC Scope

Do NOT build a full production system.

Build only enough functionality to prove the concept.

The POC should support:

1. Reading a Confluence page.
2. Obtaining its raw `body.storage.value`.
3. Detecting sections using headings.
4. Creating a section index.
5. Selecting one target section.
6. Producing a mock AI change for that section.
7. Replacing only that section.
8. Comparing original and patched content.
9. Validating that all non-target sections remain unchanged.
10. Validating preservation of attachments, images, links and macros.
11. Optionally performing an actual Confluence update behind an explicit `--apply` flag.

The default behavior MUST NOT update Confluence.

---

# 5. Technology

Use:

* Node.js
* TypeScript
* REST API for Confluence
* `@xmldom/xmldom`
* `xpath`

Do not introduce Docker.

Keep the project simple enough to run locally on a MacBook.

Suggested structure:

```text
confluence-section-patch-poc/
│
├── src/
│   ├── confluence/
│   │   ├── client.ts
│   │   └── reader.ts
│   │
│   ├── parser/
│   │   └── section-indexer.ts
│   │
│   ├── patch/
│   │   └── section-patcher.ts
│   │
│   ├── validation/
│   │   ├── diff.ts
│   │   ├── structure.ts
│   │   └── assets.ts
│   │
│   ├── ai/
│   │   └── mock-ai.ts
│   │
│   └── index.ts
│
├── fixtures/
│   └── sample-spec.xml
│
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

---

# 6. Confluence Configuration

Support environment variables:

```text
CONFLUENCE_BASE_URL=
CONFLUENCE_EMAIL=
CONFLUENCE_API_TOKEN=
CONFLUENCE_PAGE_ID=
```

Do not hardcode credentials.

The POC must also work completely offline using:

```text
fixtures/sample-spec.xml
```

This allows the patch engine to be tested without touching a real Confluence page.

---

# 7. Sample Document

Create a realistic fixture containing 10 sections.

Example:

```xml
<h1>Product Specification</h1>

<h2>Section 1 - Overview</h2>
<p>Overview content.</p>

<h2>Section 2 - Business Context</h2>
<p>Business context.</p>

<h2>Section 3 - User Journey</h2>
<p>User journey.</p>

<h2>Section 4 - Architecture</h2>
<p>Architecture.</p>
<ac:image>
    <ri:attachment ri:filename="architecture.png"/>
</ac:image>

<h2>Section 5 - Security</h2>
<p>Security requirements.</p>

<h2>Section 6 - Functional Requirements</h2>
<p>Users can login using SSO.</p>
<ac:image>
    <ri:attachment ri:filename="login-flow.png"/>
</ac:image>
<p>See <a href="https://example.com/reference">external reference</a>.</p>
<ac:structured-macro ac:name="code">
    ...
</ac:structured-macro>

<h2>Section 7 - API Specification</h2>
<p>API details.</p>

<h2>Section 8 - Data Model</h2>
<p>Data model.</p>

<h2>Section 9 - Testing</h2>
<p>Testing requirements.</p>

<h2>Section 10 - References</h2>
<p>References.</p>
```

Include enough Confluence-specific structures to make the preservation test meaningful.

---

# 8. Section Indexer

Implement:

```ts
indexSections(rawContent)
```

It should identify sections based on headings.

For the POC, assume:

```text
<h2> = top-level specification section
```

A section begins at its `<h2>` and ends immediately before the next `<h2>`.

Return something similar to:

```json
{
  "sections": [
    {
      "id": "section-1",
      "title": "Section 1 - Overview",
      "start": 0,
      "end": 120
    },
    {
      "id": "section-6",
      "title": "Section 6 - Functional Requirements",
      "start": 950,
      "end": 1600
    }
  ]
}
```

Do not depend only on the visible title as the permanent identity.

For this POC, generate a deterministic section ID such as:

```text
section-6
```

Later this can evolve into stable semantic IDs.

---

# 9. Change Set

Do not let the AI return an entire document.

Define a Change Set:

```ts
interface ChangeSet {
  pageId: string;
  baseVersion?: number;

  changes: Change[];
}

interface Change {
  operation: "replace-section" | "insert-after-section" | "delete-section";
  targetSectionId: string;
  content?: string;
}
```

Example:

```json
{
  "pageId": "12345",
  "baseVersion": 37,
  "changes": [
    {
      "operation": "replace-section",
      "targetSectionId": "section-6",
      "content": "<h2>Section 6 - Functional Requirements</h2><p>Users can login using SSO and MFA.</p>"
    }
  ]
}
```

The AI must never return Sections 1–5 or 7–10.

---

# 10. Mock AI

Do not require a real LLM for the first POC.

Create:

```ts
generateMockChangeSet()
```

It should simulate:

User request:

```text
Add MFA support to Section 6.
```

Output:

```json
{
  "operation": "replace-section",
  "targetSectionId": "section-6",
  "content": "..."
}
```

The purpose of the POC is to validate the document patching mechanism, not LLM quality.

---

# 11. Patch Engine

Implement:

```ts
applyPatch(
  originalContent: string,
  changeSet: ChangeSet
): string
```

For:

```text
replace-section
```

the algorithm should be:

```text
original
   │
   ├── section 1 ───────── preserve
   ├── section 2 ───────── preserve
   ├── section 3 ───────── preserve
   ├── section 4 ───────── preserve
   ├── section 5 ───────── preserve
   ├── section 6 ───────── replace
   ├── section 7 ───────── preserve
   ├── section 8 ───────── preserve
   ├── section 9 ───────── preserve
   └── section 10 ──────── preserve
```

Prefer a source-preserving approach where the original text outside the target range is reused directly.

Conceptually:

```ts
patched =
    original.slice(0, target.start)
    + newSection
    + original.slice(target.end);
```

This is preferred over serializing the entire XML document again.

The POC must clearly demonstrate this behavior.

---

# 12. Important Preservation Rule

The system MUST follow:

> NEVER regenerate content outside the requested patch range.

For example:

```text
Section 1 = unchanged
Section 2 = unchanged
Section 3 = unchanged
Section 4 = unchanged
Section 5 = unchanged
Section 6 = changed
Section 7 = unchanged
Section 8 = unchanged
Section 9 = unchanged
Section 10 = unchanged
```

Unknown Confluence XML nodes outside the target section must be treated as immutable.

Do not parse and regenerate them unnecessarily.

---

# 13. Validation

This is the most important part of the POC.

Implement validation before allowing an update.

At minimum:

### Section validation

Calculate hashes of every section before and after.

Example:

```text
Section 1   SAME ✓
Section 2   SAME ✓
Section 3   SAME ✓
Section 4   SAME ✓
Section 5   SAME ✓
Section 6   CHANGED ✓
Section 7   SAME ✓
Section 8   SAME ✓
Section 9   SAME ✓
Section 10  SAME ✓
```

If any non-target section changes:

```text
VALIDATION FAILED
DO NOT UPDATE
```

---

# 14. Asset Validation

Extract and compare:

### Images

Count:

```text
<ac:image>
```

and attachment references:

```text
<ri:attachment ri:filename="...">
```

Expected:

```text
Images before: 2
Images after: 2
```

If an image outside the target section changes:

```text
FAIL
```

### Attachments

Extract:

```text
ri:filename
```

Compare before and after.

Expected:

```text
architecture.png SAME
login-flow.png SAME
```

### Links

Compare:

```text
href
ri:page
ri:content-title
```

Expected non-target links remain unchanged.

### Macros

Count and compare:

```text
ac:structured-macro
```

Anything outside the target section must remain unchanged.

---

# 15. Diff Output

Produce a human-readable diff.

Example:

```text
========================================
CONFLUENCE PATCH VALIDATION
========================================

Target:
  section-6

Sections:
  section-1     UNCHANGED ✓
  section-2     UNCHANGED ✓
  section-3     UNCHANGED ✓
  section-4     UNCHANGED ✓
  section-5     UNCHANGED ✓
  section-6     MODIFIED  ✓
  section-7     UNCHANGED ✓
  section-8     UNCHANGED ✓
  section-9     UNCHANGED ✓
  section-10    UNCHANGED ✓

Assets:
  Images        PASS ✓
  Attachments   PASS ✓
  Links         PASS ✓
  Macros        PASS ✓

========================================
RESULT: SAFE TO APPLY ✓
========================================
```

If validation fails:

```text
========================================
RESULT: BLOCKED ✗
========================================

Reason:
Section 7 changed unexpectedly.

Confluence update was NOT performed.
```

---

# 16. Confluence Update

Only update Confluence when explicitly requested:

```bash
npm run poc -- --apply
```

Default:

```bash
npm run poc
```

must be dry-run only.

The update flow should be:

```text
GET page
   ↓
capture original version
   ↓
create ChangeSet
   ↓
apply patch locally
   ↓
validate
   ↓
if validation PASS
   ↓
check current version
   ↓
PUT updated page
```

If the current Confluence version differs from the ChangeSet's `baseVersion`:

```text
CONFLICT
```

and do not overwrite the page.

---

# 17. Snapshot Before Update

Before an actual update, save:

```text
snapshot/
  page-{pageId}/
    version-{version}/
      original.xml
      patched.xml
      changeset.json
      validation.json
```

This is for debugging and rollback analysis.

Do not implement full production persistence yet.

Local files are sufficient for the POC.

---

# 18. Do NOT Implement Yet

Avoid scope creep.

Do NOT build:

* full AI agent
* production authentication
* database
* UI
* MCP server
* multi-user system
* full Confluence editor
* Markdown round-trip
* complete Confluence Storage parser
* automatic attachment upload
* automatic conflict resolution

The POC is specifically about proving:

> Can we safely modify exactly one section of an existing Confluence page while preserving everything else?

---

# 19. Deliverables

Provide:

### 1. Working TypeScript project

It must run locally.

### 2. Sample fixture

A realistic Confluence Storage Format document with 10 sections and assets/macros.

### 3. Section indexer

Show how the system identifies Section 6.

### 4. Patch engine

Show how only Section 6 is replaced.

### 5. Validation engine

Show that Sections 1–5 and 7–10 are unchanged.

### 6. Diff report

Clearly demonstrate the result.

### 7. Optional Confluence integration

Read a real page and optionally update it with `--apply`.

### 8. README

Explain:

* architecture
* setup
* environment variables
* how section detection works
* how patching works
* how validation works
* how to run dry-run
* how to run real update
* known limitations
* risks for production

---

# 20. Success Criteria

The POC is successful only if all of these are true:

```text
[PASS] Can read original Confluence content

[PASS] Can identify Section 6

[PASS] Can generate a ChangeSet targeting only Section 6

[PASS] Can replace only Section 6

[PASS] Section 1 unchanged

[PASS] Section 2 unchanged

[PASS] Section 3 unchanged

[PASS] Section 4 unchanged

[PASS] Section 5 unchanged

[PASS] Section 7 unchanged

[PASS] Section 8 unchanged

[PASS] Section 9 unchanged

[PASS] Section 10 unchanged

[PASS] Images preserved

[PASS] Attachments preserved

[PASS] Links preserved

[PASS] Macros preserved

[PASS] Unknown XML outside target preserved

[PASS] Validation blocks unsafe updates

[PASS] Default mode never modifies Confluence

[PASS] Actual update only happens with explicit --apply
```

---

# 21. Important Design Principle

The implementation must demonstrate this principle:

```text
AI does NOT edit the Confluence document.

AI proposes a ChangeSet.

Patch Engine edits the original document.

Validator decides whether the result is safe.

Confluence receives the result only after validation passes.
```

The canonical flow is:

```text
Confluence
    ↓
Original Raw Document
    ↓
Section Index
    ↓
AI
    ↓
ChangeSet
    ↓
Targeted Patch
    ↓
Validation
    ↓
Confluence
```

Do NOT implement:

```text
Confluence
    ↓
Markdown
    ↓
AI
    ↓
New Markdown
    ↓
Entire New Confluence Page
```

because that defeats the main objective of this POC.

---

# 22. Future Direction

After the basic POC works, evaluate these as separate experiments:

1. Confluence `atlas_doc_format` / ADF versus `storage`.
2. Confluence Content Body Conversion API.
3. Stable section identity.
4. Section metadata / content properties.
5. Nested sections.
6. Partial edits inside a section.
7. Attachment-aware patching.
8. MCP interface:

```text
spec.get()
spec.get_section()
spec.propose_change()
spec.validate_change()
spec.apply_change()
```

1. Audit log.
2. Version conflict detection and patch rebasing.

Do not implement these until the basic Section-Level Patch POC has proven that a single-section mutation can be performed safely.
