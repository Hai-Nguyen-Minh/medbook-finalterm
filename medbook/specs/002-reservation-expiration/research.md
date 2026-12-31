# Phase 0 Research: Booking Reservation and Expiration

**Date**: 2026-12-31 | **Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)

Mỗi mục ghi quyết định, lý do và phương án đã bỏ. Dẫn chứng lấy từ mã nguồn tại commit `a7a6b65`
và `context/boi-canh-chung/`.

## R1. Biểu diễn "đang giữ" ở đâu?

- **Quyết định**: Bảng mới `slot_reservations` giữ vòng đời lượt giữ. Trong lúc `RESERVED`,
  `slots.status` là `booked`. Không thêm giá trị mới cho `slots.status`.
- **Lý do**: `booked` hiện đã mang nghĩa "khung giờ này không nhận bệnh nhân" (ADR-003), kể cả khi
  không có lịch hẹn. Nhờ đó mọi luồng cũ tự xử lý đúng mà không đổi hợp đồng: đặt trực tiếp trả
  `409 Khung giờ đã được đặt` (FR-015), danh sách khung giờ trống tự ẩn khung giờ đang giữ, Offer
  Engine không gửi đề xuất cho khung giờ đang giữ.
- **Đã bỏ**:
  - Thêm `held` vào `slots.status`: response của `GET /api/slots` xuất hiện giá trị lạ, vi phạm
    Nguyên tắc I, và phải sửa CHECK constraint đang chạy.
  - Để `slots.status = available` rồi lọc bằng join: phải sửa mọi câu truy vấn và luồng đặt cũ; sót
    một chỗ là đặt trùng.
  - Thêm trạng thái `reserved` vào `appointments`: lượt giữ sẽ lọt vào "Lịch của tôi" và danh sách
    của nhân viên.

## R2. Chống giữ trùng (FR-002, FR-005, FR-017)

- **Quyết định**: Hai lớp. Lớp 1: giao dịch khóa dòng `slots` (`for update`) trước khi đọc và ghi.
  Lớp 2: hai unique index từng phần `where status = 'RESERVED'`, một theo `slot_id`, một theo
  `patient_id`.
- **Lý do**: Khóa slot chỉ tuần tự hóa các yêu cầu cùng khung giờ. Hai yêu cầu của cùng một bệnh nhân
  cho **hai khung giờ khác nhau** khóa hai dòng khác nhau và cùng vượt qua bước kiểm tra; chỉ index
  theo `patient_id` chặn được. Lỗi `23505` được dịch theo tên constraint, không lộ thành lỗi 500.
- **Đã bỏ**: khóa thêm dòng `patients` (thêm một thứ tự khóa phải bảo vệ); đếm rồi ghi (vi phạm
  Nguyên tắc V).

## R3. Thứ tự khóa

- **Quyết định**: Mọi luồng của tính năng này khóa `slots` trước, rồi mới cập nhật
  `slot_reservations`. Khi chỉ có mã lượt giữ, đọc `slot_id` không khóa trước (giá trị bất biến), khóa
  slot, rồi mới cập nhật có điều kiện.
- **Lý do**: Xác nhận, hủy, hết hạn và nhân viên sửa khung giờ có thể xảy ra cùng lúc trên một khung
  giờ; một thứ tự khóa duy nhất loại bỏ deadlock giữa chúng. Không luồng nào ở đây khóa dòng
  `appointments` hay `appointment_offers` có sẵn, nên không tạo vòng chờ với `cancelAppointment` và
  `acceptOffer`.

## R4. Đồng hồ và mốc hết hạn (FR-003, FR-007, Edge Case "sát `expires_at`")

- **Quyết định**: Cột `timestamptz`. So sánh bằng `clock_timestamp()` của PostgreSQL, đặt ngay trong
  câu `update … where status = 'RESERVED' and expires_at > clock_timestamp()`, chạy **sau khi** đã giữ
  khóa slot. Hết hạn dùng điều kiện bù: `expires_at <= clock_timestamp()`.
- **Lý do**: `now()` trả thời điểm **bắt đầu giao dịch**. Yêu cầu xác nhận bắt đầu trước hạn nhưng
  chờ khóa qua hạn sẽ được chấp nhận sai nếu dùng `now()`. Hai điều kiện bù nhau nên tại đúng
  `expires_at` chỉ có một kết quả: hết hạn. Một đồng hồ duy nhất tránh lệch giờ giữa ứng dụng và DB.
