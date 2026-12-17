# BUỔI 03 — TWO-WAY BINDING (`v-model`), CLASS BINDING & STYLE BINDING

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 2 – Reactive – Data Binding (Phần 2)
> **Dự án:** VueShop – Tùy biến giao diện: chuyển sáng/tối, chọn màu nhấn, chọn sản phẩm nổi bật, nhãn giảm giá động

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Giải thích được **two-way data binding** và bản chất của `v-model`.
- Dùng `v-model` với `input` (text, checkbox, radio, color), `textarea`, `select`; biết trước 3 modifier `.trim`, `.number`, `.lazy`.
- Ràng buộc class động bằng cú pháp **object** và **array**, kết hợp class tĩnh.
- Ràng buộc style động bằng cú pháp **object** và **array**.
- Áp dụng vào VueShop: theme tối, màu nhấn thay đổi giao diện, chọn sản phẩm nổi bật bằng `select`, thanh tồn kho động.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 2) | `products.js`, `categories.js`, `format.js`; `App.vue` dùng `ref/reactive/computed` + `v-bind` hiển thị sản phẩm nổi bật cố định |
| Học được hôm nay | Người dùng tự chọn sản phẩm nổi bật, bật/tắt theme tối, chọn màu nhấn; thẻ sản phẩm có class/style động theo dữ liệu |
| Sẽ dùng ở buổi sau | Class động tiếp tục dùng ở `ProductCard`, badge trạng thái tồn kho (Buổi 4), `v-model` cho bộ lọc và form (Buổi 7) |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 3.1 Two-way data binding là gì?

- **One-way (một chiều)**: state → view, dùng nội suy `{{ }}` và `v-bind`. Dữ liệu chỉ đi từ state ra giao diện.
- **Two-way (hai chiều)**: state ⇄ view. Khi state đổi → giao diện đổi; khi người dùng nhập liệu trên giao diện → state cũng tự đổi theo.
- Trong Vue, cơ chế hai chiều cho phần tử form được gói gọn trong chỉ thị **`v-model`** (được thêm từ Buổi 6 mới học sự kiện, nên hiểu `v-model` như một "chỉ thị tổng hợp").

```
        ┌──────────── State (ref) ────────────┐
        │              ▲                      │
   gán giá trị         │ người dùng nhập      │ hiển thị giá trị
        │              │                      ▼
   :value / {{ }}   @input (v-model)      <input>
```

- Bản chất (sẽ rõ ở Buổi 6): `v-model` trên `<input type="text">` tương đương `:value="keyword"` + `@input="keyword = $event.target.value"`.
- `v-model` **bỏ qua** thuộc tính `value`, `checked`, `selected` ban đầu của thẻ HTML — giá trị khởi tạo phải khai báo trong state.

### 3.2 Các dạng `v-model` cơ bản

| Phần tử | Kiểu giá trị state | Ví dụ |
|---|---|---|
| `<input type="text">`, `<textarea>` | string | `const keyword = ref('')` |
| `<input type="checkbox">` (một ô) | boolean | `const isDark = ref(false)` |
| `<input type="checkbox">` (nhóm, có `value`) | array | `const features = ref([])` → `[ 'pin', 'bao-hanh' ]` |
| `<input type="radio">` (có `value`) | giá trị của radio được chọn | `const payment = ref('cod')` |
| `<select>` | giá trị `value` của option được chọn | `const category = ref('all')` |
| `<select multiple>` | array | `const tags = ref([])` |
| `<input type="color">`, `range`, `number` | string / number | `const accentColor = ref('#2f855a')` |

```vue
<script setup>
import { ref } from 'vue'
const keyword = ref('')
const note = ref('')
const agree = ref(false)
const category = ref('all')
const payment = ref('cod')
</script>

<template>
  <input v-model="keyword" type="text" placeholder="Tìm sản phẩm...">
  <p>Đang tìm: {{ keyword }}</p>

  <textarea v-model="note" rows="2"></textarea>

  <input v-model="agree" type="checkbox"> Tôi đồng ý nhận khuyến mãi

  <select v-model="category">
    <option value="all">Tất cả</option>
    <option value="am-thanh">Âm thanh</option>
    <option value="man-hinh">Màn hình</option>
  </select>

  <label><input v-model="payment" type="radio" value="cod"> Thanh toán khi nhận hàng</label>
  <label><input v-model="payment" type="radio" value="bank"> Chuyển khoản</label>
</template>
```

