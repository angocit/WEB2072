# BUỔI 04 — CONDITIONAL RENDERING: `v-if`, `v-else-if`, `v-else`, `v-show`

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 3 – Conditional Rendering & List Rendering (Phần 1)
> **Dự án:** VueShop – Trạng thái tồn kho, ẩn/hiện mô tả, nhãn khuyến mãi, thông báo freeship có điều kiện

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Phân biệt **render có điều kiện** bằng `v-if` và **ẩn/hiện bằng CSS** với `v-show`.
- Viết đúng chuỗi `v-if` → `v-else-if` → `v-else`, biết quy tắc các nhánh phải liền kề nhau.
- Dùng `<template v-if>` để nhóm nhiều phần tử cùng một điều kiện.
- Chọn đúng `v-if` hay `v-show` theo tần suất thay đổi và chi phí render.
- Áp dụng vào VueShop: nhãn "Hết hàng / Sắp hết hàng / Còn hàng", ẩn giá cũ và nhãn giảm giá khi không áp dụng, công tắc hiện mô tả, thông báo miễn phí giao hàng.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 3) | Sản phẩm nổi bật chọn bằng `select`, theme tối, màu nhấn, thanh tồn kho; nhiều chỗ đang dùng toán tử ba ngôi để "giả lập" điều kiện |
| Học được hôm nay | Thay toán tử ba ngôi bằng `v-if / v-else-if / v-else`; thêm `v-show` cho mô tả; ẩn giá cũ, nhãn giảm giá khi không có; cảnh báo freeship theo giá |
| Sẽ dùng ở buổi sau | Điều kiện theo từng sản phẩm khi lặp `v-for` (Buổi 5), badge tồn kho trong `ProductCard` (Buổi 8), `v-if` cho trạng thái loading/error/lỗi đăng nhập (Buổi 10–11) |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 4.1 Conditional rendering là gì?

- Trong nhiều tình huống, một phần giao diện **chỉ nên xuất hiện khi dữ liệu thỏa điều kiện**: sản phẩm còn hàng mới có nút mua, giá cũ chỉ hiện khi đang giảm giá, thông báo lỗi chỉ hiện khi đăng nhập sai...
- Vue cung cấp hai nhóm chỉ thị:
  - **`v-if`** (và `v-else`, `v-else-if`): quyết định có **render** phần tử vào DOM hay không.
  - **`v-show`**: **luôn render** phần tử, chỉ bật/tắt hiển thị bằng CSS (`display: none`).

### 4.2 `v-if`

- Giá trị là một biểu thức JavaScript, Vue ép về boolean (truthy/falsy).
- Khi điều kiện **false**, phần tử và các component con của nó bị **gỡ khỏi DOM** (không chỉ ẩn); khi true trở lại, Vue tạo lại và **mount lại từ đầu** (state bên trong component con bị lost — thấy rõ ở Buổi 8–10).

```vue
<script setup>
import { ref } from 'vue'
const isLoggedIn = ref(false)
const stock = ref(12)
</script>

<template>
  <p v-if="isLoggedIn">Xin chào, sinh viên FPT!</p>
  <span v-if="stock === 0" class="text-danger">Tạm hết hàng</span>
  <button v-if="stock > 0">Thêm vào giỏ hàng</button>
</template>
```

- Biểu thức có thể là so sánh, gọi hàm, phép toán... Miễn là trả về giá trị truthy/falsy.
- `v-if` "trung thực" về dữ liệu: không cần lo nhãn `-0%` hay `0 ₫` xuất hiện khi sản phẩm không giảm giá.

### 4.3 `v-else` và `v-else-if`

- `v-else` **không nhận giá trị**; phần tử này được render khi `v-if` liền trước là false.
- `v-else-if` nhận biểu thức, dùng để kiểm tra nhiều trường hợp theo thứ tự (giống `else if` trong JS).

```vue
<span v-if="stock === 0" class="badge bg-danger">Hết hàng</span>
<span v-else-if="stock < 5" class="badge bg-warning text-dark">Sắp hết hàng – còn {{ stock }}</span>
<span v-else class="badge bg-success">Còn hàng</span>
```

**Quy tắc bắt buộc:**
- Phần tử có `v-else` / `v-else-if` phải **liền kề ngay sau** phần tử `v-if` / `v-else-if` trước đó, cùng cấp trong cây DOM.
- Được phép xen kẽ **chú thích HTML** (`<!-- ... -->`) giữa các nhánh; **không** được có phần tử HTML khác chen vào.
- Chuỗi `v-else-if` phải đứng trước `v-else`; `v-else` không có điều kiện.

