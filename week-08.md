# AI Audit Log - Tuần 08

**Thời gian:** 22/06/2026 - 28/06/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 8 hoàn thiện hệ thống giới thiệu người dùng và cải thiện giao diện quản trị:

- **Referral Rewards System (End-to-End)**: Mỗi user có mã giới thiệu riêng; khi bạn bè đăng ký bằng mã này, cả hai nhận voucher thưởng tự động.
- **Store Form Simplification**: Đơn giản hóa form cài đặt cửa hàng, xóa các trường không cần thiết, nhóm logic hợp lý hơn.
- **Admin Ingredients Management UI Refresh**: Làm mới giao diện trang quản lý nguyên liệu — layout bảng rõ ràng, filter allergen, inline edit.
- **Menu Search & Allergy UX Refinement**: Tìm kiếm literal theo tên sản phẩm, cảnh báo dị ứng nhất quán tại Product Detail.
- **Order Confirmation Conflict Resolution**: Giải quyết merge conflict ở flow xác nhận đơn hàng khi nhiều nhánh cùng chỉnh sửa.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Referral Rewards System

**Prompt:**
> "Thiết kế hệ thống referral code: mỗi user có 1 mã duy nhất, khi user mới đăng ký điền mã giới thiệu hợp lệ thì: user mới nhận voucher chào mừng 50k, người giới thiệu nhận voucher 30k. Viết backend service và UI hiển thị mã referral kèm nút share/copy."

**AI trả lời:**
`referralCode` trên User model (sinh từ `nanoid(8)` hoặc dựa trên username, unique). Trường `referredBy: ObjectId` để trace ai giới thiệu ai. Service `processReferral(newUserId, referralCode)` chạy sau khi verify email: tìm referrer, tạo 2 voucher riêng biệt với `userId` tương ứng, lưu `ReferralHistory`. Frontend trang Profile: tab "Mã giới thiệu" với mã hiển thị, nút Copy và nút "Chia sẻ" mở native share sheet.

---

**Hỏi thêm:**
> "Có trường hợp gian lận không: user tạo nhiều tài khoản để tự dùng mã giới thiệu của chính mình?"

**AI trả lời:**
Có. Các lớp chống gian lận: (1) **Verify email**: chỉ apply referral sau khi xác thực email hợp lệ. (2) **IP check**: nếu IP đăng ký trùng với IP của referrer, flag để admin review. (3) **Phone verify**: yêu cầu xác thực SĐT — khó tạo nhiều tài khoản. (4) **Delay**: voucher referral không apply ngay mà sau khi user mới hoàn thành đơn hàng đầu tiên. (5) **Rate limit**: mỗi referral code chỉ được claim tối đa X lần/ngày.

---

**Hỏi thêm:**
> "Khi nhiều user cùng đăng ký trong cùng lúc với cùng một referral code, có race condition khi tạo voucher không?"

**AI trả lời:**
Mỗi referral tạo voucher riêng cho từng user mới — không share voucher nên không có race condition về voucher. Race condition có thể xảy ra nếu `maxReferralUses` (giới hạn số lần dùng mã) được enforce: cần dùng MongoDB `findOneAndUpdate` với `$inc: { usedCount: 1 }` + điều kiện `usedCount < maxUses` để đảm bảo atomic increment.

---

### Phiên 2 — Admin Ingredients UI Refresh

**Prompt:**
> "Admin Ingredients Management hiện là bảng đơn giản không có filter. Redesign UI: filter theo allergen tag, search theo tên nguyên liệu, inline edit tên và allergen trực tiếp trên hàng bảng mà không cần modal."

**AI trả lời:**
Thiết kế layout: searchbar + multi-select allergen filter ở top bar. Bảng dữ liệu với các cột: Tên nguyên liệu, Allergen Tags (dạng badge màu), Xuất hiện trong bao nhiêu sản phẩm, Actions. Inline edit: double-click vào cell tên để chuyển thành `<input>`, blur hoặc Enter để save. Allergen tags: dropdown multi-select hiện ra khi click vào cell tags. Auto-save khi blur với optimistic update — cập nhật UI trước, gọi API ngầm, rollback nếu API lỗi.

