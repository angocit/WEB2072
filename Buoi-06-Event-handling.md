# BUỔI 06 — EVENT HANDLING: `v-on`, EVENT MODIFIERS & KEY MODIFIERS

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 4 – Event Binding & Form Binding (Phần 1)
> **Dự án:** VueShop – Giỏ hàng hoạt động: thêm sản phẩm, tăng/giảm số lượng, xóa, xóa tất cả, mã giảm giá, tổng tiền tự động

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Gắn sự kiện bằng `v-on:tenSuKien` / viết tắt `@tenSuKien`.
- Phân biệt **method handler** và **inline statement**; truyền tham số và dùng `$event`.
- Sử dụng thành thạo event modifiers: `.stop`, `.prevent`, `.self`, `.once`, `.capture`, `.passive`.
- Sử dụng key modifiers (`@keyup.enter`, `.esc`, ...) và system/mouse modifiers.
- Xây dựng giỏ hàng trong `App.vue` với state `cart`, các hàm xử lý và `computed` tính tổng tiền.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 5) | Lưới 12 sản phẩm, danh mục, thông số kỹ thuật; các nút "Thêm vào giỏ" chưa làm gì |
| Học được hôm nay | Giỏ hàng đầy đủ trong `App.vue`: thêm, tăng, giảm, xóa, áp mã `VUESHOP10`, miễn phí ship ≥ 500.000₫, thông báo trên trang |
| Sẽ dùng ở buổi sau | Buổi 7: bộ lọc sản phẩm và form đặt hàng; Buổi 8: tách `CartItem` nhận emit; Buổi 11: chuyển logic giỏ hàng sang `stores/cart.js` |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 6.1 Lắng nghe sự kiện với `v-on`

- `v-on` lắng nghe sự kiện DOM (click, input, submit, keyup, mouseover...) và chạy biểu thức/hàm khi sự kiện xảy ra.
- Cú pháp đầy đủ `v-on:click="..."`; viết tắt bằng ký tự `@`: `@click="..."`.

```vue
<script setup>
import { ref } from 'vue'
const count = ref(0)
function say(message) {
  alert(message || 'Xin chào VueShop!')
}
</script>

<template>
  <button v-on:click="count++">Bấm {{ count }} lần</button>        <!-- inline statement -->
  <button @click="count = 0">Đặt lại</button>                      <!-- viết tắt -->
  <button @click="say('Đã thêm vào giỏ')">Thêm vào giỏ</button>    <!-- method handler -->
  <button @click="say()">Chào</button>                             <!-- gọi hàm trực tiếp -->
</template>
```

### 6.2 Method handler và inline statement

| Dạng | Ví dụ | Khi sự kiện xảy ra |
|---|---|---|
| **Method handler** (tên hàm, không có ngoặc) | `@click="say"` | Vue truyền `event` gốc vào `say(event)` |
| **Gọi hàm kèm tham số** | `@click="say('Hi')"` | Gọi `say('Hi')` ngay trong biểu thức inline |
| **Inline statement** | `@click="count++"`, `@click="feedback = ''"` | Chạy trực tiếp biểu thức JS |
| **Nhiều câu lệnh** | `@click="one($event); two()"` | Ngăn cách bằng dấu `;` (hoặc `,`) |

- Khi cần **cả tham số riêng và event gốc**, Vue cung cấp biến đặc biệt `$event`:

```vue
<button @click="addToCart(product, $event)">Thêm</button>
<a href="#products" @click="goTo('products', $event)">Xem sản phẩm</a>
```

