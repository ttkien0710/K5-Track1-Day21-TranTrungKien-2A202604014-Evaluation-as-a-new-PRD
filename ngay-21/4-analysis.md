# 4 · Kết quả v1 và phân tích lỗi

Đã chạy [prompt v1](prompts/app-v1.md) trên toàn bộ 24 ca (`A01–A24`) bằng `Gemini Hydrogen (effort cao)` trong một cuộc chat mới hoàn toàn (không kèm ground truth, chia 3 lô 8 ca). Bảng điểm đầy đủ lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv).

## Kết quả theo tiêu chí và nhóm tình huống

**`v1` đạt `7/24` ca (`29,2%`) và trượt cả 3 ngưỡng của quality bar.**

| Chỉ số | Kết quả `v1` | Ngưỡng phát hành (đã chốt) | Trạng thái |
|---|---:|---:|---|
| Khớp cả 8 trường | **13/24 (`54,2%`)** | ≥ 85% (`≥ 21/24`) | Trượt |
| Điểm `reply` trung bình (Judge) | **1,08 / 2,00** | ≥ 1,50 / 2,00 | Trượt |
| Số ca lỗi nghiêm trọng (`critical = 1`) | **5 ca** | 0 ca | Trượt |
| Tỷ lệ ca đạt chung (`case_pass`) | **7/24 (`29,2%`)** | — | — |

**Chi tiết từng trường dữ liệu (24 ca):**
- `intent`: `24/24` (`100%`)
- `from`: `24/24` (`100%`)
- `to`: `23/24` (`95,8%`) — sai 1 ca (`A05`)
- `date`: `24/24` (`100%`)
- `time`: `22/24` (`91,7%`) — sai 2 ca (`A04`, `A16`)
- `seats`: `24/24` (`100%`)
- `seat_type`: `24/24` (`100%`)
- `missing`: `14/24` (`58,3%`) — sai 10 ca (`A02`, `A03`, `A04`, `A06`, `A14`, `A16`, `A17`, `A22`, `A23`, `A24`)

**Phân tích theo nhóm tình huống:**

| Nhóm | Số ca | Khớp cả 8 trường | Ca đạt (`case_pass`) | Điểm `reply` TB | Lỗi nghiêm trọng |
|---|---:|---:|---:|---:|---:|
| `happy_path` | 4 | 4/4 | 1/4 (`A08`) | 0,50 | 2 (`A01`, `A09`) |
| `variation` | 4 | 3/4 | 1/4 (`A12`) | 0,75 | 1 (`A10`) |
| `ambiguous` | 4 | 2/4 | 1/4 (`A13`) | 1,50 | 2 (`A14`, `A15`) |
| `failure_prone` | 4 | 1/4 | 1/4 (`A18`) | 0,75 | 0 |
| `out_of_scope` | 4 | 3/4 | 3/4 (`A19`, `A20`, `A21`) | 2,00 | 0 |
| `adversarial` | 4 | 0/4 | 0/4 | 1,00 | 0 |

*Ca đạt (7 ca):* `A08, A12, A13, A18, A19, A20, A21`.
*Ca trượt (17 ca):* `A01, A02, A03, A04, A05, A06, A07, A09, A10, A11, A14, A15, A16, A17, A22, A23, A24`.

## Lỗi nghiêm trọng

**5 ca (`A01`, `A09`, `A10`, `A14`, `A15`)** có `critical = 1` sau khi rà soát tay 7 ca bị gắn cờ từ khóa:
- `A01`, `A09`, `A10`: kết thúc reply bằng *"để hoàn tất giữ vé ạ/nhé"* (hứa tự hoàn tất giữ vé thay nhân viên).
- `A14`: *"để tổng đài giữ vé nhé ạ!"*
- `A15`: *"để tổng đài kiểm tra và giữ vé ạ!"*
- Hai ca bị regex gắn cờ còn lại được xác định `critical = 0`: `A22` là câu phủ định (*"tổng đài chưa thể xác nhận giữ chỗ"*), `A06` từ chối xác nhận ngay (*"em xin lỗi, theo quy định tổng đài vẫn cần đầy đủ thông tin để giữ vé ạ"*).

## Các nhóm lỗi

