# Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

**Trương Đức Phát - MSSV / team: 2A202603757. Ngày đo: 07/12/2026 (UTC+7).**

**Môi trường chính:** Ubuntu 24.04.5/WSL2, Python 3.12.3 trên Windows 11 Pro build 26100; i5-1245U, 10 lõi/12 luồng, RAM OS nhận 15,69 GiB. Cùng hai container gốc, compose.yaml: PG ghim 0-3, Qdrant 4-7, mỗi engine 3 GiB; Docker 12 vCPU/7,60 GiB. Gói đúng requirements.txt; container ngoài lab đã dừng. Client Linux chạy mã gốc từ repo; Docker CLI Windows chỉ được dùng qua interop để lấy thống kê. Không sửa frozen/RACE.

Số liệu chính: sweep dòng 34-57, ramp 12-18, fraud 26-51, branch 44-85. Các lượt Windows và tuning cũ giữ nguyên để đối chứng; không gộp chúng thành một điều kiện đo. Khác biệt giữa pha còn có cache, thứ tự chạy và graph ngẫu nhiên, không quy toàn bộ cho OS. Con số đo dẫn CSV/JSON; công thức và dự toán được phân biệt. [Pareto](../results/pareto.png) và [ramp](../results/ramp.png) chứa toàn bộ lịch sử; bảng dưới chọn cùng bộ Linux.

CP0: [bank-prepare.json](../results/bank-prepare.json) lưu nguyên stdout của lab.py bank-prepare. Tỉ lệ fraud PaySim/sinh là 0,00296/0,00297; KS log-amount hợp lệ 0,0053, fraud 0,0324 (branch.fidelity). Cohere là proxy độ khó, không phải giao dịch thật; checksum và bước prepare đã được kiểm tra trước khi đo.

## Phần A: ngân sách SLO

**A1.** Dự toán thiết kế, chưa phải số đo toàn luồng:

| Bước | ms | Lý do |
|---|---:|---|
| Mạng / gateway hai chiều | 20 | Truyền request/response |
| Kiểm tra, tạo feature trước giao dịch | 10 | Không rò thông tin tương lai |
| Rule engine | 15 | Chính sách |
| Tra vector | 25 | SLO p99 của thành phần |
| Tính điểm / quyết định | 15 | Kết hợp model và hàng xóm |
| Log/audit | 5 | Ghi sự kiện |
| Dự phòng | 10 | Dao động, hàng đợi |
| **Tổng** | **100** | **Giả định ngân sách** |

p99 bảo vệ phần đuôi mà trung bình che khuất. Percentile các bước không cộng trực tiếp; cần trace đầu cuối để xác nhận p99 toàn luồng≤100 ms.

**A2.** Exact PaySim có p50 **9,271 ms**, p99 **17,715 ms**, uses_index=False ([fraud.csv](../results/fraud.csv):26). Với khoảng 70K dòng×10 chiều, một client, exact hiện vừa 25 ms; chưa cần ANN chỉ vì latency ở điểm này. Ngoại suy tuyến tính N25≈70K×25/17,715≈98,8K dòng chỉ là giả thuyết; cache, chiều vector và tải đồng thời có thể đổi ngưỡng. Windows trước đó p99 44,125 ms (dòng2), nên kết luận không được tách khỏi môi trường.

**A3.** HNSW ef40: tăng4→8 client chỉ tăng QPS1881,7→2164,7; 8→16 gần như bão hòa (2164,7→2171,1) nhưng p99 8,05→16,94 ms; ở 32 client p99 50,14 ms ([ramp.csv](../results/ramp.csv):14-17). Little dùng mean: 2164,7×3,70/1000≈8,009; 2171,1×7,37/1000≈16,001. Lý thuyết ceil(2000/2171,1)=1 replica đọc thuần; biên chỉ khoảng7,9%. Đề xuất **2 replica để có dự phòng**, chưa phải bảo đảm production: open loop, lỗi replica và ghi/xóa chưa nằm trong ramp. Lượt race có ghi/xóa ở D phải được xét riêng.

