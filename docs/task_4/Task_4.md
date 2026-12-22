# Task 4 — Soạn lab SQL tích hợp dữ liệu và tạo biến churn

> Loại tài liệu **Master** · [Tiến độ](task_4_tiendo.md) · [Checklist](../check_list.md)  
> Phạm vi **Buổi 3–4.**

## Mục tiêu

Dùng SQL ghép dữ liệu thẻ, giữ đúng grain và tạo bộ biến hành vi phục vụ mô hình.

## Đầu vào và phụ thuộc

- Bắt đầu khi đầu ra của [Task 3](../task_3/Task_3.md) đã sẵn sàng. Xem sản phẩm và kết quả kiểm tra trong nhật ký của Task đó.
- [Đề cương hiện hành](../de_cuong_khoa_hoc.md)

## Sản phẩm cần bàn giao

- Script nạp dữ liệu cục bộ, hướng dẫn JOIN/GROUP BY/CASE, truy vấn kiểm tra khóa, trùng lặp và số dòng.
- Truy vấn tạo tập thẻ đủ điều kiện, biến 14/28 ngày, số ngày từ lần chi tiêu cuối, và snapshot dư nợ, hạn mức, DPD tại T. Bảng nhãn được xác định theo kỳ 84 ngày đã đủ theo dõi.
- Bảng đầu vào notebook với khóa rõ ràng và bảng đối soát Excel–SQL.

Vị trí dự kiến trong repo

- `course/credit-risk/lessons/03-data-integration/`
- `course/credit-risk/lessons/04-feature-engineering/`

## Tiêu chí nghiệm thu

- [ ] Có thể chạy từ cơ sở dữ liệu cục bộ mới. Mỗi dòng đại diện đúng một thẻ tại T, kể cả khi khách hàng sở hữu nhiều thẻ.
- [ ] Số lượng và tổng chi tiêu khớp bảng kiểm chuẩn. Dữ liệu sau T chỉ đi vào phép gán nhãn và các biến đầu vào truy được về nguồn tại đúng mốc.

Khi bàn giao, ghi đường dẫn sản phẩm và kết quả kiểm tra vào [nhật ký](task_4_tiendo.md), rồi cập nhật dòng Task 4 trong [checklist](../check_list.md).