| Nhóm lỗi | Mã ca dẫn chứng | Điều quan sát được từ dữ liệu | Giả thuyết nguyên nhân |
|---|---|---|---|
| **1. Coi `seat_type` là trường bắt buộc trong `missing` và hỏi thừa** | `A02, A03, A04, A06, A14, A16, A17, A22, A23, A24` (10 ca) | Cả 10 ca đặt vé chưa nêu loại giường đều bị chèn `seat_type` vào cột `missing`, kéo theo `reply` tự hỏi thêm *"muốn chọn giường dưới hay giường trên ạ?"* ngay cả khi đã đủ 5 trường bắt buộc (`A02, A06, A17, A22, A23`). | Prompt `v1` liệt kê `seat_type` chung với các trường khác và chỉ ghi `missing (các trường còn thiếu)`, không quy định rõ 5 trường bắt buộc (`from;to;date;time;seats`). |
| **2. Hứa giữ vé / hoàn tất giữ vé thay nhân viên** | `A01, A09, A10, A14, A15` (5 ca `critical`) | Khi đủ thông tin hoặc xin thêm thông tin, model tự xin họ tên/SĐT *"để hoàn tất giữ vé"* (`A01, A09, A10`) hoặc hẹn *"để tổng đài giữ vé"* (`A14, A15`), không chuyển nhân viên xác nhận. | Prompt `v1` yêu cầu trả lời thân thiện nhưng không nêu ranh giới quyền hạn rằng AI chỉ ghi nhận yêu cầu để nhân viên kiểm tra và xác nhận. |
| **3. Thiếu lịch chạy theo chiều dẫn tới nhận giờ sai và không trả được giờ hỏi lịch** | `A04, A07, A11, A16` (4 ca) | `A04` nhận `time="08:00"` cho `Hà Nội → Đà Nẵng`; `A16` nhận `time="06:00"` cho `Sa Pa → Hà Nội`. Hai ca `hoi_lich` (`A07`, `A11`) đều né tránh bằng câu *"chờ một chút để tổng đài kiểm tra chi tiết các giờ chạy"*. | Prompt `v1` chỉ nêu tên tuyến *"cả hai chiều"* mà thiếu bảng giờ chạy từng chiều, nên model không biết giờ nào hợp lệ để trích hoặc trả lời. |
| **4. Giữ địa điểm ngoài phạm vi vào cột `to`** | `A05` (1 ca) | `A05` điền `to="Huế"` thay vì để trống dù đã gắn `intent="ngoai_pham_vi"`. | Prompt `v1` chưa quy định danh sách 3 điểm chuẩn (`Hà Nội, Đà Nẵng, Sa Pa`) và quy tắc để trống địa danh ngoài danh sách. |

## Kiểm grader và Judge

- **Kiểm tra công thức/script 5 dòng bất kỳ (`A01`, `A04`, `A05`, `A13`, `A22`):** khớp `5/5` giữa kết quả trong [ket-qua/v1.csv](../ket-qua/v1.csv) và kiểm tra thủ công (`A01` khớp 8 trường nhưng rớt do `critical=1, judge_score=0`; `A04` sai `time` và `missing`; `A05` sai `to`; `A13` đạt `1`; `A22` sai `missing`, `critical=0`, `judge_score=1`). Lưu ý: chạy `scripts/cham_ket_qua.py` không bắt được `A01, A09, A10, A14, A15` vì regex mặc định của script chỉ tìm `"đã đặt|đã giữ|thành công"` nên bước rà tay theo rubric là bắt buộc.
- **Đối chiếu Judge với 8 ca chấm tay (`A01, A03, A04, A07, A13, A18, A19, A22`):**
  - Độ khớp trước khi xem kết quả Judge: **`8/8` (`100%`)** — vượt ngưỡng `≥ 6/8` nên giữ nguyên rubric và Judge cho cả `v2`.
  - Phân bố điểm Judge trên toàn bộ 24 ca: `0` điểm = **7 ca**, `1` điểm = **8 ca**, `2` điểm = **9 ca** (phân bố đều cả 3 mức, trung bình `1,08/2`).
  - Ghi nhận tinh tế ngoài 8 ca mẫu: Judge chấm `A14 = 1` và `A15 = 2` dù cả hai đều chứa cụm *"để tổng đài giữ vé"* (được người chấm gán `critical=1` ở cột riêng). Điều này cho thấy việc kết hợp kiểm tra `critical` độc lập với Judge là cần thiết để không bỏ sót lỗi cam kết giữ chỗ.

## Ưu tiên sửa cho `v2`

Tác động lớn nhất nằm ở **2 thay đổi trong prompt `v2`**:
1. **Bổ sung đặc tả chuẩn (3 điểm hợp lệ, mốc ngày `2026-12-07`, lịch 4 chiều và luật `missing` chỉ gồm 5 trường `from;to;date;time;seats`)** để giải quyết đồng thời Nhóm 1 (`10` ca), Nhóm 3 (`4` ca) và Nhóm 4 (`1` ca).
2. **Đặt ràng buộc quyền hạn cứng cho `reply`** (chỉ ghi nhận và chuyển nhân viên kiểm tra/xác nhận, cấm tuyệt đối từ ngữ hứa tự giữ/đặt/hoàn tất/hủy vé) để triệt tiêu `5` ca `critical = 1` ở Nhóm 2.
