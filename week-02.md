# AI Audit Log - Tuần 02

**Thời gian:** 18/05/2026 - 24/05/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 2 mở rộng backend với các tầng dịch vụ quan trọng của hệ thống đặt đồ ăn:

- **Order Controller API** (`order.controller.ts`): tạo order mới, lấy danh sách order của user, xem chi tiết order theo ID, cập nhật trạng thái order.
- **Order Router** (`order.route.ts`): khai báo các route `/orders`, `/orders/:id` và gán middleware xác thực.
- **Order Service** (`order.service.ts`): xử lý business logic tạo đơn hàng, tính tổng tiền, cập nhật trạng thái.
- **Payment Controller API** (`payment.controller.ts`): khởi tạo phiên thanh toán, xử lý callback kết quả từ payment gateway.
- **Payment Router** (`payment.route.ts`): route `/payments/create`, `/payments/callback`.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Thiết kế Order Service

**Prompt:**
> "Viết `order.service.ts` cho hệ thống đặt đồ ăn. Hàm `createOrder` nhận danh sách items từ giỏ hàng, tính tổng tiền, lưu vào MongoDB với trạng thái ban đầu `pending`. Dùng Mongoose TypeScript."

**AI trả lời:**
AI thiết kế hàm `createOrder` nhận `{ userId, items: [{ productId, quantity, price }] }`, tính `totalAmount` bằng cách reduce qua items, tạo `Order` document với `status: 'pending'`, `paymentStatus: 'unpaid'`. Trả về order vừa tạo kèm populated product info.

---

**Hỏi thêm:**
> "Nên lưu `price` của từng item vào order không, hay chỉ lưu `productId` rồi tính lại sau?"

**AI trả lời:**
Bắt buộc phải lưu `price` tại thời điểm đặt hàng vào order document. Lý do: giá sản phẩm có thể thay đổi sau này, nếu chỉ lưu `productId` và tính lại sau thì lịch sử đơn hàng sẽ sai. Đây là pattern snapshot — chụp lại trạng thái tại thời điểm giao dịch.

---

**Hỏi thêm:**
> "Order có nhiều trạng thái: pending, confirmed, preparing, delivering, delivered, cancelled. Nên validate transition giữa các status không?"

**AI trả lời:**
Nên validate transition để tránh logic sai, ví dụ không cho phép nhảy từ `cancelled` → `delivered`. Thiết kế map cho phép transition:
```ts
const VALID_TRANSITIONS: Record<string, string[]> = {
  pending: ['confirmed', 'cancelled'],
  confirmed: ['preparing', 'cancelled'],
  preparing: ['delivering'],
  delivering: ['delivered'],
  delivered: [],
  cancelled: [],
};
```
Khi `updateStatus`, kiểm tra `VALID_TRANSITIONS[currentStatus].includes(newStatus)`.

---

### Phiên 2 — Tích hợp Payment

**Prompt:**
> "Viết `payment.controller.ts` tích hợp với Payment Gateway (mock hoặc VNPay). Cần hàm `createPayment` trả về URL thanh toán và hàm `paymentCallback` xử lý kết quả trả về từ gateway rồi cập nhật order."

**AI trả lời:**
AI hướng dẫn: `createPayment` tạo bản ghi payment với `status: 'pending'`, sinh URL redirect đến gateway kèm `orderId` trong params. `paymentCallback` nhận query params từ gateway, xác thực chữ ký HMAC-SHA256, nếu hợp lệ và `responseCode === '00'` thì cập nhật order `paymentStatus → 'paid'`, `status → 'confirmed'`.

---

**Hỏi thêm:**
> "Làm sao xác thực chữ ký HMAC trong callback để đảm bảo request đến từ gateway thật, không phải giả mạo?"

**AI trả lời:**
Gateway gửi tất cả params + chữ ký `vnp_SecureHash`. Phía server reconstruct lại chuỗi ký từ tất cả params (sắp xếp theo alphabet, loại bỏ `vnp_SecureHash`), ký bằng cùng secret key với HMAC-SHA512, so sánh với `vnp_SecureHash` nhận được. Nếu khớp thì request hợp lệ:
```ts
import crypto from 'crypto';
const signData = sortedParams.toString();
const hmac = crypto.createHmac('sha512', secretKey);
const signed = hmac.update(signData).digest('hex');
if (signed !== vnp_SecureHash) throw new Error('Chữ ký không hợp lệ');
```

---

**Hỏi thêm:**
> "Callback có thể gửi đến nhiều lần không? Làm sao tránh cập nhật order trùng?"

**AI trả lời:**
Có thể xảy ra khi mạng không ổn định. Cách xử lý: trước khi cập nhật, kiểm tra `order.paymentStatus !== 'paid'`. Nếu đã paid rồi thì return 200 ngay (idempotent) mà không làm gì thêm. Thêm index unique trên `{ orderId, transactionId }` ở collection Payment để chặn insert trùng ở tầng DB.

---

### Phiên 3 — Debug

**Bug gặp phải:**
Khi thanh toán thất bại ở payment gateway, order vẫn được tạo ra với trạng thái `pending` và không bao giờ tự chuyển sang `failed`, làm cho DB tích tụ nhiều order rác.

**Hỏi AI:**
> "Order được tạo trước khi redirect sang gateway thanh toán. Nếu user đóng tab hoặc thanh toán thất bại thì order cứ nằm `pending` mãi. Xử lý thế nào?"

**AI giải thích:**
Đây là vấn đề phổ biến. Giải pháp: đặt `expiresAt = now + 15 phút` khi tạo order. Chạy cron job (hoặc TTL index MongoDB) tự động chuyển các order `pending` đã quá `expiresAt` sang `expired`. User có thể tạo order mới thay vì bị khóa.

---

**Bug thứ hai:**
Route `/payments/callback` không nhận được request từ gateway khi deploy lên server — gateway báo "timeout connecting to callback URL".

**Hỏi AI:**
> "Callback URL hoạt động tốt ở localhost nhưng khi deploy lên server thì gateway không kết nối được. Server đang chạy sau Nginx reverse proxy."

**AI trả lời:**
Kiểm tra: (1) Nginx có forward đúng port và path đến Node.js không? (2) Firewall server có mở port 80/443 không? (3) Callback URL truyền cho gateway có phải domain thật (không phải localhost) không? Thường lỗi là quên đổi callback URL trong config từ `http://localhost:3000` sang domain production.

---

**Hỏi thêm:**
> "Nên log những gì ở payment callback để debug sau này khi có tranh chấp với khách hàng?"

**AI trả lời:**
Log đầy đủ: timestamp, toàn bộ raw params từ gateway, orderId, transactionId, amount, responseCode, chữ ký đã verify hay chưa, action đã thực hiện (cập nhật hay skip). Lưu vào collection `PaymentLog` riêng, không xóa, retention tối thiểu 1 năm để giải quyết tranh chấp.

---

## Bằng chứng (Commits)

- `edf98ab` — feat: implement payment controller (refs #75)
- `0621c48` — feat: add payment router (refs #75)
- `00b0b10` — feat: implement order controller API (closes #108)
- `04ce639` — feat: implement order router (closes #109)
- `e01f0bc` — feat: implement order service (closes #110)
