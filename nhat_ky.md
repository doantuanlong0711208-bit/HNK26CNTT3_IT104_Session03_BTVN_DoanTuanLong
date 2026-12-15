# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Đoàn Tuấn Long
Lớp: HN-KS26-CNTT3

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" dùng thẻ `<h2>` | Giữ | Cùng cấp mục lớn với "Đăng ký", đặt trước thẻ `<hr>` cuối trang | Script `kiem_tra.py`: mục "Dàn ý của trang khớp với đề" đạt |
| Ba câu hỏi con dùng thẻ `<h3>` kèm đoạn trả lời `<p>` | Giữ | Không nhảy bậc tiêu đề (`h1` -> `h2` -> `h3`), đúng quy ước không dùng CSS hay thẻ ngoài Session 01 | Trình kiểm W3C Nu Html Checker báo "Document checking completed. No errors or warnings to show." |
| Thẻ `<section>` và thuộc tính `style` ban đầu AI gợi ý bao quanh mục FAQ | Loại bỏ | Vi phạm quy định kỹ thuật Session 01 (không dùng CSS và thẻ bố cục ngữ nghĩa) | Kiểm tra thẻ Elements trên DevTools ở 390 px và 1280 px hiển thị đúng kiểu mặc định, không cuộn ngang |

## Câu lệnh đã gửi cho AI

Hãy viết giúp tôi mã HTML cho phần mở rộng mục "Câu hỏi thường gặp" đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang giải chạy Một Vòng Sân Trường, gồm 3 câu hỏi (mỗi câu là một mục con kèm một đoạn trả lời), chỉ sử dụng kiến thức HTML cơ bản Session 01.