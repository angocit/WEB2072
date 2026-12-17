# BUỔI 07 — FORM BINDING: `v-model` NÂNG CAO, `.trim`, `.number`, `.lazy` VÀ KIỂM TRA FORM

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 4 – Event Binding & Form Binding (Phần 2)
> **Dự án:** VueShop – Bộ lọc sản phẩm (từ khóa, danh mục, sắp xếp, giá tối đa, còn hàng) + form đặt hàng có kiểm tra dữ liệu

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Dùng `v-model` thành thạo với mọi loại điều khiển form: text, textarea, checkbox (đơn/nhóm), radio, select (đơn/nhiều lựa chọn).
- Sử dụng đúng modifier `.trim`, `.number`, `.lazy` và biết khi nào cần kết hợp chúng.
- Thiết kế form có nhãn, trạng thái khởi tạo, kiểm tra dữ liệu và thông báo lỗi; reset form sau khi gửi.
- Áp dụng vào VueShop: lọc/sắp xếp danh sách sản phẩm bằng `computed`; form đặt hàng tạo đơn và xóa giỏ sau khi đặt thành công.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 6) | Giỏ hàng hoạt động: thêm/tăng/giảm/xóa, mã `VUESHOP10`, tổng tiền; lưới sản phẩm hiển thị đủ 12 sản phẩm |
| Học được hôm nay | Lọc + sắp xếp sản phẩm theo từ khóa/danh mục/giá/tồn kho; form đặt hàng có kiểm tra dữ liệu, tạo đơn tạm trên client |
| Sẽ dùng ở buổi sau | Buổi 8: `CartItem` và `ProductCard` nhận dữ liệu qua props; Buổi 10: `submitOrder` gọi `axios.post('/orders')`; Buổi 11: `CheckoutView` + `OrdersView` dùng lại form này |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 7.1 `v-model` trên các điều khiển form

`v-model` tự chọn cách đồng bộ phù hợp với từng loại phần tử:

| Phần tử | Kiểu state | Cú pháp ví dụ |
|---|---|---|
| `<input type="text">` | string | `<input v-model="keyword">` |
| `<textarea>` | string | `<textarea v-model="note" rows="3"></textarea>` |
| `<input type="checkbox">` (1 ô) | boolean | `<input type="checkbox" v-model="agree">` |
| `<input type="checkbox">` (nhóm, có `value`) | array | `<input type="checkbox" value="pin" v-model="features">` |
| `<input type="radio">` (nhóm, có `value`) | giá trị của radio được chọn | `<input type="radio" value="cod" v-model="payment">` |
| `<select>` | string (hoặc number nếu `:value` số) | `<select v-model="category">` |
| `<select multiple>` | array | `<select multiple v-model="tags">` |

**Checkbox đơn và nhóm:**

```vue
<script setup>
import { ref } from 'vue'
const agree = ref(false)
const features = ref(['pin'])     // mảng khởi tạo: checkbox nào có value nằm trong mảng thì được tick
const payment = ref('cod')
</script>

<template>
  <label><input v-model="agree" type="checkbox"> Đồng ý nhận khuyến mãi</label>

  <label><input v-model="features" type="checkbox" value="pin"> Pin trâu</label>
  <label><input v-model="features" type="checkbox" value="bao-hanh"> Bảo hành dài</label>
  <label><input v-model="features" type="checkbox" value="gaming"> Hợp gaming</label>
  <p>Đang chọn: {{ features.join(', ') || 'chưa chọn gì' }}</p>

  <label><input v-model="payment" type="radio" value="cod"> COD</label>
  <label><input v-model="payment" type="radio" value="bank"> Chuyển khoản</label>
</template>
```

> ⚠️ Nhóm checkbox/radio phải dùng **cùng một biến `v-model`** và mỗi ô có `value` khác nhau. Quên `value` → checkbox nhóm sẽ chuyển thành `true/false` (boolean) thay vì mảng.

**Select và select nhiều lựa chọn:**

```vue
<script setup>
import { ref } from 'vue'
const category = ref('')          // '' → hiển thị option rỗng (placeholder)
const tags = ref([])
</script>

<template>
  <select v-model="category">
    <option value="" disabled>-- Chọn danh mục --</option>
    <option value="am-thanh">Âm thanh</option>
    <option value="man-hinh">Màn hình</option>
  </select>

  <select v-model="tags" multiple>
    <option value="new">Hàng mới</option>
    <option value="sale">Đang giảm giá</option>
    <option value="freeship">Miễn phí ship</option>
  </select>
</template>
```

