# Feature Specification: Booking Reservation and Expiration

**Feature Branch**: `002-reservation-expiration`

**Created**: 2026-12-29

**Status**: Draft

**Input**: User description: "Cho phép người dùng giữ chỗ tạm thời một khung giờ/tài nguyên trong một khoảng thời gian giới hạn để hoàn tất bước tiếp theo; khi quá hạn hệ thống tự động hủy giữ chỗ và trả khung giờ về khả dụng, đồng thời xử lý an toàn khi nhiều người cùng đặt một khung giờ."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Giữ chỗ tạm thời (Priority: P1)

Người dùng đang chọn một khung giờ trống muốn tạo một lượt giữ chỗ tạm thời trong một khoảng thời gian quy định để khung giờ được tạm giữ cho họ trong lúc hoàn tất đặt lịch, không bị người khác chiếm mất ngay.

**Why this priority**: Đây là năng lực cốt lõi của tính năng — không có nó thì các luồng hết hạn và đồng thời không có gì để vận hành. Đây cũng là thao tác người dùng nhìn thấy trực tiếp nhất.

**Independent Test**: Có thể kiểm thử độc lập bằng cách một người dùng chọn khung giờ trống và tạo lượt giữ chỗ; xác nhận khung giờ được đánh dấu "đang giữ" và một yêu cầu giữ chỗ mới cho cùng khung giờ bị từ chối.

**Acceptance Scenarios**:

1. **Given** một khung giờ đang trống, **When** người dùng yêu cầu giữ chỗ, **Then** hệ thống tạo bản ghi giữ chỗ ở trạng thái `RESERVED` kèm thời điểm hết hạn và tạm khóa khung giờ đối với các yêu cầu giữ chỗ mới.
2. **Given** khung giờ đã bị giữ chỗ hợp lệ (`RESERVED`) hoặc đã được xác nhận (`CONFIRMED`), **When** người dùng yêu cầu giữ chỗ mới, **Then** hệ thống từ chối và trả về thông báo rõ ràng rằng khung giờ không còn trống.

---

### User Story 2 - Tự động hủy và giải phóng khi hết hạn (Priority: P2)

Hệ thống quản lý đặt lịch muốn tự động hủy các lượt giữ chỗ đã quá hạn chưa được xác nhận và giải phóng khung giờ tương ứng, để khung giờ không bị kẹt vĩnh viễn khi người dùng bỏ dở thao tác.

**Why this priority**: Ngăn khung giờ bị kẹt vĩnh viễn do người dùng bỏ dở; đây là phần bổ sung bắt buộc để lượt giữ chỗ tạm thời không biến thành khóa vĩnh viễn.

**Independent Test**: Có thể kiểm thử độc lập bằng cách tạo một lượt giữ chỗ, để thời gian trôi qua `expires_at` (hoặc mô phỏng quá hạn), rồi xác nhận lượt giữ chỗ chuyển sang `EXPIRED` và khung giờ trở lại khả dụng mà không cần người dùng thao tác gì.

**Acceptance Scenarios**:

1. **Given** một lượt giữ chỗ vẫn ở trạng thái `RESERVED` và thời điểm hiện tại đã vượt qua `expires_at`, **When** hệ thống xử lý hết hạn, **Then** lượt giữ chỗ chuyển sang `EXPIRED` và khung giờ trở lại khả dụng cho người dùng khác.
2. **Given** một lượt giữ chỗ đã `EXPIRED`, **When** người dùng cố xác nhận hoặc tiếp tục, **Then** hệ thống từ chối và hướng dẫn người dùng chọn lại khung giờ.
3. **Given** một lượt giữ chỗ đang `RESERVED`, **When** người dùng không mở lại màn hình, **Then** việc hết hạn và giải phóng khung giờ vẫn diễn ra tự động.

---

### User Story 3 - Xử lý đặt lịch đồng thời (Priority: P3)

Nhiều người dùng có thể gửi yêu cầu đặt/giữ chỗ cùng thời điểm cho cùng một khung giờ; hệ thống phải chỉ cho phép một yêu cầu hợp lệ thành công và xử lý các yêu cầu còn lại một cách nhất quán, để không xảy ra tình trạng hai người cùng giữ chung một khung giờ.