```js
function goTo(section, event) {
  event.preventDefault()           // hoặc dùng modifier .prevent (xem dưới)
  document.querySelector(`#${section}`)?.scrollIntoView({ behavior: 'smooth' })
}
```

- Trong cú pháp inline: `@click="count++"` tương đương `@click="() => count++"`; còn `@click="say"` tương đương `@click="(event) => say(event)"`. Gọi `@click="say()"` chạy khi click, khác với `@click="say"` là truyền hàm.

> 💡 Ưu điểm của khung xử lý sự kiện Vue: hàm xử lý chạy **đồng bộ** với state, không cần tự gọi render lại; dùng `this` trong Options API hoặc biến/closures trong `<script setup>`.

### 6.3 Event modifiers

- Modifier viết sau tên sự kiện, ngăn cách bởi dấu chấm: `@click.stop`, `@submit.prevent`...
- Chúng giúp khỏi gọi `event.stopPropagation()` / `event.preventDefault()` thủ công; **hàm xử lý chỉ tập trung vào logic**.

| Modifier | Ý nghĩa | Ví dụ |
|---|---|---|
| `.stop` | Gọi `event.stopPropagation()` – chặn nổi bọt | `<button @click.stop="addToCart(p)">` trong thẻ có `@click` cha |
| `.prevent` | Gọi `event.preventDefault()` – chặn hành vi mặc định | `<form @submit.prevent="applyCoupon">`, `<a href="..." @click.prevent="...">` |
| `.self` | Chỉ chạy khi `event.target` chính là phần tử gắn sự kiện | `<div @click.self="close">` không kích hoạt khi bấm vào con |
| `.once` | Chỉ chạy tối đa 1 lần | `<button @click.once="claimGift">Nhận quà (1 lần)</button>` |
| `.capture` | Lắng nghe ở pha capture thay vì bubble | `@click.capture` |
| `.passive` | Cho trình duyệt không chờ handler khi cuộn → mượt hơn (như addEventListener `passive: true`) | `@scroll.passive="onScroll"` |

- **Có thể ghép nhiều modifier**, thứ tự **có ý nghĩa**:

```html
<!-- .prevent trước .self: luôn chặn mặc định, chỉ chạy handler khi target là chính nó -->
<a href="#cart" @click.prevent.self="selectCart">Giỏ hàng</a>

