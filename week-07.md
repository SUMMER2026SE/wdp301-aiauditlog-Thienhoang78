# AI Audit Log - Tuần 07

**Thời gian:** 15/06/2026 - 21/06/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 7 xây dựng hệ thống đánh giá và kiểm duyệt nội dung người dùng:

- **Customer Review & Rating Flow**: Sau khi order hoàn thành, user đánh giá bằng sao (1-5) + text + reaction. Backend lưu review với trạng thái `pending_moderation`.
- **AI Review Moderation**: Review mới tự động được gửi đến AI kiểm duyệt, chỉ publish sau khi AI duyệt.
- **Allergy Cart UX Improvements**: Cải thiện cảnh báo dị ứng ở cart và checkout — badge cảnh báo trực tiếp trên item.
- **Product Search Improvements**: Sửa lỗi tìm kiếm không trả kết quả đúng với từ khóa có dấu tiếng Việt hoặc khoảng trắng thừa.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Thiết kế Review Flow

**Prompt:**
> "Thiết kế flow đánh giá sản phẩm sau khi đặt hàng: chỉ cho phép user đánh giá đơn hàng đã giao thành công và chưa có review. Backend ngăn review trùng lặp. Review được AI kiểm duyệt trước khi hiển thị. Viết model, service và controller."

**AI trả lời:**
`Review` model với: `orderId`, `userId`, `productId`, `rating (1-5)`, `content`, `reaction: 'love'|'like'|'neutral'|'dislike'`, `status: 'pending'|'approved'|'rejected'`. Service kiểm tra: `order.status === 'delivered'` và `Review.findOne({ orderId, userId })` không tồn tại. Sau khi tạo review, gọi AI moderation async. Compound unique index `{ orderId, userId }` chặn tạo trùng.

---

**Hỏi thêm:**
> "Khi AI moderation service bị lỗi hoặc timeout, review có bị stuck ở `pending` mãi không?"

**AI trả lời:**
Cần có retry mechanism và fallback: (1) Dùng Bull queue để queue moderation job, tự retry 3 lần khi fail. (2) Nếu sau 3 lần vẫn fail, chuyển `status → 'pending_manual'` để admin review thủ công. (3) Admin có dashboard xem các review chờ xử lý thủ công. Tránh review bị stuck mà không có ai biết.

---

**Hỏi thêm:**
> "Review có reaction (like/dislike) như Facebook. Làm sao lưu reaction mà tránh user react nhiều lần?"

**AI trả lời:**
Tạo collection `ReviewReaction` riêng: `{ reviewId, userId, type: 'like'|'dislike' }` với unique index `{ reviewId, userId }`. Khi user react: dùng `upsert` — nếu đã có thì update type, nếu chưa thì insert. Khi query review, aggregate count reactions theo type. Approach này cũng cho phép user đổi reaction dễ dàng.

---

### Phiên 2 — Double Submission Bug

**Bug gặp phải:**
Nút submit review bị click đúp (trước khi API response về) tạo ra 2 review trùng lặp trong DB cho cùng một đơn hàng, dù đã có unique index.

**Hỏi AI:**
> "Unique index `{ orderId, userId }` vẫn bị lách khi 2 request cùng vào đúng lúc race condition. Cả hai request đều check 'chưa có review' và cùng insert. Index chặn được cái thứ 2 nhưng error response khó handle ở frontend. Làm sao?"

**AI trả lời:**
Hai lớp bảo vệ:
1. **Frontend**: Set `isSubmitting = true` ngay khi click, disable nút cho đến khi có response. Reset về `false` dù thành công hay thất bại.
2. **Backend**: Catch MongoDB `E11000 duplicate key error` riêng và trả về response thân thiện:
```ts
if (error.code === 11000) {
  return res.status(409).json({ message: 'Bạn đã đánh giá đơn hàng này rồi' });
}
```
Frontend nhận 409 thì hiển thị thông báo phù hợp thay vì lỗi generic.

---

### Phiên 3 — UX Cảnh báo Dị ứng trong Cart

**Prompt:**
> "Cart có nhiều item, một số chứa allergen của user. Hiện tại không có cảnh báo nào ở cart. Thiết kế UX cảnh báo dị ứng trong cart mà không làm phức tạp thêm flow thanh toán."

**AI trả lời:**
Thiết kế layered warning: (1) **Item level**: badge màu vàng ⚠️ ngay trên item thumbnail. Hover vào badge thấy tooltip "Chứa: gluten, dairy". (2) **Cart summary**: banner tổng ở cuối danh sách item "2 món trong giỏ chứa nguyên liệu bạn dị ứng". (3) **Checkout step**: cảnh báo một lần nữa ở bước xác nhận order với checkbox "Tôi đã biết và vẫn muốn tiếp tục". Không blocking, chỉ inform.

---

**Hỏi thêm:**
> "Làm sao biết item trong cart có chứa allergen của user không? Data flow từ đâu?"

**AI trả lời:**
Data flow: (1) Fetch `user.allergyProfile` (danh sách allergen user khai báo) khi login, lưu vào global store. (2) Khi cart item render, check `item.product.ingredients` — nếu bất kỳ ingredient nào có `allergenTags` overlap với `user.allergyProfile` thì flag item này. (3) Tính toán này làm ở frontend (không cần API call thêm) vì đã có đủ data. Dùng `useMemo` để cache kết quả, chỉ tính lại khi cart hoặc allergyProfile thay đổi.

---

### Phiên 4 — Search Bug với Tiếng Việt

**Bug gặp phải:**
Tìm kiếm "Bún Bò" (chữ B hoa, có dấu) không trả về kết quả, nhưng tìm "bún bò" (chữ thường) thì có. Cũng bị lỗi khi search có khoảng trắng thừa ở đầu/cuối.

**Hỏi AI:**
> "Search dùng MongoDB `$regex` với `$options: 'i'` nhưng vẫn case-sensitive với tiếng Việt. 'Bún Bò' và 'bún bò' cho kết quả khác nhau. Làm sao?"

**AI giải thích:**
MongoDB `$options: 'i'` chỉ case-insensitive với ASCII, không xử lý được Unicode normalization của tiếng Việt (chữ "B" hoa trong "Bún" khác về Unicode codepoint với "b" thường trong "bún" khi có dấu). Giải pháp: normalize cả query string và tên sản phẩm về dạng NFD (normalize) và lowercase trước khi so sánh. Hoặc dùng MongoDB Atlas Search với Vietnamese analyzer. Giải pháp đơn giản nhất: `search.trim().toLowerCase()` ở backend và đảm bảo dữ liệu trong DB đã normalize.

---

**Hỏi thêm:**
> "Ngoài trim và lowercase, còn cần xử lý gì nữa để search tiếng Việt cho tốt?"

**AI trả lời:**
Thêm bước **loại bỏ dấu** (accent stripping) để search không dấu cũng ra kết quả có dấu. Ví dụ "bun bo" cũng tìm được "Bún Bò". Dùng thư viện `vietnameseutils` hoặc tự viết hàm normalize:
```ts
const removeAccents = (str: string) =>
  str.normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/đ/g, 'd').replace(/Đ/g, 'D');
```
Search bằng cả tên gốc lẫn tên đã bỏ dấu để cover cả hai case.

---

## Bằng chứng (Commits)

- `c8aca24` — feat(review): add moderation and customer rating flow (closes #174)
- `2606c72` — Improve allergy cart UX and review moderation delay
- `4d0d8af` — fix: improve product search and allergy warnings
