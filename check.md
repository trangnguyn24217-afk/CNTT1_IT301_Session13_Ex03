# Phân tích lỗi: tra cứu cước chuyến Xanh SM (`TripLedger`)

## 1. Nội dung các ô sau năm lệnh `put`

Bảng có 8 ô. Chỉ số ô tính bằng `_index`; `put` dùng `append` nên chuyến thêm trước đứng trước trong ô.

| Ô | Nội dung |
|---|----------|
| 3 | `[["CX0017", 230000], ["CX0028", 61000]]` |
| 6 | `[["CX0001", 125000], ["CX0009", 0]]` |
| 7 | `[["CX0002", 48000]]` |
| 0, 1, 2, 4, 5 | rỗng |

Đã chạy thật để lấy kết quả này (`_size = 5`). `CX0099` rơi vào ô 5, là ô rỗng.

## 2. Chạy tay `get("CX0028")` với mã cũ

1. `_index("CX0028")` ra 3, lấy `bucket = [["CX0017", 230000], ["CX0028", 61000]]`.
2. `bucket` không rỗng, nên so `bucket[0][0] == "CX0028"`, tức `"CX0017" == "CX0028"`: sai.
3. Điều kiện `if` sai, chạy xuống `return None`.

Hàm chỉ xem cặp đầu tiên (`bucket[0]`). Cặp thứ hai chứa đúng `CX0028` không bao giờ được xét. Chuyến có trong bảng, nhưng code không đi tìm nó.

## 3. Điều gì quyết định chuyến nào tra được?

Đó là thứ tự thêm vào. `put` nối cặp mới vào cuối ô, nên chuyến thêm trước đứng đầu ô. Hàm cũ chỉ tra được chuyến đứng đầu ô:

- Ô 3: `CX0017` được thêm trước nên tra được; `CX0028` thêm sau nên bị bỏ sót.
- Ô 6: `CX0001` tra được; `CX0009` bị bỏ sót.

Điều này khớp với phản ánh của tổng đài: các chuyến bị báo "Không tìm thấy" luôn nằm chung ô với một chuyến thêm trước. Chuyến thứ hai, thứ ba, v.v. trong một ô đều bị mất, không riêng chuyến thứ hai.

## 4. Dòng nào làm `get("CX0099", -1)` trả `None`?

Dòng cuối của `get`:

```python
return None
```

Dòng này trả `None` cố định và bỏ qua tham số `default`. Đặc tả yêu cầu hết ô thì trả `default`. Cách sửa, vừa duyệt hết ô vừa trả `default`:

```python
def get(self, code, default=None):
    bucket = self._buckets[self._index(code)]
    for pair in bucket:
        if pair[0] == code:
            return pair[1]
    return default
```

## 5. Sau khi sửa `get`, `CX0009` đã đúng chưa?

Chưa. Chạy lại kịch bản (chỉ sửa `get`, chưa sửa `fare_message`):

```
Chuyến CX0001: 125.000đ
Không tìm thấy chuyến CX0009      <- vẫn sai
Chuyến CX0017: 230.000đ
Chuyến CX0028: 61.000đ            <- đã đúng
Không tìm thấy chuyến CX0099
```

`CX0028` đã đúng vì lỗi duyệt ô được sửa. `CX0009` vẫn sai vì lỗi thứ hai nằm ở `fare_message`:

```python
fare = ledger.get(code)
if fare:
```

`get` trả đúng `0`, nhưng `if fare:` coi `0` là sai và rẽ sang nhánh "Không tìm thấy". Cước 0 đồng bị nhầm với "không có chuyến".

Các giá trị khác cũng bị `if fare:` coi là "không có": `None`, `0.0`, `False`, chuỗi rỗng `""`, list/tuple/dict rỗng. Với sổ cước thì đáng lo nhất là `0` (chuyến khuyến mãi miễn phí). Chuyến cước âm (hoàn tiền) thì không bị ảnh hưởng, vì số âm khác 0 được coi là đúng.

## 6. Cách `fare_message` phân biệt chuyến 0 đồng với chuyến không có

So sánh hai cách:

**Cách A: `fare is None`**

```python
fare = ledger.get(code)
if fare is not None:
    ...
```

`None` không phải số nguyên, nên không thể trùng với bất kỳ cước nào, kể cả 0 và số âm.

**Cách B: `get(code, -1)` rồi so với `-1`**