> ⚠️ Với radio/checkbox nhóm/select, `value` của option nên viết tĩnh (`value="am-thanh"`). Không dùng `{{ }}` trong `value`.

### 3.3 Modifiers của `v-model` (chi tiết ở Buổi 7)

| Modifier | Tác dụng | Ví dụ |
|---|---|---|
| `.trim` | Tự cắt khoảng trắng đầu/cuối khi cập nhật state | `v-model.trim="name"` |
| `.number` | Ép giá trị nhập về kiểu số | `v-model.number="quantity"` |
| `.lazy` | Chỉ đồng bộ khi rời ô nhập (`change`) thay vì mỗi ký tự (`input`) | `v-model.lazy="note"` |

Modifier có thể ghép: `v-model.trim.lazy="keyword"`. Khi người dùng nhập số vào ô text mà không có `.number`, state vẫn là chuỗi `"2"`; cộng chuỗi sẽ gây ra `"12"` thay vì `3`.

### 3.4 Class binding – `:class`

Vue có cú pháp riêng cho `:class` và `:style` để làm việc với nhiều giá trị động. `class` tĩnh và `:class` động được **gộp chung** thành một danh sách class.

**a) Cú pháp object** – `{ tenClass: dieuKien }`, class nào có điều kiện truthy thì được thêm vào:

```vue
<span class="badge" :class="{ 'bg-danger': discountPercent >= 15, 'bg-secondary': discountPercent === 0 }">
  -{{ discountPercent }}%
</span>
<!-- Kết quả khi discountPercent = 20: class="badge bg-danger" -->
```

Cũng thường dùng một `computed` trả về object:

```js
const badgeClass = computed(() => ({
  'bg-danger': discountPercent.value >= 15,
  'bg-warning text-dark': discountPercent.value > 0 && discountPercent.value < 15,
  'bg-secondary': discountPercent.value === 0,
}))
```

```vue
<span class="badge" :class="badgeClass">...</span>
```

**b) Cú pháp array** – liệt kê các class, phần tử có thể là chuỗi hoặc biểu thức ba ngôi:

```vue
<span :class="['badge', featured.isNew ? 'bg-warning text-dark' : 'bg-secondary']">...</span>
```

**c) Kết hợp object trong array** (linh hoạt nhất):

```vue
<div class="card" :class="['p-3', { 'border-danger': isPromo, 'opacity-50': outOfStock }]">
```

**d) Lưu ý:**

- Tên class có dấu gạch ngang phải đặt trong nháy: `'bg-warning text-dark'` (nhiều class cách nhau bởi dấu cách).
- Không viết `:class="'badge ' + (isNew ? 'bg-warning' : 'bg-secondary')"` — chạy được nhưng khó bảo trì; Vue cung cấp cú pháp object/array để thay thế.
- Điều kiện có thể là bất kỳ biểu thức JS nào; không cần gọi `.value` với `computed` trong template.
- Class binding trên **component** sẽ học ở Buổi 8.

### 3.5 Style binding – `:style`

- Giá trị là object, key là **tên thuộc tính CSS**. Tên dạng camelCase (`backgroundColor`) hoặc dạng gạch ngang đặt trong nháy (`'background-color'`).
- Vue tự thêm tiền tố nhà cung cấp cần thiết (`display: 'flex'` → đủ `-webkit-flex`, `-ms-flexbox`...).

```vue
<div :style="{ color: accentColor, fontSize: size + 'px' }"></div>
<div :style="{ 'background-color': accentColor }"></div>
```

- **Array** cho nhiều object style, số lượng không cố định:

```vue
<p :style="[baseStyle, { color: accentColor }]"></p>
```

```js
const baseStyle = reactive({ fontWeight: '600', padding: '4px 8px' })
```