<!-- .self trước .prevent: chỉ chặn mặc định khi target là chính nó -->
<a href="#cart" @click.self.prevent="selectCart">Giỏ hàng</a>
```

- Không ghép `.passive` với `.prevent` (trình duyệt sẽ cảnh báo, `.prevent` bị bỏ qua).
- `.once` chạy 1 lần, `.capture` đổi pha nghe.
- Ngoài ra còn **mouse button modifiers**: `.left` (mặc định), `.right`, `.middle`, ví dụ `@contextmenu.prevent` để chặn menu chuột phải.

### 6.4 Key modifiers

- Lắng nghe sự kiện bàn phím và **lọc theo phím** cụ thể: `@keyup.enter`, `@keydown.esc`, `@keyup.tab`, `@keyup.delete`, `@keyup.space`, `@keyup.up`, `@keyup.down`, `@keyup.left`, `@keyup.right`...
- Mọi tên phím hợp lệ khác viết dạng **kebab-case**: `@keyup.page-down`, `@keyup.caps-lock`, `@keyup.media-play-pause`.
- Vue 3 **đã bỏ key code modifiers** kiểu `@keyup.13` (của Vue 2) — dùng tên phím thay thế.

```vue
<input v-model="couponInput" @keyup.enter="applyCoupon" @keyup.esc="couponInput = ''">
<button @click.once="claimGift">Nhận quà</button>
```

- **System modifier** kết hợp phím hệ thống: `.ctrl`, `.alt`, `.shift`, `.meta` (Cmd trên Mac, ⊞ trên Windows):

```html
<input @keyup.ctrl.enter="submit" placeholder="Ctrl + Enter để gửi">
<button @click.alt="debug">Alt + click</button>
```

- `.exact` kiểm soát **đúng tổ hợp** (không thêm phím phụ nào khác):

```html
<button @click.ctrl.exact="onlyCtrl">Chỉ khi giữ đúng Ctrl</button>
<button @click.exact="noModifier">Không giữ phím nào</button>
```

| Modifier nhóm hệ thống | Ý nghĩa |
|---|---|
| `@keyup.ctrl.enter` | Enter **và** đang giữ Ctrl |
| `@click.shift` | Click chuột trái **kèm** Shift (chuột trái là mặc định nên không cần `.left`) |
| `@click.ctrl.exact` | Giữ **đúng** Ctrl, không thêm Alt/Shift/Meta |
| `@click.exact` | Không giữ bất kỳ phím nào |

---

## 💻 PHẦN 2 — THỰC HÀNH: XÂY DỰNG GIỎ HÀNG VUESHOP

> Tiếp tục project `vue-shop` sau Buổi 5. Hôm nay ta thay khối `<script setup>` (bổ sung logic giỏ hàng), cập nhật nút thêm vào giỏ, sửa link điều hướng và thêm section giỏ hàng.

### Bước 1. Thay toàn bộ `<script setup>` trong `App.vue`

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
const isDark = ref(false)
const accentColor = ref('#2f855a')
const featuredIndex = ref(0)
const showDetail = ref(true)
const featuredOptions = [products[0], products[1], products[9], products[4]]

const featured = computed(() => products[featuredIndex.value])
const discountPercent = computed(() => {
  const p = featured.value
  return p.oldPrice > p.price ? Math.round((1 - p.price / p.oldPrice) * 100) : 0
})
const savings = computed(() => {
  const p = featured.value
  return p.oldPrice > p.price ? p.oldPrice - p.price : 0
})
const stockPercent = computed(() => Math.min(featured.value.stock * 4, 100))

// ================= GIỎ HÀNG (Buổi 6) =================
// Mỗi phần tử giỏ: { id, name, price, image, quantity, stock }
const cart = ref([])
const couponInput = ref('')
const appliedCoupon = ref('')     // mã đã áp dụng thành công ('' = chưa có)
const feedback = ref('')          // thông báo cho người dùng

// Thêm sản phẩm vào giỏ (nhận cả object sản phẩm)
function addToCart(product) {
  if (product.stock === 0) return
  const existing = cart.value.find((item) => item.id === product.id)

  if (existing) {
    if (existing.quantity < product.stock) {
      existing.quantity++                                   // sửa phần tử trong mảng reactive
    } else {
      feedback.value = `Chỉ còn tối đa ${product.stock} sản phẩm "${product.name}" trong kho.`
      return
    }
  } else {
    cart.value.push({                                       // push → View tự cập nhật
      id: product.id,
      name: product.name,
      price: product.price,
      image: product.image,
      quantity: 1,
      stock: product.stock,
    })
  }
  feedback.value = `Đã thêm "${product.name}" vào giỏ hàng.`
}

// Tăng số lượng 1 sản phẩm trong giỏ, không vượt quá tồn kho
function increase(item) {
  if (item.quantity < item.stock) {
    item.quantity++
  } else {
    feedback.value = `Số lượng tối đa cho "${item.name}" là ${item.stock}.`
  }
}

// Giảm số lượng; nếu đang là 1 thì xóa khỏi giỏ
function decrease(item) {
  if (item.quantity > 1) item.quantity--
  else removeFromCart(item.id)
}

// Xóa 1 sản phẩm: thay mảng bằng mảng mới (filter)
function removeFromCart(id) {
  cart.value = cart.value.filter((item) => item.id !== id)
  feedback.value = 'Đã xóa sản phẩm khỏi giỏ hàng.'
}

// Xóa toàn bộ giỏ (có hỏi xác nhận của trình duyệt)
function clearCart() {
  if (cart.value.length === 0) return
  const confirmed = window.confirm('Bạn có chắc muốn xóa toàn bộ giỏ hàng?')
  if (!confirmed) return
  cart.value = []
  appliedCoupon.value = ''
  couponInput.value = ''
  feedback.value = 'Đã xóa toàn bộ giỏ hàng.'
}

// Áp dụng mã giảm giá: chỉ chấp nhận VUESHOP10 (giảm 10% tạm tính)
function applyCoupon() {
  const code = couponInput.value.trim().toUpperCase()
  if (code === 'VUESHOP10') {
    appliedCoupon.value = code
    feedback.value = 'Áp dụng mã VUESHOP10 thành công: giảm 10% tạm tính.'
  } else if (code === '') {
    appliedCoupon.value = ''
    feedback.value = 'Vui lòng nhập mã giảm giá.'
  } else {
    appliedCoupon.value = ''
    feedback.value = `Mã "${couponInput.value}" không hợp lệ.`
  }
}

// ===== Các giá trị dẫn xuất của giỏ hàng =====
const itemCount = computed(() => cart.value.reduce((sum, item) => sum + item.quantity, 0))
const subtotal = computed(() => cart.value.reduce((sum, item) => sum + item.price * item.quantity, 0))
const discountAmount = computed(() =>
  appliedCoupon.value === 'VUESHOP10' ? Math.round(subtotal.value * 0.1) : 0
)
// Miễn phí giao hàng cho đơn từ 500.000₫, dưới mức đó phí 30.000₫
const shippingFee = computed(() => {
  if (subtotal.value === 0) return 0
  return subtotal.value >= 500000 ? 0 : 30000
})
const total = computed(() => subtotal.value - discountAmount.value + shippingFee.value)
</script>
```

