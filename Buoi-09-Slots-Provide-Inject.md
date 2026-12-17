# BUỔI 09 — SLOT (DEFAULT, NAMED, SCOPED, DYNAMIC) & PROVIDE / INJECT

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 5 – Component (Phần 2: Slots, Provide/Inject)
> **Dự án:** VueShop – `BaseModal` (modal chính sách), `ProductGrid` (lưới sản phẩm dùng scoped slot), `InfoTabs` (tab thông tin dùng slot động), toast toàn cục qua `provide/inject`

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Giải thích được **slot** là gì và vì sao cần slot (truyền nội dung/template vào component).
- Sử dụng slot mặc định (kèm nội dung dự phòng), **named slot** (`#ten`), **scoped slot** (nhận dữ liệu từ con) và **dynamic slot name** (`#[tenDong]`).
- Hiểu vấn đề "prop drilling" và giải quyết bằng `provide()` / `inject()`.
- Áp dụng vào VueShop: modal chính sách tái sử dụng, lưới sản phẩm tái sử dụng, tab thông tin, hệ thống thông báo nổi (toast) qua `provide/inject`.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 8) | `AppHeader`, `AppFooter`, `ProductCard`, `CartItem`; `feedback` là alert nằm trong section giỏ hàng |
| Học được hôm nay | `BaseModal`, `ProductGrid`, `InfoTabs`, `AppToast`; `App.vue` dùng `provide('notify', notify)`; `AppFooter` `inject('notify')`; thay alert `feedback` bằng toast nổi |
| Sẽ dùng ở buổi sau | Buổi 10: `FlashSaleBanner` (lifecycle) và gọi API; Buổi 11: `ProductGrid` dùng lại trong `ProductsView`/`HomeView`, toast vẫn là cơ chế thông báo toàn cục trong `App.vue` |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 9.1 Vì sao cần slot?

- Props chỉ truyền **dữ liệu** (object, chuỗi, số...). Nhiều khi cha muốn truyền **nội dung HTML/template** vào một vùng của con: ví dụ `BaseModal` cần nhận tiêu đề, nội dung, nút bấm tùy ý; `ProductGrid` cần cho cha tự quyết định mỗi ô hiển thị gì.
- **Slot** là các "chỗ trống" được component con đánh dấu bằng thẻ `<slot>`, cha sẽ "lấp đầy" khi sử dụng component.

```vue
<!-- components/InfoBox.vue -->
<template>
  <div class="alert alert-info">
    <slot>Nội dung mặc định nếu cha không truyền gì.</slot>
  </div>
</template>
```

```vue
<!-- Cha sử dụng -->
<InfoBox>
  <strong>VueShop</strong> miễn phí giao hàng cho đơn từ 500.000₫!
</InfoBox>
```

- Nếu cha **không truyền nội dung**, phần bên trong `<slot>...</slot>` (fallback content) được hiển thị.
- Nội dung truyền vào slot được biên dịch trong **phạm vi dữ liệu của cha** (cha dùng biến của cha bình thường).

### 9.2 Named slots – nhiều vùng nội dung trong một component

- Component con đặt tên cho từng slot: `<slot name="header">`, `<slot name="footer">`... Slot không có `name` là **default slot** (tên ngầm định `default`).
- Cha truyền nội dung vào slot có tên bằng `<template #tenSlot>` (viết tắt của `v-slot:tenSlot`); nội dung không bọc `<template>` sẽ vào default slot.

```vue
<!-- Con: BaseCard.vue -->
<template>
  <div class="card">
    <header class="card-header"><slot name="header">Tiêu đề mặc định</slot></header>
    <div class="card-body"><slot>Chưa có nội dung.</slot></div>
    <footer class="card-footer"><slot name="footer"></slot></footer>
  </div>
</template>
```

```vue
<!-- Cha -->
<BaseCard>
  <template #header>
    <h3>Thông số kỹ thuật</h3>
  </template>

  <p>Nội dung mặc định của thẻ.</p>

  <template #footer>
    <button class="btn btn-sm btn-primary">Đóng</button>
  </template>
</BaseCard>
```

- Thứ tự khai báo các `<template #...>` trong cha không quan trọng — Vue đặt đúng chỗ theo tên slot ở con.
- Nếu con không định nghĩa `<slot name="footer">` mà cha truyền `#footer` → nội dung đó không được hiển thị.

