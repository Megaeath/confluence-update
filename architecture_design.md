# Confluence Spec Update Toolkit — Architecture Design

## Use Case Summary

```text
Agent Draft (MD) ──→ Publish ──→ Confluence Page
                                      │
                              Humans enrich:
                              + macros, photos, diagrams
                              + swagger, yml, req/res
                                      │
                                      ▼
                            Confluence Page (ซับซ้อน)
                                      │
        New Story / Task / Prod Issue │
                                      │
                                      ▼
                  ┌──────────────────────────────────┐
                  │    Agent ต้อง update spec         │
                  │    โดยไม่ทำลาย content เดิม        │
                  │    และประหยัด token                │
                  └──────────────────────────────────┘
```

---

## ⚠️ ปัญหาสำคัญที่พบจาก Research: MCP Limitation

> [!CAUTION]
> **MCP มีข้อจำกัดร้ายแรงที่กระทบ architecture ทั้งหมด**

### MCP Read: `getConfluencePage` → ได้ Markdown (ไม่ใช่ Storage Format)

```text
Confluence Page (Storage Format)
    │
    ▼ MCP getConfluencePage
    │
    ▼ ภายใน MCP แปลง storage → markdown
    │
    ▼
Markdown (สูญเสีย macros, images ref, layout)
```

สิ่งที่หายไป:
- `ac:structured-macro` (expand, panel, code, status, jira, drawio) → **หายหมด หรือกลายเป็น plain text**
- `ac:image` + `ri:attachment` → กลายเป็น markdown image syntax
- `ac:layout` (page layouts) → **หายหมด**
- `ac:link` (internal Confluence links) → กลายเป็น markdown link
- CDATA blocks, inline comments → **หายหมด**

### MCP Write: `updateConfluencePage` → รับ Markdown (ไม่รับ Storage Format)

```text
Markdown (จาก AI)
    │
    ▼ MCP updateConfluencePage
    │
    ▼ ภายใน MCP แปลง markdown → storage format
    │
    ▼
Confluence Page (macros ที่เคยมี → หายไป!)
```

### ผลลัพธ์: ถ้าใช้ MCP ทั้ง read + write

```text
❌ อ่าน page → ได้ markdown (macros หาย)
❌ AI แก้ markdown
❌ เขียนกลับ → macros เดิมที่คนเพิ่มไว้ถูกลบหมด!

นี่คือ EXACT PROBLEM ที่ requirement พยายามแก้
แต่ MCP ไม่สามารถแก้ได้เพราะมันแปลง format ทั้งขาเข้าและขาออก
```

---

## Architecture ที่ผมเสนอ: 3-Layer Approach

เนื่องจาก MCP มีข้อจำกัด ผมเสนอ architecture 3 ชั้น:

```text
┌─────────────────────────────────────────────────────────────────────┐
│  Layer 1: MCP (ใช้ได้เลย ไม่ต้องขอ permission เพิ่ม)               │
│                                                                     │
│  ✅ Discovery & Navigation                                          │
│     - searchConfluenceUsingCql → หา page                            │
│     - getConfluencePage → อ่าน content เป็น MD (สำหรับ overview)     │
│     - getConfluencePageDescendants → ดู page tree                   │
│                                                                     │
│  ✅ Safe Operations                                                 │
│     - createConfluenceFooterComment → comment แทน edit              │
│     - createConfluencePage → สร้าง draft page แยก                   │
│                                                                     │
│  ❌ NOT for: อ่าน storage format จริง / update page ที่มี macros    │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Layer 2: Local Tools (scripts ที่สร้างเอง)                        │
│                                                                     │
│  🔧 Section Indexer                                                 │
│     - parse storage format XML                                      │
│     - สร้าง section map (TOC-like summary สำหรับ AI)                │
│     - ประหยัด token: AI เห็นแค่ structure ไม่ใช่ raw content        │
│                                                                     │
│  🔧 Section Extractor                                               │
│     - ดึง 1 section ออกมา                                           │
│     - แปลงเป็น "annotated view" สำหรับ AI                          │
│                                                                     │
│  🔧 Patch Engine                                                    │
│     - รับ change instructions จาก AI                                │
│     - สร้าง patched storage format ด้วย string slicing             │
│                                                                     │
│  🔧 Validator                                                       │
│     - ตรวจสอบ non-target sections ไม่เปลี่ยน                       │
│     - ตรวจ assets, macros, images                                   │
│     - ตรวจ well-formedness ของ content ใหม่                        │
│                                                                     │
│  ⚠️ ต้องการ: storage format content (จาก Layer 3 หรือ MCP variant)  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Layer 3: REST API (ต้องขอ permission)                              │
│                                                                     │
│  🔑 Read Storage Format                                             │
│     GET /wiki/api/v2/pages/{id}?body-format=storage                 │
│     → ได้ raw storage format (XML) ที่มี macros ครบ                 │
│                                                                     │
│  🔑 Write Storage Format                                            │
│     PUT /wiki/api/v2/pages/{id}                                     │
│     body: { representation: "storage", value: "..." }               │
│     → เขียน storage format ตรงๆ ไม่ผ่าน conversion                 │
│                                                                     │
│  ⚠️ ต้องการ: API token + permission                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ทำไมต้อง 3 Layers?

| สถานการณ์ | MCP อย่างเดียว | MCP + Local Tools + REST API |
|-----------|---------------|------------------------------|
| หา page ที่ต้องแก้ | ✅ `searchConfluenceUsingCql` | ✅ เหมือนกัน |
| อ่าน overview ของ page | ✅ `getConfluencePage` (MD) | ✅ เหมือนกัน |
| อ่าน structure จริงรวม macros | ❌ macros หาย | ✅ REST API → Local Tools parse |
| แก้ 1 section ที่มี text เท่านั้น | ⚠️ ได้ แต่ macros อื่นหาย | ✅ string slicing ปลอดภัย |
| แก้ 1 section ที่มี macros | ❌ macros หายแน่ | ✅ string slicing + validation |
| ส่งผลลัพธ์ให้ dev review | ✅ สร้าง comment/draft page | ✅ + diff report |

---

## Phased Implementation

### Phase 1: MCP-Only (ทำได้เลย ไม่ต้องขอ permission)

```text
เป้าหมาย: Prove ว่า AI agent สามารถ:
  1. ค้นหา spec page ที่เกี่ยวข้อง
  2. อ่าน overview ของ page (ผ่าน MD)
  3. ระบุว่า section ไหนต้องแก้
  4. เขียน draft ใน markdown
  5. สร้าง draft page แยก หรือ comment สำหรับ review

