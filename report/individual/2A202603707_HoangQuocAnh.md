# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên** — Hoàng Quốc Anh
- **MSSV** — `2A202603707`
- **Lớp** — K5-L3L4-Track2
- **Repo bài nộp** — https://github.com/QuocAnhtapcode/K5-L3L4-Track2-DAY19-HoangQuocAnh-2A202603707-Lakehouse-AI-Data.git
- **Môi trường** — Windows 11 (build 26300), PowerShell, `.venv` với Python 3.12.10, NumPy 2.0.2 và pytest 8.4.2.

## 2. Tóm tắt cách làm

M1 ghi snapshot cùng cấu hình mô hình, số chiều, prompt và index vào run manifest để tái hiện dữ liệu của một lượt chạy. M2 thực hiện cùng một lần thử ghi qua đường dẫn metadata và qua catalog. M3 theo dõi riêng khả năng đọc snapshot và sự tồn tại của file trong ba giai đoạn thu hồi. M4 tái sử dụng vector theo hash nội dung, model và số chiều. M5 dùng thống kê phân vùng để bỏ qua file trước khi đọc hàng. S1 nâng bảng từ v2 lên v3, xóa logic một chunk và đọc lại cả hai snapshot.

Engine mô phỏng metadata và manifest bằng JSON, hàng dữ liệu bằng JSONL và deletion vector bằng sidecar JSON. Embedder tạo vector xác định từ hash để đo số lần gọi. Các lượt kiểm thử đo hành vi quản lý dữ liệu, phiên bản và tái sử dụng vector trong mô phỏng cục bộ.

## 3. Kết quả và bằng chứng

Các kết quả dưới đây lấy từ lượt chạy bằng `.venv` trên commit mã nguồn ở mục 1. Bộ kiểm tra khóa báo `FROZEN OK: 17/17`.

| Lượt kiểm tra | Kết quả | Bằng chứng |
|---|---:|---|
| Autograder core M1–M5 | 8 đạt | [pytest-core.txt](../../lab/results/pytest-core.txt) |
| Test biên và FROZEN | 20 đạt | [pytest-edge.txt](../../lab/results/pytest-edge.txt) |
| Autograder stretch S1 | 2 đạt | [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) |

Log liệt kê tên từng test đạt để đối chiếu theo milestone. Các lệnh chạy từ thư mục gốc sau khi kích hoạt `.venv`:

```powershell
python lab/tools/check_frozen.py
python lab/tools/test_lab.py lab/tests/autograder -q -rA -m "not stretch" -p no:cacheprovider
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q -rA -p no:cacheprovider
python lab/tools/test_lab.py lab/tests/autograder -q -rA -m stretch -p no:cacheprovider
```

### M1 — Time Travel và Run Manifest