### 9.3 Scoped slots – con truyền dữ liệu ngược cho nội dung slot

- Component con có thể truyền dữ liệu của chính nó cho slot: `<slot name="item" :product="item" :index="index">`.
- Cha nhận dữ liệu đó bằng cách **destructure** trong `<template #item="{ product, index }">` → gọi là **scoped slot** (slot có phạm vi).
- Ứng dụng kinh điển: component danh sách/lưới (`ProductGrid`) lo phần lặp và bố cục, còn cha quyết định **mỗi phần tử trông như thế nào** (`ProductCard`, thẻ rút gọn trong trang quản trị...).

```vue
<!-- Con: ProductGrid.vue (rút gọn) -->
<script setup>
defineProps({ items: { type: Array, required: true } })
</script>
<template>
  <div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 g-3">
    <div v-for="(item, index) in items" :key="item.id" class="col">
      <slot name="item" :product="item" :index="index">
        <p class="mb-0">{{ item.name }}</p>   <!-- fallback -->
      </slot>
    </div>
  </div>
</template>
```

```vue
<!-- Cha: App.vue -->
<ProductGrid :items="filteredProducts">
  <template #item="{ product, index }">
    <ProductCard :product="product" @add-to-cart="addToCart" />
  </template>
</ProductGrid>
```

> 💡 Nếu cha không truyền slot `#item`, `ProductGrid` hiển thị nội dung dự phòng (fallback). Cha cũng có thể lấy cả object slot props: `<template #item="slotProps">` rồi dùng `slotProps.product`.

### 9.4 Dynamic slot names – tên slot lấy từ biến

- Tên slot sau `#` có thể là **biểu thức động**, viết trong ngoặc vuông: `#[tenBien]`.
- Thường dùng khi số lượng slot thay đổi theo dữ liệu (ví dụ mỗi tab là một slot):

```vue
<!-- Con: InfoTabs.vue -->
<slot :name="active"></slot>     <!-- active = 'shipping' | 'warranty' | 'payment' -->
```

```vue
<!-- Cha: khai báo nhiều slot động bằng v-for -->
<InfoTabs :tabs="infoTabs" :active="activeInfo" @change="activeInfo = $event">
  <template v-for="info in infoContents" :key="info.key" #[info.key]>
    <p class="mb-0">{{ info.text }}</p>
  </template>
</InfoTabs>
```

- Phía con dùng `<slot :name="active">` (không có `#`, dùng `:name`); phía cha dùng `<template #[info.key]>`.
- Nếu không có slot nào khớp, nội dung dự phòng của `<slot>` được hiển thị.

### 9.5 Provide / Inject – tránh "prop drilling"

- **Vấn đề**: component cháu ở tầng sâu cần dùng một thứ (hàm `notify`, thông tin người dùng, cấu hình...) mà component cha ở trên cùng giữ. Nếu truyền bằng props phải truyền qua từng tầng trung gian dù chúng không cần dùng — gọi là **prop drilling**.
- **Giải pháp**: component tổ tiên `provide(khoá, giáTrị)`; bất kỳ component con/cháu nào cũng `inject(khoá, giáTrịMặcĐịnh)` để lấy ra.

```js
// App.vue (tổ tiên)
import { provide } from 'vue'
const notify = (message, type = 'success') => { /* ... */ }
provide('notify', notify)        // khoá có thể là chuỗi hoặc Symbol
```

```js
// Một component con/cháu bất kỳ
import { inject } from 'vue'
const notify = inject('notify', () => {})   // tham số thứ 2 là giá trị mặc định
notify('Đã thêm vào giỏ hàng!')
```

