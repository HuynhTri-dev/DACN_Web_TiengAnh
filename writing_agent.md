# Phân tích Chi tiết Logic của Writing Service (`writing.service.js`)

Hệ thống đánh giá bài viết sử dụng kiến trúc **Hybrid Micro-Macro**, kết hợp giữa phân tích ngôn ngữ học định lượng (Rule-based) và đánh giá định tính (LLM).

## 1. Bảng Phân tích Luồng Logic (Pipeline Phases)

| Giai đoạn | Logic Xử lý | Thành phần tham gia | Mục tiêu |
| :--- | :--- | :--- | :--- |
| **1. Pre-processing** | Chia bài viết thành danh sách các câu (`splitSentences`) và đoạn văn. | `ruleBased` service | Chuẩn bị dữ liệu đầu vào dạng hạt nhân (granular) cho các bước soi lỗi chi tiết. |
| **2. Phase 1A (Micro)** | Phân tích từng câu để tìm lỗi ngữ pháp, chính tả, dấu câu cụ thể. | `microEvaluator` | Phát hiện các lỗi "nhỏ" mà LLM thường bỏ qua hoặc làm mờ đi khi đọc toàn bộ văn bản. |
| **3. Phase 1B (Rule-based)** | Phân tích cấu trúc câu (Simple, Compound, Complex), từ nối (Linking words), và từ vựng hàn lâm. | `ruleBased` service | Cung cấp dữ liệu thống kê khách quan về độ đa dạng của cấu trúc và từ vựng. |
| **4. Phase 1.5 (Feature Builder)** | Tổng hợp kết quả từ Phase 1 thành một "Feature Map" (bản đồ đặc trưng) và các ghi chú (Annotations). | `featureBuilder` | Chuyển đổi dữ liệu thô thành các metrics chuẩn hóa (mật độ lỗi, điểm mạnh, điểm yếu). |
| **5. Phase 2.5 (Constraint Engine)** | Áp dụng các quy tắc "khống chế" điểm (Hard Caps). | `constraintEngine` | Đảm bảo tính khách quan (VD: Bài quá nhiều lỗi GRA thì điểm không thể vượt quá 5.0, dù LLM có chấm cao hơn). |
| **6. Vector RAG** | Tìm kiếm tài liệu hướng dẫn sửa lỗi dựa trên các loại lỗi phổ biến nhất trong bài (`dominant_error_types`). | `vectorService` (ChromaDB) | Cung cấp tài liệu tham khảo chính xác giúp AI đưa ra lời khuyên sửa lỗi hữu ích. |
| **7. Graph Memory** | Truy xuất lịch sử học tập của sinh viên (`studentId`) để xem các lỗi lặp lại. | `memoryService` (Neo4j) | Cá nhân hóa lời nhận xét, giúp AI nhận ra sự tiến bộ hoặc các thói quen xấu chưa sửa được. |
| **8. Prompt Injection** | Xây dựng Prompt "khổng lồ" chứa: Đề bài, Bài viết, Feature Map, Hard Caps, và Context từ RAG. | `promptService` | Cung cấp đầy đủ "chứng cứ" cho LLM để nó thực hiện vai trò "Thẩm phán" (Final Judge). |
| **9. LLM Call (Macro)** | Gọi Gemini/DeepSeek để lấy kết quả đánh giá cuối cùng dưới dạng JSON. | `GoogleGenerativeAI` / `ChatOllama` | Tổng hợp mọi dữ liệu để đưa ra nhận xét định tính và giải thích chi tiết. |
| **10. IELTS Math Fix** | Ghi đè điểm Overall bằng công thức làm tròn chuẩn IELTS (0.25/0.75). | Logic nội bộ | Khắc phục điểm yếu tính toán toán học của các mô hình LLM. |
| **11. Graph Update** | Trích xuất các lỗi mới thành bộ ba (Triplets) và cập nhật vào đồ thị tri thức. | `extractTripletsFromResult` & `memoryService` | Lưu giữ "trí nhớ" về sự tiến bộ của sinh viên cho các bài viết tiếp theo. |

