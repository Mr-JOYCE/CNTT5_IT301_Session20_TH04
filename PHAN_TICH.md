# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem bảng cước** | Lựa chọn menu `"1"` (`str`) | In 4 bậc cước của loại xe đang chọn (`xe 4 chỗ` hoặc `xe 7 chỗ`), dạng `Bậc <b> (đến/trên <x.x> km): <đơn giá>/km`. | Không có |
| **2. Chọn loại xe** | Lựa chọn menu `"2"` (`str`), menu phụ `"4"` hoặc `"7"` (`str`, bỏ khoảng trắng hai đầu) | Cập nhật loại xe đang tính và in: `Đang tính cho xe <4/7> chỗ`. Menu chính lần sau cập nhật tiêu đề tương ứng. | Nhập khác `"4"`, `"7"`: `Lỗi: Loại xe phải là 4 hoặc 7` (giữ nguyên loại xe cũ). |
| **3. Tính cước một chuyến** | Lựa chọn menu `"3"` (`str`), quãng đường (`str`, từ `0.1` đến `999.9`, tối đa 1 chữ số thập phân) | In `<km> \| bậc <b> \| <cước>` (với `b` từ `1` đến `4`). **Bẫy 1 (đúng ngưỡng):** `10.0 km` ở `bậc 2` (`154.200đ`), `10.1 km` ở `bậc 3` (`155.560đ`) với xe 4 chỗ. **Bẫy 3:** tính lũy tiến theo từng bậc. | **Bẫy 2 (`0`, `0.0`, `1000`, `12.55`, `1,5`, `5.`, `.5`, `-3`, chữ, rỗng):** `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân`. |
| **4. Tính cước nhiều chuyến** | Lựa chọn menu `"4"` (`str`), chuỗi nhiều quãng đường cách nhau bởi `;` (`str`, bỏ qua phần rỗng) | In từng chuyến `<STT>. <km> \| bậc <b> \| <cước>` và dòng cuối `Tổng <n> chuyến: <cước>`. **Bẫy 5:** `100.000` chuyến xong trong dưới `2` giây. | Chuỗi không có chuyến nào (`" ; "`): `Lỗi: Chưa nhập chuyến nào`. **Bẫy 4 (có một chuyến sai):** không in chuyến nào và không in tổng; chỉ in `Lỗi: Chuyến thứ <k>: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân`. |
| **5. Thoát** | Lựa chọn menu `"5"` (`str`) | In `Tạm biệt!` và kết thúc chương trình. | Không có |
| **Chọn menu chính sai** | Chuỗi khác `"1"`–`"5"` (`str`) | Quay lại menu chính, không đổi loại xe. | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

