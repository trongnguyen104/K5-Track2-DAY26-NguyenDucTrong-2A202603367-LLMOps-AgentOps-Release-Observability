# Báo cáo cá nhân · Day26 Release gate — HoVaTen-MSSV

Đổi tên file theo quy tắc `MSSV_HoTen.md`, ví dụ `20241234_NguyenVanAn.md`.

> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Nguyễn Đức Trọng
- MSSV (trùng `student.yaml`): 2A202603367
- Email: 26ai.trong.nd3@vinuni.edu.vn
- Link repository: https://github.com/trongnguyen104/K5-Track2-DAY26-NguyenDucTrong-2A202603367-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`):
- Hệ điều hành / Python: Windows 10, Python 3.12

## 2. CP1 — Trace agent ADK

- Trace Example 1 (span tool), Example 2 (tên/tag/metadata), Example 3 (span từng agent), Example 4 (score), mỗi trace ghi trace id + ảnh hoặc link:
| Example | Ảnh |
|---|---|
| Example 1 — span tool | `report/trace_adk-request.png` |
| Example 2 — tên/tag/metadata | `report/trace_hello-agent-request.png` |
| Example 3 — span từng agent | `report/trace_invocation_hello_app.png` |
| Example 4 — score | `report/trace_research-pipeline.png` |

- Vì sao Example 2 phải dùng `run_async()`: ADK runner sử dụng luồng invocation bất đồng bộ. run_async() cho phép thực thi invocation trong event loop và nhận các event bất đồng bộ để quan sát kết quả/span. Cách gọi cần tương thích với API async của runner và ngữ cảnh event loop.

## 3. CP2 — Release unit và baseline

**Digest v1:** `sha256:417e8368e80dc27a`  
**Bundle:** `release/bundles/v1.yaml`  
**Model:** `logix-mini`; version label `v1-417e8368`.

Digest định danh nội dung bundle đã đăng ký. Các trường cấu hình ảnh hưởng đến hành vi bundle cần tham gia tính digest để thay đổi cấu hình tạo ra digest mới. Trạng thái production, release ID, audit record và thời điểm chạy eval là metadata vận hành, không nên làm thay đổi digest. Để liệt kê chính xác từng key được chuẩn hóa và băm, cần đối chiếu trực tiếp hàm `compute_digest` trong `src/lab/bundle.py`.

### Metric baseline v1

Nguồn: `submission/reports/eval-v1-baseline.json`; run `eval-main-714d446e`; dataset `ds-782e3aa549`; 20 mẫu.

| Metric | v1 baseline |
|---|---:|
| Score | 0.716667 (71.67%) |
| Category accuracy | 0.95 (95%) |
| Priority accuracy | 0.60 (60%) |
| Escalate accuracy | 0.60 (60%) |
| JSON valid rate | 1.00 (100%) |
| Tool error rate | 0.00 (0%) |
| p95 latency | 1070.8 ms |
| Cost / item | $0.000064 |
| Scored / n | 20 / 20 |

**Field yếu nhất:** `priority` và `escalate` cùng đạt 60%.

Hai trace minh họa:

- Ticket `T002`, trace `23510ab1a17c2e02f76c3422720eb662`: output `priority: P3` sai (`correct.priority=false`) và `escalate:false` sai (`correct.escalate=true`).
- Ticket `T003`, trace `180c3d27ea85a7dabbaa66d241845f7a`: output `priority:P3` sai (`correct.priority=false`); `escalate:true` đúng.

**Sửa `v1.yaml` sau khi đăng ký:** Nội dung thay đổi sẽ tạo digest khác. Bản đã đăng ký vẫn đại diện cho nội dung/digest cũ; không nên âm thầm thay đổi nội dung dưới cùng định danh. Cần tạo candidate/bundle mới, đăng ký và đánh giá qua gate. Cách này bảo đảm tính bất biến, truy vết và khả năng tái lập release.