| Tiêu chí | `provide/inject` |
|---|---|
| Hướng | Tổ tiên → hậu duệ ở **bất kỳ tầng nào** (không phụ thuộc đường dẫn render) |
| Khai báo | `provide(khoá, giá trị)` ở trên; `inject(khoá, mặc định)` ở dưới |
| Khoá | Nên dùng Symbol (`Symbol('notify')`) trong dự án lớn/ thư viện để tránh trùng tên; chuỗi tiện cho bài tập |
| Tính phản ứng | Giá trị provide là `ref`/`reactive` thì hậu duệ vẫn thấy cập nhật; provide số/chuỗi thuần thì không phản ứng |
| Phạm vi | Chỉ áp dụng cho cây con của component gọi `provide` |
| Dùng cho | Hàm tiện ích toàn cục (notify, format), cấu hình, theme, auth service... |
| Không nên dùng cho | State nghiệp vụ phức tạp của ứng dụng (giỏ hàng, danh sách đơn...) — nên tách thành module store (Buổi 11) |
| Lưu ý | Truyền **hàm** thay vì truyền giá trị `ref` để hậu duệ muốn sửa state phải gọi hàm (giữ luồng dữ liệu rõ ràng); `inject` chỉ gọi được trong `setup`/`<script setup>` hoặc lifecycle hooks, không gọi trong thân hàm thường |

> 🧩 **Slide ghi "Project/Inject"?** Đó là lỗi chính tả trên slide; tên đúng của cặp API là **provide / inject** (không có `Project`).

### 9.6 Tổng kết các kênh giao tiếp giữa component

| Kênh | Hướng | Dùng để |
|---|---|---|
| Props | Cha → Con | Truyền dữ liệu |
| Emit | Con → Cha | Báo sự kiện, gửi dữ liệu phản hồi |
| Slot | Cha → Con | Truyền nội dung/template; scoped slot cho con → cha dữ liệu để render |
| Provide / Inject | Tổ tiên → Hậu duệ | Tiện ích/cấu hình dùng chung, tránh prop drilling |
| Props + Emit (v-model) | Hai chiều | Component form tái sử dụng (đọc thêm) |

---

## 💻 PHẦN 2 — THỰC HÀNH: MODAL, SLOT ĐỘNG VÀ TOAST TOÀN CỤC

> Tiếp tục project `vue-shop` sau Buổi 8. Tạo mới 4 component (`BaseModal`, `AppToast`, `ProductGrid`, `InfoTabs`), cập nhật `AppFooter` và `App.vue`.

### Bước 1. Tạo `src/components/BaseModal.vue`

Dùng named slots + fallback + `@click.self` trên lớp nền để đóng modal khi bấm ra ngoài:

```vue
<script setup>
defineProps({
  show: { type: Boolean, default: false },
  title: { type: String, default: '' },
})
const emit = defineEmits(['close'])
</script>

<template>
  <div v-if="show" class="vs-modal-backdrop" @click.self="emit('close')">
    <div class="vs-modal card border-0 shadow-lg" role="dialog" aria-modal="true">
      <header class="card-header d-flex justify-content-between align-items-center gap-2">
        <slot name="header">
          <h3 class="h6 fw-bold mb-0">{{ title }}</h3>
        </slot>
        <button type="button" class="btn-close" aria-label="Đóng" @click="emit('close')"></button>
      </header>

      <div class="card-body">
        <slot>
          <p class="text-muted mb-0">Chưa có nội dung.</p>
        </slot>
      </div>

      <footer class="card-footer d-flex justify-content-end gap-2">
        <slot name="footer">
          <button type="button" class="btn btn-sm btn-secondary" @click="emit('close')">Đóng</button>
        </slot>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.vs-modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1050;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  background: rgba(15, 23, 42, 0.55);
}
.vs-modal {
  width: 100%;
  max-width: 560px;
  max-height: 90vh;
  overflow-y: auto;
}
</style>
```

### Bước 2. Tạo `src/components/AppToast.vue`

```vue
<script setup>
defineProps({
  toasts: { type: Array, default: () => [] },
})
const emit = defineEmits(['dismiss'])

function toastClass(type) {
  return { success: 'alert-success', warning: 'alert-warning', danger: 'alert-danger' }[type] || 'alert-info'
}
</script>

<template>
  <div class="vs-toast-stack" aria-live="polite">
    <div
      v-for="toast in toasts"
      :key="toast.id"
      class="alert shadow d-flex align-items-center justify-content-between gap-3 mb-2"
      :class="toastClass(toast.type)"
      role="status"
    >
      <span class="small">{{ toast.message }}</span>
      <button type="button" class="btn-close" aria-label="Đóng" @click="emit('dismiss', toast.id)"></button>
    </div>
  </div>
</template>

<style scoped>
.vs-toast-stack {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  z-index: 1080;
  width: min(360px, calc(100vw - 2rem));
}
</style>
```