> 💡 Đọc kỹ 3 nhóm thao tác trên mảng reactive: **thêm** (`push`), **sửa phần tử** (`existing.quantity++`), **xóa/thay** (`filter` gán lại). Đây chính là kiến thức mảng reactive của Buổi 5 được dùng thực tế.

### Bước 2. Cập nhật menu điều hướng và số lượng trên header

Trong `<nav>` header, thay nhóm link cũ bằng:

```html
<div class="d-none d-lg-flex gap-3">
  <a class="nav-link text-white-50" href="#">Trang chủ</a>
  <a class="nav-link text-white-50" href="#products">Sản phẩm</a>
  <a class="nav-link text-white-50" href="#cart">Giỏ hàng ({{ itemCount }})</a>
  <a class="nav-link text-white-50" href="#">Đăng nhập</a>
</div>
```

### Bước 3. Gắn sự kiện cho hai nút "Thêm vào giỏ hàng"

**(a) Nút trong thẻ sản phẩm nổi bật** – thêm `@click="addToCart(featured)"`:

```html
<button
  class="btn btn-primary btn-lg"
  :disabled="featured.stock === 0"
  :title="featured.stock === 0 ? 'Sản phẩm tạm hết hàng' : 'Thêm vào giỏ hàng'"
  @click="addToCart(featured)"
>
  {{ featured.stock === 0 ? 'Tạm hết hàng' : 'Thêm vào giỏ hàng' }}
</button>
```

**(b) Nút trong lưới sản phẩm** – thêm `@click="addToCart(product)"`:

```html
<button class="btn btn-sm btn-primary w-100" :disabled="product.stock === 0" @click="addToCart(product)">
  {{ product.stock === 0 ? 'Tạm hết hàng' : 'Thêm vào giỏ' }}
</button>
```

### Bước 4. Thêm section giỏ hàng

Dán section sau vào **giữa** section "DANH MỤC" và section "CAM KẾT" (vẫn nằm trong thẻ bao ngoài cùng):

