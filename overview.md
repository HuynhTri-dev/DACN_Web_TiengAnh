# 📚 Tài liệu Chi Tiết: AI Core Microservice — Toàn Bộ Pipeline

> **Dự án:** DACN Web Tiếng Anh — AI Core Microservice  
> **Stack:** Node.js/Express + Neo4j (GraphRAG) + Ollama (Local LLM) + Gemini (Google AI)  
> **Port mặc định:** `5000`

---

## Tổng quan kiến trúc

```
Client (Frontend / Script)
         │
         ▼
   Express Server (server.js)
    ├─ POST /api/chat          → Chat Pipeline
    ├─ POST /api/ai/*          → Writing / Speaking Pipeline  (Protected: API Key)
    └─ GET/POST /api/graph/*   → Graph Management Pipeline
```

---

## 1. PIPELINE: AI CHAT (Hội thoại gia sư)

### Endpoint

```
POST /api/chat
Body: { message: string, history: [{role, content}][] }
```

### Luồng xử lý

```
[Client] → chat.js route → chat.service.js → Gemini 2.5 Flash → Response
```

### Chi tiết từng bước

| Bước | Mô tả                                                                       |
| ---- | --------------------------------------------------------------------------- |
| 1    | Client gửi `message` + `history` (lịch sử hội thoại)                        |
| 2    | Route `/api/chat` không yêu cầu API key (public)                            |
| 3    | `chat.service.js` format lại history sang chuẩn Gemini (`role: model/user`) |
| 4    | Khởi tạo chat session với `model.startChat({ history })`                    |
| 5    | Gửi tin nhắn mới qua `chat.sendMessage(message)`                            |
| 6    | Trả về text response                                                        |

### Cấu hình AI

- **Model:** `gemini-2.5-flash`
- **Temperature:** `0.9` (sáng tạo, thân thiện)
- **Max tokens:** 1000
- **System prompt:** Vai trò gia sư tiếng Anh "TestKiller", hỗ trợ cả Tiếng Việt và Tiếng Anh

---

## 2. PIPELINE: WRITING SCORING — Chấm điểm bài viết IELTS

### Endpoint

```
POST /api/ai/score/writing         → Chấm 1 bài
POST /api/ai/score/writing/exam    → Chấm batch Task 1 + Task 2
Body: { essay, question, type, studentId?, essayId? }
```

### Tổng quan luồng (10 Phase)

```
Essay Input
    │
    ▼
[Phase 0] Sentence Split (rule-based.service.js)
    │
    ├──────────────────────────────────┐
    ▼                                  ▼
[Phase 1A] Micro-Evaluator          [Phase 1B] Rule-Based Analysis
  (LLM: Ollama local)               (compromise NLP library)
  - Phát hiện lỗi từng câu          - Phân loại cấu trúc câu
  - Type, span, severity            - Linking words, academic words
    │                                  │
    └──────────────┬───────────────────┘
                   ▼
[Phase 1.5] Feature Builder (feature-builder.js)
  - Tổng hợp metrics từ 1A + 1B
  - error_density, TTR, advanced_vocab_count
  - paragraph_count, advanced_structure_count
                   │
                   ▼
[Phase 2.5] Band Constraint Engine (band-constraint.engine.js)
  - Tính Hard Caps cho 4 tiêu chí IELTS
  - Dựa trên: word count, fragment count, error density
                   │
          ┌────────┴────────┐
          ▼                 ▼
[Phase 3A] Vector Search   [Phase 3B] Graph Memory (nếu có studentId)
  - Tìm band descriptor    - Lấy lỗi lặp lại từ Neo4j
  - Từ Neo4j VectorStore   - Lấy điểm mạnh của học sinh
          │                 │
          └────────┬────────┘
                   ▼
[Phase 4] Context + Prompt Builder (context-builder.js + prompt.service.js)
  - Ghép Student History + Vector Knowledge
  - Inject Feature Map, Annotations, Hard Caps vào prompt
                   │
                   ▼
[Phase 5] LLM Call — Macro Judge
  - Gemini hoặc Ollama (theo llm.config.js)
  - Trả về JSON: overall_band, band_breakdown, feedback_vn, ...
                   │
                   ▼
[Phase 6] IELTS Math Fix
  - Tính lại overall_band theo công thức chuẩn IELTS
  - Làm tròn: ≥0.75 → +1.0, ≥0.25 → +0.5
                   │
                   ▼
[Phase 7] Triplet Extraction + Graph Update (async, non-blocking)
  - Trích xuất errors/strengths từ kết quả LLM
  - Cập nhật Neo4j: MAKES_ERROR (count++), HAS_STRENGTH
                   │
                   ▼
Response JSON: { overall_band, band_breakdown, feedback_vn,
                 annotated_text, feature_map, hard_caps_applied,
                 rag_debug_info, scaffolding_suggestions, ... }
```

