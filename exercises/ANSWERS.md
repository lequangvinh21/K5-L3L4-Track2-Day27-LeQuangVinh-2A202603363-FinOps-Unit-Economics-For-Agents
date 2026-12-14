# Bài làm Ngày 27 · FinOps

Họ tên: LeQuangVinh

Mã sinh viên: 2A202603363

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Chạy file: cấu hình B (Haiku) rẻ hơn A (Sonnet) bao nhiêu lần **per call**, và đắt hơn bao nhiêu lần **per resolved ticket**? Term nào chiếm phần lớn cost của B?

   Với 3.000 token vào và 400 token ra, B tốn **0,0005 USD/call**, bằng 1/20 của A (0,0100 USD). Trên 100 ticket, chi phí A là 3,00 USD tiền model + 0,20 USD tiền tool + 12,00 USD chuyển người. B tương ứng là 0,20 + 0,20 + 45,00 USD. Chia toàn bộ chi phí cho số ticket agent giải quyết được, A đạt 15,20 / 92 = **0,1652 USD**, B đạt 45,40 / 70 = **0,6486 USD**, gấp **3,93 lần** A. Riêng chuyển người chiếm 45 / 45,40 = 99,12% chi phí B. Xem [cost ledger](evidence/cost_ledger.txt).

2. Chi phí escalation $1.50/ticket là giả định. Với giá trị nào thì A và B có cost per resolved ticket bằng nhau?

   Gọi h là chi phí một lần chuyển người, tính bằng USD. Giữ nguyên số call và tỷ lệ giải quyết, hai phương án hòa vốn khi (3,20 + 8h) / 92 = (0,40 + 30h) / 70. Giải ra **h ≈ 0,08509 USD/lần**. Dưới mức này B rẻ hơn, trên mức này A rẻ hơn.

3. Vì sao đo theo "requests served" hay "per token" có thể đánh lừa đội vận hành?

   Mỗi lần thử lại đều tăng số request, dù khách vẫn chờ xử lý. B thực hiện 400 call và giải quyết 70 ticket, còn A thực hiện 300 call và giải quyết 92 ticket. Đơn giá token cũng bỏ qua tool và nhân công. Cần cộng cả chi phí của ticket thất bại vào tử số. Nếu agent không giải quyết được ticket nào, chi phí trên một kết quả là vô hạn theo quy ước của bài.

## Bài 2 · Visibility & attribution

1. Nếu CFO hỏi "tenant nào tốn nhất tháng này?", report của bạn trả lời gì? Phần `(untagged)` ảnh hưởng thế nào tới câu trả lời?

   Trong 10 log prod ngày 01/12/2026, **acme** đứng đầu với 0,1320 USD (40,8%), tiếp đến là lawfirm 0,1160 USD và startup_x 0,04875 USD. Khoản chưa gán tenant 0,0270 USD (8,3%) đủ đảo thứ hạng nếu thuộc lawfirm, khi đó lawfirm đạt 0,1430 USD. Mẫu này chỉ phản ánh một ngày. Cả hai bảng [showback](showback.md) đều cộng được 0,32375 USD trước khi định dạng 4 chữ số thập phân. Tổng 12 log là 0,48075 USD, trừ dev 0,150 và staging 0,007. Theo feature, summary đứng đầu với 0,1290 USD.

2. Đề xuất một luật ở gateway để `untagged_share` về 0 mà không chặn nhầm request hợp lệ.

   Gateway tự lấy `user_id` từ phiên đã xác thực hoặc định danh dịch vụ, `feature` từ route đã đăng ký, `model` từ quyết định routing. Chuẩn hóa và kiểm tra cả ba trước mỗi call, kể cả retry. Nếu nguồn tin cậy vẫn thiếu dữ liệu, đưa request vào hàng chờ để bổ sung trước khi phát sinh phí. Trong mẫu, req-007 thiếu user_id và req-008 thiếu feature, nên phần spend thiếu tag bắt buộc là (0,00075 + 0,018) / 0,32375 = **5,79%**. Req-012 thiếu tenant nhưng đủ ba tag bắt buộc.

3. Bạn sẽ bắt đầu bằng showback hay chargeback cho các tenant này? Nêu một rủi ro của lựa chọn đó.

   Bắt đầu bằng **showback** để từng tenant đối soát với gateway, nhất là khoản 0,0270 USD chưa rõ chủ. Rủi ro là đội sử dụng chưa chịu trách nhiệm ngân sách nên chậm tối ưu. Gắn chủ sở hữu và cảnh báo theo ngân sách, sau đó chuyển sang chargeback khi các bên đã xác nhận số liệu và quy tắc phân bổ.

