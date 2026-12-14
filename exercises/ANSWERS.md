# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Tiến Cường
Mã sinh viên: 2A202603425

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **Per call vs per resolved ticket:**
   - Cấu hình B (Haiku: `$0.0005`/call) rẻ hơn cấu hình A (Sonnet: `$0.0100`/call) **20.0 lần** per call.
   - Nhưng ở cấp độ **per resolved ticket**, B (`$0.6486`/resolved ticket) lại đắt hơn A (`$0.1652`/resolved ticket) **3.93 lần**.
   - Thành phần chiếm phần lớn chi phí của B là **human escalation cost**: `$45.00` trên tổng `$45.40` (chiếm **99.1%** tổng chi phí), trong khi LLM calls và tool cost mỗi loại chỉ tốn `$0.20`.
2. **Điểm hoà vốn `human_cost_usd`:** Giải phương trình $\frac{100(3\times 0.01 + 0.002) + 8H}{92} = \frac{100(4\times 0.0005 + 0.002) + 30H}{70}$ cho **$H \approx \$0.0851$/ticket** (`$0.08509`). Khi chi phí chuyển người thấp hơn mức này thì B mới rẻ hơn A.
3. **Vì sao "requests served" hay "per token" đánh lừa:** Chúng chỉ đo chi phí kỹ thuật trên từng lời gọi riêng lẻ mà bỏ qua tỉ lệ giải quyết thành công (resolution rate), số bước retry trong agent loop, và chi phí con người phải xử lý các ticket thất bại. Tối ưu rẻ hơn per call nhưng làm giảm resolution rate có thể đẩy unit cost thực tế tăng gấp nhiều lần.

## Bài 2 · Visibility & attribution

1. **Tenant tốn nhất & ảnh hưởng của `(untagged)`:**
   - Trên môi trường `prod` (tổng `$0.3237`), tenant tốn nhất ghi nhận được là **`acme` (`$0.1320`, 40.8%)**, theo sau là **`lawfirm` (`$0.1160`, 35.8%)** và `startup_x` (`$0.0487`, 15.1%).
   - Tuy nhiên nhóm **`(untagged)` chiếm `$0.0270` (8.3%)** (từ `req-012`), lớn hơn mức chênh lệch `5.0%` (`$0.0160`) giữa `acme` và `lawfirm`. Nếu phần `(untagged)` thực tế thuộc về `lawfirm`, thì `lawfirm` mới là tenant tốn nhất (`$0.1430`). Vì vậy chưa thể kết luận chắc chắn cho CFO khi vẫn còn spend chưa gắn tenant.
2. **Luật ở gateway đưa `untagged_share` về 0 an toàn:** Gắn tag mặc định (`tenant`, `env`, `feature`) trực tiếp vào từng API key / service account khi khởi tạo để tự động điền fallback ở gateway; sau đó áp dụng cảnh báo log (grace period) cho request thiếu `user_id`/`feature` trước khi bật hard-reject (`HTTP 400`) cho traffic `prod` (giữ `dev`/`staging` không bị chặn).
3. **Showback hay chargeback:** Bắt đầu bằng **showback** vì dữ liệu hiện tại còn `8.3%` tenant `(untagged)` và `5.8%` spend `prod` thiếu tag bắt buộc — nếu chargeback ngay sẽ gây tranh cãi vì phân bổ sai. **Rủi ro của showback:** các team có thể xem nhẹ báo cáo khi chưa bị trừ ngân sách thật, dẫn đến thiếu động lực tối ưu chi phí nếu không đi kèm budget alert hoặc review định kỳ.

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng chọn với gate 90%:** Ngưỡng **`0.6`** (resolution rate **90.5%**, escalation rate **17.4%**, cost per resolved **`$0.00199`**). So với baseline 100% Sonnet (`$0.00819`/resolved, resolution `98.3%`), ngưỡng `0.6` tiết kiệm **75.6%** cost per resolved ticket.
2. **Khi `human_cost_usd = 1.5`:** Ngưỡng tối ưu nhảy lên **`1.0`** (escalate 100%, resolution `98.3%`, cost per resolved `$0.03454`; các ngưỡng thấp hơn như `0.6` tăng lên `$0.15945` và `0.9` là `$0.03681`, đều đắt hơn baseline Sonnet `$0.03413`). **Lý do:** chi phí mỗi ticket không giải quyết được (`$1.50`) cao hơn rất nhiều so với chi phí gọi Sonnet, nên giảm một ít resolution rate sẽ làm tổng chi phí tăng vọt; lúc này ưu tiên tối đa là giữ resolution rate cao nhất có thể.
3. **Ngưỡng cascade đắt hơn gọi thẳng Sonnet:** Tại ngưỡng **`1.0`** (với `human_cost_usd = 0`), cascade tốn **`$0.00860`/resolved** (tổng `$8.44934`), đắt hơn gọi thẳng Sonnet (`$0.00819`/resolved, tổng `$8.04699`). **Cơ chế:** mọi ticket đều phải trả tiền gọi Haiku trước; khi bị escalate ở ngưỡng cao, hệ thống phải **trả cả hai lần call** (Haiku + Sonnet). Khi gần như toàn bộ ticket đều escalate, tiền gọi Haiku trở thành phụ phí thuần tuý.
4. **Cần kiểm thêm trước khi lên production:** Kiểm tra độ hiệu chuẩn (calibration) của confidence score trên dữ liệu thực tế, p95/p99 latency và TTFT khi ticket bị escalate (phải chờ nối tiếp 2 model), phân bố token dài thực tế, và chạy canary/shadow traffic để xác nhận không bị tụt chất lượng theo từng nhóm câu hỏi quan trọng.