```html
<!-- ❌ Sai: có thẻ <hr> chen giữa v-if và v-else -->
<p v-if="stock > 0">Còn hàng</p>
<hr>
<p v-else>Hết hàng</p>

<!-- ✅ Đúng -->
<p v-if="stock > 0">Còn hàng</p>
<!-- chú thích xen kẽ vẫn hợp lệ -->
<p v-else>Hết hàng</p>
```

> ⚠️ `v-else` và `v-else-if` **không thể** đi sau `v-show` (chỉ đi sau `v-if`/`v-else-if`).

### 4.4 `<template v-if>` – nhóm nhiều phần tử

- Nếu muốn nhiều phần tử cùng chia sẻ một điều kiện mà không muốn thêm "thẻ bọc" vô nghĩa (`<div>`), đặt `v-if` trên thẻ ảo `<template>`.

```vue
<template v-if="featured.isNew">
  <span class="badge bg-warning text-dark">Hàng mới</span>
  <span class="badge bg-info text-dark">Vừa về</span>
</template>
<span v-else class="badge bg-secondary">Hàng phổ thông</span>
```

- `<template>` không xuất hiện trong DOM; nó chỉ là nhóm logic. Có thể dùng `v-for` trên `<template>` (học Buổi 5).
- Lưu ý: `v-show` **không** dùng được trên `<template>` (vì không có thẻ thật để đặt `display: none`).

### 4.5 `v-show`

- `v-show` cũng nhận một biểu thức điều kiện, nhưng **phần tử luôn có trong DOM**; Vue chỉ thêm/bớt inline style `display: none`.

```vue
<p v-show="showDetail">{{ featured.description }}</p>
```

- Ưu điểm: bật/tắt nhanh, giữ nguyên trạng thái các thẻ con (ô nhập đang gõ dở, video đang phát...).
- Nhược điểm: DOM luôn nặng hơn, phải render lần đầu dù đang ẩn.
- `v-show` **không** đi cùng `v-else` / `v-else-if` và không hỗ trợ `<template>`.

### 4.6 So sánh `v-if` và `v-show`

| Tiêu chí | `v-if` | `v-show` |
|---|---|---|
| Cách hoạt động | Thêm/gỡ phần tử khỏi DOM | Luôn render, đổi CSS `display: none` |
| Chi phí khi bật/tắt **nhiều lần** | Cao (tạo hủy DOM, chạy lại lifecycle của con) | Thấp (chỉ đổi style) |
| Chi phí lúc **render đầu** | Thấp nếu điều kiện false (không render gì) | Luôn render dù ẩn |
| State con bên trong (form đang nhập, component con) | **Mất** khi bị gỡ, tạo lại khi hiện | **Được giữ nguyên** |
| Dùng được với `v-else` / `v-else-if` | ✅ | ❌ |
| Dùng trên `<template>` | ✅ | ❌ |
| Khi nào chọn | Điều kiện **ít đổi** hoặc cần tiết kiệm DOM (menu theo quyền, lỗi khi gọi API, loading) | Điều kiện **đổi thường xuyên** (tab, dropdown, mô tả thu gọn, công tắc ẩn/hiện) |

> 💡 Quy tắc nhớ nhanh: **"thường xuyên đổi → `v-show`; ít đổi hoặc cần gỡ hẳn → `v-if`"**.
> 🧩 Với `v-if` và `v-for` trên cùng một phần tử: ở Vue 3, `v-if` được ưu tiên cao hơn `v-for` nên biểu thức `v-if` **không truy cập được biến vòng lặp** → sẽ lỗi. Cách đúng là lồng nhau hoặc dùng `computed` lọc trước (sẽ thực hành ở Buổi 5).

---

## 💻 PHẦN 2 — THỰC HÀNH: HOÀN THIỆN THẺ SẢN PHẨM NỔI BẬT VỚI ĐIỀU KIỆN

> Tiếp tục project `vue-shop` sau Buổi 3. Hôm nay chỉ **sửa** `App.vue`: thêm 1 biến vào script, thay các biểu thức ba ngôi bằng `v-if / v-else-if / v-else`, thêm `v-show` cho phần mô tả.