```html
<!-- GIỎ HÀNG (Buổi 6) -->
<section id="cart" class="pb-5">
  <div class="container">
    <h2 class="h4 fw-bold mb-3">
      🛒 Giỏ hàng của bạn <span class="badge bg-success">{{ itemCount }}</span>
    </h2>

    <!-- Thông báo phản hồi (đóng bằng @click inline) -->
    <div v-if="feedback" class="alert alert-info d-flex justify-content-between align-items-center py-2">
      <span>{{ feedback }}</span>
      <button type="button" class="btn-close" aria-label="Đóng" @click="feedback = ''"></button>
    </div>

    <!-- Giỏ trống -->
    <div v-if="cart.length === 0" class="alert alert-secondary mb-0">
      Giỏ hàng đang trống. Hãy chọn sản phẩm ở mục
      <a href="#products" class="alert-link">Tất cả sản phẩm</a>.
    </div>

    <!-- Có sản phẩm -->
    <div v-else class="row g-4">
      <div class="col-lg-8">
        <div class="table-responsive card border-0 shadow-sm">
          <table class="table align-middle mb-0">
            <thead>
              <tr>
                <th>Sản phẩm</th>
                <th class="text-end">Đơn giá</th>
                <th class="text-center">Số lượng</th>
                <th class="text-end">Thành tiền</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in cart" :key="item.id">
                <td>
                  <div class="d-flex align-items-center gap-2">
                    <img :src="item.image" :alt="item.name" width="64" height="44" class="rounded bg-white object-fit-contain">
                    <span class="fw-semibold small">{{ item.name }}</span>
                  </div>
                </td>
                <td class="text-end">{{ formatPrice(item.price) }}</td>
                <td class="text-center text-nowrap">
                  <button class="btn btn-sm btn-outline-secondary" aria-label="Giảm" @click="decrease(item)">−</button>
                  <span class="mx-2 fw-semibold">{{ item.quantity }}</span>
                  <button
                    class="btn btn-sm btn-outline-secondary"
                    aria-label="Tăng"
                    :disabled="item.quantity >= item.stock"
                    @click="increase(item)"
                  >
                    +
                  </button>
                </td>
                <td class="text-end fw-semibold">{{ formatPrice(item.price * item.quantity) }}</td>
                <td class="text-end">
                  <button class="btn btn-sm btn-outline-danger" @click="removeFromCart(item.id)">Xóa</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <button class="btn btn-outline-danger btn-sm mt-3" @click="clearCart">Xóa toàn bộ giỏ hàng</button>
      </div>

      <div class="col-lg-4">
        <div class="card border-0 shadow-sm">
          <div class="card-body">
            <h3 class="h6 fw-bold mb-3">Tóm tắt đơn hàng</h3>

            <div class="d-flex justify-content-between mb-1">
              <span>Tạm tính</span><span>{{ formatPrice(subtotal) }}</span>
            </div>
            <div v-if="discountAmount > 0" class="d-flex justify-content-between mb-1 text-success">
              <span>Giảm giá ({{ appliedCoupon }})</span><span>−{{ formatPrice(discountAmount) }}</span>
            </div>
            <div class="d-flex justify-content-between mb-2">
              <span>Phí giao hàng</span>
              <span v-if="shippingFee === 0" class="text-success">Miễn phí</span>
              <span v-else>{{ formatPrice(shippingFee) }}</span>
            </div>

            <hr>
            <div class="d-flex justify-content-between fw-bold fs-5 mb-3">
              <span>Tổng cộng</span><span class="text-success">{{ formatPrice(total) }}</span>
            </div>

            <!-- form + .prevent: Enter trong ô nhập cũng kích hoạt submit -->
            <form @submit.prevent="applyCoupon">
              <label for="coupon" class="form-label small mb-1">Mã giảm giá (gợi ý: VUESHOP10)</label>
              <div class="input-group">
                <input
                  id="coupon"
                  v-model="couponInput"
                  type="text"
                  class="form-control"
                  placeholder="Nhập mã rồi nhấn Enter"
                  @keyup.esc="couponInput = ''"
                >
                <button class="btn btn-outline-success" type="submit">Áp dụng</button>
              </div>
            </form>

            <p class="small text-muted mt-2 mb-0">
              <span v-if="shippingFee > 0">Mua thêm {{ formatPrice(500000 - subtotal) }} để được miễn phí giao hàng.</span>
              <span v-else>Đơn hàng đã được miễn phí giao hàng 🎉</span>
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

> 🧩 Giải thích các modifier đã dùng:
> - `@submit.prevent="applyCoupon"`: chặn hành vi mặc định của form (tải lại trang), chỉ chạy `applyCoupon`. Nhấn Enter trong ô mã cũng làm form submit nên không cần gắn thêm `@keyup.enter`.
> - `@keyup.esc="couponInput = ''"`: key modifier — chỉ khi nhấn phím Esc mới xóa nội dung ô nhập.
> - `@click="feedback = ''"`: inline statement, không cần viết hàm riêng.

### Bước 5. Kiểm tra kịch bản giỏ hàng

| Thao tác | Kết quả mong đợi |
|---|---|
| Bấm "Thêm vào giỏ" ở thẻ Đế tản nhiệt CoolCold (320.000₫) | Giỏ có 1 dòng, badge trên giỏ = 1, tạm tính 320.000 ₫, phí giao hàng 30.000 ₫, tổng 350.000 ₫; thông báo "Mua thêm 180.000 ₫ để được miễn phí giao hàng." |
| Bấm "+" ở dòng Đế tản nhiệt | Số lượng 2, tạm tính 640.000 ₫ → đủ ≥ 500.000₫ nên phí giao hàng = Miễn phí, tổng 640.000 ₫ |
| Bấm "−" khi số lượng = 1 | Sản phẩm bị xóa khỏi giỏ; giỏ trống hiện thông báo |
| Thêm Sony WH-1000XM5 (còn 12) rồi bấm "+" liên tục | Đến 12 thì nút "+" bị disable; nếu cố gọi `increase` sẽ có thông báo "Số lượng tối đa..." |
| Nhập `vueshop10` trong ô mã, nhấn Enter hoặc bấm "Áp dụng" | `applyCoupon` tự `trim().toUpperCase()` → giảm 10% tạm tính, dòng "Giảm giá (VUESHOP10)" hiện ra |
| Nhập mã sai `ABC` → Áp dụng | Thông báo `Mã "ABC" không hợp lệ`, không giảm giá |
| Gõ vài ký tự trong ô mã rồi nhấn Esc | Ô nhập bị xóa trắng |
| Bấm "Xóa toàn bộ giỏ hàng" → OK | Giỏ trống, mã giảm giá bị hủy, thông báo xóa; bấm Cancel thì giỏ giữ nguyên |
| Thêm trùng một sản phẩm 2 lần | Không tạo dòng mới, chỉ tăng `quantity` của dòng cũ |

> ⚠️ **Lỗi thường gặp**
> - Viết `@click="addToCart(product)"` trên nút bị `disabled` → trình duyệt không phát sinh sự kiện nên an toàn; nhưng **không** dựa hoàn toàn vào `disabled` khi gọi hàm ở nơi khác — vẫn cần `if (product.stock === 0) return` như trong `addToCart`.
> - `@click="addToCart"` (thiếu tham số) → `product` là `MouseEvent`, `product.id` undefined. Phải gọi rõ `@click="addToCart(product)"`.
> - `@submit.prevent` đặt trên `<button>` thay vì `<form>` → không chặn được reload; modifier phải nằm trên phần tử nhận sự kiện `submit`.
> - Quên `push`/`filter` mà gán theo chỉ số (`cart.value[0].quantity = ...` vẫn ổn vì sửa thuộc tính object; nhưng `cart.value[cart.value.length] = item` thì Vue không nhận biết) → dùng `push`.
> - Trả về giỏ hàng mới từ `computed` rồi thao tác trực tiếp lên mảng đó (ví dụ `itemCount.push`) → lỗi vì computed không có setter. Mọi thao tác ghi phải thực hiện trên `cart`, `itemCount/subtotal/total` chỉ để đọc.
> - Dùng `window.confirm` rồi bỏ mặc kết quả → luôn `const confirmed = ...; if (!confirmed) return`.
> - Dùng `v-if="feedback"` mà không bao giờ reset `feedback` → thông báo cũ luôn hiện; cần nút đóng `@click="feedback = ''"` hoặc ghi đè khi thao tác mới.
> - Bấm "Giỏ hàng" trên menu khi trang chưa có section `#cart`? (thứ tự section) → đảm bảo section giỏ hàng đã thêm đúng vị trí; nếu không trình duyệt không cuộn tới.

