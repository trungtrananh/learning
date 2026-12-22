# Task 6 — Dựng dashboard Power BI cho churn và tín hiệu tín dụng

> Loại tài liệu **Master** · [Tiến độ](task_6_tiendo.md) · [Checklist](../check_list.md)  
> Phạm vi **Buổi 7.**

## Mục tiêu

Tạo báo cáo phân biệt churn đã quan sát, cảnh báo dự báo và tín hiệu tín dụng để ưu tiên hồ sơ.

## Đầu vào và phụ thuộc

- Bắt đầu khi đầu ra của [Task 5](../task_5/Task_5.md) đã sẵn sàng. Xem sản phẩm và kết quả kiểm tra trong nhật ký của Task đó.
- [Đề cương hiện hành](../de_cuong_khoa_hoc.md)
- [Kiến trúc](../kientruc_hethong.md)

## Sản phẩm cần bàn giao

- Báo cáo Power BI mẫu, định nghĩa chỉ số, hướng dẫn đổi nguồn và cách đối soát với dữ liệu Python.
- Trang tổng quan và trang danh sách rà soát với điểm churn, DPD, dư nợ, mức sử dụng hạn mức và bộ lọc theo ngày hoặc nhóm thẻ.
- Hai hồ sơ có điểm churn tương tự và khác cờ tín dụng để thực hành giải thích đường phân luồng.

Vị trí dự kiến trong repo

- `course/credit-risk/lessons/07-power-bi-and-review/`

## Tiêu chí nghiệm thu

- [ ] Tải lại được báo cáo từ dữ liệu giả lập. Đối soát ít nhất hai chỉ số qua hai tổ hợp bộ lọc.
- [ ] Tỷ lệ churn thực tế chỉ dùng các hồ sơ đủ thời gian theo dõi. Tỷ lệ cảnh báo dùng tập đủ điều kiện chấm điểm của kỳ tương ứng. Dư nợ được tính theo ngày chốt.
- [ ] Người học có thể truy về hồ sơ gốc và nêu khi nào phải chuyển rà soát tín dụng trước khi cân nhắc giữ chân.

Khi bàn giao, ghi đường dẫn sản phẩm và kết quả kiểm tra vào [nhật ký](task_6_tiendo.md), rồi cập nhật dòng Task 6 trong [checklist](../check_list.md).
