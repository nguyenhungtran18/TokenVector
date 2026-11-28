<p align="left">
  <a href="README.md">English</a> | <strong>Tiếng Việt</strong>
</p>

# TokenVector (`.tkv`, `.tv`)

Ngôn ngữ tĩnh kiểu biên dịch thẳng ra **.NET CIL**, rồi liên kết thành **tệp
`.exe` độc lập**. Không interpreter, không CPython lúc chạy, không GIL.

```python
# -*- coding: utf-8 -*-
def mean(xs: "list[f64]") -> "f64":
    if len(xs) == 0:
        return 0.0
    total = 0.0
    for x in xs:
        total = total + x
    return total / len(xs)

def run() -> "i32":
    data = [1.0, 2.5, 4.0]
    print("mean = " + str(mean(data)))
    return 0
```

```powershell
cd D:\TokenVector
dist\tkvc-tv.exe demo.tkv demo.exe run
.\demo.exe
```

Kết quả là một `.exe` khoảng **6 KB** (hello-world) chạy được trên mọi máy có
**.NET 10** (chương trình thường cũng chạy trên .NET Framework 4.8) —
**không Python, không bundle runtime, không venv**.

---

## 1. Tình trạng — đã kiểm chứng, không phải hứa hẹn

Mọi dòng dưới đây đều do một cổng trong repo này kiểm tra. Số liệu ngày
2026-11-12.

| Cổng | Lệnh | Kết quả |
|---|---|---|
| Nghiệm thu compiler | `powershell -File tools\testkit_gate.ps1` | **136/136** PASS, **44/44** negative bị từ chối đúng |
| Fixpoint tự biên dịch | `tools\vong.exe` | **IL_IDENTICAL** (133 file) |
| Hiệu năng | `powershell -File tools\perf_gate.ps1` | 4 kernel, best-of-5, **có so checksum** |
| Tự kiểm bộ luật lint | `powershell -File tools\lint_rules_gate.ps1` | Bắt đủ 8 bẫy, 0 báo nhầm |
| Đăng ký | `dist\tkvc-tv.exe tools\dang_ky_gate.tkv build\dk.exe run` | 0 vi phạm |

**Đã đăng ký 423 builtin.**

> **Compiler thật sự là gì.** Mã nguồn compiler là **`compiler_bootstrap/`** —
> 133 file **thật sự là TokenVector**. `dist\tkvc-tv.exe` do `tools\vong.exe`
> sinh ra: nó gộp các file đó rồi biên dịch **hai lần**, và hai bản IL phải
> giống hệt nhau byte-for-byte (`IL_IDENTICAL`). Đó mới là "self-hosted".

> **Đừng tin claim nào không có cổng kiểm.** Số benchmark trong
> `docs/ROADMAP.md` là số đo có ngày; đối chiếu với CPython/NumPy nằm ở repo
> `TokenVector.TestOracle`, còn hiệu năng thì so với baseline của chính compiler
> (`tools/perf/baseline.txt`), không bao giờ so với binary dựng sẵn.

## 1b. TokenVector đấu ở đâu — và KHÔNG đấu ở đâu

Đo ngày 2026-11-12 với **CPython 3.14.7** và **NumPy 2.5.2**.
Phương pháp và checksum đầy đủ: `benchmark/KETQUA.md`.

**Với CPython, TokenVector thắng trên mọi kernel trong harness:**

| kernel | TokenVector | CPython | TokenVector nhanh hơn |
|---|---|---|---|
| fib(32) | 14,74 ms | 1100,2 ms | **74,6×** |
| sort | 1,370 ms | 37749 ms | **27554×** (thuật toán khác; xem ghi chú) |
| matmul32 (native `matmul`) | 3,1 µs | 313,7 ms | **101189×** |
| add | 0,580 ms | 1540,6 ms | **2657×** |
| string | 3,414 ms | 285,8 ms | **83,7×** |

**Với NumPy thì có thắng có thua, và `string` giờ bị chặn bởi `join`
chứ không phải do cấp phát từng ký tự:** NumPy là CPython gọi **mã máy
native**, không phải runtime managed:

| kernel | TokenVector | NumPy | nhanh hơn |
|---|---|---|---|
| matmul32 (`simd_gemm`, f64) | 3,1 µs | 5,3 µs | **TokenVector 1,71×** |
| matmul32 (đường IL f32x4) | 9,0 µs | 5,3 µs | NumPy 1,71× |
| add | 0,580 ms | 0,854 ms | **TokenVector 1,47×** |
| sort | 1,370 ms | 3,932 ms | **TokenVector 2,87×** (thuật toán khác; xem ghi chú) |
| string | 3,414 ms | 2,271 ms | NumPy 1,50× |
| string — hàng SIMD scan | 3,326 ms | 2,271 ms | NumPy 1,46× |

