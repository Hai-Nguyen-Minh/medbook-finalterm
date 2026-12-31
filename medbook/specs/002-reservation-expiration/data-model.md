# Phase 1 Data Model: Booking Reservation and Expiration

**Nguồn**: [spec.md](./spec.md) Key Entities, FR-001…FR-018; quyết định ở [research.md](./research.md).

Một bảng mới, thêm vào `src/db/migrate.js` bằng `create table if not exists`. Không thêm, sửa hay xóa
cột nào của 8 bảng hiện có.

## 1. `slot_reservations` — Lượt giữ chỗ

| Cột | Kiểu | Null | Ghi chú |
| --- | --- | :---: | --- |
| `id` | serial | ✗ | PK |
| `slot_id` | integer | ✗ | FK → `slots(id)`; bất biến |
| `patient_id` | integer | ✗ | FK → `patients(id)`; chủ sở hữu, bất biến |
| `request_key` | varchar(100) | ✗ | Khóa định danh yêu cầu do client sinh |
| `type` | varchar(20) | ✗ | `in_person` (mặc định) hoặc `online`; chép sang lịch hẹn khi xác nhận |
| `status` | varchar(20) | ✗ | Mặc định `RESERVED`; CHECK trong 4 giá trị của FR-009 |
| `created_at` | timestamptz | ✗ | `clock_timestamp()` lúc tạo |
| `expires_at` | timestamptz | ✗ | `created_at` + `RESERVATION_TTL_MINUTES` (mặc định 10 phút) |
| `confirmed_at` | timestamptz | ✓ | Đặt khi → `CONFIRMED` |
| `cancelled_at` | timestamptz | ✓ | Đặt khi → `CANCELLED` |
| `expired_at` | timestamptz | ✓ | Thời điểm hệ thống xử lý hết hạn (có thể muộn hơn `expires_at` vài giây) |
| `appointment_id` | integer | ✓ | FK → `appointments(id)`; có giá trị khi `CONFIRMED` |

### Index

```sql
create unique index if not exists one_active_reservation_per_slot
  on slot_reservations(slot_id) where status = 'RESERVED';

create unique index if not exists one_active_reservation_per_patient
  on slot_reservations(patient_id) where status = 'RESERVED';

create unique index if not exists one_reservation_per_request_key
  on slot_reservations(patient_id, request_key);

create index if not exists reservations_due
  on slot_reservations(expires_at) where status = 'RESERVED';
```

Ba index đầu là lớp phòng thủ cuối theo Nguyên tắc V. Lỗi `23505` được dịch theo tên index:

| Index bị vi phạm | Kết quả |
| --- | --- |
| `one_active_reservation_per_slot` | `409` khung giờ không còn trống |
| `one_active_reservation_per_patient` | `409` đang giữ khung giờ khác |
| `one_reservation_per_request_key` | Rollback, đọc lại lượt giữ theo khóa, xử lý như yêu cầu lặp |

## 2. Vòng đời trạng thái

```mermaid
stateDiagram-v2
    [*] --> RESERVED: bệnh nhân giữ chỗ
    RESERVED --> CONFIRMED: chủ lượt giữ xác nhận, trước expires_at
    RESERVED --> EXPIRED: hệ thống quét, từ expires_at trở đi
    RESERVED --> CANCELLED: chủ lượt giữ hủy trước expires_at, hoặc nhân viên sửa khung giờ
    CONFIRMED --> [*]
    EXPIRED --> [*]
    CANCELLED --> [*]
```

Ba trạng thái sau là trạng thái cuối. Mọi phép chuyển dùng `update … where status = 'RESERVED' and …
returning`; không có dòng trả về nghĩa là phép chuyển bị từ chối.

| Chuyển | Điều kiện thêm | `slots.status` | Tác dụng khác |
| --- | --- | --- | --- |
| tạo → `RESERVED` | slot `available`, `date >= current_date` | `available` → `booked` | |
| → `CONFIRMED` | `expires_at > clock_timestamp()` | giữ `booked` | tạo một lịch hẹn `booked` |
| → `EXPIRED` | `expires_at <= clock_timestamp()` | `booked` → `available` | xét danh sách chờ sau commit |
| → `CANCELLED` (bệnh nhân) | `expires_at > clock_timestamp()` | `booked` → `available` | xét danh sách chờ sau commit |
| → `CANCELLED` (nhân viên sửa slot) | không | theo yêu cầu của nhân viên ([research.md](./research.md) R8) | hook 001 sẵn có nếu slot về `available` |

Hủy lịch hẹn sau khi đã `CONFIRMED` đi theo luồng cũ; lượt giữ vẫn là `CONFIRMED` và khung giờ giữ
lại được, vì index chỉ tính `RESERVED`.

**Bất biến**: lượt giữ `RESERVED` tồn tại ⇒ `slots.status = 'booked'` và slot không có lịch hẹn `booked`
hoặc `confirmed`.

## 3. Quy tắc nghiệp vụ

Quyết định ngày 2026-12-31 do Dũng (nhóm 33) trả lời trong `/speckit-clarify`.

| Mã | Quy tắc | Thành phần chịu trách nhiệm | Nguồn quyết định |
| --- | --- | --- | --- |
| `RS-BR-01` | Mỗi khung giờ có tối đa một lượt `RESERVED`, và chỉ giữ được khung giờ khả dụng | `reservationService.createReservation` + index | FR-001, FR-002, FR-005 |
| `RS-BR-02` | Mỗi bệnh nhân có tối đa một lượt `RESERVED` | `reservationService.createReservation` + index | FR-017, Clarifications 2026-12-31 |
| `RS-BR-03` | Lượt giữ có hiệu lực 10 phút; từ `expires_at` trở đi là hết hạn | `reservationRepository` (điều kiện SQL) | FR-011, Edge Case, spec 2026-12-29 |
| `RS-BR-04` | Yêu cầu lặp cùng khóa trả lại đúng lượt giữ cũ | `reservationService.createReservation` + index | FR-006 |
| `RS-BR-05` | Chỉ chủ lượt giữ xác nhận được; xác nhận tạo đúng một lịch hẹn chờ duyệt | `reservationService.confirmReservation` | FR-014, Clarifications 2026-12-31 |
| `RS-BR-06` | Chỉ chủ lượt giữ hủy được; nhân viên không có thao tác hủy riêng | `reservationService.cancelReservation` | FR-018, Clarifications 2026-12-31 |
| `RS-BR-07` | Nhân viên sửa khung giờ đang giữ thì lượt giữ tự hủy | `slotService.updateSlot` | FR-018, Edge Case |
| `RS-BR-08` | Lượt quá hạn tự chuyển `EXPIRED` và trả khung giờ; chạy lặp không gây tác dụng phụ | `reservationService.sweepExpiredReservations` | FR-003, FR-008, FR-012 |
| `RS-BR-09` | Khung giờ trống lại từ lượt giữ thì xét danh sách chờ | Tầng điều phối: `reservations.routes.js`, `server.js` | FR-016, Clarifications 2026-12-31 |
| `RS-BR-10` | Khung giờ đang giữ bị từ chối ở luồng đặt trực tiếp | `appointmentService.bookAppointment` (không đổi mã) | FR-015, Clarifications 2026-12-31 |

## 4. Quan hệ

```mermaid
erDiagram
    SLOTS ||--o{ SLOT_RESERVATIONS : "được giữ"
    PATIENTS ||--o{ SLOT_RESERVATIONS : "sở hữu"
    SLOT_RESERVATIONS |o--o| APPOINTMENTS : "CONFIRMED tạo một lịch hẹn"
```
