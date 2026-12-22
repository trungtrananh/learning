# Bàn giao khóa học churn thẻ tín dụng

Cập nhật **22/12/2026**. Ca thực hành hiện hành là dự báo ngừng chi tiêu thẻ tín dụng, kết hợp tín hiệu quá hạn và sử dụng hạn mức ở dashboard. Hình thức là 8 buổi trực tiếp, 120 phút mỗi buổi. Quyết định được ghi tại [D-06 đến D-09](quyet_dinh.md#quyết-định-hiện-hành).

## Điểm bắt đầu

1. Đọc [đề cương 8 buổi](de_cuong_khoa_hoc.md), mục áp dụng ca thẻ trong [kiến trúc](kientruc_hethong.md#áp-dụng-vào-ca-churn-thẻ-tín-dụng) và [template Theory–Lab](nguon/template-khoa-hoc.md).
2. Mở [Task 1](task_1/Task_1.md) và [nhật ký](task_1/task_1_tiendo.md). Đầu ra đầu tiên gồm giáo án 8 buổi, slide và ghi chú giảng viên buổi 1–2, sơ đồ vòng đời thẻ, phiếu thực hành phân loại thẻ và gán nhãn.
3. Bàn giao Task 1 theo [quy trình](phan_cong_session.md), sau đó dùng [checklist](check_list.md) để chuyển sang Task 2 xây dữ liệu giả lập có đáp án đối soát.

## Quy ước để các phần nối được với nhau

- Một dòng ở bảng phân tích ứng với một thẻ tại một ngày quan sát. Dùng mã thẻ, mã khách hàng và mã giao dịch giả lập.
- Quy ước T là đầu ngày quan sát. Biến hành vi dùng các khoảng ngày [T−14, T) và [T−28, T). Biến hồ sơ dùng phiên bản có sẵn tại T. Nhãn đọc giao dịch trong [T, T+84) ở kỳ đã đủ dữ liệu. Thiết kế các kỳ train, validation, test theo thứ tự thời gian; khi chốt mô hình và ngưỡng, chỉ dùng các nhãn đã quan sát đủ tại mốc đánh giá tương ứng.
- Học viên xây Logistic Regression bằng Python. Giảng viên minh họa LightGBM, PD/LGD/EAD và AI Agent bằng ví dụ phù hợp với người mới. Dashboard hiển thị riêng điểm churn và cờ tín dụng.
- Báo cáo UC13 và notebook huấn luyện là nguồn tham chiếu cho định nghĩa nhãn, nhóm biến và cách đánh giá. Đề cương và các đặc tả Task ghi lại các quy tắc cần để xây học liệu bằng dữ liệu giả lập.

Nội dung sẵn sàng để triển khai là đề cương, đặc tả Task và quy ước bàn giao. Tình trạng sản phẩm học liệu của từng Task được theo dõi trong [checklist](check_list.md).