## 4. CP3 — Eval gate

### Lần INCONCLUSIVE

- Gate report: `submission/reports/gate-limited-10.json`.
- Evidence: `submission/evidence/gate-limited-10.txt`.
- Kết quả: `INCONCLUSIVE`.
- Lý do: candidate có `n=10`, thấp hơn `min_samples=15` trong `release/policy.yaml`.

Lệnh kiểm tra bằng chứng:

```powershell
Get-Content submission/reports/gate-limited-10.json
Get-Content submission/evidence/gate-limited-10.txt
```

### Lần thử với bundle `scratch/`

Bundle: `scratch/v1-temp.yaml`; eval: `submission/reports/eval-v1-temp.json`; gate: `submission/reports/gate-temperature-change.json`; evidence: `submission/evidence/gate-temperature-change.txt`.

Kết quả `PASS`, cả 5 check đạt:

| Check | Giá trị | Ngưỡng | Kết quả |
|---|---:|---:|---|
| JSON valid rate | 1.00 | >= 0.95 | PASS |
| Tool error rate | 0.00 | <= 0.05 | PASS |
| Score drop | 0.00 | <= 0.02 | PASS |
| p95 latency ratio | 1.00 | <= 1.30 | PASS |
| Cost ratio | 1.00 | <= 2.00 | PASS |

Eval có 20 mẫu: judge coverage 1.00, JSON valid 1.00, category 0.95, priority 0.60, escalate 0.60, score 0.716667, tool error 0, p95 1070.8 ms, cost/item $0.000064.

`INCONCLUSIVE` nghĩa là chưa đủ dữ liệu/điều kiện để kết luận (ví dụ thiếu mẫu hoặc judge timeout). `FAIL` nghĩa là đã đánh giá được nhưng vi phạm một hay nhiều ngưỡng. Cả hai đều không phải `PASS`; tuyệt đối không xem `INCONCLUSIVE` là đạt gate.

Dùng `score_drop` so với baseline để phát hiện candidate suy giảm chất lượng so với phiên bản chuẩn, kể cả khi các metric tuyệt đối khác vẫn đạt. Policy đặt `score_drop_max=0.02`, tức mức giảm score không được vượt 0.02.

## 5. CP4 — Candidate và phát hành

### Thay đổi trong v2

`release/bundles/v2.yaml` mở rộng prompt/định nghĩa các mức priority, nhắm vào điểm yếu priority accuracy 60% của v1. Digest v2: `sha256:01e78c3703947b2f`.

### Metric v1 → v2

| Metric | v1 | v2 |
|---|---:|---:|
| Score | 0.716667 (71.67%) | 0.933333 (93.33%) |
| Category accuracy | 0.95 (95%) | 0.95 (95%) |
| Priority accuracy | 0.60 (60%) | 0.95 (95%) |
| Escalate accuracy | 0.60 (60%) | 0.90 (90%) |
| p95 latency | 1070.8 ms | 1159.6 ms |
| Cost / item | $0.000064 | $0.000098 |

V2 tăng score khoảng 21.67 điểm phần trăm; priority tăng 35 điểm phần trăm; escalate tăng 30 điểm phần trăm; category giữ nguyên.

### Đánh đổi cost/latency so với policy

- p95 latency ratio = `1.08293`, thấp hơn giới hạn `1.30`.
- Cost ratio = `1.53125`, thấp hơn giới hạn `2.00`.
- JSON valid `1.00 >= 0.95`; tool error `0.00 <= 0.05`.
- Score drop `-0.216666 <= 0.02` (score tăng so với baseline).

### Release paused và promoted

- `rel-0f10223bd8`: `INCONCLUSIVE`, action `paused`, candidate v2 chưa được promote; production vẫn v1. Liên quan lần judge-timeout/không đủ điều kiện kết luận. Evidence:
  - `submission/reports/rel-0f10223bd8-baseline.json`
  - `submission/reports/rel-0f10223bd8-candidate.json`
  - `submission/reports/rel-0f10223bd8-gate.json`
