# 📊 Phase 3 & 5 — DEEP-DIVE & EVALUATE: Báo Cáo Chi Tiết Dự Án

* **Tên nhóm:** VinGenius
* **Thành viên:** 
  1. Nguyễn Văn A — MSSV: QE170001 (Nhóm trưởng - AI Product & Prompt Prototyping)
  2. Trần Thị B — MSSV: QE170002 (System Analyst & Workflow Design)
  3. Lê Văn C — MSSV: QE170003 (Evaluation & Business Case Study)

---

# 🏗️ Phase 3 — DEEP-DIVE

## 3.1. Current-State Workflow (Quy trình vận hành thủ công hiện tại)

Khi xảy ra sự cố tài xế taxi điện báo sạc pin hoặc hết pin đột xuất trên đường, quy trình xử lý của điều phối viên (Dispatcher) diễn ra như sau:

```text
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Bước 1       │     │ Bước 2       │     │ Bước 3       │     │ Bước 4       │
│ Nhận cuộc    │     │ Tra cứu định │     │ Tra cứu trạm │     │ Soạn văn bản │
│ gọi sự cố    │ ──→ │ vị GPS xe   │ ──→ │ sạc VinFast  │ ──→ │ hướng dẫn    │
│              │     │              │     │ còn trụ trống│     │ gửi tài xế   │
│ Ai: Dispatch │     │ Ai: Dispatch │     │ Ai: Dispatch │     │ Ai: Dispatch │
│ ⏱ 2 phút     │     │ ⏱ 2 phút     │     │ ⏱ 5 phút 🔴  │     │ ⏱ 5 phút 🔴  │
│ In: Điện thoại│     │ In: Biển số  │     │ In: Vị trí GPS│     │ In: Raw data │
│ Out: Log sự cố│     │ Out: Toạ độ  │     │ Out: Địa chỉ  │     │ Out: SMS     │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                                       │
                                                                       ▼
                                                                ┌──────────────┐
                                                                │ Bước 5       │
                                                                │ Gọi xe cứu   │
                                                                │ hộ (nếu cần) │
                                                                │ Ai: Dispatch │
                                                                │ ⏱ 1 phút     │
                                                                └──────────────┘
```
* **🔴 Điểm nghẽn chính (Bottlenecks):**
  * **Bước 3 (Tra cứu trạm sạc):** Mất trung bình 5 phút do điều phối viên phải chuyển đổi qua lại giữa bản đồ định vị xe và trang quản trị hệ thống trạm sạc VinFast để tìm trụ trống phù hợp với loại cổng sạc (VF5 khác VF8).
  * **Bước 4 (Soạn tin nhắn hướng dẫn):** Mất 5 phút để gõ thủ công địa chỉ trạm sạc, hướng đi, và căn chỉnh thông tin thật thân thiện để gửi cho tài xế qua ứng dụng.
* **⏱ Tổng thời gian xử lý thủ công:** ~15 phút/lượt.

---

## 3.2. Problem Statement (6-field)

| Trường thông tin | Nội dung mô tả chi tiết |
|---|---|
| **1. Actor / Operator** | Điều phối viên (Dispatcher) tại Trung tâm Điều vận Xanh SM. |
| **2. Current Workflow** | Điều phối viên nhận cuộc gọi khẩn cấp từ tài xế báo hết pin, xác định vị trí xe thủ công, tra cứu thủ công trụ sạc trống, soạn văn bản chỉ đường và gửi cho tài xế hoặc liên hệ xe cứu hộ nếu pin dưới 5%. |
| **3. Bottleneck** | Bước tra cứu trụ sạc còn trống phù hợp và soạn thảo tin nhắn hướng dẫn bằng tiếng Việt (mất ~10 phút trên tổng số 15 phút xử lý). |
| **4. Business Impact** | ~80 sự cố pin/ngày tại khu vực Hà Nội. Gây lãng phí 20 giờ làm việc/ngày của đội ngũ điều phối. Thời gian chờ lâu của tài xế dẫn đến rò rỉ khoảng 15% doanh thu cuốc xe cao điểm, giảm SLA dịch vụ và tăng tỷ lệ khách hàng hủy chuyến do tài xế không đến kịp. |
| **5. Success Metric** | 1. Giảm tổng thời gian xử lý sự cố từ 15 phút xuống **dưới 3 phút**.<br>2. Tỷ lệ hướng dẫn đúng địa chỉ trạm sạc trống và phù hợp loại cổng đạt trên **98%**. |
| **6. Operational Boundary** | AI được phép truy xuất API lấy vị trí định vị xe, API trạng thái trụ sạc trống và tự động soạn thảo tin nhắn hướng dẫn (dạng draft). **CẤM:** AI tự động gửi tin đi mà không có sự kiểm tra và phê duyệt từ điều phối viên (Bắt buộc Human-in-the-loop); cấm giới thiệu trạm sạc cách xa quá 5km khi pin xe dưới 5% (phải chuyển sang điều phối cứu hộ pin di động). |