### Phase 0 — Sentence Splitting

- **File:** `services/nlp/rule-based.service.js`
- Dùng thư viện `compromise` để tách câu
- Input: essay string → Output: `string[]`

### Phase 1A — Micro-Evaluator

- **File:** `services/ai/micro-evaluator.service.js`
- **Model:** Ollama local (`gpt-oss:20b-cloud` hoặc env `MICRO_MODEL_NAME`)
- **Xử lý song song:** Batch 5 câu/lần (`CHUNK_SIZE = 5`) bằng `Promise.all`
- Output mỗi câu: `{ errors: [{ type, span, start, end, severity, suggestion, explanation_vn }] }`
- **Anti-hallucination:** Dùng `_fixIndices()` — xác minh `span` có tồn tại thật trong câu không

### Phase 1B — Rule-Based Analysis

- **File:** `services/nlp/rule-based.service.js`
- Phân loại câu: `simple`, `compound`, `complex`
- Phát hiện advanced structures: PASSIVE_VOICE, CONDITIONAL, INVERSION, CLEFT_SENTENCE, RELATIVE_CLAUSE, PERFECT_TENSE
- Từ vựng học thuật: đối chiếu với `ACADEMIC_WORDS` set (được cập nhật từ Neo4j lúc boot)
- Fragment detection: câu bắt đầu bằng subordinator nhưng thiếu main verb

### Phase 1.5 — Feature Builder

- **File:** `services/rag/feature-builder.js`
- Tổng hợp toàn bộ metrics vào `feature_map`:

```json
{
  "grammar": { "error_density", "severity_breakdown", "dominant_error_types" },
  "sentence_structure": { "simple", "compound", "complex", "fragments", "advanced_structure_count" },
  "lexical_resource": { "type_token_ratio", "advanced_vocab_count" },
  "cohesion": { "total_linking_words", "overused" }
}
```

- Tạo `annotations[]` — mỗi câu kèm danh sách lỗi có vị trí start/end để frontend highlight

### Phase 2.5 — Band Constraint Engine

- **File:** `services/ai/band-constraint.engine.js`
- Tính Hard Cap (điểm tối đa) cho 4 tiêu chí:

| Tiêu chí             | Điều kiện → Cap                                                                   |
| -------------------- | --------------------------------------------------------------------------------- |
| Task Response        | < 100 từ → 4.0 \| < 250 từ → 5.0 \| 1 đoạn → 5.0                                  |
| Coherence & Cohesion | 1 đoạn → 4.0 \| > 1 fragment → 5.0                                                |
| Lexical Resource     | Không có advanced vocab hoặc TTR < 0.4 → 5.0                                      |
| GRA                  | error_density > 10% → 4.0 \| ≥ 3 major errors → 5.0 \| Ít complex sentences → 6.0 |

### Phase 3A — Vector Search

- **File:** `services/rag/vector.service.js`
- Dùng `Neo4jVectorStore` + Ollama `nomic-embed-text` (768 dimensions)
- Query: tìm kiếm theo loại lỗi chủ đạo (dominant_error_types)
- Trả về top-6 chunks liên quan từ knowledge base