### Bước 3. Tạo `src/components/ProductGrid.vue` (scoped slot)

```vue
<script setup>
defineProps({
  items: { type: Array, required: true },
  emptyText: { type: String, default: 'Không tìm thấy sản phẩm phù hợp.' },
})
</script>

<template>
  <div v-if="items.length === 0" class="alert alert-warning mb-0">{{ emptyText }}</div>

  <div v-else class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
    <div v-for="(item, index) in items" :key="item.id" class="col">
      <!-- Scoped slot: con truyền product + index cho nội dung của cha -->
      <slot name="item" :product="item" :index="index">
        <!-- Fallback nếu cha không truyền slot #item -->
        <div class="card h-100 border-0 shadow-sm p-3">
          <h3 class="h6 fw-semibold mb-1">{{ item.name }}</h3>
          <p class="text-muted small mb-0">{{ item.categoryName }} · #{{ index + 1 }}</p>
        </div>
      </slot>
    </div>
  </div>
</template>
```

### Bước 4. Tạo `src/components/InfoTabs.vue` (named slot động)

```vue
<script setup>
import { computed } from 'vue'

const props = defineProps({
  tabs: { type: Array, required: true },       // [{ key, label }]
  active: { type: String, required: true },    // key của tab đang mở
})
const emit = defineEmits(['change'])

const activeLabel = computed(() => props.tabs.find((tab) => tab.key === props.active)?.label ?? '')
</script>

<template>
  <div class="card border-0 shadow-sm">
    <div class="card-header bg-transparent d-flex flex-wrap gap-2">
      <button
        v-for="tab in tabs"
        :key="tab.key"
        type="button"
        class="btn btn-sm"
        :class="active === tab.key ? 'btn-primary' : 'btn-outline-secondary'"
        @click="emit('change', tab.key)"
      >
        {{ tab.label }}
      </button>
    </div>
    <div class="card-body">
      <h3 class="h6 fw-bold mb-3">{{ activeLabel }}</h3>
      <!-- Tên slot động theo prop active: shipping / warranty / payment -->
      <slot :name="active">
        <p class="text-muted mb-0">Chưa có thông tin cho mục "{{ activeLabel }}".</p>
      </slot>
    </div>
  </div>
</template>
```

### Bước 5. Cập nhật `src/components/AppFooter.vue`

Thêm nút mở modal chính sách (emit `open-policy`) và nút nhận tin dùng `inject('notify')`:

```vue
<script setup>
import { inject } from 'vue'

defineProps({
  shop: { type: Object, required: true },
})
const emit = defineEmits(['open-policy'])

// Nhận hàm notify từ App.vue qua provide — không cần truyền props qua trung gian
const notify = inject('notify', () => {})
</script>

<template>
  <footer class="mt-auto py-4 text-white" style="background: var(--vs-primary-dark)">
    <div class="container small d-flex flex-wrap justify-content-between align-items-center gap-3">
      <div>
        <p class="mb-1 fw-bold">🛍️ {{ shop.name }}</p>
        <p class="mb-1">Hotline: {{ shop.hotline }} – Email: {{ shop.email }}</p>
        <p class="mb-0">Địa chỉ: {{ shop.address }} · © {{ new Date().getFullYear() }} {{ shop.name }}</p>
      </div>
      <div class="d-flex flex-wrap gap-2">
        <button type="button" class="btn btn-sm btn-outline-light" @click="notify('Đã đăng ký nhận tin khuyến mãi VueShop!')">
          🔔 Nhận tin khuyến mãi
        </button>
        <button type="button" class="btn btn-sm btn-outline-light" @click="emit('open-policy')">
          📄 Chính sách mua hàng
        </button>
      </div>
    </div>
  </footer>
</template>
```

### Bước 6. Cập nhật `<script setup>` trong `App.vue`

**(a) Import** – sửa dòng import từ `vue` để thêm `provide`, và thêm import 5 component mới (dưới 4 import component Buổi 8):

```js
import { ref, reactive, computed, provide } from 'vue'
// ... các import cũ giữ nguyên ...
import BaseModal from './components/BaseModal.vue'
import AppToast from './components/AppToast.vue'
import ProductGrid from './components/ProductGrid.vue'
import InfoTabs from './components/InfoTabs.vue'
```

