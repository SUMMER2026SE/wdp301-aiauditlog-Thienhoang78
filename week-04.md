# AI Audit Log - Tuần 04

**Thời gian:** 01/06/2026 - 07/06/2026  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 4 chuyển sang Frontend, tập trung vào UX giỏ hàng và mở rộng mô hình dữ liệu sản phẩm:

- **Cart UI: Hover Preview** — Di chuột qua card món ăn hiển thị popup preview nhanh (giá, mô tả, toppings).
- **Cart UI: Fly-to-cart animation** — Hiệu ứng "bay vào giỏ hàng" khi nhấn "Thêm vào giỏ".
- **Cart UI: Add-to-cart feedback** — Badge đếm số lượng trên icon cart nhảy lên, toast notification xác nhận.
- **Product Ingredients & Toppings** — Thêm trường `ingredients` và `toppings` vào Product model, hiển thị danh sách nguyên liệu và lựa chọn topping ở trang chi tiết sản phẩm.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Fly-to-cart animation

**Prompt:**
> "Tôi dùng React + Framer Motion. Cần tạo hiệu ứng 'fly to cart': khi user click Add to Cart, một bản sao nhỏ của ảnh sản phẩm bay từ vị trí nút đến icon cart ở header. Làm sao tính toán tọa độ nguồn và đích chính xác?"

**AI trả lời:**
Dùng `element.getBoundingClientRect()` lấy tọa độ viewport của nút nguồn và icon cart đích. Tạo element overlay `position: fixed` với `initial` là tọa độ nguồn, `animate` là tọa độ đích. Dùng `easing: 'easeIn'` và `scale` từ 1 về 0 khi gần đến đích để tạo cảm giác "rơi vào".

---

**Hỏi thêm:**
> "Nếu nhiều user click nhanh liên tiếp thì có nhiều animation cùng chạy. Làm sao quản lý?"

**AI trả lời:**
Dùng array state để track nhiều animation đồng thời, mỗi click tạo một animation object với ID duy nhất:
```ts
const [flyItems, setFlyItems] = useState<FlyItem[]>([]);
const addFlyItem = (sourceRect: DOMRect) => {
  const id = Date.now();
  setFlyItems(prev => [...prev, { id, sourceRect }]);
};
const removeFlyItem = (id: number) => {
  setFlyItems(prev => prev.filter(item => item.id !== id));
};
```
Khi animation kết thúc (`onAnimationComplete`), gọi `removeFlyItem(id)` để cleanup.

---

**Hỏi thêm:**
> "Khi animation đang chạy, nút Add to Cart có nên bị disable không?"

**AI trả lời:**
Không nên disable — disable sẽ làm gián đoạn UX, đặc biệt khi user muốn thêm nhiều món nhanh. Nên cho phép click nhiều lần (mỗi lần tạo 1 animation riêng) nhưng debounce phần cập nhật số lượng để tránh race condition với API cart. Animation và logic business là hai luồng độc lập.

---

### Phiên 2 — Product Ingredients & Toppings Schema

**Prompt:**
> "Thiết kế MongoDB schema cho Product có hỗ trợ `ingredients` (danh sách nguyên liệu với tên, allergen tag) và `toppings` (danh sách topping tùy chọn, mỗi cái có tên và giá thêm). Dùng Mongoose TypeScript."

**AI trả lời:**
AI thiết kế nested schema:
```ts
const IngredientSchema = new Schema({
  name: { type: String, required: true },
  allergenTags: [{ type: String, enum: ['gluten', 'dairy', 'nuts', 'seafood', 'egg', 'soy'] }]
});
const ToppingSchema = new Schema({
  name: { type: String, required: true },
  extraPrice: { type: Number, default: 0 }
});
```
Nhúng vào `ProductSchema`: `ingredients: [IngredientSchema]`, `toppings: [ToppingSchema]`. Gợi ý thêm index sparse trên `ingredients.allergenTags` để filter dị ứng hiệu quả.

---

**Hỏi thêm:**
> "Toppings nên là sub-document nhúng trong Product hay là collection riêng?"

**AI trả lời:**
Nếu topping chỉ thuộc về một sản phẩm duy nhất thì nhúng (embedded). Nếu nhiều sản phẩm dùng chung cùng một topping (ví dụ "Thêm phô mai" xuất hiện ở nhiều món) thì nên tách collection `Topping` riêng và reference. Với food app thường mỗi sản phẩm có topping riêng → nhúng là hợp lý, query đơn giản hơn.

---

**Hỏi thêm:**
> "Ở UI trang chi tiết sản phẩm, khi user chọn nhiều topping thì tổng giá tính ra sao?"

**AI trả lời:**
Tính `totalPrice = basePrice + sum(selectedToppings.map(t => t.extraPrice))`. Dùng `useMemo` để tránh tính lại mỗi lần render:
```ts
const totalPrice = useMemo(() => {
  return product.price + selectedToppings.reduce((sum, t) => sum + t.extraPrice, 0);
}, [product.price, selectedToppings]);
```
Khi thêm vào cart, lưu cả `selectedToppings` vào cart item để order biết user đã chọn gì.

---

### Phiên 3 — Debug Animation

**Bug gặp phải:**
Trên màn hình mobile hoặc khi user đã scroll trang, animation fly-to-cart bay lệch sang vị trí sai, không đến đúng icon cart.

**Hỏi AI:**
> "Fly-to-cart animation dùng `getBoundingClientRect()` nhưng khi scroll trang xuống hoặc trên mobile thì tọa độ tính sai, animation bay lệch. Tại sao?"

**AI giải thích:**
`getBoundingClientRect()` trả về tọa độ tương đối với viewport, hoàn toàn đúng với `position: fixed`. Bug không phải ở scroll. Nguyên nhân thực sự: tọa độ target cart được lấy một lần lúc component mount, nhưng sau đó header có thể re-render và cart icon dịch chuyển (ví dụ badge số lượng làm thay đổi layout). Giải pháp: **luôn gọi `getBoundingClientRect()` ngay tại thời điểm click**, không cache:
```ts
const handleAddToCart = () => {
  const sourceRect = btnRef.current!.getBoundingClientRect();
  const cartIcon = document.querySelector('#cart-icon');
  const targetRect = cartIcon!.getBoundingClientRect();
  startFlyAnimation(sourceRect, targetRect);
};
```

---

**Bug thứ hai:**
Hover preview popup bị che khuất bởi các element khác trên trang, không hiển thị đầy đủ ở những card nằm ở cột ngoài cùng bên phải.

**Hỏi AI:**
> "Hover preview popup bị clipped/cắt mất ở những card nằm sát cạnh phải màn hình. CSS `overflow: hidden` của container cha đang cắt popup."

**AI trả lời:**
Dùng **React Portal** để render popup ra ngoài DOM hierarchy của card container, mount trực tiếp vào `document.body`. Popup `position: fixed` với tọa độ tính từ `getBoundingClientRect()` của card, không bị `overflow: hidden` của cha ảnh hưởng:
```tsx
return createPortal(
  <div style={{ position: 'fixed', top: rect.top, left: rect.right + 8 }}>
    {/* popup content */}
  </div>,
  document.body
);
```

---

## Bằng chứng (Commits)

- `c2dcd96` — feat(cart): hover preview, fly-to-cart animation, and add-to-cart feedback (closes #127)
- `a074e7a` — feat: add product ingredients and toppings (closes #135)
