# BUỔI 08 — COMPONENT: SFC, PROPS & EMIT (DỮ LIỆU XUỐNG – SỰ KIỆN LÊN)

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 5 – Component (Phần 1)
> **Dự án:** VueShop – Tách `AppHeader`, `AppFooter`, `ProductCard`, `CartItem` khỏi `App.vue`; truyền props và phát emit

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Giải thích được lợi ích của việc chia ứng dụng thành các component và cấu trúc một Single-File Component.
- Tạo component mới, import và sử dụng trong `<script setup>` (đăng ký cục bộ).
- Khai báo props đầy đủ (`type`, `required`, `default`), truyền dữ liệu từ cha xuống con và hiểu luồng dữ liệu một chiều.
- Khai báo `defineEmits` và phát sự kiện kèm dữ liệu (payload) từ con lên cha; gắn `@ten-su-kien` ở cha.
- Áp dụng vào VueShop: 4 component tái sử dụng được, `App.vue` gọn và dễ đọc hơn.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 7) | Toàn bộ giao diện & logic (header, hero, sản phẩm nổi bật, lưới sản phẩm, giỏ hàng, form đặt hàng, footer) nằm trong một file `App.vue` rất dài |
| Học được hôm nay | 4 component trong `src/components/`: `AppHeader.vue`, `AppFooter.vue`, `ProductCard.vue`, `CartItem.vue`; `App.vue` chỉ còn điều phối dữ liệu và sự kiện |
| Sẽ dùng ở buổi sau | Buổi 9: thêm `BaseModal`, `ProductGrid`, `InfoTabs`, toast (slot + provide/inject); Buổi 11: chuyển phần còn lại của `App.vue` thành các view, nâng cấp link thành `RouterLink` |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 8.1 Vì sao cần component?

- **Component** là một khối giao diện + logic độc lập, có thể **tái sử dụng** nhiều lần với dữ liệu khác nhau.
- Lợi ích:
  - Chia nhỏ giao diện phức tạp thành các phần dễ hiểu, dễ sửa.
  - Tái sử dụng: một `ProductCard` dùng cho 12 sản phẩm, `CartItem` dùng cho mọi dòng giỏ hàng.
  - Cô lập phạm vi: CSS `scoped`, state riêng của từng component không ảnh hưởng nhau.
  - Dễ kiểm thử, dễ phối hợp nhóm (mỗi người phụ trách vài component).
- Một trang web Vue là **cây component**: `App.vue` (gốc) → `AppHeader`, `ProductCard` × 12, `CartItem` × n, `AppFooter`...

```
App.vue
├── AppHeader        (hiển thị tên shop, badge giỏ hàng, nút đổi theme)
├── ProductCard ×N   (mỗi sản phẩm trong lưới)
│     └── phát sự kiện add-to-cart → App.vue thêm vào giỏ
├── CartItem ×N      (mỗi dòng giỏ hàng)
│     └── phát sự kiện increase / decrease / remove → App.vue cập nhật giỏ
└── AppFooter        (thông tin shop)
```

### 8.2 Cấu trúc SFC và cách đăng ký component

Mỗi component là một file `.vue` gồm tối đa 3 khối: `<script setup>`, `<template>`, `<style scoped>`.

```vue
<!-- src/components/HelloCard.vue -->
<script setup>
// Logic của riêng component: props, emit, state cục bộ, computed...
</script>

<template>
  <!-- Giao diện: chỉ nên có 1 thẻ gốc để dễ kế thừa thuộc tính -->
  <div class="card">...</div>
</template>

<style scoped>
/* CSS chỉ áp dụng cho component này */
</style>
```

- **Đăng ký cục bộ với `<script setup>`**: chỉ cần `import` component vào là dùng được ngay trong template, không cần khai báo `components: { ... }` như Options API.
- **Quy ước đặt tên**: tên file và tên import viết **PascalCase** (`ProductCard.vue`, `AppHeader.vue`); trong template có thể viết `<ProductCard />` hoặc `<product-card />` (Vue tự chuyển đổi).
- Nên đặt tên gồm ít nhất 2 từ để tránh trùng thẻ HTML có sẵn (`Header`, `Footer` dễ nhầm → dùng `AppHeader`, `AppFooter`).

```vue
<script setup>
import ProductCard from './components/ProductCard.vue'
</script>

<template>
  <ProductCard />
</template>
```

### 8.3 Props – cha truyền dữ liệu xuống con

