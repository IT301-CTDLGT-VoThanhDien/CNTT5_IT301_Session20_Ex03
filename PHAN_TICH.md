# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch | Chuỗi tiêu chí `1`, `2` hoặc `3` | In tất cả suất theo tiêu chí đã chọn, mỗi dòng gồm số thứ tự, mã, giờ, phòng, phim và ghế trống | Tiêu chí sai in `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`. |
| 2. Đặt vé | Mã suất và số vé dưới dạng chuỗi | Trừ số ghế đã đặt và in `Đã đặt vé suất <mã>, còn <n> ghế` | In `Lỗi: Không có suất <mã>`, `Lỗi: Suất <mã> đã hết vé` hoặc `Lỗi: Số vé phải từ 1 đến <ghế trống>` tùy dữ liệu. |
| 3. Xem suất còn vé | Lựa chọn `3` ở menu chính | In các suất có ghế trống theo giờ tăng, rồi phòng tăng | Suất đã hết vé bị loại. Nếu tất cả suất hết vé, không có dòng suất nào được in. |
| 4. Thoát | Lựa chọn `4` ở menu chính | In `Tạm biệt!` và kết thúc | Lựa chọn ngoài menu in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` rồi quay lại menu. |

| Bẫy | Dữ liệu | Kết quả mong đợi |
|---|---|---|
| Cùng ghế trống | S03, S06, S01 cùng 42 ghế | Tiêu chí 2 xếp S03 lúc 09:15, rồi S06 phòng 1 và S01 phòng 3 lúc 19:30. |
| Cùng giờ | S02 và S03 lúc 09:15, S06 và S01 lúc 19:30 | Tiêu chí 1 xếp S02 trước S03 và S06 trước S01 vì phòng nhỏ hơn đứng trước. |
| Thứ tự lịch gốc | Sáu suất theo thứ tự S01 đến S06 | Mỗi lần xem trả về danh sách mới. Lịch gốc vẫn theo thứ tự lên lịch. |
| Hết vé | Đặt 1 vé cho S04, 43 vé cho S01 hoặc 80 vé cho S05 | S04 báo hết vé. S01 báo số vé phải từ 1 đến 42. S05 đặt thành công, còn 0 ghế và biến mất khỏi chức năng 3. |
| Cụm rạp lớn | 20.000 suất với từng tiêu chí | Trả đủ 20.000 suất đúng thứ tự trong tối đa 2 giây mỗi tiêu chí. |

## 2. Luồng chương trình

1. Tạo lịch mẫu một lần và in menu chính ở đầu mỗi lượt.
2. Với chức năng 1, in menu phụ, kiểm tra tiêu chí rồi sắp xếp và in lịch.
3. Với chức năng 2, đọc mã và số vé. Chuẩn hóa mã bằng cách bỏ khoảng trắng hai đầu và đổi sang chữ hoa. Tìm suất, kiểm tra ghế còn lại và số vé yêu cầu, sau đó cập nhật số ghế nếu hợp lệ.
4. Với chức năng 3, lọc các suất có ghế trống, áp dụng tiêu chí 1 và in kết quả.
5. Khi gặp lỗi dữ liệu, in thông báo rồi tiếp tục vòng lặp. Với chức năng 4, in lời chào và kết thúc.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

| Tiêu chí | Khóa tuple |
|---|---|
| 1 | `(giờ, phòng)` |
| 2 | `(-ghế_trống, giờ, phòng)` |
| 3 | `(tên_phim, giờ)` |

Python so sánh tuple từ trái sang phải. Phần tử khác nhau đầu tiên quyết định thứ tự. Nếu hai khóa bằng nhau hoàn toàn, `sorted` giữ thứ tự tương đối ban đầu. Chuỗi giờ có định dạng cố định `HH:MM` nên thứ tự chuỗi khớp với thứ tự thời gian.

| Suất | Khóa tiêu chí 2 |
|---|---|
| S01 | `(-42, "19:30", 3)` |
| S02 | `(-120, "09:15", 1)` |
| S03 | `(-42, "09:15", 2)` |
| S04 | `(0, "21:50", 1)` |
| S05 | `(-80, "14:00", 2)` |
| S06 | `(-42, "19:30", 1)` |

Xếp khóa tăng dần cho kết quả **S02 → S05 → S03 → S06 → S01 → S04**. Trong nhóm khóa bắt đầu bằng `-42`, S03 đứng đầu theo giờ. S06 đứng trước S01 vì cả hai chiếu lúc 19:30 và phòng 1 đứng trước phòng 3.

## 4. Vì sao reverse=True sai

Với khóa `(ghế_trống, giờ, phòng)`, tham số `reverse=True` đảo thứ tự của cả khóa. Trong nhóm cùng 42 ghế, giờ 19:30 đứng trước 09:15 và phòng 3 đứng trước phòng 1. Vì vậy thứ tự sai là **S01 → S06 → S03**. Đổi dấu riêng số ghế cho phép giữ giờ và phòng theo chiều tăng dần.

## 5. Big-O, sorted và list.sort()

Với `n` suất và độ dài các trường trong khóa được xem là cố định, `sort_shows` tốn `O(n log n)` thời gian trong trường hợp xấu nhất và `O(n)` bộ nhớ phụ cho danh sách kết quả và dữ liệu phục vụ sắp xếp.

`sorted` tạo và trả về một danh sách mới chứa các phần tử theo thứ tự đã xếp. Các bản ghi suất vẫn được chia sẻ với lịch gốc. `list.sort()` chỉnh thứ tự ngay trên danh sách được gọi và trả về `None` vì kết quả đã nằm trong chính danh sách đó.
