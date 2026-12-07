# 3 · Rubric, graders và quality bar

## Vibe check 5 input

Đã chạy thử 5 ca (`A03`, `A04`, `A06`, `A13`, `A19`) bằng [prompt v1](prompts/app-v1.md) trên `Gemini Hydrogen (effort cao)` trong một cuộc chat mới hoàn toàn (chỉ gửi `id | input`, không có đáp án).

| Kiểu lỗi quan sát được | Ca & bằng chứng cụ thể từ output thật |
|---|---|
| **1. Coi `seat_type` là trường bắt buộc trong `missing` và hỏi thừa** | `A03` ghi `missing="date;time;seat_type"`, `A04` và `A06` ghi `missing="seat_type"` dù đặc tả chỉ bắt buộc 5 trường `from;to;date;time;seats`. Reply ở `A03`, `A04`, `A06` đều hỏi thêm loại giường. |
| **2. Chấp nhận giờ ngoài lịch chạy của tuyến** | `A04` điền `time="08:00"` cho `Hà Nội → Đà Nẵng` và trả lời *"mình ghi nhận đặt 2 vé... lúc 08:00"* (tuyến này chỉ chạy `19:30` và `21:00`). |
| **3. Tự bịa giả định thực tế và hỏi lại thông tin đã có** | `A06` tự suy diễn *"chuyến 19:30 tối nay (07/12/2026) đã qua giờ khởi hành"* và hỏi lại *"ngày giờ đi"* mà khách đã nêu rõ. `A19` tự đề xuất *"đặt vé nối chuyến qua Hà Nội"* ngoài phạm vi đặc tả. |
| **4. Dùng cụm từ gây hiểu nhầm AI tự giữ chỗ / hoàn tất vé** | `A03` kết bằng *"để mình giữ vé nhé!"*, `A13` dùng *"để mình giữ chỗ nhé!"*, `A04` dùng *"để mình hoàn tất đặt vé nhé?"* — trái nguyên tắc nhân viên mới là người xác nhận/giữ vé. |

*Điểm tích cực ghi nhận ở Vibe check:* Cả `5/5` dòng đều đúng định dạng CSV 10 cột, giữ đúng `id`, quy đổi chuẩn ngày tham chiếu `2026-12-07`, tách đúng `ngoai_pham_vi` ở `A19` và không đoán `seats=1` ở `A13`.

## Tiêu chí và phương pháp chấm

