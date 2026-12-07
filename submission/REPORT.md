# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Mai Xuân Khang · MSSV 2A202603722 · `hv2a202603722`

**Máy đo.** Windows 11 Home (build 26300), Ryzen 7 7840HS (8 lõi, 16 luồng), RAM Windows nhận 31,19 GiB, RTX 4060 Laptop 8 GiB. Docker 29.9.3 trên WSL2 có 16 CPU logic và 15,22 GiB RAM. `compose.yaml` cấp mỗi dịch vụ 4 CPU logic và 3 GiB. PostgreSQL 18.3, pgvector 0.8.2, VectorChord 1.1.1, Qdrant 1.20.3, Python 3.13.18. Đo tuần tự bằng CPU, chỉ hai container của lab chạy. Phiên PowerShell dùng `PGHOSTADDR=127.0.0.1` cho các kết nối PostgreSQL. Chưa có số đo nhiệt độ CPU.

**CP0.** `check_setup.py` báo sẵn sàng và kiểm đủ SHA-256. Output `prepare` cho Cohere agreement@10 = 1,0. Output `bank-prepare` cho 200.000 giao dịch tổng hợp, tỷ lệ gian lận 0,297% so với 0,296% của PaySim tỷ trọng TRANSFER 19,00% so với 19,24%, và KS của log số tiền 0,0053 (hợp lệ), 0,0324 (gian lận). PaySim chia theo thời gian, scaler fit trên phần bộ nhớ. Feature bỏ nhãn và số dư sau giao dịch. Velocity của dữ liệu chi nhánh chỉ đếm các bước giờ trước.

## Phần A: ngân sách SLO

**A1.** Ngân sách thiết kế cho đường găng phê duyệt thẻ.

| Bước | ms | Lý do |
|---|---:|---|
| Mạng | 15 | Khứ hồi giữa các dịch vụ |
| Xác thực | 10 | Kiểm tra danh tính và tính hợp lệ |
| Xử lý feature | 15 | Lấy và chuẩn hóa feature có sẵn |
| Rule engine | 10 | Áp quy tắc và hạn mức |
| Tra vector | 25 | Ngân sách p99, gồm đường truyền và truy vấn |
| Fraud scoring | 10 | Kết hợp điểm từ hàng xóm và mô hình |
| Ghi log | 5 | Gửi bản ghi audit |
| Dự phòng | 10 | Biến động giữa các bước |
| **Tổng** | **100** | **Ngân sách đề xuất** |

Phân bổ 75 ms cho phần còn lại và dự phòng để giữ 25 ms cho tra vector. p50 là trung vị. p95 và p99 lần lượt là ngưỡng của 95% và 99% truy vấn. Trung bình phản ánh chi phí mỗi yêu cầu và dùng để kiểm định luật Little. Ngân sách theo bước là mục tiêu thiết kế, còn p99 toàn luồng cần đo trực tiếp vì phân vị không cộng được.

**A2.** Exact trên 70.119 hàng đạt p50 **7,921 ms** và p99 **9,355 ms**, dưới 25 ms với một client (`results/fraud.csv`, dòng 2). Với cùng số chiều, phần cứng và cache, giả sử `p99(N) ≈ 9,355 × N / 70.119` ms, ngưỡng 25 ms rơi vào khoảng **187 nghìn hàng**. Đây là ngoại suy một điểm, chưa tính chi phí cố định, thay đổi cache hoặc hàng đợi.

