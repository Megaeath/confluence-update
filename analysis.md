# Confluence Section-Level Patch Engine — Critical Analysis

## สรุปสั้น

Requirement ที่ AI อีกตัวคิดมามีแกนหลักที่ถูกต้อง — ใช้ **string slicing** แทน XML re-serialization เพื่อรักษาเนื้อหาเดิม byte-for-byte แต่มี **blind spots สำคัญหลายจุด** ที่จะทำให้ POC ไม่สามารถพิสูจน์ความปลอดภัยได้จริงในหลายสถานการณ์

---

## 1. สิ่งที่ Requirement ทำถูก ✓

| ข้อ | ทำไมถูก |
|-----|---------|
| String slicing แทน XML re-serialization | XML parser อย่าง xmldom จะเปลี่ยน whitespace, attribute order, self-closing tags, entity encoding — ทำให้ byte-for-byte preservation ล้มเหลว |
| AI ไม่ได้แก้เอกสาร แต่เสนอ ChangeSet | แยก concern ได้ชัด — ถ้า AI ผิดพลาด validator จะจับได้ |
| Dry-run เป็น default | ป้องกันอุบัติเหตุ |
| Version conflict detection | จำเป็นสำหรับ concurrent editing |
| Snapshot ก่อน update | ดีสำหรับ rollback analysis |

---

## 2. Blind Spots ร้ายแรง ✗

### 2.1 ❌ `<h2>` ใน Macro ≠ Section Heading

นี่คือปัญหาที่ร้ายแรงที่สุด

Confluence spec จริง ๆ มักมีโครงสร้างแบบนี้:

```xml
<h2>Section 5 - Security</h2>
<p>Security requirements.</p>

<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">Details</ac:parameter>
  <ac:rich-text-body>
    <h2>Sub-heading Inside Expand</h2>   ← ❌ นี่ไม่ใช่ section heading!
    <p>Content inside expand macro.</p>
  </ac:rich-text-body>
</ac:structured-macro>

<h2>Section 6 - Functional Requirements</h2>
```

Requirement บอกว่า:
> "A section begins at its `<h2>` and ends immediately before the next `<h2>`"

ถ้าใช้ regex หรือ simple text search หา `<h2>` — **จะตรวจพบ `<h2>` ที่อยู่ใน macro body ด้วย** ทำให้ section boundary ผิด

**สถานการณ์ที่ `<h2>` ซ่อนอยู่ใน:**
- `<ac:structured-macro ac:name="expand">` → `<ac:rich-text-body>`
- `<ac:structured-macro ac:name="panel">` → `<ac:rich-text-body>`
- `<ac:structured-macro ac:name="note/info/warning/tip">` → `<ac:rich-text-body>`
- `<ac:structured-macro ac:name="section">` → `<ac:rich-text-body>`
- `<ac:structured-macro ac:name="excerpt">` → `<ac:rich-text-body>`
- `<ac:structured-macro ac:name="multiexcerpt">` → `<ac:rich-text-body>`

> [!CAUTION]
> ถ้า Section Indexer ไม่เข้าใจ nesting ของ Confluence macros จะ patch ผิด section → **ทำลายเอกสาร**

---

### 2.2 ❌ ไม่พิจารณา `<ac:layout>` เลย

Confluence spec page ที่ซับซ้อนมักใช้ **Page Layouts**:

```xml
<ac:layout>
  <ac:layout-section ac:type="two_equal">
    <ac:layout-cell>
      <h2>Section 3 - Left Content</h2>
      <p>Content in left column.</p>
    </ac:layout-cell>
    <ac:layout-cell>
      <h2>Section 4 - Right Content</h2>
      <p>Content in right column.</p>
    </ac:layout-cell>
  </ac:layout-section>
</ac:layout>
```

ปัญหา:
- `<h2>` อยู่ภายใน `<ac:layout-cell>` — **section boundary ข้าม layout cell ไม่ได้**
- ถ้า slice จาก `<h2>` ถึง `<h2>` ข้าม cell → **ทำลายโครงสร้าง layout ทั้งหมด**

