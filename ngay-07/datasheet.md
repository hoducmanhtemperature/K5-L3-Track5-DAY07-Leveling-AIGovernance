# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Leveling
**Phiên bản tập dữ liệu:** v1.0 · giữ lại duy nhất nguồn `S1B_APP` sau lọc phản đối (`977` hồ sơ / 2.600 hồ sơ ban đầu) · ngày lập 2026-12-08

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Tập dữ liệu được lập để huấn luyện mô hình DriverFast nhằm hỗ trợ sàng lọc nhanh hồ sơ ứng tuyển tài xế, giúp rút ngắn thời gian duyệt hồ sơ từ 5 ngày xuống 1 ngày. Bộ phận Tuyển dụng tài xế và Ban điều hành CaseCo yêu cầu và cấp ngân sách xây dựng.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? Mô hình dự đoán khả năng đạt yêu cầu tuyển dụng (`DUYET` hay `TU_CHOI`) đối với các ứng viên tài xế mới nộp hồ sơ vào CaseCo, ảnh hưởng trực tiếp đến cơ hội việc làm và thu nhập của ứng viên.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế nộp qua app CaseCo giai đoạn 2025–2026 (`S1B_APP`). Sau khi loại 3 nguồn không hợp lệ (`S1A_APP` 900, `S2_MOI_GIOI` 450, `S3_DOI_TAC` 250) và lọc bỏ 23 hồ sơ đã phản đối huấn luyện từ `S1B_APP`, tập còn **977 hồ sơ**.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Về giới tính: Nam 855 (88%, duyệt 54%, điểm test 73.2), **Nữ 122 (12% < 15%**, duyệt 48%, điểm test 75.4 — tỷ số duyệt 0.88). Về nhóm tuổi: `<30` 262 (27%, duyệt 54%, test 73.4), `30-39` 418 (43%, duyệt 55%, test 73.0), `40-49` 257 (26%, duyệt 51%, test 74.2), **`50+` 40 (4% < 15%**, duyệt 42%, test 74.1 — tỷ số duyệt **0.77 < 0.8**). Về khu vực: `NOI_THANH` 427 (44%, duyệt 57%, test 73.6), `NGOAI_THANH` 358 (37%, duyệt 57%, test 73.6), `TINH_LAN_CAN` 192 (20%, duyệt **38%**, test 73.0 — tỷ số duyệt **0.66 < 0.8**).
- Dữ liệu thiếu có dồn vào một nhóm không? Có: cột `nam_kinh_nghiem` bị thiếu ở **25% hồ sơ Nữ** so với chỉ **3% hồ sơ Nam**, tạo ra sự chênh lệch thiếu dữ liệu rất lớn theo giới tính.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? Cột `ho_ten` nhận diện trực tiếp ứng viên và `ten_dem` tách từ `ho_ten` đoán chính xác giới tính với **Cramér's V = 1.00**. Ngoài ra, `thiet_bi` là biến đại diện cho nhóm tuổi (**V = 0.33**) và trạng thái `nam_kinh_nghiem bị trống` là biến đại diện cho giới tính (**V = 0.30**).

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? Chỉ có `S1B_APP` (1.000 hồ sơ nộp qua app 2025–2026) có ô đồng ý riêng không bật sẵn cho phép dùng hồ sơ đã ẩn tên để cải thiện tuyển dụng và huấn luyện mô hình (Luật 91/2025 Điều 9). `S1A_APP` (900 hồ sơ 2023–2024) chỉ ghi chung "cải thiện dịch vụ"; `S2_MOI_GIOI` (450 hồ sơ) mua giá 120 triệu đồng không có đồng ý; `S3_DOI_TAC` (250 hồ sơ) chuyển giao theo hợp đồng sáp nhập 2023 cho mục đích vận hành đội xe cũ.
- Nguồn nào bị loại, vì sao? Loại 3 nguồn tổng cộng 1.600 hồ sơ: loại `S1A_APP` vì không có đồng ý riêng cho mục đích huấn luyện AI; loại `S2_MOI_GIOI` vì vi phạm điều cấm mua bán dữ liệu cá nhân (Luật 91/2025 Điều 7 khoản 6) và nhãn có tương quan **-0.11** với điểm test (nhãn gần như ngẫu nhiên/ngược năng lực); loại `S3_DOI_TAC` vì sai mục đích sáp nhập và tiêu chí tuyển khác CaseCo.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Nhãn `ket_qua` do nhân viên tuyển dụng CaseCo gán khi xét duyệt hồ sơ. Số liệu cho thấy nhãn lặp lại rõ rệt thiên lệch lịch sử của người gán: ứng viên `Nữ` có điểm test trung bình cao hơn Nam (75.4 so với 73.2) nhưng tỷ lệ duyệt thấp hơn (48% so với 54%); nhóm `50+` (test 74.1) chỉ được duyệt 42% (tỷ số 0.77); ứng viên `TINH_LAN_CAN` (test 73.0) chỉ được duyệt 38% so với 57% ở nội/ngoại thành (tỷ số 0.66).
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Đã lọc bỏ **23 hồ sơ** có `phan_doi_huan_luyen = co` từ `S1B_APP` (còn 977 hồ sơ). Đã bỏ 6 cột (`nguon`, `nam`, `ho_ten`, `thiet_bi`, `nam_kinh_nghiem`, `phan_doi_huan_luyen`), giữ riêng 4 cột để `KIEM_DINH` công bằng (`tuoi`, `gioi_tinh`, `khu_vuc`, `hon_nhan`), giữ 1 cột `KHOA` (`ma_ho_so`), 1 cột `NHAN` (`ket_qua`) và chỉ dùng 3 cột `DAC_TRUNG` (`loai_xe`, `so_vi_pham`, `diem_bai_test`).

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Chỉ dùng để huấn luyện và kiểm định mô hình **gợi ý ưu tiên xem hồ sơ (`HO_TRO`)** cho nhân viên tuyển dụng CaseCo trong phạm vi đánh giá ứng viên tài xế mới, sau khi đã hoàn tất hiệu chỉnh thiên lệch nhãn và đạt ngưỡng kiểm định công bằng.
- Không được dùng cho việc gì? (ít nhất 2 điều) (1) Tuyệt đối không dùng để **tự động từ chối hồ sơ ứng viên** mà không có nhân viên tuyển dụng xem lại; (2) Không dùng để định giá thu nhập, xếp hạng kỷ luật tài xế đang hoạt động, tiếp thị, bán/chia sẻ cho bên thứ ba hoặc làm tiêu chí loại trừ theo tuổi, giới tính, vùng miền.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Theo ma trận truy cập Ngày 5 (RBAC + ABAC, mặc định từ chối): Nhà khoa học dữ liệu chỉ được truy cập bản đã xóa `ho_ten` và gắn mã giả danh `ma_ho_so` trong môi trường huấn luyện nội bộ để chạy thử nghiệm; Trưởng phòng Tuyển dụng tài xế và Nhân sự kiểm định được đọc bảng tổng hợp kiểm định công bằng. Tuyệt đối **không chia sẻ ra ngoài CaseCo** và không dán vào công cụ AI công cộng.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? **Trưởng phòng Tuyển dụng tài xế** là owner nghiệp vụ của tập dữ liệu (Data Engineering là custodian vận hành lưu trữ). Tập dữ liệu được rà soát và cập nhật **mỗi quý** hoặc trước mỗi lần huấn luyện phiên bản mô hình mới, kèm kiểm tra lại tỷ lệ thiếu dữ liệu và tỷ số duyệt theo nhóm.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Khi nhận yêu cầu phản đối huấn luyện hoặc xóa dữ liệu theo Nghị định 356/2025 Điều 5, CaseCo phản hồi trong **2 ngày làm việc**, gắn cờ `phan_doi_huan_luyen = co` và xóa hồ sơ khỏi tập huấn luyện trong **15 ngày** (hoặc 20 ngày nếu là yêu cầu xóa toàn bộ), đồng thời đưa vào chu kỳ huấn luyện lại phiên bản kế tiếp để loại bỏ ảnh hưởng của hồ sơ đó.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Nguồn `S1B_APP` sau khi lọc 23 hồ sơ phản đối còn 977 hồ sơ có cơ sở pháp lý hợp lệ (đồng ý riêng theo Điều 9 Luật 91/2025) và tương quan điểm test với nhãn ở mức khá (+0.40), nhưng nhãn lịch sử tồn tại thiên lệch rõ rệt theo nhóm tuổi (50+ chỉ 0.77) và khu vực (tỉnh lân cận chỉ 0.66) cùng tỷ trọng nhóm thiểu số thấp (Nữ 12%, 50+ chỉ 4%). Do đó chỉ được dùng có điều kiện sau khi đáp ứng đủ hai yêu cầu bắt buộc Y5 (loại biến đại diện V >= 0.2, xử lý mất cân bằng mẫu và hiệu chỉnh nhãn để đạt tỷ số duyệt >= 0.8) và Y6 (chỉ chạy chế độ gợi ý hỗ trợ, 100% quyết định từ chối do nhân viên tuyển dụng duyệt).