NumPy là mã native (BLAS/ufuncs), không phải runtime managed. Đường IL
không thể đua đều với BLAS; `simd_gemm` là đường native. Hàng sort dùng
kernel đếm 16-bit cho workload này và lùi về merge khi gặp số âm/ngoài
phạm vi, nên tỉ lệ đó đo thuật toán khác chứ không phải comparison sort
tổng quát.

**Vậy vị trí trung thực là: TokenVector là thay thế CPython.** Trong
harness này, tốc độ đo được so với CPython là **84×–101189×** và có SIMD
thật. Đường IL thuần không thể đuổi tới hiệu năng BLAS `f64` trên .NET
10; `simd_gemm` thì có, qua một kernel native, mà không cần đổi runtime.

## 2. TokenVector KHÔNG phải là gì

Nó **không** phải CPython có interpreter nhanh hơn. Nó là **transpiler sang
CIL**:

- **Mã nguồn compiler là TokenVector**, không phải Python. Dựng
  `tkvc-tv.exe` không cần CPython; chỉ cần `dist\tkvc-tv.exe` và
  `tools\vong.exe`.
- Cú pháp lấy cảm hứng từ Python, **không tương thích** Python. Các giới hạn
  đã biết nằm ở mục 6 và đều được kiểm, không phải giả định.

## 3. Nội dung repo

| Đường dẫn | Nội dung |
|---|---|
```
compiler_bootstrap/  compiler — 133 file .tkv (đây là nguồn TokenVector thật)
compiler_src/        manifest file (ds_gop.txt) dùng để gộp chúng lại
dist/                tkvc-tv.exe — compiler tự biên dịch
tests/               135 test nghi?m thu + 44 negative
tests_suite/         154 case .ca + 203 mẫu vào
tools/               các cổng kiểm + tkv_guide.tkv (tool hỏi đáp ngôn ngữ)
projects/            19 công cụ thật viết bằng .tkv
examples/            chương trình mẫu + stdlib/
docs/                toàn bộ tài liệu (xem bảng dưới)
packaging/           nuspec NuGet, MSBuild props/targets, pack.ps1
assets/              sơ đồ, demo HTML, ảnh xem trước
build/               thư mục sinh ra — không commit
```

| Tài liệu | Nội dung |
|---|---|
| `docs/REFERENCE.md` | **Tài liệu duy nhất.** Cú pháp + hành vi + khác biệt với Python cho từng builtin |
| `docs/HANDBOOK.md` | Sổ tay song ngữ + những ràng buộc hay cắn nhất |
| `docs/HANDBOOK.vi.md` | Sổ tay đầy đủ 10 chương (tiếng Việt) |
| `docs/TUTORIAL.md` | Hướng dẫn lập trình theo từng chương |
| `docs/ARCHITECTURE.md` | Quy trình compiler, sổ file hệ thống |
| `docs/COMPARISON-PYTHON.md` | Chỗ khác biệt với CPython |
| `docs/PLAN.md` | Danh sách gap, xếp theo độ khó |
| `docs/REPOSITORY-NOTES.md` | Nhật ký kỹ thuật: từng bug tìm ra và cách chứng minh |
| `docs/ROADMAP.md`, `docs/STRATEGY.md` | Roadmap sản phẩm và định vị |
| `docs/llms.txt` | Bản tóm tắt ngắn gọn cho máy đọc |

## 4. Dành cho agent và người mới: hỏi tool đừng nhớ

Chi tiết rất nhiều, và "tài liệu" trước đây đã từng sai. Tool viết **bằng
TokenVector** và là nguồn duy nhất cho các quy tắc ngôn ngữ:

```powershell
cd D:\TokenVector
powershell -File tools\build_tkv_guide.ps1

dist\bin\tkv_guide.exe rules              # những ràng buộc thật sự cắn người viết
dist\bin\tkv_guide.exe find sorted        # cú pháp + khác biệt với Python
dist\bin\tkv_guide.exe names iter         # builtin đã đăng ký, theo module
dist\bin\tkv_guide.exe lint my_file.tkv   # bẫy mà compiler bỏ qua khi biên dịch
dist\bin\tkv_guide.exe verify my_file.tkv # in đúng 2 lệnh build + chạy
```

`verify` chỉ **in** hai lệnh đó — TokenVector chưa khuởng được tiến trình khác
nên tool không tự build được. Hãy chạy cả hai rồi đọc kết quả.

