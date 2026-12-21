# Task 2 — Xây dựng ca vay tiêu dùng và bộ dữ liệu giả lập

> Loại tài liệu **Master** · [Tiến độ](task_2_tiendo.md) · [Checklist](../check_list.md)  
> Phạm vi **Chuẩn bị dữ liệu dùng chung cho buổi 2–9.**

## Mục tiêu

Tạo một bộ dữ liệu nhất quán để tái hiện danh mục vay tiêu dùng, kiểm thử kết quả và sử dụng lại qua bốn công cụ.

## Đầu vào và phụ thuộc

- Bắt đầu khi đầu ra của [Task 1](../task_1/Task_1.md) đã sẵn sàng. Xem mục sản phẩm và bài kiểm tra trong nhật ký của Task đó.
- [Kiến trúc tham chiếu](../kientruc_hethong.md)
- [Đề cương](../de_cuong_khoa_hoc.md)

## Sản phẩm cần bàn giao

- Bộ CSV giả lập và script sinh lại với seed cố định cho khách hàng, khoản vay, kỳ trả nợ, giao dịch thu nợ và snapshot dư nợ theo kỳ.
- Từ điển trường, khóa, grain, cách xử lý trả một phần, sơ đồ quan hệ, nguồn gốc dữ liệu và ngày chốt chuẩn.
- Tệp đáp án chuẩn cho số khoản vay, tổng dư nợ và tỷ lệ quá hạn theo dư nợ. Dữ liệu có bản gốc lỗi có chủ đích và bản sạch kiểm chuẩn.

Vị trí dự kiến trong repo:

- `course/credit-risk/data/`
- `course/credit-risk/case-study/`

## Tiêu chí nghiệm thu

- [ ] Có ca đúng hạn, dư nợ quá hạn, trả một phần, nhiều kỳ chậm, khoản tất toán và bản ghi lỗi có lời giải.
- [ ] Tái tạo được cùng dữ liệu từ seed. Kiểm tra khóa, bội số của phép nối, phạm vi ngày và chênh lệch số dư.
- [ ] Tài liệu giải thích rõ tử số, mẫu số, đơn vị và ngày chốt của từng chỉ số. Đáp án chuẩn tách khỏi tệp học viên.

Khi bàn giao, ghi đường dẫn sản phẩm và kết quả kiểm tra vào [nhật ký](task_2_tiendo.md), rồi cập nhật dòng Task 2 trong [checklist](../check_list.md).