**Why this priority**: Đảm bảo toàn vẹn dữ liệu và sự công bằng — trọng tâm là không để hai người cùng giữ một khung giờ. Xếp sau vì nó bảo vệ các luồng đã có ở Story 1 và Story 2.

**Independent Test**: Có thể kiểm thử độc lập bằng cách gửi hai yêu cầu giữ chỗ gần như đồng thời cho cùng một khung giờ và xác nhận chỉ một yêu cầu thành công.

**Acceptance Scenarios**:

1. **Given** hai hoặc nhiều yêu cầu giữ chỗ cùng khung giờ đến gần như đồng thời, **When** hệ thống xử lý các yêu cầu, **Then** chỉ một yêu cầu thành công; các yêu cầu còn lại nhận phản hồi khung giờ đã được giữ/không khả dụng.
2. **Given** cùng một người dùng gửi lặp lại cùng một yêu cầu giữ chỗ do mạng chập chờn (kèm khóa định danh yêu cầu), **When** hệ thống xử lý yêu cầu lặp, **Then** hệ thống trả về kết quả nhất quán thay vì tạo trùng hoặc báo lỗi sai.

---

### Edge Cases

- **Xác nhận sát/đúng `expires_at`**: Nếu yêu cầu xác nhận đến đúng hoặc ngay sát `expires_at` (chênh vài mili-giây), lượt giữ chỗ chỉ được coi là hợp lệ khi thời điểm hiện tại nhỏ hơn `expires_at`; đến hoặc quá `expires_at` thì bị xử lý như đã hết hạn.
- **Khung giờ bị vô hiệu hóa/thay đổi khi đang `RESERVED`**: Nếu quản trị viên/nhà cung cấp vô hiệu hóa hoặc thay đổi khung giờ khi đang có lượt `RESERVED`, lượt giữ chỗ hiện hành được tự động giải phóng (hủy) và khung giờ không còn nhận giữ chỗ mới.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Hệ thống PHẢI cho phép người dùng đã xác thực tạo một lượt giữ chỗ tạm thời cho một khung giờ khả dụng, ghi nhận trạng thái `RESERVED` kèm thời điểm hết hạn.
- **FR-002**: Hệ thống PHẢI từ chối giữ chỗ mới khi khung giờ đã ở trạng thái `RESERVED` hoặc `CONFIRMED`, trả về thông báo rõ ràng rằng khung giờ không còn trống.
- **FR-003**: Hệ thống PHẢI tự động chuyển lượt giữ chỗ `RESERVED` sang `EXPIRED` và trả khung giờ về khả dụng khi thời điểm hiện tại vượt qua thời điểm hết hạn, không phụ thuộc vào việc người dùng có mở lại màn hình hay không.
- **FR-004**: Hệ thống PHẢI từ chối mọi nỗ lực xác nhận hoặc tiếp tục một lượt giữ chỗ đã `EXPIRED` hoặc `CANCELLED`, và hướng dẫn người dùng chọn lại khung giờ.
- **FR-005**: Khi hai hoặc nhiều yêu cầu giữ chỗ cùng khung giờ đến gần như đồng thời, hệ thống PHẢI cho phép đúng một yêu cầu thành công và trả kết quả "khung giờ không khả dụng" nhất quán cho các yêu cầu còn lại.
- **FR-006**: Khi cùng một người dùng gửi lại cùng một yêu cầu giữ chỗ (kèm khóa định danh yêu cầu) do sự cố mạng, hệ thống PHẢI trả về kết quả nhất quán và KHÔNG được tạo lượt giữ chỗ trùng hoặc trả lỗi sai.
- **FR-007**: Hệ thống PHẢI ghi nhận mọi mốc thời gian vòng đời (tạo, hết hạn, hủy, xác nhận) theo một múi giờ chuẩn thống nhất (UTC) và chỉ quy đổi múi giờ khi hiển thị.
- **FR-008**: Quá trình hết hạn và giải phóng khung giờ PHẢI an toàn khi chạy lặp lại hoặc chạy trễ, không gây lỗi dữ liệu và không giải phóng nhầm khung giờ của lượt giữ chỗ mới hơn.
- **FR-009**: Hệ thống PHẢI tuân theo một vòng đời trạng thái rõ ràng (`RESERVED` → `CONFIRMED` / `EXPIRED` / `CANCELLED`) và PHẢI từ chối mọi phép chuyển ngoài vòng đời đó.
- **FR-010**: Hệ thống PHẢI kiểm tra danh tính người dùng, quyền thao tác trên khung giờ và tính hợp lệ của dữ liệu đầu vào trước khi ghi nhận bất kỳ thay đổi trạng thái nào.
- **FR-011**: Hệ thống PHẢI áp dụng thời gian giữ chỗ mặc định là 10 phút, áp dụng đồng nhất cho mọi dịch vụ/khung giờ.
- **FR-012**: Hệ thống PHẢI chuyển lượt giữ chỗ quá hạn sang `EXPIRED` và mở lại khung giờ trong khoảng trễ tối đa vài giây (gần như ngay khi hết hạn).
- **FR-013**: Khi lượt giữ chỗ bị hủy (`CANCELLED`) hoặc hết hạn (`EXPIRED`), hệ thống PHẢI chỉ cập nhật trạng thái trên hệ thống (không gửi thông báo).