### Bước 1. Bổ sung state vào `<script setup>`

Thêm dòng sau vào cuối phần state (trước các `computed`):

```js
const showDetail = ref(true)   // công tắc ẩn/hiện mô tả (v-show)
```

Cập nhật danh sách rút gọn cho `<select>` để có cả sản phẩm rẻ (test freeship) và sản phẩm hết hàng:

```js
// 0: Sony, 1: HyperX, 9: Đế tản nhiệt (320.000₫), 4: Logitech (hết hàng)
const featuredOptions = [products[0], products[1], products[9], products[4]]
```

### Bước 2. Hero – thông báo miễn phí giao hàng có điều kiện

Trong `<section class="hero-section ...">`, thêm khối thông báo ngay **trước** nút "Mua sắm ngay":

```html
<div
  class="alert py-2 px-3 d-inline-flex align-items-center gap-2 mb-4"
  :class="featured.price >= 500000 ? 'alert-light text-success' : 'alert-warning text-dark'"
>
  <span v-if="featured.price >= 500000">🚚 Sản phẩm này được <strong>MIỄN PHÍ giao hàng</strong> (đơn từ 500.000₫)</span>
  <span v-else>🚚 Phí giao hàng 30.000₫ – mua thêm {{ formatPrice(500000 - featured.price) }} để được miễn phí</span>
</div>
```

### Bước 3. Thanh công cụ – cập nhật `<select>` theo `featuredOptions` mới

Thay 4 dòng `<option>` cũ bằng:

```html
<option :value="0">{{ featuredOptions[0].name }}</option>
<option :value="1">{{ featuredOptions[1].name }}</option>
<option :value="9">{{ featuredOptions[2].name }}</option>
<option :value="4">{{ featuredOptions[3].name }}</option>
```

### Bước 4. Nhãn sản phẩm – dùng `<template v-if>` và `v-if` cho nhãn giảm giá

Thay khối `d-flex flex-wrap gap-2 mb-2` cũ bằng:

```html
<div class="d-flex flex-wrap gap-2 mb-2">
  <span class="badge bg-success">{{ featured.categoryName }}</span>

  <!-- Nhóm 2 nhãn cùng điều kiện bằng <template v-if> -->
  <template v-if="featured.isNew">
    <span class="badge bg-warning text-dark">Hàng mới</span>
    <span class="badge bg-info text-dark">Vừa về</span>
  </template>
  <span v-else class="badge bg-secondary">Hàng phổ thông</span>

  <!-- Chỉ hiện khi thực sự có giảm giá -->
  <span v-if="discountPercent > 0" :class="['badge', discountPercent >= 15 ? 'bg-danger' : 'bg-secondary']">
    -{{ discountPercent }}%
  </span>
</div>
```

### Bước 5. Mô tả – dùng `v-show` với công tắc checkbox

Thay dòng `<p class="text-muted">{{ featured.description }}</p>` bằng:

```html
<p class="text-muted" v-show="showDetail">{{ featured.description }}</p>

<div class="form-check form-switch mb-2">
  <input id="detailSwitch" v-model="showDetail" class="form-check-input" type="checkbox" role="switch">
  <label class="form-check-label small text-muted" for="detailSwitch">Hiện mô tả chi tiết</label>
</div>
```

> 💡 Tắt công tắc rồi bật lại: nội dung mô tả vẫn còn nguyên trong DOM (chỉ bị `display: none`) — mở DevTools → Elements để kiểm chứng. Đây là điểm khác biệt cốt lõi so với `v-if`.

### Bước 6. Giá bán – ẩn giá cũ và dòng tiết kiệm khi không áp dụng

Thay khối giá và dòng "Tiết kiệm ..." hiện tại bằng:

```html
<div class="d-flex flex-wrap align-items-baseline gap-3 mb-2">
  <span class="fs-3 fw-bold" :style="{ color: accentColor }">{{ formatPrice(featured.price) }}</span>
  <span v-if="featured.oldPrice > featured.price" class="text-muted text-decoration-line-through">
    {{ formatPrice(featured.oldPrice) }}
  </span>
  <span v-if="discountPercent >= 15" class="badge bg-danger-subtle text-danger-emphasis">Deal sốc 🔥</span>
</div>

<p v-if="savings > 0" class="text-danger small mb-2">
  Tiết kiệm {{ formatPrice(savings) }} • Đã bán {{ featured.sold }} • ⭐ {{ featured.rating }}/5
</p>
<p v-else class="text-muted small mb-2">
  Đã bán {{ featured.sold }} • ⭐ {{ featured.rating }}/5
</p>
```

