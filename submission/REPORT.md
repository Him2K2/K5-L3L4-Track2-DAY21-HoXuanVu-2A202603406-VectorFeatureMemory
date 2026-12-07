# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Hồ Xuân Vũ · MSSV: 2a202603406 · `--team`: `2a202603406`

Máy đo: AMD Ryzen 5 4600H, 6 lõi vật lý (12 luồng logic), RAM 7.9 GB, Windows 11 Home; `compose.yaml`.

Các số bên dưới được dẫn từ `results/`. `branch.csv` có hai lượt đo; bảng C chọn lượt mới nhất (`ts` từ 21:36:35 đến 21:37:10) cho từng cặp chi nhánh/chế độ, không gộp kết quả.

## Phần A — ngân sách SLO

### A1. Phân bổ ngân sách

Đây là ước lượng thiết kế, không phải đo end-to-end. Đề đặt ngân sách luồng 100 ms và p99 tra vector ≤25 ms (`docs/GUIDE.md`, mục 0).

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Nhận yêu cầu, xác thực, điều phối | 10 | Hạn chế overhead trước xử lý |
| Đọc feature, tạo vector truy vấn | 20 | Lấy và chuẩn hoá đầu vào |
| Tra vector | ≤25 (p99) | Giới hạn được giao cho thành phần |
| Tính điểm và áp dụng luật | 25 | Hàng xóm, mô hình và quyết định |
| Trả kết quả, dự phòng | 20 | Mạng và biến động tải |
| **Tổng** | **100** | Phải đo lại toàn luồng trước production |

p99 quan trọng hơn trung bình vì trung bình che khuất các request chậm ở đuôi phân phối, dù chúng vẫn làm trễ quyết định đồng bộ. p99 từng bước không cộng thành p99 end-to-end; cần đo toàn luồng thực tế.

### A2. Exact search PaySim

File phát cho học viên có 100K hàng, nhưng phép đo PaySim dùng memory khoảng 70K giao dịch (10 chiều) tới mốc phân vị 70; các giao dịch sau mốc là query (`docs/LAB.md`, mục B3). Exact (`index=none`, `k=10`) đạt recall/fill 1.0. Hai lần đo có p50/p99 lần lượt **14.425/18.533 ms** và **29.225/32.689 ms** (`results/fraud.csv`, hai dòng `index=none`, `ts=17:09:23` và `16:36:50`). Kết quả mới hơn đạt p99 25 ms, lần trước thì không; exact có thể đủ cho tập thử này nhưng không có nhiều headroom ổn định.

Ở 100 triệu giao dịch, quy mô lớn hơn memory khoảng 70K dòng khoảng **1,429 lần** (`100,000,000 / 70,000`); quét tuyến tính sẽ tăng chi phí tương ứng trước khi tính thêm I/O/bộ nhớ. Đây là ngoại suy, không phải benchmark; ở quy mô đó cần ANN hoặc chiến lược giảm tập ứng viên và đo lại trên dữ liệu đại diện.

### A3. Ramp, Little và replicas

Ramp hợp lệ tăng từ **162.8 QPS** ở concurrency 1 lên **1,147.9 QPS** ở 8; lên 16 chỉ **1,252.0 QPS**, trong khi p99 tăng từ **18.73 ms** ở 8 lên **33.16 ms** ở 16. Đầu gối khoảng 8–16; sau 8, throughput gần bão hoà và p99 vượt 25 ms. Bỏ qua các dòng lỗi đầu tệp (QPS 0/NaN, errors bằng concurrency). Nguồn: `results/ramp.csv`, dòng hợp lệ `ts=17:04:23`–`17:05:43`; hình `results/ramp.png`.

Little: `L=X×R`, với R là mean latency theo giây. `162.8×0.00614≈1.00`; `1,147.9×0.00697≈8.00`; `1,252.0×0.01278≈16.00`, khớp gần `conc` (`results/ramp.csv`, cột `littles_L`). Với điểm 1,147.9 QPS/replica, p99 18.73 ms, cần tối thiểu `ceil(2,000/1,147.9)=2` replicas; chưa có headroom/failover và phải xác nhận lại khi có ghi đồng thời.

