# OrderPaymentMicroservice — Kiểm chứng an toàn phần mềm

Đề tài Group 14: **Xây dựng và kiểm chứng an toàn hệ thống xử lý đơn hàng và
thanh toán trực tuyến**. Trọng tâm là idempotency, crash recovery và consistency
Order–Payment–Inventory, với bằng chứng từ model, SMT, regression và PostgreSQL.
Các module hiện chạy trong một host ASP.NET Core và dùng chung PostgreSQL.

Lượt kiểm chứng 22/10/2026: **149 unit + 35 integration PASS, không SKIP**.
Charge/refund khi PostgreSQL stop/start được đối soát với cùng API process;
`ready` chuyển 200 → 503 → 200, không gọi lại charge/refund và refund trả kho một lần.
Gateway là DurableFake local, chưa phải provider thu tiền thật hoặc production proof.
Đợt bổ sung kỹ thuật đã chạy CBMC (10/10 case, bound unwind=64), Valgrind
Memcheck (10/10 case) và pipeline CNF/DIMACS + DRAT proof/UNSAT core (10/10 case)
trên 5 module C, cùng một runner end-to-end tái lập chuỗi kiểm chứng nhanh.

## Minh chứng kiểm thử

![Tóm tắt kết quả OrderPayment: 149 unit tests, 35 integration tests và kịch bản hoàn tiền khi PostgreSQL kết nối lại](docs/images/orderpayment-test-evidence.svg)

Hình tổng hợp từ các kết quả đã lưu, không phải ảnh chụp một lần chạy mới. Xem [tổng hợp unit và integration tests](security-analysis/results/application_tests.results.json), [kết quả hoàn tiền khi PostgreSQL kết nối lại](security-analysis/results/postgres_reconnect_refund.results.json) và [kết quả hoàn tiền khi tiến trình API khởi động lại](security-analysis/results/refund_restart.results.json). Các kịch bản dùng cổng thanh toán giả lập chạy local.

**Ảnh chụp từ lần chạy kiểm thử phục hồi thực tế (Hình 12, báo cáo nhóm 9):** Hai ca charge và refund đều đạt khi PostgreSQL dừng rồi kết nối lại, không khởi động lại API. Ảnh đã cắt bỏ dấu nhắc terminal; đây là hai ca riêng, không phải tổng số ca trong toàn bộ suite.

![Ảnh terminal: 2 ca phục hồi đạt, readiness 200 → 503 → 200 và refund chỉ trả tồn kho một lần](docs/images/orderpayment-recovery-run.png)

### Ảnh terminal từ báo cáo kiểm thử

Các ảnh dưới đây là phần kết quả trích từ báo cáo nhóm 9. Mỗi ảnh minh chứng một nhóm kiểm tra, không thay thế báo cáo toàn bộ suite.

- **CBMC và Valgrind (Hình 5):** CBMC đạt 10/10 ca trong giới hạn unwind 64; Valgrind đạt 10/10 ca. Đây là các kiểm tra trên mô-đun C, không phải kết quả bao phủ toàn bộ ứng dụng .NET.

  ![Terminal: CBMC 10 trên 10 và Valgrind 10 trên 10](docs/images/orderpayment-cbmc-valgrind.png)

- **Fuzzing .NET có đo độ phủ (Hình 9):** 4/4 ca đạt. Trong phạm vi được đo: độ phủ dòng 91,05%, nhánh 97,5%, phương thức 84,61%.

  ![Terminal: bốn ca fuzzing .NET đạt và bảng độ phủ](docs/images/orderpayment-whitebox-fuzz.png)

- **Kiểm thử HTTP hộp đen (Hình 10):** 601 yêu cầu trên môi trường test có PostgreSQL, không ghi nhận HTTP 5xx hoặc assertion thất bại trong lượt được ghi lại.

  ![Terminal: 601 yêu cầu HTTP kiểm thử, không có 5xx hay assertion thất bại](docs/images/orderpayment-blackbox-http.png)

## Cấu trúc

```text
OrderPaymentMicroservice/                  API, services, DTOs, migrations, shop
OrderPaymentMicroservice.Tests/            Unit/regression/fuzz tests
OrderPaymentMicroservice.IntegrationTests/  HTTP/PostgreSQL/process/browser tests
OrderPaymentMicroservice.CrashProbe/        Executable điều khiển fault trong test
security-analysis/                         Models, scripts, evidence, report
OrderPaymentMicroservice.slnx               Solution .NET
```

