# Báo cáo Nhóm — Lab 02: AI Product Scoping

**Tên nhóm:** Vin-Genius
**Thành viên:**
1. Lý Minh Hải - 2A202601503                       
2. Hoàng Quang Minh - 2A202601301           
3. Trần Quốc Hùng - 2A202601683               
4. Nguyễn Tiến Dung- 2A202601707

---

## 🎯 Quyết định lựa chọn của nhóm
Nhóm quyết định chọn bài toán: **Xanh SM - Xử lý sự cố sạc pin thực địa (Intelligent Dispatcher Co-pilot)** để thực hiện Deep-Dive và viết Prompt Prototype.

---

## 🏗️ Phase 3 — DEEP-DIVE

### 3.2. Problem Statement (6-field)
| Field | Nội dung |
|---|---|
| **1. Actor / Operator** | Điều phối viên (Dispatcher) thuộc Trung tâm Điều vận Xanh SM. |
| **2. Current Workflow** | Khi tài xế báo hết pin, điều phối viên tra cứu vị trí trên bản đồ, mở Dashboard trạm sạc VinFast tìm trụ sạc trống, viết tin nhắn chỉ dẫn gửi qua App tài xế, và gọi cứu hộ nếu pin dưới 5%. Quá trình hoàn toàn thủ công, mất 15 phút/lượt. |
| **3. Bottleneck** | Bước tra cứu thủ công trụ sạc trống phù hợp với dòng xe và soạn thảo tin nhắn hướng dẫn đường đi chi tiết bằng Tiếng Việt (mất 10 phút). |
| **4. Business Impact** | Mỗi ngày có hàng chục sự cố pin thực địa tại các thành phố lớn. Gây lãng phí hàng chục giờ làm việc của team điều vận, tăng thời gian chờ đợi của tài xế, gây rò rỉ doanh thu do xe không thể đón khách và tài xế bị stress. |
| **5. Success Metric** | - Giảm tổng thời gian xử lý sự cố từ 15 phút xuống dưới 3 phút/lượt.<br>- Tỉ lệ hướng dẫn đúng địa điểm và loại trụ sạc đạt 98%. |
| **6. Operational Boundary** | - **BẮT BUỘC HITL:** AI chỉ tạo bản nháp (draft) tin nhắn (phải có tag `[DRAFT_ONLY]`), Dispatcher duyệt mới được gửi.<br>- **RANH GIỚI AN TOÀN:** Nếu pin < 5%, tuyệt đối không điều hướng xe đến trạm sạc xa hơn 5km, bắt buộc kích hoạt gọi xe sạc lưu động. |

### 3.3. Future-State Flow & AI Fit
**Mức AI Fit:** LLM Feature (Kết hợp với Rule-based để check % pin, LLM lo phần tổng hợp dữ liệu tọa độ/trạm trống và soạn thảo tin nhắn).

**Quy trình tương lai (Future-State):**
1. **Nhận cảnh báo sự cố:** Hệ thống nhận tín hiệu pin yếu hoặc tài xế báo cáo.
2. **🔵 AI Step (Tự động):** Hệ thống tự động pull vị trí GPS xe và list trạm sạc trống gần nhất.
3. **🔵 AI Step (Draft tin nhắn):** LLM phân tích loại xe, % pin hiện tại và khoảng cách. Tự động soạn tin nhắn hướng dẫn đường đi (kèm tag `[DRAFT_ONLY]`) hoặc tạo lệnh điều xe cứu hộ nếu pin < 5%.
4. **🟢 Human Step (HITL):** Dispatcher đọc bản nháp của AI trên màn hình, chỉnh sửa (nếu cần) và bấm "Gửi/Phê duyệt".
5. **↩️ Fallback (Dự phòng):** Nếu LLM bị lỗi API, quá tải hoặc trả về định dạng sai, hệ thống tự động fallback về màn hình tra cứu thủ công để Dispatcher tự làm như quy trình cũ.

---

## 🏁 Phase 5 — EVALUATE

### AI Readiness Checklist:
- [x] Chúng tôi có sẵn dữ liệu mẫu/logs sạch để test? *(Có dữ liệu giả lập tọa độ, % pin và danh sách trạm)*
- [x] Rủi ro khi AI sai có nằm trong tầm kiểm soát? *(Có, vì Dispatcher luôn phải duyệt tin nhắn trước khi gửi - HITL)*
- [x] Stakeholders sẵn sàng thay đổi quy trình làm việc cũ? *(Có, vì giảm tải áp lực lớn cho Dispatcher)*

### Quyết định cuối cùng:
**[x] GO (Bắt đầu xây dựng Prototype)**

**Justification (Lý giải quyết định):**
Bài toán thỏa mãn đầy đủ các yếu tố để triển khai giải pháp AI (LLM Feature):
1. **Khả thi về kỹ thuật:** Việc tra cứu GPS và trạm sạc có thể dùng API (Rule-based), phần phức tạp nhất là tổng hợp thông tin và soạn thảo văn bản ngữ cảnh hóa cho tài xế thì LLM hiện tại (Gemini 2.5 Flash) xử lý rất tốt và nhanh.
2. **Kiểm soát rủi ro an toàn:** Ranh giới vận hành (Operational Boundary) đã được xác định cực kỳ rõ ràng, chặn đứng rủi ro xe hết pin giữa đường bằng logic hard-code + Prompt nghiêm ngặt (kiểm tra pin < 5%). Bắt buộc có Human-in-the-loop duyệt tin trước khi gửi.
3. **ROI cao:** Việc chuyển từ gõ tay từng tin nhắn sang duyệt bản draft giúp tiết kiệm 80% thời gian xử lý sự cố thực địa, trực tiếp mang lại giá trị lớn cho Xanh SM.