**A3.** Với `pg-hnsw, ef_search=40`, đầu gối khoảng 8 client. Tăng từ 4 lên 8 client nâng QPS từ 1.713,2 lên 2.387,2 (+39,3%). Từ 8 lên 16 chỉ thêm 5,0% QPS trong khi p99 tăng từ 6,78 lên 15,67 ms và CPU server gần chạm 4 lõi. Ở 32 và 64 client, p99 lên 36,07 và 166,78 ms. Kiểm tra Little tại 8 client, `L = X × R = 2.387,2 × (3,35/1.000) ≈ 8,00`, và tại 16 client là 16,01. Dùng độ trễ trung bình tính bằng giây. Với 1 truy vấn mỗi giao dịch, tối thiểu `ceil(2.000/2.505,4)=1` replica theo số đo đạt SLO. Với tải thiết kế bằng 80% điểm đầu gối (1.910 QPS/replica), cần 2 bản phục vụ và 3 bản tổng cộng nếu muốn dự phòng N+1. Closed loop tự giảm tốc độ phát khi DB chậm, nên cần đo open loop trước khi chốt công suất thực. [Ramp CSV](../results/ramp.csv) · [Biểu đồ](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Điểm có tham số quét nhỏ nhất đạt recall ≥ 0,90 và có 0 lỗi, trên 95.000 vector Cohere nạp ban đầu, 8 client. RAM là số đo cgroup của cả container, gồm cache. PostgreSQL báo dung lượng index, còn Qdrant báo dung lượng cả collection. `build_s` của Qdrant chỉ tính thời gian chờ optimizer sau nạp.

| Engine | Build mặc định | Build (s) | Đĩa (MiB) | RAM (MiB) | Search | Recall | QPS | p99 (ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | m=16, efc=64 | 61,0 | 371,1 | 890,3 | ef_search=20 | 0,9056 | 3.324,1 | 4,61 |
| pg-vchordrq | lists=300, 4 luồng | 8,4 | 394,4 | 913,3 | probes=10 | 0,9007 | 2.255,8 | 8,06 |
| qd-int8 | m=16, efc=64, quantile=0,99 | 6,0 | 755,0 | 890,3 | ef=32 | 0,9095 | 3.300,1 | 3,80 |
| pg-halfvec | m=16, efc=64 | 51,1 | 185,6 | 921,0 | ef_search=20 | 0,9023 | 3.445,8 | 4,66 |

`efc` là `ef_construction` trên PostgreSQL và `ef_construct` trên Qdrant. VectorChord phân cụm IVF rồi lọc ứng viên bằng RaBitQ. Build nhanh `61,0/8,4 ≈ 7,26` lần so với HNSW float32, đổi lại QPS ở điểm chọn thấp hơn 32,1% và index lớn hơn 6,3%. `halfvec` giữ đồ thị HNSW và giảm một nửa byte mỗi chiều. Index nhỏ hơn 50,0%, giảm băng thông đọc và có thể nâng QPS. Qdrant dùng scalar INT8 khi tìm ứng viên và mặc định chấm lại trên vector gốc, nên dung lượng collection gồm cả bản gốc. Dòng HNSW `ef_search=320` có 8 lỗi và bị loại khỏi điểm vận hành. [Sweep CSV](../results/sweep.csv) · [Pareto](../results/pareto.png)

**B1b. IVF-PQ (tùy chọn).** Build `nlist=300,m=96,nbits=8` ghi được index 95.000 vector. Bản FAISS trên Windows đọc được ở chế độ thường nhưng lỗi `ilod` khi mở mmap theo CLI. WSL hiện có Python 3.14, ngoài dải hỗ trợ của repo. Phần này chưa có số đo sweep. Về cơ chế, IVF giới hạn cụm bằng `nprobe`, còn PQ lưu 96 byte/vector với `m=96, nbits=8` so với 3.072 byte float32. `refine=4` chấm lại tối đa `4 × k` ứng viên bằng vector gốc, tốn thêm tính toán và bộ nhớ. FAISS chạy trong tiến trình, nên QPS ở đó cần đọc riêng với DB qua mạng.

**B2.** Lặp `qd-int8` mặc định, `ef=64`, 8 client, 8 s. Ba lượt lần lượt đạt **3.165,2 / 3.148,1 / 3.305,6 QPS**, cùng recall 0,9520. Trung bình 3.206,3 QPS, độ lệch chuẩn mẫu 86,4 QPS, khoảng dao động 157,5 QPS (4,91% trung bình). Xem chênh lệch khoảng 5% trở xuống là chưa phân biệt được trong phép đo này. Khoảng lớn hơn vẫn cần lặp trên từng cấu hình. [Sweep CSV, dòng 20–22](../results/sweep.csv)

**B3.** PaySim, k=10, một client. HNSW `m=16, ef_construction=64` và `m=4, ef_construction=16` lấy trung bình của ba lần build độc lập. IVFFlat dùng `lists=265`. Recall tính theo khoảng cách để xử lý đồng hạng. Precision có trọng số theo tỷ lệ nền.

| Index | Search | Fill | Recall | Catch@1% | Precision | AUC | p50 / p99 (ms) |
|---|---|---:|---:|---:|---:|---:|---:|
| Exact | exact | 1,0000 | 1,0000 | 0,8915 | 0,3459 | 0,9796 | 7,92 / 9,36 |
| HNSW m=16 | ef_search=5 | 0,5006 | 0,4833 | 0,8653 | 0,3391 | 0,9637 | 0,68 / 1,06 |
| HNSW m=16 | ef_search=10 | 1,0000 | 0,9619 | 0,8669 | 0,3395 | 0,9761 | 0,70 / 1,10 |
| HNSW m=16 | ef_search=20 | 1,0000 | 0,9671 | 0,8696 | 0,3402 | 0,9767 | 0,72 / 1,11 |
| HNSW m=16 | ef_search=40 | 1,0000 | 0,9721 | 0,8749 | 0,3416 | 0,9772 | 0,76 / 1,22 |
| HNSW m=16 | ef_search=100 | 1,0000 | 0,9787 | 0,8845 | 0,3441 | 0,9787 | 0,88 / 1,45 |
| HNSW m=4 | ef_search=5 | 0,5004 | 0,4411 | 0,8520 | 0,3357 | 0,9579 | 0,65 / 1,01 |
| HNSW m=4 | ef_search=10 | 1,0000 | 0,8076 | 0,8673 | 0,3397 | 0,9734 | 0,66 / 1,07 |
| HNSW m=4 | ef_search=20 | 1,0000 | 0,8243 | 0,8738 | 0,3414 | 0,9753 | 0,67 / 1,07 |
| HNSW m=4 | ef_search=40 | 1,0000 | 0,8380 | 0,8833 | 0,3438 | 0,9774 | 0,69 / 1,08 |
| IVFFlat | probes=1 | 0,9997 | 0,8788 | 0,8917 | 0,3460 | 0,9788 | 0,65 / 1,02 |
| IVFFlat | probes=2 | 1,0000 | 0,9790 | 0,8915 | 0,3459 | 0,9793 | 0,69 / 1,13 |
| IVFFlat | probes=4 | 1,0000 | 0,9984 | 0,8913 | 0,3458 | 0,9795 | 0,81 / 1,49 |
| IVFFlat | probes=8 | 1,0000 | 1,0000 | 0,8915 | 0,3459 | 0,9796 | 1,03 / 2,09 |
| IVFFlat | probes=32 | 1,0000 | 1,0000 | 0,8915 | 0,3459 | 0,9796 | 2,42 / 4,81 |

- **B3a.** `ef_search=5` cho fill khoảng 0,50 vì danh sách ứng viên nhỏ hơn k. `probes=1` có fill 0,9997 do một cụm có thể thiếu ứng viên. Truy vấn vẫn thành công và trả tập ngắn. Theo dõi `count_returned/k` và tỷ lệ truy vấn thiếu k theo engine, tenant và đường truy vấn.
- **B3b.** So với exact, `m=16, ef_search=5` giảm recall 51,67 điểm phần trăm (đpt), catch giảm 2,62 đpt. Giữ `ef_search=40` và chuyển từ build `m=16` sang `m=4` làm recall giảm 13,41 đpt trong khi catch trung bình tăng 0,85 đpt. Hai nhóm có khoảng catch chồng nhau (84,75–88,89% và 87,49–88,89%). Ở `m=16, ef_search=5`, recall dao động 1,58 đpt và catch 6,23 đpt qua ba build. Giảm `ef_search` thu hẹp lượt duyệt, còn cấu hình `m=4` đổi cấu trúc đồ thị và giảm cả `ef_construction`. Các hàng xóm gần được cho trọng số lớn, nên mất nhiều hàng xóm có thể đổi thứ hạng fraud ít. Đề xuất giữ recall ≥ 0,90 và fill ≥ 0,99 cho truy vấn đủ dữ liệu, đồng thời theo dõi catch@FPR 1% theo tuần, cảnh báo nếu kém exact quá 2 đpt trên cùng mẫu nhãn.
- **B3c.** IVFFlat `probes=8` giữ recall và catch bằng exact ở p99 2,093 ms, nhanh khoảng `9,355/2,093 = 4,47` lần. Ngoại suy A2 lên 100 triệu dòng cho khoảng 13,3 s ở exact. Đó là mô hình tuyến tính, chưa đo ở quy mô đó. ANN giảm tập phải so sánh và để lại ngân sách cho tải đồng thời.
- **B3d.** PaySim tăng fraud từ 0,225% trong tuần đầu lên 2,815% trong tuần cuối theo `data/paysim/paysim-stats.json` sau `bank-prepare`. Tách thay đổi phân bố feature và tỷ lệ nhãn khỏi concept drift, tức thay đổi P(fraud | feature). Theo dõi catch theo cửa sổ nhãn xác nhận và tuổi của memory. SLO ghi ≤ 2 s giúp đưa ca mới vào tra cứu, còn độ trễ xác nhận nhãn cần theo dõi riêng.

[Fraud CSV, dòng 2–34](../results/fraud.csv)

## Phần C: lọc theo chi nhánh và RLS

Mỗi ô ghi fill / recall / khoảng p99 (ms) qua hai lượt / plan. H = HNSW, B = btree bitmap + sort, QH = filtered HNSW của Qdrant, QE = payload-index scan exact. Hai lượt có cùng fill, recall và plan. `foreign_rows` bằng 0 ở từng ô.

| Chế độ | CN 1 (9,78%) | CN 18 (1,04%) | CN 95 (0,20%) | Dòng lạ |
|---|---|---|---|---:|
| post-filter | 0,394 / 0,3710 / 1,34–1,40 / H | 0,046 / 0,0447 / 1,21–1,47 / H | 1,000 / 1,0000 / 1,09–1,47 / B | 0 |
| iterative-strict | 1,000 / 0,9203 / 2,50–2,67 / H | 1,000 / 0,9023 / 17,09–17,83 / H | 1,000 / 1,0000 / 1,07–1,69 / B | 0 |
| iterative-relaxed | 1,000 / 0,9327 / 1,73–1,79 / H | 1,000 / 0,9423 / 5,45–6,00 / H | 1,000 / 1,0000 / 1,30–1,49 / B | 0 |
| exact-btree | 1,000 / 1,0000 / 7,65–7,73 / B | 1,000 / 1,0000 / 2,38–2,49 / B | 1,000 / 1,0000 / 1,16–1,41 / B | 0 |
| rls | 0,394 / 0,3710 / 3,72–4,57 / H | 0,046 / 0,0447 / 4,02–4,19 / H | 1,000 / 1,0000 / 4,15–4,69 / B | 0 |
| rls-iterative | 1,000 / 0,9203 / 4,45–6,45 / H | 1,000 / 0,9023 / 19,38–20,29 / H | 1,000 / 1,0000 / 4,10–4,70 / B | 0 |
| qdrant | 1,000 / 1,0000 / 2,88–5,01 / QH | 1,000 / 1,0000 / 2,58–3,72 / QE | 1,000 / 1,0000 / 2,25–2,93 / QE | 0 |

- **C1.** Với ứng viên độc lập và tỷ lệ chi nhánh p, số kỳ vọng là `40p` = 3,912 / 0,416 / 0,080. Fill xấp xỉ `min(40p,10)/10` = 0,391 / 0,042 / 0,008 nếu HNSW quét trước khi lọc. `post-filter` và `rls` đo được 0,394 / 0,046 / 1,000. Nhóm nhỏ đi bằng btree nên giả định HNSW không áp dụng. Tại chi nhánh 1%, giao dịch viên thấy trung bình 0,46 hàng xóm trên 10. Kiểm đếm dòng lạ đơn lẻ vẫn cho đạt với trả thiếu hoặc trả rỗng.
- **C2.** Planner chọn bitmap + sort cho nhóm 0,20%, lọc theo btree rồi xếp hạng exact. `exact-btree` ở nhóm 1,04% có p99 2,38–2,49 ms, còn ở 9,78% lên 7,65–7,73 ms. Với phân bố này, ưu tiên exact khi khoảng 2.000 ứng viên trở xuống và cân nhắc ANN iterative với nhóm lớn. Kiểm lại theo tài nguyên, độ chọn lọc và role thật vì phép đo `exact-btree` dùng `WHERE`.
- **C3.** Ở nhóm 1,04%, relaxed giữ fill 1,000, tăng recall từ 0,9023 lên 0,9423 và giảm p99 từ 17,09–17,83 còn 5,45–6,01 ms. Strict bảo toàn thứ tự khoảng cách khi quét. Relaxed mở rộng ứng viên linh hoạt hơn và có thể trả lệch thứ tự. `MATERIALIZED` chốt tập ứng viên rồi `ORDER BY d + 0` sắp lại bên ngoài. Btree ở nhóm nhỏ không cần iterative scan.

**C4. Rà soát RLS.** Tám phép thử trên `tx_branch` có `pass=true` vì đều khớp kỳ vọng. Bốn đường được bảo vệ trả 0 dòng ngoài chi nhánh. Bốn cấu hình cố ý thiếu kiểm soát ghi nhận rò rỉ như dự kiến. Chi nhánh được phép là CN 18. [Leak JSON](../results/leak-20261207-155954.json)

| Phép thử | Dòng thấy | Dòng ngoài CN 18 | Kết luận |
|---|---:|---:|---|
| Analyst có ngữ cảnh trong transaction | 1.864 | 0 | Trả đúng phạm vi CN 18. |
| Analyst thiếu ngữ cảnh | 0 | 0 | Fail-closed. |
| Ngữ cảnh cấp session tồn tại trên pool | 17.605 | 17.605 | Ngữ cảnh cũ làm dữ liệu CN 1 xuất hiện ở yêu cầu sau. |
| View thường do superuser sở hữu | 180.000 | 178.136 | Quyền owner cho phép view đọc ngoài phạm vi chi nhánh. |
| View `security_invoker=true` | 1.864 | 0 | View giữ phạm vi của người gọi. |
| Hàm `SECURITY DEFINER`, k=10 | 10 | 8 | Quyền owner dẫn đến kết quả ngoài phạm vi CN 18. |
| Hàm `SECURITY INVOKER`, k=10 | 2 | 0 | Giữ cô lập dù thiếu 8 hàng xóm. |
| Role ETL có `BYPASSRLS` | 180.000 | 178.136 | Quyền ETL cần được cô lập và audit. |

Kiểm tra chỉ đọc bổ sung xác nhận fail-closed sau cả commit lẫn rollback. Với cùng truy vấn `SECURITY INVOKER`, bật `strict_order` tăng fill từ 0,2 lên 1,0 và vẫn có 0 dòng ngoài chi nhánh. Catalog xác nhận bảng bật `ENABLE` và `FORCE ROW LEVEL SECURITY`. `FORCE` áp policy cho owner thông thường. Superuser và role `BYPASSRLS` vẫn có đặc quyền. Catalog cũng xác nhận analyst có quyền đọc view thường và thực thi hàm đặc quyền trong fixture lab, đồng thời không là thành viên role ETL. [Branch CSV](../results/branch.csv)

| Rủi ro | Kiểm soát | Kiểm thử CI đề xuất |
|---|---|---|
| Ngữ cảnh trong connection pool | Ngữ cảnh từ danh tính đã xác thực, giới hạn trong transaction và fail-closed nếu thiếu | Qua các lần mượn lại connection, kiểm request thiếu chi nhánh trả 0 dòng. Bao gồm nhánh rollback. |
| View dùng quyền owner | Dùng `security_invoker` và cấp quyền tối thiểu | Kiểm catalog toàn bộ view mở cho role ứng dụng và kiểm dữ liệu trả về chỉ thuộc chi nhánh được cấp quyền. |
| Hàm chạy với quyền cao | Ưu tiên `SECURITY INVOKER`. Hàm đặc quyền cần allowlist, owner hạn quyền và giới hạn `EXECUTE` | Chặn migration nếu role ứng dụng thực thi được hàm `SECURITY DEFINER` ngoài allowlist. |
| Role `BYPASSRLS` | Cô lập role ETL, kiểm soát thành viên và audit | Kiểm thuộc tính role, ownership và đồ thị kế thừa. Fail CI nếu role ứng dụng có đường thừa hưởng quyền bị cấm. |

**C5.** Lab tạo payload index `branch_id` trước khi nạp. Với vector 10 chiều float32, `100 KiB/(10×4 B) ≈ 2.560` vector. Lab suy đường đi từ số điểm phù hợp và ngưỡng đó. Hai nhóm 1.864 và 358 điểm dùng exact, nhóm 17.605 điểm dùng filtered HNSW. Qdrant cần cổng API riêng, lấy `branch_id` từ claim đã kiểm chứng và gắn filter ở phía server cho mọi đường đọc. Thiếu ngữ cảnh thì từ chối và chặn truy cập trực tiếp vào DB. Đổi lại phải vận hành gateway, định danh, audit và đồng bộ dữ liệu sang dịch vụ riêng.

[Branch CSV, dòng 2–43](../results/branch.csv)

## Phần D: cuộc đua giờ cao điểm

Ba lượt tập dượt dùng 16 client, 60 s, 50 insert/s và 4 lượt xóa khách hàng/s như race.

| Tập dượt | QPS | Recall sống | p99 (ms) | Insert / erasure p99 (s) | Ghi kịp | Ghost / lỗi |
|---|---:|---:|---:|---:|---:|---:|
| [qd-int8 ef=64](../results/churn-qd-int8-20261207-153834.json) | 3.987,7 | 0,9542 | 7,78 | 0,095 / 0,074 | 99,58% | 0 / 0 |
| [pg-halfvec ef_search=40](../results/churn-pg-halfvec-20261207-154102.json) | 2.586,2 | 0,9517 | 15,67 | 0,191 / 0,179 | 99,58% | 0 / 0 |
| [qd-int8 ef=64](../results/churn-qd-int8-20261207-154229.json) | 3.719,3 | 0,9495 | 8,79 | 0,096 / 0,077 | 99,58% | 0 / 0 |

**Lượt chọn.** `hv2a202603722`, `qd-int8`, build mặc định (`opt=""`), `set="ef=64"`. Dòng 2 leaderboard lúc 15:43:59 ghi **3.764,2 QPS** và `slo_met=True`. Sáu điều kiện đều đạt: recall **0,9531** ≥ 0,90, p99 **8,51 ms** ≤ 25 ms, insert lag p99 **0,095 s** ≤ 2 s, **0 ghost**, **0 lỗi**, ghi kịp **99,58%** ≥ 95%. Erasure lag p99 **0,076 s**. Tỷ lệ ghi là `min(2.995/3.000, 239/240)`, leaderboard làm tròn thành 0,996. Đã dùng 1/3 lượt. [Leaderboard](../results/leaderboard.csv) · [Race JSON](../results/race-hv2a202603722-qd-int8-20261207-154359.json) · [Lịch sử lượt](../results/race-attempts.csv)

1. Ramp A3 cho thấy `pg-hnsw` tăng p99 từ 6,78 lên 15,67 ms khi tăng từ 8 lên 16 client, nên ưu tiên dư địa đuôi độ trễ ở tải race.
2. Sweep B1 tại recall gần 0,95 cho `qd-int8 ef=64` p99 3,54 ms và 3.242,8 QPS, so với `pg-halfvec ef_search=40` đạt 6,04 ms và 2.636,6 QPS.
3. Ba lần lặp B2 có recall 0,9520 và QPS dao động 4,91%, tạo căn cứ dùng `ef=64` cao hơn điểm `ef=32` có recall 0,9095.
4. B3 cho thấy cấu hình có recall 0,4833 vẫn có catch 0,8653 trên PaySim, vì vậy dùng recall Cohere để chọn điểm tìm kiếm và giữ catch là tiêu chí thẩm định riêng.
5. C1–C5 ghi fill 1,000 và 0 dòng lạ khi Qdrant có filter trong ba nhóm, nên điều kiện triển khai vẫn là cưỡng chế filter ở API ngoài phép race.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**E1. Kiến trúc.** Ưu tiên PostgreSQL tích hợp vector cho giai đoạn đầu để dùng chung RLS, audit và sao lưu. HNSW `m=16, ef_search=40` đạt 2.436,5 QPS, p99 6,37 ms ở recall 0,9542 trên Cohere. Cùng cấu hình HNSW cho catch trung bình 87,49% trên PaySim. Tại chi nhánh 1,04%, RLS iterative đưa fill lên 1,000. Qdrant đã cho p99 2,58–3,72 ms ở nhóm này và có lợi thế tải hỗn hợp trên Cohere. Cân nhắc tách dịch vụ nếu tải thực cần thông lượng đó và gateway đã qua kiểm tra cô lập. [Sweep](../results/sweep.csv) · [Fraud](../results/fraud.csv) · [Branch](../results/branch.csv)

**E2. Cô lập.** Gắn chi nhánh từ danh tính đã xác thực, dùng RLS fail-closed và role ứng dụng không có đặc quyền. Hai lượt branch và bốn ca được bảo vệ ở C4 trả 0 dòng ngoài chi nhánh. Bốn ca có rủi ro trong C4 cho thấy cần giới hạn ngữ cảnh theo transaction, kiểm quyền của view và hàm, đồng thời cô lập role ETL. Với Qdrant, cưỡng chế filter tại gateway cho mọi đường đọc. [Leak JSON](../results/leak-20261207-155954.json) · [Branch CSV](../results/branch.csv)

**E3. Quyền xóa.** Phân loại dự kiến là dữ liệu nhạy cảm nếu vector còn liên kết được với giao dịch hoặc khách hàng theo NĐ 356 Điều 4 khoản 1 điểm k và khoản 2. Đối chiếu quyền yêu cầu và ngoại lệ theo Luật 91 Điều 4 khoản 1 điểm d, Điều 14 và Điều 19. Theo NĐ 356 Điều 5 khoản 4, phản hồi trong 2 ngày làm việc, thực hiện trong 20 ngày hoặc 30 ngày nếu cần bên xử lý hoặc bên thứ ba. Chỉ gia hạn một lần tối đa 20 ngày, có lý do. Dùng lineage `customer_id → tx_id → vector_id` để xóa mọi bản phục vụ và chặn tái nạp. Race đo erasure p99 0,076 s tới lúc lệnh hoàn tất. So với hạn 20 ngày, cần đo thêm thời gian xác minh và xử lý trên toàn bộ hệ thống. VACUUM cho phép tái sử dụng không gian, còn optimizer dọn segment sau xóa logic. Hai cơ chế chưa chứng minh xóa vật lý an toàn. Cách ly bản sao lưu, thử phục hồi và áp lại sổ xóa trước khi mở truy cập. Nếu pháp chế xác nhận nghĩa vụ lưu giữ, giữ hồ sơ tối thiểu trong kho hạn chế. Vector được rút khỏi bộ nhớ phục vụ khi hết căn cứ xử lý. Xóa bằng biện pháp an toàn và thông báo khi có lý do chính đáng khiến chưa thể xóa (Luật 91 Điều 14 khoản 3, 5). [Luật 91/2025/QH15](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578.htm) · [Nghị định 356/2025/NĐ-CP](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm)

**E4. Vận hành.** Giả định dịch vụ khách hàng 24/7 không chấp nhận ngừng ngoài kế hoạch, đề xuất cấp 3 theo TT 09 Điều 5 khoản 4 điểm c và đánh giá lại nếu có từ 10 triệu khách hàng. Xếp vector liên kết được là thông tin cá nhân và đề xuất phân loại nội bộ hạn chế tiếp cận, mã hóa lưu trữ và trao đổi (Điều 4, 8). Sao lưu tự động trong 24 giờ, cất bản sao tách biệt chậm nhất ngày làm việc kế tiếp, thử phục hồi hằng năm (Điều 22). Tập trung audit log tối thiểu 3 tháng trực tuyến, sao lưu 1 năm (Điều 26). Gán người chịu trách nhiệm cho tài khoản dịch vụ. Kiểm soát phiên quản trị theo thời gian qua máy trung gian (Điều 28, 30). Nếu thêm Qdrant, phải mở rộng phân quyền, log, sao lưu và phục hồi sang hệ thứ hai. Rà lại phạm vi và hiệu lực văn bản trước triển khai. Điều 25 đã được bãi bỏ, ngoài các điều viện dẫn ở đây. [Thông tư 09/2020/TT-NHNN](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm) · [QĐ 157/QĐ-NHNN](https://congbao.chinhphu.vn/tai-ve-van-ban-so-157-qd-nhnn-44118-54775?format=pdf#page=73)

**E5. Rollback.** Giữ index cũ phục vụ song song và đồng bộ ghi, xóa theo cùng watermark. Canary có đối chứng, quay traffic về index cũ nếu catch@FPR hoặc fill tụt qua ngưỡng đã duyệt, hoặc p99 vượt 25 ms. Đặt mục tiêu thiết kế 5 phút từ lúc quyết định, gồm xác nhận watermark và kiểm tra lại SLO. Thời gian này chưa được đo.

**E6. Giới hạn.** PaySim mô phỏng, dữ liệu chi nhánh tổng hợp và Cohere 100K là proxy độ khó. Tập 100K khác quy mô production, kết quả phụ thuộc máy và cấu hình. Closed loop có thể đánh giá thấp tail latency. Recall cao chưa đủ để suy ra fraud catch. Race đo tải hỗn hợp và ghost trên một tập chung, chưa kiểm chứng cô lập chi nhánh.

## Ghi chú dùng AI

AI được dùng để phân tích yêu cầu. Codex thiết lập môi trường, chạy phép đo trên máy local, xử lý sự cố kết nối, tổng hợp kết quả và soạn báo cáo. Codex đối chiếu các bảng với CSV/JSON chính thức, kiểm SHA-256 trước và sau, đối chiếu rubric và chạy `labkit` kiểm hình thức. Antigravity bổ sung bằng chứng C4 và cập nhật mục C4, E2. Codex đối chiếu lại đủ tám ca với JSON và chạy lại `labkit`.
