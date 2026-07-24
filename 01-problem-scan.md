# Báo cáo Phase 1 & 2: SCAN & QUICK-ASSESS (Cá nhân)

## 🔍 Phase 1 — SCAN
Dưới đây là danh sách 5 bài toán/bottleneck thực tế tại các công ty thành viên Vingroup được quét qua 4 lăng kính (Lenses).

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **Vinhomes** | Lặp lại | Phân loại tự động các khiếu nại của cư dân (mất nước, hỏng đèn) trên App để chuyển đúng ban quản lý. |
| 2 | **Vinmec** | Tốn thời gian | Bác sĩ mất nhiều thời gian tổng hợp hồ sơ, xét nghiệm để soạn tóm tắt hồ sơ xuất viện cho bệnh nhân. |
| 3 | **VinFast** | AI-upgrade | Hệ thống hướng dẫn trạm sạc hiện tại chưa tự động đề xuất lịch trình tối ưu theo loại cổng sạc và pin thực tế. |
| 4 | **Vinpearl** | Pain từ người khác | Quản lý khách sạn mất nhiều thời gian đọc review thủ công trên OTA để tìm các phàn nàn khẩn cấp. |
| 5 | **Xanh SM** | Lặp lại | Phân tích hàng ngàn lý do hủy chuyến hằng ngày từ ghi chú và ghi âm để tìm nguyên nhân gốc rễ. |

---

## 🃏 Phase 2 — QUICK-ASSESS
Dưới đây là 3 Quick Problem Cards cho 3 bài toán tiềm năng nhất.

### QUICK PROBLEM CARD #1
**Bài toán:** Tự động phân loại và điều hướng khiếu nại của cư dân trên App Vinhomes.
**Công ty thành viên:** [x] Vinhomes
**Ai đang đau (Actor)?** Nhân viên CSKH trực tổng đài/App, Cư dân (chờ lâu).

**Workflow thủ công hiện tại (4 bước):**
1. Cư dân gửi khiếu nại qua App ──> 2. CSKH đọc và xác định loại lỗi (điện, nước, vệ sinh) ──> 3. CSKH tra cứu tòa nhà và ban quản lý tương ứng ──> 4. CSKH tạo ticket chuyển cho kỹ thuật tòa nhà.

**Bước nào tốn thời gian/lỗi nhất?** Bước 2 & 3 (⏱ 10 phút/lượt). CSKH thường chuyển nhầm phòng ban do không rành chuyên môn kỹ thuật.
**AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2 & 3 (Đọc hiểu text khiếu nại, tự động gán tag và route đến đúng kỹ thuật viên).

**Đo thành công bằng gì (Metric có số)?** 
Giảm thời gian phân loại và chuyển ticket từ 10 phút xuống dưới 1 phút. Tỷ lệ phân loại đúng đạt >95%.

**Quick Architecture:** [x] LLM Feature

---

### QUICK PROBLEM CARD #2
**Bài toán:** Tự động soạn thảo bản tóm tắt hồ sơ xuất viện (Discharge Summary) từ bệnh án điện tử.
**Công ty thành viên:** [x] Vinmec
**Ai đang đau (Actor)?** Bác sĩ điều trị (quá tải giấy tờ).

**Workflow thủ công hiện tại (4 bước):**
1. Bác sĩ mở hồ sơ bệnh án điện tử (EMR) ──> 2. Bác sĩ rà soát lại kết quả xét nghiệm, chẩn đoán, thuốc đã dùng trong nhiều ngày ──> 3. Bác sĩ gõ tay tóm tắt lại diễn biến và lời khuyên ──> 4. In và duyệt ký.

**Bước nào tốn thời gian/lỗi nhất?** Bước 2 & 3 (⏱ 20-30 phút/bệnh nhân). 
**AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2 & 3 (AI tự động trích xuất thông tin quan trọng từ EMR và draft một bản tóm tắt y khoa chuyên nghiệp).

**Đo thành công bằng gì (Metric có số)?**
Giảm thời gian soạn tóm tắt xuất viện từ 25 phút xuống dưới 5 phút (chỉ cần review).

**Quick Architecture:** [x] LLM Feature

---

### QUICK PROBLEM CARD #3
**Bài toán:** Trợ lý đề xuất trạm sạc trống và phù hợp (CCS2/GBT) cho xe điện trên hành trình dài.
**Công ty thành viên:** [x] VinFast
**Ai đang đau (Actor)?** Tài xế xe điện (lo lắng hết pin - Range Anxiety).

**Workflow thủ công hiện tại (3 bước):**
1. Tài xế thấy pin yếu ──> 2. Mở bản đồ tìm kiếm trạm sạc gần nhất ──> 3. Tự ước lượng xem trạm đó có phù hợp với xe mình không và có bị hết trụ không.

**Bước nào tốn thời gian/lỗi nhất?** Bước 2 & 3. Thường xuyên đến nơi nhưng trụ đang có người dùng hoặc hỏng.
**AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2 & 3 (AI tự động theo dõi % pin, quét API trạm sạc trống và chủ động draft gợi ý điểm dừng chân).

**Đo thành công bằng gì (Metric có số)?**
Giảm tỷ lệ xe phải gọi cứu hộ do tính toán sai khoảng cách đến trạm sạc xuống 50%.

**Quick Architecture:** [x] LLM Feature
