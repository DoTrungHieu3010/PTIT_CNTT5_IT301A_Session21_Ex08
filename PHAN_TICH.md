# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

```text
Chỉ số k :  0   1   2    3    4    5    6    7    8    9   10
prefix[k]:  0  42  80  131  191  266  346  393  432  487  550
```

- Với **"ngày 3 đến 5"**, mã hiện tại tính `prefix[5] - prefix[3] = 266 - 131 = 135`.
- Vì `prefix[5] - prefix[3]` bằng tổng đoạn `revenue[3:5]`, phép trừ này thực chất chỉ cộng **ngày 4 và ngày 5** (`60 + 75 = 135`), bị bỏ sót hoàn toàn **ngày 3** (`51`).

## 2. Đổi ngày sang vị trí

Vì ngày đếm từ `1` (ngày `d` nằm ở chỉ số `d - 1` trong `revenue`) và khoảng tính **cả hai đầu**:

| Trên lịch | Đoạn `revenue[lo:hi]` | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (`lo = 2`, `hi = 5`) | `prefix[5] - prefix[2]` |
| ngày `first_day` đến `last_day` | `revenue[first_day - 1 : last_day]` (`lo = first_day - 1`, `hi = last_day`) | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- **Vì sao mã cũ ra `0` cho mọi khoảng một ngày?** Khi `first_day == last_day == d`, mã cũ tính `prefix[d] - prefix[d]`, hai số giống hệt nhau trừ đi luôn bằng `0`.
- **Sau khi sửa:** `period_total(prefix, 1, 1)` trừ hai phần tử `prefix[1] - prefix[0] = 42 - 0 = 42` (đúng doanh thu ngày 1).

## 4. Không truy cập ngoài mảng

- Mảng `prefix` có độ dài `n + 1` nên các chỉ số hợp lệ là từ `0` đến `n`.
- Khi `1 <= first_day <= last_day <= n`:
  - Chỉ số thứ nhất `last_day` thỏa `1 <= last_day <= n` (hợp lệ).
  - Chỉ số thứ hai `first_day - 1` thỏa `0 <= first_day - 1 <= n - 1` (hợp lệ).
- Do đó công thức `prefix[last_day] - prefix[first_day - 1]` **không bao giờ** truy cập ngoài phạm vi mảng.
- Khi `first_day = 1`, phần tử được dùng để trừ là **`prefix[0]`** (bằng `0`, đóng vai trò mốc cộng dồn ban đầu).

## 5. Vì sao chậm

- **Dòng gây chậm:** dòng `prefix = build_prefix(revenue)` đặt **bên trong** vòng lặp `for first_day, last_day in queries:` của hàm `answer_all`, khiến mảng cộng dồn bị dựng lại từ đầu cho mỗi câu hỏi.
- **Số phép cộng với `n = 20.000` ngày và `q = 20.000` câu hỏi:**
  - **Mã hiện tại:** mỗi câu hỏi chạy `build_prefix` tốn `20.000` phép cộng → tổng cộng `20.000 × 20.000 = 400.000.000` (400 triệu) phép cộng.
  - **Sau khi sửa:** chỉ gọi `build_prefix` đúng **1 lần** trước vòng lặp → chỉ còn **`20.000`** phép cộng (cộng thêm `20.000` phép trừ $O(1)$ để trả lời các câu hỏi).

## 6. Khi dữ liệu thay đổi

Nếu doanh thu của một ngày `d` bị sửa sau khi đã dựng `prefix`, thì các giá trị từ `prefix[d]` đến `prefix[n]` sẽ bị **cũ (không còn khớp với `revenue`)**. Khi đó mọi câu hỏi có chứa ngày `d` đều sẽ trả về tổng **sai** theo số liệu cũ. Muốn trả lời đúng trở lại, phải dựng lại mảng cộng dồn (hoặc cập nhật lại từ `prefix[d]` đến cuối mảng).

## 7. Độ phức tạp trước và sau khi sửa

Gọi $n$ là số ngày (`len(revenue)`) và $q$ là số câu hỏi (`len(queries)`):

- **Trước khi sửa:** **$O(q \cdot n)$** — vì mỗi câu hỏi trong $q$ câu đều gọi `build_prefix` tốn $O(n)$.
- **Sau khi sửa:** **$O(n + q)$** — dựng `prefix` một lần tốn $O(n)$, sau đó mỗi câu hỏi trong $q$ câu chỉ tốn $O(1)$ (một phép trừ), tổng phần trả lời là $O(q)$.

## 8. Bộ dữ liệu thử

Thử trên `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

| Trường hợp / Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `[(1, 1)]` | `['Ngày 1 đến 1: 42 triệu đồng']` | `['Ngày 1 đến 1: 42 triệu đồng']` |
| Một ngày cuối: `[(10, 10)]` | `['Ngày 10 đến 10: 63 triệu đồng']` | `['Ngày 10 đến 10: 63 triệu đồng']` |
| Cả kỳ: `[(1, 10)]` | `['Ngày 1 đến 10: 550 triệu đồng']` | `['Ngày 1 đến 10: 550 triệu đồng']` |
| Hai ngày liền nhau: `[(4, 5)]` | `['Ngày 4 đến 5: 135 triệu đồng']` (`60 + 75`) | `['Ngày 4 đến 5: 135 triệu đồng']` |
| Danh sách câu hỏi rỗng: `[]` | `[]` | `[]` |