Layout types ที่ต้องรู้จัก:

| `ac:type` | Cells |
|-----------|-------|
| `single` | 1 |
| `two_equal` | 2 |
| `two_left_sidebar` | 2 |
| `two_right_sidebar` | 2 |
| `three_equal` | 3 |
| `three_with_sidebars` | 3 |

---

### 2.3 ❌ Namespace Problem ไม่ได้พูดถึง

Confluence Storage Format จาก REST API คือ **XML fragment** ไม่ใช่ well-formed XML:

```xml
<!-- API ส่งมาแบบนี้ (ไม่มี namespace declaration) -->
<h2>Title</h2>
<ac:image><ri:attachment ri:filename="photo.png"/></ac:image>
```

ถ้าจะใช้ `@xmldom/xmldom` ต้อง **wrap ด้วย namespace** ก่อน:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<div xmlns:ac="http://www.atlassian.com/storage/ac"
     xmlns:ri="http://www.atlassian.com/storage/ri"
     xmlns:at="http://www.atlassian.com/storage/at">
  <!-- paste storage format here -->
</div>
```

ถ้าไม่ทำ → parser จะ throw "Undeclared namespace prefix" error

> [!WARNING]
> Requirement ไม่ได้พูดถึงเรื่องนี้เลย — ถ้าใช้ xmldom ตรง ๆ จะพังทันที

---

### 2.4 ❌ XHTML Entities

Confluence storage format ใช้ HTML entities ที่ XML parser ไม่รู้จัก:

```xml
<p>Price&nbsp;List</p>        <!-- &nbsp; ไม่ใช่ XML entity -->
<p>2024&ndash;2025</p>        <!-- &ndash; ไม่ใช่ XML entity -->
<p>&copy; Company</p>         <!-- &copy; ไม่ใช่ XML entity -->
```

XML parser จะ throw `SAXParseException: The entity 'nbsp' was referenced, but not declared`

ต้อง pre-process แปลงเป็น Unicode ก่อน หรือใส่ DTD definitions

---

### 2.5 ❌ `<h2>` ไม่ใช่ Pattern เดียวที่ใช้แบ่ง Section ในความเป็นจริง

Confluence spec documents ในโลกจริงอาจใช้:

| Pattern | ตัวอย่าง |
|---------|---------|
| `<h1>` เป็น section headers | เอกสารที่ไม่มี page title แยก |
| `<h2>` + `<h3>` ผสม | nested sections |
| `<ac:structured-macro ac:name="panel">` + title | ใช้ panel แทน heading |
| `<ac:structured-macro ac:name="expand">` | collapsible sections |
| `<hr/>` (horizontal rule) | บาง spec ใช้ `---` คั่น section |
| Table of Contents + anchor | ใช้ `<ac:structured-macro ac:name="toc">` |
| Numbered headings | `1.`, `2.`, `3.` ใน heading text |

Requirement สมมุติว่า "h2 = section" ซึ่ง **ใช้ได้กับ POC** แต่ต้อง acknowledge ว่าเป็นข้อจำกัด

---

### 2.6 ❌ ไม่มี Validation ว่า New Content ถูกต้อง

Requirement ตรวจเฉพาะ "non-target sections ไม่เปลี่ยน" แต่ **ไม่ตรวจว่า new content ที่ AI สร้างมาเป็น valid Confluence storage format**

ถ้า AI สร้าง:
```xml
<h2>Section 6</h2>
<p>New content <ac:image>  ← tag ไม่ปิด!
```

validator จะบอก "SAFE TO APPLY" เพราะ non-target sections ไม่เปลี่ยน → แต่ PUT ไป Confluence แล้ว **page จะพัง**

---

## 3. โครงสร้างภายในของ Confluence Storage Format (ที่ต้องรู้)

### 3.1 Namespace Hierarchy

```text
ac:  (Atlassian Confluence)
├── ac:structured-macro      ← macro container
│   ├── ac:parameter         ← macro parameter
│   ├── ac:rich-text-body    ← rich text body (can contain headings, images, etc.)
│   └── ac:plain-text-body   ← plain text body (e.g., code blocks) wrapped in CDATA
│
├── ac:image                 ← image container
│   └── ri:attachment        ← attachment reference
│       └── ri:page          ← (optional) cross-page reference
│
├── ac:link                  ← Confluence internal link
│   ├── ri:page              ← target page
│   ├── ri:attachment        ← target attachment
│   ├── ri:user              ← target user
│   ├── ri:url               ← target URL
│   ├── ac:plain-text-link-body  ← link text (CDATA)
│   └── ac:link-body         ← rich link text
│
├── ac:layout                ← page layout container
│   └── ac:layout-section    ← layout row
│       └── ac:layout-cell   ← layout column
│
├── ac:emoticon              ← emoji
├── ac:inline-comment-marker ← inline comments
├── ac:task-list             ← task lists
│   └── ac:task              ← individual task
└── ac:placeholder           ← placeholder text