- `rel-5f97ec99ce`: `PASS`, action `promoted`, v2 được promote thành production. Evidence:
  - `submission/reports/rel-5f97ec99ce-baseline.json`
  - `submission/reports/rel-5f97ec99ce-candidate.json`
  - `submission/reports/rel-5f97ec99ce-gate.json`

**Link PR có check `eval-gate` xanh:** [Bổ sung URL PR].

**Trace v1/v2 trên cùng ticket:** [Bổ sung cặp trace ID của cùng một ticket từ hai eval report; hiện chưa có cặp ID được xác nhận.]

## 6. CP5 — Báo cáo sự cố hotfix

### Timeline

Các timestamp audit dưới đây theo UTC (`+00:00`).

| Thời điểm | Sự kiện | Release ID | Kết quả |
|---|---|---|---|
| 12/12/2026 09:34:02 | Candidate v2 bị pause | `rel-0f10223bd8` | INCONCLUSIVE; production v1 |
| 12/12/2026 09:34:30 | Promote v2 | `rel-5f97ec99ce` | PASS; production v2 |
| 12/12/2026 11:10:34 | Gate chặn v3 | `rel-fe94e19ae2` | FAIL; production vẫn v2 |
| 12/12/2026 11:13:34 | Emergency override promote v3 | `rel-87a62e7109` | FAIL/override-promoted; production v3 |
| 12/12/2026 11:14:09 | Rollback về v2 | `rel-04ab24d3c7` | ROLLBACK; production v2 |

### Thay đổi hotfix so với v2

- Tạo bằng `python src/run.py make-fault`, file `release/bundles/v3-hotfix.yaml`.
- Digest v3: `sha256:0d4de85c1e5e864b`.
- Temperature thay đổi từ `0.2` (v2) lên `1.0` (v3); prompt cũng thay đổi cách diễn đạt.
- Đây là artifact generated; không chỉnh sửa thủ công file này.

### Nguyên nhân gốc và chuỗi bằng chứng

Kết quả eval candidate v3 trên 20 mẫu:

| Metric | v2 baseline | v3 hotfix |
|---|---:|---:|
| Score | 0.933333 | 0.766667 |
| Category accuracy | 0.95 | 0.85 |
| Priority accuracy | 0.95 | 0.75 |
| Escalate accuracy | 0.90 | 0.70 |
| JSON valid rate | 1.00 | 1.00 |
| Tool error rate | 0.00 | 0.00 |
| p95 latency | 1159.6 ms | 1171.6 ms |
| Cost / item | $0.000098 | $0.000098 |

Trace ID v3 lấy từ report:

- `T002`: `e768b20e7e5c43f9bc7373f6f98a4c33`
- `T003`: `240c4424fe2e5d27a30841652f4b0566`
- `T004`: `7bdc52b12d3d03777ce5762075655b33`
- `T014`: `86191de105dc75d8b74f79c71d257b83`

Các trace trên là điểm truy xuất để kiểm tra output từng ticket trong Langfuse. Số liệu tổng hợp chứng minh cả category, priority và escalate đều giảm; cần mở trace để trích nguyên văn output sai của ít nhất hai ticket nếu rubric yêu cầu phân tích từng output.

Gate v3:

| Check | Giá trị | Ngưỡng | Kết quả |
|---|---:|---:|---|
| JSON valid rate | 1.00 | >= 0.95 | PASS |
| Tool error rate | 0.00 | <= 0.05 | PASS |
| Score drop | 0.166666 | <= 0.02 | FAIL |
| p95 latency ratio | 1.010348 | <= 1.30 | PASS |
| Cost ratio | 1.00 | <= 2.00 | PASS |

