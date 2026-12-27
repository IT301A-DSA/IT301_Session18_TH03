# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp lỗi / biên |
|---|---|---|---|
| Xem theo tiêu chí | `1`, `2` hoặc `3` | Danh sách mới theo giờ/phòng, ghế giảm/giờ/phòng, hoặc phim/giờ | Chuỗi khác `1`–`3` báo `Tiêu chí phải là 1, 2 hoặc 3`; lịch gốc không đổi |
| Đặt vé | Mã suất và số vé | Trừ ghế, trả mã suất và số ghế còn | Mã không tồn tại, suất hết vé, số vé không hợp lệ đều báo lỗi tương ứng; không trừ ghế nếu lỗi |
| Xem suất còn vé | Không có | Danh sách mới chỉ gồm suất có ghế, theo giờ rồi phòng | Nếu không còn suất mở thì danh sách rỗng |
| Thoát | `4` | In `Tạm biệt!`, kết thúc vòng lặp | Lựa chọn ngoài `1`–`4` báo lựa chọn không hợp lệ và tiếp tục menu |

Ở tiêu chí 2, khóa dùng dấu âm cho ghế nên chỉ trường ghế giảm dần; giờ và phòng vẫn tăng. Với ba suất cùng 42 ghế, kết quả là S03 (09:15), S06 (19:30, P1), S01 (19:30, P3). Suất S04 có 0 ghế bị báo hết vé khi đặt; đặt nhiều hơn số ghế trống bị từ chối, và suất sau khi về 0 ghế bị loại khỏi chức năng xem suất còn vé.

## 2. Luồng chương trình

1. Tạo dữ liệu mẫu một lần, sau đó lặp menu chính đến khi chọn 4.
2. Chọn 1: in menu tiêu chí, kiểm tra tiêu chí và in kết quả `sorted`.
3. Chọn 2: đọc mã và số vé, gọi hàm nghiệp vụ; in kết quả hoặc `Lỗi: ...` rồi tiếp tục vòng lặp.
4. Chọn 3: lọc suất còn ghế và xếp theo tiêu chí 1.
5. Chọn 4: in lời chào và thoát.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- Tiêu chí 1: `(giờ, phòng)` — giờ tăng, nếu bằng giờ thì phòng tăng.
- Tiêu chí 2: `(-ghế_trống, giờ, phòng)` — số âm nhỏ hơn khi số ghế lớn hơn, sau đó giờ và phòng tăng.
- Tiêu chí 3: `(phim, giờ)` — tên phim theo thứ tự chuỗi A-Z, sau đó giờ tăng.

Python so sánh tuple từ trái qua phải. Tại phần tử đầu tiên khác nhau, tuple có phần tử nhỏ hơn đứng trước; nếu phần tử bằng nhau thì mới xét phần tiếp theo.

| Mã | Khóa tiêu chí 2 |
|---|---|
| S01 | `(-42, "19:30", 3)` |
| S02 | `(-120, "09:15", 1)` |
| S03 | `(-42, "09:15", 2)` |
| S04 | `(0, "21:50", 1)` |
| S05 | `(-80, "14:00", 2)` |
| S06 | `(-42, "19:30", 1)` |

Sắp tăng theo khóa cho thứ tự mã: **S02, S05, S03, S06, S01, S04**. Trong nhóm 42 ghế, giờ 09:15 đứng trước 19:30; hai suất 19:30 được phân định bằng phòng 1 rồi phòng 3.

Nếu dùng `(ghế_trống, giờ, phòng)` cùng `reverse=True`, thứ tự trong nhóm 42 ghế sẽ sai thành **S01 (19:30, P3), S06 (19:30, P1), S03 (09:15, P2)**: cả giờ lẫn phòng cũng bị đảo giảm dần.

## 4. Big-O, `sorted` và `list.sort()`

Với `n` suất, `sort_shows` gọi `sorted` một lần nên thời gian trung bình và xấu nhất là `O(n log n)`; kết quả là list mới, còn `shows` giữ nguyên. `sorted(iterable, key=...)` trả về list đã xếp. `list.sort()` xếp trực tiếp list hiện có và trả `None`, nên không phù hợp khi cần giữ lịch gốc và nhận về một list kết quả.
