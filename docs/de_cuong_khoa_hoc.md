# Phân tích dữ liệu ngân hàng qua bài toán rủi ro tín dụng

> Loại tài liệu **Đề cương** · [Quyết định](quyet_dinh.md) · [Kiến trúc tham chiếu](kientruc_hethong.md) · [Tiến độ xây dựng](check_list.md)

## Đối tượng và bối cảnh

Khóa học trực tiếp bằng tiếng Việt, **8–10 buổi, 120 phút mỗi buổi**. Phương án chuẩn gồm 9 buổi. Khóa học dành cho người ngoài ngành ngân hàng và người mới tìm hiểu phân tích dữ liệu ngân hàng. Bài tập đi từ thao tác có hướng dẫn đến tự kiểm tra kết quả trên cùng một bộ dữ liệu.

Ca thực hành mô phỏng công việc của một chuyên viên phân tích được giao theo dõi danh mục vay tiêu dùng cá nhân. Học viên lần theo vòng đời khoản vay từ hồ sơ, phê duyệt và giải ngân tới kỳ trả nợ, thu nợ, quá hạn và rà soát. Dữ liệu giả lập phản ánh các tình huống nghiệp vụ như trả đúng hạn, trả một phần, trả chậm và một số lỗi trích xuất cần đối soát.

## Đầu ra khóa học

1. Giải thích ngân hàng thương mại làm gì, vai trò của Core Banking và cách phân biệt hệ thống tiếp nhận hồ sơ vay, quản lý khoản vay, dữ liệu giao dịch và nền tảng báo cáo. Nhận biết các nhóm bài toán phân tích phổ biến như tăng trưởng tín dụng, thu nợ, chất lượng danh mục, hành vi giao dịch và vận hành.
2. Dùng Excel để kiểm tra dữ liệu và tạo bảng tổng hợp. Dùng SQL để ghép, lọc và tổng hợp. Dùng Python để chuẩn hóa dữ liệu, kiểm tra chất lượng và tạo bảng cấp nguồn báo cáo.
3. Dùng Power BI để theo dõi dư nợ, quá hạn, nhóm ngày quá hạn và các khoản cần rà soát. Giải thích biến động bằng số liệu có thể đối soát và nêu một đề xuất xử lý.
4. Mô tả mục đích của PD, LGD, EAD, NPL, ECL, Stress Testing và vai trò của AI Agent qua phần minh họa.

## Lịch chuẩn 9 buổi

| Buổi | Trọng tâm | Việc làm trong lớp và kết quả |
|---|---|---|
| 1 | Ngân hàng hoạt động thế nào và Core Banking nằm ở đâu | Vẽ luồng hồ sơ, giải ngân, trả nợ và báo cáo. Gắn hệ thống và loại dữ liệu vào từng bước. |
| 2 | Vòng đời vay tiêu dùng và câu hỏi nghiệp vụ | Đọc hợp đồng, lịch đến hạn, lần thu nợ và dư nợ giả lập. Giải thích quá hạn, ngày quá hạn và ngày chốt. |
| 3 | Excel và kiểm tra dữ liệu | Xử lý kiểu dữ liệu, kiểm tra mã trùng hoặc thiếu, đối chiếu số dư và lập PivotTable kiểm chuẩn. |
| 4 | SQL và phân tích danh mục | Ghép bảng, tổng hợp theo kỳ và phân khúc, kiểm tra trùng do phép nối và tạo bảng danh mục theo ngày chốt. |
| 5 | Python và chuẩn hóa dữ liệu | Chạy notebook có hướng dẫn, kiểm tra khóa và kiểu dữ liệu, tạo nhóm ngày quá hạn và xuất bảng sạch dùng lại. |
| 6 | Power BI và dashboard danh mục | Nhập bảng sạch, thiết lập quan hệ và tạo chỉ số cùng bộ lọc theo kỳ, sản phẩm hoặc chi nhánh. |
| 7 | Giải thích biến động và cảnh báo sớm | Khoanh nhóm rủi ro, truy từ chỉ số về khoản vay và tạo danh sách rà soát theo quy tắc. Giải thích sự khác nhau giữa quan sát và kết luận. |
| 8 | Minh họa mô hình rủi ro và AI Agent | Giảng viên minh họa PD, LGD, EAD, NPL, ECL và Stress Testing. Agent tóm tắt một hồ sơ giả lập, đưa căn cứ và để người phụ trách kiểm tra. |
| 9 | Dự án tổng hợp | Học viên đối soát số liệu, trình bày dashboard, giải thích một biến động, chỉ ra một khoản cần rà soát và nêu bước xử lý. |

Khung 120 phút tham chiếu cho buổi thực hành gồm 15 phút ôn và nêu bài toán, 25 phút nghiệp vụ, 20 phút làm mẫu, 10 phút nghỉ, 40 phút thực hành, 10 phút đối soát và phản hồi. Buổi dự án có thể phân bổ lại thời gian để trình bày và nhận phản hồi.

- **Phương án 8 buổi** gộp phần hệ thống ngân hàng và vòng đời khoản vay của buổi 1–2 thành một buổi có chuẩn bị sơ đồ và từ vựng trước giờ học.
- **Phương án 10 buổi** thêm một buổi thực hành có hướng dẫn trước dự án cuối khóa, dành cho lỗi ghép bảng, đọc chỉ số và tự kiểm tra dashboard.

## Dự án cuối khóa

Hồ sơ nộp gồm tệp Excel đối soát, truy vấn SQL, notebook Python, dashboard Power BI và một bản tóm tắt nghiệp vụ ngắn. Bài làm phải chỉ rõ ngày chốt và công thức, đối soát ít nhất hai chỉ số qua bảng kiểm chuẩn, truy về hồ sơ vay có liên quan và nêu bước rà soát có căn cứ.

Rubric dự kiến gồm **40% số liệu và đối soát, 25% quy trình xử lý có thể chạy lại, 20% dashboard, 15% diễn giải nghiệp vụ**. Task 8 hoàn thiện rubric và đáp án, Task 9 kiểm tra qua buổi dạy thử.