## Bài 3 · Routing & cascade theo Pareto

1. Ngưỡng nào được chọn với gate 90%? Nó tiết kiệm bao nhiêu % cost per resolved ticket so với gọi thẳng Sonnet?

   Với 1.000 ticket, seed 42 và phí chuyển người bằng 0, ngưỡng **0,6** chuyển 174 ticket lên Sonnet và giải quyết 905 ticket. Chi phí là 1,8048437 / 905 ≈ **0,001994 USD/ticket**, tiết kiệm **75,64%** so với Sonnet (8,046994 / 983 ≈ 0,008186 USD/ticket). Tính tỷ lệ tiết kiệm bằng 1 trừ tỷ số hai chi phí chưa làm tròn. Ngưỡng 0,5 chỉ đạt 87,4%. Trong [11 ngưỡng](pareto.csv), cả 11 đều thuộc [biên Pareto của cascade](pareto.svg) vì không có điểm nào vừa rẻ hơn vừa đạt chất lượng bằng hoặc cao hơn, hoặc cùng giá mà tốt hơn. Các ngưỡng 0,0–0,3 trùng nhau nên có 8 điểm phân biệt.

2. Chạy lại với `human_cost_usd=1.5`. Ngưỡng tối ưu thay đổi thế nào, và vì sao?

   Chạy lại cùng dãy ngưỡng với `human_cost_usd=1.5`, lựa chọn trong nhóm cascade tăng lên **1,0** (0,034536 USD/ticket). Số lần chuyển người giảm từ 95 ở ngưỡng 0,6 xuống 17, tiết kiệm 117 USD tiền nhân công. Ở 0,6 tổng chi phí trên một ticket giải quyết được tăng lên 0,159453 USD. Nếu được chọn cả baseline thì Sonnet trực tiếp rẻ hơn mọi cascade, ở mức **0,034127 USD/ticket**.

3. Ở ngưỡng nào cascade đắt hơn gọi thẳng Sonnet? Giải thích bằng cơ chế "trả cả hai lần call".

   Khi phí chuyển người bằng 0, chỉ ngưỡng **1,0** đắt hơn baseline. Mọi ticket đều trả cả Haiku và Sonnet, nên cùng giải quyết 983 ticket nhưng tốn thêm 0,4023497 USD (+5%). Nếu đưa Sonnet trực tiếp vào tập so sánh Pareto, nó loại điểm 1,0.

4. Tập eval này là giả lập. Trước khi đưa ngưỡng vào production, bạn cần kiểm thêm điều gì?

   Kiểm định trên dữ liệu thực tách theo thời gian, tenant và độ khó. Đo độ tin cậy của confidence, tỷ lệ mở lại ticket, chi phí chuyển người và khoảng tin cậy của resolution vì 90,5% chỉ hơn gate 0,5 điểm phần trăm. Chạy canary, theo dõi p95 latency, TTFT và chi phí trên ticket, chuẩn bị quay về baseline nếu vi phạm SLO.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn với TTL 5 phút và TTL 1 giờ là bao nhiêu? Khi nào nên trả thêm cho TTL 1 giờ?

   Gọi w và r là hệ số ghi và đọc. Từ h × r + (1 − h) × w = 1, suy ra h = (w − 1) / (w − r). Sonnet có r = 0,05, nên TTL 5 phút hòa vốn tại **20,83%** và TTL 1 giờ tại **51,28%**. Chỉ kéo dài TTL nếu phần tăng hit giữa phút 5 và 60 bù được phí ghi. Nếu TTL 5 phút đã đạt 80% hit, hệ số kỳ vọng là 0,29. TTL 1 giờ phải đạt hơn (2 − 0,29) / 1,95 ≈ **87,69%** để rẻ hơn.

2. Vì sao layout "order ID lên đầu" làm hit rate gần như về 0 mà vẫn phải trả write premium?

   Cache so khớp từ đầu đến breakpoint. Đặt system, policy và tools trước cho 8.000 token chung, đạt **9 hit / 1 miss**. Đưa order ID lên đầu khiến hai đơn khác nhau có 0 token chung theo mô phỏng. Chỉ hai mã lặp lại trúng cache, còn **8 miss** đều phải ghi prefix với hệ số 1,25 ở TTL 5 phút. Nếu mọi mã đều mới, hit rate bằng 0.

