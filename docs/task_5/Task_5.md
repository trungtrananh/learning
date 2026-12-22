# Task 5 — Soạn lab Python huấn luyện và đánh giá mô hình churn

> Loại tài liệu **Master** · [Tiến độ](task_5_tiendo.md) · [Checklist](../check_list.md)  
> Phạm vi **Buổi 5–6.**

## Mục tiêu

Hướng dẫn học viên tự chạy Logistic Regression và giải thích cách chọn ngưỡng dự báo.

## Đầu vào và phụ thuộc

- Bắt đầu khi đầu ra của [Task 4](../task_4/Task_4.md) đã sẵn sàng. Xem sản phẩm và kết quả kiểm tra trong nhật ký của Task đó.
- [Đề cương hiện hành](../de_cuong_khoa_hoc.md)
- [Quy ước tại bàn giao](../ban_giao.md)

## Sản phẩm cần bàn giao

- Notebook học viên, notebook lời giải và hướng dẫn cục bộ. Tiền xử lý, huấn luyện Logistic Regression, chấm điểm các kỳ theo thứ tự thời gian.
- Ma trận nhầm lẫn, precision, recall, AUROC, số cảnh báo và bảng so sánh ít nhất ba ngưỡng trên validation. Ghi năng lực rà soát giả định và kết quả của ngưỡng đã chọn trên test.
- Tệp xuất cho Power BI gồm mã thẻ giả lập, T, điểm churn, nhãn nếu có, cờ cảnh báo và thông tin liên kết snapshot tín dụng.

Vị trí dự kiến trong repo

- `course/credit-risk/lessons/05-python-modeling/`
- `course/credit-risk/lessons/06-model-evaluation/`

## Tiêu chí nghiệm thu

- [ ] Notebook chạy từ đầu đến cuối với CSV giả lập. Mốc chia đảm bảo dữ liệu và nhãn sẵn có tại thời điểm học hoặc lựa chọn ngưỡng; preprocessing được học từ train.
- [ ] Ngưỡng được chọn bằng validation trước khi báo cáo test. Đầu ra dùng đúng khóa thẻ–T và đối soát được số hồ sơ được gắn cờ.

Khi bàn giao, ghi đường dẫn sản phẩm và kết quả kiểm tra vào [nhật ký](task_5_tiendo.md), rồi cập nhật dòng Task 5 trong [checklist](../check_list.md).