ข้อจำกัด: ไม่สามารถ update page จริงได้โดยไม่เสีย macros
แต่สามารถ: สร้าง "proposed changes" ให้ dev ไป apply เอง
```

**Flow:**
```text
Story/Task ──→ AI Agent
                  │
                  ├── MCP: searchConfluenceUsingCql("space = SPEC and title ~ 'Payment'")
                  │         → ได้ pageId
                  │
                  ├── MCP: getConfluencePage(pageId)
                  │         → ได้ MD content (macros จะเป็น text ธรรมดา)
                  │         → AI เห็น structure: Section 1-10
                  │
                  ├── AI: วิเคราะห์ว่า Story นี้กระทบ Section 6
                  │
                  ├── AI: เขียน Section 6 ใหม่ เป็น markdown
                  │
                  └── MCP: createConfluenceFooterComment(pageId, "Proposed change for TASK-123:\n...")
                           หรือ
                           createConfluencePage(spaceId, title="[DRAFT] Payment Spec - TASK-123", body=...)
```

> [!IMPORTANT]
> Phase 1 มีค่าอยู่เพราะ: **AI สามารถระบุได้ว่าต้องแก้ section ไหน และเขียน draft ให้ dev ได้** โดยไม่เสี่ยงพัง page เดิม

---

### Phase 2: Full Pipeline (ต้องขอ API permission)

```text
เป้าหมาย: Full automated spec update ที่ปลอดภัย
  1. อ่าน storage format จริง (ผ่าน REST API)
  2. Parse sections + สร้าง annotated view
  3. AI แก้ไขเฉพาะ section ที่ต้องการ
  4. Tools แปลงกลับ + validate
  5. Dev review + approve
  6. Update page จริง (ผ่าน REST API)
