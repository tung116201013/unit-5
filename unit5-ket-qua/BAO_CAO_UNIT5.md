# UNIT 5: GLOBAL WARMING — BÁO CÁO KẾT QUẢ

```text
UNIT 5 — KẾT QUẢ
Số câu:   10 / 10 / 15 / 30 / 10 / 12 / 5 / 5 / 40 = 137
Gói A: 137/137 · Gói B: 7/7 đoạn · Gói C: 137/137 · gợi ý: 6/6
ghep_u5.py kiem: Lỗi: 0
kiem_tra.py: 0 cảnh báo trên cả 137 câu (chỉ còn 6 báo giả từ regex [a-e] cũ ở 3 câu sắp xếp 6 ý a–f: u5e5 câu 7, 9 và u5pt câu 14)
Kiểm thử web (ghép thử vào index.html bằng ghep_u5.py ghep + chạy Chromium headless): 0 lỗi trang, 0 cảnh báo [U5]
Đáp án tôi chọn khác đề cương (7 câu, lưu đủ lời giải riêng trong ai.json):
  - u5e3 câu 14: đề cương D (To try), tôi A (Trying) — rút gọn mệnh đề chủ động tự nhiên hơn "To try to reduce"
  - u5e4 câu 21: đề cương B (harmful emissions gases), tôi D (harmful gases emissions) — B sai trật tự danh từ chính (chuẩn nhất: harmful gas emissions)
  - u5e5 câu 9:  đề cương B (c-b-f-a-d-e), tôi D (c-a-f-b-d-e) — gom trọn cơ chế c-a-f rồi mới nêu 3 ưu điểm b-d-e
  - u5pt câu 7:  đề cương C (For example), tôi B (However) — carpool vẫn đi ô tô (in one car), không phải ví dụ của public transport
  - u5pt câu 16: đề cương B (d-a-c-b), tôi D (b-a-d-c) — B đảo ngược mạch bài gốc Pau Costa Foundation và tách "these climatic anomalies" khỏi câu d
  - u5pt câu 39: đề cương C, tôi B — C trái hẳn đoạn 1; B suy luận đúng từ đoạn 3–4 (Cách mạng Công nghiệp)
  - u5pt câu 40: đề cương B, tôi C — B trái hẳn đoạn 1; C tóm tắt trọn chuỗi nhân quả cả 6 đoạn
Lỗi đề lớn (giữ nguyên đề cương, ghi chú rõ):
  - u5e5 câu 4: đề thiếu câu e dù 4 phương án đều ghi -e (order ghi d-c-a-b theo 4 câu hiện có)
  - u5e5 câu 8: không có phương án đúng a-b-c-d-e (câu d "sau khi thu mêtan" đứng trước câu c "mêtan sinh ra")
Lỗi đề khác: u5e2 câu 4 (thiếu dấu chấm), câu 6 (in viết thường đầu câu); u5e4 câu 22 (A=B), câu 25 (large amounts of experts); u5e5 câu 3 (A=B), câu 6 (phương án A lặp c), câu 7 (A=C), câu 9 (A=C, fumed, CO,), câu 10 (growing more concern); u5e6 câu 3 (carefull); u5e7 câu 1 (preventiopn), câu 3 (defict); u5pt câu 16 (get worst, wildfires. and extremes.), câu 22 (Only through... không đảo ngữ ở cả 4 phương án).
Tệp: A.json B.json C.json hint.json ai.json U5_ghi_chu_dap_an.md Unit5_doc_duyet.docx U5_KET_QUA.zip
```

## Ghi chú triển khai
- File `index.html` ở thư mục gốc repo được **giữ nguyên** để giáo viên đọc duyệt `Unit5_doc_duyet.docx` (bảng màu 1 – Navy cổ điển) trước khi ghép chính thức.
- Sau khi duyệt xong, ghép vào web bằng lệnh:
  ```bash
  python3 ghep_u5.py ghep unit5-ket-qua index.html index_moi.html
  ```
  (đặt `u5_de.json` và `u5_key.json` cùng thư mục `unit5-ket-qua` khi chạy).
- Chi tiết các câu nghi sai và ghi chú về **Exercise 9: REWRITE (10 câu)** xem tại `U5_ghi_chu_dap_an.md`.
