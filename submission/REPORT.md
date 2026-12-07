# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đặng Quang Duy · MSSV: 2A202603984 · Mã học viên: `2a202603984`.

Máy đo: Intel Core i5-11300H, 4 lõi vật lý/8 luồng; RAM 16 GB; Windows 11 Home. Container thực tế được ghim 2 lõi mỗi engine: PostgreSQL 0–1, Qdrant 2–3, tương ứng cấu hình small. Dữ liệu là mô phỏng; các số đo dưới đây được lấy từ các tệp trong `results/`, không lấy các dòng benchmark có lỗi để so sánh hiệu năng.

## Phần A. Ngân sách và tải

**A1.** Ví dụ dự toán 100 ms, không phải số đo: mạng và gateway 15 ms; xác thực/quy tắc 15 ms; tính feature 15 ms; tra vector p99 25 ms; model/quyết định 15 ms; log và dự phòng 15 ms. Mỗi thành phần cần đo riêng và kiểm chứng phân bố đầu-cuối: cộng các p99 không tự động cho p99 của cả luồng. Trung bình không phản ánh các giao dịch rất chậm; p99 làm lộ phần đuôi quan trọng với SLO.

**A2.** Exact PaySim, dòng `none` lúc 19:40:48: p50 13,162 ms, p99 28,906 ms ([fraud.csv](../results/fraud.csv)). Các lần trước p99 từ 21,551 đến 35,679 ms, nên một lần đạt 25 ms chưa chứng minh vận hành ổn định. ANN đáng thử ngay ở quy mô đo này; không thể kết luận một ngưỡng bắt buộc phổ quát. Nếu giả sử chi phí quét tăng tuyến tính theo số hàng, từ khoảng 70.119 lên 100 triệu là khoảng 1.426 lần; đây chỉ là phép ngoại suy thô, bỏ qua cache, song song và I/O.

**A3.** Trong lượt hợp lệ lúc 19:24–19:25, QPS tăng 864,4 → 1.232,5 khi client tăng 2 → 4, nhưng chỉ lên 1.257,6 ở 8 client: đầu gối khoảng 4–8 client. Tại 8 client, `L = 1257,6 × 6,36/1000 ≈ 8`, khớp `littles_L=8,00`; p99 = 12,11 ms. Nếu dựa đúng điểm 8 client thì `ceil(2000/1257,6)=2` replica lý tưởng, chưa tính dự phòng, cân bằng tải, ghi đồng thời hay dao động. Điểm 16 client p99 24,32 ms quá sát ngưỡng; dòng 64 client có 2 lỗi, không dùng để kết luận hiệu năng ([ramp.csv](../results/ramp.csv), [ramp.png](../results/ramp.png)).

## Phần B. Index và chỉ số nghiệp vụ

**B1.** Các điểm `--set` đầu tiên trong sweep có recall ≥ 0,90; QPS và p99 dưới tải 8 client. `opt` rỗng là build mặc định. Dung lượng của Qdrant là disk, không đồng nhất hoàn toàn với kích thước index PostgreSQL ([sweep.csv](../results/sweep.csv), [pareto.png](../results/pareto.png)).

| Engine | Build s | MB | RAM MB | Search | Recall | QPS | p99 ms |
|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | 73,5 | 371,1 | 860,9 | ef_search=20 | 0,9050 | 1.460,0 | 13,13 |
| pg-halfvec | 79,0 | 185,6 | 1.019,0 | ef_search=20 | 0,9006 | 1.402,2 | 11,90 |
| pg-vchordrq | 13,9 | 394,4 | 875,8 | probes=10 | 0,9071 | 927,8 | 21,18 |
| qd-int8 | 15,1 | 402,0 | 482,3 | ef=32 | 0,9047 | 1.321,0 | 13,33 |
| qd-turbo | 17,1 | 686,0 | 735,5 | ef=32 | 0,9060 | 1.648,6 | 9,95 |

