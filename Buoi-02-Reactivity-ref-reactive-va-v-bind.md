# BUỔI 02 — REACTIVITY: `ref`, `reactive`, `computed`, NỘI SUY & `v-bind`

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 2 – Reactive – Data Binding (Phần 1)
> **Dự án:** VueShop – Tạo dữ liệu sản phẩm, khối thông tin cửa hàng, thẻ sản phẩm nổi bật

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Giải thích được **reactivity** trong Vue và luồng dữ liệu State → View → Actions.
- Phân biệt và sử dụng đúng `ref()`, `reactive()`, `computed()` trong `<script setup>`.
- Biết khi nào dùng `.value` trong script và vì sao template **không cần** `.value`.
- Dùng `v-bind` (dạng đầy đủ và viết tắt `:`) để ràng buộc thuộc tính HTML, kể cả `:alt`, `:title`, `:href`, `:disabled`.
- Tạo module dữ liệu tĩnh và hàm định dạng tiền tệ cho dự án VueShop.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 1) | Project `vue-shop` chạy được, khung trang chủ tĩnh, dữ liệu khai báo rời rạc trong `App.vue` |
| Học được hôm nay | `src/data/products.js`, `src/data/categories.js`, `src/utils/format.js`; `App.vue` dùng `ref`/`reactive`/`computed`/`v-bind` hiển thị sản phẩm nổi bật |
| Sẽ dùng ở buổi sau | Buổi 3 thêm `v-model` + class/style cho thẻ sản phẩm; Buổi 5 lặp toàn bộ 12 sản phẩm bằng `v-for`; Buổi 10 thay dữ liệu tĩnh bằng API |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 1.1 Reactivity (tính phản ứng) là gì?

- **Reactive state**: khi dữ liệu (state) thay đổi, Vue **tự động** cập nhật giao diện (view) liên quan; ngược lại view không bao giờ làm thay đổi state nếu không có hành động (actions).
- Vue theo dõi (track) những nơi đã đọc một state; khi state đó bị ghi (trigger), Vue biết chính xác thành phần nào cần render lại.
- Luồng dữ liệu một chiều trong một component:

```
   State (dữ liệu) ──► View (template) ──► Actions (hàm xử lý sự kiện)
        ▲                                          │
        └──────────────── cập nhật ────────────────┘
```

So sánh với cách viết "thủ công" không có framework:

```js
// Thủ công: mỗi lần dữ liệu đổi phải tự tìm DOM và sửa
let price = 100000
document.querySelector('#price').textContent = price
price = 200000
document.querySelector('#price').textContent = price   // phải nhớ cập nhật lại!

// Vue: chỉ đổi state, View tự cập nhật
const price = ref(100000)
// price.value = 200000 → giao diện nơi dùng {{ price }} tự đổi theo
```

### 1.2 Khai báo state: Options API và Composition API

Slide giới thiệu hai phong cách khai báo reactivity. Học phần này đi theo **Composition API + `<script setup>`** (khuyến nghị cho Vue 3), nhưng vẫn cần đọc hiểu Options API khi tra cứu tài liệu.

| Tiêu chí | Options API | Composition API (`<script setup>`) |
|---|---|---|
| Khai báo state | `data() { return { count: 0 } }` | `const count = ref(0)` |
| Khai báo hàm | `methods: { tang() { ... } }` | `function tang() { ... }` |
| Giá trị dẫn xuất | `computed: { ... }` | `const x = computed(() => ...)` |
| Truy cập trong script | `this.count` | `count.value` |
| Truy cập trong template | `{{ count }}` | `{{ count }}` |
| Gom logic theo tính năng | ❌ rải rác theo tùy chọn | ✅ cùng nằm trong `<script setup>` |
| Tái sử dụng logic | mixins | composables (dùng ở các buổi sau) |

**Ví dụ Options API (đọc tham khảo):**

```js
export default {
  data() {
    return { shopName: 'VueShop', discount: 10 }
  },
  computed: {
    finalDiscount() { return this.discount + 5 }
  },
  methods: {
    getDiscount() { return `Giảm ${this.discount}%` }
  }
}
```

**Ví dụ Composition API (dùng trong dự án):**

```vue
<script setup>
import { ref, computed } from 'vue'

const shopName = ref('VueShop')
const discount = ref(10)
const finalDiscount = computed(() => discount.value + 5)
function getDiscount() { return `Giảm ${discount.value}%` }
</script>
```

### 1.3 `ref()` – tham chiếu đến giá trị

