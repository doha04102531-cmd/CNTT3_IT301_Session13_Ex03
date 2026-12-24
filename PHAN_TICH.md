# Phân tích lỗi: tra cước chuyến đi

## 1. Chạy tay kịch bản (mã hiện tại)

Với bảng băm `capacity = 8`, hàm `_index` đưa `CX0001`, `CX0009` vào ô 6; `CX0002` vào ô 7; `CX0017`, `CX0028` vào ô 3.

| Lệnh | Ô 6 | Ô 3 |
|---|---|---|
| `put("CX0001", 125000)` | `[["CX0001", 125000]]` | `[]` |
| `put("CX0002", 48000)` | `[["CX0001", 125000]]` | `[]` |
| `put("CX0009", 0)` | `[["CX0001", 125000], ["CX0009", 0]]` | `[]` |
| `put("CX0017", 230000)` | `[["CX0001", 125000], ["CX0009", 0]]` | `[["CX0017", 230000]]` |
| `put("CX0028", 61000)` | `[["CX0001", 125000], ["CX0009", 0]]` | `[["CX0017", 230000], ["CX0028", 61000]]` |

Sau năm lệnh `put`:
- **Ô 6:** `[["CX0001", 125000], ["CX0009", 0]]`
- **Ô 3:** `[["CX0017", 230000], ["CX0028", 61000]]`

## 2. Chạy tay get("CX0028") với mã hiện tại

1. `self._index("CX0028")` trả về `3`.
2. `bucket = self._buckets[3]` là `[["CX0017", 230000], ["CX0028", 61000]]`.
3. Lệnh `if bucket and bucket[0][0] == code:` chỉ kiểm tra **cặp đầu tiên** `bucket[0]` là `["CX0017", 230000]`.
   - `"CX0017" == "CX0028"` cho kết quả `False`.
4. Hàm **không xem** cặp thứ hai `bucket[1]` là `["CX0028", 61000]`.
5. Không có vòng lặp để duyệt tiếp các phần tử còn lại trong ô nên hàm rơi xuống dòng `return None`, dù chuyến `CX0028` vẫn nằm trong bảng ở ô 3.

## 3. Chuyến nào tra được trong cùng một ô

Trong mã hiện tại, **thứ tự thêm vào ô** quyết định chuyến nào tra được: chỉ **chuyến được thêm đầu tiên** (nằm ở `bucket[0]`) mới được `get` xét tới.

Cụ thể ở ô 3: `CX0017` được `put` trước nên nằm ở `bucket[0]` và tra được; `CX0028` xảy ra va chạm nên bị `append` vào `bucket[1]`, không bao giờ được kiểm tra nên luôn báo không tìm thấy.

## 4. Dòng làm default bị bỏ qua

Trong `TripLedger.get(self, code, default=None)`, dòng `return None` luôn trả về giá trị cố định `None` thay vì tham số `default`, khiến `ledger.get("CX0099", -1)` trả `None` thay vì `-1`.

Sửa lại theo đúng đặc tả: duyệt hết các cặp trong `bucket`, gặp mã trùng thì trả cước, duyệt hết không thấy thì trả `default`:

```python
def get(self, code, default=None):
    bucket = self._buckets[self._index(code)]
    for pair in bucket:
        if pair[0] == code:
            return pair[1]
    return default
```

## 5. if fare: và chuyến 0 đồng

- Nếu **chỉ sửa `get`** (chưa sửa `fare_message`) rồi chạy lại kịch bản, `CX0009` **vẫn chưa hiện đúng**: dù `ledger.get("CX0009")` đã trả về `0`, `fare_message(ledger, "CX0009")` vẫn in `"Không tìm thấy chuyến CX0009"`.
- Nguyên nhân: `if fare:` trong Python kiểm tra tính đúng/sai (truthiness). Số nguyên `0` bị coi là `False`, nên nhánh trả chuỗi cước bị bỏ qua và hàm rơi xuống dòng `"Không tìm thấy chuyến " + code`.
- Các giá trị khác trong Python cũng bị `if fare:` coi là sai ("không có"): `None`, `False`, `0.0`, chuỗi rỗng `""`, list rỗng `[]`, tuple rỗng `()`, dict rỗng `{}`, set rỗng `set()`.