VectorChord build nhanh hơn khoảng 73,5/13,9 = 5,3 lần ở các lượt này, đổi lại QPS và p99 tại các điểm trong bảng kém hơn; khác biệt cần xét cùng dao động. Halfvec giảm index khoảng `(371,1−185,6)/371,1 ≈ 50%`; vector nhỏ hơn có thể cải thiện cache/băng thông, nhưng các phép đo này không chứng minh QPS luôn cao hơn. RAM đo là footprint container, không chỉ index; disk Qdrant cũng bao gồm dữ liệu khác.

**B2.** Ba lượt HNSW `ef_search=20`, cùng build: QPS 859,9; 1.460,0; 1.495,1, recall đều 0,9050. Biên độ 635,2 QPS là độ dao động quan sát, không phải khoảng tin cậy thống kê; chênh lệch nhỏ hơn biên độ này chưa đủ thuyết phục nếu không đo lặp thêm ([sweep.csv](../results/sweep.csv)).

**B3.** PaySim, các dòng đại diện trong [fraud.csv](../results/fraud.csv); các cấu hình HNSW đã được build/đo hai lần.

| Index / tham số | Recall | Fill | Catch@1% | AUC | p99 ms |
|---|---:|---:|---:|---:|---:|
| exact, 19:40 | 1 | 1 | 0,8915 | 0,9796 | 28,906 |
| HNSW m=16, ef=5, 19:49 | 0,4936 | 0,5006 | 0,8884 | 0,9687 | 2,381 |
| HNSW m=16, ef=5, 19:51 | 0,4718 | 0,5006 | 0,8692 | 0,9621 | 2,133 |
| HNSW m=4, ef=5, 19:52 | 0,4080 | 0,5002 | 0,8409 | 0,9499 | 2,396 |
| HNSW m=4, ef=5, 19:53 | 0,4417 | 0,5005 | 0,8345 | 0,9566 | 2,136 |
| IVFFlat lists=265, probes=2 | 0,9768 | 1 | 0,8915 | 0,9791 | 2,286 |

Với ef=5 < k=10, chỉ khoảng nửa số hàng được trả và không có exception; cần theo dõi phân bố `returned_count/k` theo chi nhánh bên cạnh lỗi và recall. So với exact, m=16/ef=5 ở lượt đầu giảm recall 0,5064 nhưng catch chỉ giảm 0,0031; m=4/ef=5 giảm recall 0,5920 và catch 0,0506. Lượt lặp cho thấy mức chênh đáng kể, không nên khái quát từ một đồ thị. Nhãn và trọng số khoảng cách của hàng xóm quyết định catch; bỏ những hàng khác nhau có thể ảnh hưởng khác nhau. Cần theo dõi cả recall lẫn catch ở FPR cố định. Dữ liệu PaySim được chia theo thời gian; độ trôi gian lận theo tuần làm bộ nhớ cũ có nguy cơ kém đại diện. Insert lag là điều kiện cần cho độ tươi, không đảm bảo phát hiện drift hay chất lượng nhãn.

## Phần C. Lọc theo chi nhánh và RLS

Tóm tắt `fill / recall / p99 ms`; tất cả dòng dưới có `foreign_rows=0`. Mỗi p99 từ 300 truy vấn, một client, nên cần lặp trước khi kết luận khác biệt nhỏ ([branch.csv](../results/branch.csv)).

| Chế độ | Chi nhánh 1 (9,78%) | Chi nhánh 18 (1,04%) | Chi nhánh 95 (0,20%) |
|---|---|---|---|
| post-filter | 0,389 / 0,3750 / 2,279 | 0,046 / 0,0457 / 14,808 | 1 / 1 / 2,959 |
| iterative-strict | 1 / 0,9400 / 12,498 | 1 / 0,9313 / 8,403 | 1 / 1 / 3,163 |
| iterative-relaxed | 1 / 0,9443 / 3,782 | 1 / 0,9573 / 8,097 | 1 / 1 / 2,696 |
| exact-btree | 1 / 1 / 15,147 | 1 / 1 / 5,594 | 1 / 1 / 3,168 |
| RLS | 0,389 / 0,3750 / 6,615 | 0,046 / 0,0457 / 5,573 | 1 / 1 / 7,661 |
| RLS iterative | 1 / 0,9400 / 8,388 | 1 / 0,9313 / 14,072 | 1 / 1 / 5,722 |
| Qdrant filter | 1 / 0,9997 / 6,031 | 1 / 1 / 5,497 | 1 / 1 / 11,858 |