3. Sau khi cache, output chiếm khoảng bao nhiêu phần cost của request? Đòn bẩy tiếp theo là gì?

   Với 80% hit, prefix tốn 0,016 × 0,29 = 0,00464 USD, suffix 0,0004 USD và output 0,005 USD. Output chiếm **49,8%** của 0,01004 USD/request. Với 100.000 request/ngày trong 30 ngày, chi phí giảm từ 64.200 xuống 30.120 USD. Có thể giới hạn độ dài câu trả lời, bỏ phần lặp và kiểm lại tỷ lệ giải quyết. Với cùng prefix 8.000 token, chi phí ở 0% và 100% hit lần lượt là 0,0254 và 0,0062 USD/request.

4. (Lab, tuỳ chọn) Lặp lại thí nghiệm thứ tự prefix trên llama.cpp: so hit rate và time-to-first-token giữa hai layout.

   Kết quả offline cho hai layout là **90% và 20% hit** khi bỏ qua TTL. Mô phỏng chỉ đếm khóa trùng. Chưa đo TTFT thực trên llama.cpp vì bài chạy không gọi model API. Để kiểm chứng, dùng cùng model, phần cứng, thứ tự 10 đơn và cấu hình sinh, xóa cache giữa hai layout, lặp nhiều lượt rồi so tỷ lệ tái sử dụng prefix và p50/p95 từ lúc gửi đến token đầu tiên.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85 (ngưỡng trong `semantic_cache.py`), false-hit rate là bao nhiêu? Một false hit gây hậu quả gì cho khách hàng?

   Ở 0,85, embedding trigram cho 8 hit trên 16 cặp (50%), gồm 1 đúng và 7 sai. **False-hit rate = 7/8 = 87,5%** trên số hit. Chẳng hạn hai mã SALE50 và SALE20 đạt similarity 0,930 nhưng có thể có hiệu lực khác nhau. Dùng nhầm đơn còn có thể lộ thông tin khách khác. Entity guard giữ 1 hit đúng, đạt 6,25% hit và **0/1 hit sai**. Nếu mỗi miss cần một call, số call tăng từ 8 lên 15 để tránh 7 phản hồi sai.

2. Vì sao tăng ngưỡng lên 0.95 không phải là lời giải tốt?

   Ở 0,95 không còn hit nào, kể cả cặp hỏi giao hàng chủ nhật có điểm 0,924. False-hit rate bằng 0 theo quy ước khi mẫu số bằng 0. Cả 16 lượt đều phải xử lý lại. Ngược lại, 0,80 kèm guard giữ 3 hit đúng và 0 hit sai trong mẫu này. Cần kiểm chứng trên tập độc lập trước khi hạ ngưỡng.

3. Entity guard xử lý được near-miss, nhưng sẽ bỏ sót loại khác biệt nào (ví dụ: "có" vs "không", ngày tháng viết bằng chữ)?

   Guard so tập từ chứa chữ số sau khi viết hoa. Hai câu có thể cùng tập entity nhưng khác phủ định, ngày viết bằng chữ, vai trò người gửi và người nhận hoặc trạng thái đơn tại thời điểm hỏi. Với dữ liệu cá nhân, cần kiểm tra quyền, phạm vi tenant/user và độ mới của dữ liệu trước khi dùng cache.

4. Với embedding thật, paraphrase có điểm cao hơn. Điều đó làm bẫy near-miss nhẹ đi hay nặng thêm? Hãy đo nếu bạn có API key.

   Embedding ngữ nghĩa có thể tăng số hit đúng, làm giảm tỷ lệ hit sai dù số câu trả nhầm vẫn giữ nguyên. Nếu embedding cũng bỏ qua khác biệt về mã đơn, số hit sai có thể tăng. Cần so số hit đúng, hit sai và số call tiết kiệm được trên cùng tập có nhãn, giữ guard cho entity quan trọng. Chỉ đo trigram offline trong bài này, không gọi Gemini.

## Bài 6 · Log sampling

1. Mức giảm volume bạn đo được là bao nhiêu lần? Vì sao thấp hơn mức "10–100×" ghi trên slide?

   Từ 5.000 trace, policy giữ **8.538/50.000 log**, giảm **5,86 lần** (82,924%), gồm đủ 98/98 ERROR. Có 567 trace bắt buộc giữ, tương đương 5.670 log, đã vượt 10% tổng log trước khi lấy mẫu INFO và DEBUG. Mức 10–100 lần chỉ áp dụng cho từng level của trace bình thường. Ở 1 triệu log/ngày, 4 KB/log, chi phí ban đầu là 4 × 0,10 + 1,70 = 2,10 USD/ngày. Sau sampling còn 170.760 log/ngày, tương đương 0,358596 USD/ngày, tiết kiệm khoảng **1,74 USD/ngày**.

