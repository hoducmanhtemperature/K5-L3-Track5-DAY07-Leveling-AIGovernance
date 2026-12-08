# TEAM · Track 5 · Day 07

- **Tên nhóm:** Leveling (1 thành viên)
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo datasheet của chúng tôi:** Tự rà soát theo tiêu chí `RUBRIC.md` (nhóm 1 thành viên)

## Thành viên

Trên fork công khai, dùng tên GitHub và ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @hoducmanhtemperature | Hồ Đức Mạnh | 2A202603609 | Hoàn thành Chu trình 1–3 (`vong-doi.csv`, `su-co.csv`, `yeu-cau-kiem-duoc.csv`), Lab A Datasheet DriverFast (`quyet-dinh-nguon.csv`, `quyet-dinh-thuoc-tinh.csv`, `datasheet.md`), Lab B (`khao-sat-phan-loai.csv`, `danh-muc-ai.csv`, `risk-register.csv`, `lab-7.md`), mục Quản trị AI trong `charter-v0.md` và tự kiểm `labkit` |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 2 · rủi ro AI | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 3 · yêu cầu kiểm được | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Lab 7 | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoducmanhtemperature

- Việc đã làm: Thực hiện trọn bộ Chu trình 1–3, lập datasheet đầy đủ số liệu cho tập huấn luyện DriverFast (lọc 2.600 hồ sơ còn 977 hồ sơ hợp lệ từ `S1B_APP`, phát hiện biến đại diện `ten_dem` V = 1.00, `thiet_bi` V = 0.33, `nam_kinh_nghiem` V = 0.30), làm sạch khảo sát 14 dòng phát hiện 4 công cụ shadow AI, lập danh mục 11 hệ thống AI đối chiếu QĐ 33/2026 & NĐ 142/2026, xây dựng sổ 10 rủi ro AI và hoàn thiện mục Quản trị AI trong Charter.
- Điều học được: Quản trị dữ liệu truyền thống không phủ được hai giai đoạn `KIEM_DINH` và `GIAM_SAT` của vòng đời AI; xóa cột nhạy cảm như `gioi_tinh` không loại bỏ được thiên lệch do biến đại diện và nhãn lịch sử mà phải giữ riêng ở `KIEM_DINH` để đo công bằng; và mức rủi ro theo Luật 134/2025 (căn cứ Danh mục QĐ 33/2026) có thể khác xa tác động nội bộ thực tế, đặc biệt với các công cụ shadow AI đang lộ dữ liệu hằng ngày.
