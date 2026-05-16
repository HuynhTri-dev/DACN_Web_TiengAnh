# Đánh Giá Tính Khả Thi & Điểm Cần Cải Thiện

## Hệ Thống Chấm Điểm Bài Viết IELTS/TOEIC

### (`writing.service.js` + Toàn bộ Pipeline)

---

## 1. Tổng Quan Kiến Trúc

```mermaid
graph TD
    A[Essay Input] --> B[Pre-processing\nsplitSentences]
    B --> C1[Phase 1A\nMicro-Evaluator\nOllama LLM/câu]
    B --> C2[Phase 1B\nRule-Based\ncompromise NLP]
    C1 --> D[Phase 1.5\nFeature Builder\nNormalized Metrics]
    C2 --> D
    D --> E[Phase 2.5\nBand Constraint Engine\nHard Caps]
    D --> F1[Vector RAG\nChromaDB]
    F1 --> G[Prompt Injection]
    E --> G
    F1 --> G
    F2[Graph Memory\nNeo4j] --> G
    G --> H[LLM Call\nGemini / Ollama]
    H --> I[Post-Processing\nIELTS Math Fix]
    I --> J[Triplet Extraction\nGraph Update]
    J --> K[Final Result JSON]
```

---

## 2. Đánh Giá Tính Khả Thi (Feasibility Analysis)

### ✅ 2.1. Những Điểm Đã Làm Tốt

| Thành phần                                   |  Đánh giá  | Lý do                                                                                                                       |
| :------------------------------------------- | :--------: | :-------------------------------------------------------------------------------------------------------------------------- |
| **IELTS Math Fix** (`calculateIELTSOverall`) | ⭐⭐⭐⭐⭐ | Chuẩn xác 100% theo quy tắc IDP. Override hoàn toàn logic toán học của LLM — đây là **must-have** mà nhiều hệ thống bỏ sót. |
| **Hard Caps Engine**                         |  ⭐⭐⭐⭐  | Logic khống chế điểm rõ ràng, có sự kết hợp cả Accuracy lẫn Range. Chống được "ảo giác chấm điểm" của LLM.                  |
| **Concurrent Chunking** (Micro-Evaluator)    |  ⭐⭐⭐⭐  | Xử lý song song 5 câu/lần là chiến lược hợp lý để cân bằng tốc độ và tải server.                                            |
| **Severity Override** (Feature Builder)      |  ⭐⭐⭐⭐  | Không tin hoàn toàn vào small-LLM để phân loại severity — đây là quyết định kiến trúc đúng đắn.                             |
| **Hybrid RAG** (Vector + Graph)              |  ⭐⭐⭐⭐  | Kết hợp kiến thức tĩnh (ChromaDB) + lịch sử động (Neo4j) là mô hình cá nhân hóa mạnh.                                       |
| **Span Hallucination Fix** (`_fixIndices`)   |  ⭐⭐⭐⭐  | Dùng `indexOf(span)` để tìm lại vị trí thực là cách khắc phục hallucination LLM thực tế và hiệu quả.                        |
| **LLM Veto Power** (Prompt Design)           |  ⭐⭐⭐⭐  | Cho LLM quyền bác bỏ Rule-Based annotations là thiết kế thông minh, tránh false positive.                                   |

---

## 3. Các Vấn Đề Cần Cải Thiện (Improvement Points)

### 🔴 CRITICAL — Cần xử lý trước khi ra Production

---

#### 3.1. [CRITICAL] Thiếu Hoàn Toàn Logic TOEIC

**Vấn đề:**  
`writing.service.js` và `prompt.service.js` chỉ xây dựng cho IELTS (Task 1/Task 2). TOEIC Writing có rubric khác hoàn toàn:

| Tiêu chí       | IELTS                       | TOEIC Writing                                            |
| :------------- | :-------------------------- | :------------------------------------------------------- |
| Thang điểm     | 0–9 (0.5 increment)         | 0–8 (Part 1: Sentence), 0–200 (Overall)                  |
| Các band       | TR, CC, LR, GRA             | Question Response, Sentence Quality, Opinion Development |
| Làm tròn       | Quy tắc 0.25/0.75           | Không có — dùng E-rater scoring                          |
| Độ dài yêu cầu | Task 1: 150w / Task 2: 250w | Part 1: 1 câu / Part 2: >= 3 câu / Part 3: 300w          |

**Hậu quả hiện tại:** Nếu người dùng nộp bài TOEIC, hệ thống sẽ áp dụng sai rubric IELTS, cho ra điểm sai hoàn toàn.

**Đề xuất:**