ri:  (Resource Identifier)
├── ri:attachment            ← file attachment reference
├── ri:page                  ← page reference
├── ri:space                 ← space reference
├── ri:user                  ← user reference
├── ri:url                   ← URL reference
└── ri:content-entity        ← generic content reference
```

### 3.2 Common Macros ที่พบใน Spec Documents

```text
┌─────────────────────────┬──────────────────────────────────────────┐
│ Macro Name              │ ใช้ทำอะไร                                │
├─────────────────────────┼──────────────────────────────────────────┤
│ code                    │ Code blocks                              │
│ info / note / warning   │ Callout boxes                            │
│ tip                     │ Tip box                                  │
│ expand                  │ Collapsible sections                     │
│ panel                   │ Visual panel with title                  │
│ toc                     │ Table of Contents                        │
│ excerpt                 │ Reusable content excerpt                 │
│ include                 │ Include another page                     │
│ jira                    │ JIRA issue integration                   │
│ status                  │ Colored status lozenge                   │
│ drawio                  │ Draw.io diagrams                         │
│ gliffy                  │ Gliffy diagrams                          │
│ chart                   │ Data charts                              │
│ children                │ Child page listing                       │
│ pagetree                │ Page tree navigation                     │
│ details                 │ Page properties (key-value)              │
│ multiexcerpt            │ Named reusable excerpts                  │
│ anchor                  │ Named anchor for linking                 │
│ recently-updated         │ Recently updated content                 │
│ content-by-label        │ Content filtered by label                │
│ roadmap                 │ Roadmap visualization                    │
│ livesearch              │ Live search box                          │
│ section + column        │ Legacy layout (older than ac:layout)     │
└─────────────────────────┴──────────────────────────────────────────┘
```

### 3.3 Macros ที่มี `<ac:rich-text-body>` (อาจมี `<h2>` ซ้อนอยู่ภายใน)

```xml
<!-- expand macro -->
<ac:structured-macro ac:name="expand">
  <ac:parameter ac:name="title">Click to expand</ac:parameter>
  <ac:rich-text-body>
    <h2>This is NOT a top-level section!</h2>
    <p>This heading is inside the expand macro.</p>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- panel macro -->
<ac:structured-macro ac:name="panel">
  <ac:parameter ac:name="title">Important</ac:parameter>
  <ac:rich-text-body>
    <h2>Also not a section!</h2>
    <table>...</table>
  </ac:rich-text-body>
</ac:structured-macro>

<!-- note/info/warning/tip macros -->
<ac:structured-macro ac:name="note">
  <ac:rich-text-body>
    <h2>Note heading</h2>
    <p>Note content.</p>
  </ac:rich-text-body>
