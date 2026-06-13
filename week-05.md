# AI Audit Log - Tuần 05

**Thời gian:** 08/06/2026 - 14/06/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 5 tập trung vào hệ thống đổi điểm lấy voucher và sửa lỗi tích lũy:

- **Point Redemption System**: User dùng điểm tích lũy đổi lấy voucher giảm giá. Bao gồm UI chọn gói đổi, xác nhận, trừ điểm và sinh voucher tự động.
- **Search Filtering Fix**: Sửa lỗi bộ lọc tìm kiếm sản phẩm bị ghi đè nhau khi chọn nhiều tiêu chí đồng thời.
- **Global Points Sync**: Đồng bộ số điểm hiển thị ở header/profile sau mỗi lần đổi điểm hoặc nhận thưởng mà không cần reload trang.
- **Voucher TypeScript Build Error Fix**: Sửa lỗi build liên quan đến interface `Voucher` không khớp giữa backend và frontend.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Thiết kế Point Redemption

**Prompt:**
> "Thiết kế flow đổi điểm lấy voucher: user xem số điểm hiện có, chọn gói đổi (ví dụ 100 điểm = voucher 20k, 200 điểm = voucher 50k), xác nhận → backend trừ điểm và tạo voucher gắn với userId. Viết API và React UI."

**AI trả lời:**
API `POST /rewards/redeem` nhận `{ packageId }` (kèm JWT để biết userId). Service: (1) lấy thông tin gói đổi từ `RewardPackage` collection, (2) kiểm tra `user.points >= package.requiredPoints`, (3) dùng MongoDB transaction `$inc: { points: -requiredPoints }` và tạo `Voucher` atomic. Trả về voucher vừa tạo. Frontend: modal hiển thị danh sách gói, confirm, gọi API, cập nhật điểm global.

---

**Hỏi thêm:**
> "Làm sao đảm bảo không bị race condition khi user click nhanh 2 lần, trừ điểm 2 lần?"

**AI trả lời:**
Hai lớp bảo vệ: (1) **Frontend**: disable nút sau click đầu cho đến khi nhận response. (2) **Backend**: dùng MongoDB `findOneAndUpdate` với điều kiện `{ _id: userId, points: { $gte: requiredPoints } }` — nếu điểm không đủ (vì đã trừ ở request trước) thì điều kiện không thỏa, không update, trả về lỗi 400. Không cần lock phức tạp.

---

**Hỏi thêm:**
> "Voucher tạo ra có `expiresAt` không? Voucher hết hạn thì xử lý thế nào?"

**AI trả lời:**
Nên có `expiresAt = now + 30 ngày` (hoặc config theo gói). Khi user apply voucher ở checkout, kiểm tra `voucher.expiresAt > now`. Có thể dùng MongoDB TTL index để tự xóa voucher hết hạn, hoặc giữ lại với `isExpired: true` để làm lịch sử. Nên giữ lại để user biết voucher đã hết hạn thay vì thấy biến mất.

---

### Phiên 2 — Search Filtering Bug

**Bug gặp phải:**
Khi user chọn filter theo danh mục "Món chính" rồi tiếp tục chọn thêm filter "Không chứa gluten", bộ lọc danh mục bị xóa đi, chỉ còn filter dị ứng hoạt động.

**Hỏi AI:**
> "Tôi dùng state `filters = { category, allergen }` để build query. Nhưng khi update một filter thì filter kia bị reset về `undefined`. Tại sao?"

**AI giải thích:**
Lỗi phổ biến khi update state object trong React. Nếu dùng `setFilters({ category: newCategory })` thay vì `setFilters(prev => ({ ...prev, category: newCategory }))` thì React sẽ replace toàn bộ object, xóa mất các key khác. Sửa bằng spread operator:
```ts
const updateFilter = (key: keyof FilterState, value: string) => {
  setFilters(prev => ({ ...prev, [key]: value }));
};
```

---

**Hỏi thêm:**
> "Sau khi fix filter, khi user clear tất cả filter thì muốn reset về state ban đầu. Làm sao?"

**AI trả lời:**
Định nghĩa `DEFAULT_FILTERS` constant bên ngoài component:
```ts
const DEFAULT_FILTERS: FilterState = { category: '', allergen: '', search: '' };
```
Nút "Xóa bộ lọc" gọi `setFilters(DEFAULT_FILTERS)`. Nếu muốn sync với URL params thì dùng `useSearchParams` từ React Router và reset params về rỗng.

---

### Phiên 3 — Global Points Sync

**Prompt:**
> "Số điểm của user được hiển thị ở nhiều nơi: header badge, trang Profile, trang đổi điểm. Sau khi đổi điểm thành công thì cần cập nhật tất cả mà không reload trang. Cách quản lý state tốt nhất?"

**AI trả lời:**
Dùng **Zustand** global store với slice `userPoints`:
```ts
const useUserStore = create((set) => ({
  points: 0,
  setPoints: (points: number) => set({ points }),
  refreshPoints: async () => {
    const { data } = await api.get('/users/me/points');
    set({ points: data.points });
  }
}));
```
Sau khi API redeem thành công, gọi `useUserStore.getState().refreshPoints()`. Tất cả component subscribe store tự re-render với điểm mới.

---

### Phiên 4 — TypeScript Build Error

**Bug gặp phải:**
Sau khi merge feature point redemption vào develop, lệnh `pnpm build` báo hàng loạt lỗi TypeScript liên quan đến kiểu `Voucher`.

**Hỏi AI:**
> "Build lỗi: `Type '{ code: string; discountType: string; discountValue: number; }' is not assignable to type 'Voucher'`. Frontend type `Voucher` thiếu nhiều field so với backend model. Cách tìm và đồng bộ nhanh nhất?"

**AI giải thích:**
Dùng `tsc --noEmit` để list tất cả lỗi type mà không build ra file. So sánh interface frontend với Mongoose schema backend. Thêm các field còn thiếu vào frontend interface: `minOrderAmount`, `maxDiscountAmount`, `isActive`, `usageLimit`, `usedCount`. Với field optional thì dùng `?`:
```ts
interface Voucher {
  _id: string;
  code: string;
  discountType: 'percentage' | 'fixed';
  discountValue: number;
  minOrderAmount?: number;
  maxDiscountAmount?: number;
  expiresAt: string;
  isActive: boolean;
}
```

---

**Hỏi thêm:**
> "Làm sao tránh tình trạng frontend và backend type bị lệch nhau như vậy trong tương lai?"

**AI trả lời:**
Một số cách: (1) **Shared types package**: tạo package `@app/types` chứa interface dùng chung, cả backend lẫn frontend import từ đây. (2) **OpenAPI/Swagger codegen**: generate type từ Swagger spec. (3) **Convention**: mỗi khi thay đổi model backend, bắt buộc update file type frontend trong cùng PR, reviewer check cả hai. Cách 3 đơn giản nhất với team nhỏ.

---

## Bằng chứng (Commits)

- `32e1fdd` — feat: implement point redemption, fix search filtering, sync points globally, and update UI (closes #128)
- `f1531a6` — fix: resolve voucher build errors