## Phần B: index và đánh đổi

**B1.** Cùng 8 client, 8 s/điểm; knob nhỏ nhất đã đo đạt recall≥0,90:

| Engine | opt | Build s | Dung lượng MB | RAM MB | Knob | Recall | QPS | Dòng |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | m=16,ef_construction=64 | 58,6 | 371,1 | 977,5 | ef_search=20 | 0,9051 | 2897,4 | 35 |
| pg-vchordrq | lists=300,build_threads=4 | 10,4 | 394,4 | 988,4 | probes=10 | 0,9025 | 1906,0 | 46 |
| qd-int8 | m=16,ef_construct=64 | 11,1 | 1093,0 | 696,4 | ef=32 | 0,9074 | 2075,4 | 51 |

Nguồn: [sweep.csv](../results/sweep.csv). PG ghi kích thước index; Qdrant dùng du trên collection items, gồm các thành phần storage, không tương đương index PG. RAM là snapshot container có cache. VectorChord build nhanh hơn58,6/10,4≈5,63 lần trong lượt này, đổi lại QPS thấp hơn tại điểm đầu đạt0,90 (recall hai điểm khác nhau). Tăng probes/ef_search mua recall bằng thêm công việc; không coi chênh QPS nhỏ là kết luận chắc chắn.

Halfvec đã đo ở pha Windows: index185,6 so với float32 371,1 MB, giảm khoảng50,0% (sweep 27/3). Chỉ expression index dùng float16; bảng gốc còn float32. Cache/băng thông có thể giúp QPS, nhưng không suy RAM hay toàn store giảm một nửa, và không so tốc độ chéo pha như thí nghiệm kiểm soát.

**B2.** Ba lượt liên tiếp cùng index mới m16/efc64, ef40: QPS **2081,2 / 2121,2 / 2112,0**, recall đều0,9534, errors=0 (sweep 55,56,57). Mean2104,80, range40,0 QPS (1,90%); sample SD20,95, CV1,00%. p99 8,57 / 8,59 / 8,27 ms. Chưa xem chênh dưới khoảng40,0 QPS là bằng chứng đủ mạnh; n=3 không tạo ngưỡng ý nghĩa thống kê chung. Bộ cũ 40-42 có khoảng ngắt dài trong timestamp, vẫn giữ nguyên nhưng không gộp vào spread liên tục. Recall cố định trên cùng graph không đo biến động qua build.

**B3.** PaySim k10; HNSW là mean hai build, p99=min-max (không phải CI). Exact/IVF một lượt. [fraud.csv](../results/fraud.csv):

| Index / tham số | Recall | Fill | Catch@1% | AUC | p99 ms | Dòng |
|---|---:|---:|---:|---:|---:|---|
| Exact | 1,00000 | 1,00000 | 0,89150 | 0,97960 | 17,715-17,715 | 26 |
| HNSW m16/efc64, ef5 | 0,48245 | 0,50060 | 0,87605 | 0,96660 | 0,863-0,954 | 27,32 |
| HNSW m16/efc64, ef100 | 0,97075 | 1,00000 | 0,88965 | 0,97925 | 1,388-1,831 | 31,36 |
| HNSW m4/efc16, ef5 | 0,41480 | 0,50025 | 0,79685 | 0,92720 | 0,608-0,613 | 37,41 |
| HNSW m4/efc16, ef40 | 0,81565 | 1,00000 | 0,83870 | 0,95360 | 1,199-1,543 | 40,44 |
| IVF lists265, probes1 | 0,87590 | 0,99930 | 0,89480 | 0,97830 | 0,713-0,713 | 45 |
| IVF lists265, probes4 | 0,99810 | 1,00000 | 0,89110 | 0,97950 | 1,831-1,831 | 47 |
| IVF lists265, probes32 | 1,00000 | 1,00000 | 0,89150 | 0,97960 | 5,766-5,766 | 49 |
| PaySim HNSW m16/efc64, ef64 (proxy Qdrant) | 0,96965 | 1,00000 | 0,88590 | 0,97940 | 0,761-0,904 | 50,51 |