**(b) Xóa** dòng `const feedback = ref('')` (thay bằng toast).

**(c) Thêm vào cuối `<script setup>`:**

```js
// ================= TAB THÔNG TIN + SLOT ĐỘNG (Buổi 9) =================
const infoTabs = [
  { key: 'shipping', label: '🚚 Giao hàng' },
  { key: 'warranty', label: '🛡️ Bảo hành' },
  { key: 'payment', label: '💳 Thanh toán' },
]
const activeInfo = ref('shipping')
const infoContents = [
  { key: 'shipping', text: '🚚 Miễn phí giao hàng cho đơn từ 500.000₫; đơn dưới 500.000₫ phí 30.000₫. Giao trong 1–3 ngày làm việc.' },
  { key: 'warranty', text: '🛡️ Bảo hành chính hãng 12–36 tháng tùy sản phẩm. Đổi mới trong 7 ngày nếu lỗi do nhà sản xuất.' },
  { key: 'payment', text: '💳 Hỗ trợ thanh toán khi nhận hàng (COD), chuyển khoản ngân hàng và ví MoMo.' },
]

// ================= MODAL CHÍNH SÁCH + TOAST (Buổi 9) =================
const showPolicy = ref(false)
const toasts = ref([])
let toastId = 0

// Hàm thông báo dùng chung: được provide cho mọi component con/cháu
function notify(message, type = 'success') {
  const id = ++toastId
  toasts.value.push({ id, message, type })
  setTimeout(() => dismissToast(id), 3500)     // tự ẩn sau 3,5 giây
}

function dismissToast(id) {
  toasts.value = toasts.value.filter((t) => t.id !== id)
}

provide('notify', notify)     // AppFooter (và mọi hậu duệ) inject được hàm này
```

**(d) Thay các dòng `feedback.value = ...` bằng `notify(...)`** trong các hàm đã viết ở Buổi 6–7:

- `addToCart` – nhánh vượt tồn kho:

```js
notify(`Chỉ còn tối đa ${product.stock} sản phẩm "${product.name}" trong kho.`, 'warning')
return
```

- `addToCart` – cuối hàm (thêm thành công):

```js
notify(`Đã thêm "${product.name}" vào giỏ hàng.`)
```

- `increase` – nhánh vượt tồn kho:

```js
notify(`Số lượng tối đa cho "${item.name}" là ${item.stock}.`, 'warning')
```

- `removeFromCart`:

```js
notify('Đã xóa sản phẩm khỏi giỏ hàng.', 'info')
```

- `clearCart` – sau khi xóa:

```js
notify('Đã xóa toàn bộ giỏ hàng.', 'info')
```

- `submitOrder` – thêm ngay sau dòng `lastOrder.value = order`:

```js
notify(`Đặt hàng thành công! Mã đơn ${order.id}.`)
```

- Thay **toàn bộ** hàm `applyCoupon` bằng:

```js
function applyCoupon() {
  const code = couponInput.value.trim().toUpperCase()
  if (code === 'VUESHOP10') {
    appliedCoupon.value = code
    notify('Áp dụng mã VUESHOP10 thành công: giảm 10% tạm tính.')
  } else if (code === '') {
    appliedCoupon.value = ''
    notify('Vui lòng nhập mã giảm giá.', 'warning')
  } else {
    appliedCoupon.value = ''
    notify(`Mã "${couponInput.value}" không hợp lệ.`, 'danger')
  }
}
```

### Bước 7. Cập nhật `<template>` trong `App.vue`

**(a) Thêm section Thông tin hữu ích** – dán ngay sau section "SẢN PHẨM NỔI BẬT" (trước section `#products`). Chú ý `#[info.key]`: tên slot động khai báo trong `v-for`:

```html
<!-- THÔNG TIN HỮU ÍCH: InfoTabs + dynamic slot name (Buổi 9) -->
<section class="pb-5">
  <div class="container">
    <h2 class="h4 fw-bold mb-3">Thông tin hữu ích</h2>
    <InfoTabs :tabs="infoTabs" :active="activeInfo" @change="activeInfo = $event">
      <template v-for="info in infoContents" :key="info.key" #[info.key]>
        <p class="mb-0">{{ info.text }}</p>
      </template>
    </InfoTabs>
  </div>
</section>
```