- `option` có thể sinh bằng `v-for`: `<option v-for="c in categories" :key="c.slug" :value="c.slug">{{ c.name }}</option>`.
- Muốn `value` là **object hoặc số** → dùng `:value` (v-bind), ví dụ `:value="product.id"` hay `:value="0"` như Buổi 3.
- Ghi chú thực tế: với `select`, trên iOS nếu giá trị ban đầu không khớp option nào, người dùng sẽ không mở được select → luôn có option khớp giá trị khởi tạo (thường là `value="all"` hoặc option rỗng đầu tiên).

### 7.2 Modifiers của `v-model`

| Modifier | Cơ chế | Ví dụ | Kết quả |
|---|---|---|---|
| `.lazy` | Đồng bộ bằng sự kiện `change` thay vì `input` | `v-model.lazy="note"` | State chỉ đổi khi rời ô nhập/nhấn Enter (với textarea là khi blur) |
| `.number` | Tự ép kiểu sang number | `v-model.number="maxPrice"` | `"500000"` → `500000`; nếu không ép được (vd `"1.2.3"`) thì giữ chuỗi gốc; ô trống → `''` |
| `.trim` | Cắt khoảng trắng đầu/cuối | `v-model.trim="keyword"` | `"  tai nghe  "` → `"tai nghe"` |

- Có thể ghép nhiều modifier: `v-model.trim.lazy="keyword"`, `v-model.number.lazy="maxPrice"`.
- Tác dụng phụ đáng chú ý của `.number`: `type="number"` + `v-model.number` khi xóa hết ô → giá trị `''` (không phải `0`) → khi so sánh cần xử lý trường hợp rỗng (ví dụ `!maxPrice.value || p.price <= maxPrice.value`).
- `.trim` rất hữu ích cho ô tìm kiếm, email, họ tên; `.number` cho số lượng, giá, chỉ số; `.lazy` cho ghi chú/ô nhập không cần phản hồi tức thì (giảm render).

### 7.3 Form binding và kiểm tra dữ liệu (validation)

Một form tốt trong Vue gồm:

1. **State khởi tạo rõ ràng** – dùng `reactive({...})` cho form nhiều trường, `ref` cho từng trường đơn lẻ. Vì `v-model` bỏ qua `value`/`checked`/`selected` viết sẵn trong HTML, giá trị ban đầu **phải** nằm trong state.
2. **`<label for="id">`** gắn với `id` của ô nhập – tăng khả năng truy cập, bấm vào nhãn sẽ focus ô nhập.
3. **`@submit.prevent="handleSubmit"`** trên `<form>` – chặn tải lại trang; nút gửi dùng `type="submit"` để người dùng nhấn Enter trong ô nhập cũng gửi được.
4. **Kiểm tra dữ liệu**:
   - HTML5: `required`, `type="email"`, `minlength`, `pattern`... nhưng trình duyệt chỉ hiện thông báo mặc định, khó tùy biến.
   - Tự kiểm tra trong JS: nên thêm `novalidate` cho `<form>` để tắt popup mặc định của trình duyệt rồi tự hiển thị lỗi bằng tiếng Việt.
   - Lưu lỗi vào `formErrors = ref([])` và hiển thị bằng `v-for` + `v-if`.
5. **Xử lý sau khi gửi thành công**: tạo đơn, thông báo, reset form (`Object.assign(orderForm, {...giá trị mặc định})`), xóa giỏ nếu cần.

```js
function validate() {
  const errors = []
  if (!form.fullName) errors.push('Vui lòng nhập họ tên.')
  if (!/^0\d{9}$/.test(form.phone)) errors.push('Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0.')
  return errors
}

function handleSubmit() {
  errors.value = validate()
  if (errors.value.length) return
  // ... gửi dữ liệu
}
```

### 7.4 Những lỗi và lưu ý thường gặp với form