### Phase 3B — Graph Memory Retrieval

- **File:** `services/graph/memory.service.js`
- Query Neo4j: lấy top-5 lỗi lặp nhiều nhất (`MAKES_ERROR` relationship)
- Lấy top-3 điểm mạnh (`HAS_STRENGTH` relationship)
- Chỉ chạy nếu có `studentId` trong request

### Phase 4 — Prompt Builder

- **File:** `services/ai/prompt.service.js`
- Inject vào prompt:
  - `FEATURE MAP` (JSON toàn bộ metrics)
  - `ANNOTATED ESSAY` (danh sách lỗi từng câu)
  - `HARD CAPS` (giới hạn điểm)
  - Student History + IELTS Knowledge (từ Vector + Graph)
- Hỗ trợ guidance theo từng loại bài: `bar_chart`, `line_graph`, `opinion`, `discussion`, `problem_solution`...
- LLM có **Veto Power**: được phép từ chối lỗi của rule-based nếu thấy câu thực sự đúng

### Phase 5 — LLM Call (Macro Judge)

- Provider: theo `llm.config.js` → `gemini` hoặc `ollama`
- Default: Ollama `gpt-oss:20b-cloud`
- Trả về JSON chuẩn:

```json
{
  "overall_band": 6.5,
  "band_breakdown": { "task_response", "coherence_cohesion", "lexical_resource", "grammatical_range_accuracy" },
  "feedback_vn": "...",
  "evidence_based_justification_vn": { ... },
  "advanced_vocabulary": [{ "word", "level", "context", "meaning_vn" }],
  "strengths": [...], "weaknesses": [...],
  "scaffolding_suggestions": [{ "original", "improved", "logic" }],
  "grammar_errors_found": [...]
}
```

### Phase 6 — IELTS Math Fix

```js
average = (TR + CC + LR + GRA) / 4
fraction ≥ 0.75  → ceil to .0
fraction ≥ 0.25  → round to .5
otherwise        → floor to .0
```

### Phase 7 — Graph Update (Async)

- **File:** `services/graph/memory.service.js` → `updateStudentMemory()`
- Chạy bất đồng bộ (non-blocking với `.catch()`)
- Tạo node `Student`, `Essay`, `ErrorType`, `Strength`
- Dùng `APOC` (`apoc.merge.node`, `apoc.merge.relationship`) để upsert
- Cập nhật `MAKES_ERROR.count++` và `HAS_STRENGTH.score += 0.1`

---

## 3. PIPELINE: SPEAKING SCORING — Chấm điểm Speaking IELTS

### Endpoint

```
POST /api/ai/score/speaking
Body: { transcript, question, part }
```

### Luồng xử lý

```
Transcript → speaking.service.js → Gemini 2.0 Flash → JSON Response
```

### Chi tiết

- **File:** `services/speaking.service.js`
- **Model:** `gemini-2.0-flash` (temperature: 0.2 — chính xác)
- **Input:** transcript văn bản từ speech-to-text
- **Output JSON:**

```json
{
  "overall_band": 7.0,
  "band_breakdown": { "fluency_coherence", "lexical_resource", "grammatical_range", "pronunciation" },
  "filler_words": [...], "filler_count": 8,
  "repeated_words": [...],
  "pronunciation_issues": [{ "word", "your", "correct" }],
  "advanced_vocabulary_used": [...],
  "feedback_vn": "...",
  "strengths": [...], "weaknesses": [...]
}
```

- Không có GraphRAG memory (không personalized theo student)
- Không có Rule-Based hay Feature Builder

---

## 4. PIPELINE: KNOWLEDGE INGESTION — Nạp tri thức vào Neo4j

### 4A. Ingest từ Markdown (ingest-md.js + graph.service.js)