## Phần B — index và đánh đổi

### B1. Điểm tham số thấp nhất đạt recall ≥0.90

`--opt` để trống trong dòng kết quả được đo; `sweep.csv` không lưu đầy đủ chuỗi build option. Qdrant có lỗi ở tất cả các sweep (`errors=8`), nên không coi QPS của nó là so sánh hợp lệ.

| Engine | `--opt` | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | Không ghi | 99.6 | 371.1 | 886.8 | `ef_search=20` | 0.9031 | 1,906.6 |
| `pg-vchordrq` | Không ghi | 22.5 | 394.4 | 909.8 | `probes=10` | 0.9049 | 1,193.9 |
| `qd-int8` | Không ghi | 10.1 | 753.0 | 560.3 | `ef=32` | 0.9032 | 1,211.6* |

Nguồn: `results/sweep.csv`, các dòng/cột tương ứng; `results/pareto.png`. *Dòng Qdrant có `errors=8`, QPS không dùng để đánh giá sạch. VectorChord build **4.43×** nhanh hơn HNSW (99.6/22.5), nhưng ở điểm vừa qua recall 0.90 có QPS thấp hơn. Dung lượng/RAM gần nhau song các cấu hình không hoàn toàn tương đương. `pg-halfvec` không được đo; biểu diễn 16-bit có thể giảm xấp xỉ một nửa phần vector thô so với float32 và giảm byte đọc, nhưng tổng index/QPS cần benchmark riêng.

### B2. Lặp lại

Ba lượt `qd-int8, ef=32` ghi QPS **1,211.6 / 1,091.4 / 1,288.6**, recall đều 0.9032; biên độ 197.2, khoảng 16.5% trung bình 1,197.2. Tuy nhiên cả ba đều `errors=8` (`results/sweep.csv`, `ts=17:17:44`, `17:29:34`, `17:29:57`); đây không phải phép đo QPS sạch, nên không kết luận độ lặp lại hoặc so công bằng với Postgres. Cần đo lại sau khi xử lý lỗi để xác lập ngưỡng nhiễu.

### B3. PaySim

| Index/tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| Exact | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 18.533 |
| HNSW `ef=5` | 0.4762 | 0.5005 | 0.8639 | 0.9591 | 2.189 |
| HNSW `ef=10` | 0.9477 | 1.0000 | 0.8672 | 0.9744 | 2.740 |
| HNSW `ef=40` | 0.9604 | 1.0000 | 0.8760 | 0.9767 | 2.575 |
| HNSW `ef=100` | 0.9686 | 1.0000 | 0.8858 | 0.9793 | 2.596 |
| HNSW `m=4, ef=5` | 0.4101 | 0.5005 | 0.8321 | 0.9444 | 2.956 |
| HNSW `m=4, ef=40` | 0.7374 | 1.0000 | 0.8482 | 0.9652 | 2.603 |
| IVFFlat `probes=1` | 0.8747 | 0.9997 | 0.8891 | 0.9767 | 5.984 |
| IVFFlat `probes=2` | 0.9769 | 1.0000 | 0.8906 | 0.9790 | 2.633 |

Nguồn toàn bảng: `results/fraud.csv`, cột recall/fill/catch_at_fpr/roc_auc/p99_ms. Exact dùng lần mới nhất; lần exact trước có p99 32.689 ms.

