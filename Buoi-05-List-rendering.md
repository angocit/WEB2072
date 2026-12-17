# BUỔI 05 — LIST RENDERING: `v-for`, `:key` VÀ DUYỆT OBJECT

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 3 – Conditional Rendering & List Rendering (Phần 2)
> **Dự án:** VueShop – Hiển thị đủ 12 sản phẩm, 5 danh mục và bảng thông số kỹ thuật của sản phẩm nổi bật

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Dùng `v-for` để render danh sách mảng, danh sách có chỉ số, dải số và object.
- Giải thích được vai trò của `:key` và chọn key đúng (ưu tiên `id` duy nhất, hạn chế dùng `index`).
- Dùng `<template v-for>` để lặp một nhóm phần tử; kết hợp `v-for` với `v-if` đúng cách.
- Biết các phương thức làm thay đổi mảng mà Vue theo dõi được (reactive array methods).
- Áp dụng vào VueShop: lưới sản phẩm, danh mục, thông số kỹ thuật; sửa lỗi cú pháp filter của Vue 2 trên slide.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 4) | Thẻ sản phẩm nổi bật hoàn chỉnh với điều kiện; danh mục vẫn đang viết tay 5 thẻ `col` lặp lại; mới hiển thị 1 sản phẩm |
| Học được hôm nay | Lặp 5 danh mục, lặp 12 sản phẩm thành lưới, lặp object `specs` của sản phẩm nổi bật |
| Sẽ dùng ở buổi sau | Giỏ hàng lặp `v-for` (Buổi 6–7), `ProductGrid` dùng `v-for` (Buổi 9), lưới sản phẩm trong `ProductsView` (Buổi 11) |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 5.1 `v-for` trên mảng

- `v-for` nhận một biểu thức lặp kiểu `item in items` (hoặc `item of items`) và render phần tử đó cho **mỗi** phần tử của mảng.
- Có thể lấy thêm **chỉ số**: `(item, index) in items` (index bắt đầu từ 0).

```vue
<script setup>
import { ref } from 'vue'
const categories = ref(['Âm thanh', 'Bàn phím & Chuột', 'Màn hình', 'Phụ kiện', 'Thiết bị thông minh'])
const products = ref([
  { id: 1, name: 'Tai nghe Sony WH-1000XM5', price: 5990000 },
  { id: 2, name: 'Tai nghe HyperX Cloud II', price: 1990000 },
])
</script>

<template>
  <li v-for="(category, index) in categories" :key="index">
    {{ index + 1 }}. {{ category }}
  </li>

  <li v-for="product in products" :key="product.id">
    {{ product.name }} – {{ product.price }}₫
  </li>
</template>
```

- Biến vòng lặp (`product`, `index`, `category`...) **chỉ có phạm vi** trong phần tử mang `v-for` và con cháu của nó; không truy cập được ra ngoài.
- `v-for` ưu tiên hơn `v-if` trên cùng một phần tử. Ở Vue 3, `v-if` **không** truy cập được biến vòng lặp → không nên đặt cả hai trên một thẻ:

```html
<!-- ❌ Lỗi ở Vue 3: product không tồn tại khi xét v-if -->
<li v-for="product in products" v-if="product.stock > 0">{{ product.name }}</li>
```

```vue
<!-- ✅ Cách 1: lọc trước bằng computed (khuyến nghị) -->
<li v-for="product in inStockProducts" :key="product.id">{{ product.name }}</li>

<!-- ✅ Cách 2: lồng nhau, v-if đặt trên thẻ con -->
<template v-for="product in products" :key="product.id">
  <li v-if="product.stock > 0">{{ product.name }}</li>
</template>
```

### 5.2 `:key` – vì sao bắt buộc phải có?

- `:key` gán cho mỗi phần tử trong danh sách một **định danh duy nhất, ổn định** để Vue biết phần tử nào là phần tử nào giữa các lần render.
- Khi danh sách thêm/xóa/sắp xếp, nhờ `:key` Vue **di chuyển/tái sử dụng** đúng DOM cũ thay vì "vá" lại theo vị trí → tránh render sai dữ liệu, giữ đúng trạng thái ô nhập, checkbox, animation...
- Chọn key:
  - ✅ Tốt nhất: trường **id duy nhất** (`product.id`, `category.slug`).
  - ⚠️ `index` chỉ chấp nhận được với danh sách **tĩnh**, không thay đổi thứ tự; dùng `index` cho danh sách có lọc/sắp xếp/xóa dễ gây lỗi dữ liệu hiển thị và cảnh báo của ESLint.
  - ❌ Không dùng biến sinh ngẫu nhiên (`Math.random()`, `Date.now()`) vì mỗi lần render key đổi → phần tử bị tạo lại liên tục.