</ac:structured-macro>
```

> [!IMPORTANT]
> **กฎสำคัญ**: เฉพาะ `<h2>` ที่อยู่ระดับ top-level (ไม่ได้ซ้อนอยู่ใน `<ac:rich-text-body>`) เท่านั้นที่เป็น section heading จริง

---

## 4. แนวทางที่ผมแนะนำ (ปรับปรุงจาก Requirement เดิม)

### 4.1 Hybrid Approach: XML-aware Detection + String Slicing

```text
┌────────────────────────────────────────────────────────┐
│                 ขั้นตอน 1: Detection                    │
│                                                        │
│  ใช้ streaming parser (เช่น sax หรือ htmlparser2)       │
│  ที่ให้ source position (line, column, offset)         │
│  เพื่อ:                                                │
│   1. ติดตาม nesting depth                              │
│   2. ระบุว่า <h2> อยู่ top-level หรือใน macro          │
│   3. บันทึก start/end offset ของแต่ละ section          │
│                                                        │
│  ⚠️ ไม่ใช้ output ของ parser เป็น patched content      │
└──────────────────────┬─────────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────────┐
│                 ขั้นตอน 2: Patching                     │
│                                                        │
│  ใช้ string slicing ตาม offset ที่ได้จากขั้นตอน 1:     │
│                                                        │
│  patched = original.slice(0, section.start)             │
│          + newContent                                   │
│          + original.slice(section.end)                   │
│                                                        │
│  ✓ Byte-for-byte preservation ภายนอก target section     │
└──────────────────────┬─────────────────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────────────────┐
│                 ขั้นตอน 3: Validation                   │
│                                                        │
│  3a. Hash ของ non-target sections (เหมือน requirement)  │
│  3b. Asset counting (images, links, macros)             │
│  3c. ✨ NEW: Validate new content is well-formed XML    │
│  3d. ✨ NEW: Validate new content against Confluence    │
│      Content Body Conversion API (optional)             │
│  3e. ✨ NEW: Check <ac:layout> integrity               │
└────────────────────────────────────────────────────────┘
```

### 4.2 Section Detection Algorithm (ปรับปรุง)

```text
Algorithm: FindTopLevelSections(rawContent)

1. Initialize:
   - nestingDepth = 0
   - sections = []
   - currentSectionStart = null

2. Stream-parse the rawContent character by character:

3. When encountering opening tag:
   - If tag is <ac:rich-text-body> or <ac:layout-cell>:
       nestingDepth++

4. When encountering closing tag:
   - If tag is </ac:rich-text-body> or </ac:layout-cell>:
       nestingDepth--

5. When encountering <h2>:
   - IF nestingDepth == 0:
       → This is a REAL section heading
       → Record start offset
       → If there was a previous section, set its end offset to here
   - ELSE:
       → This is a NESTED heading, IGNORE it

6. After parsing all content:
   → Set the last section's end to content length

Return sections with their start/end offsets
```

### 4.3 สิ่งที่ต้องเพิ่มเข้าไปใน Validation

| Validation | Requirement เดิม | ที่ผมแนะนำเพิ่ม |
|------------|------------------|-----------------|
| Non-target section hash | ✓ มี | — |
| Asset counting | ✓ มี | — |
| **New content well-formedness** | ✗ ไม่มี | ✓ ตรวจว่า XML ถูกต้อง |
| **Layout integrity** | ✗ ไม่มี | ✓ ตรวจว่า `<ac:layout>` ไม่ถูกตัดขาด |
| **Macro balance** | ✗ ไม่มี | ✓ ตรวจว่า `<ac:structured-macro>` เปิด/ปิดครบ |
| **CDATA preservation** | ✗ ไม่มี | ✓ code blocks ใช้ CDATA |
| **Content validation via API** | ✗ ไม่มี | ✓ (optional) ใช้ Confluence Content Body Conversion API ตรวจ |

---

## 5. Cloud vs. Server/Data Center

| เรื่อง | Cloud | Server/Data Center |
|--------|-------|-------------------|
| API | v2 (recommended) + v1 | v1 only |
| body format | `storage` + `atlas_doc_format` (ADF/JSON) | `storage` only |
| body-format query | `?body-format=storage` (explicit required) | `?expand=body.storage` |
| Version handling | `version.number + 1` | `version.number + 1` |
| Auth | OAuth 2.0 / API token | Basic auth / personal token |
| `export_view` | ❌ ไม่มีใน v2 | ✓ มี |
| ADF staleness issue | ⚠️ อาจได้ version เก่า | N/A |

> [!IMPORTANT]
> Requirement ไม่ได้ระบุว่าเป็น **Cloud** หรือ **Server/Data Center** — ซึ่งมีผลต่อ API endpoint, authentication, และ format ที่ใช้ได้

---

## 6. ทางเลือกอื่นที่ควรพิจารณา

### 6.1 ADF (Atlassian Document Format) แทน Storage Format

```text
Pros:
  ✓ JSON-based → parse ง่ายกว่า XML
  ✓ มี structured tree → section detection แม่นยำกว่า
  ✓ เป็น native format ของ Confluence Cloud editor

