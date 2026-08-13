# Confluence Section-Level Patch Toolkit — Full Specification

> เอกสารนี้เขียนขึ้นเพื่อให้ AI agent อีกตัวอ่านและเข้าใจ context ทั้งหมด แล้วสามารถพัฒนาต่อได้โดยไม่ต้องถามซ้ำ

---

## 1. Background & Story

### ปัญหาที่เกิดขึ้น

ทีมมี custom AI agent (GitHub Copilot agent/skill/hook บน VS Code) ที่ช่วย **draft specification documents** โดย flow ปกติคือ:

```text
1. มี Story/Task ใหม่
2. AI agent สร้าง spec draft เป็น Markdown file
3. Publish MD ขึ้น Confluence → Confluence แปลง MD เป็น storage format อัตโนมัติ
4. คนในทีม (dev, BA, architect) เข้าไปทำต่อจนเสร็จ
5. คนเพิ่มสิ่งที่ AI สร้างไม่ได้:
   - macros (expand, panel, code, status, info/note/warning)
   - photos & diagrams (drawio, gliffy)
   - JSON Swagger / YAML
   - Request/Response examples
   - JIRA issue links
   - Table of Contents
   - Page layouts
```

**ครั้งแรกง่าย** — AI draft → คนทำต่อ

**ครั้งที่ 2+ คือปัญหา** — เมื่อมี Story ใหม่, Task ใหม่, หรือ Production issue ที่ต้อง update spec เดิม:

```text
❌ ปัญหา 1: ดึง page กลับมาผ่าน MCP → ได้ Markdown ไม่ใช่ format จริง
            macros, diagrams, layouts ถูก strip ออกหมด

❌ ปัญหา 2: ส่ง page ทั้งก้อนให้ AI → เปลือง token มากๆ
            (spec จริงอาจยาว 10,000-100,000+ tokens)

❌ ปัญหา 3: ให้ AI แก้แล้วเขียนกลับทั้ง page → macros เดิมหาย
            เพราะ MCP แปลงเป็น MD ทั้งขาเข้าและขาออก

❌ ปัญหา 4: ให้ AI อ่าน raw Confluence XML → AI เห็น syntax แปลกๆ
            ที่ไม่ใช่ MD ทำให้สับสนและเปลือง token
```

### สิ่งที่ต้องการ

**ชุดเครื่องมือ (toolkit)** ที่ช่วยให้ AI agent:

1. **เห็นโครงสร้างเอกสาร** (section map) — ไม่ต้องเห็นเนื้อหาทั้งหมด → ประหยัด token
2. **รู้ว่า change นี้กระทบ section ไหน** → ดึงมาแค่ section ที่ต้องแก้
3. **เขียน section ใหม่** ในรูปแบบที่ AI เข้าใจ (ไม่ใช่ raw XML)
4. **Tools แปลงกลับ** เป็น Confluence Storage Format อัตโนมัติ
5. **ใส่กลับไปแทน section เดิม** โดยไม่แตะ sections อื่น
6. **Validate** ว่าไม่มีอะไรพัง ก่อนส่ง dev review

---

## 2. Constraints & Decisions ที่ตัดสินแล้ว

| เรื่อง | Decision | เหตุผล |
|--------|----------|--------|
| Platform | **Confluence Cloud** | ระบบของบริษัท |
| MCP Server | **Atlassian Rovo MCP** (official) | Policy ของบริษัท |
| Agent Framework | **GitHub Copilot** agent/skill/hook บน VS Code | Policy ของบริษัท |
| CLI Language | **Python** | Scripts เดิมทั้งหมดเป็น Python |
| REST API Read | **มี API token แล้ว** | ใช้ได้เลย |
| REST API Write | **ยังไม่มี ต้องขอ permission** | จะขอภายหลัง |
| Spec Structure | **ไม่ตายตัว** — แต่ละ spec มีจำนวนและชื่อ section ต่างกัน | Section detection ต้อง dynamic |
| AI Interaction Format | **Hybrid (Option D)** — annotated view ที่ AI อ่านง่าย แต่แปลงกลับเป็น XML ได้ | Balance ระหว่าง readability กับ accuracy |
| เอกสาร | **ไทยผสมอังกฤษ** | ตามที่ทีมใช้งาน |

---

## 3. MCP Limitation — ปัญหาที่ต้องรู้

### Atlassian Rovo MCP ทำอะไรได้/ไม่ได้

| ความสามารถ | ใช้ได้ | หมายเหตุ |
|------------|-------|---------|
| `searchConfluenceUsingCql` | ✅ | ค้นหา page ด้วย CQL |
| `getConfluencePage` | ✅ แต่... | **ได้ Markdown เท่านั้น** — macros ถูก strip |
| `getConfluencePageDescendants` | ✅ | ดู child pages |
| `createConfluencePage` | ✅ | สร้าง page ใหม่ (รับ MD) |
| `updateConfluencePage` | ✅ แต่... | **รับ Markdown เท่านั้น** — macros เดิมจะหาย! |
| `createConfluenceFooterComment` | ✅ | เพิ่ม comment |
| อ่าน Storage Format (XML) | ❌ | MCP แปลงเป็น MD อัตโนมัติ |
| เขียน Storage Format (XML) | ❌ | MCP แปลง MD → storage อัตโนมัติ |

### ผลกระทบ

```text
ถ้าใช้ MCP ทั้ง read + write กับ page ที่มี macros:

  อ่าน: Confluence Page (XML with macros)
           → MCP แปลง → Markdown (macros หาย)

  เขียน: Markdown (จาก AI)
           → MCP แปลง → Confluence Page (macros เดิมถูกแทนที่)

  ผลลัพธ์: macros, diagrams, layouts, code blocks
           ที่คนเพิ่มเข้าไปจะถูกลบทิ้งหมด!
```

> [!CAUTION]
> **ห้ามใช้ `updateConfluencePage` ของ MCP กับ page ที่มี macros**
> จะทำลาย content ที่ซับซ้อนทั้งหมด

