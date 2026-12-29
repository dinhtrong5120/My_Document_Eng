# Ghi chú chỉnh sửa đề Reading ETS

## Nội dung cuộc trao đổi

1. Đề xuất commit message cho các sửa đổi OCR và dấu trống trong ETS 2018.
2. Áp dụng cùng cách sửa cho các bộ ETS còn lại. Đợt rà soát đã chỉnh 65 đề Reading trong 26 file TXT, từ ETS 2018 đến ETS 2024.
3. Kiểm tra cả 28 file TXT ETS và ngắt dòng để mỗi dòng dài tối đa **120 ký tự**.
4. Dùng hai ảnh và bản PDF trích để đối chiếu từng nhóm câu 176–200 ở Part 7 của ETS 2018, đề số 2.

## Cách chỉnh sửa

- Xác định đúng đề và nhóm câu trước khi sửa. Một file TXT có thể chứa nhiều đề dùng lại số câu 101–200.
- Đối chiếu với ảnh hoặc PDF để sửa chữ bị nhận dạng sai, khôi phục phần bị thiếu và loại bỏ số trang hoặc ký tự rác.
  Nếu nguồn chưa đủ rõ, ghi lại chỗ cần đối chiếu thêm.
- Ở Part 5, dùng `-------` cho chỗ trống. Ở Part 6, đặt số cạnh dấu trống theo dạng `(131) -------`.
- Ở Part 7, trình bày tài liệu đọc trước, rồi đến các câu hỏi theo thứ tự. Tách To, From, Date, Subject và Attachment
  thành các dòng riêng khi có trong nguồn. Giữ bảng theo từng hàng, thực đơn theo từng món và lịch theo từng mốc.
- Ngắt dòng tại khoảng trắng để mỗi dòng trong TXT dài tối đa 120 ký tự. Giữ số câu và dấu trống Part 6 trên cùng dòng.
- Sau khi sửa, so sánh diff để kiểm tra chỉ những phần liên quan thay đổi. Kiểm tra đủ câu hỏi, đủ lựa chọn A–D
  và chạy `git diff --check`.

## Ví dụ đã đối chiếu trong ETS 2018, đề số 2

Các nhóm câu dưới đây nằm trong file [ETS2018.txt](ETS_2018/TEST2/ETS2018.txt) của thư mục `TEST2`.
Lúc chỉnh sửa, đề này còn nằm trong file gộp 5 đề ở thư mục `TEST1`; nay mỗi đề đã tách thành một thư mục riêng.

| Câu | Tài liệu | Đã sửa |
| --- | --- | --- |
| 176–180 | Ticket Stack | Tách bốn bước đặt vé, khôi phục bảng giá và sửa phần đánh giá của Ned Collier. |
| 181–185 | Sole Assortment | Sửa các trường email, tách bốn mục của kế hoạch kinh doanh và trình bày từng mốc thời gian. |
| 186–190 | Central Craft | Đưa nội dung bị lẫn về đúng nhóm, sửa URL và email, khôi phục từng dòng trong bảng đơn hàng. |
| 191–195 | The Plum Room | Tách từng món trong thực đơn và chép lại phần nhận xét của Elianne Aude theo PDF. |
| 196–200 | Speaker Series | Khôi phục tin nhắn Dennis Carter gửi Mia Reyes và đưa lời nhắc kết thúc xuống sau câu 200. |

## Commit message đã đề xuất

```text
fix: restore missing blanks and correct OCR in ETS 2018–2024 reading tests
```

## Yêu cầu có thể dùng lại

> Đối chiếu ảnh hoặc PDF đính kèm với đúng đề và nhóm câu trong file TXT ETS. Sửa lỗi OCR, khôi phục phần bị thiếu
> và trình bày lại các email, bảng, lịch hoặc thực đơn theo tài liệu gốc. Giữ câu hỏi và lựa chọn A–D theo thứ tự.
> Mỗi dòng tối đa 120 ký tự. Kiểm tra lại sau khi sửa và báo rõ phần nào còn cần đối chiếu.