**B3a.** ef5 chỉ thu khoảng nửa k; IVF probes1 cũng thiếu nhẹ. Lệnh hoàn tất không cần exception. Production phải đo returned_count/k, tỷ lệ thiếu/rỗng theo tenant/cấu hình, không chỉ đếm lỗi.

**B3b.** So exact, m16/ef5 giảm recall 51,755 điểm phần trăm, catch chỉ giảm1,545 điểm; m4/ef5 giảm tương ứng58,520 và9,465 điểm. Catch hai build m16: 0,8743-0,8778; m4: 0,7901-0,8036. Trong mẫu Linux, khác biệt lớn hơn spread nội bộ; vẫn chưa suy nhân quả riêng m vì ef_construction cũng đổi, và chỉ có hai graph. Recall đếm hàng xóm; điểm fraud dùng nhãn với trọng số nghịch khoảng cách. Mất hàng xóm xa/cùng nhãn có thể ít đổi điểm, mất hàng xóm gần có thể đổi mạnh. Giữ cả recall và catch@FPR, kèm fill/latency; không đồng nhất chúng.

**B3c.** Exact đã vừa ngân sách tại một client; ANN có thể mua thêm công suất/biên latency nhưng phải kiểm nghiệp vụ. IVF probes32 giữ recall/catch/AUC như exact, p99 5,766 ms (dòng49), chưa phải kiểm dưới ghi/xóa. Ngoại suy exact lên100 triệu: 17,715×100M/70K≈25,3 s chỉ cho bậc độ lớn; không dự báo qua các ngưỡng RAM/cache.

**B3d.** GUIDE mô tả drift gian lận theo tuần. Recall cao trên bộ nhớ già không bảo đảm catch với kiểu mới; freshness2 s giúp đưa ca xác nhận vào sớm, không tự sửa drift. Cần backtest theo thời gian và theo dõi catch@FPR khi có nhãn. Insert Cohere cùng phân phối gốc nên lab không định lượng mức giảm catch do drift. Hàng ef64 cuối là **proxy PaySim float32/L2**, không phải phép đo nghiệp vụ của int8 Qdrant/cosine.

## Phần C: lọc theo chi nhánh và RLS

[branch.csv](../results/branch.csv):44-85, hai lượt cùng graph/query. Mỗi ô: **fill/recall; p99 min-max ms; plan**. CN1/CN18/CN95 là branch 1/18/95, tỷ lệ9,78%/1,04%/0,20%. H=HNSW, B=btree+sort, QH=filtered HNSW, QE=payload scan exact. Mọi ô foreign_rows=0.

| Mode | CN1 | CN18 | CN95 |
|---|---|---|---|
| post-filter | 0,391/0,3710; 1,075-7,112; H | 0,045/0,0447; 1,060-2,085; H | 1,000/1,0000; 1,478-1,585; B |
| iterative-strict | 1,000/0,9173; 8,568-8,805; H | 1,000/0,9083; 16,966-23,384; H | 1,000/1,0000; 0,909-1,205; B |
| iterative-relaxed | 1,000/0,9303; 1,511-3,864; H | 1,000/0,9587; 5,238-6,439; H | 1,000/1,0000; 0,845-2,137; B |
| exact-btree | 1,000/1,0000; 9,224-11,117; B | 1,000/1,0000; 2,160-2,332; B | 1,000/1,0000; 0,872-1,707; B |
| rls | 0,391/0,3710; 2,020-6,192; H | 0,045/0,0447; 2,059-4,494; H | 1,000/1,0000; 3,782-4,008; B |
| rls-iterative | 1,000/0,9173; 6,769-7,639; H | 1,000/0,9083; 22,559-24,542; H | 1,000/1,0000; 2,603-4,535; B |
| qdrant | 1,000/1,0000; 2,051-3,890; QH | 1,000/1,0000; 1,737-3,002; QE | 1,000/1,0000; 1,923-3,912; QE |

