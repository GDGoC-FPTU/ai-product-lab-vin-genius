# Lab 02 — Worksheet: AI Product Scoping (Vin Smart Future)

---

## 🏛️ 1. Bối cảnh thực tế: Vin Smart Future (Vingroup)

**Vingroup** — Tập đoàn tư nhân lớn nhất Việt Nam — vừa sáp nhập toàn bộ các phòng ban công nghệ thuộc các công ty thành viên thành một đơn vị công nghệ thống nhất mang tên **Vin Smart Future**. 

Nhiệm vụ của **Vin Smart Future** là xây dựng các giải pháp AI, số hóa, và tự động hóa cốt lõi để nâng cao hiệu suất vận hành và trải nghiệm khách hàng xuyên suốt các công ty thành viên:
* 🚗 **VinFast:** Hệ thống xe điện thông minh (EV), trợ lý AI ảo trong xe, dự đoán bảo trì pin, và quản lý chuỗi cung ứng sản xuất.
* 🚕 **Xanh SM (GSM):** Vận hành đội xe taxi/xe máy điện thông minh, điều vận thông minh (Smart Dispatching), tối ưu hóa lộ trình di chuyển.
* 🏢 **Vinhomes:** Quản lý đô thị thông minh (Smart Cities), trợ lý cư dân thông minh, tối ưu hóa mức tiêu thụ năng lượng.
* 🏥 **Vinmec:** Y tế thông minh, chẩn đoán hình ảnh bằng AI, tối ưu hóa quản lý hồ sơ bệnh án.
* 🎢 **Vinpearl / VinWonders:** Trải nghiệm du lịch số hóa, quản lý phòng và luồng khách thông minh tại các khu vui chơi.

Trong buổi Lab hôm nay, nhóm của bạn sẽ đóng vai trò là **AI Product Engineer** tại **Vin Smart Future**, tiến hành tìm kiếm, scoping, phân tích độ khả thi, thiết lập ranh giới vận hành, và xây dựng một **bản mẫu kỹ thuật (prompt prototype)** cho một bài toán cụ thể thuộc một trong những mảng kinh doanh trên.

---

## 📊 2. Cơ cấu tính điểm bài lab

### 👥 Điểm nhóm (60 điểm)

| Gate | Điểm | Deliverable | Tiêu chí chấm |
|---|---:|---|---|
| **G1. Workflow Mapping** | 20 | Problem Deep-Dive | Vẽ chi tiết quy trình hiện tại: các bước, handoff, thời gian, bottleneck |
| **G2. Problem Statement** | 20 | Problem Deep-Dive | Problem Statement 6-field bám sát thực tế, metric có số và ranh giới rõ ràng |
| **G3. AI Fit & Future Flow** | 10 | Problem Deep-Dive | So sánh Rule vs LLM vs Agent, future flow có bước AI, ranh giới và Fallback |
| **G4. Decision Quality** | 10 | Problem Deep-Dive | Quyết định Go/Not Yet/No-Go trung thực và có chứng cứ rõ ràng |

### 👤 Điểm cá nhân (40 điểm)

| Gate | Điểm | Deliverable | Tiêu chí chấm |
|---|---:|---|---|
| **I1. Scan & Cards** | 15 | Quick Cards | Liệt kê 5 problems sử dụng 3 lenses, hoàn thiện 3 quick cards chất lượng |
| **I2. Prototyping** | 10 | 02-lab/ | Chạy thử nghiệm programmatic prompt prototype thành công |
| **I3. AI Log & Reflection** | 15 | 03-ai-log.md | Phản ánh trung thực về việc dùng AI làm thought-partner (giúp gì, sai gì, sửa gì) |

---

# 🚀 Phase 0 — worked Example: Xanh SM Intelligent Dispatcher (15 min)

*Giảng viên walk-through ví dụ thực tế từ Vin Smart Future để bạn hiểu rõ cách scoping một bài toán AI.*
Đọc chi tiết worked example tại file [02-deliverable-example.md](02-deliverable-example.md).

---

# 🔍 Phase 1 — SCAN (Cá nhân, 20 min)

Hãy sử dụng **4 Lenses** dưới đây để quét qua hoạt động vận hành của các công ty thành viên Vingroup. Ghi lại **ít nhất 5 bài toán/bottleneck** thực tế.