- **Props** là các thuộc tính tùy chỉnh mà component con khai báo để nhận dữ liệu từ cha.
- Khai báo bằng `defineProps()` (chỉ dùng trong `<script setup>`), nhận **object cấu hình** cho từng prop:

```js
const props = defineProps({
  product: { type: Object, required: true },            // bắt buộc, kiểu Object
  accentColor: { type: String, default: '#2f855a' },   // có giá trị mặc định
  quantity: { type: Number, default: 0, validator: (v) => v >= 0 },  // tự kiểm tra
})
```

- Truyền props từ cha:

```vue
<!-- truyền biểu thức động: dùng dấu : (v-bind) -->
<ProductCard :product="product" :accent-color="accentColor" />

<!-- truyền chuỗi tĩnh: không có dấu : -->
<AppHeader title="VueShop" />
```

> 💡 Trong template của cha, tên prop viết **kebab-case** (`:accent-color`); trong script của con khai báo **camelCase** (`accentColor`). Vue tự chuyển đổi qua lại.

- Trong template của con: dùng trực tiếp tên prop (`{{ product.name }}`); trong script: dùng qua biến nhận từ `defineProps()` (`props.product.name`).
- **Luồng dữ liệu một chiều (one-way data flow)**: props chỉ truyền **xuống**, con **không được sửa trực tiếp** prop (Vue cảnh báo *"Unexpected mutation of prop"*). Muốn thay đổi dữ liệu ở cha → con **emit** sự kiện nhờ cha tự cập nhật.
- Nếu prop là object/mảng, con có thể dùng để hiển thị; **không** nên `push`/sửa trường trực tiếp vì như vậy đang vô tình sửa dữ liệu của cha.
- Khi prop không được truyền và không có `default` → `undefined`; nếu `required: true` → Vue hiện cảnh báo ở console (môi trường dev).
- `defineProps` chỉ nên gọi **một lần** trong mỗi component và không gán vào biến nếu không cần dùng trong script:

```js
defineProps(['title'])          // dạng mảng: chỉ khai báo tên, không kiểm tra kiểu
```

### 8.4 Emit – con gửi sự kiện lên cha

- **Emit** là cách component con thông báo cho cha rằng "có việc vừa xảy ra" (người dùng bấm nút thêm vào giỏ, xóa dòng...). Cha lắng nghe bằng `@ten-su-kien` và quyết định xử lý ở đâu (thường là ở chính cha vì cha sở hữu state).

**Con – `ProductCard.vue`:**

```js
const emit = defineEmits(['add-to-cart'])       // khai báo danh sách sự kiện
// khi người dùng bấm nút:
emit('add-to-cart', product)                     // phát kèm payload là sản phẩm
```

```vue
<button @click="emit('add-to-cart', product)">Thêm vào giỏ</button>
```

**Cha – `App.vue`:**

```vue
<ProductCard :product="product" @add-to-cart="addToCart" />
```

- Khi bấm nút, `App.vue` tự gọi `addToCart(product)` với `product` chính là payload con gửi lên.
- Có thể gửi nhiều giá trị: `emit('change', value, index)`; cha nhận bằng arrow function `@change="(value, index) => ..."` hoặc hàm có 2 tham số.
- Tên sự kiện: khuyến nghị **kebab-case** (`add-to-cart`, `update:modelValue`); Vue không tự chuyển camelCase → kebab-case như tên prop, nên viết thống nhất `emit('add-to-cart')` ↔ `@add-to-cart`.
- **Không** dùng `$emit` trong `<script setup>` — hãy dùng biến `emit` trả về từ `defineEmits()`.

**Sơ đồ luồng dữ liệu:**

```
               props (:product="product")  ── dữ liệu xuống ──►
      App.vue                                                ProductCard
               ◄── sự kiện (@add-to-cart, payload=product) ──
      (nơi giữ state cart)                                   (chỉ hiển thị + báo sự kiện)
```

> 🧩 Cơ chế đặc biệt: **component v-model** — nếu con khai báo prop `modelValue` và emit `update:modelValue`, cha có thể viết `v-model="keyword"`. Thực chất vẫn là props + emit nhưng được Vue đặt tên quy ước. Học phần này dùng cách props/emit tường minh để thấy rõ luồng dữ liệu.

### 8.5 Phân biệt nhanh

