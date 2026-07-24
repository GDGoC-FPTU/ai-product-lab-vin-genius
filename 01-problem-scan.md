# 🔍 Phase 1 — SCAN: Tìm Kiếm Cơ Hội (Cá Nhân)

Dưới đây là kết quả quét cơ hội ứng dụng AI trong hoạt động vận hành của các công ty thành viên thuộc tập đoàn Vingroup, sử dụng phương pháp luận **4 Lenses (Thấu kính)** để phát hiện các điểm tắc nghẽn (bottlenecks).

| # | Đơn vị thành viên | Lăng kính (Lens) | Mô tả chi tiết bài toán / Điểm tắc nghẽn |
|---|-------------------|------------------|-----------------------------------------|
| 1 | **Xanh SM (GSM)** | Lặp lại (Repetitive) | So khớp và phân bổ lại cuốc xe khi khách hàng yêu cầu thay đổi lộ trình hoặc điểm đến đột xuất giữa chừng. |
| 2 | **Xanh SM (GSM)** | Tốn thời gian (Time-consuming) | Điều phối viên xử lý thủ công các báo cáo khẩn cấp từ tài xế về sự cố pin/trạm sạc trên đường (mất 12-15 phút/lượt). |
| 3 | **VinFast** | Lặp lại (Repetitive) | Đối chiếu và so khớp hóa đơn sạc điện hằng tuần với các nhà vận hành trạm sạc đối tác. |
| 4 | **Vinhomes** | AI-upgrade | Phân loại và tự động phân tuyến phản hồi/khiếu nại của cư dân trên App Vinhomes Resident (hiện tại CSKH trả lời rập khuôn, mất ~12 tiếng). |
| 5 | **Vinmec** | Pain từ người khác (Stakeholder Pain) | Bác sĩ mất nhiều thời gian viết tóm tắt hồ sơ bệnh án khi xuất viện (mất 20-30 phút/bệnh nhân, bác sĩ phàn nàn vì quá tải). |
| 6 | **Xanh SM (GSM)** | Tốn thời gian (Time-consuming) | Phân tích lý do khách hàng hủy chuyến từ file ghi âm cuộc gọi tổng đài và ghi chú của tài xế để cải thiện hệ thống. |

---

# 🃏 Phase 2 — QUICK-ASSESS: 3 Quick Problem Cards (Cá Nhân)

Tôi chọn ra **3 bài toán tiềm năng nhất** từ danh sách SCAN để phân tích nhanh độ khả thi và thiết lập các thẻ thông tin bài toán.

## 🎴 Thẻ Bài Toán 1: Sự cố sạc pin thực địa (Xanh SM)
```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán: Tài xế Xanh SM báo cáo sự cố sạc pin / hết pin    │
│ giữa đường cần điều phối cứu hộ hoặc trạm sạc gần nhất.     │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Tài xế (chờ đợi), Điều phối viên (quá tải)     │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Tài xế gọi tổng đài điều vận báo hết pin               │
│   → 2. Điều phối viên tra cứu thủ công vị trí xe trên bản đồ│
│   → 3. Tra cứu thủ công các trạm sạc VinFast còn trụ trống   │
│   → 4. Viết tin nhắn chỉ dẫn/đường đi gửi qua App tài xế    │
│   → 5. Liên hệ đội xe cứu hộ nếu xe đã cạn kiệt pin         │
│                                                             │
│ Bước nào tốn nhất? Bước 3-4 (⏱ 12 phút/lượt)                │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 3-4              │
│ (Tự động hóa lấy vị trí -> Tra cứu trạm trống -> Draft tin) │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Giảm thời gian xử lý sự cố từ 15 phút ──> dưới 3 phút.      │
│                                                             │
│ Quick Architecture: [x] LLM Feature (Tự động soạn chỉ dẫn)   │
└─────────────────────────────────────────────────────────────┘
```

## 🎴 Thẻ Bài Toán 2: Phân loại ý kiến cư dân (Vinhomes)
```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                       │
│                                                             │
│ Bài toán: Tự động phân loại và định tuyến ý kiến/phản ánh   │
│ cư dân Vinhomes tới đúng ban quản lý từng tòa nhà.          │
│ Công ty thành viên: [x] Vinhomes                            │
│                                                             │
│ Ai đang đau? Cư dân (chờ lâu), CSKH Vinhomes (phân loại tay)│
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Cư dân gửi phản ánh lên ứng dụng Vinhomes Resident     │
│   → 2. Nhân viên CSKH trung tâm đọc và phân loại thủ công    │
│   → 3. Chuyển tiếp phiếu yêu cầu đến BQL tòa nhà tương ứng  │
│   → 4. BQL phản hồi cư dân và đóng ticket                    │
│                                                             │
│ Bước nào tốn nhất? Bước 2-3 (Phân loại thủ công mất 3-4 tiếng)│
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2                 │
│ (Phân loại tự động dựa trên phân tích ngữ nghĩa nội dung)    │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Giảm thời gian chuyển tiếp ticket từ 4 tiếng ──> dưới 5 phút.│
│                                                             │
│ Quick Architecture: [x] Rule-based + LLM Feature             │
└─────────────────────────────────────────────────────────────┘
```

## 🎴 Thẻ Bài Toán 3: Tóm tắt lý do hủy chuyến (Xanh SM)
```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán: Phân tích file ghi âm cuộc gọi hủy chuyến để tìm  │
│ nguyên nhân gốc rễ và đưa ra khuyến nghị vận hành.          │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Đội kiểm soát chất lượng (QA), Ban Giám đốc    │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Hệ thống xuất danh sách các cuốc xe bị hủy             │
│   → 2. Nhân viên QA nghe lại ghi âm cuộc gọi ngẫu nhiên      │
│   → 3. Ghi chép thủ công lý do hủy vào bảng Excel           │
│   → 4. Tổng hợp báo cáo hàng tuần gửi Ban Giám đốc           │
│                                                             │
│ Bước nào tốn nhất? Bước 2-3 (Mất 10 phút/cuộc gọi cứu hộ)   │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (Chuyển audio thành text -> Trích xuất thực thể & lý do)    │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Tăng tỷ lệ mẫu phân tích từ 2% ──> 100% cuộc gọi hủy chuyến. │
│                                                             │
│ Quick Architecture: [x] LLM Offline Batch processing         │
└─────────────────────────────────────────────────────────────┘
```