```vue
<li v-for="product in products" :key="product.id">{{ product.name }}</li>
```

### 5.3 `v-for` trên `<template>`

- Giống `<template v-if>`, thẻ `<template v-for>` cho phép lặp **một nhóm nhiều phần tử** mà không thêm thẻ bọc. Ở Vue 3, `:key` phải đặt trên `<template>`.

```vue
<template v-for="product in products" :key="product.id">
  <dt>{{ product.name }}</dt>
  <dd>{{ product.price }}₫</dd>
</template>
```

### 5.4 `v-for` trên object và dải số

- Duyệt object: `(value, key, index) in object` — **giá trị trước, khóa sau**, thứ tự theo kết quả của `Object.keys()` (không đảm bảo thứ tự chèn với khóa dạng số).

```vue
<template v-for="(value, key) in product.specs" :key="key">
  <th>{{ key }}</th>
  <td>{{ value }}</td>
</template>
```

- Duyệt dải số: `n in 10` → lặp từ `1` đến `10` (không có index; `n` bắt đầu từ 1).

```vue
<span v-for="n in 5" :key="n" class="badge bg-warning text-dark">{{ n }}★</span>
```

> 💡 Đây cũng là cách nhanh để vẽ 5 ngôi sao đánh giá (làm tròn): `v-for="n in Math.round(product.rating)"`.

### 5.5 Mảng reactive: phương thức làm thay đổi mảng

Khi mảng là state reactive (`ref([])` / `reactive([])`), Vue theo dõi được cả hai nhóm thao tác và tự cập nhật giao diện:

| Nhóm | Phương thức | Ghi chú |
|---|---|---|
| **Thay đổi trực tiếp** (mutating) | `push()`, `pop()`, `shift()`, `unshift()`, `splice()`, `sort()`, `reverse()` | Sửa mảng gốc → View cập nhật |
| **Thay thế** (trả mảng mới) | `filter()`, `map()`, `concat()`, `slice()` | Gán lại: `cart.value = cart.value.filter(...)` → View cập nhật |
| **Không theo dõi** | Gán theo chỉ số `arr[0] = ...`, gán `arr.length = 0` | Dùng `splice` hoặc gán mảng mới thay thế |

```js
const cart = ref([{ id: 1, qty: 1 }])
cart.value.push({ id: 2, qty: 1 })     // ✅ thêm phần tử → template cập nhật
cart.value[0].qty++                     // ✅ sửa thuộc tính của object → cập nhật
cart.value = cart.value.filter(i => i.id !== 2)  // ✅ thay mảng → cập nhật
```

### 5.6 Lưu ý về cú pháp filter của Vue 2 trên slide

- Slide có ví dụ `{{ item.price | currency }}` để định dạng tiền. **Vue 3 đã bỏ hoàn toàn cú pháp filter (`|`)** trong nội suy.
- Cách đúng ở Vue 3: viết hàm/method thường và gọi trong nội suy, ví dụ dùng `formatPrice` đã tạo ở Buổi 2:

```vue
<!-- ❌ Vue 2, không dùng trong Vue 3 -->
<p>{{ product.price | currency }}</p>

<!-- ✅ Vue 3 -->
<p>{{ formatPrice(product.price) }}</p>
```

---

## 💻 PHẦN 2 — THỰC HÀNH: LƯỚI SẢN PHẨM, DANH MỤC, THÔNG SỐ KỸ THUẬT

> Tiếp tục project `vue-shop` sau Buổi 4. Hôm nay **không cần thêm state mới** — dữ liệu `products` (12 sản phẩm) và `categories` (5 danh mục) đã import sẵn trong `App.vue` từ Buổi 2. Ta chỉ sửa `<template>`.

### Bước 1. Lặp 5 danh mục bằng `v-for`

Trong section "DANH MỤC", thay khối `<div class="row g-3"> ... </div>` (đang viết tay 5 thẻ `col`) bằng:

```html
<div class="row g-3">
  <div v-for="category in categories" :key="category.slug" class="col-6 col-md-4 col-lg">
    <div class="card h-100 text-center p-3 border-0 shadow-sm">
      <div class="fs-2">{{ category.icon }}</div>
      <div class="fw-semibold">{{ category.name }}</div>
      <div class="small text-muted">{{ category.description }}</div>
    </div>
  </div>
</div>
```

> 💡 Dữ liệu danh mục là mảng tĩnh 5 phần tử, mỗi phần tử có `slug` duy nhất → dùng `:key="category.slug"`. Sau này thêm danh mục thứ 6 chỉ cần thêm vào `categories.js`, không phải sửa template.

### Bước 2. Thêm section lưới tất cả sản phẩm

Dán section sau vào giữa section "SẢN PHẨM NỔI BẬT" và section "DANH MỤC":

```html
<!-- LƯỚI TẤT CẢ SẢN PHẨM (Buổi 5) -->
<section id="products" class="pb-5">
  <div class="container">
    <div class="d-flex align-items-end justify-content-between mb-3">
      <div>
        <h2 class="h4 fw-bold mb-1">Tất cả sản phẩm</h2>
        <p class="text-muted mb-0">Có {{ products.length }} sản phẩm trong cửa hàng</p>
      </div>
    </div>

    <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
      <div v-for="product in products" :key="product.id" class="col">
        <div class="card h-100 border-0 shadow-sm">
          <img :src="product.image" :alt="product.name" class="card-img-top product-img">

          <div class="card-body d-flex flex-column">
            <div class="d-flex justify-content-between align-items-start gap-2 mb-2">
              <span class="badge bg-success-subtle text-success-emphasis">{{ product.categoryName }}</span>
              <span v-if="product.isNew" class="badge bg-warning text-dark">Mới</span>
            </div>

            <h3 class="h6 fw-semibold mb-1">{{ product.name }}</h3>
            <p class="small text-muted mb-2">{{ product.description }}</p>

            <div class="mt-auto">
              <div class="d-flex align-items-baseline flex-wrap gap-2">
                <span class="fw-bold" :style="{ color: accentColor }">{{ formatPrice(product.price) }}</span>
                <span v-if="product.oldPrice > product.price" class="small text-muted text-decoration-line-through">
                  {{ formatPrice(product.oldPrice) }}
                </span>
              </div>

              <div class="small mb-2">
                <span v-if="product.stock === 0" class="text-danger fw-semibold">⛔ Hết hàng</span>
                <span v-else-if="product.stock < 5" class="text-warning-emphasis fw-semibold">
                  ⚠️ Sắp hết – còn {{ product.stock }}
                </span>
                <span v-else class="text-success">✅ Còn {{ product.stock }} sản phẩm</span>
                <span class="text-muted"> · ⭐ {{ product.rating }}</span>
              </div>

              <button class="btn btn-sm btn-primary w-100" :disabled="product.stock === 0">
                {{ product.stock === 0 ? 'Tạm hết hàng' : 'Thêm vào giỏ' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

Quan sát:
- `v-for` lặp qua 12 sản phẩm; `:key="product.id"` là duy nhất.
- **Bên trong** mỗi phần tử lặp, mọi biểu thức đều dùng biến `product` của vòng lặp: `:src`, `:alt`, `v-if`, `:disabled`, `formatPrice(product.price)`...
- Điều kiện `v-if` / `v-else-if` / `v-else` được đánh giá **riêng cho từng sản phẩm**: Logitech (id 5) và Xiaomi C400 (id 12) hiện "Hết hàng", ASUS (id 8) hiện "Sắp hết", còn lại "Còn ... sản phẩm".
- Include `product.description` đầy đủ nên thẻ sẽ cao; có thể cắt ngắn bằng CSS (thêm vào `style.css`):

```css
#products .card-text-clamp {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

rồi đổi thẻ mô tả thành `<p class="small text-muted mb-2 card-text-clamp">{{ product.description }}</p>`.

### Bước 3. Bảng thông số kỹ thuật của sản phẩm nổi bật – `v-for` trên object + `<template v-for>`

Trong thẻ sản phẩm nổi bật, ngay **sau** khối công tắc "Hiện mô tả chi tiết", thêm bảng thông số dùng `<template v-for>` (key đặt trên `<template>`):