### ทางออก: ต้องใช้ REST API สำหรับ read/write storage format

```text
READ (มีแล้ว):
  GET /wiki/api/v2/pages/{id}?body-format=storage
  → ได้ raw storage format (XML) ที่มี macros ครบ

WRITE (ต้องขอ permission):
  PUT /wiki/api/v2/pages/{id}
  body: {
    "id": "12345",
    "status": "current",
    "title": "Page Title",
    "body": {
      "representation": "storage",
      "value": "<h2>...</h2><p>...</p><ac:structured-macro>...</ac:structured-macro>"
    },
    "version": {
      "number": 43,
      "message": "Updated by AI agent - TASK-123"
    }
  }
```

---

## 4. Confluence Storage Format — Technical Reference

### 4.1 ภาพรวม

Confluence เก็บเนื้อหาใน format ชื่อ **Storage Format** ซึ่งเป็น **XHTML-based XML** ที่มี custom namespaces ของ Atlassian

```xml
<!-- ตัวอย่าง storage format จริง -->
<h2>Functional Requirements</h2>
<p>Users can login using SSO.</p>
<ac:image>
    <ri:attachment ri:filename="login-flow.png" ri:version-at-save="1"/>
</ac:image>
<p>See <a href="https://example.com">external reference</a>.</p>
<ac:structured-macro ac:name="code">
    <ac:parameter ac:name="language">java</ac:parameter>
    <ac:plain-text-body><![CDATA[public void login() { ... }]]></ac:plain-text-body>
</ac:structured-macro>
```

### 4.2 Namespace Hierarchy

```text
ac:  (Atlassian Confluence)
├── ac:structured-macro          ← macro container
│   ├── ac:parameter             ← macro parameter (ac:name="key")
│   ├── ac:rich-text-body        ← rich text body (อาจมี headings, images, tables ข้างใน)
│   └── ac:plain-text-body       ← plain text body (ใช้กับ code block, wrapped ใน CDATA)
│
├── ac:image                     ← image container
│   └── ri:attachment            ← attachment reference (ri:filename="...")
│       └── ri:page              ← (optional) cross-page reference
│
├── ac:link                      ← Confluence internal link
│   ├── ri:page                  ← target page (ri:content-title="...")
│   ├── ri:attachment            ← link to attachment
│   ├── ri:user                  ← link to user (ri:userkey="...")
│   ├── ri:url                   ← external URL (ri:value="...")
│   ├── ac:plain-text-link-body  ← link text (CDATA)
│   └── ac:link-body             ← rich link body
│
├── ac:layout                    ← page layout container
│   └── ac:layout-section        ← layout row (ac:type="two_equal" etc.)
│       └── ac:layout-cell       ← layout column
│
├── ac:emoticon                  ← emoji (ac:name="smile" etc.)
├── ac:inline-comment-marker     ← inline comments (ac:ref="uuid")
├── ac:task-list                 ← task/checkbox lists
│   └── ac:task                  ← individual task item
└── ac:placeholder               ← placeholder text

ri:  (Resource Identifier)
├── ri:attachment                ← file reference (ri:filename="...")
├── ri:page                      ← page reference (ri:content-title="...", ri:space-key="...")
├── ri:space                     ← space reference
├── ri:user                      ← user reference (ri:userkey="...")
├── ri:url                       ← URL reference (ri:value="...")
└── ri:content-entity            ← generic content reference
```

### 4.3 Common Macros ในเอกสาร Spec

| Macro Name | ใช้ทำอะไร | มี rich-text-body | AI แก้ได้ |
|------------|----------|-------------------|-----------|
| `code` | Code blocks (Java, JSON, YAML, etc.) | ❌ (plain-text-body + CDATA) | ✅ |
| `info` | Info callout box (สีน้ำเงิน) | ✅ | ✅ |
| `note` | Note callout box (สีเหลือง) | ✅ | ✅ |
| `warning` | Warning callout box (สีแดง) | ✅ | ✅ |
| `tip` | Tip callout box (สีเขียว) | ✅ | ✅ |
| `expand` | Collapsible/expandable section | ✅ | ✅ |
| `panel` | Visual panel with title | ✅ | ✅ |
| `status` | Colored status lozenge (e.g. "Done", "In Progress") | ❌ | ✅ |
| `toc` | Table of Contents | ❌ | ❌ preserve |
| `jira` | JIRA issue link/table | ❌ | ⚠️ แก้ key ได้ |
| `drawio` | Draw.io diagram | ❌ | ❌ preserve |
| `gliffy` | Gliffy diagram | ❌ | ❌ preserve |
| `chart` | Data chart | ✅ | ❌ preserve |
| `excerpt` | Reusable content excerpt | ✅ | ⚠️ |
| `include` | Include another page | ❌ | ❌ preserve |
| `children` | Child page listing | ❌ | ❌ preserve |
| `anchor` | Named anchor for linking | ❌ | ✅ |
| `details` | Page properties (key-value) | ✅ | ⚠️ |
| `multiexcerpt` | Named reusable excerpt | ✅ | ⚠️ |

### 4.4 Layout Structure

```xml
<ac:layout>
  <ac:layout-section ac:type="two_equal">
    <ac:layout-cell>
      <!-- content in left column -->
    </ac:layout-cell>
    <ac:layout-cell>
      <!-- content in right column -->
    </ac:layout-cell>
  </ac:layout-section>
</ac:layout>
```

Layout types: `single`, `two_equal`, `two_left_sidebar`, `two_right_sidebar`, `three_equal`, `three_with_sidebars`

### 4.5 XML Parsing Pitfalls — สิ่งที่ต้องระวัง

#### 4.5.1 Namespace Declaration

Storage format จาก REST API คือ **XML fragment** ไม่ใช่ well-formed XML ต้อง wrap ก่อน parse:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<root xmlns:ac="http://www.atlassian.com/storage/ac"
      xmlns:ri="http://www.atlassian.com/storage/ri"
      xmlns:at="http://www.atlassian.com/storage/at">
  <!-- paste storage format here -->
