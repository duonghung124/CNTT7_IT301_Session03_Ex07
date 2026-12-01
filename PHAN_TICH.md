# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

Hàm gọi từ years = 3 xuống 2 rồi 1. Khi quay lui, kết quả là:

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---:|---:|
| 1 (cơ sở) | 10.600.000 | 10.000.000 |
| 2 | 11.200.000 | 10.000.000 |
| 3 | 11.800.000 | 10.000.000 |

Mỗi năm mã cũ đều cộng 600.000đ vì tính lãi trên principal (số tiền gửi ban đầu). Đây là lãi đơn, không phải lãi kép. Năm 1 vẫn đúng vì số dư đầu năm 1 chính là principal. Sau 3 năm, kết quả thiếu 110.160đ so với ngân hàng.

## 2. Phần ghép đúng

Phải lấy số dư của năm trước làm cơ sở tính lãi cho năm hiện tại:

```python
previous = balance_after(principal, rate, years - 1)
return previous + previous * rate // 100
```

| Năm | Số dư đầu năm | Lãi trong năm | Số dư cuối năm |
|---|---:|---:|---:|
| 1 | 10.000.000 | 600.000 | 10.600.000 |
| 2 | 10.600.000 | 636.000 | 11.236.000 |
| 3 | 11.236.000 | 674.160 | 11.910.160 |

Kết quả đúng sau 3 năm là 11.910.160đ. Phép chia nguyên // làm tròn xuống ngay trong mỗi năm.

## 3. years = 0 và cơ sở đúng

Trong mã cũ, years = 0 không thỏa điều kiện years == 1. Lời gọi tiếp theo là balance_after(10000000, 6, -1), rồi years = -2, -3, ... Hàm không tiến đến cơ sở và cuối cùng báo RecursionError.

Sửa trường hợp cơ sở theo đầu vào hợp lệ nhỏ nhất:

```python
if years == 0:
    return principal
```

Khi gửi 0 năm, không có lãi, số dư bằng số tiền gửi ban đầu. Với years là số nguyên không âm, mỗi lần gọi giảm years đi 1, nên luôn tiến về 0.

## 4. Chạy tay history(10000000, 6, 2)

| Tầng (years) | Xử lý | Giá trị trả về |
|---|---|---|
| 0 | Gặp cơ sở, tạo list chứa tiền gốc | [10000000] |
| 1 | Gọi append(10600000), list trở thành [10000000, 10600000] | None |
| 2 | Nhận None từ tầng 1 và cố gọi append | AttributeError |

Phương thức list.append(x) thay đổi list tại chỗ nhưng trả về None. Vì vậy câu lệnh return history(...).append(...) khiến tầng 1 trả về None thay vì list. Tầng 2 cố gọi append trên None nên báo AttributeError.

## 5. history sau khi sửa; số lời gọi

```python
def history(principal, rate, years):
    if years == 0:
        return [principal]
    balances = history(principal, rate, years - 1)
    previous = balances[-1]
    balances.append(previous + previous * rate // 100)
    return balances
```

Hàm lấy list lịch sử của years - 1 năm, dùng phần tử cuối (balances[-1]) làm số dư đầu năm tiếp theo, tính lãi nguyên, thêm số dư mới vào list rồi trả về chính list đó.

Không gọi lại balance_after ở mỗi tầng. Nếu gọi balance_after ở từng năm k từ 1 đến n, với trường hợp cơ sở years == 0, mỗi lần cần k + 1 lượt gọi hàm (tính cả lần đầu và cơ sở). Tổng cộng là (2 + 3 + ... + (n + 1)) = n(n + 3)/2 lượt gọi balance_after, chưa tính các lượt gọi history. Độ phức tạp thời gian khi đó là O(n²).

Bản sửa chỉ cần n lời gọi đệ quy của history (n + 1 lượt thực thi hàm nếu tính cả lời gọi ban đầu), mỗi tầng tính lãi đúng một lần. Thời gian O(n); bộ nhớ call stack O(n), list kết quả chứa n + 1 phần tử. Do yêu cầu giữ đệ quy, hàm vẫn chịu giới hạn độ sâu đệ quy của Python đối với số năm rất lớn.

## 6. Làm tròn từng năm và làm tròn ở cuối

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---:|---:|---:|---:|---:|
| 999đ | 7% | 2 | 1.142đ | 1.143đ |

Theo quy định ngân hàng:

- Năm 1: lãi = 999 * 7 // 100 = 69đ; số dư = 999 + 69 = 1.068đ.
- Năm 2: lãi = 1068 * 7 // 100 = 74đ; số dư = 1068 + 74 = 1.142đ.

Nếu giữ toàn bộ phần lãi lẻ và chỉ làm tròn ở cuối, kết quả là 999 * 107**2 // 100**2 = 1.143đ.

Hai kết quả khác nhau vì khi làm tròn xuống từng năm, phần lãi nhỏ hơn một đồng bị loại bỏ ngay, không tiếp tục sinh lãi năm sau. Để khớp với quy định ngân hàng, phải dùng phép chia nguyên // 100 khi tính lãi ở từng năm, không dùng số thực.
