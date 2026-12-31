# Quickstart: Booking Reservation and Expiration

Các kịch bản xác nhận tính năng chạy đúng đầu-cuối **sau khi đã implement**. Chi tiết request và lỗi:
[contracts/reservations-api.md](./contracts/reservations-api.md).

## 0. Chuẩn bị

```bash
cd medbook
RESERVATION_TTL_MINUTES=1 docker compose up --build   # 1 phút để demo hết hạn; bỏ biến này để dùng 10 phút
```

Điều kiện: `docker-compose.yml` chuyển tiếp biến này
(`RESERVATION_TTL_MINUTES: ${RESERVATION_TTL_MINUTES:-10}`). Trong ví dụ: An = người dùng 1, Linh = 3,
nhân viên Mai = 2. Slot 3 là khung giờ trống ngày mai.

```bash
B=http://localhost:4300/api
call() { curl -s -w '\n%{http_code}\n' -X "$2" "$B$3" -H "X-Demo-User-Id: $1" -H 'Content-Type: application/json' ${4:+-d "$4"}; }
```

## 1. Giữ, gửi lặp, tranh chấp (US1, US3)

| Bước | Lệnh | Kỳ vọng |
| --- | --- | --- |
| 1 | `call 1 POST /reservations '{"slotId":3,"requestKey":"k1"}'` | `201`, `RESERVED`, có `expiresAt` |
| 2 | Chạy lại đúng lệnh bước 1 | `200`, cùng `id` |
| 3 | `call 3 POST /reservations '{"slotId":3,"requestKey":"k2"}'` | `409 Khung giờ không còn trống` |
| 4 | `call 3 POST /appointments '{"slotId":3}'` | `409 Khung giờ đã được đặt` |
| 5 | `call 1 POST /reservations '{"slotId":5,"requestKey":"k3"}'` | `409 Bạn đang giữ một khung giờ khác…` |

## 2. Xác nhận (US1)

1. `call 3 POST /reservations/<id>/confirm` → `403`.
2. `call 1 POST /reservations/<id>/confirm` → `201`, lịch hẹn `status: "booked"`.
3. Chạy lại bước 2 → `409`.
4. `call 2 POST /appointments/<appointmentId>/confirm` → `200`, nhân viên duyệt như trước.

## 3. Hết hạn và danh sách chờ (US2)

1. Nhân viên thêm Linh vào danh sách chờ Tim mạch:
   `call 2 POST /waitlist '{"patientId":2,"specializationId":1,"priority":"high"}'` → `201`.
2. An giữ slot 8 (Tim mạch): `call 1 POST /reservations '{"slotId":8,"requestKey":"k4"}'` → `201`.
3. Chờ quá thời hạn thêm khoảng 5 giây, không thao tác gì.
4. `call 1 GET /my-reservations` → lượt giữ `EXPIRED`.
5. `call 1 POST /reservations/<id>/confirm` → `409`, thông báo chọn lại khung giờ.
6. `call 3 GET /my-offers` → có đề xuất `pending` cho slot 8.
7. `call 5 POST /reservations '{"slotId":8,"requestKey":"k5"}'` → `201`, khung giờ mở cho người khác.

## 4. Nhân viên sửa khung giờ đang giữ

1. An giữ slot 5, rồi `call 2 PUT /slots/5 '{"status":"booked"}'` → `200`.
2. `call 1 GET /my-reservations` → lượt giữ `CANCELLED`; slot 5 vẫn bị chặn.

## 5. Khởi động lại

1. `call 1 POST /reservations '{"slotId":10,"requestKey":"k6"}'` → `201`.
2. `docker compose restart app`, đợi ứng dụng lên lại (trong thời hạn giữ).
3. `call 3 POST /reservations '{"slotId":10,"requestKey":"k7"}'` → vẫn `409` (research R10).

## 6. Giao diện

Đăng nhập An, mở khung giờ của một bác sĩ: mỗi dòng có "Giữ chỗ" (luồng cũ) và "Tạm giữ 10 phút". Bấm nút
mới → khối "Khung giờ đang giữ" hiện đếm ngược, nút xác nhận và nút hủy.

## 7. Test tự động

```bash
export DATABASE_URL="postgres://medbook:medbook@localhost:55432/medbook_test"  # DB riêng: test xóa sạch dữ liệu
npm run lint && npm run test:trace && npm test && npm run test:e2e
```

Kỳ vọng: tất cả xanh, `tests/api.test.js` không bị sửa.