**C1–C3.** Ước lượng ngẫu nhiên `ef=40 × share` cho khoảng 3,91; 0,42; 0,08 ứng viên, tương đương fill thô 0,391; 0,042; 0,008 khi k=10. Hai chi nhánh đầu gần số đo post-filter; chi nhánh nhỏ nhất khác vì planner chọn btree + sort, tính chính xác thay vì quét HNSW. Không có dòng lạ chưa đủ: chi nhánh 18 vẫn chỉ nhận khoảng 0,46 trong 10 hàng. Exact-btree ở chi nhánh lớn p99 15,147 ms; một chính sách định tuyến có thể thử exact cho tập lọc nhỏ và iterative ANN cho tập lớn, nhưng phải hiệu chuẩn theo số đo. Strict giữ thứ tự; relaxed cần `MATERIALIZED` CTE và sắp xếp ngoài để phục hồi thứ tự, nếu không top-k có thể sai. Khác biệt p99 giữa hai chế độ trong một lượt không đủ chứng minh tốc độ ổn định.

**C4.** Kết quả tám phép thử trong [leak-20261207-195618.json](../results/leak-20261207-195618.json); `pass` ở các ca cố ý cấu hình sai nghĩa là phát hiện đúng rò rỉ dự kiến, không có nghĩa chúng an toàn.

| Phép thử | Visible | Foreign |
|---|---:|---:|
| Analyst + SET LOCAL | 1.864 | 0 |
| Analyst thiếu branch | 0 | 0 |
| Pool giữ session branch | 17.605 | 17.605 |
| View owner superuser | 180.000 | 178.136 |
| View security_invoker | 1.864 | 0 |
| SECURITY DEFINER | 10 | 8 |
| SECURITY INVOKER | 2 | 0 |
| BYPASSRLS ETL | 180.000 | 178.136 |

Khắc phục/CI: (1) dùng transaction và `SET LOCAL`, test tái sử dụng cùng connection sau request khác hoặc thiếu claim; (2) view `security_invoker`, test bằng role thường và kiểm 0 hàng lạ; (3) mặc định `SECURITY INVOKER`, audit quyền owner/search_path khi bắt buộc dùng definer và test trực tiếp hàm; (4) không cấp BYPASSRLS cho app, inventory role ETL và test role app không có thuộc tính đó. Superuser vẫn bypass RLS kể cả FORCE.

**C5.** Qdrant chọn filtered HNSW ở chi nhánh 1, exact payload scan ở 18 và 95 theo cột `plan`. Cần gateway xác thực claim chi nhánh và tự gắn filter bắt buộc, chặn truy cập trực tiếp Qdrant; đổi lại thêm thành phần, latency, vận hành và kiểm thử bảo mật. Payload index không tự bảo đảm ứng dụng luôn gửi filter.

## Phần D. Đua giờ cao điểm

Lượt 1 `qd-int8 ef=64`: 1.033,8 QPS, p99 36,33 ms, không đạt p99. Lượt 2 `qd-turbo ef=64`: **1.501,7 QPS; p99 23,02 ms; recall 0,9555; ghost 0; lỗi 0; insert lag p99 0,145 s; erasure lag p99 0,142 s; write_ratio 0,996; `slo_met=True`** ([leaderboard.csv](../results/leaderboard.csv), [race chi tiết](../results/race-2a202603984-qd-turbo-20261207-201233.json)). Đã dùng 2/3 lượt. Cấu hình nộp khớp lượt 2; giảng viên sẽ chạy lại. Biên p99 chỉ 1,98 ms, nên không thể bảo đảm lần chạy lại cũng đạt.

Cơ sở lựa chọn: (1) A3 cho thấy tải 16 client gần vùng bão hoà và p99 24,32 ms trên HNSW; (2) B1 `qd-turbo ef=64` có recall 0,9544, QPS 1.417,4 ở 8 client; (3) B2 cho thấy QPS dao động mạnh, nên không coi số cao nhất là chắc chắn; (4) C chi nhánh 18 cần filter được cưỡng chế và đo fill, không chỉ QPS; (5) dượt `qd-turbo ef=64` 16 client có recall 0,9553, insert lag 0,185 s, nhưng 16 lỗi khởi tạo muộn, do đó không coi lượt dượt là đạt SLO ([churn](../results/churn-qd-turbo-20261207-201108.json)). Lượt chính thức có 0 lỗi, song độ biến động này cần điều tra.