Chỉ `score_drop` thất bại: mức giảm `0.166666` lớn hơn mức tối đa `0.02`. Đây là bằng chứng gate phát hiện regression dù JSON, tool error, latency và cost vẫn đạt.

### Nếu policy chỉ có ngưỡng tuyệt đối

Các check tuyệt đối hiện có vẫn đạt: JSON `1.00 >= 0.95`, tool error `0.00 <= 0.05`, p95 ratio `1.010348 <= 1.30`, cost ratio `1.00 <= 2.00`. Nếu bỏ check score drop và không đặt ngưỡng tuyệt đối tối thiểu cho score/field accuracy, regression có thể lọt qua. So sánh tương đối đã phát hiện score giảm `0.166666`, vượt ngưỡng `0.02`.

### Override

- Reason: `Emergency promotion requested by Sales despite evaluation regression`
- Ticket: `INC-20261212`
- Release: `rel-87a62e7109`
- Kết quả: FAIL nhưng được override-promoted; production chuyển sang v3.

Override nên yêu cầu ticket/incident, lý do cụ thể, người có thẩm quyền phê duyệt độc lập, audit bất biến, cảnh báo rõ gate FAIL, thời hạn ngoại lệ, giám sát sau phát hành và rollback plan. Override không được biến FAIL thành PASS.

### Rollback

Lệnh:

```powershell
python src/run.py rollback --to-version 2 --reason "Rollback v3 hotfix due to evaluation regression" --ticket INC-20261212
```

Kết quả: `rel-04ab24d3c7`, production trở về v2, digest `sha256:01e78c3703947b2f`. Audit timestamp `2026-12-12T11:14:09+00:00`.

Rollback nhanh hơn rollback code vì hệ thống chuyển production pointer về bundle/version đã đăng ký trước đó, không cần sửa source, rebuild ứng dụng hay tạo lại artifact. Thao tác vẫn được ghi audit.

### Phòng ngừa

1. Giữ `score_drop` so với baseline; cân nhắc thêm ngưỡng tuyệt đối tối thiểu cho score và từng field trọng yếu.
2. Không promote khi `INCONCLUSIVE`; yêu cầu đủ mẫu và judge hoàn tất.
3. Override phải có phê duyệt độc lập, ticket, lý do, thời hạn và rollback plan.
4. Sau override, chạy eval production ngay và giám sát trace/metric.
5. Theo dõi category, priority, escalate riêng, không chỉ score tổng.
6. Lưu baseline, candidate, gate report và audit log cho từng release.

**Link PR có check `eval-gate` đỏ:** [PR check eval-gate đỏ](https://github.com/trongnguyen104/K5-Track2-DAY26-NguyenDucTrong-2A202603367-LLMOps-AgentOps-Release-Observability/pull/3).

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ:
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất:

## 8. Khó khăn và cách xử lý

- Lỗi đã gặp (log đã che key), nguyên nhân, cách xử lý:
| Khó khăn | Nguyên nhân/biểu hiện | Cách xử lý |
|---|---|---|
| Candidate 10 mẫu không đủ điều kiện | `n=10 < min_samples=15` | Chạy eval đủ mẫu; các lần sau dùng 20 mẫu |
| Judge timeout/INCONCLUSIVE | Chưa đủ điều kiện kết luận | Không xem là PASS; giữ production ổn định và chạy lại |


## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus): 95
- Điều bạn học được nhiều nhất: Thiết kế và cài eval gate so với baseline, phân biệt FAIL với INCONCLUSIVE.

## 10. Tài liệu tham khảo

- Tài liệu đã dùng: Tài liệu/lab Day 26 của khóa học.
- Công cụ AI đã dùng, dùng cho phần nào: ChatGPT: hỗ trợ giải thích lỗi, diễn giải metric/gate/release, rà soát bằng chứng và soạn thảo cấu trúc báo cáo. Sinh viên cần tự kiểm tra nội dung với log/report và chịu trách nhiệm về kết quả nộp.