## 2. Các Logic Đặc biệt & Thuật toán

### 2.1. Thuật toán Làm tròn IELTS (`calculateIELTSOverall`)
```javascript
const calculateIELTSOverall = (tr, cc, lr, gra) => {
  const average = (tr + cc + lr + gra) / 4;
  const intPart = Math.floor(average);
  const fraction = average - intPart;

  if (fraction >= 0.75) return intPart + 1.0;
  if (fraction >= 0.25) return intPart + 0.5;
  return intPart + 0.0;
};
```
- **Logic**: Làm tròn lên 0.5 nếu phần dư >= 0.25, và làm tròn lên 1.0 nếu phần dư >= 0.75. Đây là quy tắc chấm điểm Overall Band chính thức của IDP/British Council.

### 2.2. Khống chế Điểm trần (Hard Caps)
- Hệ thống không chỉ dựa vào AI để chấm điểm. Nếu các chỉ số định lượng (số lượng lỗi ngữ pháp trên mỗi câu, tỷ lệ từ nối thấp, ...) vượt quá ngưỡng cho phép, `constraintEngine` sẽ ép điểm trần.
- AI (LLM) sẽ nhận được các thông tin này trong Prompt để điều chỉnh lời nhận xét và điểm số sao cho khớp với thực tế kỹ thuật.

### 2.3. Quy trình RAG kết hợp (Hybrid RAG)
- **Vector**: Truy xuất "Kiến thức tĩnh" (IELTS descriptors, tips).
- **Graph**: Truy xuất "Kiến thức động" (Hành trình của người học).
- Sự kết hợp này biến AI từ một người chấm điểm thông thường thành một **Gia sư cá nhân** hiểu rõ điểm yếu cố hữu của học viên.

---

## 3. Phân tích Chi tiết Cấu trúc và Logic Từng Phase

Dưới đây là phân tích chi tiết cách giải quyết ở từng phase dựa trên mã nguồn `writing.service.js`:

### 3.1. Phase 1: Tiền xử lý (Pre-processing)
- **Hành động:** `ruleBased.splitSentences(essay)`
- **Cách giải quyết:** Chia nhỏ bài viết nguyên bản (essay) thành mảng các câu (sentences).
- **Mục đích:** Chuẩn bị dữ liệu đầu vào dạng "hạt nhân" (granular) để hệ thống có thể soi lỗi chi tiết trên từng câu, thay vì nhồi toàn bộ bài vào LLM cùng lúc gây nhiễu.

### 3.2. Phase 1A & 1B: Đánh giá Vi mô (Micro & Rule-Based Analysis)
- **Hành động:** 
  - `microEvaluator.processSentences(sentences)`
  - `ruleBased.analyzeSentence(sent, idx)`
- **Cách giải quyết:** 
  - **Phase 1A (Micro-Evaluator):** Sử dụng một LLM nhỏ chạy cục bộ (Ví dụ: `qwen 3b` qua Ollama với `temperature: 0.1` để đảm bảo tính chính xác và không bị "ảo giác"). Phân tích *từng câu một* để phát hiện lỗi ngữ pháp, chính tả. Quá trình này sử dụng cơ chế **Concurrent Chunking** (xử lý song song từng cụm 5 câu) giúp tăng tốc độ đánh giá lên gấp 5 lần mà không làm quá tải server. Kết quả trả về JSON chứa `type` (loại lỗi), `span` (từ bị sai), `suggestion`, và `explanation_vn`.
  - **Phase 1B (Rule-Based):** Sử dụng thư viện NLP nhẹ (`compromise`) kết hợp với Regex và bộ luật (Dynamic Grammar Rules) được nạp trực tiếp từ các file Markdown. Bước này thực hiện:
    - **Phân loại câu:** Phân tích số lượng động từ và các liên từ để quyết định câu đó là Simple, Compound, Complex hay Fragment (câu cụt thiếu động từ).
    - **Phát hiện cấu trúc nâng cao:** Quét tìm câu bị động, câu điều kiện, đảo ngữ, câu chẻ (Cleft sentence),...
    - **Từ vựng & Từ nối:** Đếm vị trí các từ nối (đứng đầu hay giữa câu) và trích xuất các từ vựng học thuật (Academic/Topic Vocabulary).