Thư mục ATPM chứa tài liệu/lab/công cụ tham chiếu của học phần, được giữ nguyên.
Các lệnh nghiệm thu bên dưới không truy cập thư mục này. Templates
`security-analysis/report/chapters/` là đầu vào sinh report, cần được giữ.

## Chuẩn bị và build

Cần .NET 10 SDK và Python 3.10+. HTTP integration fixture dùng Docker hoặc
PostgreSQL local tùy môi trường; **demo reconnect cần PostgreSQL binaries local**
(`postgres`, `initdb`, `pg_ctl`, `createdb`). Có thể đặt POSTGRES_BIN tới thư mục bin.
Restore lần đầu có thể cần mạng NuGet.

```bash
dotnet restore OrderPaymentMicroservice.slnx
dotnet build OrderPaymentMicroservice.slnx --no-restore --nologo
```

## Demo safety Order–Payment

```bash
python3 security-analysis/run_recovery_demo.py
```

Script tự tạo cluster/API tạm, chạy hai tests charge/refund stop/start, kiểm
freshness và source hashes. Trong mỗi case, API giữ nguyên process/pool; gateway
journal có trước outage, finalize thất bại, worker scan gặp lỗi rồi phục hồi.
Test cleanup tài nguyên tạm, không dùng database phát triển. Subset demo không
thay summary toàn suite.

| Evidence | Kết quả cần đối chiếu |
| --- | --- |
| [Charge reconnect](security-analysis/results/postgres_reconnect_charge.results.json) | SUCCESS/PAID/RESERVED; charge=1; release=0 |
| [Refund reconnect](security-analysis/results/postgres_reconnect_refund.results.json) | REFUNDED/RELEASED; charge=1, refund=1; release=1 |
| [Process-kill charge](security-analysis/results/process_restart.results.json) | API process mới phục hồi charge sau journal |
| [Process-kill refund](security-analysis/results/refund_restart.results.json) | Giữ charge reference, refund và release một lần |