- `ref(giá_trị_ban_đầu)` tạo một **object reactive** có thuộc tính `.value` chứa giá trị.
- Dùng cho **mọi kiểu dữ liệu**: số, chuỗi, boolean, object, mảng, `null`...
- Trong `<script>`: đọc/ghi phải qua `.value`. Trong `<template>`: Vue **tự bỏ `.value`** (unwrap).
- Gán lại cả giá trị mới (`featured.value = other`) hoạt động bình thường.

```js
import { ref } from 'vue'

const count = ref(0)             // number
const keyword = ref('')          // string
const loading = ref(false)       // boolean
const product = ref({ id: 1, name: 'Chuột' })   // object
const cart = ref([])             // array

count.value++                    // ✅ đọc/ghi trong script phải có .value
console.log(count.value)         // 1
console.log(count.value * 2)     // 2 – mọi phép tính đều qua .value
```

```vue
<template>
  <p>Đã bán: {{ count }} sản phẩm</p>      <!-- ✅ template tự unwrap -->
  <p>Tên: {{ product.name }}</p>
  <input v-model="keyword">               <!-- v-model dùng trực tiếp, không .value (học Buổi 3) -->
</template>
```

> 💡 **Lỗi kinh điển**: quên `.value` trong script → `count++` sẽ tăng object chứ không phải số, kết quả ra `[object Object]1` hoặc `NaN`. Luôn nhớ: **script có `.value`, template không `.value`**.

### 1.4 `reactive()` – object reactive

- `reactive(object)` trả về **Proxy** của object; truy cập thuộc tính **trực tiếp**, không cần `.value`.
- **Chỉ** nhận object/mảng/`Map`/`Set` — không dùng cho số, chuỗi, boolean.
- Nên gom nhiều thuộc tính liên quan thành một object (ví dụ thông tin cửa hàng, form).

```js
import { reactive } from 'vue'

const shop = reactive({
  name: 'VueShop',
  hotline: '1900 1234',
  isOpen: true
})

console.log(shop.name)       // 'VueShop' – không có .value
shop.hotline = '1900 5678'   // gán trực tiếp → template tự cập nhật

const form = reactive({ name: '', phone: '', note: '' })   // dùng cho form ở các buổi sau
```

> ⚠️ Nếu gán lại cả object (`shop = {...}`) sẽ làm mất tính reactive. Với object cần thay thế cả khối → dùng `ref`.

### 1.5 Bảng chọn nhanh: `ref` hay `reactive`?

| Tình huống | Nên dùng |
|---|---|
| Số, chuỗi, boolean (đếm, bật/tắt, từ khóa) | `ref` |
| Object/mảng có thể được **gán lại toàn bộ** (ví dụ dữ liệu tải từ API) | `ref` |
| Object cố định gồm nhiều trường thay đổi lẻ tẻ (thông tin shop, form) | `reactive` |
| Mảng giỏ hàng (thêm/xóa từng phần tử, nhưng cũng có thể thay cả mảng khi đọc localStorage) | `ref` (an toàn hơn) |
| **Quy tắc vàng của học phần** | Khi chưa chắc → chọn `ref` |

Ví dụ lỗi khi **destructure** `reactive` sẽ mất reactivity:

```js
const shop = reactive({ name: 'VueShop', hotline: '1900 1234' })
let { hotline } = shop        // ❌ hotline là bản sao, không còn reactive
// Cách đúng: dùng shop.hotline, hoặc toRefs(shop) (nâng cao)
```

### 1.6 `computed()` – giá trị dẫn xuất

- `computed(() => biểu_thức)` tạo state **chỉ đọc**, tự tính lại khi state phụ thuộc đổi, và **cache** kết quả (chỉ tính lại khi phụ thuộc thay đổi).
- Dùng cho: tổng tiền, phần trăm giảm giá, số tiền tiết kiệm, danh sách đã lọc...
- Trong script dùng `.value`, trong template dùng không `.value`.

```js
import { ref, computed } from 'vue'

const price = ref(5990000)
const oldPrice = ref(7490000)

const discountPercent = computed(() =>
  oldPrice.value > price.value
    ? Math.round((1 - price.value / oldPrice.value) * 100)
    : 0
)
const savings = computed(() => Math.max(0, oldPrice.value - price.value))

console.log(discountPercent.value)   // 20
```

| | `computed` | Hàm thường (`function`) |
|---|---|---|
| Cache | ✅ chỉ tính lại khi phụ thuộc đổi | ❌ gọi lại mỗi lần render |
| Ghi giá trị | ❌ chỉ đọc (mặc định) | — |
| Hợp lệ làm `v-model`? | ❌ | — |
| Dùng khi | cần 1 giá trị suy ra từ state | cần thực hiện hành động/dùng ở nhiều nơi không cần cache |