- **Kết hợp** với `style="..."` tĩnh: được gộp, phần động sẽ ghi đè nếu trùng thuộc tính.
- Giá trị cần đơn vị: `width: '50%'`, `width: stockPercent + '%'`, `fontSize: '16px'`. Truyền số cho thuộc tính cần đơn vị sẽ không có tác dụng (trừ một số ngoại lệ).
- **Tránh** `:style="`color: red; font-size: 16px`"` (chuỗi CSS) → khó cập nhật từng phần tử; hãy dùng object hoặc class.

```vue
<!-- VueShop: thanh tiến trình thể hiện số lượng tồn kho -->
<div class="progress" style="height: 6px">
  <div class="progress-bar" :style="{ width: stockPercent + '%', backgroundColor: accentColor }"></div>
</div>
```

### 3.6 Khi nào dùng `:class`, khi nào dùng `:style`?

| Nhu cầu | Nên dùng |
|---|---|
| Bật/tắt trạng thái giao diện (active, disabled, hết hàng, hết giờ) | `:class` (tận dụng class Bootstrap hoặc CSS tự viết) |
| Màu sắc, kích thước, vị trí thay đổi liên tục theo dữ liệu (progress bar, màu người dùng chọn) | `:style` |
| Nhiều dòng CSS liên quan nhau | Class trong `<style>` |

> 🧩 `v-model` và class/style binding là các **thuộc tính đặc biệt** không nằm trong cú pháp `v-bind` thông thường: chúng cho phép giá trị là object/array. Tuy nhiên vẫn có cú pháp viết tắt dùng dấu `:`.

---

## 💻 PHẦN 2 — THỰC HÀNH: TÙY BIẾN GIAO DIỆN VUESHOP

> Tiếp tục với project `vue-shop` sau Buổi 2. Hôm nay ta **sửa** `App.vue` và bổ sung CSS theme vào `src/style.css`. Không cần tạo file mới.

### Bước 1. Bổ sung CSS theme & hiệu ứng vào `src/style.css`

Thêm vào cuối file `src/style.css`:

```css
/* ===== Buổi 3: Theme tối + viền khuyến mãi ===== */
.theme-dark {
  background-color: #12181f;
  color: #e6edf3;
}
.theme-dark .card {
  background-color: #1b2631;
  color: #e6edf3;
}
.theme-dark .bg-white {
  background-color: #1f2a36 !important;
}
.theme-dark .text-muted {
  color: #9fb0c0 !important;
}
.theme-dark .alert-success {
  background-color: #17372c;
  border-color: #24563f;
  color: #c9f2dd;
}
/* Viền nhấn cho sản phẩm giảm từ 15% trở lên */
.ring-promo {
  box-shadow: 0 0 0 3px #f59f00, 0 1rem 2rem rgba(0, 0, 0, 0.15) !important;
}
```

### Bước 2. Thay khối `<script setup>` trong `App.vue`

```vue
<script setup>
import { ref, reactive, computed } from 'vue'
import { products } from './data/products'
import { categories } from './data/categories'
import { formatPrice } from './utils/format'

const shop = reactive({
  name: 'VueShop',
  slogan: 'Công nghệ chính hãng – Giá tốt mỗi ngày',
  hotline: '1900 1234',
  email: 'cskh@vueshop.vn',
  address: '123 Nguyễn Văn Cừ, TP. Hồ Chí Minh',
})

const committed = ref(true)

// --- State mới của Buổi 3 (đều được v-model hai chiều) ---
const isDark = ref(false)               // checkbox: bật/tắt theme tối
const accentColor = ref('#2f855a')      // color picker: màu nhấn
const featuredIndex = ref(0)            // select: chọn sản phẩm nổi bật

// Danh sách rút gọn cho <select> (Buổi 5 sẽ dùng v-for cho toàn bộ 12 sản phẩm)
const featuredOptions = [products[0], products[1], products[2], products[4]]

// computed: sản phẩm nổi bật suy ra từ chỉ số đang chọn
const featured = computed(() => products[featuredIndex.value])

const discountPercent = computed(() => {
  const p = featured.value
  return p.oldPrice > p.price ? Math.round((1 - p.price / p.oldPrice) * 100) : 0
})
const savings = computed(() => {
  const p = featured.value
  return p.oldPrice > p.price ? p.oldPrice - p.price : 0
})
// Tỉ lệ tồn kho để vẽ thanh progress (mỗi sản phẩm tối đa quy về 25 cái = 100%)
const stockPercent = computed(() => Math.min(featured.value.stock * 4, 100))
</script>
```

