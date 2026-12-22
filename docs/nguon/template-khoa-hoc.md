# Template khóa học — Bootcamp Recommendation System

> Tài liệu tham chiếu do chủ dự án cung cấp ngày 21/12/2026. Nội dung mô tả theo sheet **Recommendation System**. [Nội dung trích xuất](template-khoa-hoc-noi-dung.txt) · [Danh mục tài liệu](../README.md) · [Đề cương khóa học ngân hàng](../de_cuong_khoa_hoc.md)

## Bố cục workbook

Một sheet tổ chức nội dung từ trên xuống. Khối đầu gồm tên khóa học, mục tiêu, yêu cầu đầu vào và hồ sơ giảng viên. Phần chính có tám buổi, mỗi buổi ghi ngày và chủ đề, rồi chia cột **Theory** và **Lab**. Buổi 8 có cột **Theory** và theo sau là khối **Capstone Project** riêng. Workbook ghi thứ và ngày/tháng cho từng buổi. Thời lượng mỗi buổi và năm tổ chức không được ghi trong phần lịch.

## Mục tiêu đào tạo

1. Hiểu khái niệm cốt lõi của Recommendation System (RecSys), các tình huống ứng dụng và cách hình thành bài toán gợi ý.
2. Xây dựng pipeline dữ liệu, feature tables và chuẩn bị dữ liệu cho mô hình.
3. Thực hành vòng đời train/validation/test và dùng các chỉ số đánh giá đặc thù của RecSys.
4. Xây dựng các hướng gợi ý từ Collaborative Filtering (CF), Content-based, Matrix Factorization, Two-Tower, mô hình tuần tự đến Item2Vec.
5. Huấn luyện embedding và mô hình ở quy mô lớn với GPU, PyTorch Lightning và Distributed Data Parallel (DDP).
6. Triển khai batch serving bằng Redis và online serving qua API, có endpoint trả gợi ý.
7. Phân tích lỗi, tối ưu và dùng A/B testing hoặc bandit để cải thiện kết quả.
8. Hoàn thiện đồ án end-to-end và trình diễn theo thời gian thực bằng Gradio UI.

## Yêu cầu đầu vào

| Nhóm | Nội dung trong template |
|---|---|
| Kỹ thuật nền tảng | Python cơ bản, kiến thức ML về train/test, loss function, vector và embedding, sử dụng được NumPy và pandas. |
| Kinh nghiệm dữ liệu | Biết SQL ở mức JOIN, GROUP BY và WINDOW. Từng dùng data warehouse hoặc data lake là lợi thế. |
| ML phục vụ RecSys | Đã làm với logistic regression hoặc tree model là lợi thế. Kiến thức biểu diễn vector là điểm cộng. |
| Công cụ | Laptop có GPU hoặc truy cập Colab Pro, Kaggle hoặc môi trường compute có GPU. Biết sử dụng môi trường Python qua conda và pip. |
| Cách học | Sẵn sàng viết nhiều mã, chủ động thử nghiệm và tối ưu, quan tâm đến gợi ý, cá nhân hóa sản phẩm, growth và marketing AI. |

## Hồ sơ giảng viên

Template giới thiệu **TS. Lê Thiện Hòa (Data Expert)**, Tiến sĩ Khoa học Máy tính tại Đại học Lorraine (Pháp), cựu nghiên cứu sinh tại Google Research Zurich, giảng viên cao học Erasmus Mundus (EU) và giảng viên AI Engineer tại Cole.vn.

Workbook liệt kê kinh nghiệm Senior Expert tại Techcombank, Lead Data Scientist tại Zalo, Senior Data Scientist tại MoMo và Geniebook (Singapore), Applied Scientist tại Myli.io (Pháp). Thành tích được nêu gồm công bố tại AAAI, COLING và ICANN, tham gia hội thảo AI quốc tế với vai trò reviewer và mentor, tham dự Google NLP Summit, Vector Institute Summer School và FADEx France–US. Mục LinkedIn ghi **Hòa Lê**. Đây là thông tin giới thiệu trong workbook.

## Lịch tám buổi