Sau khi nạp v1, hàm ghi `run_manifest.json` với snapshot `1001` và cấu hình 64 chiều. Sau lần cập nhật theo `chunk_id`, hàm đọc lại manifest trên đĩa để truy vấn snapshot đã ghim. `CHUNK-COD-01A` ở snapshot `1001` có phí COD **1.5%**, còn ở snapshot `1002` có phí **2.0%**. Lượt đọc lịch sử lấy được **8 hash** và con trỏ bảng vẫn ở snapshot `1002`. [Mã M1](../../lab/src/template.py#L35) · [Manifest do M1 tạo](../../lab/results/run_manifest.json) · [Log M1](../../lab/results/pytest-core.txt)

### M2 — Direct Path và Catalog

`DirectPathTableReader` mở file metadata và đọc **8 dòng**. Khi thử ghi thêm một chunk, reader trả `PermissionError`. Mở lại cùng bảng qua catalog và ghi chunk đó thành công. Lượt đọc sau commit có **9 dòng** và snapshot tiến lên. Trong engine, catalog quản lý con trỏ đến metadata đang có hiệu lực. [Mã M2](../../lab/src/template.py#L139) · [Log M2](../../lab/results/pytest-core.txt)

### M3 — Delete-But-Still-There

`CHUNK-RECALL-01` được ghi bằng một lần append riêng để theo dõi chính xác file chứa chunk thu hồi.

| Giai đoạn | Chunk trong latest | Đọc được snapshot cũ qua catalog | File thu hồi còn trên đĩa |
|---|---|---|---|
| Sau xóa logic | Không | Có | Có |
| Sau `expire_snapshots(keep_last=1)` | Không | Không, lời gọi trả `KeyError` | Có |
| Sau `remove_orphan_files()` | Không | Không | Không |

Lượt dọn file trả về một file dữ liệu đã xóa. Việc ghi chunk riêng cho phép snapshot mới bỏ tham chiếu cả file, trong khi snapshot cũ vẫn giữ tham chiếu cho đến khi hết hạn. [Mã M3](../../lab/src/template.py#L181) · [Log M3](../../lab/results/pytest-core.txt)

### M4 — Hash-Keyed Incremental Re-Embed

Khóa `(chunk_hash, model_id, dimension)` xác định vector có thể tái sử dụng. Lượt v1 ở 64 chiều gọi embedder **8 lần**. Lượt v2 cùng cấu hình gọi **2 lần**, ứng với hai chunk COD có nội dung thay đổi. Khi chuyển v2 sang 128 chiều, khóa của cả tám chunk thay đổi nên embedder chạy **8 lần**. Kết quả giữ **18 hàng**, gồm 10 hàng ở 64 chiều và 8 hàng ở 128 chiều. [Mã M4](../../lab/src/template.py#L242) · [Log M4](../../lab/results/pytest-core.txt)

### M5 — Partition Pruning

Corpus v1 được gom theo bưu cục thành **4 file**. Khi lọc vùng `HN` và bưu cục `HN-CG`, plan dựa trên `bucket(4, depot_id)` và `truncate(2, region)` để bỏ qua **3 file**, mở **1 file** và trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`. Engine vẫn đối chiếu điều kiện trên từng hàng trong file được mở vì nhiều giá trị có thể chung bucket. [Mã M5](../../lab/src/template.py#L325) · [Log M5](../../lab/results/pytest-core.txt)

### Stretch S1: v2→v3 (tùy chọn, +5)

Sau khi nâng bảng lên format **3** và xóa logic `CHUNK-SLA-04B`, snapshot v2 vẫn đọc được **8 dòng** và snapshot v3 đọc được **7 dòng**. Các hàng còn lại giữ nguyên `_row_id`. Sidecar JSON mô phỏng deletion vector chứa row ID của chunk đã xóa. Cả **2 test S1** đạt. S1 là điều kiện kỹ thuật cho tối đa **+5 điểm bonus** ngoài điểm core. [Mã S1](../../lab/src/template.py#L358) · [Log S1](../../lab/results/pytest-stretch.txt)

## 4. Quyết định kỹ thuật

M4 giữ các hàng vector cũ và dùng một tập khóa để tìm nhanh cấu hình đã có. Số chiều và model nằm trong khóa vì một hash nội dung có thể tương ứng với nhiều biểu diễn vector. Cách này giảm tính toán lại và giữ được hai bộ vector trong quá trình chuyển cấu hình, đổi lại số hàng lưu trữ tăng. Lượt thử phân biệt đầu vào và số lần gọi embedder bằng vector tổng hợp, còn chất lượng truy hồi của một model thực cần phép đo khác.

## 5. Khó khăn và cách xử lý

Môi trường ban đầu dùng Python 3.13.4 và NumPy 2.5.5, lệch cặp phiên bản dùng để kiểm tra bài. `.venv` được tạo lại bằng Python 3.12.10 và cài đúng NumPy 2.0.2 cùng pytest 8.4.2 theo requirements. Lượt kiểm tra mới xác nhận cả hai gói import được và `pip check` không báo xung đột.

Ở TODO 2, khối `return` ban đầu còn giá trị mẫu trong khi các lượt nạp v2 và đọc lịch sử chưa được viết. Sau khi nối đủ các bước trước `return`, test M1 kiểm tra được manifest trên đĩa, hai mức phí COD và snapshot hiện hành.

## 6. Tự đánh giá và sử dụng AI

Lượt kiểm tra kỹ thuật có bằng chứng cho M1 (25 điểm), M2 (10), M3 (25), M4 (25) và M5 (15), gồm cả ba milestone bắt buộc M1, M3 và M4. S1 có bằng chứng cho hai test stretch, được xét riêng tối đa +5. Điểm chính thức còn phụ thuộc vào việc TA đối chiếu code, báo cáo và phần giải thích. [Rubric](../../docs/RUBRIC.md)

Codex hỗ trợ đọc đề, thiết lập môi trường, hướng dẫn.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành Lab 19](../../docs/student_guide.md) — quy trình M1–M5, S1 và cách lưu log.
- [Rubric Lab 19](../../docs/RUBRIC.md) — hành vi và bằng chứng theo từng mục.
- [Engine mô phỏng của đề](../../lab/src/lakehouse_engine.py) — API catalog, snapshot, cleanup và pruning.
- [Phạm vi mô phỏng](../../docs/references/README.md) — giới hạn của JSON/JSONL, embedder và sidecar.
