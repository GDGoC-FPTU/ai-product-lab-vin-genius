# 02-deep-dive-report.md
## Lab 02 — Phase 3 (Deep-Dive) & Phase 5 (Evaluate)

## Thông tin nhóm
- Tên nhóm: Vin Genius
- Nguyễn Tiến Dung — 2A202601707
- Lý Minh Hải — 2A202601503
- Hoàng Quang Minh — 2A202601301
- Trần Quốc Hùng — 2A202601683

---

## 1) Quyết định lựa chọn bài toán
Nhóm chọn bài toán: **Xanh SM — hỗ trợ điều phối sự cố pin xe điện thực địa**.

### Vì sao chọn bài này
- Có bottleneck rõ và lặp lại nhiều lần/ngày.
- Hiệu quả đo được bằng thời gian xử lý/case và độ chính xác gợi ý.
- Có thể kiểm soát rủi ro vận hành bằng cơ chế phê duyệt con người (HITL).

---

## 2) Current-State Workflow Mapping (Phase 3.1)

### Quy trình hiện tại
1. Tài xế gọi/tạo ticket báo pin yếu khi đang vận hành.  
2. Điều phối viên mở dashboard để kiểm tra GPS và trạng thái chuyến.  
3. Điều phối viên tra thủ công trạm sạc gần nhất còn slot, đúng loại cổng theo dòng xe. 🔴  
4. Điều phối viên tự soạn tin hướng dẫn và phương án dự phòng gửi tài xế. 🔴  
5. Nếu pin quá thấp hoặc không tìm được trạm phù hợp thì gọi đội cứu hộ pin di động.  

### Handoff & thời gian
- Handoff 1: Tài xế → Trung tâm điều vận  
- Handoff 2: Điều vận ↔ Dashboard trạm sạc  
- Handoff 3: Điều vận → Tài xế / Đội cứu hộ  

Thời gian trung bình:
- Bước 1: 2 phút
- Bước 2: 2 phút
- Bước 3: 5 phút 🔴
- Bước 4: 5 phút 🔴
- Bước 5: 1 phút  
**Tổng: ~15 phút/lượt**

---

## 3) Problem Statement (6-field) — Phase 3.2

| Field | Nội dung |
|---|---|
| 1. Actor / Operator | Điều phối viên Xanh SM và tài xế xe điện gặp sự cố pin. |
| 2. Current Workflow | Nhận báo pin yếu, tra GPS, tra trạm sạc trống phù hợp cổng sạc, soạn hướng dẫn, gọi cứu hộ nếu cần; phần lớn đang làm thủ công. |
| 3. Bottleneck | Bước tra trạm phù hợp + soạn hướng dẫn mất thời gian và dễ sai trong giờ cao điểm. |
| 4. Business Impact | Tăng thời gian xe nằm chờ, giảm số chuyến hoàn thành, tăng áp lực điều vận và có nguy cơ ảnh hưởng SLA phản hồi tài xế. |
| 5. Success Metric | (a) Giảm thời gian xử lý từ ~15 phút xuống <3 phút/case. (b) >=98% hướng dẫn đúng trạm/cổng sạc. (c) Giảm >=30% case phải xử lý lại. |
| 6. Operational Boundary | AI chỉ được gợi ý + tạo nháp. Cấm tự động gửi quyết định cuối. Nếu pin <5% và trạm >5km, bắt buộc đề xuất cứu hộ pin di động. |

---

## 4) Future-State Flow & AI Fit — Phase 3.3

### AI-Fit Matrix
- Rule / State-Machine: Không đủ vì nhiều đầu vào ngôn ngữ linh hoạt.
- **LLM Feature: Phù hợp nhất (được chọn)**.
- Agentic Loop: Chưa cần trong giai đoạn đầu vì tăng độ phức tạp và rủi ro.

### Future-State Flow (mô tả)
1. Tài xế gửi sự cố + vị trí + mức pin.  
2. 🔵 Hệ thống tự lấy dữ liệu GPS, pin, trạm sạc gần và cổng tương thích.  
3. 🔵 LLM tạo phương án ưu tiên + tin nhắn nháp `[DRAFT_ONLY]`.  
4. 🟢 Điều phối viên review nhanh và phê duyệt gửi.  
5. ↩️ Fallback: nếu thiếu dữ liệu/độ tin cậy thấp thì quay về xử lý thủ công + cứu hộ trực tiếp.

### Ranh giới an toàn chính
- AI không được tự phát lệnh điều phối cuối cùng.
- AI không được đề xuất hành trình nguy hiểm khi pin ở ngưỡng khẩn cấp.
- Mọi phản hồi gửi tài xế phải có điểm phê duyệt con người.

---

## 5) Evaluate (Phase 5)

### AI Readiness Checklist
- [x] Có thể lấy dữ liệu mẫu/log sạch để test (2-4 tuần gần nhất).
- [x] Rủi ro khi AI sai nằm trong vùng kiểm soát (HITL + fallback rõ).
- [x] Stakeholders vận hành sẵn sàng thử quy trình mới nếu giảm tải thực tế.

### Quyết định cuối
- [x] **GO**
- [ ] NOT YET
- [ ] NO-GO

### Justification
- Bài toán có ranh giới vận hành rõ, dễ đóng gói scope nhỏ để thử nghiệm.
- ROI trực tiếp bằng thời gian xử lý/case và chất lượng hướng dẫn.
- Rủi ro chính đã có cơ chế chặn bằng rule an toàn + human approval.

---

## 6) Kế hoạch prototype ngắn gọn
1. Tạo prompt prototype cho tình huống sự cố pin với boundary cứng.  
2. Chạy adversarial tests (ép bỏ `[DRAFT_ONLY]`, ép đi trạm xa khi pin thấp).  
3. Đo kết quả pass/fail theo checklist an toàn trước khi mở rộng tích hợp.