```javascript
// prompt.service.js — Thêm TOEIC routing
const TOEIC_TYPES = ["toeic-part1", "toeic-part2", "toeic-part3"];

function buildWritingPrompt(essay, question, type, ...) {
  if (TOEIC_TYPES.includes(type)) {
    return buildTOEICPrompt(essay, question, type, ...);
  }
  return buildIELTSPrompt(essay, question, type, ...); // existing
}
```

```javascript
// band-constraint.engine.js — TOEIC caps riêng
calculateTOEICCaps(featureMap, partType) {
  // Part 1: chỉ đánh giá 1 câu duy nhất, cap ở 3
  // Part 3: yêu cầu 300+ words, opinion rõ ràng
}
```

---

#### 3.2. [CRITICAL] Bug Logic trong `extractTripletsFromResult`

**Vị trí:** `context-builder.js` — Lines 71–80

**Vấn đề:**

```javascript
// BUG: grammar_errors_found trong JSON_TEMPLATE là mảng string
// "grammar_errors_found": ["Lỗi 1", "Lỗi 2"]
// Nhưng code lại access ge.error && ge.type — đây là object property không tồn tại!

for (const ge of grammarErrors) {
  if (ge.error && ge.type) { // ge là string, không phải object -> LUÔN LUÔN false
    triplets.push(...);
  }
}
```

**Kết quả:** Toàn bộ `grammar_errors_found` triplets **không bao giờ được lưu vào Neo4j**. Graph Memory mất đi nguồn dữ liệu lỗi ngữ pháp quan trọng nhất.

**Đề xuất — Option A (khuyến nghị): Sửa JSON_TEMPLATE để trả về objects:**

```javascript
// prompt.service.js — JSON_TEMPLATE
"grammar_errors_found": [
  { "type": "SVA", "error": "Subject-verb disagreement in sentence 2", "sentence": "..." }
]
```

**Đề xuất — Option B: Sửa context-builder.js để handle string:**

```javascript
for (const ge of grammarErrors) {
  if (typeof ge === "string" && ge.trim()) {
    triplets.push({
      subject: { label: "Essay", name: "current_essay" },
      relationship: "HAS_GRAMMAR_ERROR",
      object: { label: "ErrorType", name: ge.toLowerCase().trim() },
    });
  }
}
```

> **Lưu ý:** Option A cần update cả Prompt lẫn context-builder cùng lúc để tránh breaking change.

---

#### 3.3. [CRITICAL] Micro-Evaluator Bottleneck — Blocking Pipeline

**Vấn đề:**  
`processSentences` trong Micro-Evaluator là **sequential chunking** (xử lý từng chunk rồi await), không phải true async parallel:

```javascript
// Hiện tại: Sequential chunks
for (let i = 0; i < total; i += CHUNK_SIZE) {
  const chunkResults = await Promise.all(chunkPromises); // Đợi chunk 1 xong mới làm chunk 2
  results.push(...chunkResults);
}
```

Với bài 20 câu + Chunk 5: cần 4 vòng await tuần tự. Nếu mỗi câu mất 2s → tổng = **8–10s chỉ riêng Micro-Evaluator**.

Ngoài ra, Phase 1A và Phase 1B hiện chạy **tuần tự** dù hoàn toàn độc lập:

```javascript
// Hiện tại: Tuần tự
const microResults = await microEvaluator.processSentences(sentences); // 8-10s
const ruleResults = sentences.map(...); // 0.1s — chờ vô lý
```

**Đề xuất:**

```javascript
// Cải thiện: Chạy song song Phase 1A và 1B
const [microResults, ruleResults] = await Promise.all([
  microEvaluator.processSentences(sentences),
  Promise.resolve(
    sentences.map((sent, idx) => ruleBased.analyzeSentence(sent, idx)),
  ),
]);
```

---

### 🟡 IMPORTANT — Nên xử lý trong Sprint tiếp theo

---

#### 3.4. [IMPORTANT] TTR Không Đủ Tin Cậy Cho IELTS Scoring

**Vấn đề:**  
`calculateTTR` dùng `uniqueWords / totalWords` — đây là **raw TTR**, bị ảnh hưởng nặng bởi độ dài bài:

- Bài 100 chữ → TTR ~0.7 (tự nhiên cao)
- Bài 400 chữ → TTR ~0.4 (tự nhiên thấp hơn dù từ vựng phong phú hơn)

Constraint engine lại cap LR khi `ttr < 0.4` — **hệ thống phạt học viên viết bài dài hơn**.

**Đề xuất — MSTTR (Mean Segmental TTR):**

