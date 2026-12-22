# Phân tích dữ liệu ngân hàng qua bài toán dự báo ngừng chi tiêu thẻ tín dụng

> Loại tài liệu **Đề cương hiện hành** · [Bàn giao](ban_giao.md) · [Quyết định](quyet_dinh.md) · [Kiến trúc tham chiếu](kientruc_hethong.md) · [Tiến độ](check_list.md)

## Đối tượng và đầu ra

Khóa học bằng tiếng Việt, **8 buổi trực tiếp × 120 phút**, dành cho người ngoài ngành ngân hàng hoặc mới học phân tích dữ liệu ngân hàng. Một ca thẻ tín dụng giả lập được dùng xuyên suốt với Excel, SQL, Python và Power BI. Học viên hoàn thành khóa học khi có thể:

1. Giải thích vai trò của ngân hàng thương mại, Core Banking, hệ thống quản lý thẻ, sao kê và dữ liệu giao dịch qua vòng đời một thẻ.
2. Chuyển nhu cầu phát hiện sớm thẻ có thể ngừng chi tiêu thành tập thẻ đủ điều kiện, nhãn, biến đầu vào và bảng phân tích có thể đối soát.
3. Tự huấn luyện và đánh giá Logistic Regression trên dữ liệu giả lập, chọn ngưỡng cảnh báo có tính đến năng lực rà soát.
4. Dựng dashboard Power BI, truy lại nguồn của một chỉ số và giải thích hướng rà soát dựa trên điểm churn và tín hiệu tín dụng.
5. Nhận biết vai trò của LightGBM, các mô hình rủi ro trong kiến trúc tham chiếu và AI Agent qua phần minh họa của giảng viên.

## Ca thực hành xuyên suốt

Ngày quan sát **T** là mốc chấm điểm. Tập đủ điều kiện gồm thẻ có ít nhất một giao dịch **chi tiêu** trong 28 ngày trước T. Tính số lần và tổng chi tiêu theo cửa sổ 14/28 ngày trước T, số ngày kể từ lần chi tiêu gần nhất và các thông tin hồ sơ có sẵn tại ngày chốt. Gán churn = 1 nếu có 0 giao dịch chi tiêu trong 84 ngày sau mốc T, và churn = 0 nếu có ít nhất một giao dịch trong kỳ theo dõi đủ dữ liệu. Bản ghi chưa đủ 84 ngày theo dõi được giữ ở trạng thái chờ nhãn. Thẻ đã ngừng chi tiêu, chưa từng chi tiêu và đã đóng trước ngày chốt được phân tích riêng khi mô tả danh mục.

Bảng phân tích có **một dòng cho mỗi thẻ tại mỗi ngày quan sát**. Lớp mô hình phát sinh điểm churn. Dashboard đặt điểm này cạnh số ngày quá hạn (DPD), dư nợ và tỷ lệ sử dụng hạn mức, với cờ tín dụng được giải thích riêng. Một hồ sơ có điểm churn cao và cờ quá hạn được đưa vào luồng rà soát tín dụng trước khi cân nhắc biện pháp giữ chân. Chuyên viên kiểm tra hồ sơ và quyết định hướng xử lý.

## Lộ trình Theory và Lab