- **Hiển thị**: API trả ISO 8601 UTC kèm `secondsLeft`; trình duyệt quy đổi sang giờ máy người dùng.
- **Đã bỏ**: `now()` như tính năng 001; `Date.now()` của Node.

## R5. Tự động hết hạn (FR-003, FR-008, FR-012)

- **Quyết định**: `setInterval` trong `start()`, mặc định mỗi 5 giây
  (`RESERVATION_SWEEP_INTERVAL_MS=5000`). Mỗi lượt quá hạn được xử lý trong một giao dịch riêng: khóa
  slot, cập nhật có điều kiện, và **chỉ khi có dòng được đổi** mới trả slot về `available`.
- **Lý do**: Độ trễ tối đa khoảng 5 giây cộng thời gian xử lý, khớp "vài giây" của FR-012. Chạy lặp
  hoặc hai lượt quét chồng nhau thì lượt sau không đổi được dòng nào, nên không chạm slot. Vì index R2
  bảo đảm chỉ một lượt `RESERVED` trên mỗi slot, dòng vừa đổi chắc chắn là lượt đang chiếm slot, không
  thể giải phóng nhầm lượt mới hơn. Một lượt lỗi chỉ ghi log, không chặn các lượt còn lại.
- **Hệ quả chấp nhận**: Trong vài giây giữa lúc quá hạn và lúc quét, khung giờ vẫn báo không còn
  trống. Việc **xác nhận** thì bị từ chối ngay tại `expires_at` (R4), không phụ thuộc tiến trình quét.
- **Đã bỏ**: chỉ hết hạn khi có người truy cập (trái FR-003); `setTimeout` cho từng lượt (mất khi khởi
  động lại); `pg_cron` hoặc thư viện lập lịch (trái Nguyên tắc II).

## R6. Yêu cầu lặp (FR-006, SC-004)

- **Quyết định**: Client gửi `requestKey` bắt buộc trong body. Unique index
  `(patient_id, request_key)`. Lặp lại cùng khóa và cùng `slotId` trả **trạng thái hiện tại** của lượt
  giữ cũ với mã `200` (lần đầu là `201`). Cùng khóa nhưng khác `slotId` trả `409`.
- **Lý do**: Kiểm tra khóa **trước** kiểm tra khung giờ trống; nếu không, lần gửi lại hợp lệ sẽ gặp
  `409 không còn trống` do chính lượt giữ của mình. Khóa theo từng bệnh nhân để không đọc được lượt giữ
  của người khác bằng cách đoán khóa.
- **Đã bỏ**: suy ra lặp từ `(patient, slot)` (không phân biệt được gửi lại với giữ lại sau khi hết
  hạn); bảng idempotency chung (quá mức cho một endpoint).

## R7. Xác nhận tạo lịch hẹn (FR-014)

- **Quyết định**: Một giao dịch: khóa slot → cập nhật có điều kiện sang `CONFIRMED` → chèn lịch hẹn
  `booked` → ghi `appointment_id`. `slots.status` giữ nguyên `booked`. `reservationService` gọi
  `appointmentRepository.create`, không gọi `appointmentService`.
- **Lý do**: Nguyên tắc III cấm service gọi service. Không có thời điểm nào slot trống giữa giữ chỗ và
  lịch hẹn. Index `one_active_appointment_per_slot` sẵn có là lớp phòng thủ cuối.
- **Hình thức khám**: chọn lúc giữ (`in_person` mặc định); giá trị lạ trả `400`, không đổi âm thầm như
  HT-GAP-09.

## R8. Nhân viên sửa khung giờ đang giữ (FR-018, Edge Case)

- **Quyết định**: `slotService.updateSlot` chuyển sang một giao dịch: khóa slot → kiểm tra quy tắc cũ
  (HT-BR-15) → hủy lượt `RESERVED` nếu yêu cầu có `status`, `startTime` hoặc `endTime` → cập nhật slot.
  Request, response và mã lỗi giữ nguyên.
- **Kết quả theo từng yêu cầu**:

  | `PUT /api/slots/:id` | Lượt giữ | `slots.status` sau đó |
  | --- | --- | --- |
  | `{status: "booked"}` | `CANCELLED` | `booked` (nhân viên chặn) |
  | `{status: "available"}` | `CANCELLED` | `available` (nhân viên mở lại) |
  | chỉ đổi giờ | `CANCELLED` | giữ `booked` cho tới khi nhân viên mở lại, đúng Edge Case |

- **Lý do**: Hủy lượt giữ ở một bước sau commit sẽ để lại khe hở khi bệnh nhân xác nhận xen giữa. Thay
  đổi này cũng đóng HT-GAP-10 (kiểm tra rồi ghi không giao dịch) trên đúng đường mã phải chạm.
