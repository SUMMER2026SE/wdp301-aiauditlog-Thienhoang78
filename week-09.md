# AI Audit Log - Tuần 09

**Thời gian:** 29/06/2026 - 12/07/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)  
**Ngày lập:** 10/07/2026

---

## Chức năng đã làm

Tuần 9 tập trung vào kiểm duyệt ảnh trong review và đồng bộ hóa Flutter mobile app với backend:

- **Review Image Moderation**: Mở rộng hệ thống review để hỗ trợ đính kèm ảnh, ảnh đưa qua AI Vision API kiểm duyệt nội dung trước khi public.
- **AI Service Declaration Fix**: Sửa lỗi khai báo trùng trong AI recommendation service sau khi thêm image moderation module.
- **Flutter Mobile App - Backend Alignment**: Đồng bộ toàn bộ Flutter app với REST API: auth (JWT), product, cart, checkout, order tracking, review, voucher, staff interfaces.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Review Image Moderation

**Prompt:**
> "Mở rộng review system để user có thể upload ảnh kèm đánh giá. Cần: validate file type (jpg/png/webp) và size (max 5MB), lưu ảnh lên storage, gọi AI Vision API kiểm duyệt nội dung ảnh song song với text moderation. Nếu ảnh bị từ chối thì chỉ giữ text review, không public ảnh. Viết backend service."

**AI trả lời:**
`ReviewImageModerationService` với flow: upload → validate MIME type & size → lưu vào storage → gọi AI Vision API với image URL → nhận kết quả `safe/unsafe` → cập nhật `imageStatus: 'approved' | 'rejected'` độc lập với `textStatus`. Khi query review để hiển thị, chỉ include ảnh khi `imageStatus === 'approved'`. Text review có thể public ngay cả khi ảnh bị reject.

---

**Hỏi thêm:**
> "Upload ảnh review nên dùng multipart form hay base64 trong JSON body?"

**AI trả lời:**
Dùng **multipart/form-data** (Multer ở NestJS/Express) — hiệu quả hơn vì: (1) Binary data không bị inflate 33% như base64. (2) Server có thể stream file thẳng lên S3 mà không load hết vào memory. (3) Dễ validate file type và size ở middleware layer trước khi đến controller. Base64 chỉ phù hợp khi ảnh rất nhỏ (thumbnail, avatar nhỏ).

---

**Hỏi thêm:**
> "Nếu user upload ảnh 4.9MB (gần limit) thì validate ở frontend hay backend hay cả hai?"

**AI trả lời:**
**Cả hai**. Frontend: kiểm tra `file.size > 5 * 1024 * 1024` trước khi upload, hiển thị lỗi ngay lập tức, không gửi request thừa. Backend: Multer middleware `limits: { fileSize: 5 * 1024 * 1024 }` là lớp bảo vệ thứ hai — không tin tưởng validation phía client vì có thể bị bypass. Khi backend từ chối, trả về lỗi 413 (Payload Too Large) với message rõ ràng.

---

**Hỏi thêm:**
> "Storage cho ảnh review: dùng local filesystem hay cloud storage? Có ảnh hưởng gì khi deploy nhiều instance?"

**AI trả lời:**
Không bao giờ dùng local filesystem cho production multi-instance. Lý do: nếu upload lên instance 1, instance 2 không có file đó, request tiếp theo load ảnh có thể vào instance 2 và báo 404. Dùng **cloud storage (S3, Cloudinary, GCS)**: file lưu tập trung, tất cả instance cùng trỏ vào một URL. Với môi trường dev/test thì local ổn.

---

### Phiên 2 — AI Service Bug Fix

**Bug gặp phải:**
Sau khi thêm image moderation module vào AI recommendation service, Python FastAPI báo lỗi `ImportError: cannot import name 'ImageModerator' from 'services.moderation'` — module mới bị conflict với module cũ cùng tên.

**Hỏi AI:**
> "FastAPI báo ImportError khi import class mới. Tôi đặt class `ImageModerator` trong file `moderation.py` nhưng đã có class `TextModerator` cùng tên file. Python báo import conflict dù tên class khác nhau."

**AI giải thích:**
Python không conflict về tên class trong cùng module, nhưng có thể xung đột nếu: (1) Có circular import — `moderation.py` import từ file khác mà file đó cũng import từ `moderation.py`. (2) File `__init__.py` của package `services` đang re-export tên trùng. Kiểm tra `services/__init__.py`: nếu có `from .moderation import *` thì cả `TextModerator` và `ImageModerator` đều được export — không conflict. Chạy `python -c "from services.moderation import ImageModerator"` để test isolated.

---

**Bug thứ hai:**
TypeScript báo `Cannot redeclare block-scoped variable 'moderationService'` trong AI service TypeScript wrapper khi thêm image moderation.

**Hỏi AI:**
> "Thêm `imageModeration.service.ts` vào thư mục AI service nhưng TypeScript báo redeclare variable ở file `index.ts` export. File `index.ts` có `export * from './moderation.service'` và `export * from './imageModeration.service'` — hai file export cùng tên biến `moderationService`."