2. Vì sao dùng chung một `bucket(trace_id)` cho mọi log của một trace thay vì tung đồng xu riêng cho từng log?

   Hash cố định theo trace_id giúp các bước cùng level được giữ hoặc bỏ cùng nhau và có thể tái hiện quyết định. Với trace thường, bucket dưới 0,01 giữ cả INFO lẫn DEBUG, từ 0,01 đến dưới 0,10 giữ toàn bộ INFO. Tung đồng xu cho từng log dễ mất bước gọi tool ngay trước kết quả cần điều tra.

3. Hai luật "chậm hơn 10s" và "cost > $1" cần tail sampling. Head sampling sẽ bỏ sót gì?

   Head sampling chưa biết tổng latency, chi phí tích lũy hoặc lỗi cuối vòng lặp. Nếu bỏ trace ngay từ đầu sẽ mất cả các bước trước khi nó vượt 10 giây hoặc 1 USD. Tail sampling đợi đủ dữ liệu rồi giữ trọn trace có WARN/ERROR hoặc vượt một trong hai ngưỡng. Đúng 10 giây hay 1 USD chưa kích hoạt điều kiện vượt ngưỡng.

4. Nếu đội debug cần xem pattern của request bình thường, bạn chỉnh policy thế nào mà không vỡ ngân sách log?

   Giữ nguyên nhóm bắt buộc. Tăng tỷ lệ giữ trọn trace thường cho feature cần debug trong một cửa sổ có thời hạn, giảm tương ứng ngân sách INFO ở nhóm khác. Theo dõi số event và KB thực tế, tự trả về policy cũ khi hết quota hoặc hết thời gian. Lưu xác suất lấy mẫu từng nhóm để hiệu chỉnh khi thống kê.

## Bài 7 · Cut-validation gate

1. Ứng viên nào rẻ nhất? Vì sao nó vẫn bị loại?

   **100% Haiku** rẻ nhất với 0,00049 USD/ticket, giảm 94,02% so với 0,00819 USD. Eval 0,818 thấp hơn mức tối thiểu 0,900 và giảm 0,102 so với baseline 0,920, vượt mức cho phép 0,020. Hai lỗi là `eval_below_min` và `eval_regression`. [Kết quả CLI](evidence/cut_gate.txt) cho thấy chỉ **cascade 0,6 PASS**. Eval 0,905 giảm 0,015, p95 latency 3.900 ms và TTFT 700 ms nằm trong giới hạn 4.000/800 ms. Chi phí giảm 75,70% xuống 0,00199 USD. Bài 7 dùng số trong JSON, khác với resolution mô phỏng và chi phí chưa làm tròn ở bài 3.

2. Scale-to-zero giữ nguyên eval score nhưng vẫn FAIL. Đề xuất một cách giữ phần lớn khoản tiết kiệm mà vẫn qua SLO time-to-first-token.

   Scale-to-zero tiết kiệm 16,97% và giữ eval 0,920 nhưng p95 latency 9.400 ms và TTFT 8.900 ms đều vượt SLO. Có thể làm nóng replica trước giờ cao điểm, ban đêm chuyển request đầu sang Sonnet trong lúc chờ khởi động. Đo lại hai p95 và chi phí gồm cả fallback với lưu lượng ban đêm trước khi triển khai.

3. Vì sao gate cũng phải fail khi cost **không giảm** (ứng viên order ID lên đầu)?

   Layout order ID trước đạt eval 0,920 và p95 3.350/560 ms nhưng tăng chi phí lên 0,00910 USD/ticket (+11,11%) do ghi lại prefix thường xuyên. Gate yêu cầu chi phí thấp hơn hẳn baseline. Dù chỉ bằng baseline cũng phải trả `no_savings` vì không tạo khoản tiết kiệm để bù rủi ro thay đổi.

4. Bạn sẽ gắn script này vào đâu trong quy trình (CI, trước khi đổi cấu hình router, ...) và ai được quyền override?

   Chạy gate trong CI trên cùng tập eval và cùng tải cho baseline và ứng viên, trước khi đổi cấu hình router hoặc cache. p95 lấy hạng ceil(0,95 × 20) = 19 sau sắp xếp. Exit 1 chặn triển khai, exit 0 cho phép canary. Đề xuất chỉ chủ dịch vụ cùng SRE trực được duyệt ngoại lệ khẩn cấp, có lý do, thời hạn và phương án rollback, lưu cả báo cáo FAIL để kiểm toán.