| Buổi | Lịch trong template | Chủ đề |
|---|---|---|
| 1 | Thứ Sáu, 26/12 | Implicit Feedback, Data Sparsity & Evaluation |
| 2 | Thứ Sáu, 02/01 | ALS + BPR |
| 3 | Thứ Sáu, 16/01 | Word2Vec / Item2Vec + NeuMF |
| 4 | Thứ Sáu, 23/01 | Two-Tower + Deep FM Family |
| 5 | Thứ Sáu, 30/01 | Graph-based RecSys với metapath2vec và GraphSAGE |
| 6 | Thứ Sáu, 06/02 | Sequential Models với BERT4Rec |
| 7 | Thứ Sáu, 13/02 | Multi-Armed Bandit, Contextual Bandit và Clustered Bandit |
| 8 | Thứ Sáu, 27/02 | LLM for RecSys, sau đó là đặc tả Capstone |

### Buổi 1 — Implicit Feedback, Data Sparsity & Evaluation

**Theory.** Pipeline Retrieval → Ranking → Reranking → Feedback Loop. Phân biệt explicit và implicit feedback, tín hiệu chỉ dương, biểu diễn nhị phân hoặc có trọng số từ click/view/cart/purchase và trọng số giảm theo thời gian. Phân tích thưa dữ liệu theo user/item, long tail và popularity bias, với hướng xử lý smoothing, Item2Vec và tín hiệu session. So sánh random, popularity-weighted, in-batch và hard negative sampling. Đánh giá offline và online qua Precision@K, Recall@K, NDCG, Coverage, Novelty, Diversity, cách chia temporal và leave-one-out, nhập môn A/B testing và logging bias.

**Lab.** Nạp dữ liệu implicit, tạo ma trận CSR, chia session và tính time-decay score. Lấy mẫu âm ngẫu nhiên và theo độ phổ biến, chia tập theo leave-one-out và thời gian, tính Recall@K và NDCG@K. So sánh ba baseline Random, Popularity và Item-based kNN.

### Buổi 2 — ALS + BPR

**Theory.** Implicit ALS với confidence matrix và mục tiêu matrix factorization, thảo luận khi ALS phù hợp hơn mô hình sâu. BPR (Bayesian Personalized Ranking) với pairwise loss, chiến lược lấy mẫu âm và khác biệt giữa ranking objective và pointwise. So sánh ALS với BPR trên dữ liệu thưa, cold start và khả năng mở rộng.

**Lab.** Huấn luyện ALS bằng thư viện implicit hoặc PySpark, triển khai BPR-MF bằng PyTorch, xây pipeline lấy mẫu âm và đánh giá hai mô hình. Trực quan hóa embedding bằng PCA và thử ảnh hưởng của số nhân tố `num_factors` lên Recall@K.

### Buổi 3 — Word2Vec / Item2Vec + NeuMF

**Theory.** Xem chuỗi tương tác người dùng như câu và item như từ, áp dụng skip-gram với negative sampling. Thảo luận Item2Vec trong cold start và pipeline ở bán lẻ, fintech. Giới thiệu NeuMF gồm GMF và MLP để mô hình hóa tương tác. So sánh Matrix Factorization, Item2Vec và NeuMF.

**Lab.** Tạo chuỗi item theo session, huấn luyện Item2Vec bằng gensim hoặc PyTorch và thử tìm item tương tự. Huấn luyện NeuMF trên implicit dataset rồi so sánh BPR-MF, Item2Vec + MLP và NeuMF.

### Buổi 4 — Two-Tower + Deep FM Family

**Theory.** User tower và item tower, in-batch negatives, hard negative mining và chia sẻ embedding. Wide & Deep với feature cross. DeepFM, xDeepFM và DCN với các cách mô hình hóa tương tác đặc trưng.

**Lab.** Viết Two-Tower bằng PyTorch, lấy mẫu âm trong batch, xuất embedding và chạy ANN retrieval với FAISS. Huấn luyện DeepFM và so sánh AUC, Recall@K.

### Buổi 5 — Graph-based RecSys

**Theory.** Biểu diễn hệ gợi ý dưới dạng đồ thị bipartite hoặc heterogeneous. Metapath2vec dùng bước đi theo meta-path và skip-gram. GraphSAGE dùng lấy mẫu nút lân cận và tổng hợp thông tin. Giới thiệu LightGCN và PinSage.