## Phần E. Memo gửi hội đồng rủi ro

**Đề xuất có điều kiện:** thử nghiệm Qdrant 4-bit với gateway bắt buộc filter, chưa triển khai production chỉ dựa vào lab. Tại lượt đua: p99 23,02 ms, QPS 1.501,7, recall 0,9555; Qdrant filter chi nhánh 1% đạt fill 1 trong Phần C. PaySim IVFFlat probes=2 đạt catch@1% 0,8915, nhưng đây là phép đo trên PaySim/Postgres, **không phải catch của cấu hình Qdrant đua**. Cần đo catch end-to-end trên cùng engine và dữ liệu nghiệp vụ trước khi quyết định.

Gateway xác thực danh tính/claim chi nhánh, cưỡng chế filter, chặn truy cập trực tiếp và kiểm thử bốn đường lách Phần C; Qdrant không thừa hưởng RLS của PostgreSQL. Vẫn cần kiểm soát quyền quản trị, log và đường truy cập khác. Thiết kế lineage `customer_id` → mọi vector để xử lý yêu cầu xoá; race quan sát erasure lag p99 0,142 s và 0 ghost, không chứng minh xoá an toàn khỏi đĩa, bản sao hay backup. VACUUM/optimizer xử lý vùng dữ liệu không còn sống nhưng tự chúng không chứng minh không thể khôi phục trái phép.

Theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md), NĐ 356/2025 Điều 4 khoản 1 điểm k liệt kê lịch sử giao dịch khách hàng trong dữ liệu nhạy cảm; Luật 91/2025 Điều 4 khoản 1 điểm d và Điều 14 đặt quyền yêu cầu xoá và các điều kiện liên quan; NĐ 356 Điều 5 khoản 4 mô tả thời hạn phản hồi/thực hiện. Không tự suy ra có ngoại lệ giữ hồ sơ: phải đối chiếu căn cứ chuyên ngành, xác định riêng việc giữ, cách ly hoặc xoá vector. Embedding liên kết khách hàng cần đánh giá khả năng xác định cá nhân; mã hoá không tự biến dữ liệu thành dữ liệu vô danh.

Giả định thiết kế cần đánh giá ít nhất theo yêu cầu cấp độ 3 nếu hệ thống thực sự thuộc trường hợp phục vụ khách hàng 24/7 không chấp nhận dừng ngoài kế hoạch; xác nhận phân loại thực tế và loại thông tin/vector theo Thông tư 09/2020 Điều 4, 5, 8 trước khi quyết định nghĩa vụ. Cần kiểm tra văn bản sửa đổi hiện hành. Thiết kế cần phân quyền tối thiểu, tài khoản dịch vụ có chủ sở hữu, log và giám sát, tách môi trường, backup và diễn tập khôi phục; Qdrant bổ sung thêm một hệ thống phải áp dụng các kiểm soát này. Rollback dự kiến chuyển gateway về đường truy vấn đã kiểm thử trước đó, đồng thời ngừng index mới; **thời gian rollback chưa được đo** và cần diễn tập. Không coi 0 ghost là bằng chứng tuân thủ pháp lý.

**Giới hạn:** PaySim mô phỏng, Cohere là proxy văn bản, 100K vector vừa RAM; closed loop có thể đánh giá thấp đuôi vì coordinated omission, khác luồng giao dịch open loop. Máy dùng 2 lõi mỗi container; p99 race sát ngưỡng và cần đo lặp, đo open loop cùng dữ liệu thực phù hợp và đánh giá an toàn trước rollout.

## Ghi chú dùng AI

OpenAI Codex hỗ trợ tổng hợp số liệu và gợi ý câu chữ soạn báo cáo. Em đã tự kiểm chứng các số bằng những tệp kết quả được dẫn.