### 1.7 Data binding & chỉ thị (directives)

- **Data binding** là cách đưa dữ liệu từ state ra View. Có 2 cách chính:
  1. Nội suy văn bản `{{ }}` – chỉ dùng cho **nội dung** (giữa thẻ mở/đóng).
  2. Chỉ thị `v-bind` – dùng cho **thuộc tính HTML**.
- **Directive** (chỉ thị) là thuộc tính đặc biệt có tiền tố `v-`, giá trị là một biểu thức Vue. Vue cung cấp sẵn nhiều chỉ thị, và cho phép tự định nghĩa.
- Một số chỉ thị thường dùng:

| Directive | Viết tắt | Buổi | Tác dụng |
|---|---|---|---|
| `v-bind` | `:` | 2 | Ràng buộc thuộc tính |
| `v-model` | — | 3, 7 | Ràng buộc hai chiều |
| `v-if / v-else-if / v-else` | — | 4 | Render có điều kiện |
| `v-show` | — | 4 | Ẩn/hiện bằng CSS |
| `v-for` | — | 5 | Lặp danh sách |
| `v-on` | `@` | 6 | Lắng nghe sự kiện |
| `v-html`, `v-text`, `v-once` | — | đọc thêm | Nội dung HTML, chữ, render 1 lần |

### 1.8 `v-bind` – ràng buộc thuộc tính

- Cú pháp đầy đủ: `v-bind:tênThuộcTính="biểu_thức"`; viết tắt: `:tênThuộcTính="biểu_thức"` (khuyến nghị dùng viết tắt).
- Giá trị biểu thức có thể là biến, biểu thức JS, gọi hàm, toán tử ba ngôi.

```vue
<img v-bind:src="product.image" v-bind:alt="product.name">   <!-- đầy đủ -->
<img :src="product.image" :alt="product.name">               <!-- viết tắt -->

<a :href="`/products/${product.id}`">Xem chi tiết</a>
<button :disabled="product.stock === 0">Thêm vào giỏ</button>
<input :placeholder="`Tìm trong ${shop.name}...`">
<div :data-id="product.id" :title="product.description"></div>
```

- **Không** dùng `{{ }}` trong thuộc tính: `src="{{ product.image }}"` là sai — trình duyệt hiểu `{{ }}` là chữ thường, không phải biểu thức Vue.
- **Null / undefined**: nếu giá trị biểu thức là `null` hoặc `undefined`, Vue **bỏ hẳn thuộc tính** đó khỏi phần tử.
- Thuộc tính boolean (`disabled`, `checked`, `required`...): chỉ cần có mặt là `true`; `:disabled="false"` sẽ bỏ thuộc tính, `:disabled="true"` hoặc `:disabled="product.stock === 0"` sẽ thêm.
- `v-bind` không có đối số (object spread — nâng cao): `v-bind="{ id: 'sp-1', title: 'Hộp' }"`.
- Các ràng buộc đặc biệt `:class` và `:style` sẽ học ở Buổi 3.

---

## 💻 PHẦN 2 — THỰC HÀNH: DỮ LIỆU VÀ THẺ SẢN PHẨM NỔI BẬT

> Mở lại project `vue-shop` đã làm ở Buổi 1, chạy `npm run dev`. Trong buổi này ta tách dữ liệu ra thư mục `src/data/`, thêm `src/utils/format.js` và cập nhật `App.vue`.

### Bước 1. Tạo dữ liệu danh mục – `src/data/categories.js`

Tạo thư mục `src/data/` và `src/utils/` (nếu chưa có), sau đó tạo file:

```js
// src/data/categories.js
export const categories = [
  { slug: 'am-thanh', name: 'Âm thanh', icon: '🎧', description: 'Tai nghe, loa Bluetooth' },
  { slug: 'ban-phim', name: 'Bàn phím & Chuột', icon: '⌨️', description: 'Phím cơ, chuột văn phòng & gaming' },
  { slug: 'man-hinh', name: 'Màn hình', icon: '🖥️', description: 'Màn hình văn phòng, đồ họa, gaming' },
  { slug: 'phu-kien', name: 'Phụ kiện', icon: '🔌', description: 'Sạc dự phòng, cáp, đế tản nhiệt' },
  { slug: 'thong-minh', name: 'Thiết bị thông minh', icon: '⌚', description: 'Đồng hồ, camera an ninh' },
]
```