- ❌ Dùng `v-model` trên `computed` chỉ đọc (không có setter) → Vue cảnh báo *"Write operation failed: computed value is readonly"*. Hãy `v-model` vào `ref`/`reactive` gốc.
- ❌ Đặt nội dung mustache bên trong `<textarea>{{ note }}</textarea>` → không hoạt động như ý; dùng `<textarea v-model="note">` với thẻ đóng/mở (không đặt nội dung bên trong).
- ❌ Quên `type="button"` cho nút không gửi form bên trong `<form>` → mặc định `<button>` là `type="submit"` nên bấm nút phụ (ví dụ "Xóa bộ lọc") lại vô tình gửi form.
- ❌ Dùng `v-model` với `value` của checkbox/radio/option mà không gán `value` tương ứng → state nhận boolean thay vì giá trị mong đợi.
- ✅ Form lớn nên tách thành component (Buổi 8–9) hoặc view riêng `CheckoutView` (Buổi 11).
- 🧩 `v-model` trên component con (tự định nghĩa) hoạt động qua cặp prop/event — sẽ gặp khi tách component ở buổi sau.

---

## 💻 PHẦN 2 — THỰC HÀNH: BỘ LỌC SẢN PHẨM & FORM ĐẶT HÀNG

> Tiếp tục project `vue-shop` sau Buổi 6. Hôm nay: bổ sung state + `computed` vào `<script setup>`, thêm thanh lọc vào section sản phẩm, thêm form đặt hàng và nút chuyển tới form.

### Bước 1. Bổ sung logic bộ lọc vào `<script setup>` (đặt sau phần giỏ hàng)

```js
// ================= BỘ LỌC SẢN PHẨM (Buổi 7) =================
const keyword = ref('')               // v-model.trim
const selectedCategory = ref('all')   // select danh mục
const sortBy = ref('default')         // select sắp xếp
const maxPrice = ref(0)               // v-model.number.lazy
const onlyInStock = ref(false)        // checkbox đơn (boolean)

const filteredProducts = computed(() => {
  const kw = keyword.value.toLowerCase()
  // filter() luôn trả mảng mới → sort() bên dưới không làm thay đổi mảng gốc products
  const list = products.filter((p) => {
    const matchKeyword = p.name.toLowerCase().includes(kw) || p.categoryName.toLowerCase().includes(kw)
    const matchCategory = selectedCategory.value === 'all' || p.category === selectedCategory.value
    const matchPrice = !maxPrice.value || p.price <= maxPrice.value
    const matchStock = !onlyInStock.value || p.stock > 0
    return matchKeyword && matchCategory && matchPrice && matchStock
  })

  switch (sortBy.value) {
    case 'price-asc':
      return list.sort((a, b) => a.price - b.price)
    case 'price-desc':
      return list.sort((a, b) => b.price - a.price)
    case 'rating-desc':
      return list.sort((a, b) => b.rating - a.rating)
    case 'sold-desc':
      return list.sort((a, b) => b.sold - a.sold)
    default:
      return list
  }
})

function resetFilters() {
  keyword.value = ''
  selectedCategory.value = 'all'
  sortBy.value = 'default'
  maxPrice.value = 0
  onlyInStock.value = false
}
```

> 💡 `computed` lọc có **cache**: khi gõ từ khóa, chỉ `filteredProducts` tính lại; `subtotal`, `total` của giỏ hàng không bị ảnh hưởng. Đây là lý do nên lọc/sắp xếp bằng `computed` thay vì gọi hàm trong template.

### Bước 2. Bổ sung logic form đặt hàng vào `<script setup>` (đặt cuối file script)