**AI trả lời:**
Hai service export cùng tên gây conflict khi `export *`. Giải pháp: đổi tên export trong một trong hai file, hoặc dùng named export rõ ràng thay vì `export *`:
```ts
// index.ts
export { ModerationService } from './moderation.service';
export { ImageModerationService } from './imageModeration.service';
```
Đừng dùng `export *` khi có nhiều file trong cùng package để tránh collision tên.

---

### Phiên 3 — Flutter Mobile App Alignment

**Prompt:**
> "Flutter app của tôi dùng Dart model cũ, không khớp với API backend TypeScript hiện tại. Ví dụ: backend trả `voucherCode` nhưng Dart model expect `code`; `orderStatus` backend là enum string nhưng Dart parse thành int. Làm sao rà soát nhanh toàn bộ contract?"

**AI trả lời:**
Quy trình rà soát: (1) Export Postman collection hoặc Swagger JSON từ backend; (2) Với mỗi endpoint, lấy response mẫu (JSON); (3) So sánh với Dart `fromJson` factory tương ứng; (4) Ghi checklist: field nào thiếu, sai tên, sai kiểu; (5) Fix từng model, chạy `flutter analyze` sau mỗi nhóm fix. Với enum: dùng Dart enum với extension `fromString`:
```dart
enum OrderStatus {
  pending, confirmed, preparing, delivering, delivered, cancelled;
  
  static OrderStatus fromString(String value) =>
    OrderStatus.values.firstWhere((e) => e.name == value,
      orElse: () => OrderStatus.pending);
}
```

---

**Hỏi thêm:**
> "Dart `fromJson` hay bị lỗi khi backend thêm field mới mà Dart chưa có. Làm sao viết `fromJson` linh hoạt hơn?"

**AI trả lời:**
Dùng `json['fieldName'] as Type?` với null coalescing thay vì `json['fieldName'] as Type` (sẽ crash nếu null):
```dart
factory Product.fromJson(Map<String, dynamic> json) => Product(
  id: json['_id'] as String,
  name: json['name'] as String,
  healthRisk: json['healthRisk'] != null
    ? HealthRisk.fromJson(json['healthRisk'] as Map<String, dynamic>)
    : null,                          // optional field
  tags: (json['tags'] as List<dynamic>?)?.cast<String>() ?? [],
);
```
Rule of thumb: bất kỳ field nào backend có thể trả về null hoặc thiếu thì phải handle ở `fromJson`.

---

**Bug gặp phải:**
Flutter app crash ngay khi mở màn hình Voucher với lỗi `Null check operator used on a null value` trong hàm `Voucher.fromJson`.

**Hỏi AI:**
> "Flutter crash ở `Voucher.fromJson` vì `minOrderAmount` và `maxDiscountAmount` là null trong JSON response — backend trả về `null` khi voucher không có điều kiện tối thiểu. `fromJson` dùng `as double` sẽ crash. Sửa như thế nào?"

**AI trả lời:**
```dart
class Voucher {
  final double? minOrderAmount;
  final double? maxDiscountAmount;
  
  factory Voucher.fromJson(Map<String, dynamic> json) => Voucher(
    minOrderAmount: (json['minOrderAmount'] as num?)?.toDouble(),
    maxDiscountAmount: (json['maxDiscountAmount'] as num?)?.toDouble(),
    // Dùng (num?) thay vì double? vì JSON number có thể là int
  );
}
```
Sau khi fix toàn bộ nullable fields trong các model (Voucher, Product, Order, User), app không còn crash.

---

**Bug thứ hai:**
Trang order tracking trong Flutter không cập nhật status realtime — phải pull-to-refresh mới thấy trạng thái mới.

**Hỏi AI:**
> "Màn hình order tracking dùng polling (gọi API mỗi 30 giây) nhưng user phàn nàn cập nhật quá chậm. Backend đã có Socket.IO. Làm sao kết nối Socket.IO trong Flutter?"

**AI trả lời:**
Dùng package `socket_io_client` cho Flutter:
```dart
import 'package:socket_io_client/socket_io_client.dart' as IO;

final socket = IO.io(
  'https://api.yourapp.com',
  IO.OptionBuilder().setTransports(['websocket']).setAuth({'token': jwtToken}).build()
);
socket.on('order_update', (data) {
  if (data['orderId'] == currentOrderId) {
    setState(() => orderStatus = data['status']);
  }
});
```
Join room `user:<userId>` sau khi connect. Đừng quên `socket.disconnect()` trong `dispose()` để tránh memory leak.

---

## Quy trình ghi log từ tuần 9 trở đi

Sau mỗi phiên làm việc có dùng AI, ghi lại ngay:
1. **Mục tiêu / Prompt gốc** đã hỏi AI.
2. **Câu hỏi làm rõ** và quyết định kỹ thuật đưa ra sau đó.
3. **Bug / vấn đề** phát sinh và cách AI hỗ trợ giải quyết.
4. **Commit/PR liên quan** làm bằng chứng kiểm chứng.

Không ghi token, thông tin bí mật hoặc dữ liệu người dùng thật vào log.

---

## Bằng chứng (Commits)

- `6169b75` — feat: add review image moderation
- `d0a7bad` — fix: resolve ai service declarations
- `51284be` — fix: align mobile app with backend