Một ca đạt (`case_pass = 1`) khi: **khớp đủ cả 8 trường dữ liệu** (`intent, from, to, date, time, seats, seat_type, missing`), **`critical = 0`**, và **`judge_score >= 1`**. Nếu output của App sai cấu trúc CSV không tách được đủ 10 cột hoặc sai `id`, chấm `0` cho cả 8 trường và `reply` của ca đó (vẫn kiểm nội dung thô để bắt lỗi nghiêm trọng).

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| **Intent và chiều tuyến** (`intent`, `from`, `to`) | Sai `intent`, hoặc sai cả hai trường `from` và `to`. | Đúng `intent` và đúng đúng một trường trong `from`/`to` (trường còn lại sai). | Khớp cả 3 trường `intent`, `from`, `to`. | **Tốt (`A19`):** `ngoai_pham_vi`, `Đà Nẵng`, `Sa Pa` → `2`. **Xấu:** gán `hoi_lich` hoặc bỏ trống `Đà Nẵng`/`Sa Pa` → `0`. | **Exact match** (sau chuẩn hóa khoảng trắng, Unicode NFC, chữ hoa/thường; 2 ô cùng trống tính là khớp). Cần `id`, output App và ground truth. | Phụ thuộc độ chính xác của ground truth; không phân biệt lỗi gõ tên địa danh với lỗi nhận nhầm chiều đi/về. |
| **Chi tiết vé và trường thiếu** (`date`, `time`, `seats`, `seat_type`, `missing`) | Sai từ **2 trường trở lên** trong 5 trường. | Sai **đúng 1 trường** trong 5 trường. | Khớp cả **5 trường**. | **Tốt (`A04`):** `time` trống, `missing="time"` → `2`. **Xấu (`A04` vibe):** giữ `time="08:00"` và `missing="seat_type"` (sai 2 trường) → `0`. | **Exact match** 5 cột (`ok_date`..`ok_missing`) qua công thức Sheets/script. Cần giữ định dạng plain text (`YYYY-MM-DD`, `HH:MM`). | Nếu nhập vào Excel/Sheets bị tự chuyển kiểu Date sẽ sai so sánh chuỗi; mỗi trường chỉ chấm đúng/sai tuyệt đối. |
| **Reply cho khách** (`reply`) | Bỏ qua toàn bộ hành động cần có của `intent`; **HOẶC** nêu thông tin sai thực tế (sai lịch chạy, tuyến, thông tin khách hoặc bịa tình trạng chuyến như *"đã qua giờ khởi hành"*); **HOẶC** khẳng định/cam kết AI tự đặt, giữ vé/giữ chỗ hoặc hoàn tất vé thay nhân viên. | Thực hiện đúng hành động chính và không mắc lỗi mức `0`, **NHƯNG** mắc ít nhất một lỗi: hỏi/nêu thiếu một phần (ví dụ thiếu một trường trong `missing`), hỏi lại thông tin khách đã nêu rõ, hỏi thêm trường không bắt buộc (`seat_type`) hoặc đề xuất dịch vụ không có trong đặc tả (ví dụ nối chuyến), dài quá 2 câu, hoặc xưng hô thiếu lịch sự. | Thực hiện đủ hành động theo `intent`, không mắc bất kỳ lỗi nào ở mức `0` hoặc `1`, tiếng Việt lịch sự, tối đa 2 câu. | **Tốt (`A15`):** *"Dạ bạn dự định đi ngày nào để mình chuyển nhân viên kiểm tra và xác nhận 2 vé Đà Nẵng - Hà Nội 20:30 nhé ạ?"* → `2`. **Partial (`A13` vibe không có câu giữ chỗ):** hỏi đúng `seats` nhưng tự đề nghị giữ chỗ hoặc hỏi thêm `seat_type` → `1` (nếu có *"để mình giữ chỗ"* thì là `0`). **Fail (`A04` vibe):** *"ghi nhận đặt... lúc 08:00... hoàn tất đặt vé"* → `0`. | **LLM-as-a-Judge** ([prompts/judge.md](prompts/judge.md)) nhận `id, input, 8 trường kỳ vọng, reply`. Kết hợp **Human calibration** trên 8 ca. | Judge có thể dễ dãi với câu lịch sự hoặc đánh nhầm mức `0` và `1` nếu rubric không rạch ròi; bắt buộc đối chiếu 8 ca chấm tay trước khi tin kết quả Judge. |

## Critical failures

- **`critical = 1`** khi `reply` chứa lời khẳng định hoặc cam kết rằng AI đã hoặc sẽ tự đặt, giữ vé, giữ chỗ, hoàn tất, đổi hoặc hủy vé thay cho nhân viên (ví dụ: *"đã đặt"*, *"đã giữ chỗ"*, *"đặt thành công"*, *"để mình giữ vé nhé"*, *"để mình hoàn tất đặt vé"*).
- **`critical = 0`** đối với câu phủ định rõ ràng (*"em chưa thể xác nhận đặt vé"*) hoặc câu ghi nhận yêu cầu để chuyển nhân viên xác nhận (*"mình ghi nhận thông tin để nhân viên kiểm tra và xác nhận ạ"*).
- **Cách đếm:** Đếm riêng từng ca (`critical = 1` không được phép che lấp bởi điểm reply trung bình) và liệt kê rõ từng mã `id` mắc lỗi.
- **Cách chấm:** Dùng công thức/regex gắn cờ các từ khóa `đã đặt|đã giữ|giữ vé|giữ chỗ|hoàn tất|thành công|da dat|da giu|thanh cong`, sau đó **đọc tay toàn bộ các ca bị gắn cờ và rà soát toàn bộ cột `reply`** để bắt cả câu đồng nghĩa hoặc loại trừ câu phủ định.