| Buổi | Theory | Lab và sản phẩm bàn giao |
|---|---|---|
| **1. Ngân hàng, Core Banking và vòng đời thẻ** | Sản phẩm và danh mục ngân hàng. Phân vai Core Banking, hệ thống quản lý thẻ, giao dịch, sao kê và hồ sơ khách hàng. Dòng nghiệp vụ từ mở thẻ đến trả nợ. | **Excel.** Lần theo hồ sơ giả lập. Vẽ dòng thời gian từ ngày giao dịch đến ngày sao kê và hạn thanh toán, gắn hệ thống và dữ liệu với từng bước. |
| **2. Xác định bài toán churn và gán nhãn** | Tập thẻ đủ điều kiện, ngày T, cửa sổ 28/84 ngày và các nhóm thẻ cần phân tích mô tả. | **Excel.** Gán nhãn trên lịch giao dịch. Kiểm tra biên thời gian, khách hàng nhiều thẻ và kỳ chưa quan sát đủ. Bàn giao bảng nhãn kiểm chuẩn. |
| **3. Tích hợp và tổ chức dữ liệu** | Bảng giao dịch, sao kê, tiểu sử thẻ và khách hàng. Chất lượng dữ liệu, khóa ghép và nguồn gốc chỉ số. | **SQL.** Nạp dữ liệu, kiểm tra trùng hoặc thiếu, đối chiếu tổng số và tổng tiền giao dịch với Excel. Dựng bảng một dòng mỗi thẻ mỗi ngày T. |
| **4. Tạo biến hành vi và phân tích danh mục** | Biến 14/28 ngày, số ngày từ lần chi tiêu gần nhất, dư nợ, hạn mức và quá hạn tại ngày chốt. | **SQL + Excel.** Tính biến hành vi, kiểm tra thủ công một hồ sơ và so sánh các nhóm thẻ. Xuất bảng biến đầu vào cho notebook. |
| **5. Huấn luyện mô hình churn** | Biến đầu vào và nhãn. Chia các kỳ train, validation, test theo thời gian, kiểm tra dữ liệu thiếu và rò rỉ dữ liệu tương lai. | **Python.** Huấn luyện Logistic Regression theo notebook có hướng dẫn, chấm điểm kỳ muộn hơn. Giảng viên minh họa cách tiếp cận LightGBM. |
| **6. Đánh giá và chọn ngưỡng cảnh báo** | Ma trận nhầm lẫn, precision, recall và AUROC. Đánh đổi giữa phát hiện churn và số hồ sơ cần rà soát. | **Python + Excel.** So sánh ba ngưỡng trên validation, chọn theo năng lực rà soát giả định, kiểm tra trên test và xuất danh sách cảnh báo. |
| **7. Dashboard Power BI và tín hiệu tín dụng** | Đọc điểm churn, DPD và mức sử dụng hạn mức trên cùng hồ sơ. Định vị PD, LGD, EAD và ECL trong kiến trúc rủi ro tín dụng. | **Power BI.** Dựng trang tổng quan và danh sách rà soát. Tách churn thực tế của kỳ đã đủ theo dõi khỏi tỷ lệ cảnh báo kỳ hiện tại. Phân luồng hồ sơ bằng điểm churn và cờ tín dụng. |
| **8. Capstone và AI Agent** | Agent tóm tắt căn cứ từ hồ sơ giả, đề xuất bước xác minh và để chuyên viên quyết định. Minh họa vai trò của nhóm đối chứng khi đo hiệu quả giữ chân. | **Dự án.** Trình bày dashboard, giải thích ngưỡng và truy từ báo cáo về dữ liệu nguồn. So sánh cách xử lý hai hồ sơ churn cao với tình trạng tín dụng khác nhau. |

Khung tham chiếu cho buổi thực hành gồm 25 phút lý thuyết, 20 phút làm mẫu, 10 phút nghỉ, 50 phút thực hành và 15 phút đối soát. Buổi cuối có thể phân bổ lại 120 phút để trình bày, hỏi đáp và nhận phản hồi.

## Dự án cuối khóa

Hồ sơ nộp gồm Excel đối soát, truy vấn SQL, notebook Python, dashboard Power BI và bản giải thích nghiệp vụ. Học viên nêu tập thẻ đủ điều kiện, giải thích cách gán nhãn 84 ngày, đối soát ít nhất hai chỉ số, bảo vệ ngưỡng đã chọn và truy được về hồ sơ mẫu ở cả hai luồng xử lý. [Task 8](task_8/Task_8.md) hoàn thiện đề bài, đáp án và tiêu chí chấm.