```js
// ================= FORM ĐẶT HÀNG (Buổi 7) =================
const orderForm = reactive({
  fullName: '',
  phone: '',
  email: '',
  address: '',
  payment: 'cod',
  note: '',
  agree: false,
})
const formErrors = ref([])       // mảng thông báo lỗi kiểm tra dữ liệu
const orders = ref([])           // tạm lưu đơn trên client (Buổi 10 sẽ POST lên json-server)
const lastOrder = ref(null)      // đơn vừa đặt để hiển thị xác nhận

function validateOrder() {
  const errors = []
  if (cart.value.length === 0) errors.push('Giỏ hàng đang trống, chưa thể đặt hàng.')
  if (orderForm.fullName.length < 2) errors.push('Họ và tên phải có ít nhất 2 ký tự.')
  if (!/^0\d{9}$/.test(orderForm.phone)) errors.push('Số điện thoại phải gồm 10 chữ số và bắt đầu bằng 0.')
  if (!/^\S+@\S+\.\S+$/.test(orderForm.email)) errors.push('Email không đúng định dạng.')
  if (orderForm.address.length < 10) errors.push('Địa chỉ nhận hàng phải có ít nhất 10 ký tự.')
  if (!orderForm.agree) errors.push('Bạn cần đồng ý với chính sách mua hàng của VueShop.')
  return errors
}

function submitOrder() {
  formErrors.value = validateOrder()
  if (formErrors.value.length > 0) return

  const order = {
    id: 'VS' + Date.now(),
    createdAt: new Date().toISOString(),
    customer: {
      fullName: orderForm.fullName,
      phone: orderForm.phone,
      email: orderForm.email,
      address: orderForm.address,
    },
    items: cart.value.map((item) => ({
      id: item.id,
      name: item.name,
      price: item.price,
      quantity: item.quantity,
    })),
    payment: orderForm.payment,
    note: orderForm.note,
    subtotal: subtotal.value,
    discount: discountAmount.value,
    shippingFee: shippingFee.value,
    total: total.value,
    status: 'pending',
  }

  orders.value.unshift(order)     // thêm đơn mới lên đầu danh sách
  lastOrder.value = order

  // Reset form về giá trị ban đầu
  Object.assign(orderForm, {
    fullName: '',
    phone: '',
    email: '',
    address: '',
    payment: 'cod',
    note: '',
    agree: false,
  })

  // Xóa giỏ hàng và mã giảm giá sau khi đặt thành công
  cart.value = []
  appliedCoupon.value = ''
  couponInput.value = ''
}
```

> 🧩 Ghi chú: `id` đơn hiện tạo bằng `'VS' + Date.now()` (chuỗi thời gian) vì chưa có server; Buổi 10 khi POST lên json-server, server sẽ tự sinh `id` và ta bỏ trường này khi gửi. `customer` gom thành object lồng nhau để sau này dễ tra cứu theo userId ở Buổi 11.

### Bước 3. Thêm thanh lọc vào section sản phẩm

**(a)** Thay khối tiêu đề cũ trong `#products`:

```html
<div class="d-flex align-items-end justify-content-between mb-3">
  <div>
    <h2 class="h4 fw-bold mb-1">Tất cả sản phẩm</h2>
    <p class="text-muted mb-0">Có {{ products.length }} sản phẩm trong cửa hàng</p>
  </div>
</div>
```

bằng khối tiêu đề + thanh lọc sau:

```html
<div class="d-flex align-items-end justify-content-between mb-3">
  <div>
    <h2 class="h4 fw-bold mb-1">Tất cả sản phẩm</h2>
    <p class="text-muted mb-0">Có {{ products.length }} sản phẩm trong cửa hàng</p>
  </div>
</div>

<!-- THANH LỌC (Buổi 7) -->
<div class="card border-0 shadow-sm p-3 mb-3">
  <div class="row g-2 align-items-end">
    <div class="col-12 col-md-4">
      <label for="keyword" class="form-label small mb-1">Từ khóa</label>
      <input id="keyword" v-model.trim="keyword" type="search" class="form-control" placeholder="Ví dụ: tai nghe, màn hình...">
    </div>
    <div class="col-6 col-md-2">
      <label for="filterCategory" class="form-label small mb-1">Danh mục</label>
      <select id="filterCategory" v-model="selectedCategory" class="form-select">
        <option value="all">Tất cả danh mục</option>
        <option v-for="category in categories" :key="category.slug" :value="category.slug">{{ category.name }}</option>
      </select>
    </div>
    <div class="col-6 col-md-2">
      <label for="sortBy" class="form-label small mb-1">Sắp xếp</label>
      <select id="sortBy" v-model="sortBy" class="form-select">
        <option value="default">Mặc định</option>
        <option value="price-asc">Giá tăng dần</option>
        <option value="price-desc">Giá giảm dần</option>
        <option value="rating-desc">Đánh giá cao nhất</option>
        <option value="sold-desc">Bán chạy nhất</option>
      </select>
    </div>
    <div class="col-6 col-md-2">
      <label for="maxPrice" class="form-label small mb-1">Giá tối đa (₫)</label>
      <input id="maxPrice" v-model.number.lazy="maxPrice" type="number" min="0" step="500000" class="form-control" placeholder="Không giới hạn">
    </div>
    <div class="col-6 col-md-2">
      <div class="form-check form-switch mb-2">
        <input id="onlyInStock" v-model="onlyInStock" class="form-check-input" type="checkbox" role="switch">
        <label class="form-check-label small" for="onlyInStock">Chỉ còn hàng</label>
      </div>
      <button type="button" class="btn btn-sm btn-outline-secondary w-100" @click="resetFilters">Xóa bộ lọc</button>
    </div>
  </div>
</div>

<p class="small text-muted mb-2">
  Hiển thị <strong>{{ filteredProducts.length }}</strong> / {{ products.length }} sản phẩm
</p>
```