**(b) Thay lưới sản phẩm bằng `ProductGrid` + scoped slot** – trong section `#products`, thay toàn bộ khối `v-if="filteredProducts.length === 0" ...` và `<div v-else class="row ..."> ... </div>` bằng:

```html
<ProductGrid
  :items="filteredProducts"
  empty-text="Không tìm thấy sản phẩm phù hợp. Hãy thử từ khóa khác hoặc bấm Xóa bộ lọc."
>
  <template #item="{ product, index }">
    <div class="h-100" :data-stt="index + 1">
      <ProductCard :product="product" :accent-color="accentColor" @add-to-cart="addToCart" />
    </div>
  </template>
</ProductGrid>
```

**(c) Xóa alert `feedback` trong section `#cart`** – xóa khối `<div v-if="feedback" class="alert alert-info ...">...</div>` (thông báo giờ hiển thị bằng toast nổi ở góc dưới bên phải).

**(d) Cập nhật `AppFooter`** – thay `<AppFooter :shop="shop" />` bằng:

```html
<AppFooter :shop="shop" @open-policy="showPolicy = true" />
```

**(e) Thêm `BaseModal` và `AppToast`** – đặt ngay **trước** thẻ đóng `</div>` cuối cùng của thẻ bao ngoài cùng (sau `AppFooter`):

```html
<!-- MODAL CHÍNH SÁCH: dùng named slots header / default / footer -->
<BaseModal :show="showPolicy" title="Chính sách mua hàng VueShop" @close="showPolicy = false">
  <template #header>
    <h3 class="h5 fw-bold mb-0">📄 Chính sách mua hàng VueShop</h3>
  </template>

  <ul class="mb-0">
    <li><strong>Giao hàng:</strong> miễn phí cho đơn từ 500.000₫, phí 30.000₫ cho đơn nhỏ hơn; giao trong 1–3 ngày làm việc.</li>
    <li><strong>Đổi trả:</strong> đổi mới trong 7 ngày đầu nếu lỗi do nhà sản xuất.</li>
    <li><strong>Bảo hành:</strong> theo tiêu chuẩn từng hãng (12–36 tháng).</li>
    <li><strong>Thanh toán:</strong> COD, chuyển khoản ngân hàng hoặc ví MoMo.</li>
  </ul>

  <template #footer>
    <button type="button" class="btn btn-outline-secondary btn-sm" @click="showPolicy = false">Đóng</button>
    <button type="button" class="btn btn-primary btn-sm" @click="showPolicy = false">Tôi đã hiểu</button>
  </template>
</BaseModal>

<!-- TOAST: nhận mảng toasts từ App.vue -->
<AppToast :toasts="toasts" @dismiss="dismissToast" />
```

### Bước 8. Kiểm tra

| Thao tác | Kết quả mong đợi |
|---|---|
| Bấm "📄 Chính sách mua hàng" ở footer | Modal hiện giữa màn hình, có tiêu đề tự viết ở `#header`, danh sách chính sách ở default slot, 2 nút ở `#footer`; bấm nút X, "Đóng", "Tôi đã hiểu" hoặc bấm vùng nền tối bên ngoài đều đóng modal |
| Bấm "🔔 Nhận tin khuyến mãi" ở footer | Toast xanh lá "Đã đăng ký nhận tin khuyến mãi VueShop!" nổi ở góc dưới phải, tự biến mất sau ~3,5 giây; bấm nút X trên toast để đóng sớm |
| Bấm "Thêm vào giỏ" | Toast xanh "Đã thêm ... vào giỏ hàng." thay cho alert cũ trong giỏ |
| Tăng số lượng vượt tồn kho (nếu gọi được) / nhập mã sai | Toast vàng (warning) hoặc đỏ (danger) tương ứng |
| Chuyển giữa 3 tab trong "Thông tin hữu ích" | Nội dung đổi theo slot động; tab đang mở có nút `btn-primary` |
| Lọc từ khóa không có kết quả (vd `iphone`) | `ProductGrid` hiển thị `emptyText` |
| Lọc còn vài sản phẩm | `ProductGrid` render `ProductCard` qua scoped slot `#item="{ product, index }"`; kiểm tra DevTools thấy thuộc tính `data-stt="1"`, `data-stt="2"`... tăng dần |
| Tạm xóa khối `<template #item>...</template>` trong `App.vue` | `ProductGrid` dùng nội dung fallback (thẻ rút gọn có tên + danh mục + số thứ tự) — **thêm lại ngay** |

