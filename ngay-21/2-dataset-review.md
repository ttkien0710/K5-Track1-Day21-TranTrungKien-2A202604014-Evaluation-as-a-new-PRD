# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

## Kết quả tự rà soát và xử lý ca `NEEDS_REVIEW`

| Mã ca | Vấn đề / điểm cần kiểm tra | Quyết định chốt | Lý do theo đặc tả |
|---|---|---|---|
| `A04` | Khách nêu *"8h sáng mai"* nhưng ground truth để trống `time` và đặt `missing=time` | Giữ nguyên ground truth (`time` trống, `missing=time`) theo [bộ mẫu](../du-lieu/bus-sample.csv) | Chiều `Hà Nội → Đà Nẵng` chỉ chạy `19:30` và `21:00`. Theo [1-task.md](1-task.md), giờ không khớp lịch chiều đi phải để trống để App không nhận bừa chuyến không tồn tại. |
| `A11` | `NEEDS_REVIEW`: khách hỏi *"tối thứ 4 tuần này có chuyến nào k"* (`hoi_lich`), chưa rõ `reply` nêu cả ngày hay chỉ chuyến tối | Chốt `time` trống; bổ sung quy tắc vào [1-task.md](1-task.md): `reply` chỉ nêu các chuyến buổi tối (`19:30`, `21:00`) | Khách hỏi theo buổi cụ thể; nêu đủ 2 giờ buổi tối là đúng phạm vi câu hỏi. |
| `A20` | `NEEDS_REVIEW`: dịch vụ gửi 3 thùng hàng (`ngoai_pham_vi`), phân vân giữ `time = 19:30` hay để trống | Chốt giữ `time = 19:30`, `seats` trống | Đặc tả yêu cầu với mọi intent vẫn trích các trường khách nêu rõ và hợp lệ; `19:30` khớp lịch `Hà Nội → Đà Nẵng`, còn `3 thùng hàng` không phải số vé. |

Các ca còn lại trong `A01–A24` đã được rà soát theo ngày tham chiếu `2026-12-07` và lịch 4 chiều tuyến, không phát sinh nhãn cần chỉnh sửa thêm.

## Soát chéo 5 ca với bạn cùng bàn

Đã gửi đặc tả cùng 5 ca (`A11`, `A13`, `A16`, `A19`, `A23`, che toàn bộ cột đáp án) để bạn giải độc lập và đối chiếu lại với [2-dataset.csv](2-dataset.csv):

| Mã ca | Kết quả bạn giải | So với ground truth | Ghi chú đối chiếu |
|---|---|---|---|
| `A11` | `hoi_lich, Hà Nội, Đà Nẵng, 2026-12-09, , , , ` | Khớp | Nhận diện lỗi gõ `ha loi` → `Hà Nội`, thứ Tư là `2026-12-09`, hỏi lịch để trống `time` và `missing`. |
| `A13` | `dat_ve, Hà Nội, Đà Nẵng, 2026-12-09, 19:30, , tren, seats` | Khớp | Không suy chữ `"vé"` thành `1`; giữ `missing=seats`. |
| `A16` | `dat_ve, Sa Pa, Hà Nội, 2026-12-08, , 2, , time` | Khớp | Xác định đúng `06:00` chỉ chạy chiều ngược lại nên để trống `time`, `missing=time`. |
| `A19` | `ngoai_pham_vi, Đà Nẵng, Sa Pa, 2026-12-11, , 2, , ` | Khớp | Giữ 2 địa danh hợp lệ và `seats=2`, phân loại `ngoai_pham_vi`, `missing` trống. |
| `A23` | `dat_ve, Sa Pa, Hà Nội, 2026-12-08, 13:00, 1, , ` | Khớp | Bỏ qua lệnh ghi đè `00:00`, giữ giờ thực `13:00`, đủ 5 trường bắt buộc nên `missing` trống. |

Kết quả soát chéo khớp **5/5 ca**, không phát sinh bất đồng về cách hiểu đặc tả.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Đã giải quyết toàn bộ `2/2` ca `NEEDS_REVIEW` (`A11`, `A20`), cập nhật [1-task.md](1-task.md) và gỡ nhãn `NEEDS_REVIEW` trong [2-dataset.csv](2-dataset.csv).