> 💡 Nút "Xóa bộ lọc" phải có `type="button"` (ở đây nó không nằm trong form nên không bắt buộc, nhưng tạo thói quen tốt); `@click="resetFilters"` là method handler.

**(b)** Thay phần mở lưới sản phẩm `<div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">` bằng cặp `v-if` / `v-else` dưới đây; **giữ nguyên** toàn bộ nội dung thẻ sản phẩm bên trong, chỉ đổi `v-for="product in products"` thành `v-for="product in filteredProducts"`:

```html
<div v-if="filteredProducts.length === 0" class="alert alert-warning mb-0">
  Không tìm thấy sản phẩm phù hợp. Hãy thử từ khóa khác hoặc
  <button type="button" class="btn btn-link p-0 align-baseline" @click="resetFilters">xóa bộ lọc</button>.
</div>

<div v-else class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
  <div v-for="product in filteredProducts" :key="product.id" class="col">
    <!-- ... nội dung thẻ sản phẩm giữ nguyên như Buổi 5–6 ... -->
  </div>
</div>
```

> ⚠️ Nhớ xóa dấu `>` thừa/thiếu khi thay thế: mở đầu `v-else` là một `<div class="row ...">` mới thay cho thẻ `<div class="row ...">` cũ, đóng tương ứng ở cuối danh sách.

### Bước 4. Thêm lời xác nhận đơn vừa đặt vào đầu section giỏ hàng

Ngay sau `<h2 class="h4 fw-bold mb-3">🛒 Giỏ hàng của bạn ...</h2>`, thêm:

```html
<div v-if="lastOrder && cart.length === 0" class="alert alert-success">
  🎉 Cảm ơn bạn đã đặt hàng! Mã đơn <strong>{{ lastOrder.id }}</strong> – Tổng thanh toán
  <strong>{{ formatPrice(lastOrder.total) }}</strong> ({{ lastOrder.items.length }} sản phẩm).
  Phương thức:
  <template v-if="lastOrder.payment === 'cod'">Thanh toán khi nhận hàng</template>
  <template v-else-if="lastOrder.payment === 'bank'">Chuyển khoản ngân hàng</template>
  <template v-else>Ví MoMo</template>.
  Trạng thái: <span class="badge bg-warning text-dark">Chờ xử lý</span>
</div>
```

Và trong thẻ "Tóm tắt đơn hàng" (cột phải `col-lg-4`), thêm nút chuyển tới form ngay sau đoạn `<p class="small text-muted mt-2 mb-0">...</p>`:

```html
<a href="#checkout" class="btn btn-primary w-100 mt-3">Tiến hành đặt hàng →</a>
```

### Bước 5. Thêm section form đặt hàng

Dán section sau vào **ngay sau** section `#cart` (trước section "CAM KẾT"):