### Bước 2. Tạo dữ liệu 12 sản phẩm – `src/data/products.js`

```js
// src/data/products.js
// Mỗi sản phẩm gồm: id, name, category, categoryName, price, oldPrice (0 nếu không giảm),
// image, description, stock, rating, sold, isNew, specs (thông số kỹ thuật)
export const products = [
  {
    id: 1,
    name: 'Tai nghe chống ồn Sony WH-1000XM5',
    category: 'am-thanh',
    categoryName: 'Âm thanh',
    price: 5990000,
    oldPrice: 7490000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=Sony+WH-1000XM5',
    description: 'Tai nghe over-ear chống ồn chủ động hàng đầu, pin 30 giờ, sạc nhanh 3 phút dùng 3 giờ.',
    stock: 12,
    rating: 4.8,
    sold: 320,
    isNew: true,
    specs: { 'Thương hiệu': 'Sony', 'Kết nối': 'Bluetooth 5.2', 'Thời lượng pin': '30 giờ', 'Bảo hành': '12 tháng' },
  },
  {
    id: 2,
    name: 'Tai nghe gaming HyperX Cloud II',
    category: 'am-thanh',
    categoryName: 'Âm thanh',
    price: 1990000,
    oldPrice: 2390000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=HyperX+Cloud+II',
    description: 'Tai nghe chụp tai giả lập vòm âm 7.1, đệm tai da mềm, micro khử ồn tháo rời.',
    stock: 25,
    rating: 4.6,
    sold: 540,
    isNew: false,
    specs: { 'Thương hiệu': 'HyperX', 'Kết nối': 'USB / 3.5mm', 'Trọng lượng': '300 g', 'Bảo hành': '24 tháng' },
  },
  {
    id: 3,
    name: 'Loa Bluetooth JBL Charge 5',
    category: 'am-thanh',
    categoryName: 'Âm thanh',
    price: 2890000,
    oldPrice: 3290000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=JBL+Charge+5',
    description: 'Loa di động công suất lớn, chống nước IP67, pin 20 giờ, kiêm sạc dự phòng.',
    stock: 8,
    rating: 4.7,
    sold: 210,
    isNew: true,
    specs: { 'Thương hiệu': 'JBL', 'Công suất': '30 W', 'Chống nước': 'IP67', 'Bảo hành': '12 tháng' },
  },
  {
    id: 4,
    name: 'Bàn phím cơ Keychron K2 V2',
    category: 'ban-phim',
    categoryName: 'Bàn phím & Chuột',
    price: 2190000,
    oldPrice: 2590000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=Keychron+K2+V2',
    description: 'Bàn phím cơ compact 75%, kết nối không dây đa thiết bị, đèn nền RGB.',
    stock: 15,
    rating: 4.7,
    sold: 180,
    isNew: false,
    specs: { 'Thương hiệu': 'Keychron', 'Kết nối': 'Bluetooth / USB-C', 'Layout': '75%', 'Bảo hành': '12 tháng' },
  },
  {
    id: 5,
    name: 'Chuột không dây Logitech MX Master 3S',
    category: 'ban-phim',
    categoryName: 'Bàn phím & Chuột',
    price: 2490000,
    oldPrice: 2790000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=MX+Master+3S',
    description: 'Chuột công thái học cho dân văn phòng, cảm biến 8.000 DPI, cuộn ngang, sạc USB-C.',
    stock: 0,
    rating: 4.9,
    sold: 95,
    isNew: true,
    specs: { 'Thương hiệu': 'Logitech', 'Kết nối': 'Bluetooth / Logi Bolt', 'DPI': '8000', 'Bảo hành': '12 tháng' },
  },
  {
    id: 6,
    name: 'Màn hình LG UltraGear 27GP850 27" 2K',
    category: 'man-hinh',
    categoryName: 'Màn hình',
    price: 5490000,
    oldPrice: 6490000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=LG+27GP850',
    description: 'Màn hình gaming 27 inch QHD 165Hz, tấm nền Nano IPS, hỗ trợ G-Sync.',
    stock: 6,
    rating: 4.8,
    sold: 130,
    isNew: true,
    specs: { 'Thương hiệu': 'LG', 'Kích thước': '27 inch', 'Tần số quét': '165 Hz', 'Bảo hành': '24 tháng' },
  },
  {
    id: 7,
    name: 'Màn hình Dell P2422H 24" Full HD',
    category: 'man-hinh',
    categoryName: 'Màn hình',
    price: 3190000,
    oldPrice: 0,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=Dell+P2422H',
    description: 'Màn hình văn phòng 24 inch chân đế xoay dọc, chống chói ComfortView Plus.',
    stock: 18,
    rating: 4.5,
    sold: 260,
    isNew: false,
    specs: { 'Thương hiệu': 'Dell', 'Kích thước': '23.8 inch', 'Độ phân giải': '1920 x 1080', 'Bảo hành': '36 tháng' },
  },
  {
    id: 8,
    name: 'Màn hình ASUS TUF VG247Q1A 24" 165Hz',
    category: 'man-hinh',
    categoryName: 'Màn hình',
    price: 3690000,
    oldPrice: 4190000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=ASUS+VG247Q1A',
    description: 'Màn hình gaming 24 inch Full HD 165Hz, 1ms, tấm nền VA cho màu đen sâu.',
    stock: 3,
    rating: 4.6,
    sold: 88,
    isNew: false,
    specs: { 'Thương hiệu': 'ASUS', 'Kích thước': '23.8 inch', 'Tần số quét': '165 Hz', 'Bảo hành': '36 tháng' },
  },
  {
    id: 9,
    name: 'Sạc dự phòng Anker PowerCore 20.000mAh',
    category: 'phu-kien',
    categoryName: 'Phụ kiện',
    price: 890000,
    oldPrice: 1090000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=Anker+PowerCore',
    description: 'Sạc dự phòng dung lượng lớn, công suất 22.5W, sạc được 2 thiết bị cùng lúc.',
    stock: 40,
    rating: 4.6,
    sold: 610,
    isNew: false,
    specs: { 'Thương hiệu': 'Anker', 'Dung lượng': '20.000 mAh', 'Công suất': '22.5 W', 'Bảo hành': '18 tháng' },
  },
  {
    id: 10,
    name: 'Đế tản nhiệt laptop CoolCold X6',
    category: 'phu-kien',
    categoryName: 'Phụ kiện',
    price: 320000,
    oldPrice: 0,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=CoolCold+X6',
    description: 'Đế tản nhiệt 6 quạt, 5 mức chỉnh góc nghiêng, đèn LED dịu mắt.',
    stock: 30,
    rating: 4.3,
    sold: 150,
    isNew: false,
    specs: { 'Thương hiệu': 'CoolCold', 'Số quạt': '6 quạt', 'Kích thước hỗ trợ': 'Lên đến 17 inch', 'Bảo hành': '6 tháng' },
  },
  {
    id: 11,
    name: 'Đồng hồ thông minh Xiaomi Watch S1',
    category: 'thong-minh',
    categoryName: 'Thiết bị thông minh',
    price: 2790000,
    oldPrice: 3290000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=Xiaomi+Watch+S1',
    description: 'Đồng hồ thông minh mặt kính sapphire, đo nhịp tim – SpO2, pin dùng đến 12 ngày.',
    stock: 9,
    rating: 4.5,
    sold: 175,
    isNew: true,
    specs: { 'Thương hiệu': 'Xiaomi', 'Màn hình': 'AMOLED 1.43 inch', 'Pin': '12 ngày', 'Bảo hành': '12 tháng' },
  },
  {
    id: 12,
    name: 'Camera an ninh Xiaomi C400',
    category: 'thong-minh',
    categoryName: 'Thiết bị thông minh',
    price: 750000,
    oldPrice: 890000,
    image: 'https://placehold.co/600x400/e2f0ea/1b4d3a?text=Xiaomi+C400',
    description: 'Camera trong nhà độ phân giải 2K, xoay quét 360 độ, đàm thoại hai chiều.',
    stock: 0,
    rating: 4.4,
    sold: 230,
    isNew: false,
    specs: { 'Thương hiệu': 'Xiaomi', 'Độ phân giải': '2K', 'Kết nối': 'Wi-Fi 2.4 GHz', 'Bảo hành': '12 tháng' },
  },
]
```