Chạy được với dữ liệu hiện tại (không có cước âm), nhưng giá trị đánh dấu `-1` nằm trong miền cước hợp lệ nếu sau này có hoàn tiền. Một chuyến hoàn `-1` đồng sẽ bị nhầm thành "không có chuyến". Muốn dùng cách này phải chọn số đánh dấu nằm ngoài mọi cước có thể có, và phải nhớ cập nhật mỗi khi miền cước đổi.

**Kết luận:** chọn cách A, an toàn hơn khi có cước âm. Mã đã sửa dùng `if fare is not None:`. Nếu sau này `None` cũng trở thành giá trị cước hợp lệ, nên dùng một đối tượng đánh dấu riêng (`_MISSING = object()`). Màn hình kiểm tra dữ liệu vẫn có thể gọi `get(code, -1)`, miễn là `-1` không phải cước hợp lệ ở nơi đó.

## 7. Năm bộ dữ liệu thử (có trong `test_tra_cuu_chuyen.py`)

Dữ liệu nền: `CX0001=125000`, `CX0002=48000`, `CX0009=0`, `CX0017=230000`, `CX0028=61000`.

| # | Tình huống | Thao tác | Kết quả mong đợi |
|---|-----------|----------|------------------|
| 1 | Chuyến đầu ô | `get("CX0001")`, `get("CX0017")` | `125000`, `230000`; `fare_message` ra `Chuyến CX0001: 125.000đ` |
| 2 | Chuyến thứ hai, thứ ba cùng ô | `get("CX0028")`; thêm `CX0031=99000` (cũng rơi ô 3), rồi `get("CX0031")` | `61000`, `99000`; các dòng hiển thị `Chuyến CX0028: 61.000đ`, `Chuyến CX0031: 99.000đ` |
| 3 | Chuyến 0 đồng | `get("CX0009")`, `get("CX0009", -1)`, `fare_message` | `0`, `0` (không phải `-1`), `Chuyến CX0009: 0đ` |
| 4 | Mã không có, có và không có `default` | `get("CX0099")`, `get("CX0099", -1)`, `get("CX0039", -1)` (ô 3 đã có chuyến nhưng không có mã này), `fare_message("CX0099")` | `None`, `-1`, `-1`, `Không tìm thấy chuyến CX0099` |
| 5 | Bảng rỗng (kèm cước âm) | Bảng mới: `get("CX0001")`, `get("CX0001", -1)`, `fare_message`; thêm phần cước âm `put("CX0005", -15000)` | `None`, `-1`, `Không tìm thấy chuyến CX0001`; chuyến hoàn tiền tra được, hiển thị `Chuyến CX0005: -15.000đ` |

Trước khi sửa, 4/5 test đỏ (chỉ test 1 xanh). Sau khi sửa, cả 5 xanh.

## 8. Duyệt cả ô có làm tra cứu chậm đi không?

Không đáng kể. Với hàm băm rải đều, độ dài ô trung bình bằng hệ số tải α = số chuyến / số ô. Số cặp phải so sánh trung bình khi α = 0,5:

- Tra mã **không có**: duyệt hết ô, trung bình α = **0,5** phép so sánh.
- Tra mã **có**: trung bình 1 + α/2 = **1,25** phép so sánh.

Cả hai là hằng số, không phụ thuộc số chuyến: tra cứu vẫn O(1) trung bình. Bản cũ so sánh tối đa một cặp mỗi lần, bản mới chỉ thêm khoảng 0,25 phép so sánh cho mã có, và chỉ phụ thuộc α. Chi phí duyệt ô là cái giá bắt buộc để đúng; bản cũ nhanh hơn chút xíu chỉ vì nó bỏ sót dữ liệu.

Lưu ý: số trên là lý thuyết cho hàm băm rải đều. Mình thử đo trên 512 mã `CX` ngẫu nhiên, 1024 ô (α = 0,5) với đúng `_index` này: trung bình 1,34 phép so sánh cho mã có, 0,71 cho mã không có, hơi cao hơn lý thuyết vì hàm băm đa thức không rải hoàn toàn đều trên các mã gần nhau. Vẫn là vài phép so sánh. Nếu hệ số tải tăng cao thì ô dài ra, lúc đó cần tăng số ô (rehash), không liên quan đến lỗi này.

## 9. Tóm tắt

| Lỗi | Nguyên nhân gốc | Sửa |
|-----|-----------------|-----|
| Chuyến cùng ô bị báo không tìm thấy | `get` chỉ so cặp đầu `bucket[0]` | Duyệt hết các cặp trong ô |
| `get(code, -1)` trả `None` | `return None` cố định, bỏ qua `default` | `return default` |
| Chuyến 0 đồng bị báo không tìm thấy | `if fare:` coi `0` là sai | `if fare is not None:` |