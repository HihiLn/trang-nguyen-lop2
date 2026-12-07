# Luyện thi Trạng Nguyên Tiếng Việt – Lớp 2

Web luyện thi kiểu Azota: làm bài → nộp → chấm điểm → xem đáp án và lời giải từng câu.

- **Thi Hương** (kì thi chính): 30 đề tổng hợp.
- **Luyện đề**: Chuyên đề Chính tả (tập trung âm đầu tr/ch, s/x, d/gi/r, l/n, c/k, g/gh, ng/ngh), Sắp xếp trật tự, Từ và câu, Tự nhiên – Xã hội & Văn hóa, mỗi chủ đề 30 đề.
- Mỗi đề có 30 câu, làm trong 30 phút, mỗi câu 10 điểm. Đề 1–15 khó, 16–25 trung bình, 26–30 dễ.

## Mở web
Bấm đúp vào `Mo web Trang Nguyen.command`, hoặc chạy:

    python3 -m http.server 8770

rồi mở http://localhost:8770 (mở thẳng file index.html cũng được).

## Sửa / thêm câu hỏi
1. Sửa nội dung trong `tools/banks.py`. Cách sinh từng dạng câu nằm trong `tools/gen.py`.
2. Chạy `python3 tools/gen.py` để tạo lại `data/exams.js`.
3. Tăng số `?v=` của `exams.js` trong `index.html` để trình duyệt tải bản mới.

Bài đang làm và điểm cao nhất được lưu trong trình duyệt (localStorage).