> **Build xanh không có nghĩa chương trình đúng.** Đã có bug biên dịch thành
> công rồi trả về **giá trị sai** mà không báo lỗi. Luôn build **và chạy**.

## 5. Hành vi đáng chú ý (đều đã probe, không giả định)

- f-string `f"{n}"`, `f"{n:05d}"`, `f"{v:.2f}"`, `.format()` và chuỗi
  `"""ba nháy"""` **đều chạy được**.
- `str(x)` nhận **mọi biểu thức**: `str(a + b)`, `str(len(xs) + 1)`. Chỉ
  `fmt_float(v, n)` mới bắt buộc `v` là một biến đơn.
- Biến cục bộ trong thân hàm **không được** annotate kiểu (`x = 1`, không phải
  `x: "i32" = 1`); kiểu được suy ra từ vế phải.
- Regex nhận **đầu vào trước**: `re_search(pattern, s)`. Tên là `re_match` /
  `re_search` / `re_fullmatch` / `re_sub` / `re_split` / `re_findall`.
  `re_findall` trả về **cả match**, không phải group.
- `next(it, default)` đòi `default` cùng kiểu với phần tử.
- **`except RuntimeError:` cũng bắt `StopIteration`** — cả hai đều ánh xạ
  `System.InvalidOperationException`. Muốn kiểm tra đã hết dữ liệu thì dùng
  `next(it, default)`.
- `hash()` là FNV-1a, khác Python. Dùng làm khoá được, nhưng **không** cho ra
  cùng giá trị.
- Ép kiểu container xảy ra ở điểm gọi, nên truyền list literal cho tham số
  `list[i32]` vẫn chạy.
- `print` đi qua `Console::WriteLine`; khi redirect, .NET mặc định ghi
  **UTF-16LE**, PowerShell 5.1 hiện thành `?`. Dùng `--file out.txt` với
  `tkv_guide`, hoặc `path_write_text` trong tool của bạn.
- **BOM UTF-8 trong file nguồn bị từ chối** (`U+FEFF`). `Set-Content -Encoding
  UTF8` của PowerShell 5.1 có ghi BOM — hãy dùng `utf8NoBOM` hoặc
  `[System.IO.File]::WriteAllText`.

## 6. Giới hạn đã biết

Đã probe; danh sách xếp theo độ khó nằm ở `docs/PLAN.md`.

- **Không có `subprocess`** — chương trình không thể khởi chạy tiến trình khác.
  (Đây là lý do `tkv_guide verify` chỉ in lệnh.)
- **Bước slice âm** — `a[::-1]` và `a[1:-1]` bị từ chối; bước dương thì được
  (`a[::2]`, `a[1:5:2]`).
- Không có `slice()` dạng hàm, không có tham số keyword-only / positional-only.
- **Biểu thức điều kiện 2 nhánh khác kiểu** (`i32 if c else f64`) biên dịch
  được rồi trả về **con trỏ rác**. Cả hai nhánh phải cùng kiểu.
- Field container của record nên khai `list[int]` chứ không phải `list[i32]`
  khi nạp từ list literal.

## 7. Tương tác

- **Mọi assembly .NET / NuGet**: `__tkv_extern_class__` cho constructor, method
  và property; `__tkv_extern_pinvoke__` cho P/Invoke; FFI C động qua
  `LoadLibraryA`/`GetProcAddress`.
- **Đồng thời**: `thread_spawn` / `thread_join` dùng thread pool của .NET, không
  khoá toàn cục.
- **Import xuyên assembly** được hỗ trợ qua `__tkv_extern_class__`.

## 8. Build lại compiler

Không có gì để build. `dist\tkvc-tv.exe` **được sinh từ nguồn trong chính repo
này** và được tạo lại bởi vòng tự biên dịch:

```powershell
tools\vong.exe     # gộp compiler_bootstrap\ rồi biên dịch hai lần
                   # in IL_IDENTICAL khi fixpoint đóng
```

Sau khi sửa bất cứ thứ gì dưới `compiler_bootstrap/`, chạy `tools\vong.exe`
cho tới khi in `IL_IDENTICAL` (`IL KHAC NHAU` nghĩa là compiler đã tự nâng cấp
— chạy lại là đúng), rồi `tools\testkit_gate.ps1`.

---

*Giấy phép: xem `LICENSE`. Tài liệu roadmap và chiến lược nằm ở
`docs/ROADMAP.md` và `docs/STRATEGY.md`; lịch sử kỹ
thuật nằm ở `docs/REPOSITORY-NOTES.md`.*
