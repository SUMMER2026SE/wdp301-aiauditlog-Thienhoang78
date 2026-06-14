# AI Audit Log - Tuần 06

**Thời gian:** 08/06/2026 - 14/06/2026 (tiếp nối sprint AI)  
**Người thực hiện:** Nguyễn Thiện Hoàng (Thienhoang78)

---

## Chức năng đã làm

Tuần 6 là tuần nặng nhất về AI integration — xây dựng microservice khuyến nghị dựa trên hồ sơ sức khỏe:

- **FastAPI AI Recommendation Service**: Microservice Python/FastAPI gồm các module: `chat`, `health`, `recommendation`, `recommender`, `trainer`.
- **Ingredient AI Recommendation Flow**: Kết nối flow từ frontend → NestJS backend → FastAPI service → gợi ý món kèm lý do giải thích.
- **Health Risk Backend Service**: Phục hồi `health-risk.service.ts` bị mất sau revert.
- **Allergy Card UI Soft Warning**: Chuyển cảnh báo dị ứng từ blocking modal sang soft warning card.
- **CI Build & Workflow Fixes**: Sửa lỗi build CI do thay đổi nhiều file liên quan đến AI service.

---

## Prompt và hỏi đáp với AI

### Phiên 1 — Thiết kế FastAPI Microservice

**Prompt:**
> "Thiết kế FastAPI microservice làm recommendation engine cho ứng dụng đặt đồ ăn. Service nhận hồ sơ sức khỏe user (dị ứng, bệnh lý, mục tiêu dinh dưỡng) và danh mục sản phẩm. Trả về danh sách sản phẩm gợi ý kèm lý do. Cần có `/health`, `/recommend`, `/chat` endpoint và fallback khi AI provider lỗi."

**AI trả lời:**
AI thiết kế kiến trúc với Pydantic models cho request/response. Router `/recommend` nhận `UserHealthProfile` + `ProductCatalog`, gọi Gemini/OpenAI API để phân tích và rank sản phẩm. Fallback khi AI timeout (5s): trả về top sản phẩm phổ biến nhất với `reason: "Gợi ý dựa trên độ phổ biến — dịch vụ AI tạm thời không khả dụng"`. `/chat` xử lý câu hỏi tự nhiên về dinh dưỡng/dị ứng.

---

**Hỏi thêm:**
> "Làm sao gọi FastAPI từ NestJS backend? Nên dùng HTTP call hay message queue?"

**AI trả lời:**
Với yêu cầu realtime (user đang chờ gợi ý), dùng **HTTP call** đơn giản hơn: NestJS dùng `HttpService` (Axios wrapper) gọi `POST http://ai-service:8000/recommend`, await response. Nếu cần async và không block user thì dùng message queue (RabbitMQ/Redis) — phù hợp hơn cho background jobs như training model. Với recommendation realtime thì HTTP là đủ.

---

**Hỏi thêm:**
> "AI service cần biết danh sách sản phẩm hiện tại. Nên pass toàn bộ catalog trong request hay để AI service tự query DB?"

**AI trả lời:**
Pass catalog trong request là đúng hướng vì: (1) AI service không nên có dependency vào DB chính — giữ service stateless và dễ scale độc lập. (2) NestJS đã có sẵn data trong cache/memory, không cần AI service query thêm. (3) Tránh N+1 nếu AI service tự query. Tuy nhiên cần giới hạn kích thước payload — chỉ gửi fields AI cần (tên, nguyên liệu, allergen, calories), không gửi toàn bộ document.

---

### Phiên 2 — Xử lý Revert và Phục hồi files

**Vấn đề:**
Khi merge feature `update-ingredient` vào develop, một số helper files đang được dùng (`health-risk.service.ts`, `allergen.helper.ts`) bị xóa mất theo. Phải revert toàn bộ branch.

**Hỏi AI:**
> "Tôi phải revert một feature branch vì nó xóa mất các helper files khác đang dùng. Giờ muốn lấy lại từng file cụ thể từ commit trước khi revert mà không phải cherry-pick cả branch. Làm sao?"