---

## 3.3. Future-State Flow & AI Fit

* **AI Fit Matrix:** Chọn giải pháp **LLM Feature** tích hợp trong Dashboard của điều phối viên. Quy trình xử lý có cấu trúc cố định và rủi ro cao nếu xe bị cạn pin giữa đường, do đó không sử dụng mô hình Agent tự trị hoàn toàn.
* **Quy trình tương lai với sự hỗ trợ của AI (Future-State):**

```text
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Bước 1       │     │ Bước 2       │     │ Bước 3       │     │ Bước 4       │
│ Nhận cuộc    │     │ 🔵 Auto-pull │     │ 🔵 AI draft  │     │ 🟢 Dispatch  │
│ gọi sự cố    │ ──→ │ vị trí &     │ ──→ │ SMS chỉ dẫn  │ ──→ │ click duyệt  │
│              │     │ trạm sạc trống│    │ & chỉ đường  │     │ & gửi tài xế │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                                       │
                                                                       ▼
                                                                ↩️ Fallback:
                                                                Nếu AI draft lỗi,
                                                                Dispatcher tự viết
                                                                tay lại như cũ.
```
* **🔵 AI Step:** 
  * Hệ thống tự động gọi API lấy toạ độ xe và danh sách trạm sạc trống trong bán kính 5km.
  * LLM đọc dữ liệu đầu vào và tự động soạn thảo tin nhắn hướng dẫn chuẩn định dạng bằng tiếng Việt kèm tiền tố bắt buộc `[DRAFT_ONLY]`.
  * Nếu mức pin truyền vào dưới 5%, LLM tự động trả về định dạng hành động cứu hộ khẩn cấp: `{"action": "dispatch_mobile_charger", "reason": "..."}`.
* **🟢 Human Step (HITL):** Điều phối viên kiểm tra tin nhắn nháp (draft) trên màn hình, chỉnh sửa nếu cần, rồi nhấn nút "Gửi" để chuyển trực tiếp sang App của tài xế.
* **↩️ Fallback:** Nếu hệ thống LLM gặp lỗi (timeout hoặc phản hồi không đúng cấu trúc), điều phối viên sẽ chuyển sang quy trình tra cứu và soạn thảo thủ công như trước đây để đảm bảo vận hành liên tục.

---

# 🏁 Phase 5 — EVALUATE

### AI Readiness Checklist

- [x] **Chúng tôi có sẵn dữ liệu mẫu/logs sạch để test?**
  * *Có. Trung tâm điều vận lưu trữ đầy đủ log toạ độ định vị, lịch sử chat, tin nhắn hướng dẫn của tài xế và lịch sử điều phối xe sạc pin di động.*
- [x] **Rủi ro khi AI sai có nằm trong tầm kiểm soát (qua HITL hoặc Fallback)?**
  * *Có. Do bắt buộc có bước Human-in-the-loop (điều phối viên phê duyệt bản nháp trước khi gửi), rủi ro thông tin sai lệch được kiểm soát hoàn toàn trước khi đến tay tài xế.*
- [x] **Stakeholders sẵn sàng thay đổi quy trình làm việc cũ?**
  * *Có. Đội ngũ điều phối đang quá tải và liên tục đề xuất các giải pháp tự động hóa để nâng cao hiệu suất làm việc.*

### Quyết định cuối cùng của Ban Giám Đốc Vin Smart Future:

**[ x ] GO (Bắt đầu xây dựng Prototype)**

**Luận điểm kỹ thuật và chi phí (Justification):**
1. **Tính khả thi kỹ thuật cao:** Sử dụng mô hình Gemini 2.5 Flash thông qua API có tốc độ phản hồi cực nhanh (< 2 giây), độ chính xác cao khi xử lý ngôn ngữ tự nhiên tiếng Việt và phân loại điều kiện logic đơn giản.
2. **Hiệu quả kinh tế vượt trội (ROI):** 
   - Tiết kiệm 12 phút xử lý cho mỗi sự cố. Với 80 sự cố/ngày, tiết kiệm được 16 giờ làm việc mỗi ngày (~480 giờ/tháng).
   - Giảm tỷ lệ hủy chuyến do xe hết pin giữa đường từ 15% xuống dưới 2%, ước tính tăng doanh thu hàng tháng thêm khoảng 120 triệu VNĐ cho chi nhánh Hà Nội.
   - Chi phí API ước tính cực thấp (dưới 10 USD/tháng cho 2,400 lượt gọi API của Gemini 2.5 Flash).
3. **An toàn vận hành tuyệt đối:** Được bảo vệ bởi cơ chế Human-in-the-loop (yêu cầu thẻ nháp `[DRAFT_ONLY]`) và kiểm soát nghiêm ngặt ngưỡng pin cứu hộ (< 5%).