- **Mục đích:** Đảm bảo tính khách quan tuyệt đối. Các LLM khổng lồ (như Gemini) khi đọc nguyên một bài văn thường có xu hướng "nhìn lướt" và bỏ qua lỗi nhỏ. Việc ép hệ thống đánh giá từng câu bằng Rule-Based và Micro-LLM giúp bắt lỗi triệt để, đóng vai trò như một "máy quét X-Quang".

### 3.3. Phase 1.5: Xây dựng Bản đồ Đặc trưng (Feature Builder)
- **Hành động:** `featureBuilder.buildFeatures(microResults, ruleResults, essay, ruleBased)`
- **Cách giải quyết:** 
  - **Chuẩn hóa Severity (Mức độ nghiêm trọng):** Hệ thống không hoàn toàn tin tưởng vào độ nghiêm trọng do Micro-LLM đánh giá. Nó sẽ tự áp đặt các lỗi thuộc nhóm SVA (Chủ vị), Tense (Thì), Fragment, Run-on là `major` (nặng), còn các lỗi khác (mạo từ, giới từ) là `minor`.
  - **Toán học hóa ngôn ngữ (Metrics):** 
    - *Grammar:* Tính toán `error_density` (mật độ lỗi), `error_free_sentence_ratio` (tỷ lệ câu hoàn hảo). Lọc ra top 3 nhóm lỗi xuất hiện nhiều nhất (`dominant_error_types`).
    - *Sentence Structure:* Tổng hợp số lượng từng loại câu, đếm tổng số từ và đoạn văn.
    - *Lexical Resource:* Tính chỉ số TTR (Type-Token Ratio) để đo lường độ đa dạng của vốn từ, tránh lặp từ.
    - *Cohesion:* Thống kê các từ nối bị lạm dụng (xuất hiện >= 3 lần).
  - **Tạo Annotations:** Gắn tọa độ (`start`, `end`) cho từng lỗi sai để chuẩn bị cho việc vẽ highlight đỏ/vàng trên giao diện UI của người dùng.
- **Mục đích:** Đóng gói toàn bộ hàng ngàn dòng dữ liệu rời rạc của Phase 1 thành một bộ hồ sơ bệnh án (`feature_map`) định lượng chuẩn hóa. Bộ hồ sơ này sẽ được truyền thẳng vào Prompt cho LLM Thẩm phán ở các phase sau.

### 3.4. Phase 2.5: Áp dụng Khống chế Điểm (Band Constraint Engine)
- **Hành động:** `constraintEngine.calculateCaps(feature_map)`
- **Cách giải quyết:** Phân tích `feature_map` để tính ra `hardCaps` (mức điểm trần). Ví dụ: nếu một bài viết có tỷ lệ câu đơn quá cao hoặc chứa vô số lỗi ngữ pháp nghiêm trọng, hệ thống sẽ gán điểm tối đa cho tiêu chí GRA (Grammatical Range and Accuracy) là 5.0, bất chấp nội dung có hay đến đâu.
- **Mục đích:** Khắc phục tình trạng "ảo giác điểm số" (chấm quá tay) của LLM. Tạo giới hạn điểm mang tính định lượng tuyệt đối theo chuẩn rubrics.

### 3.5. Phase RAG: Truy xuất Ngữ cảnh (Vector & Graph Retrieval)
- **Hành động:**
  - **Vector Retrieval:** `vectorService.search(searchQuery)` với chuỗi tìm kiếm tạo từ loại bài viết (VD: IELTS Task 2) và `dominant_error_types`.
  - **Graph Retrieval:** `memoryService.getStudentMemory(studentId)`.