- **B3a:** `ef=5` trả khoảng 5/10 kết quả (fill 0.5005) mà không exception. Theo dõi fill và tỷ lệ kết quả ít hơn k, không chỉ lỗi truy vấn.
- **B3b:** so exact, HNSW `ef=5` giảm recall 52.38 điểm %, catch giảm 2.76 điểm; `m=4, ef=5` giảm lần lượt 58.99 và 5.94 điểm %. `ef` nhỏ giới hạn ứng viên; `m` thấp làm đồ thị thưa. Mất hàng xóm không làm catch giảm tương ứng vì nhãn và trọng số hàng xóm khác nhau. SLO nghiệp vụ nên theo dõi cả recall lẫn catch@FPR.
- **B3c:** exact đạt p99 18.533 ms ở một lần, nhưng lần khác 32.689 ms. ANN mua headroom/khả năng mở rộng; ở 100M cần dùng ANN nhưng vẫn theo dõi catch, không chỉ recall. IVFFlat `probes=1` có recall 0.8747 nhưng catch 0.8891, gần exact 0.8915.
- **B3d:** không có phép đo theo tuần trong `results/`, nên không định lượng drift. Tài liệu ghi tỉ lệ gian lận PaySim trôi theo tuần (`docs/GUIDE.md`, mục 3). Insert lag ≤2 s đảm bảo độ tươi sự kiện, không đảm bảo phân phối/nhãn không drift; cần giám sát và cập nhật mô hình/index theo quy trình.

## Phần C — lọc theo chi nhánh và RLS

Bảng dùng lượt mới nhất trong `results/branch.csv` cho từng cặp. `foreign_rows=0` trong tất cả phép đo truy vấn này.

| Branch (share) | Mode | Fill | Recall | p99 ms | Plan |
|---|---|---:|---:|---:|---|
| 1 (9.78%) | post-filter | .389 | .3807 | 53.165 | HNSW |
| 1 | iterative-strict | 1 | .9527 | 6.566 | HNSW |
| 1 | iterative-relaxed | 1 | .9577 | 3.559 | HNSW |
| 1 | exact-btree | 1 | 1 | 15.080 | btree + sort |
| 1 | rls | .389 | .3807 | 14.988 | HNSW |
| 1 | rls-iterative | 1 | .9527 | 11.688 | HNSW |
| 1 | qdrant | 1 | 1 | 14.023 | filtered HNSW |
| 18 (1.04%) | post-filter | .047 | .0460 | 2.977 | HNSW |
| 18 | iterative-strict | 1 | .9463 | 16.889 | HNSW |
| 18 | iterative-relaxed | 1 | .9767 | 17.293 | HNSW |
| 18 | exact-btree | 1 | 1 | 5.163 | btree + sort |
| 18 | rls | .047 | .0460 | 10.751 | HNSW |
| 18 | rls-iterative | 1 | .9463 | 18.827 | HNSW |
| 18 | qdrant | 1 | 1 | 8.509 | payload exact |
| 95 (0.20%) | post-filter | 1 | 1 | 4.199 | btree + sort |
| 95 | iterative-strict | 1 | 1 | 3.483 | btree + sort |
| 95 | iterative-relaxed | 1 | 1 | 4.555 | btree + sort |
| 95 | exact-btree | 1 | 1 | 3.445 | btree + sort |
| 95 | rls | 1 | 1 | 10.423 | btree + sort |
| 95 | rls-iterative | 1 | 1 | 9.733 | btree + sort |
| 95 | qdrant | 1 | 1 | 5.328 | payload exact |

Nguồn: `results/branch.csv`, lượt `ts=21:36:35`–`21:37:10`, `k=10`, `ef=40`; branch 1/18/95 tương ứng khoảng 10%/1%/0.2%. p99 của 300 query dao động đáng kể giữa hai lượt.

- **C1:** `40×9.78%=3.91` ứng viên dự kiến ở branch 1, đo fill 0.389 (~3.89/10); `40×1.04%=0.416` ở branch 18, đo fill 0.047 (~0.47/10). Không có foreign row trong mẫu không chứng minh request luôn lọc đúng; RLS có thể fail-closed và trả quá ít kết quả, hoặc bị bypass ở pool/view/hàm/role.
- **C2–C3:** exact-btree p99 ở branch nhỏ nhất là 3.445 ms; ở branch 18 là 5.163 ms; ở branch 1 là 15.080 ms. Chọn exact khi tập branch nhỏ, iterative ANN khi branch lớn, với ngưỡng xác định bằng benchmark. Ở branch 1 strict/relaxed lần lượt recall .9527/.9577, p99 6.566/3.559 ms; ở branch 18 recall .9463/.9767, p99 16.889/17.293 ms. Relaxed đổi thứ tự nghiêm ngặt lấy hiệu năng; phải materialize rồi sắp xếp ngoài theo khoảng cách để kết quả cuối cùng đúng thứ tự.
- **C4 — leak probes:** `pass=true` xác nhận probe chạy đúng kỳ vọng, kể cả probe chủ ý phơi lỗ hổng.