> 🧩 Ảnh minh họa dùng dịch vụ `placehold.co` (ảnh giả lập): `https://placehold.co/<rộng>x<cao>/<màu nền>/<màu chữ>?text=<nội dung>`. Các dấu cách viết bằng dấu `+`. Khi triển khai thật chỉ cần thay trường `image` bằng URL ảnh sản phẩm.

### Bước 3. Hàm định dạng tiền – `src/utils/format.js`

```js
// src/utils/format.js
const vnd = new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' })

/** Định dạng số tiền theo chuẩn Việt Nam: 5990000 → "5.990.000 ₫" */
export function formatPrice(value) {
  return vnd.format(Number(value) || 0)
}
```

> 💡 `Number(value) || 0` giúp hàm không trả về `NaN ₫` khi dữ liệu lỗi hoặc chưa tải xong.

### Bước 4. Cập nhật `App.vue`: state reactive + sản phẩm nổi bật

Thay toàn bộ `src/App.vue` bằng nội dung sau (giữ header, hero, danh mục, footer của Buổi 1; thêm khối sản phẩm nổi bật dùng `v-bind`):

```vue
<script setup>
import { ref, reactive, computed } from 'vue'
import { products } from './data/products'
import { categories } from './data/categories'
import { formatPrice } from './utils/format'

// reactive: object cố định gồm nhiều trường thông tin của cửa hàng
const shop = reactive({
  name: 'VueShop',
  slogan: 'Công nghệ chính hãng – Giá tốt mỗi ngày',
  hotline: '1900 1234',
  email: 'cskh@vueshop.vn',
  address: '123 Nguyễn Văn Cừ, TP. Hồ Chí Minh',
})

// ref: giá trị đơn lẻ
const committed = ref(true)

// ref: sản phẩm nổi bật (lấy phần tử đầu tiên trong mảng 12 sản phẩm)
const featured = ref(products[0])

// computed: giá trị dẫn xuất, tự tính lại khi featured đổi
const discountPercent = computed(() => {
  const p = featured.value
  return p.oldPrice > p.price ? Math.round((1 - p.price / p.oldPrice) * 100) : 0
})
const savings = computed(() => {
  const p = featured.value
  return p.oldPrice > p.price ? p.oldPrice - p.price : 0
})
</script>

<template>
  <div class="d-flex flex-column min-vh-100">
    <!-- HEADER -->
    <header>
      <nav class="navbar navbar-expand-lg navbar-dark" style="background: var(--vs-primary-dark)">
        <div class="container">
          <a class="navbar-brand fw-bold" href="#">🛍️ {{ shop.name }}</a>
          <div class="d-none d-lg-flex gap-3">
            <a class="nav-link text-white-50" href="#">Trang chủ</a>
            <a class="nav-link text-white-50" href="#">Sản phẩm</a>
            <a class="nav-link text-white-50" href="#">Giỏ hàng</a>
            <a class="nav-link text-white-50" href="#">Đăng nhập</a>
          </div>
        </div>
      </nav>
    </header>

    <!-- HERO -->
    <section class="hero-section py-5">
      <div class="container py-4">
        <span class="badge bg-warning text-dark mb-2">Ưu đãi tháng 12</span>
        <h1 class="display-5 fw-bold">{{ shop.slogan }}</h1>
        <p class="lead mb-4">
          {{ shop.name }} – Tai nghe, bàn phím cơ, màn hình 4K và nhiều phụ kiện chính hãng.
        </p>
        <a href="#featured" class="btn btn-light btn-lg text-success fw-semibold">Mua sắm ngay</a>
      </div>
    </section>

    <!-- SẢN PHẨM NỔI BẬT -->
    <section id="featured" class="py-5">
      <div class="container">
        <div class="d-flex align-items-end justify-content-between mb-3">
          <div>
            <h2 class="h4 fw-bold mb-1">🔥 Sản phẩm nổi bật</h2>
            <p class="text-muted mb-0">Đang giảm giá mạnh nhất hôm nay</p>
          </div>
          <a href="#" class="link-success fw-semibold">Xem tất cả →</a>
        </div>

        <div class="card border-0 shadow-sm overflow-hidden">
          <div class="row g-0">
            <div class="col-md-5 bg-white">
              <img
                :src="featured.image"
                :alt="featured.name"
                :title="featured.name"
                :data-product-id="featured.id"
                class="w-100 h-100 object-fit-contain p-3"
                style="min-height: 300px"
              />
            </div>
            <div class="col-md-7">
              <div class="card-body p-4">
                <div class="d-flex flex-wrap gap-2 mb-2">
                  <span class="badge bg-success">{{ featured.categoryName }}</span>
                  <span class="badge bg-warning text-dark">{{ featured.isNew ? 'Hàng mới' : 'Hàng phổ thông' }}</span>
                  <span class="badge bg-danger">-{{ discountPercent }}%</span>
                </div>

                <h3 class="h4 fw-bold">{{ featured.name }}</h3>
                <p class="text-muted">{{ featured.description }}</p>

                <div class="d-flex flex-wrap align-items-baseline gap-3 mb-2">
                  <span class="fs-3 fw-bold text-success">{{ formatPrice(featured.price) }}</span>
                  <span class="text-muted text-decoration-line-through">{{ formatPrice(featured.oldPrice) }}</span>
                </div>
                <p class="text-danger small mb-3">
                  Tiết kiệm {{ formatPrice(savings) }} • Đã bán {{ featured.sold }} • ⭐ {{ featured.rating }}/5
                </p>

                <button
                  class="btn btn-primary btn-lg"
                  :disabled="featured.stock === 0"
                  :title="featured.stock === 0 ? 'Sản phẩm tạm hết hàng' : 'Thêm vào giỏ hàng'"
                >
                  {{ featured.stock === 0 ? 'Tạm hết hàng' : 'Thêm vào giỏ hàng' }}
                </button>
                <span class="ms-2 small text-muted">Còn {{ featured.stock }} sản phẩm</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- DANH MỤC (tĩnh, Buổi 5 sẽ dùng v-for) -->
    <section class="pb-4">
      <div class="container">
        <h2 class="h4 fw-bold mb-3">Danh mục sản phẩm</h2>
        <div class="row g-3">
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3 border-0 shadow-sm">
              <div class="fs-2">{{ categories[0].icon }}</div>{{ categories[0].name }}
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3 border-0 shadow-sm">
              <div class="fs-2">{{ categories[1].icon }}</div>{{ categories[1].name }}
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3 border-0 shadow-sm">
              <div class="fs-2">{{ categories[2].icon }}</div>{{ categories[2].name }}
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3 border-0 shadow-sm">
              <div class="fs-2">{{ categories[3].icon }}</div>{{ categories[3].name }}
            </div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3 border-0 shadow-sm">
              <div class="fs-2">{{ categories[4].icon }}</div>{{ categories[4].name }}
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CAM KẾT -->
    <section class="pb-5">
      <div class="container">
        <div class="alert alert-success d-flex align-items-center gap-2 mb-0">
          <span>✅</span>
          <span>
            {{ committed ? 'Hàng chính hãng 100% – Miễn phí giao hàng từ 500.000₫' : 'Đang cập nhật chính sách' }}
          </span>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="mt-auto py-4 text-white" style="background: var(--vs-primary-dark)">
      <div class="container small">
        <p class="mb-1 fw-bold">🛍️ {{ shop.name }}</p>
        <p class="mb-1">Hotline: {{ shop.hotline }} – Email: {{ shop.email }}</p>
        <p class="mb-0">Địa chỉ: {{ shop.address }} · © {{ new Date().getFullYear() }} {{ shop.name }}</p>
      </div>
    </footer>
  </div>
</template>
```

