# Credit Risk Data & AI Architecture

> Loại tài liệu **Tham chiếu** · [Ảnh nguồn](nguon/README.md) · [Đề cương khóa học](de_cuong_khoa_hoc.md)

Ba ảnh là ba đoạn liên tiếp của cùng một sơ đồ. Thứ tự đọc theo số đính kèm là **2 → 3 → 1**. Văn bản dưới đây giúp tra cứu nội dung sơ đồ mà không cần đọc chữ trong ảnh.

## 1. Nguồn dữ liệu ngân hàng

| Nguồn trong ảnh | Dữ liệu hoặc vai trò minh họa |
|---|---|
| Core Banking | Hệ thống xử lý và ghi nhận các nghiệp vụ lõi, chẳng hạn tài khoản, giao dịch và số dư. |
| Loan Management | Dữ liệu quản lý khoản vay, lịch trả nợ, trạng thái và quá trình phục vụ khoản vay, tùy kiến trúc ngân hàng. |
| Customer & KYC | Hồ sơ khách hàng và dữ liệu nhận biết, xác minh khách hàng. Ca học dùng mã khách hàng giả. |
| Collateral Management | Hồ sơ và định giá tài sản bảo đảm. Minh họa trong bức tranh hệ thống. |
| Credit Bureau | Thông tin tín dụng từ tổ chức thông tin tín dụng. Minh họa trong bức tranh hệ thống. |
| Transaction Data | Dữ liệu giao dịch, ví dụ các lần thu nợ và điều chỉnh phục vụ đối soát. |

## 2. Tích hợp và quản trị dữ liệu

Lớp **Data Integration & Governance** trong ảnh gồm ETL, Data Quality, Master Data và Data Lineage. Lớp này thu thập, chuẩn hóa và kiểm tra dữ liệu, quản lý các mã dùng chung và ghi lại đường đi từ bản ghi nguồn đến bảng phân tích.

## 3. Nền tảng dữ liệu rủi ro tín dụng

| Bảng nghiệp vụ trong ảnh | Nội dung |
|---|---|
| Fact Loan Balance | Số dư khoản vay tại thời điểm chốt |
| Fact Repayment | Các lần thanh toán nợ |
| Fact Default Event | Sự kiện vỡ nợ theo định nghĩa áp dụng |
| Fact Collateral Valuation | Lịch sử định giá tài sản bảo đảm |
| Fact Credit Exposure | Giá trị phơi nhiễm tín dụng |
| Fact Provision | Dữ liệu dự phòng |

Các chiều phân tích trong ảnh gồm khách hàng, thời gian, sản phẩm, ngành, chi nhánh, địa bàn và hạng rủi ro.

## 4. Mô hình và cảnh báo

| Thành phần | Câu hỏi trả lời |
|---|---|
| PD — Probability of Default | Xác suất vỡ nợ trong kỳ đánh giá là bao nhiêu? |
| LGD — Loss Given Default | Nếu vỡ nợ, tỷ lệ tổn thất ước tính là bao nhiêu sau khi tính phần có thể thu hồi? |
| EAD — Exposure at Default | Giá trị phơi nhiễm tín dụng ước tính tại thời điểm vỡ nợ là bao nhiêu? |
| Early Warning | Khoản vay hoặc nhóm khách hàng nào có dấu hiệu cần rà soát sớm? |

Trong lớp, Early Warning có bài thực hành dựa trên quy tắc và dữ liệu giả lập. PD, LGD và EAD được giảng viên minh họa ở mức đọc hiểu đầu vào và kết quả.

## 5. Dashboard quản trị danh mục

Ảnh nêu bốn nhóm nội dung của **Credit Risk Management Dashboard** gồm NPL (nợ xấu), ECL (tổn thất tín dụng kỳ vọng), Concentration Risk (rủi ro tập trung) và Stress Testing (kiểm tra sức chịu đựng). Phần thực hành áp dụng các nguyên tắc giám sát danh mục vào dữ liệu thẻ theo bảng ánh xạ ở cuối tài liệu. Giảng viên minh họa NPL, ECL và Stress Testing để học viên hiểu chúng nằm ở đâu trong bức tranh tổng thể. Định nghĩa và ngưỡng của ca học được ghi kèm báo cáo.

## 6. AI Agent và chuyên gia tín dụng

Ảnh mô tả **Credit Risk AI Agent** thực hiện phân tích hồ sơ, phát hiện bất thường, cảnh báo và đề xuất xử lý. Chuyên gia tín dụng kiểm tra và phê duyệt. Kịch bản demo dùng hồ sơ giả lập, đưa dữ liệu làm căn cứ và đề xuất nội dung cần xác minh. Giảng viên thể hiện rõ bước người phụ trách xem lại kết quả trước khi quyết định.

## Áp dụng vào ca churn thẻ tín dụng

[Đề cương 8 buổi](de_cuong_khoa_hoc.md) dùng kiến trúc này để thiết kế luồng dữ liệu, dự báo hành vi, cảnh báo tín dụng và rà soát hồ sơ thẻ.

| Lớp kiến trúc | Áp dụng trong khóa học |
|---|---|
| Nguồn dữ liệu | Core Banking, hệ thống quản lý thẻ, hồ sơ khách hàng, giao dịch chi tiêu và sao kê giả lập. |
| Tích hợp và quản trị | Kiểm tra bản ghi trùng, khóa thiếu và đối soát số giao dịch. Ghi nguồn, ngày hiệu lực và quy tắc ghép. |
| Nền tảng dữ liệu | Bảng giao dịch, sao kê và hồ sơ. Bảng phân tích một dòng mỗi thẻ mỗi ngày T, với biến hành vi và thông tin tín dụng tại ngày chốt. |
| Mô hình và cảnh báo | Logistic Regression dự báo ngừng chi tiêu. Cờ quá hạn và sử dụng hạn mức phục vụ rà soát tín dụng. Giảng viên minh họa PD, LGD và EAD trong kiến trúc tổng thể. |
| Dashboard | Theo dõi churn thực tế, tỷ lệ cảnh báo, dư nợ, DPD và danh sách thẻ cần rà soát. Các chỉ số dùng ngày chốt và mẫu số riêng theo định nghĩa. |
| AI Agent và chuyên viên | Agent tóm tắt hồ sơ giả lập, nêu căn cứ và đề xuất xác minh. Chuyên viên kiểm tra thông tin và quyết định phân luồng. |

Ví dụ xuyên suốt là hai thẻ có điểm churn cao tương tự nhưng có tình trạng quá hạn khác nhau. Học viên truy từ dashboard về dữ liệu gốc và giải thích hướng rà soát cho từng hồ sơ.