| Probe | Thấy | Foreign | Diễn giải / kiểm soát |
|---|---:|---:|---|
| Analyst + `SET LOCAL` | 1,864 | 0 | An toàn |
| Quên branch | 0 | 0 | Fail-closed |
| Pool giữ session state | 17,605 | 17,605 | Rò; dùng transaction/`SET LOCAL`, test tái sử dụng connection |
| View owner, invoker=false | 180,000 | 178,136 | Rò; `security_invoker=true`, CI query bằng analyst |
| View invoker=true | 1,864 | 0 | Đã sửa |
| `SECURITY DEFINER` top-k | 10 | 8 | Rò; invoker, thu hồi quyền, CI test branch khác |
| `SECURITY INVOKER` top-k | 2 | 0 | Đã sửa; policy có thể trả ít hơn k |
| Role `BYPASSRLS` (ETL) | 180,000 | 178,136 | Bypass có chủ đích; cấm khỏi app, giới hạn/audit quyền |

Nguồn: `results/leak-20261207-173719.json`. Role ứng dụng phải là NOBYPASSRLS; CI cần kiểm tra cả quyền truy vấn object và role thực tế.

- **C5:** Qdrant branch 1 dùng filtered HNSW (xấp xỉ); branch 18 và 95 dùng payload-index exact vì tập lọc dưới `full_scan_threshold`. Filter `branch_id` phải được gắn từ identity đã xác thực ở gateway/service, không lấy nguyên từ client; collection/credential riêng là lựa chọn khác. Đổi lại có thêm service và vận hành quyền, backup, log, đồng bộ. Nguồn: `results/branch.csv`, các dòng Qdrant; `docs/GUIDE.md`, mục 2.3.

## Phần D — cuộc đua giờ cao điểm

Race chính thức mới nhất là `pg-hnsw`, `ef_search=40`, team `2a202603406` (`results/race-attempts.csv`, `results/race-2a202603406-pg-hnsw-20261207-220405.json`):

| QPS | p99 ms | Recall | Ghosts | Insert lag p99 s | Erasure lag p99 s | Write ratio | Errors | SLO / score |
|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1,155.2 | 35.86 | .9545 | 0 | 44.456 | 44.558 | .512 | 4 | Trượt / 0 |

Đạt recall và 0 ghost, nhưng trượt p99 ≤25 ms, insert lag ≤2 s, write ratio ≥.95 và lỗi=0. Leaderboard ghi `slo_met=False`, `score=0` (`results/leaderboard.csv`). QPS race không được tính điểm.

Churn là rehearsal riêng, không thay thế race: lượt mới nhất trước race dùng `ef_search=40`, QPS 1,119.7, p99 17.02 ms, recall .9556, ghost 0, insert/erase lag p99 .204/.175 s (`results/churn-pg-hnsw-20261207-214735.json`). Kết quả này đạt các ngưỡng được đo trong rehearsal, nhưng race với conc=16 và tải ghi/xoá chính thức trượt; không trộn hai workload.

Năm lý do lựa chọn/hướng xử lý:
1. Ramp bão hoà sau conc=8; ở conc=16 p99 33.16 ms (`results/ramp.csv`), nên thêm headroom/replica thay vì tăng concurrency.
2. `pg-hnsw ef_search=20` đạt recall .9031, QPS 1,906.6 trên sweep sạch; tăng ef tăng recall nhưng giảm QPS (`results/sweep.csv`).
3. PaySim HNSW `ef=100` catch .8858, gần exact .8915 nhưng không bằng; cần đặt ngưỡng nghiệp vụ cho catch (`results/fraud.csv`).
4. Branch 18 post-filter chỉ fill .047; iterative-relaxed đạt fill 1 và recall .9767 (`results/branch.csv`).
5. Race `ef=40` đạt recall và không ghost nhưng p99/freshness/write/errors cùng trượt (`race-*.json`); chưa thể đề xuất production-ready chỉ từ QPS.