```html
<!-- FORM ĐẶT HÀNG (Buổi 7) -->
<section id="checkout" class="pb-5">
  <div class="container">
    <template v-if="cart.length > 0">
      <h2 class="h4 fw-bold mb-3">📦 Thông tin đặt hàng</h2>

      <!-- Danh sách lỗi kiểm tra dữ liệu -->
      <div v-if="formErrors.length > 0" class="alert alert-danger" role="alert">
        <p class="fw-semibold mb-1">Vui lòng kiểm tra lại:</p>
        <ul class="mb-0">
          <li v-for="(error, index) in formErrors" :key="index">{{ error }}</li>
        </ul>
      </div>

      <form class="row g-3 card border-0 shadow-sm p-4" novalidate @submit.prevent="submitOrder">
        <div class="col-md-6">
          <label for="fullName" class="form-label">Họ và tên <span class="text-danger">*</span></label>
          <input id="fullName" v-model.trim="orderForm.fullName" type="text" class="form-control" placeholder="Nguyễn Văn A" required>
          <div class="form-text">Tự cắt khoảng trắng đầu/cuối nhờ <code>.trim</code>.</div>
        </div>

        <div class="col-md-6">
          <label for="phone" class="form-label">Số điện thoại <span class="text-danger">*</span></label>
          <input id="phone" v-model.trim="orderForm.phone" type="tel" class="form-control" placeholder="0901234567" required>
        </div>

        <div class="col-md-6">
          <label for="email" class="form-label">Email <span class="text-danger">*</span></label>
          <input id="email" v-model.trim="orderForm.email" type="email" class="form-control" placeholder="ban@example.com" required>
        </div>

        <div class="col-md-6">
          <label for="address" class="form-label">Địa chỉ nhận hàng <span class="text-danger">*</span></label>
          <input id="address" v-model.trim="orderForm.address" type="text" class="form-control" placeholder="Số nhà, đường, phường, quận, tỉnh/thành" required>
        </div>

        <div class="col-12">
          <span class="form-label d-block">Phương thức thanh toán</span>
          <div class="form-check form-check-inline">
            <input id="payCod" v-model="orderForm.payment" class="form-check-input" type="radio" value="cod">
            <label class="form-check-label" for="payCod">Thanh toán khi nhận hàng (COD)</label>
          </div>
          <div class="form-check form-check-inline">
            <input id="payBank" v-model="orderForm.payment" class="form-check-input" type="radio" value="bank">
            <label class="form-check-label" for="payBank">Chuyển khoản ngân hàng</label>
          </div>
          <div class="form-check form-check-inline">
            <input id="payMomo" v-model="orderForm.payment" class="form-check-input" type="radio" value="momo">
            <label class="form-check-label" for="payMomo">Ví MoMo</label>
          </div>
        </div>

        <div class="col-12">
          <label for="note" class="form-label">Ghi chú giao hàng</label>
          <textarea id="note" v-model.lazy="orderForm.note" class="form-control" rows="2" placeholder="Ví dụ: Giao giờ hành chính"></textarea>
          <div class="form-text">
            Giá trị đang đồng bộ: <strong>{{ orderForm.note || '(chưa có)' }}</strong> — chỉ cập nhật khi rời ô nhập nhờ <code>.lazy</code>.
          </div>
        </div>

        <div class="col-12">
          <div class="form-check">
            <input id="agree" v-model="orderForm.agree" class="form-check-input" type="checkbox">
            <label class="form-check-label" for="agree">Tôi đồng ý với chính sách bảo hành và đổi trả của VueShop.</label>
          </div>
        </div>

        <div class="col-12 d-flex flex-wrap align-items-center justify-content-between gap-2">
          <div class="small text-muted">
            Tổng thanh toán: <strong class="text-success fs-5">{{ formatPrice(total) }}</strong> ({{ itemCount }} sản phẩm)
          </div>
          <button type="submit" class="btn btn-primary btn-lg">Đặt hàng</button>
        </div>
      </form>
    </template>
  </div>
</section>
```

### Bước 6. Kiểm tra kịch bản

**Bộ lọc sản phẩm**

| Thao tác | Kết quả mong đợi |
|---|---|
| Gõ `tai nghe` vào Từ khóa | Còn 2 sản phẩm (Sony, HyperX); gõ có khoảng trắng đầu `  tai nghe  ` vẫn khớp nhờ `.trim` |
| Chọn danh mục "Màn hình" | 3 sản phẩm: LG, Dell, ASUS; kết hợp từ khóa `lg` → còn 1 (LG UltraGear) |
| Chọn sắp xếp "Giá tăng dần" | Sản phẩm rẻ nhất lên đầu (Đế tản nhiệt 320.000₫) |
| Nhập giá tối đa `1000000` rồi rời ô (hoặc Enter) | Chỉ còn các sản phẩm ≤ 1.000.000₫; **gõ chưa rời ô thì chưa lọc** (`.lazy`) |
| Bật "Chỉ còn hàng" | Logitech và Xiaomi C400 biến mất; kết hợp danh mục "Bàn phím & Chuột" → chỉ còn Keychron K2 |
| Tổ hợp không có kết quả (vd từ khóa `iphone`) | Hiện alert "Không tìm thấy sản phẩm phù hợp." + nút xóa bộ lọc |
| Bấm "Xóa bộ lọc" | Từ khóa rỗng, danh mục về "Tất cả danh mục", sắp xếp "Mặc định", giá tối đa rỗng, công tắc tắt, hiện lại 12 sản phẩm |

**Form đặt hàng** (giỏ phải có ít nhất 1 sản phẩm)

