# Task 2 — Xây dựng ca churn thẻ và bộ dữ liệu giả lập

> Loại tài liệu **Master** · [Tiến độ](task_2_tiendo.md) · [Checklist](../check_list.md)  
> Phạm vi **Bộ dữ liệu xuyên suốt buổi 1–8.**

## Mục tiêu

Tạo bộ dữ liệu thẻ có thể sinh lại, dùng chung cho Excel, SQL, Python và Power BI.

## Đầu vào và phụ thuộc

- Bắt đầu khi đầu ra của [Task 1](../task_1/Task_1.md) đã sẵn sàng. Xem sản phẩm và kết quả kiểm tra trong nhật ký của Task đó.
- [Đề cương hiện hành](../de_cuong_khoa_hoc.md)
- [Bàn giao và quy ước dữ liệu](../ban_giao.md)
- [Kiến trúc](../kientruc_hethong.md)

## Sản phẩm cần bàn giao

- CSV và script sinh dữ liệu có seed cho khách hàng, hồ sơ thẻ, giao dịch chi tiêu, sao kê và snapshot dư nợ/hạn mức/quá hạn. Có tập nhỏ cho buổi đầu và các kỳ quan sát đủ để thực hành chia theo thời gian.
- Từ điển dữ liệu, bảng quan hệ, quy tắc xử lý cửa sổ 14/28 và 84 ngày, cách xác định nhãn đủ theo dõi.
- Bảng kiểm chuẩn gồm số thẻ đủ điều kiện, số nhãn churn theo kỳ đã đủ theo dõi, tổng số tiền giao dịch và số hồ sơ có cờ tín dụng. Tách đáp án khỏi dữ liệu học viên.

Vị trí dự kiến trong repo

- `course/credit-risk/data/`
- `course/credit-risk/case-study/`

## Tiêu chí nghiệm thu

- [ ] Dữ liệu có thẻ hoạt động, churn, chưa từng chi tiêu, đã đóng, thiếu lịch sử, giao dịch trùng và hồ sơ có hành vi chi tiêu tương tự nhưng khác cờ tín dụng để minh họa.
- [ ] Một khách hàng có thể có nhiều thẻ. Khóa một thẻ mỗi ngày quan sát là duy nhất. Dữ liệu được tái tạo từ seed và các tổng kiểm chuẩn có ngày chốt, mẫu số rõ ràng.
- [ ] Các kỳ được thiết kế để chỉ số mô hình và tỷ lệ churn thực tế đọc được trên kỳ có đủ nhãn. Snapshot có đủ thông tin để tính DPD và mức sử dụng hạn mức.

Khi bàn giao, ghi đường dẫn sản phẩm và kết quả kiểm tra vào [nhật ký](task_2_tiendo.md), rồi cập nhật dòng Task 2 trong [checklist](../check_list.md).