| | Props | Emit |
|---|---|---|
| Hướng | Cha → Con | Con → Cha |
| Mục đích | Truyền dữ liệu để con hiển thị | Báo sự kiện + gửi dữ liệu phản hồi |
| Khai báo ở con | `defineProps({...})` | `defineEmits([...])` |
| Dùng ở cha | `:prop="giá trị"` | `@su-kien="hàm xử lý"` |
| Con có được sửa? | ❌ Không | — |
| Ai cập nhật state? | Cha | Cha (trong handler) |

---

## 💻 PHẦN 2 — THỰC HÀNH: TÁCH 4 COMPONENT CHO VUESHOP

> Tiếp tục project `vue-shop` sau Buổi 7. Tạo 4 file mới trong `src/components/` (thư mục này đã tồn tại sau khi xóa file mẫu ở Buổi 1; nếu chưa có hãy tạo lại), sau đó sửa `App.vue` để dùng chúng.

### Bước 1. Tạo `src/components/AppHeader.vue`

```vue
<script setup>
defineProps({
  shop: { type: Object, required: true },
  cartCount: { type: Number, default: 0 },
  isDark: { type: Boolean, default: false },
})

const emit = defineEmits(['toggle-theme'])
</script>

<template>
  <header>
    <nav class="navbar navbar-expand-lg navbar-dark" style="background: var(--vs-primary-dark)">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#">🛍️ {{ shop.name }}</a>

        <div class="d-flex align-items-center gap-3">
          <div class="d-none d-lg-flex gap-3">
            <a class="nav-link text-white-50" href="#">Trang chủ</a>
            <a class="nav-link text-white-50" href="#products">Sản phẩm</a>
            <a class="nav-link text-white-50" href="#cart">Giỏ hàng ({{ cartCount }})</a>
            <a class="nav-link text-white-50" href="#">Đăng nhập</a>
          </div>

          <button type="button" class="btn btn-sm btn-outline-light" @click="emit('toggle-theme')">
            {{ isDark ? '🌙 Tối' : '☀️ Sáng' }}
          </button>
        </div>
      </div>
    </nav>
  </header>
</template>
```

> 🧩 Thay công tắc checkbox ở Buổi 3 bằng nút bấm phát sự kiện `toggle-theme`: con không tự sửa `isDark` (vì là prop), chỉ báo cho cha biết; cha đổi `isDark = !isDark` và truyền giá trị mới xuống.

### Bước 2. Tạo `src/components/AppFooter.vue`

```vue
<script setup>
defineProps({
  shop: { type: Object, required: true },
})
</script>

<template>
  <footer class="mt-auto py-4 text-white" style="background: var(--vs-primary-dark)">
    <div class="container small">
      <p class="mb-1 fw-bold">🛍️ {{ shop.name }}</p>
      <p class="mb-1">Hotline: {{ shop.hotline }} – Email: {{ shop.email }}</p>
      <p class="mb-0">Địa chỉ: {{ shop.address }} · © {{ new Date().getFullYear() }} {{ shop.name }}</p>
    </div>
  </footer>
</template>
```

### Bước 3. Tạo `src/components/ProductCard.vue`

Đây là thẻ sản phẩm đang nằm trong vòng `v-for` của lưới sản phẩm, được chuyển nguyên sang component (bổ sung `computed discountPercent` và nhận `accentColor` qua prop):

```vue
<script setup>
import { computed } from 'vue'
import { formatPrice } from '../utils/format'

const props = defineProps({
  product: { type: Object, required: true },
  accentColor: { type: String, default: '#2f855a' },
})

const emit = defineEmits(['add-to-cart'])

const discountPercent = computed(() =>
  props.product.oldPrice > props.product.price
    ? Math.round((1 - props.product.price / props.product.oldPrice) * 100)
    : 0
)
</script>

<template>
  <div class="card h-100 border-0 shadow-sm">
    <img :src="product.image" :alt="product.name" class="card-img-top product-img">

    <div class="card-body d-flex flex-column">
      <div class="d-flex justify-content-between align-items-start gap-2 mb-2">
        <span class="badge bg-success-subtle text-success-emphasis">{{ product.categoryName }}</span>
        <span v-if="product.isNew" class="badge bg-warning text-dark">Mới</span>
      </div>

      <h3 class="h6 fw-semibold mb-1">{{ product.name }}</h3>
      <p class="small text-muted mb-2 card-text-clamp">{{ product.description }}</p>

      <div class="mt-auto">
        <div class="d-flex align-items-baseline flex-wrap gap-2">
          <span class="fw-bold" :style="{ color: accentColor }">{{ formatPrice(product.price) }}</span>
          <span v-if="product.oldPrice > product.price" class="small text-muted text-decoration-line-through">
            {{ formatPrice(product.oldPrice) }}
          </span>
          <span v-if="discountPercent > 0" class="badge bg-danger-subtle text-danger-emphasis">-{{ discountPercent }}%</span>
        </div>

        <div class="small mb-2">
          <span v-if="product.stock === 0" class="text-danger fw-semibold">⛔ Hết hàng</span>
          <span v-else-if="product.stock < 5" class="text-warning-emphasis fw-semibold">
            ⚠️ Sắp hết – còn {{ product.stock }}
          </span>
          <span v-else class="text-success">✅ Còn {{ product.stock }} sản phẩm</span>
          <span class="text-muted"> · ⭐ {{ product.rating }}</span>
        </div>

        <button
          class="btn btn-sm btn-primary w-100"
          :disabled="product.stock === 0"
          @click="emit('add-to-cart', product)"
        >
          {{ product.stock === 0 ? 'Tạm hết hàng' : 'Thêm vào giỏ' }}
        </button>
      </div>
    </div>
  </div>
</template>
```