### Luồng `main()` trong `main.py`
```text
Bước 1: car = "4"  # mặc định xe 4 chỗ
Bước 2: Lặp vô hạn:
    - Gọi show_menu(car)
    - Đọc choice = input("Chọn chức năng (1-5): ").strip()
    - Nếu choice == "1":
        + Gọi show_table(car)
    - Nếu choice == "2" (menu phụ):
        + In "4. Xe 4 chỗ" và "7. Xe 7 chỗ"
        + Đọc car_text = input("Chọn loại xe (4 hoặc 7): ")
        + Trong try/except ValueError:
            car = check_car(car_text)
            in "Đang tính cho <xe 4/7 chỗ>"
          (nếu lỗi: giữ nguyên car, in "Lỗi: <thông báo>")
    - Nếu choice == "3":
        + Đọc km_text = input("Quãng đường (km): ")
        + Trong try/except ValueError:
            tenths = parse_km(km_text)
            tier = tier_of(tenths)
            cost = fare(car, tenths)
            in "<km> | bậc <tier + 1> | <cước>"
          (nếu lỗi: in "Lỗi: <thông báo>")
    - Nếu choice == "4":
        + Đọc trips_text = input("Các quãng đường (cách nhau bằng dấu ;): ")
        + Trong try/except ValueError:
            rows = many_trips(car, trips_text)
            tính tổng và in từng chuyến + "Tổng <n> chuyến: <cước>"
          (nếu lỗi: không in chuyến nào hay tổng, chỉ in "Lỗi: <thông báo>")
    - Nếu choice == "5":
        + In "Tạm biệt!" và thoát vòng lặp
    - Khác:
        + In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

### Các hàm nghiệp vụ trong `cuoc_taxi.py` (không gọi `input`/`print`)
1. `check_car(text)`: bỏ khoảng trắng hai đầu; chỉ chấp nhận `"4"` hoặc `"7"`, sai ném `ValueError("Loại xe phải là 4 hoặc 7")`.
2. `parse_km(text)`: kiểm tra chặt định dạng số nguyên dương hoặc số thập phân đúng 1 chữ số sau dấu `.` (chữ số ASCII); quy đổi sang số nguyên `tenths` (đơn vị `0,1 km`) trong khoảng `1..9999`.
3. `tier_of(tenths)`: gọi trực tiếp `bisect_left(LIMITS, tenths)` (không `if`, không vòng lặp).
4. `fare(car, tenths)`: cộng dồn tiền của từng bậc đã đi qua đầy đủ (`0..tier - 1`) cộng phần quãng đường lẻ nằm trong bậc `tier`.
5. `many_trips(car, text)`: tách theo `;`, bỏ đoạn rỗng, kiểm tra rỗng thì báo `"Chưa nhập chuyến nào"`; duyệt và gọi `parse_km`, `tier_of`, `fare`; nếu chuyến thứ `k` lỗi thì ném `ValueError("Chuyến thứ <k>: <lỗi>")`.

## 3. bisect_left hay bisect_right: bảng bậc

Với `LIMITS = [10, 100, 300]` (đơn vị `0,1 km`, tương ứng `1.0`, `10.0`, `30.0` km) và quy tắc **"đến"** (đúng ngưỡng thuộc **bậc dưới**):

- **`bisect_left(LIMITS, x)`** trả về vị trí chèn **bên trái** của `x` (chỉ số đầu tiên `i` sao cho `LIMITS[i] >= x`). Do đó khi `x == LIMITS[k]`, hàm vẫn trả về `k` (tức **bậc `k + 1`**, bậc dưới) — **đúng đặc tả**.
- **`bisect_right(LIMITS, x)`** trả về vị trí chèn **bên phải** của `x` (chỉ số đầu tiên `i` sao cho `LIMITS[i] > x`). Khi `x == LIMITS[k]`, hàm trả về `k + 1` (đẩy nhầm sang **bậc `k + 2`**, bậc trên) — **sai tại mọi ngưỡng**.

| Quãng đường (km) | Giá trị `tenths` | `bisect_left` (chỉ số / bậc) | `bisect_right` (chỉ số / bậc) | Đúng đặc tả? |
|---:|---:|---|---|---|
| `1.0` | `10` | `0` / **Bậc 1** | `1` / Bậc 2 | **`bisect_left` đúng** |
| `1.1` | `11` | `1` / **Bậc 2** | `1` / Bậc 2 | Cả hai giống nhau |
| `10.0` | `100` | `1` / **Bậc 2** | `2` / Bậc 3 | **`bisect_left` đúng** |
| `10.1` | `101` | `2` / **Bậc 3** | `2` / Bậc 3 | Cả hai giống nhau |
| `30.0` | `300` | `2` / **Bậc 3** | `3` / Bậc 4 | **`bisect_left` đúng** |
| `30.1` | `301` | `3` / **Bậc 4** | `3` / Bậc 4 | Cả hai giống nhau |

**Kết luận:** chọn **`bisect_left`**.

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

### Giải thuật `fare(car, tenths)` từng bước
1. Lấy bảng đơn giá `rates = RATES[car]` và bậc cuối `tier = tier_of(tenths)`.
2. Khởi tạo `total = 0`, mốc dưới `low = 0`.
3. Với mỗi bậc đã đi hết `idx` từ `0` đến `tier - 1`:
   - Phần quãng đường nằm trong bậc là `LIMITS[idx] - low` (đơn vị `0,1 km`).
   - Cộng tiền bậc đó: `total += (LIMITS[idx] - low) * rates[idx] // 10`.
   - Cập nhật `low = LIMITS[idx]`.