</root>
```

#### 4.5.2 XHTML Entities

Confluence ใช้ HTML entities ที่ XML parser ไม่รู้จัก:

```text
&nbsp;  → ต้องแปลงเป็น &#160; หรือ Unicode \u00A0
&ndash; → ต้องแปลงเป็น &#8211;
&mdash; → ต้องแปลงเป็น &#8212;
&copy;  → ต้องแปลงเป็น &#169;
&reg;   → ต้องแปลงเป็น &#174;
```

ต้อง pre-process ก่อน parse หรือใส่ entity definitions

#### 4.5.3 CDATA Blocks

Code blocks ใช้ CDATA:
```xml
<ac:plain-text-body><![CDATA[
public void login() {
    // code here
}
]]></ac:plain-text-body>
```

ต้องระวังไม่ให้ parser strip CDATA

#### 4.5.4 Whitespace Sensitivity

XML parser อาจเปลี่ยน:
- Self-closing tags: `<br/>` → `<br />`
- Attribute ordering
- Whitespace ระหว่าง tags
- Entity encoding

**นี่คือเหตุผลที่ต้องใช้ string slicing แทน XML re-serialization**

---

## 5. Solution Architecture

### 5.1 Overview: 3-Layer Approach

```text
┌─────────────────────────────────────────────────────────┐
│  Layer 1: MCP (Atlassian Rovo MCP)                      │
│  สถานะ: ใช้ได้เลย                                       │
│                                                         │
│  ✅ searchConfluenceUsingCql → หา page                   │
│  ✅ getConfluencePage → อ่าน MD overview                  │
│  ✅ getConfluencePageDescendants → ดู page tree           │
│  ✅ createConfluenceFooterComment → comment               │
│  ✅ createConfluencePage → สร้าง draft page               │
│                                                         │
│  ❌ ไม่ใช้สำหรับ: read/write storage format              │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 2: Local CLI Tools (Python scripts)              │
│  สถานะ: ต้องสร้าง ← นี่คือ deliverable หลัก              │
│                                                         │
│  🔧 spec-structure  → ดูโครงสร้าง sections               │
│  🔧 spec-section    → ดึง 1 section เป็น annotated view  │
│  🔧 spec-preview    → preview + validate patch           │
│  🔧 spec-apply      → apply patch จริง                   │
│                                                         │
│  ภายในใช้:                                               │
│  - XML parser (nesting-aware section detection)          │
│  - String slicing (byte-for-byte preservation)           │
│  - Annotated view converter (XML ↔ AI-friendly format)  │
│  - Validator (hash, assets, well-formedness)             │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Layer 3: Confluence REST API                           │
│  สถานะ: read ใช้ได้แล้ว / write ต้องขอ permission       │
│                                                         │
│  🔑 READ: GET /wiki/api/v2/pages/{id}?body-format=storage │
│  🔑 WRITE: PUT /wiki/api/v2/pages/{id}                    │
│            body.representation = "storage"                 │
└─────────────────────────────────────────────────────────┘
```

### 5.2 Data Flow (Full Pipeline)

```text
Story/Task/Prod Issue
        │
        ▼
┌── AI Agent (GitHub Copilot on VS Code) ──────────────────────────┐
│                                                                   │
│   Step 1: Discovery (MCP)                                         │
│   ├── searchConfluenceUsingCql → ได้ pageId                       │
│   └── getConfluencePage → MD overview (เพื่อเข้าใจ context)       │
│                                                                   │
│   Step 2: Structure Analysis (CLI Tool)                           │
│   └── $ spec-structure --page-id 12345                            │
│       → ได้ section map: JSON แสดง sections, metadata             │
│       → AI รู้ว่ามี sections อะไรบ้าง ต้องแก้ตรงไหน                │
│       → ใช้ ~200-500 tokens เท่านั้น                               │
│                                                                   │
│   Step 3: Section Extraction (CLI Tool)                           │
│   └── $ spec-section --page-id 12345 --section s6                 │
│       → ได้ annotated view ของ section 6                          │
│       → AI เห็น content ในรูปแบบที่อ่านง่าย                       │
│       → ใช้ ~500-3,000 tokens                                     │
│                                                                   │
│   Step 4: AI เขียน section ใหม่                                    │
│   └── AI เขียนใน annotated format เดียวกัน                        │
│       (แก้ text, เพิ่ม/ลบ content, คง [PRESERVED:] tags)          │
│                                                                   │
│   Step 5: Preview & Validate (CLI Tool)                           │
│   └── $ spec-preview --page-id 12345 --section s6 --input new.txt │
│       → ได้ diff report + validation result                       │
│       → ถ้า PASS → พร้อม apply                                    │
│       → ถ้า FAIL → AI แก้ไขและลองใหม่                             │
│                                                                   │
│   Step 6: Apply (CLI Tool) — ต้องมี write permission              │
│   └── $ spec-apply --page-id 12345 --section s6 --input new.txt   │
│       → snapshot ก่อน update                                      │
│       → version conflict check                                    │
│       → PUT ไป Confluence                                         │
│                                                                   │
│   Alternative Step 6 (ไม่มี write permission):                    │
│   └── MCP: createConfluenceFooterComment(pageId, diff_report)     │
│       หรือ createConfluencePage(draft page with proposed changes)  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## 6. Annotated View Format — Design Specification

### 6.1 Concept

"Annotated View" คือ format กลางระหว่าง **Confluence Storage Format (XML)** กับ **AI** ออกแบบมาเพื่อ:

1. AI อ่านเข้าใจง่าย (ใกล้เคียง Markdown)
2. ประหยัด token (ไม่มี verbose XML tags)
3. แปลงกลับเป็น Confluence Storage Format ได้ถูกต้อง
4. รักษา macros ที่ AI แก้ไม่ได้ (preserve original XML)

### 6.2 Format Rules

#### Text Content → Markdown

```xml
<!-- Confluence Storage Format -->
<p>Users can login using SSO.</p>
<p>Support multiple <strong>authentication</strong> methods.</p>
```