### Bước 3. Cập nhật `<template>` theo từng vị trí

**(a) Thẻ gốc** – thêm class động theo `isDark`:

```html
<div class="d-flex flex-column min-vh-100" :class="{ 'theme-dark': isDark }">
```

**(b) Header** – thêm công tắc gạt theme (checkbox + `v-model`) cạnh menu:

```html
<nav class="navbar navbar-expand-lg navbar-dark" style="background: var(--vs-primary-dark)">
  <div class="container">
    <a class="navbar-brand fw-bold" href="#">🛍️ {{ shop.name }}</a>
    <div class="d-flex align-items-center gap-3">
      <div class="d-none d-lg-flex gap-3">
        <a class="nav-link text-white-50" href="#">Trang chủ</a>
        <a class="nav-link text-white-50" href="#">Sản phẩm</a>
        <a class="nav-link text-white-50" href="#">Giỏ hàng</a>
        <a class="nav-link text-white-50" href="#">Đăng nhập</a>
      </div>
      <div class="form-check form-switch mb-0 text-white">
        <input id="themeSwitch" v-model="isDark" class="form-check-input" type="checkbox" role="switch">
        <label class="form-check-label small" for="themeSwitch">{{ isDark ? '🌙 Tối' : '☀️ Sáng' }}</label>
      </div>
    </div>
  </div>
</nav>
```

**(c) Hero** – nền gradient đổi theo màu nhấn (style binding):