## 6. Hai cách phân biệt 0 đồng với không có

- **Cách 1 (`fare is None`):** gọi `fare = ledger.get(code)` (mặc định trả `None` khi không có khóa) và kiểm tra `if fare is not None:`.
- **Cách 2 (`get(code, -1)` rồi so với `-1`):** gọi `fare = ledger.get(code, -1)` và kiểm tra `if fare != -1:`.

**So sánh khi sau này có cước âm (hoàn tiền):**
- Cách 1 (`fare is None`) **an toàn hơn**, vì `None` là giá trị đánh dấu nằm ngoài miền số nguyên của cước. Mọi số nguyên — dương, `0`, hay âm (kể cả `-1`) — đều thỏa mãn `fare is not None`.
- Cách 2 **không an toàn** nếu có cước âm: nếu phát sinh chuyến hoàn tiền đúng `-1` đồng, `ledger.get(code, -1)` sẽ trả về `-1` và chương trình hiểu nhầm là "không tìm thấy chuyến".

## 7. Chi phí duyệt cả ô

Với hàm băm rải đều, việc sửa `get` để duyệt cả ô **không làm tra cứu chậm đi đáng kể**, vì mỗi ô chỉ chứa rất ít cặp và thời gian tra cứu trung bình vẫn là `O(1 + α)` (hằng số `O(1)` khi hệ số tải `α` nhỏ).

Khi hệ số tải $\alpha = n / m = 0{,}5$:
- **Tra cứu không có trong bảng (unsuccessful search):** phải duyệt hết ô, trung bình so sánh $\alpha = 0{,}5$ cặp.
- **Tra cứu có trong bảng (successful search):** theo lý thuyết bảng băm chaining, trung bình so sánh xấp xỉ $1 + \alpha / 2 = 1 + 0{,}25 = 1{,}25$ cặp (chính xác là $1 + \frac{\alpha}{2} - \frac{\alpha}{2n}$).

Do đó, chi phí duyệt cả ô khi `α = 0,5` chỉ khoảng 0,5 đến 1,25 phép so sánh — không đáng kể.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chuyến đầu ô: `[("CX0002", 48000)]`, gọi `get("CX0002")` và `fare_message(..., "CX0002")` | `48000` và `"Chuyến CX0002: 48.000đ"` | `48000` và `"Chuyến CX0002: 48.000đ"` |
| Chuyến thứ hai, thứ ba trong cùng ô 6: `[("CX0001", 125000), ("CX0009", 0), ("CX0012", 50000)]`, gọi `get("CX0009")` và `get("CX0012")` | `0` và `50000` | `0` và `50000` |
| Chuyến 0 đồng: `[("CX0001", 125000), ("CX0009", 0)]`, gọi `fare_message(..., "CX0009")` | `"Chuyến CX0009: 0đ"` | `"Chuyến CX0009: 0đ"` |
| Mã không có (với và không có `default`): `[("CX0001", 125000)]`, gọi `get("CX0099")`, `get("CX0099", -1)`, `fare_message(..., "CX0099")` | `None`, `-1`, `"Không tìm thấy chuyến CX0099"` | `None`, `-1`, `"Không tìm thấy chuyến CX0099"` |
| Bảng rỗng: `TripLedger()`, gọi `get("CX0001")`, `get("CX0001", "trống")`, `fare_message(..., "CX0001")` | `None`, `"trống"`, `"Không tìm thấy chuyến CX0001"` | `None`, `"trống"`, `"Không tìm thấy chuyến CX0001"` |
