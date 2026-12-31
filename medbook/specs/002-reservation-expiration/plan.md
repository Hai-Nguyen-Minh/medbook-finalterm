# Implementation Plan: Booking Reservation and Expiration

**Branch**: `002-reservation-expiration` | **Date**: 2026-12-31 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-reservation-expiration/spec.md`

## Summary

Bệnh nhân giữ tạm một khung giờ trong 10 phút rồi tự xác nhận để tạo lịch hẹn chờ nhân viên duyệt; quá hạn
thì hệ thống tự trả khung giờ và xét danh sách chờ. Giải pháp: một bảng mới `slot_reservations`, bốn endpoint
mới, và một tiến trình quét `setInterval` mỗi 5 giây. Trong lúc giữ, `slots.status` là `booked`, nên các luồng
cũ tự từ chối khung giờ mà không đổi hợp đồng. Tranh chấp được chặn bằng khóa dòng slot và ba unique index.

## Technical Context

**Language/Version**: JavaScript, Node.js 20, CommonJS (backend), ES module (frontend)

**Primary Dependencies**: `express` ^4.19.2, `pg` ^8.12.0; không thêm gì

**Storage**: PostgreSQL 16; thêm bảng `slot_reservations` ([data-model.md](./data-model.md))

**Testing**: `node:test` (unit, integration, đồng thời) và Playwright (E2E), như hiện có

**Target Platform**: Container `node:20-alpine`, khởi động bằng `docker compose up`

**Project Type**: Ứng dụng web nguyên khối, ba tầng, frontend tĩnh không build

**Performance Goals**: Lượt quá hạn được giải phóng trong khoảng 5 giây cộng thời gian xử lý (FR-012). Dự án
không đặt chỉ tiêu tải.

**Constraints**: 16 endpoint cũ và các endpoint của 001 giữ nguyên hợp đồng; `tests/api.test.js` không bị sửa;
tiến trình quét chỉ chạy trong `start()` để không chen vào test

**Scale/Scope**: 1 bảng, 4 endpoint, 3 file nguồn backend mới, 1 file giao diện mới; quy mô demo, một tiến
trình ứng dụng (thiết kế vẫn đúng khi nhiều tiến trình cùng quét)

Không còn `NEEDS CLARIFICATION`.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Nguyên tắc | Trước Phase 0 | Sau Phase 1 | Căn cứ |
| --- | :---: | :---: | --- |
| I. Không phá hợp đồng | PASS | PASS | Chỉ thêm endpoint. `updateSlot` đổi bên trong, giữ request/response/mã lỗi; cần test hồi quy (G5) |
| II. Không thêm dependency | PASS | PASS | `setInterval` có sẵn của Node |
| III. Phân lớp | PASS | PASS | `reservationService` chỉ gọi repository; nối sang `offerService` ở route và `server.js` (R9) |
| IV. SQL tham số hóa | PASS | PASS | Áp dụng cho mọi câu trong `reservationRepository` |
| V. Đồng thời an toàn | PASS | PASS | Khóa slot trước, cập nhật có điều kiện, 3 unique index (R2, R3); đóng luôn HT-GAP-10 |
| VI. Quy tắc có mã và nguồn | PASS | PASS | `RS-BR-01…10` trong data-model.md |
| VII. Tài liệu trước | PASS | PASS | Chưa có mã nguồn nào của tính năng này |
| VIII. Test từ tiêu chí | Chuyển tiếp | Chuyển tiếp | `tasks.md` sinh test từ bảng truy vết bên dưới |
| Đặt chỗ: thời gian và vòng đời | PASS | PASS | `timestamptz`, `clock_timestamp()`, hết hạn idempotent (R4, R5) |
| Đặt chỗ: bảo mật và kiểm thử | PASS | PASS | Quyền sở hữu ở service. Bốn nhóm test bắt buộc đều có trong bảng truy vết; "gia hạn" không áp dụng (R12) |
| Seed không ghi đè dữ liệu | PASS | PASS | Sửa `seed.js` để giữ khung giờ đang `RESERVED` (R10) |

Không có vi phạm.

## Project Structure

### Documentation (this feature)

```text
specs/002-reservation-expiration/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/reservations-api.md
├── checklists/requirements.md
└── tasks.md                      # do /speckit-tasks tạo
```

### Source Code (`medbook/`)

```text
src/
├── db/migrate.js                          # SỬA: bảng slot_reservations và 4 index
├── db/seed.js                             # SỬA: không mở lại slot đang RESERVED (R10)
├── repositories/reservationRepository.js  # MỚI: SQL của slot_reservations
├── repositories/slotRepository.js         # SỬA: updateSlot chạy được trên client của giao dịch
├── repositories/appointmentRepository.js  # SỬA: countActiveBySlot chạy được trên client của giao dịch
├── services/reservationService.js         # MỚI: createReservation, listMyReservations, confirmReservation,
│                                          #   cancelReservation, sweepExpiredReservations
├── services/slotService.js                # SỬA: updateSlot trong giao dịch, hủy lượt giữ (R8)
└── routes/reservations.routes.js          # MỚI: 4 endpoint, hook danh sách chờ khi hủy
server.js                                  # SỬA: mount router; quét định kỳ và hook danh sách chờ trong start()
docker-compose.yml, .env.example           # SỬA: RESERVATION_TTL_MINUTES, RESERVATION_SWEEP_INTERVAL_MS
public/
├── index.html                             # SỬA: khối "Khung giờ đang giữ"
├── js/main.js                             # SỬA: nạp và làm mới khối mới
├── js/views/reservation.js                # MỚI: giữ, đếm ngược, xác nhận, hủy
└── js/views/patient.js                    # SỬA: thêm nút "Tạm giữ 10 phút"
tests/
├── reservation.test.js                    # MỚI: unit và integration
├── e2e/reservation.spec.js                # MỚI: giao diện
└── regression/manifest.json               # SỬA: chỉ đăng ký thêm test mới (--update-manifest)
```

**Structure Decision**: Giữ cấu trúc ba tầng hiện có. `sweepExpiredReservations()` trả danh sách `slotId` vừa
giải phóng; một hàm trong `server.js` gọi nó rồi gọi `offerService.triggerForSlot` cho từng slot. Hàm này được
export để test gọi trực tiếp mà không cần `start()`.

## Luồng xử lý

**Giữ chỗ**: validate → `begin` → khóa slot → tìm theo `requestKey` (có thì trả lượt cũ) → kiểm tra khả dụng →
kiểm tra giới hạn một lượt → chèn `RESERVED` → slot `booked` → `commit`.

**Xác nhận / hủy**: đọc lượt giữ → kiểm tra chủ sở hữu → `begin` → khóa slot → cập nhật có điều kiện → tạo lịch
hẹn, hoặc slot `available` → `commit` → (hủy) xét danh sách chờ.

**Quét**: lấy các lượt quá hạn → mỗi lượt một giao dịch: khóa slot, cập nhật có điều kiện, slot `available` →
sau commit xét danh sách chờ.

## Truy vết

`AC-x.y` là kịch bản nghiệm thu số *y* của User Story *x* trong spec.md; `EC-n` là Edge Case thứ *n*. Test
mới gắn mã này vào tiêu đề.

| Yêu cầu | Quy tắc | Thành phần | Kiểm chứng bằng |
| --- | --- | --- | --- |
| FR-001, FR-011 | `RS-BR-01`, `03` | `createReservation` | AC-1.1 |
| FR-002 | `RS-BR-01` | `createReservation` | AC-1.2 |
| FR-003, FR-012 | `RS-BR-08` | `sweepExpiredReservations`, `server.js` | AC-2.1, AC-2.3 |
| FR-004 | `RS-BR-03` | `confirmReservation` | AC-2.2, EC-1 |
| FR-005 | `RS-BR-01` | khóa slot, index theo slot | AC-3.1: hai bệnh nhân khác nhau, đồng thời |
| FR-006 | `RS-BR-04` | `createReservation`, index theo khóa | AC-3.2: gửi lặp tuần tự và đồng thời |
| FR-007 | `RS-BR-03` | `timestamptz`, response ISO UTC | AC-1.1; E2E hiển thị giờ máy |
| FR-008 | `RS-BR-08` | `sweepExpiredReservations` | AC-2.1: quét hai lần; quét trễ khi slot đã có lượt giữ mới |
| FR-009 | — | cập nhật có điều kiện | AC-2.2; xác nhận và hủy từ từng trạng thái cuối |
| FR-010 | `RS-BR-05`, `06` | `demoAuth`, `requireRole`, service | AC-1.6; các lỗi 400, 401, 403, 404 trong contract |
| FR-013 | — | không có mã gửi thông báo | Rà soát mã |
| FR-014 | `RS-BR-05` | `confirmReservation` | AC-1.3; hai lần xác nhận đồng thời; xác nhận tranh chấp với quét |
| FR-015 | `RS-BR-10` | `bookAppointment` (không đổi), `patient.js` | AC-1.7; bộ hồi quy; E2E |
| FR-016 | `RS-BR-09` | route hủy, `server.js` | AC-2.4: hết hạn và hủy; Offer Engine lỗi vẫn trả slot; EC-3 |
| FR-017 | `RS-BR-02` | `createReservation`, index theo bệnh nhân | AC-1.4, EC-4: hai khung giờ, đồng thời |
| FR-018 | `RS-BR-06`, `07` | `cancelReservation`, `updateSlot` | AC-1.5, AC-1.6, EC-2: đủ 3 dòng của bảng R8 |
| (hiến pháp) seed | — | `seed.js` | Chạy lại `migrateAndSeed()` khi đang có lượt giữ |

## Rủi ro cần chú ý khi implement

- **`updateSlot` là đường mã cũ**: chạy `tests/regression/slot-management.test.js` trước và sau khi sửa.
- **Không gọi `pool.query` trong lúc đang giữ giao dịch**: các hàm repository dùng trong giao dịch phải nhận
  `client`, nếu không sẽ đọc ngoài giao dịch và có thể cạn pool.
- **Điều kiện thời gian phải nằm trong câu `update`**, chạy sau khi đã khóa slot (R4).
- **FR-006 của 001**: spec 002 mở rộng sự kiện kích hoạt danh sách chờ. Khi chạy `/speckit-tasks`, thêm một
  task ghi chú tham chiếu chéo trong spec 001 để hai tài liệu không lệch nhau.

## Complexity Tracking

Không có vi phạm cần biện minh.