### Bước 4. Tạo `src/components/CartItem.vue`

Chuyển nội dung thẻ `<tr>` của vòng `v-for="item in cart"` trong bảng giỏ hàng sang component; 3 nút bấm phát sự kiện kèm dữ liệu:

```vue
<script setup>
import { formatPrice } from '../utils/format'

defineProps({
  item: { type: Object, required: true },
})

const emit = defineEmits(['increase', 'decrease', 'remove'])
</script>

<template>
  <tr>
    <td>
      <div class="d-flex align-items-center gap-2">
        <img :src="item.image" :alt="item.name" width="64" height="44" class="rounded bg-white object-fit-contain">
        <span class="fw-semibold small">{{ item.name }}</span>
      </div>
    </td>
    <td class="text-end">{{ formatPrice(item.price) }}</td>
    <td class="text-center text-nowrap">
      <button class="btn btn-sm btn-outline-secondary" aria-label="Giảm" @click="emit('decrease', item)">−</button>
      <span class="mx-2 fw-semibold">{{ item.quantity }}</span>
      <button
        class="btn btn-sm btn-outline-secondary"
        aria-label="Tăng"
        :disabled="item.quantity >= item.stock"
        @click="emit('increase', item)"
      >
        +
      </button>
    </td>
    <td class="text-end fw-semibold">{{ formatPrice(item.price * item.quantity) }}</td>
    <td class="text-end">
      <button class="btn btn-sm btn-outline-danger" @click="emit('remove', item.id)">Xóa</button>
    </td>
  </tr>
</template>
```

### Bước 5. Cập nhật `App.vue` – thêm import

Thêm 4 dòng import component vào đầu `<script setup>` (dưới các import dữ liệu):

```js
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import ProductCard from './components/ProductCard.vue'
import CartItem from './components/CartItem.vue'
```

### Bước 6. Cập nhật `<template>` trong `App.vue`

**(a) Header** – thay toàn bộ `<header> ... </header>` bằng:

```html
<AppHeader
  :shop="shop"
  :cart-count="itemCount"
  :is-dark="isDark"
  @toggle-theme="isDark = !isDark"
/>
```

**(b) Lưới sản phẩm** – trong `<div v-for="product in filteredProducts" :key="product.id" class="col">`, thay toàn bộ `<div class="card h-100 ..."> ... </div>` bằng:

```html
<ProductCard :product="product" :accent-color="accentColor" @add-to-cart="addToCart" />
```

Cả khối sau khi thay:

```html
<div v-else class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
  <div v-for="product in filteredProducts" :key="product.id" class="col">
    <ProductCard :product="product" :accent-color="accentColor" @add-to-cart="addToCart" />
  </div>
</div>
```

**(c) Bảng giỏ hàng** – thay toàn bộ `<tr v-for="item in cart" :key="item.id"> ... </tr>` bằng:

```html
<CartItem
  v-for="item in cart"
  :key="item.id"
  :item="item"
  @increase="increase"
  @decrease="decrease"
  @remove="removeFromCart"
/>
```