Đọc [hướng dẫn chi tiết](security-analysis/KICH_BAN_THUYET_TRINH_VA_DEMO.md#5-demo-chính-chargerefund-khi-postgresql-ngắt-và-phục-hồi)
để chạy riêng từng case, in timeline và giải thích các assertions.

## Chạy toàn suite và sinh báo cáo

```bash
dotnet test OrderPaymentMicroservice.slnx --no-restore --nologo --logger 'trx;LogFilePrefix=verification' --results-directory security-analysis/results/dotnet --blame-hang-timeout 90s
```

Chỉ sau khi toàn suite PASS, tiếp tục theo thứ tự; dừng nếu có lệnh thất bại:

```bash
python3 security-analysis/package_evidence.py &&
python3 security-analysis/verify_threat_model.py &&
python3 security-analysis/build_report.py &&
python3 security-analysis/package_evidence.py
```

Package dùng TRX mới nhất của từng suite trong results/dotnet. Không ghi TRX của
filtered tests vào thư mục này. Build report từ chối summary toàn suite chưa PASS.
Manifest ghi base commit, dirty working tree và hashes; hash đóng gói không tự
chứng minh source tại lần thực thi lịch sử. Không chạy các lệnh dotnet/coverage/fuzz
song song dùng chung assemblies.

## Chạy chuỗi kiểm chứng end-to-end

Sau khi có evidence .NET (hoặc khi chỉ cần kiểm phần model/C), chạy:

```bash
python3 security-analysis/run_all_checks.py
```

Mặc định chạy workbook/ATPM checker, recovery model, liveness, payment/inventory
SMT, threat model, C static, sanitizer, **CBMC**, **Valgrind**, rồi package + report.
Kết quả từng bước và artifact check nằm ở
[`security-analysis/results/end_to_end.results.json`](security-analysis/results/end_to_end.results.json).
Các nhóm nặng là opt-in: `--with-dotnet-tests`, `--with-integration`, `--with-fuzz`,
`--with-http-fuzz`, `--with-browser-network-fuzz`, `--with-c-coverage-fuzz`,
`--with-tlc`, `--with-sat`; `--no-package` chỉ chạy check. `--with-sat` cần
`cadical` và `drat-trim` trên `PATH`; mặc định runner vẫn kiểm evidence SAT đã lưu.
HTTP fuzz dùng executable + PostgreSQL local, browser fuzz dùng Chrome CDP,
coverage-guided fuzz dùng GCC `trace-pc` trên C fixture tổng hợp.
Mặc định runner không rerun 184 test .NET; nó kiểm evidence
`application_tests.results.json` đã lưu. Runner không chạy GUI Windows của thầy;
mục `atpm_gui` ghi BLOCKED và trỏ về checklist thủ công trong kịch bản demo.

Chạy riêng các lớp C chuyên sâu:

```bash
make -C security-analysis/c-memory bmc-check
make -C security-analysis/c-memory valgrind-check
make -C security-analysis/c-memory sat-check   # cần cadical + drat-trim
python3 security-analysis/run_c_coverage_fuzz.py --iterations 20000
```

CBMC dùng bound `unwind=64`, input tượng trưng 48 byte; kết quả chỉ có giá trị
trong bound/harness đó. Valgrind chạy trên build không sanitizer. DRAT proof chỉ
chứng minh CNF do CBMC sinh tại bound đó là UNSAT, không chứng minh source C# hay
thực thi vô hạn. Coverage-guided `trace-pc` chỉ chạy trên C fixture tổng hợp; nó
không phải code coverage của app ASP.NET.

## Chạy shop thủ công trên database demo riêng

Cấu hình `ConnectionStrings:DefaultConnection` và `Jwt:Key` ngoài source, qua
user secrets hoặc biến môi trường. Jwt key cần ít nhất 32 ký tự; PostgreSQL database
phải thuộc môi trường demo. Nếu chưa cấu hình, dùng hai test demo ở trên trước.

Ví dụ đặt cấu hình bằng user secrets, thay các placeholder bằng giá trị của mình:

```bash
dotnet user-secrets set 'ConnectionStrings:DefaultConnection' 'Host=localhost;Port=5432;Database=orderpayment_demo;Username=<demo-user>;Password=<your-password>' --project OrderPaymentMicroservice/OrderPaymentMicroservice.csproj
dotnet user-secrets set 'Jwt:Key' '<random-secret-at-least-32-characters>' --project OrderPaymentMicroservice/OrderPaymentMicroservice.csproj
dotnet run --project OrderPaymentMicroservice/OrderPaymentMicroservice.csproj --no-restore --launch-profile http
```

Mở `http://localhost:5246`; OpenAPI Development tại `/openapi/v1.json`.
Startup gọi Database.Migrate và seed trên DB đã cấu hình; lệnh run thủ công
không tự tạo cluster tạm. Flow: register/login → cart → order → payment giả lập
→ history. Không thu thông tin thẻ thật. Smoke test Chrome headless trên cluster
tạm được mô tả trong tài liệu demo, với [evidence](security-analysis/results/application_smoke.results.json).

## Bất biến và phạm vi kết luận

Order/Payment có state machine riêng. Processing/key được lưu trước khi gọi
gateway; reconciliation hỏi kết quả cũ, không charge mù. UNKNOWN giữ reservation;
refund giữ dấu vết charge và release kho idempotent. Giá dùng catalog phía server,
quantity cùng ProductId được cộng dồn trước khi kiểm stock. Unique constraints,
Serializable transaction và CHECK bổ sung bảo vệ ở PostgreSQL.

Coverage InputValidator 97,22% branch và MoneyAmounts 100% chỉ thuộc target đã đo.
Model recovery có 14 states, 35 events, 7 contracts và 6 negative mutations.
Raw AG AF terminal trên graph đầy đủ là false; progress-only true phụ thuộc policy
lọc cạnh, không phải proof fair-CTL đầy đủ. Workbook có thêm cụm khóa 4 state theo
ATPM; conflict cố ý reachable để pipeline phát hiện CWE-667/693. Các kết luận đều có
giới hạn trong report.

Giữ JWT/ownership/Admin hiện có. DB migration/runtime RBAC, retention job,
webhook thật, shared Redis limiter, gateway thật và Kubernetes là future work
ngoài nghiệm thu hiện tại. Nếu còn thời gian, ưu tiên lặp load/crossover và
quan sát recovery dưới tải. Không cam kết mọi interleaving, failover, partition,
power loss hoặc một hệ thống production an toàn hoàn toàn.

Source, models, JSON/CSV evidence và report cần được giữ trong hồ sơ. bin/obj,
TestResults và profiles/cache tạm là output có thể tái tạo. Không commit credentials,
JWT key hoặc dữ liệu cá nhân trong cấu hình/journal.