```html
<dl v-show="showDetail" class="row small bg-body-tertiary rounded p-3 mb-3">
  <template v-for="(value, key) in featured.specs" :key="key">
    <dt class="col-5 col-sm-4 text-muted fw-normal">{{ key }}</dt>
    <dd class="col-7 col-sm-8 mb-1">{{ value }}</dd>
  </template>
</dl>
```

Quan sát:
- `(value, key) in featured.specs` — biến đầu là **giá trị**, biến sau là **khóa** (ngược với thói quen viết `(key, value)`).
- `:key="key"` là tên thuộc tính trong object (`Thương hiệu`, `Kết nối`...) — duy nhất trong một object.
- Khi đổi sản phẩm nổi bật trong `select`, bảng thông số đổi theo (ví dụ Sony có 4 dòng: Thương hiệu, Kết nối, Thời lượng pin, Bảo hành).

### Bước 4. (Tùy chọn) Hiển thị số sao bằng `v-for` dải số

Trong thẻ sản phẩm nổi bật hoặc lưới sản phẩm, có thể thay `⭐ {{ product.rating }}` bằng:

```html
<span class="text-warning">
  <span v-for="n in Math.round(product.rating)" :key="n">★</span>
</span>
<span class="text-muted">{{ product.rating }}</span>
```

### Bước 5. Kiểm tra kết quả

1. Cuộn xuống mục **Tất cả sản phẩm**: thấy đủ 12 thẻ, đủ 5 danh mục (danh mục tự lặp), responsive 1 → 2 → 3 → 4 cột theo kích thước màn hình.
2. Đếm: 2 sản phẩm "Hết hàng" (Logitech MX Master 3S, Xiaomi C400), 1 sản phẩm "Sắp hết" (ASUS VG247Q1A), 2 sản phẩm không có giá gạch ngang (Dell P2422H, CoolCold X6).
3. Đổi sản phẩm nổi bật trong `select` → bảng thông số kỹ thuật đổi theo; tắt công tắc mô tả → cả mô tả và bảng thông số ẩn.
4. **Thử thách nhỏ (làm trên lớp)**: tạm đổi `:key="product.id"` thành `:key="index"` (thêm `(product, index)`), sau đó thử xóa phần tử đầu mảng trong `products.js` và quan sát; sau đó đổi lại `:key="product.id"`.
5. Mở Console: không có cảnh báo *"Each child in a list should have a unique key"*.

> ⚠️ **Lỗi thường gặp**
> - Quên `:key` → Vue cảnh báo, hiệu năng và tính đúng đắn khi danh sách thay đổi bị ảnh hưởng.
> - Viết `v-for="(product, key) in products" :key="key"` rồi hiển thị `{{ key }}` → in ra `0, 1, 2...` (index) thay vì id; không sai cú pháp nhưng dễ nhầm. Đặt tên rõ `(product, index)`.
> - Dùng cùng biến vòng lặp trùng tên với biến ngoài (ví dụ `product` trùng tên biến khác) → biến trong `v-for` che biến ngoài.
> - Viết `v-for="(key, value) in featured.specs"` → biến đặt tên `key` lại nhận **giá trị** ("Sony"), biến tên `value` nhận **khóa** ("Thương hiệu") → hiển thị ngược. Đúng phải là `(value, key)`.
> - Đặt `v-if` cùng `v-for` trên một thẻ: `<li v-for="product in products" v-if="product.stock > 0">` → lỗi `product is not defined` khi biên dịch.
> - Dùng lại cú pháp `{{ product.price | currency }}` của Vue 2 → lỗi biên dịch; dùng `formatPrice(product.price)`.
> - Trong `:key`, không dùng chỉ số nếu danh sách sau này sẽ lọc/sắp xếp (Buổi 7 sẽ lọc và sắp xếp `products`; vì vậy luôn dùng `product.id` ngay từ bây giờ).

### ✅ Checklist cuối buổi

- [ ] 5 thẻ danh mục được sinh bằng `v-for` với `:key="category.slug"`.
- [ ] Lưới sản phẩm hiển thị đủ 12 sản phẩm từ `products`, `:key="product.id"`.
- [ ] Mỗi thẻ hiển thị đúng: ảnh, nhãn danh mục, nhãn "Mới", tên, mô tả, giá, giá cũ (nếu có), trạng thái tồn kho theo `v-if/else-if/else`, nút bị disable khi hết hàng.
- [ ] Bảng thông số kỹ thuật của sản phẩm nổi bật dùng `<template v-for="(value, key) in featured.specs" :key="key">`.
- [ ] Không còn cú pháp filter Vue 2; mọi giá tiền hiển thị qua `formatPrice`.
- [ ] Giải thích được vì sao `:key` phải là `id`/`slug` chứ không nên là `index` khi danh sách có thể thay đổi.

