# Phân công Task và bàn giao

> Loại tài liệu **Quy trình** · [Checklist](check_list.md) · [Danh mục tài liệu](README.md)

1. Tra checklist để xác định Task đầu tiên sẵn sàng và kiểm tra đầu ra của Task phụ thuộc.
2. Mỗi Task có một nhánh làm việc `task<N>/<chu-de>` và một PR vào `main` để dễ rà soát độc lập. Master của Task ghi mục tiêu, phạm vi, tệp dự kiến, đầu ra và tiêu chí nghiệm thu.
3. Mở các nguồn được dẫn trong master. Dùng mã Task khi ghi bằng chứng và dẫn đúng phiên bản dữ liệu dùng trong kiểm tra.
4. Bàn giao bằng cách ghi tệp đã tạo, công cụ dùng, số liệu đối soát, kết quả kiểm tra và giới hạn còn lại vào đầu nhật ký. Cập nhật dòng của Task trong checklist. Một Task hoàn tất khi tiêu chí nghiệm thu đạt và sản phẩm đã có trong repo.

Khi chuyển Task, Agent đọc theo tuyến **[AGENTS.md](../AGENTS.md) → checklist → master → tiến độ**, sau đó tìm đúng tệp đầu vào từ Task trước.