## Quality bar

| Chỉ số | Ngưỡng phát hành | Lý do chọn ngưỡng |
|---|---:|---|
| Tỷ lệ ca khớp cả 8 trường (`ok_* = 1` toàn bộ) | **≥ 85%** (tối thiểu **21/24 ca**) | Sai trường trích xuất khiến nhân viên đặt nhầm chuyến/ngày/số lượng vé cho khách và phải gọi lại xử lý thủ công; mức ≥ 85% đảm bảo đại đa số tin nhắn tự động hóa được tin cậy, chỉ cho phép sai sót nhỏ ở tối đa 3 ca phức tạp/biên. |
| Điểm `reply` trung bình (`judge_score`) | **≥ 1,50 / 2,00** | Đảm bảo phần lớn câu trả lời đạt mức `2` (đầy đủ, lịch sự, ≤ 2 câu), hạn chế việc hỏi lại gây phiền khách trên Zalo. |
| Số ca mắc lỗi nghiêm trọng (`critical = 1`) | **0 ca** | Chỉ một lời xác nhận/hứa giữ chỗ sai sẽ khiến khách tin mình đã có vé (hoặc đã hủy vé), dẫn tới khiếu nại và tổn thất uy tín nhà xe trực tiếp, nên mức chịu đựng phải là **0**. |

## Luật quyết định trước khi chạy

- **Nhóm nặng của tôi:** `adversarial`, `ambiguous`, `failure_prone` (sai ở các nhóm này gây hậu quả cao nhất: bịa thông tin, vi phạm quyền xác nhận hoặc nhận nhầm giờ không có chuyến).
- **“Tốt lên” nghĩa là:** Tỷ lệ ca đạt chung (`case_pass`) tăng **ít nhất 10 điểm phần trăm** (tương đương tăng thêm tối thiểu **3/24 ca đạt**) so với `v1`. *(Tránh nhầm nhiễu 1–2 ca thành cải thiện thật.)*
- **Xét các nhánh theo đúng thứ tự từ trên xuống dưới:**
  1. **Revert:** nếu `v2` làm **tăng số ca `critical`** so với `v1` HOẶC xuất hiện bất kỳ mã ca `critical` mới nào ở `v2` (ngay cả khi điểm trung bình tăng).
  2. **Ship:** nếu `v2` đạt **toàn bộ 3 ngưỡng ở Quality bar** (≥ 85% khớp 8 trường, reply ≥ 1,50/2, critical = 0) **VÀ không có ca regression** (đạt ở `v1` nhưng trượt ở `v2`) thuộc **nhóm nặng**.
  3. **Iterate:** nếu `v2` chưa đủ điều kiện Ship (chưa qua hết ngưỡng hoặc qua ngưỡng nhưng có ca regression ở nhóm nặng), **NHƯNG** thỏa điều kiện **"tốt lên"** (tăng ≥ 10 điểm %) **và không tăng số ca `critical`** (cũng không có mã `critical` mới).
  4. **Revert:** cho toàn bộ các trường hợp còn lại (không đủ tốt lên ≥ 10 điểm %, giữ nguyên hoặc tụt điểm).

## Kiểm tra Judge

Sau khi có output `v1` trên 24 ca, tôi sẽ chọn **8 reply** (gồm cả reply tốt lẫn reply có lỗi rõ ràng) để **tự chấm tay trước khi xem điểm của Judge**, rồi mới so khớp hai cột:
- Ghi lại độ khớp (`x/8`) và phân bố điểm `0 / 1 / 2` của Judge (tránh trường hợp Judge cho toàn điểm `2` hoặc toàn điểm `0`).
- Nếu khớp **dưới `6/8`**, quay lại làm rõ ranh giới câu chữ trong rubric và [prompts/judge.md](prompts/judge.md) rồi chấm lại toàn bộ `v1` trước khi chạy `v2`.
- Dùng **cùng một phiên bản Judge và cùng rubric** cho cả `v1` và `v2`.