```

**Flow:**
```text
Story/Task ──→ AI Agent
                  │
     ┌────────────┤ Phase 1 tools (discovery)
     │            │
     │  MCP: searchConfluenceUsingCql → pageId
     │  MCP: getConfluencePage → MD overview
     │            │
     │            │ AI: "ต้องแก้ Section 6"
     │            │
     │────────────┤ Phase 2 tools (precision editing)
     │            │
     │  Tool: spec.get_structure(pageId)
     │         ← REST API: GET page (storage format)
     │         ← Local: parse sections
     │         → Returns to AI:
     │           {
     │             "pageId": "12345",
     │             "version": 42,
     │             "sections": [
     │               {"id": "s1", "title": "Overview", "hasImages": 0, "hasMacros": 1},
     │               {"id": "s2", "title": "Business Context", "hasImages": 0, "hasMacros": 0},
     │               ...
     │               {"id": "s6", "title": "Functional Requirements",
     │                "hasImages": 2, "hasMacros": 3,
     │                "macroTypes": ["code", "expand", "status"]},
     │               ...
     │             ]
     │           }
     │
     │  Tool: spec.get_section(pageId, "s6")
     │         ← Local: extract section 6 from cached storage
     │         → Returns to AI: "annotated view" ของ section 6
     │           ┌────────────────────────────────────────┐
     │           │ ## Section 6 - Functional Requirements │
     │           │                                        │
     │           │ Users can login using SSO.             │
     │           │                                        │
     │           │ [IMAGE: login-flow.png]                │
     │           │                                        │
     │           │ See [external reference](https://...)  │
     │           │                                        │
     │           │ [CODE_BLOCK: language=java]             │
     │           │ ```java                                │
     │           │ public void login() { ... }            │
     │           │ ```                                    │
     │           │ [/CODE_BLOCK]                          │
     │           │                                        │
     │           │ [EXPAND: title="SSO Details"]          │
     │           │   SSO configuration details...         │
     │           │ [/EXPAND]                              │
     │           │                                        │
     │           │ Status: [STATUS: color=Green, text="Done"] │
     │           └────────────────────────────────────────┘
     │
     │  AI: เขียน section ใหม่ในรูปแบบ annotated format เดียวกัน
     │      (แก้ text, เพิ่ม/ลบ content, คง macros ที่ไม่แก้)
     │
     │  Tool: spec.preview_change(pageId, "s6", newAnnotatedContent)
     │         ← Local: แปลง annotated → storage format
     │         ← Local: string slice เฉพาะ section 6
     │         ← Local: validate (hash, assets, well-formedness)
     │         → Returns: diff report + validation result
     │
     │  Tool: spec.apply_change(pageId, "s6", newAnnotatedContent)
     │         ← All validation passes
     │         ← REST API: PUT page (storage format)
     │         → Returns: success + new version number
     │
     └── สิ้นสุด
```

---

## Tool Design สำหรับ AI Agent

### Tool 1: `spec.get_structure(pageId)` — ดูโครงสร้าง

**วัตถุประสงค์**: ให้ AI เห็น "แผนที่" ของเอกสาร โดยไม่ต้องเห็นเนื้อหาทั้งหมด

**Token budget**: ~200-500 tokens (แทน 5,000-50,000 tokens ของ page ทั้งหมด)

```json
{
  "pageId": "12345",
  "title": "Payment Gateway Specification",
  "version": 42,
  "lastModified": "2025-01-15T10:30:00Z",
  "totalSections": 10,
  "sections": [
    {
      "id": "s1",
      "title": "Overview",
      "wordCount": 150,
      "elements": { "images": 0, "macros": 1, "tables": 0, "codeBlocks": 0 },
      "macroTypes": ["toc"]
    },
    {
      "id": "s6",
      "title": "Functional Requirements",
      "wordCount": 800,
      "elements": { "images": 2, "macros": 5, "tables": 1, "codeBlocks": 2 },
      "macroTypes": ["code", "expand", "status", "panel"]
    }
  ]
}
```

### Tool 2: `spec.get_section(pageId, sectionId)` — ดึง 1 section

**วัตถุประสงค์**: ให้ AI เห็นเนื้อหาของ section ที่ต้องแก้ ในรูปแบบที่อ่านง่าย

**Token budget**: ~500-3,000 tokens (แทน page ทั้งหมด)

```text
## Section 6 - Functional Requirements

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

Status: [STATUS: color=Green, text="Completed"]
```

### Tool 3: `spec.preview_change(pageId, sectionId, newContent)` — preview

**วัตถุประสงค์**: ดูผลลัพธ์ก่อน apply + validate

**Returns:**
```text
========================================
CONFLUENCE PATCH PREVIEW
========================================

Target: section-6

Changes:
  - Modified paragraph 1: "SSO" → "SSO and MFA"
  - Added new paragraph about MFA
  - [IMAGE: login-flow.png] — preserved ✓
  - [CODE_BLOCK] — preserved ✓
  - [EXPAND] — preserved ✓
  - [STATUS] — color changed: Green → Yellow

Validation:
  section-1     UNCHANGED ✓
  section-2     UNCHANGED ✓
  ...
  section-6     MODIFIED  ✓
  ...
  section-10    UNCHANGED ✓

Assets:
  Images        PASS ✓ (2 → 2)
  Macros        PASS ✓ (5 → 5)
  Links         PASS ✓ (3 → 3)

========================================
RESULT: SAFE TO APPLY ✓
========================================
```

### Tool 4: `spec.apply_change(pageId, sectionId, newContent)` — apply จริง

ต้องผ่าน validation จาก tool 3 ก่อน + ต้องการ `--apply` flag

---

## "Annotated View" Format Design

นี่คือ key innovation — format ที่ AI อ่านเขียนง่าย แต่แปลงกลับเป็น Confluence Storage Format ได้

### Principles:

1. **Text content** → เป็น Markdown ปกติ (AI ถนัด)
2. **Macros ที่ AI ไม่ต้องแก้** → แสดงเป็น tag สั้นๆ เช่น `[IMAGE: login-flow.png]`
3. **Macros ที่ AI อาจแก้** → แสดงเนื้อหาข้างใน เช่น code block, expand, panel
4. **Macros ที่ AI แก้ไม่ได้** → แสดงเป็น `[PRESERVED: drawio diagram]` (ห้ามแก้)

### Mapping Table:

| Confluence Element | Annotated View | AI สามารถ |
|---|---|---|
| `<p>text</p>` | `text` (markdown) | ✅ แก้ได้ |
| `<h3>title</h3>` | `### title` | ✅ แก้ได้ |
| `<table>...</table>` | markdown table | ✅ แก้ได้ |
| `<ac:image>` + `ri:attachment` | `[IMAGE: filename.png]` | ⚠️ แก้ชื่อได้ ลบได้ |
| `<a href="...">text</a>` | `[text](url)` | ✅ แก้ได้ |
| `ac:structured-macro[code]` | ` ```lang ... ``` ` | ✅ แก้ content ได้ |
| `ac:structured-macro[expand]` | `[EXPAND: title="..."] ... [/EXPAND]` | ✅ แก้ content ได้ |
| `ac:structured-macro[panel]` | `[PANEL: title="..."] ... [/PANEL]` | ✅ แก้ content ได้ |
| `ac:structured-macro[info]` | `[INFO] ... [/INFO]` | ✅ แก้ content ได้ |
| `ac:structured-macro[note]` | `[NOTE] ... [/NOTE]` | ✅ แก้ content ได้ |
| `ac:structured-macro[warning]` | `[WARNING] ... [/WARNING]` | ✅ แก้ content ได้ |
| `ac:structured-macro[status]` | `[STATUS: color=Green, text="Done"]` | ✅ แก้ได้ |
| `ac:structured-macro[jira]` | `[JIRA: key=PROJ-123]` | ⚠️ แก้ key ได้ |
| `ac:structured-macro[drawio]` | `[PRESERVED: drawio diagram "name"]` | ❌ ห้ามแก้ |
| `ac:structured-macro[gliffy]` | `[PRESERVED: gliffy diagram "name"]` | ❌ ห้ามแก้ |
| `ac:structured-macro[toc]` | `[PRESERVED: table of contents]` | ❌ ห้ามแก้ |
| `ac:layout` | `[PRESERVED: page layout]` | ❌ ห้ามแก้ |

> [!IMPORTANT]
> `[PRESERVED: ...]` tags จะถูก tools เก็บ original XML ไว้ และใส่กลับตรงเดิม byte-for-byte
> AI ต้องไม่ลบหรือแก้ไข `[PRESERVED: ...]` tags

---

## Token Budget Analysis

| Approach | Tokens (est.) | ข้อมูลที่ได้ |
|----------|--------------|-------------|
| MCP getConfluencePage (full MD) | 3,000-15,000 | ทุก section, macros หาย |
| **spec.get_structure** | **200-500** | **โครงสร้าง 10 sections + metadata** |
| **spec.get_section** (1 section) | **500-3,000** | **เนื้อหา 1 section + annotated macros** |
| Raw storage format (full page) | 10,000-100,000+ | ทุกอย่าง รวม XML verbose |

**ประหยัด token ได้ ~90%+** เมื่อเทียบกับ ส่ง raw page ทั้งหมดให้ AI

---

## Open Questions สำหรับคุณ

### Q1: ใช้ MCP server ตัวไหน?

| Option | ข้อดี | ข้อจำกัด |
|--------|-------|---------|
| **Atlassian Rovo MCP** (official) | ✅ Official, secure, OAuth | ❌ อ่านได้แค่ MD, update เฉพาะ MD |
| **mcp-atlassian (sooperset)** | ✅ Open source, flexible | ❌ default แปลงเป็น MD |
| **confluence-mcp (cosmix)** | ✅ มี `includeMarkup` option | ✅ อ่าน raw storage ได้! |

> ถ้าใช้ **cosmix/confluence-mcp** ที่มี `includeMarkup` → อาจไม่ต้องเรียก REST API ตรงสำหรับ read

### Q2: สร้าง tools เป็นอะไร?

| Option | เหมาะกับ |
|--------|---------|
| **CLI scripts** (Node.js/TS) | AI agent เรียกผ่าน shell |
| **Custom MCP server** | AI agent เรียกเป็น MCP tool ตรงๆ |
| **Both** | CLI สำหรับ dev, MCP สำหรับ agent |

### Q3: Phase 1 ก่อน หรือ Phase 2 เลย?

- Phase 1 = ทำได้เลย แต่ output เป็น draft/comment (ไม่ update page จริง)
- Phase 2 = ต้องขอ API permission แต่ได้ full pipeline