```html
<section
  class="hero-section py-5"
  :style="{ background: `linear-gradient(135deg, #1b4d3a 0%, ${accentColor} 100%)` }"
>
```

**(d) Tiêu đề mục nổi bật + thanh công cụ** – thay khối `<div class="d-flex align-items-end justify-content-between mb-3">` cũ bằng:

```html
<div class="d-flex flex-wrap align-items-end justify-content-between gap-2 mb-3">
  <div>
    <h2 class="h4 fw-bold mb-1">🔥 Sản phẩm nổi bật</h2>
    <p class="text-muted mb-0">Đang giảm giá mạnh nhất hôm nay</p>
  </div>
  <div class="d-flex flex-wrap align-items-center gap-2">
    <label for="accentColor" class="small text-muted mb-0">Màu nhấn</label>
    <input id="accentColor" v-model="accentColor" type="color" class="form-control form-control-color" title="Chọn màu nhấn">
    <select v-model.number="featuredIndex" class="form-select form-select-sm w-auto" aria-label="Chọn sản phẩm nổi bật">
      <option :value="0">{{ featuredOptions[0].name }}</option>
      <option :value="1">{{ featuredOptions[1].name }}</option>
      <option :value="2">{{ featuredOptions[2].name }}</option>
      <option :value="4">{{ featuredOptions[3].name }}</option>
    </select>
  </div>
</div>
```

> 💡 `v-model.number` giúp `featuredIndex` là số (0, 1, 2, 4) chứ không phải chuỗi, khớp với chỉ số mảng `products[...]`.
> 💡 `:value` (có dấu hai chấm) gán giá trị kiểu số cho option; `value="0"` không có dấu hai chấm sẽ là chuỗi.

**(e) Thẻ sản phẩm** – class động cho card, nhãn và style động cho giá:

```html
<div class="card border-0 shadow-sm overflow-hidden" :class="{ 'ring-promo': discountPercent >= 15 }">
```

Thay 3 nhãn trong `.card-body`:

```html
<div class="d-flex flex-wrap gap-2 mb-2">
  <span class="badge bg-success">{{ featured.categoryName }}</span>
  <span :class="['badge', featured.isNew ? 'bg-warning text-dark' : 'bg-secondary']">
    {{ featured.isNew ? 'Hàng mới' : 'Hàng phổ thông' }}
  </span>
  <span :class="['badge', discountPercent >= 15 ? 'bg-danger' : 'bg-secondary']">-{{ discountPercent }}%</span>
</div>
```

Thay dòng giá bán:

```html
<span class="fs-3 fw-bold" :style="{ color: accentColor }">{{ formatPrice(featured.price) }}</span>
```

**(f) Tồn kho** – thay dòng `Còn {{ featured.stock }} sản phẩm` sau nút bấm bằng khối thanh tiến trình (đặt bên dưới nút, cùng hàng hoặc dưới):

```html
<div class="mt-3" style="max-width: 280px">
  <div class="d-flex justify-content-between small mb-1">
    <span :class="featured.stock === 0 ? 'text-danger fw-semibold' : 'text-success'">
      {{ featured.stock === 0 ? 'Tạm hết hàng' : `Còn ${featured.stock} sản phẩm` }}
    </span>
    <span class="text-muted">⭐ {{ featured.rating }}/5</span>
  </div>
  <div class="progress" style="height: 6px">
    <div class="progress-bar" :style="{ width: stockPercent + '%', backgroundColor: accentColor }"></div>
  </div>
</div>
```

### Bước 4. Kiểm tra kết quả

1. Gạt công tắc **☀️ Sáng / 🌙 Tối** ở header → toàn bộ trang chuyển nền tối, chữ sáng; nhãn công tắc đổi chữ.
2. Chọn màu nhấn khác (ví dụ tím, cam) → nền hero, giá bán, thanh tồn kho đổi màu ngay lập tức.
3. Chọn **Chuột Logitech MX Master 3S** trong `select` → thẻ đổi sang sản phẩm hết hàng: nút disable, chữ "Tạm hết hàng" màu đỏ, thanh tồn kho rỗng, nhãn giảm giá chuyển `bg-secondary` vì 11% < 15%.
4. Chọn **Sony WH-1000XM5** (–20%) → card có viền vàng `.ring-promo`; chọn **Keychron K2** (–15%) → vẫn có viền (điều kiện `>= 15`); chọn **HyperX** (–17%) → có viền.
5. Mở Vue DevTools (nếu có) hoặc thêm tạm `console.log(featuredIndex.value)` để thấy kiểu dữ liệu là number.

> ⚠️ **Lỗi thường gặp**
> - Quên dấu `:` ở `:value="0"` trong `<option>` → `featuredIndex` nhận chuỗi, hoặc khi dùng `.number` mà value là chuỗi không phải số → `products["0"]` vẫn chạy nhưng lỗi khi so sánh nghiêm ngặt (`===`).
> - Viết class có dấu cách mà không đặt trong nháy: `:class="{ bg-warning text-dark: featured.isNew }"` → lỗi cú pháp. Đúng: `:class="{ 'bg-warning text-dark': featured.isNew }"`.
> - Quên đơn vị: `:style="{ width: stockPercent }"` → thanh không hiển thị; đúng: `stockPercent + '%'`.
> - Dùng `v-model` với `computed` (ví dụ `v-model="featured"`) → lỗi vì computed chỉ đọc. Hãy dùng `v-model` với `ref` gốc (`featuredIndex`).
> - Khi theme tối bật, chữ trên nền tối của đoạn `.text-muted` vẫn tối do Bootstrap dùng `!important` → phải override bằng `.theme-dark .text-muted { ... !important }` như đã viết trong `style.css`.
> - Xóa nhầm `<style>` gốc khiến `.hero-section`, `.btn-primary` mất màu → luôn thêm CSS mới vào **cuối** file.

### ✅ Checklist cuối buổi

- [ ] Công tắc theme tối bằng `v-model="isDark"` + `:class="{ 'theme-dark': isDark }"` hoạt động hai chiều (bật giao diện tối → công tắc tự bật khi click).
- [ ] Chọn màu nhấn bằng `<input type="color" v-model="accentColor">` → hero, giá, progress bar đổi theo.
- [ ] `select` chọn sản phẩm dùng `v-model.number="featuredIndex"`, sản phẩm nổi bật là `computed`.
- [ ] Card có viền nhấn khi `discountPercent >= 15`; nhãn "Hàng mới/Hàng phổ thông" và nhãn giảm giá đổi class theo dữ liệu.
- [ ] Thanh tồn kho dùng `:style="{ width: stockPercent + '%', backgroundColor: accentColor }"`.
- [ ] Phân biệt được khi nào dùng `:class` (object/array), khi nào dùng `:style` (object/array).

---

## 🧠 Tóm tắt buổi học

- `v-model` tạo ràng buộc **hai chiều** giữa state và phần tử form: state đổi → ô nhập đổi, người dùng nhập → state đổi. Một số modifier thông dụng: `.trim`, `.number`, `.lazy`.
- Class động: object `{ 'ten-class': dieuKien }`, array `['class-a', dieuKien ? 'b' : 'c']`, hoặc computed trả object; `class` tĩnh và `:class` được gộp chung.
- Style động: object tiện lợi nhất, key camelCase hoặc `'gach-ngang'` trong nháy; dùng array khi cần ghép nhiều nhóm style; **luôn nhớ đơn vị**.

## 📝 Bài tập về nhà

1. Thêm checkbox "Hiện mô tả chi tiết" (`v-model="showDesc"`) để bật/tắt đoạn mô tả sản phẩm bằng class `collapsed`? (Gợi ý: chưa học `v-show`, hãy dùng `:style="{ display: showDesc ? 'block' : 'none' }"` — Buổi 4 sẽ làm lại bằng `v-show`.)
2. Thêm bộ chọn kích cỡ ảnh (`select` với các giá trị 240, 300, 360) và áp dụng cho chiều cao ảnh sản phẩm nổi bật bằng `:style`.
3. Tạo một `computed` tên `badgeClass` trả về object class cho nhãn giảm giá và thay cho biểu thức ba ngôi đang viết trong template.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Bản chất của `v-model` trên ô nhập văn bản là gì?</summary>
Là sự kết hợp giữa ràng buộc một chiều để hiển thị giá trị vào ô nhập (`:value="state"`) và lắng nghe sự kiện người dùng nhập để cập nhật ngược lại state (`@input="state = $event.target.value"`).
</details>

<details>
<summary>2. Vì sao phải viết `:value="0"` thay cho `value="0"` trong `<option>` của VueShop?</summary>
`value="0"` là thuộc tính HTML tĩnh nên giá trị luôn là chuỗi `"0"`. `:value="0"` là `v-bind`, gán số `0` thực sự cho option; kết hợp với `v-model.number`, state `featuredIndex` nhận đúng kiểu number.
</details>

<details>
<summary>3. `:class="{ 'bg-danger': discountPercent >= 15 }"` hoạt động thế nào?</summary>
Vue đánh giá biểu thức `discountPercent >= 15` (truthy/falsy). Nếu đúng thì thêm class `bg-danger` vào phần tử, nếu sai thì không thêm; các class tĩnh khác như `badge` vẫn được giữ nguyên.
</details>

<details>
<summary>4. Vì sao `:style="{ width: stockPercent }"` không chạy mà phải thêm `'%'`?</summary>
Thuộc tính `width` cần giá trị có đơn vị hợp lệ. Truyền số trần (ví dụ `50`) không phải là giá trị CSS hợp lệ cho `width`; phải nối đơn vị thành `'50%'` hoặc `'200px'`.
</details>

<details>
<summary>5. Tại sao cần đặt `.number` cho `v-model` khi làm việc với số lượng / chỉ số?</summary>
Mặc định giá trị lấy từ form là chuỗi. Nếu cộng dồn ("1" + 1 = "11") hoặc so sánh nghiêm ngặt `===` với số sẽ sai. `.number` yêu cầu Vue ép kiểu giá trị nhập sang number (nếu không ép được thì giữ nguyên chuỗi).
</details>
