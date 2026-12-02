# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

- Với mã cũ, khi truyền list rỗng `[]`, `len(transactions) == 0 != 1` nên bỏ qua nhánh cơ sở và chạy xuống dòng `if transactions[0] > largest(transactions[1:]):`. Truy cập `transactions[0]` trên list rỗng gây lỗi **`IndexError: list index out of range`**.
- **Cách sửa cơ sở**: Thêm nhánh kiểm tra list rỗng `if not transactions: return None` trước nhánh `if len(transactions) == 1: return transactions[0]`. Khi đó list rỗng trả `None`, còn list một phần tử vẫn trả `transactions[0]`.

## 2. Cây lời gọi

- Với `[1, 2, 3]` (tăng dần): mỗi tầng điều kiện `transactions[0] > largest(transactions[1:])` đều sai nên phải gọi `largest(transactions[1:])` **2 lần** (1 lần trong `if`, 1 lần ở `return`):
  ```text
  largest([1, 2, 3])
  ├── largest([2, 3])
  │   ├── largest([3]) -> 3
  │   └── largest([3]) -> 3  (trả 3)
  └── largest([2, 3])
      ├── largest([3]) -> 3
      └── largest([3]) -> 3  (trả 3)
  ```
- Với `[3, 2, 1]` (giảm dần): mỗi tầng `transactions[0]` luôn lớn hơn phần còn lại nên `if` đúng và `return transactions[0]` ngay, mỗi tầng chỉ gọi đệ quy **1 lần**:
  ```text
  largest([3, 2, 1])
  └── largest([2, 1])
      └── largest([1]) -> 1  (trả 2 -> trả 3)
  ```

| List | Số lời gọi |
|---|---|
| `[1, 2, 3]` | `7` |
| `[3, 2, 1]` | `3` |

## 3. Số lời gọi đo được với list tăng dần

Với list tăng dần độ dài `n`, mã cũ tạo cây nhị phân đầy đủ với tổng số lời gọi là `2^n - 1`:

| Độ dài | Số lời gọi |
|---|---|
| 10 | `1.023` |
| 15 | `32.767` |
| 20 | `1.048.575` |

Vì sao list giảm dần nhanh: Ở list giảm dần, phần tử đầu luôn lớn nhất nên điều kiện `transactions[0] > largest(transactions[1:])` luôn đúng, hàm trả về ngay ở nhánh `if` và không bao giờ gọi lại `largest(transactions[1:])` lần thứ hai (chỉ tốn `n` lời gọi thay vì `2^n - 1`).

## 4. Phần ghép mới; số lời gọi; Big-O

- **Phần ghép mới** (lưu kết quả đệ quy vào biến `rest_best` để chỉ gọi 1 lần):
  ```python
  rest_best = largest(transactions[1:])
  if transactions[0] > rest_best:
      return transactions[0]
  return rest_best
  ```
- **Số lời gọi sau khi sửa**: Với list độ dài `n` (`n >= 1`), hàm chỉ gọi đúng **`n`** lần (không phụ thuộc thứ tự tăng hay giảm).
- **Big-O thời gian**: **`O(n)`** về số lời gọi đệ quy và số phép so sánh (nếu tính thêm chi phí tạo lát cắt `transactions[1:]` ở mỗi tầng thì tổng thời gian sao chép là `O(n²)`).

## 5. Chi phí sao chép lát cắt

- Ở lời gọi có `k` phần tử, lát cắt `transactions[1:]` tạo một list mới dài **`k - 1`** phần tử.
- Với list dài `n`, tổng số phần tử được sao chép qua tất cả các tầng là: `(n - 1) + (n - 2) + ... + 1 + 0 = n(n - 1) / 2`.
- Khi `n` chỉ vài trăm (ví dụ `n = 300`), số phần tử sao chép là `44.850`, hoàn toàn nhỏ và chạy tức thời trong vài phần nghìn giây (lưu ý không để `n` chạm giới hạn độ sâu đệ quy ~`1.000` của Python).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` (list rỗng) | `None` | `None` |
| `[75000]` (một phần tử) | `75000` | `75000` |
| `[10000, 20000, ..., 300000]` (30 phần tử tăng dần) | `300000` (trong < 1 giây) | `300000` |
| `[500000, 1200000, 300000, 1200000]` (hai giao dịch lớn nhất bằng nhau) | `1200000` | `1200000` |