```markdown
<!-- Annotated View -->
Users can login using SSO.

Support multiple **authentication** methods.
```

#### Headings → Markdown Headings

```xml
<!-- Confluence Storage Format -->
<h3>Login Flow</h3>
```

```markdown
<!-- Annotated View -->
### Login Flow
```

> [!IMPORTANT]
> `<h2>` (section heading) จะไม่ปรากฎใน annotated view ของ section เดียว
> เพราะเราดึง section มาแล้ว — heading ของ section จะอยู่ใน metadata

#### Tables → Markdown Tables

```xml
<!-- Confluence Storage Format -->
<table>
  <tbody>
    <tr><th>Field</th><th>Type</th></tr>
    <tr><td>name</td><td>string</td></tr>
  </tbody>
</table>
```

```markdown
<!-- Annotated View -->
| Field | Type |
|-------|------|
| name | string |
```

#### Images → `[IMAGE: filename]`

```xml
<!-- Confluence Storage Format -->
<ac:image>
    <ri:attachment ri:filename="login-flow.png" ri:version-at-save="1"/>
</ac:image>
```

```text
<!-- Annotated View -->
[IMAGE: login-flow.png]
```

AI สามารถ: ลบ image ได้, ไม่สามารถเพิ่ม image ใหม่ได้ (ต้อง upload attachment แยก)

#### Links → Markdown Links

```xml
<!-- External link -->
<a href="https://example.com/docs">API Documentation</a>

<!-- Confluence internal link -->
<ac:link><ri:page ri:content-title="Other Page"/></ac:link>
```

```text
<!-- Annotated View -->
[API Documentation](https://example.com/docs)
[CONFLUENCE_LINK: page="Other Page"]
```

#### Code Blocks → Fenced Code Blocks with Tags

```xml
<!-- Confluence Storage Format -->
<ac:structured-macro ac:name="code">
    <ac:parameter ac:name="language">java</ac:parameter>
    <ac:parameter ac:name="title">LoginService.java</ac:parameter>
    <ac:plain-text-body><![CDATA[public void login() {
    ssoService.authenticate(username);
}]]></ac:plain-text-body>
</ac:structured-macro>
```

~~~text
<!-- Annotated View -->
[CODE_BLOCK: language=java, title="LoginService.java"]
```java
public void login() {
    ssoService.authenticate(username);
}
```
[/CODE_BLOCK]
~~~

#### Expand Macros → `[EXPAND]...[/EXPAND]`

```xml
<!-- Confluence Storage Format -->
<ac:structured-macro ac:name="expand">
    <ac:parameter ac:name="title">SSO Configuration Details</ac:parameter>
    <ac:rich-text-body>
        <p>Configure SSO provider in application.yml</p>
    </ac:rich-text-body>
</ac:structured-macro>
```

```text
<!-- Annotated View -->
[EXPAND: title="SSO Configuration Details"]
Configure SSO provider in application.yml
[/EXPAND]
```

#### Info/Note/Warning/Tip → `[INFO]...[/INFO]` etc.

```xml
<!-- Confluence Storage Format -->
<ac:structured-macro ac:name="warning">
    <ac:rich-text-body>
        <p>This endpoint requires admin access.</p>
    </ac:rich-text-body>
</ac:structured-macro>
```

```text
<!-- Annotated View -->
[WARNING]
This endpoint requires admin access.
[/WARNING]
```

#### Panel → `[PANEL]...[/PANEL]`

```xml
<!-- Confluence Storage Format -->
<ac:structured-macro ac:name="panel">
    <ac:parameter ac:name="title">Important Notes</ac:parameter>
    <ac:rich-text-body>
        <p>Panel content here.</p>
    </ac:rich-text-body>
</ac:structured-macro>
```

```text
<!-- Annotated View -->
[PANEL: title="Important Notes"]
Panel content here.
[/PANEL]
```

#### Status Lozenge → `[STATUS: ...]`

```xml
<!-- Confluence Storage Format -->
<ac:structured-macro ac:name="status">
    <ac:parameter ac:name="colour">Green</ac:parameter>
    <ac:parameter ac:name="title">Completed</ac:parameter>
</ac:structured-macro>
```

```text
<!-- Annotated View -->
[STATUS: color=Green, text="Completed"]
```

#### JIRA → `[JIRA: ...]`

```xml
<!-- Confluence Storage Format -->
<ac:structured-macro ac:name="jira">
    <ac:parameter ac:name="key">PROJ-123</ac:parameter>
</ac:structured-macro>
```

```text
<!-- Annotated View -->
[JIRA: key=PROJ-123]
```

#### Preserved Elements → `[PRESERVED: ...]`

สำหรับ macros ที่ซับซ้อนเกินกว่า AI จะแก้ได้ (drawio, gliffy, chart, toc, include, layout):

```text
[PRESERVED:drawio:ref-001]
```

Tools จะเก็บ original XML ไว้ใน mapping file แยก และใส่กลับตรงเดิม byte-for-byte

> [!CAUTION]
> **กฎเหล็ก**: AI ต้องไม่ลบ, แก้ไข, หรือย้ายตำแหน่ง `[PRESERVED:...]` tags
> ถ้า AI ลบ → validator จะ BLOCK การ apply

### 6.3 Full Example

**Original Confluence Storage Format (Section 6):**

```xml
<h2>Section 6 - Functional Requirements</h2>
<p>Users can login using SSO.</p>
<ac:image>
    <ri:attachment ri:filename="login-flow.png" ri:version-at-save="1"/>
</ac:image>
<p>See <a href="https://example.com/reference">external reference</a>.</p>
<ac:structured-macro ac:name="code">
    <ac:parameter ac:name="language">java</ac:parameter>
    <ac:plain-text-body><![CDATA[public void login(String username) {
    ssoService.authenticate(username);
}]]></ac:plain-text-body>
</ac:structured-macro>
<ac:structured-macro ac:name="expand">
    <ac:parameter ac:name="title">SSO Configuration</ac:parameter>
    <ac:rich-text-body>
        <p>Configure SSO provider in application.yml:</p>
        <ul>
            <li>provider: okta</li>
            <li>clientId: xxx</li>
        </ul>
    </ac:rich-text-body>
</ac:structured-macro>
<ac:structured-macro ac:name="status">
    <ac:parameter ac:name="colour">Green</ac:parameter>
    <ac:parameter ac:name="title">Completed</ac:parameter>
</ac:structured-macro>
<ac:structured-macro ac:name="drawio">
    <ac:parameter ac:name="diagramName">login-sequence</ac:parameter>
</ac:structured-macro>
```