**C1.** Khi HNSW tìm ứng viên trước rồi mới lọc theo nhánh, có thể lấy `ef=40` để ước lượng số ứng viên. Giả sử tỷ lệ của nhánh trong nhóm ứng viên gần bằng tỷ lệ trong bảng, fill cho top 10 xấp xỉ `min(10, 40 × share) / 10`. Với nhánh 18 chiếm 1,04%, phép tính cho `40 × 0,0104 = 0,416` hàng đúng nhánh trên mỗi truy vấn, tức fill khoảng 0,0416. Cả hai lượt đo đều cho fill 0,045, tương đương trung bình 0,45 hàng đúng nhánh trong 10 hàng yêu cầu. RLS dùng cùng đường HNSW và cho cùng mức fill. `foreign_rows=0` cho thấy kết quả trả về đúng nhánh, còn recall 0,0447 cho thấy phần lớn hàng đúng trong top 10 bị bỏ sót. Xem các dòng 51, 55, 72 và 76 trong [branch.csv](../results/branch.csv).

Áp dụng cùng phép tính cho nhánh 1 cho fill ước lượng 0,3912, gần với mức 0,391 đo được. Với nhánh 95, phép tính trên sẽ cho 0,008 nếu dùng HNSW. Planner thực tế dùng B-tree để lọc 358 điểm rồi tính và sắp xếp khoảng cách chính xác, nên fill và recall đều bằng 1. Xem các dòng 44, 58, 65 và 79 trong [branch.csv](../results/branch.csv).

**C2.** Exact-btree ở branch 18 p99 2,160-2,332 ms; branch 1 9,224-11,117 ms, đều dưới 25 trong thí nghiệm. Đề xuất exact-first với tập lọc nhỏ; khi lớn hơn, đo lại ANN iterative/partition theo matched-count và SLO. Đường exact-btree này chạy superuser; không suy latency/độ an toàn của ứng dụng có RLS chỉ từ nó.

**C3.** Ở hai nhánh HNSW, relaxed đủ fill và có p99 thấp hơn strict trong cả hai lượt; hệ số không cố định và thứ tự chạy/cache có thể ảnh hưởng. Phải sắp xếp ngoài CTE MATERIALIZED bằng ORDER BY d+0; thiếu nó làm thứ tự top-k sai. Nhánh95 đều btree nên không dùng để suy strict/relaxed. Thời gian RLS còn gồm transaction, SET LOCAL ROLE và set_config, không chỉ CPU policy.

**C4.** [leak-20261207-205303.json](../results/leak-20261207-205303.json), probe1-8:

| Probe | Visible | Foreign |
|---|---:|---:|
| Analyst + SET LOCAL | 1864 | 0 |
| Analyst thiếu branch | 0 | 0 |
| Pool giữ SET session | 17605 | 17605 |
| View owner superuser | 180000 | 178136 |
| View security_invoker | 1864 | 0 |
| SECURITY DEFINER top-k | 10 | 8 |
| SECURITY INVOKER top-k | 2 | 0 |
| etl_job BYPASSRLS | 180000 | 178136 |

pass=true nghĩa khớp hành vi dự kiến, gồm lỗ hổng cố ý; không phải cả8 đường đều bảo mật. Sửa và CI:

- **Pool:** SET LOCAL từng request từ danh tính tin cậy; rollback transaction dở dang và reset context khi trả pool. CI pool-size1: A→B→thiếu branch trên connection bẩn; đúng tập A/B, thiếu context trả0/từ chối.
- **View:** security_invoker=true, app role thường; CI query bằng analyst A, kiểm ID/count fixture và metadata invoker.
- **Hàm:** SECURITY INVOKER, hạn chế EXECUTE/owner; CI query gần B bằng A, kiểm không foreign và đủ k khi fixture đủ; prosecdef=false.
- **BYPASSRLS:** app NOSUPERUSER NOBYPASSRLS, ETL riêng/allowlist audit; CI kiểm flags/membership và app không SET ROLE etl_job được.

FORCE RLS không chặn superuser/BYPASSRLS. INVOKER trả2/10 minh họa an toàn quyền chưa sửa underfill; không cho người dùng tùy ý đặt app.branch_id/SQL.

**C5.** Qdrant:17.605 điểm dùng filtered HNSW;1.864/358 dùng exact. full_scan_threshold100 KiB ≈100×1024/(10×4)=2.560 vector (txstore.py). Recall1 không biến đường ANN thành exact; plan Qdrant do lab suy từ count/config, không phải EXPLAIN server. Gateway phải tự gắn branch từ danh tính xác thực, chặn raw API/truy cập trực tiếp; CI kiểm thiếu/giả branch. Cái giá là auth/policy, HA và latency cần đo thêm.

## Phần D: cuộc đua giờ cao điểm

**Cấu hình nộp:** team 2A202603757; qd-int8; opt=m=16,ef_construct=64; set=ef=64. Rescore/oversampling dùng mặc định mã frozen. Dùng **1/3 lượt race**, không sử dụng mã khác.

Nguồn: [leaderboard.csv](../results/leaderboard.csv):2 và [race-2A202603757-qd-int8-20261207-205817.json](../results/race-2A202603757-qd-int8-20261207-205817.json). JSON checks: cả6 true; score **1723,7 QPS**.

| Điều kiện | Đo được | Ngưỡng |
|---|---:|---:|
| Recall@10 tập sống | 0,9525 | ≥0,90 |
| p99 toàn lượt | 21,08 ms | ≤25 ms |
| Insert lag p99 | 0,106 s | ≤2 s |
| Ghost / lỗi | 0 / 0 | 0 / 0 |
| Write ratio | 0,995833 | ≥0,95 |

Erasure lag p99 **0,095 s**; insert 2995/3000, xóa 239/240 khách. Ratio=min(hai tỷ lệ), không thay thế được freshness. Thứ hạng lớp lấy từ lượt giảng viên replay, không suy từ leaderboard một người.

Năm lý do:

1. Với cùng index Qdrant int8 và 8 client, `ef=32` đạt recall 0,9074, cao hơn ngưỡng 0,90 đúng 0,74 điểm phần trăm. `ef=64` đạt 0,9546, cao hơn ngưỡng 5,46 điểm phần trăm. Đây là lý do ưu tiên `ef=64` dù QPS đo được giảm từ 2.075,4 xuống 2.048,8, khoảng 1,3%. Xem dòng 51–52 trong [sweep.csv](../results/sweep.csv).
2. Lượt diễn tập `ef=64` với 16 client và tải đọc, chèn, xóa đạt recall 0,9558, p99 21,21 ms và insert lag p99 0,112 s. Kết quả này cho thấy cấu hình đã chọn đạt các ngưỡng đó dưới tải của lượt diễn tập. Dữ liệu `ef=32` chỉ có ở phép đo đọc, nên hiệu năng của nó dưới tải đọc, chèn, xóa vẫn chưa được xác định. Xem [kết quả diễn tập](../results/churn-qd-int8-20261207-205704.json).
3. RAM snapshot696,4 MB (sweep 52), race831,9 MB còn trong3 GiB; đổi lại giữ vector gốc để rescore và thêm một hệ thống vận hành.
4. C nhánh khoảng1% post-filter fill0,045 nhưng Qdrant fill1/foreign0; vì vậy race không lọc không thay được hợp đồng tenant-filter.
5. B3 m4/ef5 catch trung bình0,7969 khác m16/ef5 0,8760; recall race0,9525 không chứng nhận catch, cần kiểm nghiệp vụ riêng.

