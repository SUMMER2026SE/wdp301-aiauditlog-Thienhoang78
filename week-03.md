# AI Audit Log - Tuần 03

**Thời gian:** 25/05/2026 - 31/05/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 3 hoàn thiện hai tầng dịch vụ nền tảng còn lại của hệ thống:

- **Notification Service** (`notification.service.ts`): gửi thông báo realtime đến user khi trạng thái order thay đổi, dùng Socket.IO theo room `user:<userId>`.
- **Membership Service** (`membership.service.ts`): tính toán hạng thành viên (Bronze / Silver / Gold / Diamond) dựa trên tổng chi tiêu tích lũy; tự động nâng hạng sau order thành công và cộng điểm thưởng tương ứng.
- Tích hợp notification vào order flow: mỗi khi order thay đổi status thì tự động push thông báo đến user liên quan.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Thiết kế Notification Service

**Prompt:**
> "Viết `notification.service.ts` dùng Socket.IO để push thông báo realtime cho user theo `userId`. Mỗi user join room riêng tên `user:<userId>` khi kết nối. Cần hàm `sendOrderStatusNotification(userId, status, orderCode)` để emit event `order_update` đến đúng room."

**AI trả lời:**
AI hướng dẫn thiết kế service nhận instance `io` của Socket.IO qua dependency injection để dễ test. Hàm `sendOrderStatusNotification` dùng `io.to('user:${userId}').emit('order_update', { status, orderCode, message, timestamp })`. Gợi ý thêm cơ chế lưu notification vào DB collection `Notification` để user xem lại khi offline.

---

**Hỏi thêm:**
> "Nếu user đang offline thì notification sẽ mất. Làm sao đảm bảo user vẫn nhận được khi quay lại app?"

**AI trả lời:**
Lưu mọi notification vào MongoDB với trường `isRead: false`. Khi user reconnect Socket.IO hoặc mở app, gọi API `GET /notifications?isRead=false` để fetch lại các thông báo chưa đọc. Hiển thị badge số lượng thông báo chưa đọc ở header. Socket.IO chỉ là "fast path", DB là "reliable path".

---

**Hỏi thêm:**
> "Làm sao biết user đang online hay offline để quyết định có cần lưu vào DB không?"

**AI trả lời:**
Không nên quyết định theo cách này vì race condition. Cách đúng: **luôn lưu vào DB trước**, sau đó emit socket. Dù user online hay offline, DB đều có notification. Socket chỉ là bonus để user nhận ngay tức thì nếu đang online. Việc kiểm tra online/offline thực ra không cần thiết với approach này.

---

### Phiên 2 — Thiết kế Membership Service

**Prompt:**
> "Viết `membership.service.ts` tự động xác định hạng thành viên (Bronze/Silver/Gold/Diamond) dựa trên `totalSpent` của user. Sau mỗi order `paid`, hàm `upgradeMembership(userId, paidAmount)` cộng điểm và kiểm tra có đủ điều kiện nâng hạng không."

**AI trả lời:**
AI thiết kế object mapping tier với ngưỡng chi tiêu:
```ts
const TIERS = [
  { name: 'Diamond', minSpent: 10_000_000, pointRate: 0.02 },
  { name: 'Gold',    minSpent:  5_000_000, pointRate: 0.015 },
  { name: 'Silver',  minSpent:  1_000_000, pointRate: 0.01 },
  { name: 'Bronze',  minSpent:          0, pointRate: 0.005 },
];
```
Hàm tìm tier: sắp xếp từ cao xuống thấp, lấy tier đầu tiên có `minSpent <= user.totalSpent`. Tính điểm: `Math.floor(paidAmount * pointRate)`.

---

**Hỏi thêm:**
> "Nếu user bị refund đơn hàng thì `totalSpent` có giảm xuống không? Có bị hạ hạng không?"

**AI trả lời:**
Phụ thuộc vào business rule. Có hai hướng: (1) **Không giảm hạng** — `totalSpent` chỉ cộng, không trừ, hạng đã đạt thì giữ nguyên. Điểm thưởng từ order bị refund thì trừ lại. (2) **Giảm hạng** — tái tính `totalSpent` sau refund, hạng cũng giảm theo. Hầu hết app chọn hướng 1 để tránh làm user thất vọng khi bị hạ hạng.

---

**Hỏi thêm:**
> "Membership tier có cần lưu lịch sử thay đổi không hay chỉ lưu trạng thái hiện tại?"

**AI trả lời:**
Nên lưu lịch sử trong collection `MembershipHistory` gồm: `userId`, `fromTier`, `toTier`, `totalSpentAtChange`, `changedAt`. Lý do: để hiển thị "Bạn đã đạt Diamond từ ngày 15/06" trong profile; để phân tích retention; để xử lý khi có tranh chấp về điểm thưởng.

---

### Phiên 3 — Debug Socket.IO

**Bug gặp phải:**
Socket.IO disconnect liên tục sau 20-30 giây kết nối ổn định, log server hiển thị `transport close` lặp đi lặp lại. User không nhận được thông báo realtime.

**Hỏi AI:**
> "Socket.IO cứ disconnect sau khoảng 20-30 giây, log báo 'transport close'. Client không báo lỗi gì. Đây là lỗi gì?"

**AI giải thích:**
Đây là lỗi timeout do thiếu heartbeat mechanism. Socket.IO dùng ping-pong để giữ kết nối sống — server gửi ping, client phải pong lại trong `pingTimeout`. Nếu proxy (Nginx, load balancer) cắt kết nối idle trước khi ping được gửi thì connection bị đóng từ bên dưới. Fix bằng cách cấu hình:
```ts
const io = new Server(server, {
  pingTimeout: 60000,
  pingInterval: 25000,
  cors: { origin: process.env.CLIENT_URL, credentials: true }
});
```
Đồng thời cấu hình Nginx thêm `proxy_read_timeout 3600s;` để proxy không tự cắt kết nối WebSocket.

---

**Bug thứ hai:**
Khi chạy nhiều instance server (scale horizontal), user A kết nối server 1 nhưng event emit từ server 2 thì user A không nhận được.

**Hỏi AI:**
> "App chạy 2 instance Node.js sau load balancer. Socket.IO emit ở instance 1 nhưng user kết nối vào instance 2 thì không nhận được event. Giải pháp?"

**AI trả lời:**
Dùng **Socket.IO Redis Adapter** để đồng bộ event giữa các instance:
```ts
import { createAdapter } from '@socket.io/redis-adapter';
import { createClient } from 'redis';
const pubClient = createClient({ url: process.env.REDIS_URL });
const subClient = pubClient.duplicate();
io.adapter(createAdapter(pubClient, subClient));
```
Khi instance 1 emit, Redis pub/sub broadcast đến instance 2, instance 2 forward đến client đang kết nối. Đây là cách chuẩn để scale Socket.IO.

---

## Bằng chứng (Commits)

- `ae16a62` — feat: implement notification service (closes #111)
- `41fe2d0` — feat: implement membership service (closes #112)
