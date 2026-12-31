# Contract: Giữ chỗ tạm thời (`slot_reservations`)

Bốn endpoint **mới** trong `src/routes/reservations.routes.js`. Không endpoint hiện có nào đổi request,
response hay mã lỗi.

Quy ước chung như hệ thống hiện có: thành công `{ "data": … }`, lỗi `{ "error": "<tiếng Việt>" }`, header
`X-Demo-User-Id` bắt buộc. Cả bốn endpoint yêu cầu vai trò `patient`:

| HTTP | Khi nào | Thông báo |
| :---: | --- | --- |
| 401 | Thiếu hoặc sai tài khoản demo | như `demoAuth` hiện có |
| 403 | Người gọi là nhân viên | `Không đủ quyền` |
| 500 | Lỗi ngoài dự kiến | `Lỗi máy chủ` (chi tiết chỉ ghi log) |

**Hình dạng `reservation`**:

```json
{
  "id": 12,
  "status": "RESERVED",
  "type": "in_person",
  "createdAt": "2026-12-31T03:00:00.000Z",
  "expiresAt": "2026-12-31T03:10:00.000Z",
  "confirmedAt": null,
  "cancelledAt": null,
  "expiredAt": null,
  "secondsLeft": 600,
  "appointmentId": null,
  "slotId": 3,
  "doctorName": "BS. Phạm Mạnh Hùng",
  "specialization": "Tim mạch",
  "room": "A-201",
  "date": "2027-01-01",
  "startTime": "09:00",
  "endTime": "09:30"
}
```

Mốc thời gian là ISO 8601 UTC. `secondsLeft` tính tại máy chủ, không âm, và bằng 0 khi lượt giữ không còn
`RESERVED`. `requestKey` không xuất hiện trong response.

## `POST /api/reservations`

```json
{ "slotId": 3, "requestKey": "6f1c0e6e-…", "type": "in_person" }
```

| Trường | Bắt buộc | Ràng buộc |
| --- | :---: | --- |
| `slotId` | ✓ | số nguyên |
| `requestKey` | ✓ | chuỗi 1–100 ký tự; client sinh một khóa cho mỗi lần bấm và dùng lại khi gửi lại |
| `type` | ✗ | `in_person` (mặc định) hoặc `online` |

**Thành công**: `201` khi tạo mới; `200` khi `requestKey` đã dùng cho cùng `slotId`. Trường hợp `200` trả
trạng thái **hiện tại** của lượt giữ cũ, có thể đã `EXPIRED`, `CANCELLED` hoặc `CONFIRMED`.

**Lỗi**, xét theo đúng thứ tự:

| HTTP | Khi nào | Thông báo | Quy tắc |
| :---: | --- | --- | --- |
| 400 | Thiếu trường | `Thiếu slotId` / `Thiếu requestKey` | FR-010 |
| 400 | `requestKey` không phải chuỗi hoặc quá dài | `requestKey không hợp lệ` | FR-010 |
| 400 | `type` lạ | `Hình thức khám không hợp lệ` | FR-010 |
| 404 | Không có khung giờ | `Không tìm thấy khung giờ` | FR-010 |
| 409 | `requestKey` đã dùng cho khung giờ khác | `Mã yêu cầu đã được dùng cho khung giờ khác` | `RS-BR-04` |
| 409 | Khung giờ không khả dụng | `Khung giờ không còn trống` | `RS-BR-01` |
| 409 | Bệnh nhân đang có lượt giữ khác | `Bạn đang giữ một khung giờ khác, hãy xác nhận hoặc hủy trước` | `RS-BR-02` |

## `GET /api/my-reservations`

`200`, `{ "data": [reservation, …] }`, mới nhất trước, gồm cả lượt đã kết thúc. Chỉ trả lượt giữ của người
gọi.

## `POST /api/reservations/:id/confirm`

**Thành công**: `201`, `{ "data": appointment }`, cùng hình dạng lịch hẹn của `POST /api/appointments`,
với `status: "booked"` và `type` đã chọn lúc giữ.

| HTTP | Khi nào | Thông báo | Quy tắc |
| :---: | --- | --- | --- |
| 404 | Không có lượt giữ | `Không tìm thấy lượt giữ chỗ` | |
| 403 | Lượt giữ của bệnh nhân khác | `Không đủ quyền` | `RS-BR-05` |
| 409 | Không còn `RESERVED`, hoặc đã tới `expiresAt` | `Lượt giữ chỗ không còn hiệu lực, vui lòng chọn lại khung giờ` | `RS-BR-03`, FR-004 |

Hai yêu cầu xác nhận đồng thời cho cùng một lượt: đúng một yêu cầu nhận `201`, yêu cầu còn lại nhận `409`;
chỉ có một lịch hẹn.

## `POST /api/reservations/:id/cancel`

**Thành công**: `200`, `{ "data": reservation }` với `status: "CANCELLED"`. Sau commit, hệ thống xét danh
sách chờ; lỗi ở bước này không đổi response.

**Lỗi**: giống `confirm`.

## Ảnh hưởng quan sát được tới endpoint hiện có

Hợp đồng không đổi. Khung giờ đang giữ được xem như `booked`:

| Endpoint | Khi khung giờ đang giữ |
| --- | --- |
| `POST /api/appointments` | `409 Khung giờ đã được đặt`, kể cả với chủ lượt giữ |
| `GET /api/slots/available`, `GET /api/doctors/:id/slots` | Không xuất hiện |
| `GET /api/slots` (nhân viên) | `status: "booked"` |
| `PUT /api/slots/:id` | Vẫn `200`; lượt giữ chuyển `CANCELLED` trong cùng giao dịch |
| `POST /api/offers/:id/accept` | `409 Khung giờ đã được đặt`, đề xuất thành `superseded` (hành vi 001 sẵn có) |