```
/md/band_descriptors/**/*.md
        │
        ▼
[Script] scripts/ingest-md.js
        │
        ▼
graph.service.js → ingestMasterKnowledge(text, category)
        │
    ┌───┴───────────────────────┐
    ▼                           ▼
[Phase 1] Chunking + Vector     [Phase 2] Triplet Extraction
  RecursiveCharacterTextSplitter  Gemini 2.5-flash phân tích
  chunkSize=500, overlap=50       Tìm Subject → Rel → Object
  → OllamaEmbeddings              ALLOWED LABELS: Concept,
  → Neo4jVectorStore              GrammarPoint, VocabLevel,
  → KnowledgeChunk nodes          IELTS_Criteria, BandScore...
    │                              │
    └────────────────┬─────────────┘
                     ▼
[Phase 3] Link Graph ↔ Chunk
  KnowledgeChunk -[:MENTIONS]-> KnowledgePoint
  SET category = parent folder name
```

**Category mapping:** Tên thư mục cha = category label (vd: `band_descriptors`, `grammar`)

### 4B. Ingest Grammar từ Markdown (grammar_to_graph.py)

```
/md/grammar/**/*.md
        │
        ▼
GrammarGraphBuilder (Python)
  - Parse YAML frontmatter (metadata)
  - Tạo Grammar nodes trong Neo4j
  - Tạo RELATED_TO relationships từ field 'related_to' trong metadata
```

**Node schema:** `Grammar { filename, title, content, complexity, tags }`

### 4C. Ingest Oxford Dictionary (jsonl_to_graph.py)

```
dictionary_data.jsonl + oxford_levels.json + ielts_topics.json
        │
        ▼
DictionaryGraphBuilder (Python)
  - Đọc từng dòng JSONL (1 từ = 1 dòng)
  - Tạo Word node với level (A1/A2/B1/B2/C1/C2) + is_academic
  - Link sang Topic nodes
  - Tạo PartOfSpeech, Definition, SYNONYM_OF, ANTONYM_OF
  - Xử lý Tenses (HAS_PAST_TENSE, HAS_PAST_PARTICIPLE)
  - Xử lý Derivatives (DERIVED_FROM, DERIVES)
  - SAU KHI XONG → Gọi API: POST /api/graph/sync-vocab
        │
        ▼
/api/graph/sync-vocab → getAllWordNames() → setAcademicWords()
```

### 4D. Seed Ontology (seed-neo4j.js)

Script chạy 1 lần để xây dựng khung ontology IELTS 4 tầng:

| Tầng                | Nội dung                                                     |
| ------------------- | ------------------------------------------------------------ |
| L1 Core Standards   | IELTS_Criteria (TR/CC/LR/GRA), BandScore (1.0 → 9.0)         |
| L2 Expert Knowledge | GrammarPoint, VocabLevel → liên kết với Criteria + BandScore |
| L3 Diagnostic       | ErrorType → REFERS_TO → KnowledgePoint                       |
| L4 Student Data     | Student, Essay, MAKES_ERROR, HAS_STRENGTH                    |

---

## 5. PIPELINE: HYBRID QUERY (Graph + Vector Search)

### Trong graph.service.js → hybridQuery()

```
Query text
    │
    ▼
[Step 1] Full-text search trên KnowledgeChunk
  db.index.fulltext.queryNodes("knowledge_chunks", text)
  → Tìm chunks phù hợp
  → MATCH chunk -[:MENTIONS]-> KnowledgePoint
    │
    ▼
[Step 2] Graph Expansion từ các KnowledgePoint tìm được
  MATCH (p)-[r:DEFINES|REQUIRED_FOR|EXEMPLIFIES|SYNONYM_OF]-(related)
  → "Leo" qua các quan hệ để tìm kiến thức liên quan
    │
    ▼
[Step 3] Format thành string context:
  "--- RELATIVE KNOWLEDGE FROM GRAPH ---
   - [passive voice] EXEMPLIFIES [ielts_criteria]
   - ..."
```

---

