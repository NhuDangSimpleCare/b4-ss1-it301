# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | `complexity: str` (chuỗi biểu diễn độ phức tạp) | `str` thuộc `SUPPORTED`: `"O(1)"`, `"O(log n)"`, `"O(n)"`, `"O(n log n)"`, `"O(n^2)"` | Bẫy 1 (`" o(log N) "`, `"O( n log n )"`, `"O(n²)"`): trả về dạng chuẩn tương ứng (`"O(log n)"`, `"O(n log n)"`, `"O(n^2)"`). Bẫy 2 (`"O(n^3)"`, `"O(2^n)"`): trả về `None`. |
| `estimate_steps(complexity, n)` | `complexity: str`, `n: int` (số lượng dữ liệu) | `int` (số bước ước lượng $\ge 1$, tính bằng số nguyên chính xác) | Bẫy 1: chuẩn hóa trước khi tính. Bẫy 2: trả về `None`. Bẫy 3 (`n = 1` với `O(log n)` hoặc `O(n log n)`): trả về `1`. Bẫy 4 (`n <= 0`): trả về `None`. Bẫy 5 (`n = 2.000.000`, `O(n^2)`): trả về số nguyên chính xác `4000000000000`. |
| `growth_ratio(complexity, n1, n2)` | `complexity: str`, `n1: int`, `n2: int` | `float` là `round(steps_2 / steps_1, 1)` (vd: `100.0`, `1.4`) | Bẫy 1: chuẩn hóa trước khi tính. Bẫy 2 (không hỗ trợ) hoặc Bẫy 4 (`n1 <= 0` hoặc `n2 <= 0`): trả về `None`. Bẫy 3 (`n1 = 1`): mẫu số là `1`, không bị chia cho 0. |
| `fits_window(complexity, n, steps_per_second, seconds)` | `complexity: str`, `n: int`, `steps_per_second: int`, `seconds: int` | `str`: `"Kịp: cần khoảng X bước, khung giờ cho phép Y bước."` hoặc `"Không kịp: cần khoảng X bước, vượt Z bước."` | Bẫy 1: chuẩn hóa để tính bình thường. Bẫy 2: `"Không hỗ trợ độ phức tạp <chuỗi bỏ khoảng trắng hai đầu>."`. Bẫy 4 (`n <= 0`): `"Số lượng dữ liệu phải lớn hơn 0."`. Bẫy 5: dùng số nguyên nên tính đúng vượt `3928000000000` bước. |

## 2. Các bước chuẩn hóa

Thứ tự các bước chuẩn hóa trong `normalize(complexity)`:
1. **Bước 1 — Bỏ mọi khoảng trắng:** tách theo khoảng trắng rồi nối lại (`"".join(complexity.split())`).
2. **Bước 2 — Đưa về chữ thường:** gọi `.lower()` (biến `O` thành `o`, `N` thành `n`, `LOG` thành `log`).
3. **Bước 3 — Chuẩn hóa ký hiệu bình phương:** thay `"²"` thành `"^2"`.
4. **Bước 4 — Ánh xạ sang dạng chuẩn trong `SUPPORTED`:** tra bảng `{"o(1)": "O(1)", "o(logn)": "O(log n)", "o(n)": "O(n)", "o(nlogn)": "O(n log n)", "o(n^2)": "O(n^2)"}`; không có thì trả về `None`.

| Cách viết | Sau bước 1 (bỏ khoảng trắng) | Sau bước 2 (chữ thường) | Sau bước 3 (`²` -> `^2`) | Kết quả (bước 4) |
|---|---|---|---|---|
| `" o(log N) "` | `"o(logN)"` | `"o(logn)"` | `"o(logn)"` | `"O(log n)"` |
| `"O( n log n )"` | `"O(nlogn)"` | `"o(nlogn)"` | `"o(nlogn)"` | `"O(n log n)"` |
| `"O(n²)"` | `"O(n²)"` | `"o(n²)"` | `"o(n^2)"` | `"O(n^2)"` |