> 💡 Ở bước này giao diện còn "thô": với sản phẩm không giảm giá sẽ thấy `-0%` và `0 ₫` ở dòng giá cũ. Đó là dữ liệu thật đang được hiển thị trung thực — **Buổi 4** sẽ dùng `v-if` để ẩn/hiện các nhãn này cho đẹp.

### Bước 5. Kiểm tra reactivity

1. Mở http://localhost:5173, quan sát thẻ sản phẩm Sony WH-1000XM5: ảnh, giá `5.990.000 ₫`, giá cũ gạch ngang `7.490.000 ₫`, nhãn `-20%`, nút "Thêm vào giỏ hàng".
2. Thử thay đổi state để thấy Vue tự cập nhật:
   - Trong `products.js`, sửa `price: 5990000` → `4990000`, lưu file → nhãn giảm giá, giá bán và số tiền tiết kiệm tự đổi.
   - Thêm dòng `featured.value = products[4]` ngay sau khai báo `featured` trong `App.vue` → thẻ nổi bật chuyển sang chuột Logitech (hết hàng): nút bị disable, chữ trên nút đổi thành "Tạm hết hàng", tooltip đổi theo `:title`. **Xóa dòng thử nghiệm sau khi quan sát.**
3. (Tùy chọn) Xóa tạm `.value` trong `computed`, quan sát lỗi/`NaN` để ghi nhớ quy tắc `.value`.