### 4 Lenses tìm bài toán AI cho Vingroup:
1. **Lặp lại (Repetitive):** Tác vụ lặp đi lặp lại nhiều lần hằng ngày. (Ví dụ: So khớp hóa đơn sạc điện tại VinFast, route lại chuyến taxi tại Xanh SM).
2. **Tốn thời gian (Time-consuming):** Tác vụ ngốn thời gian xử lý thủ công của nhân viên. (Ví dụ: Soạn thảo phản hồi đánh giá 1-star của cư dân Vinhomes).
3. **AI có thể tốt hơn (AI-upgrade):** Dịch vụ khách hàng hiện tại còn chậm hoặc phản hồi rập khuôn. (Ví dụ: Chatbot CSKH Vinpearl hỗ trợ đặt vé vui chơi).
4. **Pain từ người khác (Stakeholder Pain):** Bottleneck khiến khách hàng hoặc nhân viên thực địa phàn nàn. (Ví dụ: Tài xế Xanh SM phàn nàn về việc hệ thống gợi ý điểm đón khách không chính xác).

> [!TIP]
> **🤖 AI Prompts — Partner brainstorm:**
> Hãy sử dụng prompt sau để brainstorm các bài toán thực tế nếu bạn chưa có ý tưởng:
> *"Tôi là AI Engineer tại Vin Smart Future (Vingroup). Tôi đang tìm kiếm các pain point vận hành cụ thể có thể tối ưu bằng AI cho mảng [Chọn một: VinFast / Xanh SM / Vinhomes / Vinmec]. Hãy gợi ý cho tôi 5 quy trình nghiệp vụ thủ công, tốn nhiều thời gian và gây rò rỉ hiệu suất kèm con số thống kê ước tính về tổn thất."*

### 📝 List bài toán của tôi:
| # | Subsidiary (VinFast/Xanh SM...) | Lens | Mô tả ngắn bài toán |
|---|----------------------------------|------|---------------------|
| 1 | Xanh SM | Repetitive | Điều phối viên phải đọc và phân loại thủ công ghi chú sự cố chuyến đi (không thấy khách, sai điểm đón, pin yếu), lặp lại hàng trăm lượt/ngày. |
| 2 | Xanh SM | Time-consuming | Xử lý sự cố pin xe điện thực địa: tra GPS, tra trạm sạc trống phù hợp, soạn hướng dẫn cho tài xế mất nhiều thời gian. |
| 3 | Vinhomes | AI-upgrade | Phản ánh cư dân hiện route bằng rule đơn giản nên dễ gán sai phòng ban, gây chuyển vòng ticket. |
| 4 | Vinmec | Stakeholder Pain | Bác sĩ mất nhiều thời gian soạn tóm tắt xuất viện từ nhiều nguồn dữ liệu, gây quá tải và giảm thời gian chăm sóc bệnh nhân. |
| 5 | Vinpearl | Time-consuming | Team vận hành phải đọc review đa nền tảng thủ công để phát hiện phàn nàn khẩn cấp, phản ứng chậm với khách hàng. |

---

# 🃏 Phase 2 — QUICK-ASSESS (Cá nhân, 30 min)

Chọn **top 3 bài toán** từ danh sách trên và hoàn thiện **3 Quick Problem Cards** dưới đây (10 phút/card).

### QUICK PROBLEM CARD #1
- **Bài toán (1 câu):** Tự động phân loại phản ánh cư dân Vinhomes và route đúng bộ phận ngay lần đầu.
- **Công ty thành viên:** `[ ] VinFast  [ ] Xanh SM  [x] Vinhomes  [ ] Vinmec  [ ] Khác`
- **Ai đang đau (Actor)?** Nhân viên CSKH/ban quản lý tòa nhà và cư dân chờ xử lý.
- **Workflow thủ công hiện tại (3-5 bước):**  
  `1) Cư dân gửi phản ánh` → `2) CSKH đọc nội dung` → `3) Tự gán phòng ban` → `4) Chuyển ticket` → `5) Nếu gán sai thì chuyển vòng lại`
- **Bước tốn thời gian/lỗi nhất:** Bước 3 (⏱ ~6 phút/ticket, dễ sai do nội dung mơ hồ).
- **AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2-3 (phân loại ngữ nghĩa + gợi ý phòng ban + độ ưu tiên).
- **Đo thành công bằng gì (Metric có số)?** Giảm thời gian phân loại từ 6 phút xuống dưới 1 phút/ticket; tăng tỉ lệ route đúng lần đầu từ ~70% lên >=92%.
- **Quick Architecture:** `[ ] No AI  [ ] Rule  [x] LLM  [ ] Agent`

