# Credit Risk Data & AI Architecture

> Loại tài liệu **Tham chiếu** · [Ảnh nguồn](nguon/README.md) · [Đề cương khóa học](de_cuong_khoa_hoc.md)

Ba ảnh là ba đoạn liên tiếp của cùng một sơ đồ. Thứ tự đọc theo số đính kèm là **2 → 3 → 1**. Văn bản dưới đây giúp tra cứu nội dung sơ đồ mà không cần đọc chữ trong ảnh.

## 1. Nguồn dữ liệu ngân hàng

| Nguồn trong ảnh | Dữ liệu hoặc vai trò minh họa |
|---|---|
| Core Banking | Hệ thống xử lý và ghi nhận các nghiệp vụ lõi, chẳng hạn tài khoản, giao dịch và số dư. Trong ca học, dùng bản trích xuất giả lập của khoản vay, giải ngân và dư nợ. |
| Loan Management | Dữ liệu quản lý khoản vay, lịch trả nợ, trạng thái và quá trình phục vụ khoản vay, tùy kiến trúc ngân hàng. |
| Customer & KYC | Hồ sơ khách hàng và dữ liệu nhận biết, xác minh khách hàng. Ca học dùng mã khách hàng giả. |
| Collateral Management | Hồ sơ và định giá tài sản bảo đảm. Minh họa trong bức tranh hệ thống. |
| Credit Bureau | Thông tin tín dụng từ tổ chức thông tin tín dụng. Minh họa trong bức tranh hệ thống. |
| Transaction Data | Dữ liệu giao dịch, ví dụ các lần thu nợ và điều chỉnh phục vụ đối soát. |

## 2. Tích hợp và quản trị dữ liệu

Lớp **Data Integration & Governance** trong ảnh gồm ETL, Data Quality, Master Data và Data Lineage. Lớp này thu thập, chuẩn hóa và kiểm tra dữ liệu, quản lý các mã dùng chung và ghi lại đường đi từ bản ghi nguồn đến bảng phân tích. Bài học thực hành dùng mã khách hàng, mã khoản vay và ngày chốt để ghép dữ liệu, phát hiện sai lệch và truy lại nguồn của một chỉ số.

## 3. Nền tảng dữ liệu rủi ro tín dụng

| Bảng nghiệp vụ trong ảnh | Nội dung |
|---|---|
| Fact Loan Balance | Số dư khoản vay tại thời điểm chốt |
| Fact Repayment | Các lần thanh toán nợ |
| Fact Default Event | Sự kiện vỡ nợ theo định nghĩa áp dụng |
| Fact Collateral Valuation | Lịch sử định giá tài sản bảo đảm |
| Fact Credit Exposure | Giá trị phơi nhiễm tín dụng |
| Fact Provision | Dữ liệu dự phòng |

Các chiều phân tích trong ảnh gồm khách hàng, thời gian, sản phẩm, ngành, chi nhánh, địa bàn và hạng rủi ro. Trong ca học, ưu tiên các bảng cần để nối khách hàng, khoản vay, lịch đến hạn, lần thu nợ và dư nợ theo kỳ. Tài liệu dữ liệu sẽ xác định rõ một dòng đại diện cho gì ở từng bảng.

## 4. Mô hình và cảnh báo

| Thành phần | Câu hỏi trả lời |
|---|---|
| PD — Probability of Default | Xác suất vỡ nợ trong kỳ đánh giá là bao nhiêu? |
| LGD — Loss Given Default | Nếu vỡ nợ, tỷ lệ tổn thất ước tính là bao nhiêu sau khi tính phần có thể thu hồi? |
| EAD — Exposure at Default | Giá trị phơi nhiễm tín dụng ước tính tại thời điểm vỡ nợ là bao nhiêu? |
| Early Warning | Khoản vay hoặc nhóm khách hàng nào có dấu hiệu cần rà soát sớm? |

Trong lớp, Early Warning có bài thực hành dựa trên quy tắc và dữ liệu giả lập. PD, LGD và EAD được giảng viên minh họa ở mức đọc hiểu đầu vào và kết quả.

## 5. Dashboard quản trị danh mục

Ảnh nêu bốn nhóm nội dung của **Credit Risk Management Dashboard** gồm NPL (nợ xấu), ECL (tổn thất tín dụng kỳ vọng), Concentration Risk (rủi ro tập trung) và Stress Testing (kiểm tra sức chịu đựng). Dashboard thực hành tập trung vào dư nợ, quá hạn, nhóm ngày quá hạn, xu hướng, tập trung dư nợ và danh sách cần rà soát. Giảng viên minh họa NPL, ECL và Stress Testing để học viên hiểu chúng nằm ở đâu trong bức tranh tổng thể. Định nghĩa và ngưỡng của ca học được ghi kèm báo cáo.

## 6. AI Agent và chuyên gia tín dụng

Ảnh mô tả **Credit Risk AI Agent** thực hiện phân tích hồ sơ, phát hiện bất thường, cảnh báo và đề xuất xử lý. Chuyên gia tín dụng kiểm tra và phê duyệt. Kịch bản demo dùng hồ sơ giả lập, đưa dữ liệu làm căn cứ và đề xuất nội dung cần xác minh. Giảng viên thể hiện rõ bước người phụ trách xem lại kết quả trước khi quyết định.

Ví dụ xuyên suốt là một khoản vay tiêu dùng thanh toán chậm nhiều kỳ. Học viên truy lại dữ liệu gốc, đối chiếu lịch đến hạn với lần thu nợ, giải thích cảnh báo trên dashboard và nêu bước rà soát phù hợp.
