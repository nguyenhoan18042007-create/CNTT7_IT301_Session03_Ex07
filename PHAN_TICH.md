# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3) của mã cũ
| years | Giá trị trả về | Lãi được tính trên |
|---:|---:|---|
| 1 | 10600000 | principal = 10000000; lãi 600000 |
| 2 | 11200000 | principal ban đầu; cộng tiếp 600000 |
| 3 | 11800000 | principal ban đầu; cộng tiếp 600000 |

Năm 1 đúng vì số dư đầu năm chính là principal. Từ năm 2, mã vẫn tính lãi trên tiền gốc, trở thành lãi đơn thay vì lãi kép. Sau 3 năm thiếu 11910160 - 11800000 = 110160 đồng.

## 2. Phần ghép đúng
Gọi previous = balance_after(principal, rate, years - 1), rồi trả previous + previous * rate // 100. Chỉ gọi bài toán nhỏ hơn một lần, dùng số nguyên và làm tròn lãi từng năm trước khi cộng.

| Năm | Số dư đầu năm | Lãi nguyên | Số dư cuối năm |
|---:|---:|---:|---:|
| 1 | 10000000 | 600000 | 10600000 |
| 2 | 10600000 | 636000 | 11236000 |
| 3 | 11236000 | 674160 | 11910160 |

Cơ sở đúng trả principal; giả sử số dư n - 1 năm đúng, công thức ghép chính xác quy định năm tiếp theo. Mỗi bước giảm years nên tiến về cơ sở.

## 3. years = 0 và cơ sở đúng
Mã cũ từ years 0 gọi -1, rồi -2, ... không gặp years == 1, cuối cùng RecursionError. Đổi cơ sở thành years == 0: return principal. years = 1 được tính bằng bước ghép thông thường. Miền bài toán là years nguyên không âm; bản sửa từ chối years âm bằng ValueError trước khi gọi tiếp.

## 4. Chạy tay history(10000000, 6, 2) của mã cũ
- history(..., 2) gọi history(..., 1).
- history(..., 1) gọi history(..., 0), nhận list [10000000].
- Tầng years 1 gọi append(10600000), sửa list thành [10000000, 10600000] nhưng append trả None; return lst.append(...) khiến chính history(..., 1) trả None.
- Tầng years 2 cố lấy thuộc tính append từ kết quả None của tầng 1: AttributeError. Không có list kết quả bình thường; lỗi xảy ra ngay khi truy cập .append, trước khi đánh giá đối số balance_after cho năm 2.

## 5. history sau khi sửa và số lời gọi
Cơ sở return [principal]. Tầng n nhận balances = history(..., n - 1), lấy previous = balances[-1], append(previous + previous * rate // 100), rồi return balances. append và return là hai thao tác riêng. Dùng cùng list khi tháo stack, không tạo list mới bằng phép nối mỗi tầng.

Bản sửa không gọi balance_after bên trong history. Có n lời gọi đệ quy xuống dưới cộng một lời gọi ban đầu, tổng n + 1 lần thực thi history gồm cơ sở; mỗi tầng thêm một năm. Tổng thời gian O(n) với append khấu hao O(1), call stack O(n), list đầu ra n + 1 phần tử O(n). balance_after riêng cũng O(n) thời gian và O(n) stack.

Nếu sửa return nhưng vẫn gọi balance_after ở mỗi tầng k = 1..n, balance_after k năm có k + 1 lần thực thi khi cơ sở là 0. Tổng là sum(k + 1) = n(n + 3)/2 lần balance_after, cộng n + 1 lần history, nên O(n²). Nếu chỉ đếm các lời gọi đệ quy con bên trong balance_after thì sum(k) = n(n + 1)/2. Tái sử dụng số dư cuối của list loại bỏ tính lại.

Bản đệ quy theo yêu cầu vẫn có giới hạn độ sâu Python; không tăng recursionlimit và không khẳng định hỗ trợ số năm tùy ý.

## 6. Làm tròn từng năm và làm tròn ở cuối
Lãi đã làm tròn của năm trước là một phần số dư tính lãi năm sau. Giữ phần lẻ đến cuối mô phỏng một quy tắc khác.

| Số tiền | Lãi suất (%) | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---:|---:|---:|---:|---:|
| 999 | 7 | 2 | 1142 | 1143 |

Năm 1: 999 × 7 // 100 = 69, số dư 1068. Năm 2: 1068 × 7 // 100 = 74, số dư 1142.
Nếu chỉ làm tròn cuối: 999 × 107² // 100² = 1143. Cách sau cao hơn 1 đồng và sai quy định đề. Toàn bộ phép tính dùng số nguyên, không dùng float.

## 7. Đối chiếu dữ liệu biên
0 năm: số dư principal, lịch sử [principal]. Lãi 0%: số dư không đổi. Lịch sử 3 năm có đúng 4 phần tử và phần tử cuối bằng balance_after(..., 3). Giữ nguyên bộ kiểm tra gốc, đối chiếu thêm các bộ dữ liệu nhỏ bằng vòng lặp tham chiếu khi kiểm chứng.