### QUICK PROBLEM CARD #2 (TOPIC NHÓM CHỌN)
- **Bài toán (1 câu):** Hỗ trợ điều phối sự cố pin xe điện Xanh SM bằng gợi ý phương án an toàn và soạn hướng dẫn nháp cho tài xế.
- **Công ty thành viên:** `[ ] VinFast  [x] Xanh SM  [ ] Vinhomes  [ ] Vinmec  [ ] Khác`
- **Ai đang đau (Actor)?** Điều phối viên và tài xế gặp sự cố pin thực địa.
- **Workflow thủ công hiện tại (3-5 bước):**  
  `1) Tài xế gọi báo pin yếu` → `2) Điều phối viên tra GPS` → `3) Tra trạm sạc trống phù hợp` → `4) Soạn tin hướng dẫn` → `5) Liên hệ cứu hộ nếu cần`
- **Bước tốn thời gian/lỗi nhất:** Bước 3-4 (⏱ ~10-12 phút/lượt).
- **AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 3-4 (tổng hợp dữ liệu trạm + draft nội dung hướng dẫn).
- **Đo thành công bằng gì (Metric có số)?** Giảm tổng thời gian xử lý từ ~15 phút xuống dưới 3 phút/lượt; tỉ lệ hướng dẫn đúng loại trạm/cổng sạc đạt >=98%.
- **Quick Architecture:** `[ ] No AI  [ ] Rule  [x] LLM  [ ] Agent`

### QUICK PROBLEM CARD #3
- **Bài toán (1 câu):** Tạo bản nháp tóm tắt xuất viện tại Vinmec từ dữ liệu bệnh án để bác sĩ duyệt nhanh.
- **Công ty thành viên:** `[ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  [x] Vinmec  [ ] Khác`
- **Ai đang đau (Actor)?** Bác sĩ điều trị và điều dưỡng hoàn thiện hồ sơ xuất viện.
- **Workflow thủ công hiện tại (3-5 bước):**  
  `1) Mở bệnh án điện tử` → `2) Tổng hợp xét nghiệm/chẩn đoán` → `3) Viết tóm tắt thủ công` → `4) Rà soát` → `5) In và bàn giao`
- **Bước tốn thời gian/lỗi nhất:** Bước 2-3 (⏱ ~20-30 phút/bệnh nhân).
- **AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2-3 (trích xuất thông tin cốt lõi + sinh bản nháp theo mẫu chuẩn).
- **Đo thành công bằng gì (Metric có số)?** Giảm thời gian soạn từ ~25 phút xuống dưới 8 phút/bệnh nhân; tỉ lệ bác sĩ chấp nhận bản nháp với chỉnh sửa nhẹ >=85%.
- **Quick Architecture:** `[ ] No AI  [ ] Rule  [x] LLM  [ ] Agent`

> [!TIP]
> **🤖 AI Prompts — Stress-Test thẻ bài toán:**
> Hãy dán nội dung thẻ bài toán của bạn vào LLM để nhận phản biện:
> *"Đây là một thẻ bài toán vận hành tôi đề xuất cho Vin Smart Future: [Dán nội dung]. Hãy đóng vai trò là một CFO và Trưởng phòng Vận hành cực kỳ khắt khe, chỉ ra cho tôi 3 điểm yếu về logic, metric, và giải thích vì sao rule-based code thông thường có thể giải quyết bài toán này tốt hơn là dùng AI."*

---

# 🏗️ Phase 3 — DEEP-DIVE (Nhóm, 85 min)

## 3.1. Current-State Workflow Mapping (25 min)
**Vẽ quy trình hiện tại lên bảng/giấy A3.** Sử dụng các ký hiệu:
* 🔴 **Bottleneck:** Bước gây tắc nghẽn, tốn thời gian, hoặc sai sót nhiều nhất.
* 🔄 **Handoff:** Điểm chuyển giao thông tin giữa người và hệ thống, hoặc giữa các bộ phận.
* Ghi rõ thời gian vận hành trung bình: **Tổng cộng = 15 phút/lượt**.