## Bài 4 · Prompt caching

1. **Hit rate hoà vốn (Sonnet 5.5, `read_mult = 0.05`):**
   - **TTL 5 phút** (`write_mult = 1.25`): **20.8%**.
   - **TTL 1 giờ** (`write_mult = 2.00`): **51.3%**.
   - Nên trả thêm cho TTL 1 giờ khi traffic lặp lại cùng prefix theo chu kỳ thưa hơn 5 phút nhưng nằm trong 1 giờ (ví dụ phiên hội thoại nhiều lượt cách nhau 10–45 phút) và hit rate thực tế vượt rõ ngưỡng `51.3%`.
2. **Vì sao "order ID lên đầu" phá hỏng cache:** Prefix cache khớp tuần tự từ đầu prompt. Đặt `order_id` biến thiên lên đầu khiến `shared_prefix_tokens = 0` giữa các đơn hàng khác nhau; toàn bộ 8,000 tokens ổn định (`system`, `policy`, `tools`) phía sau đều miss (mô phỏng chỉ còn **2 hit / 8 miss** thay vì **9 hit / 1 miss**), đồng thời vẫn phải trả write premium (`1.25×`/`2.0×`) nên tổng chi phí đắt hơn cả không bật cache.
3. **Tỉ trọng output sau cache & đòn bẩy tiếp theo:** Với hit rate `80%` (`$0.01004`/req), phần output (`500` tokens = `$0.00500`) chiếm **49.8%** chi phí request. Đòn bẩy tiếp theo là rút gọn output (ép cấu trúc ngắn gọn, giới hạn độ dài), dùng cascade/model nhỏ cho bước dễ, hoặc chuyển các job không cần thời gian thực sang Batch API (giảm 50% cả input và output).
4. *(Tuỳ chọn)* Bỏ qua trong chế độ chạy offline không dùng `llama.cpp`.

## Bài 5 · Semantic-cache trap

1. **False-hit rate ở ngưỡng `0.85`:** Có **8 hits**, trong đó **7 false hits** → false-hit rate = **88%** (`87.5%`). **Hậu quả:** trả nhầm thông tin cá nhân/giao dịch của một đơn hàng, số điện thoại hoặc mã giảm giá khác cho khách hàng (sai thông tin tài chính, hỏng quy trình xử lý, rủi ro lộ PII).
2. **Vì sao tăng ngưỡng lên `0.95` không phải lời giải tốt:** Ở ngưỡng `0.95`, số hit giảm xuống còn **0 hits** (hit rate `0%`): không chỉ chặn near-miss mà cũng chặn sạch toàn bộ cặp paraphrase hợp lệ (điểm cao nhất của paraphrase trong tập dữ liệu là `0.924`), làm cache trở nên vô dụng.
3. **Những khác biệt `entity_guard` bỏ sót:** Vì chỉ trích xuất token có chứa chữ số, `entity_guard` sẽ bỏ sót các cặp đổi nghĩa không có số như phủ định/khẳng định ("đã giao" vs "chưa giao", "có" vs "không"), ngày tháng/số lượng viết bằng chữ ("thứ hai" vs "thứ sáu"), hoặc tên riêng/địa danh/gói dịch vụ chỉ gồm chữ cái ("Hà Nội" vs "Đà Nẵng").
4. **Với embedding thật (ngữ nghĩa sâu hơn):** Điểm của paraphrase tăng lên, nhưng các cặp near-miss (giống nhau hoàn toàn cấu trúc và ngữ cảnh, chỉ khác 1 mã số) cũng được embedding ngữ nghĩa xếp rất sát nhau (thường `> 0.92–0.98`). Vì vậy bẫy near-miss **không biến mất mà còn khó tách bằng ngưỡng cosine thuần tuý**, nên vẫn bắt buộc phải có entity/slot guard hoặc chỉ cache FAQ chung không gắn thực thể cá nhân.

