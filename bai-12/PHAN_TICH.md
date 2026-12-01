# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | Chuỗi độ phức tạp (`str`) | Một nhãn chuẩn trong `SUPPORTED` | Chấp nhận cách viết ở Bẫy 1. Trả `None` nếu lớp không được hỗ trợ. |
| `estimate_steps(complexity, n)` | Chuỗi độ phức tạp, số lượng `n` (`int`) | Số bước nguyên, ít nhất 1 | Trả `None` nếu lớp không được hỗ trợ hoặc `n <= 0`. Với `n = 1`, hai lớp logarit đều cho 1. Bình phương của 2.000.000 là 4.000.000.000.000 bước. |
| `growth_ratio(complexity, n1, n2)` | Chuỗi độ phức tạp, hai số lượng nguyên | Tỉ số bước làm tròn 1 chữ số thập phân | Trả `None` nếu một trong hai ước lượng là `None`. |
| `fits_window(complexity, n, steps_per_second, seconds)` | Chuỗi độ phức tạp và ba số nguyên | Báo kịp hoặc báo số bước vượt giới hạn. | Với `n <= 0`, báo lỗi số lượng trước. Nếu chỉ sai độ phức tạp, báo tên lớp theo chuỗi gốc sau khi cắt khoảng trắng hai đầu. |

## 2. Các bước chuẩn hóa

| Cách viết | 1. Bỏ khoảng trắng | 2. Đổi `o` đầu thành `O` | 3. Đổi `N` thành `n` | 4. Đổi `²` thành `^2` | 5. Nhãn chuẩn |
|---|---|---|---|---|---|
| `" o(log N) "` | `o(logN)` | `O(logN)` | `O(logn)` | `O(logn)` | `O(log n)` |
| `"O( n log n )"` | `O(nlogn)` | `O(nlogn)` | `O(nlogn)` | `O(nlogn)` | `O(n log n)` |
| `"O(n²)"` | `O(n²)` | `O(n²)` | `O(n²)` | `O(n^2)` | `O(n^2)` |

So sánh với các nhãn trong `SUPPORTED` sau khi bỏ khoảng trắng ở nhãn. Không có nhãn khớp thì trả `None`.

## 3. Mã giả của estimate_steps

```text
Nếu n <= 0 → trả None
nhãn ← normalize(complexity)
O(1)        → trả 1
O(log n)    → trả max(1, halvings(n))
O(n)        → trả n
O(n log n)  → trả max(1, n × halvings(n))
O(n^2)      → trả n × n
Nhãn khác   → trả None
```

`halvings` chia nguyên và đếm đúng theo đề. Phép tính số nguyên tránh sai số làm tròn của logarit số thực.

## 4. growth_ratio của O(n) và O(log n)

`O(n)` có đúng `n` bước nên tỉ số trước khi làm tròn là `n2 / n1`. Với `O(log n)`, khi `n` đã lớn, nhân `n` lên vài lần chỉ thêm một ít lượt chia nên tỉ số gần 1. Từ 1.000 lên 10.000 có 9 và 13 lượt chia, cho tỉ số làm tròn là 1,4.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | `O(log n)` | Mỗi lượt giảm `n` còn một nửa lấy phần nguyên. |
| `estimate_steps` | `O(log n)` cho hai lớp logarit, `O(1)` cho ba lớp còn lại theo `n` | Chỉ hai lớp logarit gọi `halvings`. Lớp `O(n^2)` tính ước lượng bằng một phép nhân. |

Với 2.000.000 dữ liệu, công cụ tính `2_000_000 * 2_000_000` bằng một phép nhân, nên trả kết quả ngay.