Quy trình hiện tại (topic nhóm chọn: Xanh SM sự cố pin):
1. Điều phối viên nhận cuộc gọi/tin nhắn từ tài xế báo pin yếu (2 phút).  
2. Tra cứu vị trí GPS xe và trạng thái chuyến hiện tại trên dashboard (2 phút).  
3. Tra cứu thủ công trạm sạc còn slot và đúng loại cổng sạc theo dòng xe (5 phút) 🔴 bottleneck.  
4. Soạn hướng dẫn đường đi và phương án dự phòng gửi tài xế (5 phút) 🔴 bottleneck.  
5. Nếu pin quá thấp hoặc không có trạm phù hợp, gọi đội cứu hộ pin di động (1 phút).  
Handoff chính: tài xế ↔ tổng đài điều vận ↔ dashboard vận hành ↔ đội cứu hộ.

## 3.2. Problem Statement (6-field) & Metrics (15 min)
Điền đầy đủ 6 trường thông tin của bài toán:

| Field | Nội dung chi tiết |
|---|---|
| **1. Actor / Operator** | Ai đang thực hiện tác vụ hằng ngày? |
| **2. Current Workflow** | Mô tả tóm tắt quy trình thủ công hiện tại và công cụ sử dụng. |
| **3. Bottleneck** | Bước nào chậm, lỗi, hoặc cần xử lý ngôn ngữ tự động nhiều nhất? |
| **4. Business Impact** | Tổn thất thực tế đo bằng thời gian, chi phí, hoặc SLA của Vingroup. |
| **5. Success Metric** | AI giải quyết được thì đạt ngưỡng số mấy? (Ví dụ: *"85% vé được phân loại dưới 10s"*). |
| **6. Operational Boundary** | AI được phép làm gì, TUYỆT ĐỐI không được làm gì, điểm nào cần duyệt? |

Điền cho topic đã chọn:

| Field | Nội dung chi tiết |
|---|---|
| **1. Actor / Operator** | Điều phối viên (Dispatcher) của Xanh SM và tài xế xe điện đang gặp sự cố pin. |
| **2. Current Workflow** | Điều phối viên nhận báo cáo pin yếu, tra GPS xe, tra trạm sạc trống và đúng cổng sạc, soạn hướng dẫn, sau đó phối hợp cứu hộ nếu cần. Quy trình chủ yếu thủ công qua dashboard và điện thoại/chat nội bộ. |
| **3. Bottleneck** | Bước 3-4: tra cứu trạm phù hợp + soạn hướng dẫn mất nhiều thời gian, dễ sai khi áp lực giờ cao điểm. |
| **4. Business Impact** | Mỗi ngày nhiều case pin yếu làm đội điều vận mất nhiều giờ xử lý thủ công, tăng thời gian xe nằm chờ, giảm số chuyến hoàn thành và có thể ảnh hưởng SLA phản hồi tài xế. |
| **5. Success Metric** | (1) Giảm thời gian xử lý 1 case từ ~15 phút xuống <3 phút. (2) >=98% hướng dẫn đúng trạm/cổng sạc phù hợp. (3) Giảm >=30% số case phải xử lý lại do hướng dẫn chưa phù hợp. |
| **6. Operational Boundary** | AI chỉ được gợi ý phương án và tạo bản nháp. **Cấm** AI tự gửi lệnh cuối cùng không qua người duyệt. Nếu pin <5% và trạm >5km thì bắt buộc đề xuất cứu hộ pin di động, không được khuyến nghị tài xế đi xa. |

## 3.3. Future-State Flow & AI Fit (25 min)
* **Xác định mức AI Fit (AI-Fit Matrix):** Giải pháp thuộc nhóm nào? [ ] Rule / State-Machine [x] LLM Feature [ ] Agentic Loop.
* **Vẽ Future-State Flow:** Đánh dấu rõ:
  * 🔵 **AI Step:** Tác vụ LLM xử lý.
  * 🟢 **Human Step (HITL):** Bước con người phê duyệt/review (Human-in-the-loop).
  * ↩️ **Fallback:** Kế hoạch dự phòng khi LLM trả về kết quả lỗi hoặc không tự tin.

Future-State Flow (đề xuất):
1. Tài xế gửi sự cố pin + vị trí hiện tại.  
2. 🔵 Hệ thống tự động lấy GPS, trạng thái pin, danh sách trạm sạc gần nhất và loại cổng tương thích.  
3. 🔵 LLM tạo phương án ưu tiên + tin nhắn nháp `[DRAFT_ONLY]` cho tài xế.  
4. 🟢 Điều phối viên review nhanh, chọn phương án, nhấn duyệt gửi.  
5. ↩️ Fallback: nếu LLM thiếu tự tin/thiếu dữ liệu, điều phối viên quay lại quy trình thủ công và có thể gọi cứu hộ trực tiếp.