| Thao tác | Kết quả mong đợi |
|---|---|
| Bấm "Đặt hàng" khi form trống | Alert đỏ liệt kê đủ 5 lỗi: họ tên, SĐT, email, địa chỉ, đồng ý chính sách |
| Nhập SĐT `090123456` (9 số) | Báo lỗi số điện thoại; `0901234567` thì hợp lệ |
| Nhập email `abc` | Báo lỗi email; `abc@fpt.edu.vn` hợp lệ |
| Nhập ghi chú, quan sát dòng "Giá trị đang đồng bộ" | Chỉ đổi khi bấm ra ngoài ô (`.lazy`) |
| Điền hợp lệ, chọn "Chuyển khoản", tick đồng ý, bấm Đặt hàng | Alert xanh xác nhận: mã đơn `VS...`, tổng thanh toán, phương thức "Chuyển khoản ngân hàng", trạng thái "Chờ xử lý"; giỏ hàng trống, badge về 0, form được reset, ẩn section đặt hàng |
| Sau khi đặt hàng, thêm tạm `console.log(orders.value)` trong `submitOrder` | Console in ra mảng chứa object đơn hàng vừa tạo (đủ `customer`, `items`, `total`, `status`) |

> ⚠️ **Lỗi thường gặp**
> - Quên `.trim` hoặc gọi `keyword.value.trim()` hai lần (thừa nhưng không sai); nhớ `.trim` của `v-model` đã cắt sẵn, filter chỉ cần `toLowerCase()`.
> - Với `v-model.number.lazy="maxPrice"`: xóa trắng ô → `maxPrice` là `''`; nếu viết `p.price <= maxPrice.value` không thấy lỗi nhưng khi `maxPrice` rỗng, `''` bị ép về `0` → lọc sai (mất hết sản phẩm). Dùng `!maxPrice.value || p.price <= maxPrice.value`.
> - Quên `type="button"` cho nút "Xóa bộ lọc" khi đặt nó trong `<form>` → vô tình submit.
> - Đặt `novalidate` cho form mà không tự kiểm tra dữ liệu → không có cảnh báo nào, dữ liệu rác được lưu. `novalidate` chỉ có ý nghĩa khi đã tự validate trong `submitOrder`.
> - Dùng `v-for="(error, index) in formErrors" :key="index"` — chấp nhận được vì danh sách lỗi ngắn, chỉ thay toàn bộ mỗi lần validate; có thể dùng chính chuỗi lỗi `:key="error"`.
> - Quên reset `formErrors` sau khi submit **thành công** → hiện lại alert lỗi cũ; trong code trên mỗi lần bấm Đặt hàng, `formErrors.value = validateOrder()` được gán lại mảng mới (rỗng nếu hợp lệ) nên alert tự ẩn.
> - Đặt `lastOrder` hoặc `formErrors` mà quên khai báo trong script → lỗi "not defined" khi biên dịch template.
> - Filter dùng `.sort()` trực tiếp trên `products` (`products.sort(...)`) → làm đổi thứ tự mảng gốc; luôn sắp xếp trên mảng mới do `filter()` trả về (hoặc `[...list]`).

### ✅ Checklist cuối buổi

- [ ] Thanh lọc có đủ 5 điều khiển: từ khóa (`.trim`), danh mục (select), sắp xếp (select 4 tiêu chí), giá tối đa (`.number.lazy`), công tắc "Chỉ còn hàng".
- [ ] `filteredProducts` là `computed` lọc kết hợp cả 5 điều kiện và sắp xếp theo `sortBy`; hiển thị đúng "Hiển thị X / 12 sản phẩm".
- [ ] Có trạng thái danh sách rỗng và nút "Xóa bộ lọc"; `resetFilters()` đưa tất cả về mặc định.
- [ ] Form đặt hàng dùng `novalidate` + `@submit.prevent="submitOrder"`; đủ trường: họ tên (`.trim`), SĐT, email, địa chỉ (`.trim`), thanh toán (radio), ghi chú (`.lazy`), đồng ý (checkbox).
- [ ] `validateOrder()` trả mảng lỗi tiếng Việt; lỗi hiển thị bằng `v-for` trong alert đỏ.
- [ ] Submit hợp lệ: tạo đơn trong `orders`, hiện xác nhận `lastOrder`, reset form, xóa giỏ hàng và mã giảm giá.
- [ ] Nút "Tiến hành đặt hàng →" trên tóm tắt đơn cuộn tới `#checkout`.

---

## 🧠 Tóm tắt buổi học

