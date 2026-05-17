# AI Audit Log - Tuần 01

**Thời gian:** 11/05/2026 - 17/05/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần đầu tiên tập trung vào thiết kế và hiện thực tầng backend cho phần quản lý thực đơn (Product/Menu):

- Thiết kế **Product Schema** (MongoDB Mongoose model) với các trường: tên, mô tả, giá, danh mục, hình ảnh.
- Hiện thực **Product Controller API** (`product.controller.ts`) xử lý lấy danh sách sản phẩm với phân trang và bộ lọc theo danh mục, lấy chi tiết sản phẩm theo ID.
- Định nghĩa **Product Router** (`product.route.ts`) điều hướng các HTTP request đến đúng controller function.
- Cấu hình cơ bản `express`, `mongoose`, kết nối MongoDB và thiết lập middleware `cors`, `helmet`, `morgan`.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Thiết kế Schema

**Prompt:**
> "Tôi đang xây dựng ứng dụng đặt đồ ăn tương tự Grab Food dùng Node.js + TypeScript + Express + Mongoose. Hãy thiết kế Product Schema cho menu món ăn. Cần có: tên sản phẩm, mô tả, giá, danh mục, ảnh đại diện, trạng thái còn bán hay không, và timestamps tự động."

**AI trả lời:**
AI đề xuất schema với kiểu dữ liệu rõ ràng, thêm `required` validation cho các trường bắt buộc, đặt `{ timestamps: true }` ở schema options để tự động có `createdAt` và `updatedAt`. Gợi ý thêm index cho `category` và `isAvailable` để tăng tốc query sau này.

---

**Hỏi thêm:**
> "Trường `category` nên là string enum hay ObjectId reference sang collection Category riêng?"

**AI trả lời:**
Nếu danh mục ít và ổn định (ví dụ: Món chính, Tráng miệng, Đồ uống) thì dùng string enum đơn giản hơn. Nếu admin cần quản lý danh mục động (thêm/xóa/sửa tên) thì dùng `ref: 'Category'`. Với ứng dụng đặt đồ ăn thường xuyên thay đổi thực đơn theo mùa thì nên chọn `ref` để dễ quản lý về sau.

---

### Phiên 2 — Viết Controller và Router

**Prompt:**
> "Viết `product.controller.ts` với các hàm: `getProducts` (phân trang, lọc theo category, search theo tên) và `getProductById`. Theo convention: controller chỉ xử lý HTTP request/response, logic truy vấn DB đặt trong service layer. Dùng TypeScript đầy đủ type."

**AI trả lời:**
AI viết controller có cấu trúc `try/catch`, trả về response shape thống nhất `{ success: boolean, data: any, message: string }`. Gợi ý tách riêng `product.service.ts` để controller gọi qua và không trực tiếp dùng Mongoose model trong controller.

---

**Hỏi thêm:**
> "Hàm `getProducts` cần hỗ trợ vừa lọc theo `category` vừa search theo `name` cùng lúc. Làm sao build query object linh hoạt?"

**AI trả lời:**
Dùng kỹ thuật build query object động:
```ts
const query: Record<string, any> = { isAvailable: true };
if (category) query.category = category;
if (search) query.name = { $regex: search, $options: 'i' };
const products = await Product.find(query).skip(skip).limit(limit);
```
Cách này cho phép kết hợp bất kỳ filter nào mà không cần nhiều nhánh `if/else`.

---

**Hỏi thêm:**
> "Nên trả thêm thông tin gì trong response của `getProducts` để frontend dễ làm phân trang?"

**AI trả lời:**
Nên trả về: `{ data: products, total, page, limit, totalPages }` để frontend biết tổng số item, trang hiện tại và tổng số trang mà không cần gọi thêm API đếm riêng.

---

### Phiên 3 — Debug và Fix

**Bug gặp phải:**
Khi test API `GET /api/products?page=2&limit=10`, kết quả trả về luôn là trang đầu dù truyền đúng query param. Không có thông báo lỗi, chỉ là dữ liệu không đúng.

**Hỏi AI:**
> "Tôi truyền `?page=2&limit=10` vào API nhưng kết quả luôn là trang 1. Kiểm tra log thấy `skip = NaN`. Tại sao?"

**AI giải thích và xử lý:**
Express query params mặc định là kiểu `string`, phép tính `(page - 1) * limit` với `page` là string `"2"` sẽ cho kết quả `NaN` vì JavaScript không tự ép kiểu trong phép nhân với string. Cần parse trước:
```ts
const page = parseInt(req.query.page as string, 10) || 1;
const limit = parseInt(req.query.limit as string, 10) || 10;
const skip = (page - 1) * limit;
```
Sau khi áp dụng, API phân trang hoạt động đúng.

---

**Bug thứ hai:**
Khi gọi `GET /api/products/:id` với một ID không đúng format (không phải ObjectId hợp lệ), server trả về lỗi 500 thay vì 400.

**Hỏi AI:**
> "API `getProductById` bị crash với `CastError: Cast to ObjectId failed` khi truyền ID không hợp lệ. Làm sao validate trước?"

**AI trả lời:**
Dùng Mongoose `isValidObjectId()` để kiểm tra trước khi query:
```ts
import mongoose from 'mongoose';
if (!mongoose.isValidObjectId(req.params.id)) {
  return res.status(400).json({ success: false, message: 'ID không hợp lệ' });
}
```
Áp dụng pattern này cho mọi endpoint nhận ID để tránh 500 error không cần thiết.

---

**Hỏi thêm:**
> "Có nên đặt validate ObjectId này vào middleware riêng thay vì lặp lại trong từng controller không?"

**AI trả lời:**
Nên, đây là best practice. Tạo middleware `validateObjectId`:
```ts
export const validateObjectId = (req, res, next) => {
  if (!mongoose.isValidObjectId(req.params.id)) {
    return res.status(400).json({ success: false, message: 'ID không hợp lệ' });
  }
  next();
};
```
Gắn vào router: `router.get('/:id', validateObjectId, getProductById)`. Giảm code lặp và dễ maintain.

---

## Bằng chứng (Commits)

- `b6b40b9` — feat: implement product controller API (closes #106)
- `c109c70` — feat: implement product router (closes #107)