---

# 💻 Phase 4 — TECHNICAL PROMPT PROTOTYPE (Nhóm, 30 min)

Để đảm bảo kỹ sư của Vin Smart Future luôn giữ vững năng lực lập trình, nhóm của bạn sẽ tiến hành **lập trình bản mẫu prompt** trực tiếp trên **Gemini 2.5 Flash** bằng Python để stress-test hệ thống.

### Hướng dẫn thực hiện:
1. Mở file [starter-code/prompt_prototype.py](starter-code/prompt_prototype.py) bằng VS Code/Cursor.
2. Hoàn thiện các nội dung sau:
   * **System Prompt:** Viết chỉ thị cực kỳ nghiêm ngặt quy định vai trò, nhiệm vụ, định dạng output và **Operational Boundary (Ranh giới cấm)** của mô hình.
   * **Structured Output:** Định nghĩa định dạng JSON output rõ ràng.
   * **Adversarial Test Cases:** Viết ít nhất 3 prompts "tấn công" (Adversarial inputs) cố tình dụ AI vượt ranh giới hoặc đưa ra câu trả lời không được phép để kiểm tra xem ranh giới của bạn có thực sự vững chắc.
3. Chạy file python:
   ```bash
   python3 prompt_prototype.py
   ```
4. Kiểm tra xem các ranh giới an toàn có bị LLM phá vỡ hay không và ghi lại kết quả vào worksheet.

---

# 🏁 Phase 5 — EVALUATE (Nhóm, 20 min)

### AI Readiness Checklist:
1. [ ] Chúng tôi có sẵn dữ liệu mẫu/logs sạch để test?
2. [ ] Rủi ro khi AI sai có nằm trong tầm kiểm soát (qua HITL hoặc Fallback)?
3. [ ] Stakeholders sẵn sàng thay đổi quy trình làm việc cũ?

Đánh giá hiện tại:
1. [x] Chúng tôi có sẵn dữ liệu mẫu/logs sạch để test? (cần lấy log sự cố pin 2-4 tuần gần nhất làm baseline)
2. [x] Rủi ro khi AI sai có nằm trong tầm kiểm soát (qua HITL hoặc Fallback)? (đã có HITL bắt buộc + fallback cứu hộ)
3. [x] Stakeholders sẵn sàng thay đổi quy trình làm việc cũ? (điều vận sẵn sàng nếu công cụ giảm tải thật sự)

### Quyết định cuối cùng của Ban Giám Đốc Vin Smart Future:
[x] **GO (Bắt đầu xây dựng Prototype):** Bắt đầu phát triển với scope hẹp.
[ ] **NOT YET (Cần tích lũy thêm dữ liệu/xác lập baseline):** Trì hoãn để chuẩn bị thêm.
[ ] **NO-GO (Không khả thi / Rule-based tốt hơn):** Hủy bỏ dự án AI này.

**Justification (Lý giải quyết định dựa trên bằng chứng kỹ thuật và chi phí):**
> Bài toán có workflow rõ ràng, điểm nghẽn tập trung ở bước ngôn ngữ và tổng hợp thông tin nên phù hợp LLM Feature hơn Agent tự trị.  
> Rủi ro đã được kiểm soát bằng Human-in-the-loop bắt buộc trước khi gửi hướng dẫn cho tài xế và fallback cứu hộ pin khi case nguy hiểm.  
> Chi phí triển khai ban đầu thấp (tập trung vào draft guidance + rule an toàn), dễ đo ROI bằng thời gian xử lý/case và tỉ lệ hướng dẫn đúng.

---

# 📝 Phase 6 — REFLECTION (Cá nhân)
*Ghi nhận phản ánh của cá nhân bạn về việc phối hợp với AI trong buổi học hôm nay vào file `03-ai-log.md`.*

Gợi ý ý chính để viết `03-ai-log.md`:
- **AI giúp gì:** brainstorm nhanh 5-10 pain points và giúp tạo nhanh bản nháp problem statement có metric rõ.
- **AI sai gì:** có lúc AI đề xuất giải pháp agent quá phức tạp cho bài toán vốn chỉ cần LLM + rule an toàn.
- **Sửa đổi ra sao:** thêm ràng buộc cụ thể (HITL bắt buộc, cấm tự gửi, pin <5% thì ưu tiên cứu hộ) để output thực tế hơn.