- `v-model` hoạt động khác nhau theo loại điều khiển: text/textarea → string; checkbox đơn → boolean; checkbox nhóm → array (cần `value`); radio → giá trị được chọn; select → giá trị option (dùng `:value` khi cần kiểu số/object).
- Modifier: `.trim` cắt khoảng trắng, `.number` ép số (rỗng → `''`), `.lazy` đồng bộ khi rời ô (`change`); kết hợp được `v-model.trim.lazy`.
- Form chuẩn: state khởi tạo trong script, `<label for>`, `@submit.prevent`, `novalidate` + tự kiểm tra dữ liệu, hiển thị lỗi bằng `v-for`, reset form bằng `Object.assign`.
- Dữ liệu dẫn xuất từ bộ lọc/sắp xếp nên đặt trong `computed` (`filteredProducts`) để có cache và không làm đổi mảng gốc `products`.

## 📝 Bài tập về nhà

1. Thêm sắp xếp "Tên A → Z" (`localeCompare` theo `name`) vào `filteredProducts` và option tương ứng trong select.
2. Thêm bộ lọc "Chỉ sản phẩm đang giảm giá" (checkbox `onlySale`) kết hợp cùng các bộ lọc hiện có; bổ sung vào `resetFilters`.
3. Thêm trường bắt buộc `confirmEmail` (nhập lại email) vào `orderForm` và kiểm tra khớp với `email`; nếu khác thì thêm lỗi "Email nhập lại không khớp".
4. Viết 5 dòng giải thích: vì sao dùng `computed` cho `filteredProducts` tốt hơn viết một hàm `getFilteredProducts()` gọi trong template?

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Checkbox nhóm khác checkbox đơn ở điểm nào khi dùng `v-model`?</summary>
Checkbox đơn gắn với state boolean (tick = true, bỏ tick = false). Checkbox nhóm dùng chung một state là **mảng**; mỗi ô có `value`, khi tick thì `value` được thêm vào mảng, khi bỏ tick thì bị gỡ khỏi mảng. Quên thuộc tính `value` thì Vue hiểu là checkbox đơn → state có thể bị ghi đè thành boolean.
</details>

<details>
<summary>2. Vì sao ô "Giá tối đa" phải dùng `v-model.number.lazy` mà không phải `v-model` thường?</summary>
`v-model` thường trả về chuỗi (so sánh `p.price <= "1000000"` phụ thuộc ép kiểu ngầm, dễ sai với giá trị rỗng/khác định dạng) và cập nhật từng ký tự; `.number` ép về số, `.lazy` chỉ cập nhật khi rời ô/Enter để tránh lọc liên tục khi người dùng đang gõ dở con số.
</details>

<details>
<summary>3. Vì sao phải có `novalidate` trên `<form>` và nó có thay thế kiểm tra dữ liệu trong JS không?</summary>
`novalidate` tắt thông báo kiểm tra mặc định của trình duyệt (popup tiếng Anh/tiếng Việt tùy trình duyệt, khó tùy biến) để ta tự hiển thị lỗi tiếng Việt bằng `formErrors`. Nó **không** thay thế việc kiểm tra: bỏ `novalidate` đi thì trình duyệt vẫn kiểm tra các thuộc tính `required`, nhưng không kiểm tra các quy tắc riêng (regex SĐT, tick đồng ý, giỏ trống...) nên vẫn phải viết `validateOrder()`.
</details>

<details>
<summary>4. `v-model` khác gì khi dùng trên `<select>` với `:value` và `value`?</summary>
`<option value="am-thanh">` cho state giá trị chuỗi `"am-thanh"`. `<option :value="0">` hoặc `:value="product.id"` cho state đúng kiểu dữ liệu ban đầu (number, object) nhờ `v-bind`. Với `v-model.number` thì chuỗi số có thể tự ép nhưng với object thì bắt buộc dùng `:value`.
</details>

<details>
<summary>5. Sau khi `submitOrder()` thành công, vì sao phải reset `orderForm` bằng `Object.assign(orderForm, {...})` mà không gán lại `orderForm = {...}`?</summary>
`orderForm` là object `reactive`. Gán lại biến `orderForm = {...}` sẽ thay biến bằng object thường mới, mất kết nối với template (và lỗi nếu khai báo `const`). `Object.assign` ghi đè từng thuộc tính trên chính object reactive ban đầu nên các ô nhập và dữ liệu vẫn đồng bộ.
</details>