### Key Entities *(include if feature involves data)*

- **Lượt giữ chỗ (Reservation)**: khóa định danh yêu cầu (để xử lý lặp), người dùng, khung giờ được giữ, trạng thái (`RESERVED`/`CONFIRMED`/`EXPIRED`/`CANCELLED`), và các mốc thời gian tạo/hết hạn/xác nhận/hủy.
- **Khung giờ / Tài nguyên (Slot)**: trạng thái khả dụng (trống / đang giữ / đã xác nhận), và tham chiếu tới nhà cung cấp hoặc dịch vụ tương ứng.
- **Người dùng (User)**: người tạo lượt giữ chỗ và thực hiện xác nhận/hủy.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Người dùng có thể giữ một khung giờ khả dụng và nhận rõ thời điểm hết hạn trong một lượt thao tác hoàn chỉnh, không cần thử lại trong trường hợp bình thường.
- **SC-002**: Không xảy ra trường hợp hai người dùng cùng giữ một khung giờ tại cùng một thời điểm, kể cả khi các yêu cầu đến gần như đồng thời (0 lượt giữ chỗ trùng).
- **SC-003**: Khung giờ bị bỏ dở quá thời gian giữ chỗ được tự động giải phóng và có thể được người dùng khác giữ lại mà không cần người dùng ban đầu thao tác gì.
- **SC-004**: Yêu cầu giữ chỗ gửi lặp do sự cố mạng không bao giờ tạo ra lượt giữ chỗ trùng hoặc lỗi sai, và luôn trả về kết quả nhất quán.

## Assumptions

- Thời gian giữ chỗ mặc định là **10 phút** và áp dụng đồng nhất cho mọi dịch vụ/khung giờ.
- Mọi mốc thời gian được lưu và so sánh theo **UTC**, chỉ quy đổi múi giờ khi hiển thị (theo hiến pháp dự án).
- Tái sử dụng cơ chế xác thực demo hiện có (có chủ ý yếu) và kiểm tra quyền sở hữu ở tầng nghiệp vụ; tính năng này không bổ sung cơ chế xác thực mới (theo hiến pháp dự án).
- Yêu cầu xác nhận chỉ hợp lệ khi lượt giữ chỗ đang `RESERVED` và thời điểm hiện tại nhỏ hơn `expires_at`; đến hoặc quá `expires_at` được xử lý như đã hết hạn (giá trị tạm cho trường hợp biên).
- Nếu quản trị viên/nhà cung cấp vô hiệu hóa hoặc thay đổi khung giờ khi đang `RESERVED`, lượt giữ chỗ hiện hành được tự động giải phóng và khung giờ không còn nhận giữ chỗ mới (giá trị tạm).
- Khi hủy hoặc hết hạn, hệ thống chỉ cập nhật trạng thái và không gửi thông báo cho người dùng.