---

## 🧠 Tóm tắt buổi học

- `v-for="item in items"` lặp mảng; `(item, index)` lấy thêm chỉ số; `(value, key, index) in object` duyệt object; `n in 10` lặp dải số từ 1.
- `:key` phải là định danh duy nhất, ổn định (`product.id`, `category.slug`) để Vue tái sử dụng DOM đúng phần tử; tránh `index` khi danh sách sẽ thay đổi thứ tự.
- `<template v-for>` lặp nhóm phần tử, `:key` đặt trên `<template>`; không đặt `v-if` và `v-for` cùng một thẻ.
- Mảng reactive phản ứng với các phương thức thay đổi (`push`, `splice`, `sort`...) và thay thế (`filter`, `map`, `concat`...).
- Vue 3 bỏ filter `|`; gọi hàm định dạng trong nội suy thay thế.

## 📝 Bài tập về nhà

1. Thêm vào cuối trang (trước footer) một dải "Sản phẩm đang giảm giá" lọc từ `products` bằng `computed` (`oldPrice > price`), lặp bằng `v-for` với `:key="product.id"`.
2. Hiển thị danh sách 2 tài khoản demo (`sv@fpt.edu.vn`, `admin@vueshop.vn`) bằng `v-for` từ một mảng object mới trong `App.vue`? (Chỉ hiển thị email + vai trò, chưa làm đăng nhập — Buổi 11.)
3. Tìm hiểu và giải thích bằng ví dụ: vì sao không nên dùng `:key="Math.random()"` trong danh sách sản phẩm?

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Vì sao nên dùng `:key="product.id"` thay vì `:key="index"` cho lưới sản phẩm?</summary>
`:key` giúp Vue nhận diện đúng phần tử giữa các lần render. Nếu danh sách bị lọc/sắp xếp/xóa (ví dụ Buổi 7 lọc theo từ khóa), `index` gắn với "vị trí" chứ không phải sản phẩm nên Vue dễ dùng nhầm DOM/state cũ (checkbox, focus, dữ liệu tạm) cho sản phẩm khác; `product.id` luôn đi theo sản phẩm nên tái sử dụng đúng và tối ưu hơn.
</details>

<details>
<summary>2. Cú pháp đúng để lặp object `specs` và hiển thị tên + giá trị thông số là gì?</summary>
`v-for="(value, key) in featured.specs" :key="key"` — biến đầu là giá trị, biến thứ hai là tên thuộc tính. Sau đó hiển thị `{{ key }}` và `{{ value }}`. Khi dùng thẻ nhóm phải là `<template v-for="(value, key) in featured.specs" :key="key">`.
</details>

<details>
<summary>3. Vì sao không được viết `v-for` và `v-if` trên cùng một phần tử? Có 2 cách thay thế nào?</summary>
Ở Vue 3, `v-if` được xử lý trước `v-for`, nên biểu thức `v-if` không truy cập được biến vòng lặp (lỗi `product is not defined`). Cách thay thế: (1) dùng `computed` lọc danh sách trước rồi `v-for` trên danh sách đã lọc (khuyến nghị); (2) đặt `v-if` trên thẻ con bên trong `v-for` (có thể lồng trong `<template>`).
</details>

<details>
<summary>4. `v-for="n in 5"` hiển thị những giá trị nào? Muốn 5 ngôi sao đánh giá sản phẩm 4.8 làm thế nào?</summary>
Hiển thị 1, 2, 3, 4, 5. Dùng `v-for="n in Math.round(product.rating)" :key="n"` để vẽ 5 ngôi sao (làm tròn 4.8 → 5).
</details>

<details>
<summary>5. Kể tên 4 phương thức làm thay đổi mảng reactive mà Vue theo dõi được.</summary>
Một số phương thức: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse` (thay đổi trực tiếp); hoặc `filter`, `map`, `concat`, `slice` khi gán lại mảng mới. Không theo dõi được khi gán theo chỉ số `arr[0] = ...` hay `arr.length = 0`.
</details>