- **Đã bỏ**: chặn nhân viên bằng `409` khi khung giờ đang giữ (đổi hợp đồng cũ, trái Edge Case).

## R9. Nối với danh sách chờ (FR-016)

- **Quyết định**: Sau khi giao dịch giải phóng đã commit, gọi `offerService.triggerForSlot(slotId)` từ
  tầng điều phối: route khi bệnh nhân hủy, `server.js` khi quét hết hạn. Bọc `try/catch`, chỉ ghi log.
  Trường hợp nhân viên mở lại đã có sẵn hook trong `doctors.routes.js` (`booked` → `available`).
- **Lý do**: Đúng khuôn của 001 và Nguyên tắc III. Cần thiết vì một đề xuất bị từ chối **trong lúc**
  khung giờ đang bị giữ sẽ không chuyển tiếp được (`triggerForSlot` dừng khi slot không `available`);
  lần kích hoạt khi hết hạn nối lại chuỗi đó. Unique index của 001 biến kích hoạt thừa thành no-op.
- **Giới hạn đã biết**: nếu tiến trình dừng đúng giữa lúc commit và lúc kích hoạt, lượt xét danh sách
  chờ đó bị mất; khung giờ vẫn khả dụng. Tính năng 001 có cùng giới hạn này.

## R10. Khởi động lại không được xóa lượt giữ

- **Quyết định**: Sửa biểu thức `case` trong `src/db/seed.js`: slot mẫu có lượt `RESERVED` cũng được giữ
  `booked`, giống slot có lịch hẹn hoạt động.
- **Lý do**: Seed chạy mỗi lần khởi động và đặt lại slot 1–12 về trạng thái mẫu (HT-GAP-02). Không sửa
  thì khởi động lại sẽ mở khung giờ đang được giữ và bệnh nhân khác đặt được, trái SC-002 và ràng buộc
  "không ghi đè dữ liệu người dùng" của hiến pháp. `resetData()` không cần sửa: `truncate … cascade` tự
  lan sang bảng mới qua khóa ngoại.

## R11. Giao diện (FR-015, SC-001)

- **Quyết định**: Giữ nút đặt trực tiếp với nhãn **"Giữ chỗ"** như hiện tại; thêm nút
  **"Tạm giữ 10 phút"**. Thêm khối "Khung giờ đang giữ" có đếm ngược, nút xác nhận và nút hủy.
- **Lý do**: Nhãn "Giữ chỗ" nằm trong `HT-AC-03.1`, `HT-AC-04.1` và test E2E đã khóa trong manifest;
  đổi nhãn là đổi tiêu chí của chức năng cũ. Nhãn mới không chứa chuỗi "Giữ chỗ" nên bộ chọn của test
  cũ không khớp nhầm hai nút.
- **Đã bỏ**: đổi nút cũ thành "Đặt ngay". Rõ nghĩa hơn, nhưng phải sửa tài liệu `HT-AC` và test hồi quy
  đã duyệt; nếu nhóm muốn thì làm thành một thay đổi riêng.

## R12. Quyết định nhỏ khác

| Chủ đề | Quyết định | Căn cứ |
| --- | --- | --- |
| Giá trị trạng thái | Viết hoa `RESERVED`/`CONFIRMED`/`EXPIRED`/`CANCELLED` ở cả DB và API | Trùng nguyên văn spec, dễ truy vết |
| "Khả dụng" khi giữ | `status = 'available'` và `date >= current_date` | Cùng định nghĩa với danh sách khung giờ trống (HT-BR-12); không lặp lại HT-GAP-04 |
| Trùng giờ với lịch hẹn khác | Không chặn | Luồng đặt trực tiếp cũng không chặn (HT-GAP-03); spec không yêu cầu |
| Gia hạn lượt giữ | Ngoài phạm vi | Vòng đời FR-009 không có gia hạn; phần "gia hạn" trong ràng buộc kiểm thử của hiến pháp không áp dụng, phần "xác nhận trước hạn" vẫn áp dụng |
| Lỗi ngoài dự kiến | Endpoint mới trả `500 Lỗi máy chủ`, chi tiết chỉ vào log | Hiến pháp; không lặp lại HT-GAP-06 |
| Thời hạn | `RESERVATION_TTL_MINUTES`, mặc định 10 | FR-011; biến môi trường chỉ để demo và test |

Không còn mục `NEEDS CLARIFICATION`.