---

**Hỏi thêm:**
> "Optimistic update cho inline edit: nếu API save thất bại thì rollback như thế nào?"

**AI trả lời:**
Trước khi gọi API, lưu `previousValue`. Cập nhật UI ngay (optimistic). Nếu API trả về lỗi:
```ts
const previousName = ingredient.name;
setIngredients(prev => prev.map(i => i._id === id ? { ...i, name: newName } : i));
try {
  await api.patch(`/ingredients/${id}`, { name: newName });
} catch {
  // Rollback
  setIngredients(prev => prev.map(i => i._id === id ? { ...i, name: previousName } : i));
  toast.error('Lưu thất bại, đã khôi phục giá trị cũ');
}
```

---

### Phiên 3 — Merge Conflict và CI Bug

**Bug gặp phải:**
Sau khi merge nhánh referral vào develop, CI build báo lỗi `Cannot redeclare block-scoped variable 'referralCode'` ở nhiều file, làm pipeline fail.

**Hỏi AI:**
> "Sau merge, TypeScript báo 'Cannot redeclare block-scoped variable' nhưng local của tôi không thấy lỗi. CI chạy `tsc --noEmit` thì fail. Tại sao chỉ CI mới lỗi?"

**AI giải thích:**
Local VS Code có thể đang dùng TypeScript version cũ từ cache, còn CI chạy TypeScript version mới theo `package.json`. Hai nhánh cùng khai báo `const referralCode` ở file-level scope, sau merge thành trùng. IDE local có thể bỏ qua vì project settings khác. Cách tìm: chạy `npx tsc --noEmit` ở terminal local (không dùng IDE TypeScript). Fix: đổi tên biến hoặc bọc vào function scope. Commit `4f1b5e6` fix vấn đề này.

---

**Hỏi thêm:**
> "Làm sao tránh kiểu conflict này trong tương lai khi nhiều người cùng code?"

**AI trả lời:**
(1) **Lint rule**: thêm ESLint rule `no-shadow` để phát hiện variable shadowing. (2) **Prefix convention**: biến trong file riêng dùng prefix module, ví dụ `referralService_referralCode` (hoặc dùng trong function scope để tránh file-level collision). (3) **Smaller PRs**: PR nhỏ, merge thường xuyên để conflict ít hơn thay vì để branch sống lâu. (4) **Bắt buộc `tsc --noEmit` trong pre-commit hook** bằng `husky` + `lint-staged`.

---

### Phiên 4 — Order Confirmation Conflict

**Bug gặp phải:**
Resolve merge conflict ở file `order.service.ts` làm mất logic validate tồn kho — sau khi merge, order có thể được tạo dù stock đã hết.

**Hỏi AI:**
> "Resolve conflict thủ công nhưng vô tình giữ nhầm version cũ của đoạn kiểm tra stock. Order tạo thành công dù sản phẩm hết hàng. Cách phát hiện bug loại này?"

**AI trả lời:**
Đây là lý do cần **unit test** cho service layer. Test case `createOrder with out-of-stock product should throw` sẽ catch bug này ngay. Short-term fix: kiểm tra lại toàn bộ logic sau mỗi merge conflict bằng cách diff với develop: `git diff develop..HEAD -- backend/src/services/order.service.ts`. Long-term: thêm unit test cho order service, chạy trong CI pipeline.

---

## Bằng chứng (Commits)

- `0927061` — feat: complete referral rewards and simplify store form
- `4f1b5e6` — fix: resolve duplicate declarations after merge
- `292ad7c` — feat: refine menu search and allergy UX
- `572521d` — merge: resolve develop conflicts for order confirmation
- `7a38199` — feat(admin): refresh ingredients management UI