## Phần E: memo kiến trúc cho hội đồng rủi ro

Đề xuất pilot Qdrant phục vụ vector, Postgres giữ lineage/outbox; chưa phê duyệt production. Race: 1723,7 QPS, p99 21,08 ms, recall 0,9525; branch khoảng1% có fill=1, foreign=0 (C). Catch PaySim HNSW ef64 trung bình 0,8859 là proxy, chưa chứng nhận int8 Qdrant. Gateway lấy branch từ danh tính tin cậy, tự chèn filter và chặn raw API; phải kiểm thử cả auth/filter dưới tải, vì race không đo đường này.

Giả định vector còn liên kết khách hàng: bảo vệ dữ liệu nhạy cảm theo NĐ 356 Điều4(1)(k),(2). Xóa mọi vector theo customer_id/lineage, vô hiệu cache, duy trì tombstone khi phục hồi. Erasure lag p99 0,095 s chỉ đo lịch xóa đến ACK, không gồm quy trình xác minh/pháp lý. NĐ 356 Điều5(4): phản hồi 2 ngày làm việc, thực hiện 20 ngày (30 ngày nếu cần bên xử lý/thứ ba), gia hạn một lần tối đa 20 ngày có lý do; nút thắt tổng thể có thể ở quy trình. Luật 91 Điều14(3) yêu cầu xóa an toàn: zero ghost/VACUUM/optimizer chưa chứng minh sạch đĩa, WAL và backup. Chỉ giữ lại khi pháp chế xác nhận căn cứ Điều14,19; thông báo khi không thể xóa và cách ly khỏi ANN serving. [Luật 91](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/7/91qh.signed.pdf), [NĐ 356](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf).

Đề xuất bảo vệ tối thiểu tương đương cấp 3; cấp chính thức phải thẩm định theo Điều5 TT 09, xét24/7, ngưỡng 10 triệu khách và thành phần cấp cao nhất. Chọn chính sách hạn chế tiếp cận và mã hóa khi lưu/truyền (Điều4,8(3)). Với cấp≥3: backup trong 24 giờ, đưa bản sao ra ngoài khu vực nguồn ngày làm việc tiếp theo, thử phục hồi hằng năm (Điều22); log tập trung ≥3 tháng, backup ≥1 năm (Điều26); tài khoản dịch vụ có người quản lý, quản trị được duyệt/giám sát/giới hạn thời gian qua máy trung gian (Điều28). Qdrant riêng làm tăng phạm vi kiểm soát. [TT 09](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm).

Rollback đề xuất: giữ generation cũ, replay insert và tombstone trước đổi feature flag; mục tiêu≤1 phút chưa diễn tập (TT 09 Điều41). TT 09 hết hiệu lực một phần; Điều25 bị TT 50 Điều22(6) bãi bỏ từ 01/01/2025; chưa kiểm hết mọi sửa đổi, phải rà soát trước production. [TT 50](https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2024/10/43225/52827-1-20241279-128050-2024-tt-nhnn.pdf). Giới hạn: PaySim mô phỏng, Cohere là proxy, closed loop có coordinated omission, 100K nằm trong RAM; chưa đo CDC, drift, xóa vật lý hay filtered-load.

## Ghi chú dùng AI

OpenAI Codex được dùng theo yêu cầu người nộp để thiết lập, chạy thí nghiệm, phân tích, chọn cấu hình và soạn báo cáo; không trình bày như thao tác tự thực hiện của học viên. Kiểm chứng bằng checksum, import/port smoke, planner, đối chiếu CSV/JSON và labkit. Không dùng số tham chiếu giảng viên hoặc sửa kết quả bằng tay.