### ✅ Checklist cuối buổi

- [ ] `cart` là `ref([])`; mỗi dòng giỏ lưu đủ `id, name, price, image, quantity, stock`.
- [ ] `addToCart(product)` xử lý đúng: hết hàng bỏ qua, sản phẩm đã có thì tăng số lượng (không vượt `stock`), chưa có thì `push`.
- [ ] Có đủ các hàm `increase`, `decrease`, `removeFromCart`, `clearCart` (có `confirm`), `applyCoupon`.
- [ ] `itemCount`, `subtotal`, `discountAmount`, `shippingFee`, `total` là `computed`; quy tắc ship: 0₫ nếu tạm tính ≥ 500.000₫, ngược lại 30.000₫ (giỏ trống = 0₫).
- [ ] Badge giỏ hàng trên header cập nhật theo `itemCount`.
- [ ] Form mã giảm giá dùng `@submit.prevent`; ô nhập dùng `@keyup.esc`; mã `VUESHOP10` giảm 10% tạm tính.
- [ ] Các nút thêm vào giỏ đều dùng `@click="addToCart(...)"` truyền đúng tham số.

---

## 🧠 Tóm tắt buổi học

- `v-on:sựKiện="biểu_thức"` hay `@sựKiện`; method handler `@click="fn"` nhận event gốc, còn `@click="fn(arg)"` hoặc inline statement cho phép truyền tham số; `$event` là event gốc.
- Event modifiers: `.stop`, `.prevent`, `.self`, `.once`, `.capture`, `.passive` — khử thao tác DOM thủ công; thứ tự ghép modifier có ý nghĩa; không ghép `.passive` với `.prevent`.
- Key modifiers: `@keyup.enter`, `@keyup.esc`...; system modifiers: `.ctrl/.alt/.shift/.meta`, `.exact`; Vue 3 bỏ key code (`@keyup.13`).
- Giỏ hàng VueShop được xây từ state `cart` (mảng reactive) + các hàm thao tác (events gọi hàm) + `computed` tính tổng tiền, phí ship, giảm giá.

