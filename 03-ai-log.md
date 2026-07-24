# 03-ai-log.md
## Lab 02 — Phase 6 Reflection (AI Log)

## Thông tin sinh viên
- Họ và tên: Nguyễn Tiến Dung
- MSSV: 2A202601707
- Nhóm: Vin Genius

---

## 1) AI đã giúp gì trong buổi lab
Trong quá trình làm bài, mình dùng AI như một thought-partner để:
- Brainstorm nhanh danh sách pain points theo 4 lenses cho các công ty thành viên Vingroup.
- Tạo bản nháp nhanh cho 3 quick problem cards và so sánh mức độ khả thi giữa các topic.
- Chuẩn hóa problem statement 6-field để có metric đo được thay vì mô tả chung chung.
- Gợi ý cấu trúc future-state flow có HITL và fallback để giảm rủi ro triển khai.

Hiệu quả lớn nhất là tiết kiệm thời gian từ khâu “nghĩ khung” sang “điền dữ liệu thực tế”.

---

## 2) AI đã sai gì / chưa tốt ở đâu
AI có một số điểm chưa đúng kỳ vọng:
- Có lúc đề xuất hướng “agent tự trị” quá sớm dù bài toán chỉ cần LLM feature + rule an toàn.
- Một số metric ban đầu AI đưa ra thiếu baseline thực tế (quá đẹp, khó kiểm chứng).
- Có đoạn mô tả workflow hơi “đúng về lý thuyết” nhưng chưa sát áp lực vận hành giờ cao điểm.

Điểm rút ra: không nên copy nguyên output AI nếu chưa đối chiếu với bối cảnh nghiệp vụ.

---

## 3) Mình đã sửa đổi prompt và cách làm ra sao
Để AI trả lời thực tế hơn, mình sửa prompt theo hướng:
- Bắt buộc AI xuất metric có baseline và target định lượng.
- Bắt buộc nêu rõ operational boundary (được làm gì / cấm gì).
- Bắt buộc có HITL và fallback khi AI không chắc chắn hoặc dữ liệu thiếu.
- Thêm điều kiện phản biện kiểu “đóng vai CFO + Operations Lead” để soi rủi ro chi phí và khả thi.

Sau khi thêm các ràng buộc này, output ổn định hơn và dùng được cho báo cáo.

---

## 4) Bài học cá nhân sau buổi lab
- **Problem first, AI second**: chọn đúng bài toán quan trọng hơn chọn công nghệ “ngầu”.
- AI phù hợp nhất khi hỗ trợ các bước ngôn ngữ/tổng hợp, không nên tự động hóa toàn bộ quyết định vận hành ngay.
- Chất lượng đầu ra phụ thuộc mạnh vào prompt boundary và tiêu chí đánh giá định lượng.

Kết luận cá nhân: AI rất hữu ích để tăng tốc tư duy sản phẩm, nhưng để ra quyết định triển khai thật thì vẫn cần kiểm soát bằng dữ liệu thực và vòng duyệt con người.