> ⚠️ **Lỗi thường gặp**
> - Quên dấu `#` hoặc viết `v-slot:header` sai vị trí: `<template #header>` chỉ đặt **trực tiếp** bên trong thẻ component (`<BaseModal> <template #header> ... </template> </BaseModal>`), không bọc qua thẻ khác.
> - Đặt nhiều slot có tên cùng chỗ: nội dung không bọc `<template #...>` đều rơi vào **default slot**.
> - Ở con viết `<slot name="active">` (thiếu dấu `:`) → tên slot là chuỗi `"active"` chứ không phải giá trị biến `active` → cha truyền `#shipping`, `#warranty`... không khớp, chỉ hiện fallback. Đúng: `<slot :name="active">`.
> - Ở cha viết `#[info.key]` mà thiếu `:key="info.key"` trên `<template v-for>` → cảnh báo key của Vue.
> - Quên tham số mặc định cho `inject`: `const notify = inject('notify')` rồi gọi `notify(...)` → nếu component được dùng ở nơi không có `provide` (ví dụ test tách lẻ) sẽ lỗi `notify is not a function`. Dùng `inject('notify', () => {})` hoặc kiểm tra tồn tại.
> - Trong `App.vue` vẫn còn chỗ dùng `feedback` sau khi đã xóa khai báo → lỗi `feedback is not defined` (template biên dịch lỗi). Kiểm tra lại khối alert đã xóa chưa.
> - Trong `AppToast`, quên `:key="toast.id"` hoặc dùng `index` → khi một toast tự ẩn, nội dung các toast còn lại có thể nhảy sai nếu dùng index. Luôn dùng `id` tăng dần.
> - `setTimeout(() => dismissToast(id), 3500)`: nếu bấm X trước 3,5 giây thì toast bị xóa rồi `dismissToast` gọi lại lần nữa — `filter` không tìm thấy id nên vô hại; đây là lý do dùng `filter` theo id thay vì `splice` theo chỉ số.
> - `BaseModal` dùng `v-if="show"`: mỗi lần mở/đóng, nội dung modal (kể cả form nếu có) bị hủy và tạo lại; phù hợp modal xem chính sách. Với modal chứa form đang nhập dở nên dùng `v-show` (nhắc lại Buổi 4).
> - Quên `provide('notify', notify)` mà `AppFooter` vẫn `inject`: hàm mặc định `() => {}` chạy, bấm nút không có toast nào hiện và cũng không có lỗi — kiểm tra lại dòng `provide`.

### ✅ Checklist cuối buổi

- [ ] `BaseModal.vue`: props `show`, `title`; emit `close`; có slot `header` (fallback tiêu đề), default (fallback), `footer` (fallback nút Đóng); bấm nền đóng modal.
- [ ] `AppToast.vue`: prop `toasts`; emit `dismiss`; phân loại màu theo `type`; cố định góc dưới phải.
- [ ] `ProductGrid.vue`: props `items`, `emptyText`; scoped slot `#item` truyền `{ product, index }` + nội dung fallback; hiển thị `emptyText` khi rỗng.
- [ ] `InfoTabs.vue`: props `tabs`, `active`; emit `change`; dùng `<slot :name="active">`; cha dùng `<template v-for ... #[info.key]>`.
- [ ] `AppFooter.vue`: emit `open-policy`; `inject('notify', () => {})` và nút "Nhận tin khuyến mãi" hiện toast.
- [ ] `App.vue`: `provide('notify', notify)`; có `toasts`, `notify`, `dismissToast`, `showPolicy`; không còn `feedback`; mọi thông báo thao tác giỏ/mã giảm giá/đặt hàng đều dùng `notify`.
- [ ] `BaseModal` và `AppToast` được render ở cuối template `App.vue`.

---

## 🧠 Tóm tắt buổi học