## 📝 Bài tập về nhà

1. Thêm nút "Mua ngay" trên thẻ sản phẩm: `@click="addToCart(product)"` rồi cuộn tới giỏ hàng — gợi ý: truyền thêm `$event` hoặc dùng `document.querySelector('#cart')?.scrollIntoView({ behavior: 'smooth' })`.
2. Giới hạn: giỏ hàng chỉ được chứa tối đa 5 sản phẩm (tổng số lượng của tất cả các dòng, bất kể cùng loại hay khác loại) — cập nhật `addToCart` và hiển thị thông báo khi vượt quá.
3. Thêm mã giảm giá thứ hai `FREESHIP` (không giảm giá nhưng miễn phí giao hàng cho mọi đơn) — sửa `applyCoupon`, `discountAmount`, `shippingFee`; lưu ý chỉ 1 mã được áp dụng tại một thời điểm.
4. Tự tìm hiểu sự khác nhau giữa `@click="say"` và `@click="say()"` với hàm `say(message)` có tham số mặc định; viết 2 dòng giải thích.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Vì sao trên nút bên trong một thẻ có `@click` của cha phải dùng `@click.stop`?</summary>
Sự kiện click nổi bọt (bubble) từ con lên cha; nếu không chặn, bấm nút sẽ kích hoạt cả hàm của nút lẫn hàm của cha (ví dụ vừa thêm vào giỏ vừa mở chi tiết sản phẩm). `.stop` gọi `event.stopPropagation()` để dừng nổi bọt.
</details>

<details>
<summary>2. `@submit.prevent="applyCoupon"` khác gì so với gọi `event.preventDefault()` trong hàm?</summary>
Hiệu quả tương đương: đều ngăn form tải lại trang. Modifier giúp khai báo ngay tại nơi gắn sự kiện, tách ý định rõ ràng, không cần truyền `$event` vào hàm. Nếu cần làm thêm việc khác với event (đọc `event.target`, `event.key`...) thì vẫn dùng `$event` hoặc handler.
</details>

<details>
<summary>3. Vì sao không nên dùng `.passive` cùng `.prevent`?</summary>
`.passive` báo trình duyệt rằng handler sẽ không gọi `preventDefault()`, nhờ đó trình duyệt cuộn mượt không chờ JS. Nếu vẫn ghép `.prevent`, trình duyệt sẽ cảnh báo và bỏ qua lệnh chặn mặc định → kết quả không như ý.
</details>

<details>
<summary>4. Trong khối giỏ hàng, vì sao `subtotal` là `computed` chứ không phải `ref` được cộng dồn mỗi lần thêm sản phẩm?</summary>
Vì `subtotal` là giá trị dẫn xuất từ `cart`: mọi thay đổi về số lượng, giá, xóa dòng đều khiến `computed` tự tính lại, không thể lệch với dữ liệu thật. Nếu dùng `ref` cộng dồn thủ công, rất dễ quên cập nhật khi xóa/giảm số lượng gây sai tổng tiền.
</details>

<details>
<summary>5. `@keyup.enter` và phím Enter trong `<form @submit.prevent>` khác nhau thế nào?</summary>
`@keyup.enter` bắt sự kiện nhả phím Enter trên chính phần tử đó (chỉ khi phần tử được focus). Còn khi nhấn Enter trong ô nhập của form, trình duyệt tự phát sinh sự kiện `submit` của form → `@submit.prevent` xử lý mà không cần bắt phím. Dùng một trong hai là đủ cho nhu cầu "nhấn Enter để áp dụng".
</details>