## Phần E — memo cho hội đồng rủi ro

**Khuyến nghị:** tiếp tục với Postgres hiện có, chưa đưa cấu hình đo được vào production. Race `pg-hnsw ef_search=40` có recall .9545 và 0 ghost nhưng p99 35.86 ms, insert lag 44.456 s, write ratio .512, 4 lỗi; do đó không đạt SLO. Trên Cohere sweep, HNSW `ef_search=20` đạt recall .9031/QPS 1,906.6 ở conc=8; đây không phải kết quả race. PaySim `ef_search=100` catch@1% .8858. Branch 1 post-filter chỉ fill .389, còn iterative-relaxed fill 1.0/recall .9577; cần bật iterative filtering hoặc exact theo kích thước chi nhánh. (`results/leaderboard.csv`, race JSON, `sweep.csv`, `fraud.csv`, `branch.csv`.)

Giữ RLS `FORCE`, role ứng dụng NOBYPASSRLS, fail-closed và `SET LOCAL`; đã phát hiện rò qua pool, view owner, `SECURITY DEFINER`, BYPASSRLS (`results/leak-20261207-173719.json`). Kiểm soát quyền và CI regression cho từng đường; Qdrant cần filter branch từ identity tin cậy và tạo payload index.

Theo ghi chú `docs/LEGAL_NOTES.md`, dữ liệu thẻ/giao dịch là dữ liệu nhạy cảm (NĐ 356/2025 Điều 4 khoản 1 điểm k); quyền xoá/ngoại lệ ở Luật 91/2025 Điều 14, biện pháp an toàn ở khoản 3; thời hạn NĐ 356 Điều 5 khoản 4. Churn mới nhất đo erasure p99 .175 s và 0 ghost, nhưng không chứng minh đã xoá khỏi backup/WAL/thiết bị. `VACUUM` dọn dead tuples, không tự chứng minh ghi đè vật lý an toàn. Xoá theo `customer_id`/lineage; nếu luật buộc giữ hồ sơ thì cách ly khỏi vector serving và ghi căn cứ.

Đánh giá cấp hệ thống theo TT 09/2020 Điều 5; giao dịch là thông tin cá nhân theo Điều 4 khoản 3; nếu phân loại là thông tin bí mật thì bảo vệ/mã hoá khi lưu theo Điều 8 khoản 3. Áp dụng backup/khôi phục Điều 22, log Điều 26, tài khoản dịch vụ và quyền tối thiểu Điều 28/30. Ghi chú pháp lý chưa xác minh văn bản sửa đổi sau 2020; xác minh trước phê duyệt. Thêm Qdrant cần đánh giá/kiểm thử riêng về phân quyền, mã hoá, backup, restore, log và vận hành. Rollback bằng feature flag về index/đường truy vấn cũ, giữ dữ liệu nguồn; thời gian rollback chưa được đo.

Giới hạn: PaySim mô phỏng; Cohere 100K là proxy văn bản; closed-loop đánh giá thấp đuôi so với open-loop; dữ liệu 100K nằm gọn trong RAM. Race có lỗi đo/không đạt SLO; chưa có số halfvec hay drift theo tuần.

## Ghi chú dùng AI

AI được dùng để đọc và diễn giải output có sẵn, tính các tỷ lệ/so sánh, góp ý và biên tập báo cáo; trong quá trình làm lab. Ở lần cập nhật này AI chỉ đọc các tệp kết quả. Tôi đối chiếu số race với JSON/leaderboard, các bảng với CSV và cách trình bày với `RULES.md`; tôi chịu trách nhiệm kiểm chứng kết quả và nội dung nộp.