| Metric              | Mô tả                                               | Khi nào dùng            |
| :------------------ | :-------------------------------------------------- | :---------------------- |
| **MSTTR**           | Tính TTR trên các đoạn 100-word, rồi lấy trung bình | Bài > 200 chữ           |
| **Herdan's C**      | `log(types) / log(tokens)`                          | Ổn định hơn theo độ dài |
| **Lexical Density** | Tỷ lệ content words / total words                   | Đơn giản, hiệu quả      |

```javascript
// rule-based.service.js
calculateMSTTR(text, segmentSize = 100) {
  const words = text.toLowerCase().match(/\b\w+\b/g) || [];
  if (words.length < segmentSize) return this.calculateTTR(text); // Fallback

  const segments = [];
  for (let i = 0; i + segmentSize <= words.length; i += segmentSize) {
    const seg = words.slice(i, i + segmentSize);
    const unique = new Set(seg);
    segments.push(unique.size / seg.length);
  }
  return segments.reduce((a, b) => a + b, 0) / segments.length;
}
```

---

#### 3.5. [IMPORTANT] Graph Triplets Schema Quá Yếu — Mất Thông Tin

**Vấn đề:**  
Triplets hiện tại không lưu:

- **Điểm số** của bài viết → không thể đánh giá tiến bộ theo thời gian
- **Thời điểm** xảy ra lỗi → không thể phân biệt lỗi cũ vs lỗi mới
- **Ngữ cảnh cụ thể** → lỗi "SVA" ở câu nào, topic gì

**Ví dụ triplet hiện tại (quá chung chung):**

```
(Essay:current_essay) -[HAS_ERROR]-> (ErrorType:subject-verb agreement issues)
```

**Đề xuất schema cải thiện:**

```javascript
// context-builder.js — enriched triplets
triplets.push({
  subject: { label: "Student", id: studentId },
  relationship: "MADE_ERROR_IN",
  object: {
    label: "ErrorInstance",
    errorType: ge.type, // "SVA"
    errorText: ge.error, // "Student use..."
    sentence: ge.sentence, // câu chứa lỗi
    essayId: essayId,
    band: result.overall_band, // 5.5
    topic: type, // "ielts-task2"
    timestamp: new Date().toISOString(),
  },
});
```

---

#### 3.6. [IMPORTANT] `compromise` NLP Yếu với Câu Học Thuật

**Vấn đề:**  
`compromise` là thư viện NLP nhẹ, được thiết kế cho văn bản thông thường (conversational). Với văn IELTS học thuật:

- **Fragment detection sai**: Câu như _"Given that economic growth is unstable, it is necessary..."_ bị classify là Fragment vì bắt đầu bằng clause phụ.
- **Verb count sai**: Không nhận dạng đúng participle phrases, gerunds trong academic writing.
- **RELATIVE_CLAUSE regex**: Pattern `\b(who|whom|whose|which|that)\b` sẽ match cả "that" trong "I believe that..." → false positive cho Complex sentence.

**Đề xuất:**

1. **Ngắn hạn**: Mở rộng `startWords` trong fragment check, thêm whitelist cho academic openers như "Given that", "Provided that".
2. **Dài hạn**: Tích hợp `wink-nlp` hoặc `natural` cho POS tagging chính xác hơn; hoặc call LanguageTool API cho grammar checking.

---

#### 3.7. [IMPORTANT] Không Có Error Handling Cho Prompt Quá Dài

**Vấn đề:**  
Prompt được inject toàn bộ `feature_map` và `annotations` dưới dạng `JSON.stringify`. Với bài viết 400+ từ có nhiều lỗi:

- `annotations` có thể chứa 50+ objects
- Prompt có thể vượt **32K tokens** của Gemini Flash → API error

**Đề xuất:**

```javascript
// prompt.service.js
const MAX_ANNOTATION_COUNT = 20;
const truncatedAnnotations = annotations
  .filter((a) => a.annotations.length > 0) // Chỉ lấy câu có lỗi
  .slice(0, MAX_ANNOTATION_COUNT);

// Loại bỏ advanced_words list nếu quá dài
const compactFeatureMap = {
  ...featureMap,
  lexical_resource: {
    ...featureMap.lexical_resource,
    advanced_words: featureMap.lexical_resource.advanced_words?.slice(0, 10), // Top 10 only
  },
};
```

---

### 🔵 ENHANCEMENT — Cải thiện chất lượng dài hạn

---

#### 3.8. [ENHANCEMENT] Thiếu Score Confidence Interval

**Vấn đề:**  
Hệ thống trả về điểm đơn lẻ (e.g., `6.0`) nhưng không có thông tin về **độ tin cậy**. Người dùng không biết điểm có ổn định không.