Cons:
  ✗ Cloud only (Server/DC ไม่รองรับ)
  ✗ Double-serialization issue (JSON.stringify ซ้อน JSON.stringify)
  ✗ อาจได้ version เก่ากว่า storage format
  ✗ ไม่ทุก macro รองรับ ADF ได้ดี
```

**Verdict**: สำหรับ POC ที่ต้องรองรับทั้ง Cloud + Server → **Storage Format ดีกว่า** (ตามที่ requirement เลือกมาแล้ว)

### 6.2 Confluence Content Properties API

```text
แทนที่จะ patch เนื้อหาทั้ง section ใน storage body
→ เก็บ metadata ไว้ใน Content Properties แยก
→ ใช้ property key เป็น section identifier

Pros:
  ✓ ไม่ต้องแก้ body เลย สำหรับ metadata changes
  ✓ Atomic operations

Cons:
  ✗ ใช้ได้เฉพาะ metadata ไม่ใช่ content
  ✗ ไม่ตอบโจทย์ "แก้ไข content ของ section"
```

**Verdict**: ไม่เหมาะสำหรับ use case นี้

### 6.3 Confluence Forge App (Custom UI)

```text
สร้าง Forge app ที่มี custom editor
→ ใช้ Confluence REST API ภายใน app

Pros:
  ✓ Full control over editing experience
  ✓ Can enforce section-level editing

Cons:
  ✗ Overkill สำหรับ POC
  ✗ Requires Forge platform knowledge
```

**Verdict**: อนาคต ไม่ใช่ตอนนี้

---

## 7. สรุปความเห็น

### ✅ Requirement เดิมดีพอสำหรับ POC ไหม?

**ดีพอเป็นจุดเริ่มต้น** แต่มี **3 จุดที่ต้องแก้ก่อน build**:

| ลำดับ | ปัญหา | ความร้ายแรง | วิธีแก้ |
|-------|--------|-------------|---------|
| 1 | `<h2>` ใน macro ถูกนับเป็น section | 🔴 Critical | ใช้ nesting-aware parser |
| 2 | ไม่มี `<ac:layout>` handling | 🟡 High | Detect layout boundaries, ห้าม slice ข้าม cell |
| 3 | ไม่ validate new content | 🟡 High | เพิ่ม well-formedness check ก่อน apply |

### ❓ มีวิธีที่ดีกว่านี้ไหม?

**แกนหลัก (string slicing) เป็นวิธีที่ดีที่สุดแล้ว** สำหรับ byte-for-byte preservation ไม่ว่าจะใช้ XML parser ตัวไหนก็จะเปลี่ยน whitespace/encoding

สิ่งที่ต้องปรับคือ **วิธี detect section boundaries** — ต้องเป็น **nesting-aware** ไม่ใช่ flat text search

### 🧪 เหมาะจะทดสอบแบบไหน?

ดูหัวข้อถัดไป [Testing Strategy](#testing-strategy) (ถ้าต้องการให้ผมเขียนต่อ)