- Slot cho phép cha truyền nội dung/template vào con; `<slot>` có thể có nội dung dự phòng.
- Named slot: con `<slot name="header">` ↔ cha `<template #header>`; default slot không cần tên.
- Scoped slot: con `<slot name="item" :product="item" :index="index">` ↔ cha `<template #item="{ product, index }">` — con giữ logic lặp, cha giữ cách hiển thị.
- Dynamic slot name: `#[tenBien]` ở cha, `:name="bien"` ở con.
- Provide/inject: tổ tiên `provide(khoá, giáTrị)`, hậu duệ `inject(khoá, mặcĐịnh)`; dùng cho tiện ích/cấu hình dùng chung (như `notify`) để tránh prop drilling.

## 📝 Bài tập về nhà

1. Thêm một nút "Xem nhanh" trong `ProductCard` phát sự kiện `quick-view`; ở `App.vue` mở `BaseModal` hiển thị nhanh ảnh, tên, giá và bảng `specs` của sản phẩm vừa bấm (dùng default slot; tận dụng lại kiến thức `v-for` object).
2. Thêm nút "In chính sách" trong slot `#footer` của modal chính sách; khi bấm gọi `window.print()` để in nội dung đang xem.
3. Đổi khoá provide/inject `'notify'` thành `Symbol('notify')` lưu trong file `src/keys.js` (export hằng số) và cập nhật `App.vue`, `AppFooter.vue` để dùng chung khoá đó. Giải thích vì sao dùng Symbol an toàn hơn chuỗi.
4. Viết 5 dòng so sánh: khi nào dùng **scoped slot** thay cho **props**? Cho ví dụ ngoài `ProductGrid`.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Slot và props khác nhau ở điểm cơ bản nào?</summary>
Props truyền **dữ liệu** (giá trị JS) từ cha xuống con để con tự render. Slot truyền **nội dung/template** (HTML, component khác...) từ cha vào vị trí con đã đánh dấu `<slot>`. Scoped slot kết hợp cả hai: con cung cấp dữ liệu cho slot, cha cung cấp cách hiển thị dựa trên dữ liệu đó.
</details>

<details>
<summary>2. Nội dung dự phòng (fallback) của slot hoạt động thế nào? Cho ví dụ trong BaseModal.</summary>
Là nội dung nằm giữa `<slot>...</slot>` ở component con; chỉ hiển thị khi cha không truyền nội dung vào slot đó. Ví dụ `BaseModal` có `<slot name="header">{{ title }}</slot>`: nếu cha không truyền `#header`, tiêu đề `title` (prop) được hiển thị; nếu cha truyền `#header` với thẻ `<h3>` riêng thì fallback bị thay thế.
</details>

<details>
<summary>3. Viết cặp code con/cha cho scoped slot `#item` trong `ProductGrid`.</summary>
Con: `<slot name="item" :product="item" :index="index">fallback</slot>` đặt trong `v-for="(item, index) in items"`.
Cha: `<ProductGrid :items="filteredProducts"><template #item="{ product, index }"><ProductCard :product="product" @add-to-cart="addToCart" /></template></ProductGrid>`.
</details>

<details>
<summary>4. Vì sao `InfoTabs` viết `<slot :name="active">` mà không viết `<slot name="active">`?</summary>
`name="active"` là chuỗi cố định `"active"` — tìm slot tên "active" ở cha (không có). `:name="active"` là `v-bind`, lấy **giá trị biến** `active` (`'shipping'`, `'warranty'`, `'payment'`) làm tên slot động; cha khai báo các slot tương ứng bằng `#[info.key]`.
</details>

<details>
<summary>5. Vì sao `AppFooter` dùng `inject('notify', () => {})` thay vì nhận `notify` qua prop từ `App.vue`?</summary>
Vì `notify` là tiện ích dùng chung ở nhiều component con/cháu (footer, có thể cả ProductCard, CartItem sau này); truyền qua props sẽ phải khai báo và chuyển tiếp qua mọi tầng trung gian (prop drilling) dù chúng không dùng. `provide/inject` cho phép hậu duệ ở bất kỳ tầng nào lấy trực tiếp. Tham số thứ hai `() => {}` là hàm rỗng mặc định để tránh lỗi nếu component được dùng ngoài cây có `provide`.
</details>