4. Cộng phần quãng đường còn lại trong bậc cuối `tier`:
   - `total += (tenths - low) * rates[tier] // 10`.
5. Trả về `total`.

### Chạy tay chuyến `12.5 km` (xe 4 chỗ, `RATES["4"] = [12000, 15800, 13600, 11000]`)
- `tenths = 125` → `tier = bisect_left([10, 100, 300], 125) = 2` (Bậc 3).
- `idx = 0` (Bậc 1, từ `0` đến `10` = `1.0 km`): `(10 - 0) * 12000 // 10 = 12.000đ`, `low = 10`, `total = 12.000đ`.
- `idx = 1` (Bậc 2, từ `10` đến `100` = `9.0 km`): `(100 - 10) * 15800 // 10 = 142.200đ`, `low = 100`, `total = 154.200đ`.
- Bậc cuối `tier = 2` (Bậc 3, từ `100` đến `125` = `2.5 km`): `(125 - 100) * 13600 // 10 = 34.000đ`, `total = 188.200đ`.

**Kết quả:** **`188.200đ`** (nếu nhân sai cả chuyến với đơn giá bậc cuối sẽ ra `12,5 × 13.600 = 170.000đ`, sai lệch `18.200đ`).

### Vì sao lưu theo đơn vị `0,1 km` (số nguyên) thay vì `float`
- Số thực dấu phẩy động (`float`) biểu diễn nhị phân nên có sai số nhỏ ở nhiều số thập phân (ví dụ `10.1 - 10.0` ra `0.09999999999999964` thay vì `0.1`), dễ làm sai phép so sánh sát ngưỡng và gây lệch tiền khi nhân/làm tròn.
- Lưu số nguyên theo đơn vị `0,1 km` giúp mọi phép trừ, so sánh ngưỡng và nhân đơn giá đều **chính xác tuyệt đối**; đồng thời mọi đơn giá đều là bội số của `10` (thực tế bội của `100`) nên phép chia nguyên `// 10` không làm mất phần dư.

## 5. Thêm bậc mới; Big-O

### Khi thêm một bậc mới vào bảng cước
Giả sử Vinasun bổ sung bậc trên `50.0 km`:
- **Với cách dùng `bisect_left` + `LIMITS`/`RATES`:** chỉ cần **sửa dữ liệu** — thêm `500` vào cuối `LIMITS` (`[10, 100, 300, 500]`) và thêm đơn giá bậc 5 vào từng list trong `RATES["4"]`, `RATES["7"]`. **Không phải sửa dòng logic nào** trong `tier_of`, `fare`, `many_trips` hay `show_table`.
- **So với chuỗi `if … elif`:** phải thêm nhánh `elif`, sửa điều kiện cũ, rất dễ nhầm lẫn dấu `<`/`<=` và phải sửa đồng thời cả phần tra bậc, phần tính tiền lẫn phần hiển thị bảng cước.

### Độ phức tạp (Big-O)
Gọi `B = len(LIMITS)` là số ngưỡng bậc (`B = 3` trong bài) và `N` là số chuyến:
- **Tra bậc `tier_of(tenths)`:** **O(log B)** nhờ tìm kiếm nhị phân `bisect_left` trên danh sách ngưỡng đã xếp tăng dần (với `B` hằng số nhỏ thì thực tế là **O(1)**). Bộ nhớ phụ **O(1)**.
- **Tính cước `fare(car, tenths)`:** **O(B)** (vòng lặp tối đa `B` lần; với `B` hằng số thì là **O(1)**).
- **Tính nhiều chuyến `many_trips(car, text)`:** **O(N · B)**, tức **O(N)** khi `B` cố định, bộ nhớ **O(N)** để chứa kết quả. Vì vậy `100.000` chuyến chạy dễ dàng trong dưới `2` giây.