**Lab.** Tạo bipartite graph bằng NetworkX hoặc DGL, sinh meta-path walks, huấn luyện embedding metapath2vec và GraphSAGE. Đánh giá retrieval với embedding từ mô hình đồ thị.

### Buổi 6 — Sequential Models với BERT4Rec

**Theory.** Phân biệt hành vi trong session và hành vi dài hạn. BERT4Rec dùng cloze objective, bidirectional attention và có phần thảo luận về quá trình huấn luyện. So sánh SASRec, GRU4Rec và BERT4Rec, kèm xử lý chuỗi dài.

**Lab.** Tiền xử lý session, triển khai masking, huấn luyện BERT4Rec, so với SASRec bằng Recall@K. Trực quan hóa attention weights là nội dung tùy chọn.

### Buổi 7 — Multi-Armed, Contextual và Clustered Bandit

**Theory.** Cân bằng khám phá và khai thác. Multi-Armed Bandit gồm ε-greedy, UCB1 và Thompson Sampling. Contextual Bandit gồm Linear UCB và LinTS. Clustered Bandit dùng phân nhóm người dùng và chia sẻ thông tin khám phá. Tình huống ứng dụng gồm thử item mới, tối ưu vị trí trang chủ và phục vụ người dùng cold start.

**Lab.** Mô phỏng môi trường click, triển khai ε-greedy, UCB1 và Thompson Sampling, vẽ đường phần thưởng tích lũy. Triển khai Linear UCB trên đặc trưng người dùng và mô phỏng clustered bandit bằng k-means kết hợp UCB.

### Buổi 8 — LLM for RecSys

**Theory.** Dùng LLM viết lại truy vấn để suy ra ý định, xếp hạng lại kết quả hoặc tạo embedding cho retrieval. Xem xét độ trễ, chi phí và hallucination. Thiết kế pipeline RecSys có LLM hỗ trợ.

Phần kế tiếp trong workbook là đề bài capstone riêng.

## Capstone Project — End-to-End Mini Recommender System

Mục tiêu là xây dựng một hệ gợi ý thu nhỏ hoàn chỉnh, nối khâu chuẩn bị dữ liệu, truy hồi, xếp hạng, phục vụ qua API và đánh giá.

| Bước | Yêu cầu |
|---|---|
| 1. Data Pipeline | Tiền xử lý implicit dataset và chia train/test. |
| 2. Retrieval Model | Huấn luyện Two-Tower hoặc Item2Vec và xuất embedding. |
| 3. ANN Search | Dựng chỉ mục FAISS và truy hồi Top-N ứng viên. |
| 4. Ranking Model | Dùng MLP hoặc NeuMF để sắp xếp lại tập ứng viên. |
| 5. LLM Reranker | Bước tùy chọn. Dùng prompt để LLM chấm điểm item. |
| 6. API Serving | Xây REST API theo luồng nhận user → retrieval → rerank → trả Top-K. Docker và FastAPI được ghi là tùy chọn. |
| 7. Evaluation Report | Báo cáo Recall@K, NDCG@K và kết quả ablation giữa retrieval, ranking và LLM. |

Mục tiêu đầu khóa có nhắc GPU, PyTorch Lightning, DDP, Redis và Gradio. Workbook nêu các nội dung này trong mục tiêu tổng quát. Lịch chi tiết và capstone giúp xác định hoạt động cụ thể và các lựa chọn bắt buộc hoặc tùy chọn, chẳng hạn LLM reranker được ghi rõ là tùy chọn.

## Áp dụng cấu trúc cho khóa phân tích dữ liệu ngân hàng

Khi làm [Task 1](../task_1/Task_1.md), dùng trình tự của template để viết giáo án **mục tiêu đầu ra → yêu cầu đầu vào → giới thiệu giảng viên → lịch buổi học → Theory và Lab → Capstone**. Mỗi lab tạo ra một sản phẩm hoặc kết quả dùng để kiểm tra, và các sản phẩm nối với nhau trong bài cuối khóa. Với khóa ngân hàng, ca dự báo ngừng chi tiêu thẻ tín dụng kết nối bốn công cụ Excel, SQL, Python và Power BI trong cùng quy trình. Dùng [đề cương đã chốt](../de_cuong_khoa_hoc.md) để xác định độ sâu phù hợp với người mới, phạm vi demo và thời lượng 120 phút.