**Annotated View (ที่ AI เห็น):**

~~~text
Users can login using SSO.

[IMAGE: login-flow.png]

See [external reference](https://example.com/reference).

[CODE_BLOCK: language=java]
```java
public void login(String username) {
    ssoService.authenticate(username);
}
```
[/CODE_BLOCK]

[EXPAND: title="SSO Configuration"]
Configure SSO provider in application.yml:
- provider: okta
- clientId: xxx
[/EXPAND]

[STATUS: color=Green, text="Completed"]

[PRESERVED:drawio:ref-001]
~~~

**AI แก้เป็น:**

~~~text
Users can login using SSO and MFA.

[IMAGE: login-flow.png]

See [external reference](https://example.com/reference).

[CODE_BLOCK: language=java]
```java
public void login(String username) {
    ssoService.authenticate(username);
    mfaService.verify(username);
}
```
[/CODE_BLOCK]

[EXPAND: title="SSO & MFA Configuration"]
Configure SSO provider in application.yml:
- provider: okta
- clientId: xxx

Configure MFA in mfa-config.yml:
- provider: duo
- apiKey: xxx
[/EXPAND]

[STATUS: color=Yellow, text="In Progress"]

[PRESERVED:drawio:ref-001]
~~~

---

## 7. CLI Tool Specifications

### 7.1 Project Structure

```text
confluence-spec-tools/
│
├── src/
│   ├── cli/
│   │   ├── spec_structure.py      # Tool 1: show document structure
│   │   ├── spec_section.py        # Tool 2: extract section
│   │   ├── spec_preview.py        # Tool 3: preview + validate
│   │   └── spec_apply.py          # Tool 4: apply change
│   │
│   ├── core/
│   │   ├── confluence_client.py   # REST API client
│   │   ├── section_indexer.py     # Nesting-aware section detection
│   │   ├── annotated_view.py      # XML ↔ Annotated View converter
│   │   ├── patch_engine.py        # String-slicing patch engine
│   │   └── validator.py           # Validation engine
│   │
│   ├── models/
│   │   ├── section.py             # Section data model
│   │   ├── change_set.py          # ChangeSet data model
│   │   └── preserved_ref.py       # Preserved reference mapping
│   │
│   └── utils/
│       ├── xml_helpers.py         # Namespace wrapping, entity handling
│       ├── hash.py                # SHA-256 section hashing
│       └── config.py              # Environment config
│
├── fixtures/
│   ├── simple-spec.xml            # Basic 5-section spec
│   ├── complex-spec.xml           # 10-section with macros, images, layouts
│   ├── nested-macros.xml          # Macros containing <h2> inside
│   └── real-export.xml            # Real Confluence page export
│
├── tests/
│   ├── test_section_indexer.py
│   ├── test_annotated_view.py
│   ├── test_patch_engine.py
│   ├── test_validator.py
│   └── test_roundtrip.py          # XML → Annotated → XML roundtrip
│
├── snapshots/                     # Auto-saved before each apply
│
├── .env.example
├── pyproject.toml
└── README.md
```

### 7.2 Tool 1: `spec-structure`

```bash
$ spec-structure --page-id 12345
# หรือ
$ spec-structure --file fixtures/complex-spec.xml
```

**Output (JSON):**

```json
{
  "pageId": "12345",
  "title": "Payment Gateway Specification",
  "version": 42,
  "lastModified": "2025-01-15T10:30:00Z",
  "totalSections": 8,
  "sections": [
    {
      "id": "s1",
      "index": 1,
      "title": "Overview",
      "level": 2,
      "wordCount": 150,
      "charCount": 850,
      "elements": {
        "images": 0,
        "macros": 1,
        "tables": 0,
        "codeBlocks": 0,
        "links": 2
      },
      "macroTypes": ["toc"],
      "preservedCount": 1
    },
    {
      "id": "s6",
      "index": 6,
      "title": "Functional Requirements",
      "level": 2,
      "wordCount": 800,
      "charCount": 4500,
      "elements": {
        "images": 2,
        "macros": 5,
        "tables": 1,
        "codeBlocks": 2,
        "links": 3
      },
      "macroTypes": ["code", "expand", "status", "drawio"],
      "preservedCount": 1
    }
  ],
  "preamble": {
    "exists": true,
    "description": "Content before first h2 heading (e.g., page title, TOC)"
  }
}
```

**Token cost estimate**: ~200-500 tokens

### 7.3 Tool 2: `spec-section`

```bash
$ spec-section --page-id 12345 --section s6
# หรือ
$ spec-section --file fixtures/complex-spec.xml --section s6
# หรือ
$ spec-section --page-id 12345 --section "Functional Requirements"  # by title
```

**Output:**

```text
--- SECTION: s6 ---
TITLE: Functional Requirements
LEVEL: h2
ELEMENTS: images=2, macros=5, tables=1, codeBlocks=2, links=3
PRESERVED_REFS: drawio:ref-001
---

Users can login using SSO.

[IMAGE: login-flow.png]

See [external reference](https://example.com/reference).

... (annotated view content)
```

นอกจาก stdout แล้ว tool จะ cache storage format ไว้ใน local file (`.cache/`) เพื่อใช้ตอน patch

### 7.4 Tool 3: `spec-preview`

```bash
$ spec-preview --page-id 12345 --section s6 --input modified-section.txt
# หรือ
$ spec-preview --page-id 12345 --section s6 --stdin  # read from stdin
```

**Input**: annotated view ที่ AI แก้ไขแล้ว (ไฟล์ .txt หรือ stdin)

**Output:**

```text
========================================
CONFLUENCE PATCH PREVIEW
========================================

Target: s6 (Functional Requirements)
Page: 12345 (Payment Gateway Specification)
Version: 42

── Changes ──────────────────────────────
  Paragraph 1: "SSO" → "SSO and MFA"
  Code block: 2 lines added
  Expand title: "SSO Configuration" → "SSO & MFA Configuration"
  Status: Green/Completed → Yellow/In Progress
  [PRESERVED:drawio:ref-001] — preserved ✓

── Section Validation ───────────────────
  s1 (Overview)                 UNCHANGED ✓
  s2 (Business Context)         UNCHANGED ✓
  s3 (User Journey)             UNCHANGED ✓
  s4 (Architecture)             UNCHANGED ✓
  s5 (Security)                 UNCHANGED ✓
  s6 (Functional Requirements)  MODIFIED  ✓
  s7 (API Specification)        UNCHANGED ✓
  s8 (Data Model)               UNCHANGED ✓

── Asset Validation ─────────────────────
  Images        PASS ✓  (before: 2, after: 2)
  Macros        PASS ✓  (before: 5, after: 5)
  Links         PASS ✓  (before: 5, after: 5)
  Preserved     PASS ✓  (before: 1, after: 1)

── Content Validation ───────────────────
  Well-formed XML    PASS ✓
  Macro balance      PASS ✓

========================================
RESULT: SAFE TO APPLY ✓
========================================
```

### 7.5 Tool 4: `spec-apply`

```bash
$ spec-apply --page-id 12345 --section s6 --input modified-section.txt
```

**Prerequisites:**
- ต้องผ่าน validation จาก `spec-preview` (หรือ run validation ภายใน)
- ต้องมี REST API write permission
- ต้องมี `CONFLUENCE_API_TOKEN` ที่มีสิทธิ์ write

**Flow:**

```text
1. Run validation (เหมือน spec-preview)
2. ถ้า FAIL → abort
3. ถ้า PASS → check current page version
4. ถ้า version ≠ cached version → CONFLICT, abort
5. Save snapshot (original.xml, patched.xml, changeset.json, validation.json)
6. PUT patched content ไป Confluence
7. Report success
```

**Output:**

```text
========================================
CONFLUENCE PATCH APPLIED ✓
========================================

Page: 12345 (Payment Gateway Specification)
Section: s6 (Functional Requirements)
Version: 42 → 43
Message: "Updated by AI agent - TASK-123"

Snapshot saved to: snapshots/page-12345/v42/
========================================
```

---

## 8. Section Detection Algorithm

### 8.1 ปัญหา: `<h2>` ใน Macro

```xml
<h2>Section 5 - Security</h2>
<p>Security requirements.</p>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">Details</ac:parameter>
  <ac:rich-text-body>
    <h2>Sub-heading Inside Expand</h2>     ← ❌ ไม่ใช่ section heading!
    <p>Content inside expand macro.</p>
  </ac:rich-text-body>
</ac:structured-macro>

<h2>Section 6 - Functional Requirements</h2>
```

ถ้า search `<h2>` แบบ flat → จะเจอ 3 ตัว → section boundary ผิด
ต้อง search เฉพาะ `<h2>` ที่อยู่ **top-level** (nesting depth = 0)

### 8.2 Algorithm: Nesting-Aware Section Detection

```python
def find_top_level_sections(raw_content: str) -> list[Section]:
    """
    Parse raw storage format and find top-level <h2> sections.
    Ignores <h2> inside <ac:rich-text-body> or <ac:layout-cell>.
    Uses source character offsets for byte-level slicing.
    """
    nesting_depth = 0
    sections = []
    current_section_start = None
    current_section_title = None

    # Use streaming parser (e.g., xml.sax or html.parser)
    # that provides character offset positions

    for event in stream_parse(raw_content):
        if event.type == OPEN_TAG:
            if event.tag in ('ac:rich-text-body', 'ac:layout-cell'):
                nesting_depth += 1

        elif event.type == CLOSE_TAG:
            if event.tag in ('ac:rich-text-body', 'ac:layout-cell'):
                nesting_depth -= 1

        elif event.type == OPEN_TAG and event.tag == 'h2':
            if nesting_depth == 0:
                # This is a REAL top-level section heading
                if current_section_start is not None:
                    # Close previous section
                    sections.append(Section(
                        title=current_section_title,
                        start=current_section_start,
                        end=event.offset
                    ))
                current_section_start = event.offset
                current_section_title = event.text_content

    # Close last section
    if current_section_start is not None:
        sections.append(Section(
            title=current_section_title,
            start=current_section_start,
            end=len(raw_content)
        ))

    return sections
```

### 8.3 Nesting Tags ที่ต้อง Track

| Tag | เหตุผล |
|-----|--------|
| `<ac:rich-text-body>` | Macros (expand, panel, note, info, warning, tip, excerpt) อาจมี `<h2>` ข้างใน |
| `<ac:layout-cell>` | Layout columns — section boundary ข้าม cell ไม่ได้ |

### 8.4 Edge Cases

| Case | การจัดการ |
|------|---------|
| ไม่มี `<h2>` เลย | ถือว่า page ทั้งหมดเป็น 1 section |
| Content ก่อน `<h2>` แรก | เก็บเป็น "preamble" (e.g., page title, TOC macro) |
| `<h1>` แทน `<h2>` | Support ทั้ง h1 และ h2 ด้วย config |
| `<h2>` ที่ text เหมือนกัน | ใช้ index-based ID (s1, s2, ...) ไม่ใช่ title-based |
| Empty section (แค่ heading) | สร้าง section ที่มี content = "" |

---

## 9. Patch Engine

### 9.1 Core Principle

```text
DO: String slicing — ตัด section เดิมออก ใส่ section ใหม่เข้าไป
    patched = original[:section.start] + new_section_xml + original[section.end:]

DO NOT: Parse ทั้ง document เป็น DOM → modify → serialize กลับ
        เพราะ serialization จะเปลี่ยน whitespace, encoding, attribute order
```

### 9.2 Patch Flow

```text
1. original_content = read from cached storage format
2. sections = section_indexer.find_top_level_sections(original_content)
3. target = sections.find(section_id)
4. new_annotated = read AI's modified annotated view
5. new_xml = annotated_view.to_storage_format(new_annotated, preserved_refs)
6. patched = original_content[:target.start] + new_xml + original_content[target.end:]
7. validate(original_content, patched, target_section_id)
```

### 9.3 Annotated View → Storage Format Conversion (Pseudocode)

```python
def annotated_to_storage_format(annotated: str, preserved_refs: dict) -> str:
    """แปลง annotated view กลับเป็น Confluence Storage Format XML"""
    result = ""

    for block in parse_annotated_blocks(annotated):
        if block.type == "heading":
            result += f"<h{block.level}>{escape(block.text)}</h{block.level}>"

        elif block.type == "paragraph":
            result += f"<p>{inline_markdown_to_html(block.text)}</p>"

        elif block.type == "image":
            result += (
                f'<ac:image>'
                f'<ri:attachment ri:filename="{block.filename}"/>'
                f'</ac:image>'
            )

        elif block.type == "code_block":
            result += f'<ac:structured-macro ac:name="code">'
            if block.language:
                result += f'<ac:parameter ac:name="language">{block.language}</ac:parameter>'
            result += f'<ac:plain-text-body><![CDATA[{block.content}]]></ac:plain-text-body>'
            result += f'</ac:structured-macro>'

        elif block.type == "expand":
            result += f'<ac:structured-macro ac:name="expand">'
            result += f'<ac:parameter ac:name="title">{escape(block.title)}</ac:parameter>'
            result += f'<ac:rich-text-body>{convert_body(block.content)}</ac:rich-text-body>'
            result += f'</ac:structured-macro>'

        elif block.type == "status":
            result += f'<ac:structured-macro ac:name="status">'
            result += f'<ac:parameter ac:name="colour">{block.color}</ac:parameter>'
            result += f'<ac:parameter ac:name="title">{escape(block.text)}</ac:parameter>'
            result += f'</ac:structured-macro>'

        elif block.type == "preserved":
            # ใส่ original XML กลับ byte-for-byte
            result += preserved_refs[block.ref_id]

        # ... etc for other block types

    return result
```

---

## 10. Validation Engine

### 10.1 Validation Checks

| Check | วิธี | Block on Fail |
|-------|------|---------------|
| **Non-target section hash** | SHA-256 ของแต่ละ non-target section ก่อน/หลัง | ✅ Yes |
| **Preserved refs intact** | ทุก `[PRESERVED:xxx]` ต้องมีอยู่ใน output | ✅ Yes |
| **Image count** | นับ `<ac:image>` ใน non-target sections | ✅ Yes |
| **Attachment count** | นับ `ri:attachment` ใน non-target sections | ✅ Yes |
| **Link count** | นับ `<a href>` + `<ac:link>` ใน non-target sections | ✅ Yes |
| **Macro count** | นับ `<ac:structured-macro>` ใน non-target sections | ✅ Yes |
| **New content well-formed** | Parse new section XML ด้วย XML parser | ✅ Yes |
| **Macro balance** | ทุก `<ac:structured-macro>` มี closing tag | ✅ Yes |
| **Layout integrity** | `<ac:layout>` structure ไม่ถูกตัด | ✅ Yes |
| **Total document well-formed** | Parse patched document ทั้งหมด | ✅ Yes |
| **Version conflict** | baseVersion == current page version | ✅ Yes (on apply) |

### 10.2 Validation Output Format

```json
{
  "result": "PASS",
  "target_section": "s6",
  "checks": {
    "section_hashes": {
      "status": "PASS",
      "details": [
        {"id": "s1", "status": "UNCHANGED", "hash_match": true},
        {"id": "s6", "status": "MODIFIED", "expected": true},
        {"id": "s8", "status": "UNCHANGED", "hash_match": true}
      ]
    },
    "preserved_refs": {
      "status": "PASS",
      "total": 1,
      "intact": 1,
      "missing": 0
    },
    "assets": {
      "images": {"status": "PASS", "before": 4, "after": 4},
      "macros": {"status": "PASS", "before": 8, "after": 8},
      "links": {"status": "PASS", "before": 5, "after": 5}
    },
    "content_validity": {
      "well_formed_xml": true,
      "macro_balance": true,
      "layout_integrity": true
    }
  }
}
```

---

## 11. Phased Implementation Plan

### Phase 1: Read-Only Pipeline (ทำได้เลย)

**ต้องการ**: REST API read token (มีแล้ว) + MCP (มีแล้ว)

| Tool | สถานะ | ความสามารถ |
|------|-------|-----------|
| `spec-structure` | ✅ ทำได้เลย | ดูโครงสร้าง + metadata |
| `spec-section` | ✅ ทำได้เลย | ดึง section เป็น annotated view |
| `spec-preview` | ✅ ทำได้เลย | preview + validate (local only) |
| `spec-apply` | ❌ ยังทำไม่ได้ | ต้องมี write permission |

**Alternative output for Phase 1:**
- สร้าง `patched.xml` ไว้ local → ให้ dev copy-paste ไป Confluence
- หรือ MCP `createConfluenceFooterComment` → ใส่ diff report เป็น comment
- หรือ MCP `createConfluencePage` → สร้าง draft page แยก

### Phase 2: Full Pipeline (หลังได้ write permission)

**ต้องการ**: REST API write token

**เพิ่มเติม:**
- `spec-apply` ทำงานได้เต็มรูปแบบ
- Snapshot before update
- Version conflict detection
- Auto-rollback information

---

## 12. Testing Strategy

### 12.1 Fixture Files ที่ต้องสร้าง

| Fixture | ทดสอบอะไร |
|---------|----------|
| `simple-5-sections.xml` | Basic: 5 sections, text only |
| `with-macros.xml` | Sections ที่มี code, expand, panel, status |
| `with-images.xml` | Sections ที่มี ac:image + ri:attachment |
| `nested-h2.xml` | `<h2>` ซ้อนอยู่ใน ac:rich-text-body ของ expand/panel |
| `with-layout.xml` | Page ที่ใช้ ac:layout |
| `with-drawio.xml` | Sections ที่มี drawio diagram |
| `with-jira.xml` | Sections ที่มี JIRA macro |
| `unicode-thai.xml` | เนื้อหาภาษาไทย + entities |
| `complex-real.xml` | Export จาก Confluence spec จริง |

### 12.2 Unit Tests

```text
test_section_indexer.py:
  ✓ detect all top-level h2 sections
  ✓ ignore h2 inside ac:rich-text-body
  ✓ ignore h2 inside ac:layout-cell (if nested in macro)
  ✓ handle no sections (whole page = 1 section)
  ✓ handle preamble (content before first h2)
  ✓ handle empty sections
  ✓ correct start/end offsets for byte-level slicing

test_annotated_view.py:
  ✓ XML → annotated view: paragraphs, headings, tables
  ✓ XML → annotated view: images, code blocks
  ✓ XML → annotated view: expand, info/note/warning/tip, panel
  ✓ XML → annotated view: status, jira
  ✓ XML → annotated view: preserved elements (drawio, toc)
  ✓ annotated view → XML: all above in reverse

test_patch_engine.py:
  ✓ replace section: non-target sections byte-for-byte unchanged
  ✓ replace section: target section correctly replaced
  ✓ replace first section / last section / middle section

test_validator.py:
  ✓ PASS when only target section changed
  ✓ FAIL when non-target section changed
  ✓ FAIL when preserved ref missing
  ✓ FAIL when asset count changed in non-target
  ✓ FAIL when new content is malformed XML

test_roundtrip.py:
  ✓ XML → annotated → XML produces valid Confluence storage format
  ✓ roundtrip preserves all macros, images, links
```

### 12.3 Integration Tests

```text
✓ Full pipeline: read fixture → index → extract → modify → patch → validate → PASS
✓ Full pipeline with real Confluence page (read-only)
✓ Negative: patch that breaks non-target section → BLOCK
✓ Negative: remove preserved ref → BLOCK
✓ Negative: malformed new content → BLOCK
```

---

## 13. Environment Configuration

```bash
# .env
CONFLUENCE_BASE_URL=https://your-domain.atlassian.net
CONFLUENCE_EMAIL=your-email@company.com
CONFLUENCE_API_TOKEN=your-api-token

# Optional
CONFLUENCE_DEFAULT_SPACE=SPEC
CACHE_DIR=.cache
SNAPSHOT_DIR=snapshots
```

---

## 14. Known Limitations & Risks

| Limitation | Impact | Mitigation |
|------------|--------|-----------|
| Section detection assumes h2 = section | Specs ที่ใช้ h1 หรือ panel จะ detect ไม่ได้ | Config ให้เลือก heading level |
| Annotated view ↔ XML conversion ไม่ perfect | บาง formatting อาจต่าง | ใช้ PRESERVED สำหรับ complex elements |
| AI อาจลบ/ย้าย PRESERVED tag | Validator จะ BLOCK แต่ AI ต้องลองใหม่ | System prompt ต้องบอก AI ห้ามแก้ |
| Concurrent editing | คนอื่นแก้ page ระหว่าง AI ทำงาน | Version conflict check ก่อน apply |
| New images/attachments | AI เพิ่ม [IMAGE: new.png] แต่ file ยังไม่ upload | Phase 2+: attachment upload API |
| MCP update ใช้ได้แค่ MD | ไม่สามารถ update page จริงผ่าน MCP | ต้องใช้ REST API write |
| Complex table roundtrip | Merged cells, nested tables อาจแปลงไม่ตรง | PRESERVED สำหรับ complex tables |

---

## 15. Technology Stack

| Component | Technology | เหตุผล |
|-----------|-----------|--------|
| CLI Tools | **Python 3.11+** | Scripts เดิมเป็น Python, run ได้เลย |
| XML Parsing | **lxml** หรือ **xml.sax** (built-in) | lxml ดีกว่าสำหรับ namespace handling |
| HTTP Client | **httpx** หรือ **requests** | REST API calls |
| CLI Framework | **click** หรือ **argparse** | CLI interface |
| Hashing | **hashlib** (built-in) | SHA-256 section hashing |
| Config | **python-dotenv** | .env loading |
| Testing | **pytest** | Unit + integration tests |

---

## 16. Glossary

| Term | ความหมาย |
|------|---------|
| **Storage Format** | Confluence's internal XHTML-based XML format สำหรับเก็บ page content |
| **Annotated View** | Format กลางที่เราออกแบบ ให้ AI อ่าน/เขียนง่าย แปลงกลับเป็น XML ได้ |
| **Section** | ส่วนของเอกสาร ที่เริ่มจาก `<h2>` ถึงก่อน `<h2>` ถัดไป |
| **Preamble** | Content ก่อน `<h2>` แรก (เช่น page title, TOC macro) |
| **Preserved Ref** | Element ที่ซับซ้อนเกินกว่า AI จะแก้ เก็บ original XML ไว้ใส่กลับ |
| **ChangeSet** | ชุดคำสั่งการเปลี่ยนแปลง (section ไหน, เปลี่ยนเป็นอะไร) |
| **String Slicing** | เทคนิคแก้ document ด้วยการตัด/ต่อ string ตาม character offset |
| **MCP** | Model Context Protocol — standard สำหรับ AI agent เรียก external tools |
| **Rovo MCP** | Atlassian's official MCP server สำหรับ Confluence/Jira Cloud |
| **CQL** | Confluence Query Language — ภาษาค้นหา content ใน Confluence |