- **Cách giải quyết:**
  - Lấy các đoạn văn bản (chunks) hướng dẫn sửa lỗi và tiêu chí IELTS phù hợp nhất từ cơ sở dữ liệu Vector (ChromaDB) dựa vào lỗi sai của bài.
  - Lấy thông tin lịch sử học tập từ Neo4j: `past_errors` (các lỗi đã từng mắc) và `past_strengths` (các điểm mạnh).
- **Mục đích:** Trang bị cho AI kiến thức chuẩn (Vector) và "trí nhớ" về học viên (Graph) để tạo ra phản hồi cá nhân hóa cao.

### 3.6. Phase Tiêm Prompt (Context & Prompt Injection)
- **Hành động:** `buildWritingPrompt(essay, question, type, ragContext, feature_map, annotations, hardCaps)`
- **Cách giải quyết:** Nhúng tất cả các "chứng cứ" vào một Prompt duy nhất: Bài viết gốc, câu hỏi, Bối cảnh (RAG), Bảng đặc trưng, Lỗi vi mô, và Khống chế điểm (Hard Caps).
- **Mục đích:** Giao nhiệm vụ cho AI với tư cách là "Giám khảo cuối cùng" (Final Judge), yêu cầu nó phải dựa vào *toàn bộ dữ liệu kỹ thuật có sẵn* để chấm điểm và giải thích.

### 3.7. Phase Đánh giá Vĩ mô (Macro LLM Call)
- **Hành động:** Gọi `model.generateContent` hoặc `model.invoke` (tùy vào Gemini hay Ollama), sau đó parse chuỗi kết quả qua `extractJSON`.
- **Cách giải quyết:** AI nhận Prompt, tiến hành đánh giá toàn diện dựa trên Rubric IELTS, đồng thời tuân thủ các Hard Caps và đưa ra phản hồi dưới định dạng JSON.
- **Mục đích:** Thực hiện phân tích định tính chuyên sâu mà các công cụ tĩnh (Rule-based) không làm được: đánh giá Task Response (đúng đề bài), Coherence & Cohesion (độ mạch lạc).

### 3.8. Phase Hậu xử lý & IELTS Math Fix (Post-Processing)
- **Hành động:** 
  - Gắn lại `annotated_text`, `feature_map`, `hard_caps_applied` vào kết quả.
  - Gọi hàm `calculateIELTSOverall(tr, cc, lr, gra)`.
- **Cách giải quyết:** Ghi đè lên logic tính điểm Overall do LLM đưa ra (vì LLM tính toán mảng toán học đôi khi sai). Thuật toán áp dụng quy tắc làm tròn chính xác của IELTS:
  - Dư >= 0.75 làm tròn lên 1.0.
  - Dư >= 0.25 làm tròn lên 0.5.
  - Dưới 0.25 làm tròn xuống nguyên.
- **Mục đích:** Chuẩn bị payload chuẩn xác và đầy đủ nhất trước khi gửi về cho frontend, đảm bảo điểm số 100% tuân thủ toán học IELTS.

### 3.9. Phase Học hỏi (Triplet Extraction & Graph Update)
- **Hành động:** 
  - `extractTripletsFromResult(result)`
  - `memoryService.updateStudentMemory(studentId, essayId, triplets)`
- **Cách giải quyết:** Lọc kết quả đánh giá (JSON) của AI để bóc tách thành các bộ ba tri thức (Triplets) mô tả về học viên (Ví dụ: `(Student) -> [HAS_WEAKNESS] -> (Grammar Error)`). Sau đó, chạy async lưu thông tin này vào cơ sở dữ liệu đồ thị Neo4j.
- **Mục đích:** Tạo ra "bộ nhớ dài hạn" (Long-term Memory) cho học viên, giúp hệ thống ngày càng thông minh và bám sát hành trình của người học trong những bài làm sau.