## 6. PIPELINE: STUDENT PROFILE & ESSAY ANALYSIS (graph.service.js)

### analyzeEssay()

Phiên bản đầy đủ (legacy) trong GraphRAGService:

```
1. getStudentHistory() → Lỗi lặp từ Neo4j
2. hybridQuery(essay)  → RAG context
3. extractTriplets()   → LLM phân tích essay → JSON triplets
4. Update Graph:
   Student -[:WROTE]-> Essay
   Essay   -[:CONTAINS]-> Concept/ErrorType/Vocabulary
   Student -[:MAKES_ERROR]-> ErrorType (count++)
   Student -[:MASTERED]->   Vocabulary
   Student -[:HAS_STRENGTH]-> Strength
```

### getStudentReport()

Trả về top-5 errors + top-5 strengths của một student.

### getReasoningPath()

Truy vết đường đi từ Essay → IELTS_Criteria qua tối đa 3 bước quan hệ.

---

## 7. API ENDPOINTS — Bản đồ tổng hợp

| Method | Endpoint                         | Auth       | Service             | Mô tả                    |
| ------ | -------------------------------- | ---------- | ------------------- | ------------------------ |
| POST   | `/api/chat`                      | ❌         | chat.service.js     | Chat với gia sư AI       |
| POST   | `/api/ai/score/writing`          | ✅ API Key | writing.service.js  | Chấm 1 bài viết          |
| POST   | `/api/ai/score/writing/exam`     | ✅ API Key | writing.service.js  | Chấm batch Task1+Task2   |
| POST   | `/api/ai/score/speaking`         | ✅ API Key | speaking.service.js | Chấm Speaking            |
| POST   | `/api/graph/sync-vocab`          | ❌         | graph.service.js    | Đồng bộ từ vựng từ Neo4j |
| GET    | `/api/graph/student-profile/:id` | ❌         | memory.service.js   | Lấy hồ sơ học viên       |
| GET    | `/health`                        | ❌         | -                   | Health check             |
| GET    | `/list-models`                   | ❌         | Google AI API       | Liệt kê Gemini models    |

---

## 8. KHỞI ĐỘNG HỆ THỐNG (Boot Sequence)

```
server.js khởi động
    │
    ▼
1. graphService.init()           → Kết nối Neo4j (retry 3 lần, mỗi 3s)
    │
    ▼
2. graphService.getAllWordNames() → Lấy tất cả Word nodes từ Neo4j
    │
    ▼
3. ruleBasedService.setAcademicWords(wordNames) → Nạp từ vựng vào bộ nhớ
    │
    ▼
4. ruleBasedService.bootstrapFromMarkdown(/md)  → Đọc grammar/*.md
   - _parseGrammarRules()   → Tìm **keyword** trong bảng Markdown
   - _parseTopicVocabulary() → Tìm **word** trong file vocab
    │
    ▼
Server sẵn sàng ✅
```

---

## 9. SCRIPTS UTILITY

| Script                                | Ngôn ngữ | Mục đích                                                |
| ------------------------------------- | -------- | ------------------------------------------------------- |
| `scripts/seed-neo4j.js`               | JS       | Khởi tạo ontology IELTS 4 tầng từ đầu                   |
| `scripts/ingest-md.js`                | JS       | Nạp band_descriptors/\*.md vào Neo4j (Vector + Triplet) |
| `scripts/check-graph.js`              | JS       | Kiểm tra thống kê Node/Relationship trong Neo4j         |
| `scripts/fix-category.js`             | JS       | Fix category bị thiếu trong các node                    |
| `scripts/grammar/grammar_to_graph.py` | Python   | Sync grammar MD → Neo4j Grammar nodes                   |
| `scripts/word/jsonl_to_graph.py`      | Python   | Nạp Oxford dictionary JSONL → Neo4j Word graph          |
| `scripts/word/scraper.py`             | Python   | Crawl dữ liệu từ điển từ API                            |
| `scripts/word/extract_oxford.py`      | Python   | Trích xuất Oxford levels                                |

