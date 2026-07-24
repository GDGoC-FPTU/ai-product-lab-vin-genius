# 01-problem-scan.md
## Lab 02 — Phase 1 (SCAN) & Phase 2 (3 Quick Problem Cards)

## Thông tin sinh viên
- Họ và tên: Nguyễn Tiến Dung
- MSSV: 2A202601707
- Nhóm: Vin Genius

---

## Phase 1 — SCAN (5 bài toán)

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|---|---|---|
| 1 | Xanh SM | Repetitive | Điều phối viên phải đọc và phân loại thủ công ghi chú tài xế (không thấy khách, sai điểm đón, pin yếu), lặp lại hàng trăm lượt mỗi ngày. |
| 2 | Xanh SM | Time-consuming | Khi xe pin yếu, điều phối viên mất nhiều thời gian tra GPS, tìm trạm sạc đúng loại cổng và soạn hướng dẫn gửi tài xế. |
| 3 | Vinhomes | AI-upgrade | Phản ánh cư dân hiện route theo rule đơn giản nên hay chuyển sai phòng ban và phải chuyển vòng nhiều lần. |
| 4 | Vinmec | Stakeholder Pain | Bác sĩ mất 20-30 phút/bệnh nhân để soạn tóm tắt xuất viện từ dữ liệu rời rạc, gây quá tải cho khâu hồ sơ. |
| 5 | Vinpearl | Time-consuming | Nhân viên vận hành đọc thủ công review đa nền tảng để phát hiện phàn nàn khẩn cấp, phản ứng chậm ảnh hưởng trải nghiệm khách. |

---

## Phase 2 — QUICK-ASSESS (Top 3 Problem Cards)

### QUICK PROBLEM CARD #1
- **Bài toán (1 câu):** Tự động phân loại phản ánh cư dân Vinhomes và route đúng bộ phận ngay từ lần đầu.
- **Công ty thành viên:** `[ ] VinFast  [ ] Xanh SM  [x] Vinhomes  [ ] Vinmec  [ ] Khác`
- **Ai đang đau (Actor)?** Nhân viên CSKH/ban quản lý tòa nhà và cư dân chờ xử lý.
- **Workflow thủ công hiện tại (3-5 bước):**  
  `1) Cư dân gửi phản ánh` → `2) CSKH đọc nội dung` → `3) Tự gán phòng ban` → `4) Chuyển ticket` → `5) Nếu gán sai thì chuyển vòng lại`
- **Bước tốn thời gian/lỗi nhất:** Bước 3 (⏱ ~6 phút/ticket).
- **AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2-3 (phân loại ngữ nghĩa + gợi ý phòng ban + độ ưu tiên).
- **Metric đo thành công (có số):**  
  - Giảm thời gian phân loại từ ~6 phút xuống dưới 1 phút/ticket.  
  - Tỉ lệ route đúng lần đầu tăng từ ~70% lên >=92%.
- **Quick Architecture:** `[ ] No AI  [ ] Rule  [x] LLM  [ ] Agent`

### QUICK PROBLEM CARD #2 (BÀI TOÁN NHÓM CHỌN ĐỂ DEEP-DIVE)
- **Bài toán (1 câu):** Hỗ trợ điều phối sự cố pin xe điện Xanh SM bằng gợi ý phương án an toàn và tạo tin nhắn nháp cho tài xế.
- **Công ty thành viên:** `[ ] VinFast  [x] Xanh SM  [ ] Vinhomes  [ ] Vinmec  [ ] Khác`
- **Ai đang đau (Actor)?** Điều phối viên và tài xế gặp sự cố pin thực địa.
- **Workflow thủ công hiện tại (3-5 bước):**  
  `1) Tài xế gọi báo pin yếu` → `2) Điều phối viên tra GPS` → `3) Tra trạm sạc trống phù hợp` → `4) Soạn tin hướng dẫn` → `5) Liên hệ cứu hộ nếu cần`
- **Bước tốn thời gian/lỗi nhất:** Bước 3-4 (⏱ ~10-12 phút/lượt).
- **AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 3-4 (tổng hợp dữ liệu trạm + draft nội dung hướng dẫn).
- **Metric đo thành công (có số):**  
  - Giảm tổng thời gian xử lý từ ~15 phút xuống dưới 3 phút/lượt.  
  - Tỉ lệ hướng dẫn đúng loại trạm/cổng sạc đạt >=98%.
- **Quick Architecture:** `[ ] No AI  [ ] Rule  [x] LLM  [ ] Agent`

### QUICK PROBLEM CARD #3
- **Bài toán (1 câu):** Tạo bản nháp tóm tắt xuất viện tại Vinmec từ dữ liệu bệnh án để bác sĩ duyệt nhanh.
- **Công ty thành viên:** `[ ] VinFast  [ ] Xanh SM  [ ] Vinhomes  [x] Vinmec  [ ] Khác`
- **Ai đang đau (Actor)?** Bác sĩ điều trị và điều dưỡng.
- **Workflow thủ công hiện tại (3-5 bước):**  
  `1) Mở bệnh án điện tử` → `2) Tổng hợp xét nghiệm/chẩn đoán` → `3) Viết tóm tắt thủ công` → `4) Rà soát` → `5) In và bàn giao`
- **Bước tốn thời gian/lỗi nhất:** Bước 2-3 (⏱ ~20-30 phút/bệnh nhân).
- **AI có thể nhảy vào hỗ trợ ở bước nào?** Bước 2-3 (trích xuất thông tin + sinh nháp theo mẫu).
- **Metric đo thành công (có số):**  
  - Giảm thời gian soạn từ ~25 phút xuống dưới 8 phút/bệnh nhân.  
  - Tỉ lệ bác sĩ chấp nhận bản nháp với chỉnh sửa nhẹ >=85%.
- **Quick Architecture:** `[ ] No AI  [ ] Rule  [x] LLM  [ ] Agent`

---

## Kết luận Phase 1-2
- **Topic được chọn cho báo cáo nhóm:** Xanh SM — hỗ trợ điều phối sự cố pin xe điện thực địa.  
- **Lý do chọn:** Workflow rõ, đo được ROI nhanh, có thể kiểm soát rủi ro bằng HITL + fallback cứu hộ.