### Bước 7. Trạng thái tồn kho – chuỗi `v-if / v-else-if / v-else` và `v-show` cho thanh progress

Thay khối `div.mt-3` (thanh tồn kho ở Bước 3 Buổi 3) bằng:

```html
<div class="mt-3" style="max-width: 280px">
  <div class="d-flex justify-content-between small mb-1">
    <span v-if="featured.stock === 0" class="text-danger fw-semibold">⛔ Tạm hết hàng</span>
    <span v-else-if="featured.stock < 5" class="text-warning-emphasis fw-semibold">
      ⚠️ Sắp hết hàng – chỉ còn {{ featured.stock }} sản phẩm
    </span>
    <span v-else class="text-success">✅ Còn {{ featured.stock }} sản phẩm</span>
    <span class="text-muted">{{ featured.sold }} đã bán</span>
  </div>

  <!-- Không còn hàng thì không cần vẽ thanh tồn kho -->
  <div v-show="featured.stock > 0" class="progress" style="height: 6px">
    <div class="progress-bar" :style="{ width: stockPercent + '%', backgroundColor: accentColor }"></div>
  </div>
</div>
```

### Bước 8. Kiểm tra từng nhánh điều kiện

| Chọn sản phẩm | Quan sát |
|---|---|
| Sony WH-1000XM5 (giảm 20%, mới, còn 12) | Hero: freeship (nền sáng). Nhãn: `Âm thanh`, `Hàng mới`, `Vừa về`, `-20%`, `Deal sốc 🔥`. Có giá cũ gạch ngang, dòng tiết kiệm màu đỏ. Tồn kho: "✅ Còn 12 sản phẩm", thanh progress đầy. |
| HyperX Cloud II (giảm 17%, không mới, còn 25) | Nhãn `Hàng phổ thông` (nhánh `v-else`), không có "Hàng mới/Vừa về", vẫn có `-17%` và `Deal sốc`. |
| Đế tản nhiệt CoolCold (320.000₫, không giảm, 30 cái) | Hero đổi sang nền vàng: "Phí giao hàng 30.000₫ – mua thêm 180.000 ₫...". **Không** có giá cũ, **không** có nhãn giảm giá, dòng thống kê chỉ còn "Đã bán ... ⭐ ...". |
| Logitech MX Master 3S (giảm 11%, mới, còn 0) | Tồn kho: "⛔ Tạm hết hàng", thanh progress biến mất (`v-show` false), nút disable. Nhãn giảm giá `-11%` màu xám (vì < 15%), không có "Deal sốc". |
| Tắt công tắc "Hiện mô tả chi tiết" | Đoạn mô tả biến mất; bật lại → hiện lại. |

> ⚠️ **Lỗi thường gặp**
> - Đặt `v-else`/`v-else-if` **không liền kề** `v-if` (bị một thẻ khác chen giữa) → Vue báo lỗi *"v-else/v-else-if has no adjacent v-if"*.
> - Dùng `v-else` kèm biểu thức: `v-else="featured.stock === 0"` → sai; `v-else` không có giá trị.
> - Dùng `v-show="featured.stock > 0"` trên `<template>` → không hoạt động; phải đặt trên một thẻ thật.
> - Quên cập nhật `featuredOptions` mà vẫn để `:value="2"` cũ → chọn "Đế tản nhiệt" nhưng `featuredOptions[2]` là sản phẩm khác, hiển thị lệch dữ liệu.
> - Tưởng `v-show` là gỡ phần tử: mở DevTools vẫn thấy đoạn mô tả trong DOM với `style="display: none;"` là **đúng**, không phải lỗi.
> - Lồng `v-else` cho `v-show` → không tồn tại; nếu cần if/else hãy dùng `v-if`/`v-else`.

### ✅ Checklist cuối buổi

