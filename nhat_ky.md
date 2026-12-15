# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Bùi Hoàng Anh
Lớp: CNTT3

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" | Giữ | Cùng cấp với mục "Đăng ký" | Script: mục "Dàn ý của trang khớp với đề" đạt |
| 3 cặp `<h3>` + `<p>`| Giữ | Mỗi câu hỏi là một mục con kèm một đoạn trả lời, chỉ dùng thẻ đã học | Elements: 3 `<h3>`, mỗi `<h3>` kèm đúng 1 `<p>` |
| Câu "Nộp cho lớp trưởng cùng phiếu đăng ký" | Giữ, Sửa hoặc Loại bỏ | Trang chỉ ghi bước 3 là nộp lệ phí cho lớp trưởng, không nói nộp cùng phiếu; AI suy diễn thêm | Đối chiếu mục "Các bước đăng ký", bước 2 và 3 tách riêng |

## Câu lệnh đã gửi cho AI

(Dán nguyên văn câu lệnh bạn đã gửi cho AI vào đây.)
```text
Bối cảnh: Liên chi đoàn khoa Công nghệ tổ chức giải chạy "Một Vòng Sân Trường" để gây quỹ mua sách cho thư viện ký túc xá. Tôi có một trang HTML giới thiệu giải (dán mã bên dưới).

Yêu cầu: Thêm mục lớn "Câu hỏi thường gặp" đặt sau mục "Đăng ký", trước đường kẻ ngang cuối trang, gồm 3 câu hỏi. Mỗi câu hỏi là một mục con kèm một đoạn trả lời.

Ràng buộc:
- Viết bằng HTML, chỉ dùng <h2>, <h3>, <p> (kiến thức Session 01), không class, không style, không thẻ lạ.
- Mục lớn dùng <h2>, cùng cấp với "Đăng ký"; mỗi câu hỏi dùng <h3>.
- Chỉ dùng thông tin có sẵn trong trang, không tự thêm số liệu, kênh liên hệ hay hạn chót.
- Giọng văn chính xác, ngắn gọn.
- Chỉ trả về đoạn mã cần chèn và nói rõ chèn ở đâu.
```