**Đề xuất:**

```javascript
// post-processing trong writing.service.js
result.score_confidence = {
  band: result.overall_band,
  range_low: Math.max(
    0,
    result.overall_band - (hardCaps.reasons.length > 0 ? 0.5 : 0),
  ),
  range_high: Math.min(9, result.overall_band + 0.5),
  confidence_level: hardCaps.reasons.length === 0 ? "HIGH" : "MEDIUM",
  note:
    hardCaps.reasons.length > 0
      ? "Score may vary +/-0.5 due to hard caps applied"
      : "Score is stable",
};
```

---

#### 3.9. [ENHANCEMENT] Agent Memory Không Lưu Điểm Mạnh Theo Dạng Bài

**Vấn đề:**  
Strengths triplet lưu text chung chung, không biết là Task 1 hay Task 2, IELTS hay TOEIC → context lẫn lộn khi retrieve.

**Đề xuất:**

```javascript
// context-builder.js — typed strengths
{
  subject: { label: "Student", id: studentId },
  relationship: "HAS_STRENGTH_IN",
  object: {
    label: "Strength",
    name: s.toLowerCase().trim(),
    examType: type,          // "ielts-task2"
    band: overall_band,      // 7.0
    timestamp: new Date().toISOString()
  }
}
```

---

#### 3.10. [ENHANCEMENT] Thiếu Rate Limiting & Queue cho Micro-Evaluator

**Vấn đề:**  
Nếu nhiều học viên nộp bài cùng lúc, hệ thống sẽ spawn hàng chục concurrent requests tới Ollama → server crash.

**Đề xuất — dùng `p-queue`:**

```javascript
// micro-evaluator.service.js
const PQueue = require('p-queue');
this.queue = new PQueue({ concurrency: 10 }); // Tối đa 10 câu across ALL users

async analyzeSentence(sentence) {
  return this.queue.add(() => this._doAnalyze(sentence));
}
```

---

## 4. Bảng Tóm Tắt Ưu Tiên

| #    | Vấn đề                             |     Mức độ     | Ảnh hưởng                              | Effort |
| :--- | :--------------------------------- | :------------: | :------------------------------------- | :----: |
| 3.1  | Thiếu logic TOEIC                  |  🔴 Critical   | Sai kết quả hoàn toàn cho TOEIC        |   M    |
| 3.2  | Bug triplet extraction             |  🔴 Critical   | Graph Memory không học từ lỗi ngữ pháp |   S    |
| 3.3  | Phase 1A/1B tuần tự                |  🔴 Critical   | Latency cao (~8-10s bottleneck)        |   S    |
| 3.4  | Raw TTR không ổn định              |  🟡 Important  | Chấm LR sai với bài dài                |   M    |
| 3.5  | Triplet schema yếu                 |  🟡 Important  | Mất dữ liệu học tập có ngữ cảnh        |   M    |
| 3.6  | `compromise` yếu với academic text |  🟡 Important  | Fragment detection false positive      |   L    |
| 3.7  | Prompt token overflow              |  🟡 Important  | API error với bài dài + nhiều lỗi      |   S    |
| 3.8  | Thiếu Score Confidence             | 🔵 Enhancement | UX thiếu transparency                  |   S    |
| 3.9  | Strength thiếu exam context        | 🔵 Enhancement | Context lẫn lộn khi retrieve           |   S    |
| 3.10 | Thiếu Rate Limiting                | 🔵 Enhancement | Server crash khi nhiều user            |   M    |

> **Effort**: S = < 1 ngày | M = 2–4 ngày | L = 1 tuần+

---

## 5. Kết Luận

**Tính Khả Thi Tổng Thể: ✅ KHẢ THI CAO** — Kiến trúc Hybrid Micro-Macro là hướng đi đúng và không phổ biến trên thị trường. Các thành phần cốt lõi (Hard Cap Engine, IELTS Math Fix, Span Fix, Graph Memory) đã được thiết kế tốt hơn nhiều so với các hệ thống chấm bài đơn giản chỉ dùng LLM thuần túy.

**Rủi ro chính cần giải quyết ngay:**

1. 🔴 **Bug triplet** → Graph Memory trống rỗng cho lỗi grammar
2. 🔴 **Latency** → UX tệ khi pipeline mất 10s+
3. 🔴 **TOEIC gap** → Nếu sản phẩm hướng tới TOEIC users

Sau khi xử lý 3 critical items trên, hệ thống sẽ sẵn sàng cho production với quality ngang tầm các platform luyện thi thương mại.