- [ ] Hero có thông báo freeship dùng `v-if` / `v-else` theo `featured.price`.
- [ ] Nhãn "Hàng mới + Vừa về" được nhóm bằng `<template v-if>`, đi kèm `v-else` "Hàng phổ thông".
- [ ] Nhãn giảm giá, giá cũ, dòng tiết kiệm chỉ hiện khi có giảm giá; "Deal sốc" chỉ hiện khi giảm từ 15%.
- [ ] Trạng thái tồn kho dùng đủ chuỗi `v-if` → `v-else-if` → `v-else`; thanh progress ẩn khi hết hàng bằng `v-show`.
- [ ] Mô tả sản phẩm ẩn/hiện bằng `v-show` + công tắc; kiểm chứng nội dung vẫn nằm trong DOM.
- [ ] Giải thích được vì sao mục "Hiện mô tả" chọn `v-show` còn "Deal sốc" chọn `v-if`.

---

## 🧠 Tóm tắt buổi học

- `v-if` quyết định **có render** phần tử vào DOM; `v-else-if` và `v-else` (không giá trị) xử lý các nhánh còn lại và **bắt buộc liền kề** nhánh trước.
- `<template v-if>` nhóm nhiều phần tử dưới cùng một điều kiện mà không thêm thẻ phụ; không dùng `v-show` trên `<template>`.
- `v-show` luôn render và chỉ đổi `display: none`; giữ được state con, phù hợp khi bật/tắt thường xuyên.
- Không dùng `v-if` cùng `v-for` trên một phần tử (Vue 3: `v-if` ưu tiên hơn, không thấy biến vòng lặp) — sẽ xử lý bằng `computed`/lồng nhau ở Buổi 5.

## 📝 Bài tập về nhà

1. Thêm nhãn "Giá sốc" cho sản phẩm có `price < 1.000.000` và nhãn "Cao cấp" cho sản phẩm có `price >= 5.000.000` (dùng `v-if` / `v-else-if` / `v-else`).
2. Thay công tắc mô tả bằng hai `radio` "Xem mô tả / Thu gọn" (gợi ý: dùng `v-model` với một `ref` boolean và `:value="true"` / `:value="false"`).
3. So sánh trong báo cáo ngắn (5–7 dòng): với 100 lần bật/tắt mô tả, `v-if` và `v-show` cái nào tốn công hơn? Vì sao? Khi nào ngược lại?

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Khi điều kiện của `v-if` là false, phần tử còn trong DOM không? Còn `v-show`?</summary>
`v-if` false: phần tử bị gỡ hoàn toàn khỏi DOM; khi true trở lại, Vue tạo và mount lại từ đầu. `v-show` false: phần tử vẫn nằm trong DOM nhưng có inline style `display: none`.
</details>

<details>
<summary>2. Vì sao hai nhánh `v-if` và `v-else` phải liền kề nhau?</summary>
Vue biên dịch mỗi cặp điều kiện thành một khối ternary trong hàm render; nó cần thấy phần tử kế tiếp ngay sau để biết đó là nhánh "else". Có thẻ khác chen giữa, Vue không tìm thấy nhánh và báo lỗi.
</details>

<details>
<summary>3. `<template v-if>` khác gì so với đặt `v-if` trên một thẻ `<div>`?</summary>
`<template>` là thẻ ảo, không được render ra DOM, nên không tạo thêm lớp bao vô nghĩa (không phá layout grid/flex); tất cả phần tử bên trong cùng được thêm/gỡ theo điều kiện. Đặt lên `<div>` sẽ sinh thêm một phần tử thật trong DOM.
</details>

<details>
<summary>4. Nêu 2 tình huống trong VueShop nên dùng `v-show` và 2 tình huống nên dùng `v-if`.</summary>
`v-show`: công tắc hiện mô tả, ẩn/hiện thanh tồn kho (đổi thường xuyên/nhanh). `v-if`: nhãn "Deal sốc"/giá cũ (dữ liệu theo sản phẩm, ít khi đổi theo thao tác người dùng), thông báo loading/error khi gọi API (chỉ xảy ra vài lần, không cần render khi ẩn — Buổi 10).
</details>

<details>
<summary>5. Có thể viết `<span v-if="stock > 0">Còn hàng</span><span v-else-if="stock === 0">Hết hàng</span><span v-else>Không rõ</span>` không? Có gì cần lưu ý?</summary>
Được, miễn là ba thẻ cùng cấp và liền kề. Lưu ý `stock === 0` sau `stock > 0` chỉ đúng khi `stock` là số không âm; nếu `stock` có thể là `null/undefined` thì nhánh `v-else` sẽ bắt các trường hợp đó — nên dùng `v-else-if` cho trường hợp cụ thể nhất rồi mới đến `v-else` chung.
</details>