Kiểm tra đối chiếu payload:
- `@increase="increase"` → con phát `emit('increase', item)` → `increase(item)`.
- `@decrease="decrease"` → con phát `emit('decrease', item)` → `decrease(item)`.
- `@remove="removeFromCart"` → con phát `emit('remove', item.id)` → `removeFromCart(id)`.
- `@add-to-cart="addToCart"` → con phát `emit('add-to-cart', product)` → `addToCart(product)`.

**(d) Footer** – thay toàn bộ `<footer> ... </footer>` bằng:

```html
<AppFooter :shop="shop" />
```

> 💡 Trong `App.vue`, mọi state (`cart`, `isDark`, `accentColor`, `filteredProducts`, `orderForm`...) và hàm xử lý vẫn nằm ở cha. Các component con **chỉ nhận dữ liệu để hiển thị** hoặc **báo sự kiện** — gọi là *presentational components*. Sau này (Buổi 11) ta sẽ đưa state giỏ hàng sang `stores/cart.js` để dùng chung nhiều trang.

### Bước 7. Kiểm tra

1. Mở lại trang: giao diện giống hệt Buổi 7 — header, lưới sản phẩm, giỏ hàng, footer.
2. Bấm nút **☀️ Sáng / 🌙 Tối** trên `AppHeader` → toàn trang đổi theme (cha đổi `isDark` → prop `isDark` mới truyền xuống header).
3. Bấm "Thêm vào giỏ" trên một `ProductCard` → giỏ hàng cập nhật; badge "Giỏ hàng (n)" trên header cũng cập nhật.
4. Trong giỏ: bấm `+`, `−`, `Xóa` ở `CartItem` → hoạt động như cũ.
5. Mở **Vue DevTools → Components** (nếu cài extension): thấy cây `App → AppHeader`, `App → ProductCard` × 12, `App → CartItem` × n, `App → AppFooter`. Chọn một `ProductCard` → xem tab **Props**: `product`, `accentColor`.
6. Thử xóa tạm `:product="product"` trên `<ProductCard ...>` → Console hiện cảnh báo thiếu prop `product` và component lỗi khi render (`Cannot read properties of undefined`). **Thêm lại ngay.**

> ⚠️ **Lỗi thường gặp**
> - Viết `<ProductCard product="product" />` (thiếu dấu `:`) → truyền **chuỗi** `"product"` thay vì object; lỗi `product.image` undefined khi tìm ảnh. Đúng: `:product="product"`.
> - Trong con viết `emit('addToCart', product)` nhưng khai báo `defineEmits(['add-to-cart'])` → sự kiện không khớp tên, cha không nhận được. Thống nhất kebab-case ở cả hai nơi.
> - Ở cha viết `@add-to-cart="addToCart(product)"` → lỗi khi render vì `product` ngoài phạm vi; chỉ viết tên hàm `@add-to-cart="addToCart"` (payload tự truyền vào) hoặc arrow `(p) => addToCart(p)`.
> - Trong script con gán `props.product.quantity = ...` hoặc `props.product = ...` → Vue cảnh báo mutation prop / gán lại prop không có tác dụng lên cha. Muốn đổi dữ liệu phải `emit`.
> - Quên `const emit = defineEmits([...])` → `emit is not defined`.
> - Dùng `props` trong script mà khai báo `defineProps({...})` không gán biến → `props is not defined`; cần `const props = defineProps({...})`.
> - Không import component (hoặc sai đường dẫn `../components/...`) → Vue coi `<ProductCard>` là thẻ HTML lạ, không báo lỗi rõ mà giao diện trống/không chạy.
> - Trong `App.vue` còn sót khối `<tr>` cũ dùng `formatPrice` và các hàm `increase`... → không sao về cú pháp nhưng trùng lặp; nhớ xóa hẳn nội dung cũ sau khi thay bằng `<CartItem>`.
> - Đặt `<CartItem>` (một thẻ `<tr>`) bên trong `<tbody>` nhưng bọc thêm `<div>` → HTML không hợp lệ trong bảng; để `<CartItem>` trực tiếp trong `<tbody>`.

### ✅ Checklist cuối buổi