## Bài 6 · Log sampling

1. **Mức giảm đo được:** Trên 50,000 log từ 5,000 trace, policy giữ lại **8,538 log** — mức giảm **5.9×** (chi phí log giả lập giảm từ `$2.10`/ngày xuống `$0.36`/ngày cho 1M log/ngày; giữ đủ **98/98 ERROR**). **Lý do thấp hơn "10–100×" trên slide:** dữ liệu giả lập có tỉ lệ trace ngoại lệ khá cao (~10% tổng trace dính WARN/ERROR/chậm >10s/cost >\$1 phải giữ 100%), và nhóm bình thường vẫn giữ 10% INFO (chiếm 60% số log của mỗi trace), nên mức giảm tổng thể bị chặn dưới 10×.
2. **Vì sao dùng chung `bucket(trace_id)` cho cả trace:** Để đảm bảo quyết định giữ hoặc bỏ mang tính **nhất quán trên toàn bộ vòng đời một trace**. Nếu tung đồng xu độc lập từng dòng log, trace bình thường sẽ bị mất rải rác 90% INFO và 99% DEBUG, khiến log rời rạc không thể dựng lại chuỗi bước của agent loop khi điều tra.
3. **Head sampling bỏ sót gì với luật `> 10s` và `> $1`:** Head sampling quyết định ngay từ đầu request, khi trace chưa chạy xong nên chưa biết tổng thời gian thực thi hay tổng chi phí token tích luỹ. Nó sẽ bỏ sót phần lớn các trace khởi đầu bình thường nhưng bị treo tool, kẹt vòng lặp vô hạn làm chậm >10s hoặc tiêu tốn >\$1.
4. **Chỉnh policy để debug request bình thường mà không vỡ ngân sách:** Duy trì tail/deterministic sampling theo `trace_id` ở tỉ lệ nhỏ ổn định (ví dụ `1–5%` cho `INFO` hoặc tăng tạm cho một `feature`/`canary` cụ thể), cắt gọn payload prompt/response lớn trong log `INFO`, giữ `DEBUG` ở mức rất thấp (`0.5–1%`), và thu thập metrics/counter cho 100% traffic.

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất & lý do bị loại:** Rẻ nhất là **`100% Haiku 5.5` (`cut_haiku_only.json`)**, giảm **94% cost** (p95 latency `1900 ms`, p95 TTFT `300 ms`). Tuy nhiên nó bị loại vì fail cả 2 ngưỡng chất lượng: `eval_below_min` (`0.818 < 0.900`) và `eval_regression` (tụt `0.102` so với baseline `0.920`, vượt `max_eval_drop = 0.020`).
2. **Cách giữ phần lớn tiết kiệm của scale-to-zero mà vẫn qua SLO TTFT:** Giữ tối thiểu 1 warm instance hoặc pre-warm theo lịch giờ cao điểm cho nhóm traffic nhạy độ trễ, và dùng cơ chế **fallback/cascade sang API serverless** trong vài giây cold start của cluster self-hosted để không đẩy p95 TTFT lên `8900 ms` (vượt SLO `800 ms`).
3. **Vì sao gate phải fail khi cost không giảm:** Mục tiêu của cut-validation là chứng minh thay đổi mang lại tiết kiệm ròng mà vẫn giữ SLO. Các cấu hình không giảm cost (như đặt `order_id` lên đầu prefix cache làm cost tăng **+11%**) vừa không tạo lợi ích tài chính vừa làm tăng độ phức tạp và rủi ro vận hành.
4. **Vị trí gắn gate & quyền override:** Gắn thành bước kiểm tra bắt buộc trong **CI/CD trước khi merge/rollout** mọi thay đổi về prompt layout, ngưỡng router, đổi model hoặc cấu hình serving. **Quyền override:** không cho phép người gửi PR tự bỏ qua; chỉ có Tech Lead / Engineering Manager cùng FinOps hoặc Product Owner được quyền approve ngoại lệ có ghi lý do và thời hạn cụ thể (ví dụ xử lý sự cố khẩn cấp).