**AI trả lời:**
Dùng `git checkout <commit-hash> -- path/to/file` để phục hồi file cụ thể:
```bash
git checkout e61ac13 -- backend/src/services/health-risk.service.ts
git checkout e61ac13 -- backend/src/helpers/allergen.helper.ts
git add .
git commit -m "fix: restore health helper files for recommendations"
```
Cách này chỉ lấy file từ commit cũ, không ảnh hưởng các file khác.

---

**Hỏi thêm:**
> "Làm sao kiểm tra một commit cụ thể có những file nào bị thay đổi để tìm đúng commit cần lấy lại?"

**AI trả lời:**
Dùng `git show --stat <commit-hash>` để xem danh sách file trong commit đó. Dùng `git log --oneline -- path/to/file` để xem toàn bộ lịch sử của một file cụ thể. Dùng `git diff <hash1>..<hash2> -- path/to/file` để so sánh nội dung file giữa hai commit.

---

### Phiên 3 — Allergy Warning UX

**Prompt:**
> "Hiện tại khi user thêm sản phẩm chứa allergen của họ vào giỏ, app hiển thị modal blocking yêu cầu xác nhận. User phàn nàn modal xuất hiện quá nhiều và phiền. Làm sao giảm friction nhưng vẫn cảnh báo đúng?"

**AI trả lời:**
Thay modal blocking bằng **soft warning card** ở ngay dưới item trong cart:
- Hiển thị icon ⚠️ màu vàng với text "Sản phẩm này chứa [allergen] — bạn đã khai báo dị ứng với nguyên liệu này".
- User vẫn có thể tiếp tục checkout mà không cần xác nhận.
- Tại màn checkout, hiển thị summary tất cả allergen warnings một lần duy nhất.
- Chỉ dùng blocking modal khi allergen được đánh dấu mức độ nghiêm trọng cao (ví dụ anaphylaxis risk).

---

**Bug gặp phải:**
Sau khi remove blocking modal, trang Product Detail bị crash với lỗi `Cannot read properties of null (reading 'riskLevel')` ở những sản phẩm không có dữ liệu health risk.

**Hỏi AI:**
> "Component Product Detail crash tại `product.healthRisk.riskLevel`. Một số sản phẩm cũ trong DB không có trường `healthRisk`. Cách guard an toàn nhất?"

**AI trả lời:**
Dùng optional chaining và nullish coalescing ở mọi điểm truy cập:
```tsx
const riskLevel = product?.healthRisk?.riskLevel ?? 'unknown';
const allergens = product?.healthRisk?.allergens ?? [];
const warnings = product?.healthRisk?.warnings ?? [];
```
Với TypeScript, update interface để `healthRisk` là optional: `healthRisk?: HealthRiskInfo`. Commit `55e8548` áp dụng fix này.

---

### Phiên 4 — CI Build Fix

**Bug gặp phải:**
GitHub Actions CI pipeline báo lỗi build vì file `docker-compose.yml` được include trong workflow triggers nhưng không có trong repo đúng path.

**Hỏi AI:**
> "CI build fail với `compose file not found` dù file tồn tại ở local. Workflow có bước `docker compose up` nhưng file `.yml` ở đường dẫn khác với config trong workflow."

**AI trả lời:**
Kiểm tra `.github/workflows/*.yml`: nếu có `docker compose -f ./docker-compose.yml up` thì path phải tương đối với workspace root của runner, không phải thư mục chạy command. Giải pháp nhanh: bỏ bước `docker compose` ra khỏi CI workflow (chỉ cần cho production deploy, không cần trong test pipeline). Commit `5741f5a` loại bỏ compose file khỏi workflow.

---

## Bằng chứng (Commits)

- `4ad82cb` — feat: update ingredient management
- `6f738f8` — Revert "feat: update ingredient management"
- `e61ac13` — feat: add AI recommendation service
- `5f3aac9` — fix: restore health helper files for recommendations
- `756c635` — fix: restore backend health risk service
- `55e8548` — fix: guard product detail health risk fields
- `22b6b92` — feat: complete ingredient AI recommendation flow
- `c7133c5` — fix: show allergy card as soft warning
- `50ec04a` — fix(ci): resolve lint and build failures