- [ ] Có 4 file trong `src/components/`: `AppHeader.vue`, `AppFooter.vue`, `ProductCard.vue`, `CartItem.vue`.
- [ ] `AppHeader`: props `shop`, `cartCount`, `isDark`; emit `toggle-theme`; nút đổi theme hoạt động.
- [ ] `ProductCard`: prop `product` (required), `accentColor` (default); emit `add-to-cart` kèm `product`; có `computed discountPercent`.
- [ ] `CartItem`: prop `item`; emit `increase`/`decrease`/`remove` kèm `item`/`item.id`; nút `+` disable khi đủ `stock`.
- [ ] `AppFooter`: prop `shop`; hiển thị đúng thông tin và năm hiện tại.
- [ ] `App.vue` import và dùng cả 4 component; không còn khối HTML header/footer/thẻ sản phẩm/`<tr>` giỏ hàng viết trực tiếp.
- [ ] Không có cảnh báo trong Console; thao tác thêm/tăng/giảm/xóa giỏ hàng và đổi theme hoạt động như Buổi 7.

---

## 🧠 Tóm tắt buổi học

- Component là file `.vue` độc lập gồm `<script setup>`, `<template>`, `<style scoped>`; với `<script setup>`, chỉ cần `import` là dùng được.
- **Props** truyền dữ liệu cha → con (một chiều, con chỉ đọc): khai báo `defineProps({ tenProp: { type, required, default } })`; ở cha dùng `:ten-prop="giá trị"` (có `:` cho biểu thức, không `:` cho chuỗi tĩnh).
- **Emit** báo sự kiện con → cha: `defineEmits(['ten-su-kien'])` + `emit('ten-su-kien', payload)`; ở cha lắng nghe `@ten-su-kien="hàmXửLý"`, payload được truyền vào hàm.
- State vẫn thuộc về component cha; con chỉ hiển thị và phát sự kiện để cha cập nhật. Tránh sửa trực tiếp prop.

## 📝 Bài tập về nhà

1. Tách phần "Thẻ sản phẩm nổi bật" thành component `FeaturedProduct.vue` nhận prop `product`, `accentColor`, `showDetail`; emit `add-to-cart`. (Gợi ý: các computed `discountPercent`, `savings`, `stockPercent` có thể chuyển vào trong component.)
2. Thêm prop `showRemove` (Boolean, default `true`) cho `CartItem` để ẩn nút "Xóa" khi cần.
3. Giải thích ngắn (5 dòng): vì sao `CartItem` không tự gọi `removeFromCart` mà phải emit lên cha? Nếu `CartItem` tự xóa thì sẽ gặp vấn đề gì?

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Vì sao không nên sửa trực tiếp prop trong component con?</summary>
Props thuộc dữ liệu của cha; Vue chỉ cho luồng dữ liệu một chiều xuống để dễ theo dõi ai đã thay đổi state. Sửa trực tiếp prop gây cảnh báo, khiến dữ liệu không đồng bộ giữa cha và các nơi khác, và nếu cha truyền biểu thức thì còn không gán được. Cách đúng: emit sự kiện để cha cập nhật state.
</details>

<details>
<summary>2. Phân biệt `:product="product"` và `product="product"`.</summary>
`:product="product"` dùng `v-bind`, truyền chính object `product` từ script. `product="product"` truyền chuỗi tĩnh `"product"` — sai kiểu dữ liệu khi component mong đợi Object (Vue sẽ cảnh báo invalid prop type).
</details>

<details>
<summary>3. `emit('remove', item.id)` ở `CartItem`: ở cha cần viết gì để nhận được?</summary>
`<CartItem ... @remove="removeFromCart" />`; khi con emit, Vue gọi `removeFromCart(item.id)`. Nếu cần thêm logic: `@remove="(id) => { removeFromCart(id); feedback = 'Đã xóa' }"`.
</details>

<details>
<summary>4. Vì sao `ProductCard` nhận `accentColor` qua prop thay vì tự đọc biến `accentColor` từ `App.vue`?</summary>
Biến `accentColor` được khai báo trong `<script setup>` của `App.vue` nên chỉ có phạm vi trong `App.vue`, component con không nhìn thấy (không có `this`/scope dùng chung như biến toàn cục). Muốn con dùng dữ liệu của cha phải truyền qua props (hoặc `provide/inject` cho cây con sâu — học Buổi 9). Nhận qua prop còn giúp `ProductCard` dùng lại được cho bất kỳ màu nào.
</details>

<details>
<summary>5. Trong script con, khi nào dùng `product.name` và khi nào dùng `props.product.name`?</summary>
Trong `<template>`: dùng trực tiếp tên prop camelCase (`product.name`). Trong `<script setup>`: chỉ dùng được tên prop nếu đã gán `const props = defineProps({...})` → `props.product.name` (hoặc destructure có chủ đích). Nếu không gán biến, trong script không có tên prop để truy cập.
</details>