> ⚠️ **Lỗi thường gặp**
> - Viết `:src="{{ featured.image }}"` → lỗi biên dịch template. Trong `v-bind` chỉ viết biểu thức, **không** thêm `{{ }}`.
> - Quên `import { ref, reactive, computed } from 'vue'` → `ref is not defined`.
> - Quên `export` trong file dữ liệu (`const products = [...]`) → `does not provide an export named 'products'`.
> - Trong script ghi `discountPercent` thay vì `discountPercent.value` → in ra object `ComputedRefImpl`.
> - Gán lại biến `reactive`: `shop = { ... }` → mất reactivity; dùng `shop.hotline = '...'` hoặc chuyển sang `ref`.

### ✅ Checklist cuối buổi

- [ ] Có `src/data/products.js` (12 sản phẩm, tổng cộng 5 danh mục, `oldPrice: 0` với sản phẩm không giảm giá) và `src/data/categories.js` (5 danh mục).
- [ ] Có `src/utils/format.js` xuất hàm `formatPrice`, hiển thị đúng `5.990.000 ₫`.
- [ ] `App.vue` dùng đủ ba loại state: `reactive` (shop), `ref` (committed, featured), `computed` (discountPercent, savings).
- [ ] Ảnh sản phẩm hiển thị qua `:src`, có `:alt`, `:title`, `:data-product-id`.
- [ ] Nút "Thêm vào giỏ hàng" bị vô hiệu hóa khi chọn sản phẩm hết hàng (`stock === 0`).
- [ ] Trả lời được: vì sao template không viết `.value`?