---

## 10. NEO4J SCHEMA — Tổng hợp Node Labels & Relationships

### Node Labels

| Label            | Ý nghĩa                                       |
| ---------------- | --------------------------------------------- |
| `IELTS_Criteria` | 4 tiêu chí: TR, CC, LR, GRA                   |
| `BandScore`      | Mức band 1.0 → 9.0                            |
| `KnowledgePoint` | Điểm kiến thức (GrammarPoint / VocabLevel)    |
| `KnowledgeChunk` | Đoạn văn bản gốc từ MD (có vector embedding)  |
| `ErrorType`      | Loại lỗi (Subject-Verb Error, Tense Shift...) |
| `Strength`       | Điểm mạnh của học sinh                        |
| `Student`        | Học sinh                                      |
| `Essay`          | Bài làm                                       |
| `Word`           | Từ vựng Oxford                                |
| `Definition`     | Định nghĩa từ                                 |
| `PartOfSpeech`   | Loại từ (noun, verb...)                       |
| `Topic`          | Chủ đề IELTS                                  |
| `Grammar`        | Bài học ngữ pháp từ Markdown                  |

### Relationships chính

| Relationship       | Từ → Đến                        | Ý nghĩa                        |
| ------------------ | ------------------------------- | ------------------------------ |
| `PART_OF`          | KnowledgePoint → IELTS_Criteria | Kiến thức thuộc tiêu chí nào   |
| `REQUIRED_FOR`     | KnowledgePoint → BandScore      | Cần để đạt band mấy            |
| `MENTIONS`         | KnowledgeChunk → KnowledgePoint | Chunk đề cập khái niệm nào     |
| `EXEMPLIFIES`      | Essay/Concept → KnowledgePoint  | Minh họa quy tắc               |
| `REFERS_TO`        | ErrorType → KnowledgePoint      | Lỗi này ảnh hưởng tiêu chí nào |
| `WROTE`            | Student → Essay                 | Học sinh nộp bài               |
| `MAKES_ERROR`      | Student → ErrorType             | Lỗi lặp lại (có count)         |
| `HAS_STRENGTH`     | Student → Strength              | Điểm mạnh (có score)           |
| `CONTAINS`         | Essay → Concept/ErrorType       | Bài làm chứa khái niệm/lỗi     |
| `MASTERED`         | Student → Vocabulary            | Từ vựng đã dùng (có count)     |
| `SYNONYM_OF`       | Word → Word                     | Đồng nghĩa                     |
| `ANTONYM_OF`       | Word → Word                     | Trái nghĩa                     |
| `BELONGS_TO_TOPIC` | Word → Topic                    | Từ thuộc chủ đề IELTS          |
| `RELATED_TO`       | Grammar → Grammar               | Ngữ pháp liên quan nhau        |

---

## 11. LUỒNG DỮ LIỆU TỔNG THỂ

```
                    ┌─────────────────────────────┐
                 W   │  OFFLINE INGESTION SCRIPTS  │
                    │                             │
  oxford.jsonl ─────┤ jsonl_to_graph.py           │
  /md/grammar ──────┤ grammar_to_graph.py         │
  /md/band_desc ────┤ ingest-md.js (hybrid)       │
  seed ontology ────┤ seed-neo4j.js               │
                    └──────────────┬──────────────┘
                                   │ Write to
                                   ▼
                           ┌───────────────┐
                           │    Neo4j DB   │
                           │  (GraphRAG)   │
                           └───────┬───────┘
                                   │ Read by
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
            Graph Memory    Vector Search    Sync Vocab
            (memory.svc)   (vector.svc)    (boot time)
                    │              │              │
                    └──────────────┼──────────────┘
                                   │
                                   ▼
                           Writing Pipeline
                        (writing.service.js)
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  Response to Frontend        │
                    │  overall_band, feedback_vn,  │
                    │  annotated_text, feature_map │
                    └──────────────────────────────┘
```