## 3. Mã giả của estimate_steps; vì sao dùng halvings

```text
HÀM estimate_steps(complexity, n):
    standard <- normalize(complexity)
    NẾU standard == None HOẶC n <= 0:
        TRẢ VỀ None

    NẾU standard == "O(1)":
        steps <- 1
    NGƯỢC LẠI NẾU standard == "O(log n)":
        steps <- halvings(n)
    NGƯỢC LẠI NẾU standard == "O(n)":
        steps <- n
    NGƯỢC LẠI NẾU standard == "O(n log n)":
        steps <- n * halvings(n)
    NGƯỢC LẠI:  // standard == "O(n^2)"
        steps <- n * n

    TRẢ VỀ max(1, steps)
```

**Vì sao phải dùng lại `halvings` thay vì tự tính `log`:**
- Theo quy ước của Lesson 02 và bảng ước lượng trong đề, lớp `O(log n)` được định nghĩa bằng **số lần chia đôi nguyên `n` cho đến khi còn 1** (ví dụ `halvings(1000000) = 19`, `halvings(1000) = 9`, `halvings(1) = 0`), chứ không phải giá trị thực $\log_2(n) \approx 19.93$ hay $\log_{10}(n)$.
- `halvings` chỉ dùng phép chia nguyên `// 2` và trả về `int`, tránh hoàn toàn sai số dấu phẩy động (`float`) và giới hạn biểu diễn khi làm việc với các giá trị `n` rất lớn.

## 4. growth_ratio của O(n) và O(log n)

- **Với `O(n)`:** Số bước ước lượng bằng đúng `n`. Khi tăng dữ liệu từ `n1` lên `n2`, tỉ lệ tăng là $\frac{\text{steps}(n_2)}{\text{steps}(n_1)} = \frac{n_2}{n_1}$. Ví dụ từ `1.000` lên `10.000`, số bước tăng đúng `10.000 / 1.000 = 10.0` lần (tăng tuyến tính).
- **Với `O(log n)`:** Số bước là số lần chia đôi `halvings(n)`. Khi `n` tăng theo cấp số nhân (gấp 10 lần từ `1.000` lên `10.000`), số lần chia đôi chỉ **cộng thêm** một lượng hằng số nhỏ ($\approx \log_2(10) \approx 3.32$, cụ thể từ `halvings(1000) = 9` lên `halvings(10000) = 13`). Vì tử số chỉ lớn hơn mẫu số thêm vài đơn vị trong khi cả hai cùng tăng, tỉ số `13 / 9 = 1.444...` làm tròn thành **`1.4`**, rất gần `1`.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | `O(log n)` | Sau mỗi lượt lặp, giá trị `n` giảm đi một nửa (`n = n // 2`) cho đến khi `n <= 1`, nên số lượt lặp bằng $\lfloor \log_2 n \rfloor$. |
| `estimate_steps` | `O(log n)` | Với `O(1)`, `O(n)`, `O(n^2)` chỉ thực hiện các phép gán và nhân `O(1)`. Với `O(log n)` và `O(n log n)` có gọi `halvings(n)` tốn `O(log n)` (và `normalize` xử lý chuỗi ngắn độ dài hằng số trong `O(1)`). Tổng hợp theo trường hợp xấu nhất là `O(log n)`. |

**Vì sao công cụ ước lượng `O(n^2)` với `n = 2.000.000` vẫn chạy tức thì?**
- Vì hàm `estimate_steps("O(n^2)", 2000000)` **không chạy thuật toán $O(n^2)$ thật** (không có vòng lặp $4 \times 10^{12}$ lần), mà chỉ thực hiện đúng **một phép nhân** `n * n` trong thời gian **`O(1)`**, nên trả về `4000000000000` gần như ngay lập tức.