---

## 🧠 Tóm tắt buổi học

- **Reactive state** là dữ liệu mà khi thay đổi, View tự cập nhật; dữ liệu chảy một chiều State → View → Actions.
- `ref()` dùng cho mọi kiểu giá trị, truy cập qua `.value` trong script, không `.value` trong template; `reactive()` dùng cho object (không `.value`, không gán lại cả object).
- `computed()` tạo giá trị dẫn xuất có cache, chỉ đọc.
- `v-bind:attr="biểu_thức"` (viết tắt `:attr`) ràng buộc thuộc tính HTML; không dùng `{{ }}` trong thuộc tính; `null/undefined` sẽ xóa thuộc tính; thuộc tính boolean chỉ cần đúng/sai bằng biểu thức.

## 📝 Bài tập về nhà

1. Thêm 1 sản phẩm thứ 13 vào `products.js` (đủ các trường như sản phẩm mẫu), đặt làm sản phẩm nổi bật và kiểm tra hiển thị giá, giảm giá.
2. Tạo thêm `src/data/banners.js` gồm 3 banner khuyến mãi (tiêu đề, mô tả, ảnh `placehold.co`), dùng `ref` để chọn 1 banner hiển thị trong hero thay cho nội dung tĩnh hiện tại.
3. Giải thích sự khác nhau giữa `const a = ref({x: 1})` và `const b = reactive({x: 1})`: viết 3 dòng code minh họa cách cập nhật `x` và cách in `x` trong template.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Trong script, vì sao phải viết `featured.value.name` còn template chỉ viết `featured.name`?</summary>
`featured = ref(...)` trả về object có `.value` chứa giá trị thật; trong JS phải đọc qua `.value`. Khi biên dịch template, Vue tự động "unwrap" ref nên viết `featured.name` là đủ (nếu viết `.value` trong template vẫn chạy nhưng không cần thiết).
</details>

<details>
<summary>2. Vì sao không nên dùng `reactive()` cho một biến đếm `count`?</summary>
Vì `reactive()` chỉ nhận object/mảng; truyền số vào sẽ bị cảnh báo và không reactive. Với giá trị nguyên thủy như số, chuỗi, boolean phải dùng `ref()`.
</details>

<details>
<summary>3. `computed` khác `function` ở điểm nào? Cho ví dụ trong VueShop.</summary>
`computed` có cache: chỉ tính lại khi state phụ thuộc thay đổi, thích hợp cho giá trị dẫn xuất như `discountPercent`, `savings`, tổng tiền giỏ hàng. Hàm thường không cache, chạy lại mỗi lần render hoặc mỗi lần được gọi; dùng khi cần thực hiện hành động (ví dụ `formatPrice` gọi để định dạng).
</details>

<details>
<summary>4. `:disabled="featured.stock === 0"` khác `disabled="featured.stock === 0"` thế nào?</summary>
Có dấu hai chấm là `v-bind`: Vue tính biểu thức JavaScript và bật/tắt thuộc tính `disabled` theo giá trị boolean. Không có dấu hai chấm: trình duyệt nhận chuỗi tĩnh `"featured.stock === 0"` và luôn hiểu là có thuộc tính (nút luôn bị disable).
</details>

<details>
<summary>5. Khi nào một thuộc tính được `v-bind` bị xóa khỏi phần tử HTML?</summary>
Khi giá trị biểu thức là `null` hoặc `undefined` (ví dụ `:title="product.description"` với `description` chưa có) — Vue bỏ thuộc tính thay vì in chữ "null"/"undefined". Với thuộc tính boolean, `false` cũng làm thuộc tính bị bỏ.
</details>
