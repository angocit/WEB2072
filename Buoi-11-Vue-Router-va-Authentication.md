# BUỔI 11 — VUE ROUTER & AUTHENTICATION: CHIA VUESHOP THÀNH 8 TRANG

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 7 – Vue Router & Authenticate
> **Dự án:** VueShop – Tách `App.vue` thành 8 view, tạo router + navigation guard; chuyển giỏ hàng sang `stores/cart.js`, đăng nhập/lưu phiên sang `stores/auth.js`; thêm trang Đăng nhập, Giỏ hàng, Đặt hàng (bảo vệ), Đơn hàng của tôi (bảo vệ), 404

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Giải thích được SPA, client-side routing và lợi ích của Vue Router.
- Cấu hình router với `createRouter`, `createWebHistory`, route tĩnh/động (param), route có tên, `props: true`, route lazy-load và route bắt mọi đường dẫn (404).
- Dùng `<RouterView>`, `<RouterLink>`, `useRouter()`, `useRoute()` để điều hướng bằng khai báo và bằng code.
- Viết **navigation guard** `beforeEach` kết hợp `meta.requiresAuth` để bảo vệ trang; dùng `afterEach` đổi tiêu đề tab.
- Xây dựng luồng **đăng nhập – lưu phiên – đăng xuất**: kiểm tra người dùng qua API, lưu token/user vào `localStorage`, chuyển hướng về trang yêu cầu trước đó (`redirect` query).
- Tách state dùng chung bằng module store (`useCart`, `useAuth`) với Composition API.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 10) | Một trang duy nhất trong `App.vue` tải dữ liệu từ json-server, giỏ hàng + form đặt hàng + toast + modal chạy tốt; chưa có trang đăng nhập, đơn hàng |
| Học được hôm nay | 8 view trong `src/views/`, `router/index.js`, `stores/cart.js` (lưu `localStorage`), `stores/auth.js`; header dùng `RouterLink`, hiển thị người dùng và nút đăng xuất; đặt hàng gắn `userId`, xem được đơn của mình |
| Sẽ dùng ở buổi sau | Buổi 12: build production, cấu hình `_redirects` cho SPA fallback (do dùng `createWebHistory`), deploy Netlify; giới thiệu Nuxt |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 11.1 SPA và client-side routing

- **SPA (Single Page Application)**: trình duyệt chỉ tải **một file HTML duy nhất**; khi người dùng chuyển "trang", JavaScript đổi component hiển thị mà **không tải lại toàn bộ trang** → nhanh, mượt, giữ được trạng thái (ví dụ giỏ hàng, nhạc đang phát...).
- **Client-side routing**: dùng History API của trình duyệt (`pushState`) để đổi URL (`/products`, `/cart`...) mà không gửi request mới lên server; một thư viện router lắng nghe URL và render component tương ứng.
- **Vue Router** là router chính thức của Vue: hỗ trợ route động, lồng nhau, guard, lazy-loading, alias, query, chuyển hướng...

| Cách điều hướng truyền thống (multi-page) | Vue Router (SPA) |
|---|---|
| `<a href="/products">` → trình duyệt tải trang mới từ server | `<RouterLink to="/products">` → đổi URL + render component, không reload |
| Server phải có từng file/route | Server chỉ trả `index.html`; JS lo phần còn lại |
| Mất state khi chuyển trang | State trong store/module được giữ nguyên |

### 11.2 Cài đặt và cấu trúc router

```bash
npm i vue-router@4
```

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),  // dùng History API, URL sạch (không #)
  routes: [
    { path: '/', name: 'home', component: HomeView },
    { path: '/products', name: 'products', component: () => import('../views/ProductsView.vue') },
    { path: '/:pathMatch(.*)*', name: 'not-found', component: () => import('../views/NotFoundView.vue') },
  ],
})

export default router
```

```js
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

Trong component:

```vue
<template>
  <nav>
    <RouterLink to="/">Trang chủ</RouterLink>
    <RouterLink :to="{ name: 'products' }">Sản phẩm</RouterLink>
  </nav>

  <!-- Nơi Vue Router chèn component khớp route hiện tại -->
  <RouterView />
</template>
```

- `<RouterView />` là "chỗ trống" hiển thị component của route hiện tại.
- `<RouterLink to="...">` hiển thị thẻ `<a>` nhưng **chặn reload**, chỉ đổi route. Dùng thay cho `<a href="#products">` của các buổi trước.
- Khi route khớp, RouterLink tự thêm class: `router-link-active` (khớp tiền tố) và `router-link-exact-active` (khớp chính xác); có thể tự đặt tên class khác bằng thuộc tính `active-class` / `exact-active-class`.

> ⚠️ **Sửa lỗi slide:** ví dụ trong Slide 7 dùng `createMemoryHistory()` — loại history này chỉ lưu trong bộ nhớ, **không đổi URL trên trình duyệt** nên chỉ dùng cho test/SSR. Ứng dụng thật dùng **`createWebHistory()`**. Ngoài ra `vue` (không phải `vue-router`) mới cung cấp `createApp`; slide có chỗ ghi `createApp` từ `vue-router` là chưa chính xác.

### 11.3 Cấu hình route: động, tên, props, lồng nhau, lazy-load

| Kiểu khai báo | Cú pháp | Ghi chú |
|---|---|---|
| Route tĩnh | `{ path: '/products', name: 'products', component: ProductsView }` | — |
| Route động (param) | `{ path: '/products/:id', name: 'product-detail', component: ProductDetailView, props: true }` | `:id` là tham số trên URL; `props: true` truyền param thành prop của component |
| Route có query | `/products?category=man-hinh` | Không khai báo trong `path`; đọc bằng `route.query.category` |
| Lồng nhau | `{ path: '/account', component: AccountLayout, children: [{ path: 'orders', component: OrdersView }] }` | Con render trong `<RouterView>` của cha; URL `/account/orders` |
| Chuyển hướng | `{ path: '/shop', redirect: '/' }` | Đổi URL cũ sang URL mới |
| Alias | `{ path: '/products', alias: '/san-pham', component: ... }` | Nhiều URL cùng một route |
| Bắt tất cả (404) | `{ path: '/:pathMatch(.*)*', name: 'not-found', component: NotFoundView }` | Đặt **cuối cùng** |
| Lazy-load | `component: () => import('../views/ProductsView.vue')` | Chỉ tải mã khi vào route → bundle ban đầu nhỏ hơn |

**Sử dụng route trong component:**

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()          // thông tin route HIỆN TẠI (reactive object)
// route.params.id  – param động (luôn là string nếu không cấu hình)
// route.query      – query string (?keyword=abc)
// route.meta       – dữ liệu meta khai báo trong route
// route.fullPath   – đường dẫn đầy đủ kèm query
</script>
```

```js
import { useRouter } from 'vue-router'
const router = useRouter()        // đối tượng điều hướng
router.push('/products')                       // thêm vào lịch sử
router.push({ name: 'product-detail', params: { id: 3 } })
router.replace({ name: 'home' })               // thay thế trang hiện tại (không thêm lịch sử)
router.back() / router.go(-1)                  // quay lại trang trước
```

> 💡 Phân biệt: `useRouter()` trả về **bộ điều hướng** (để `push/replace`), `useRoute()` trả về **trạng thái route hiện tại** (để đọc `params/query/meta`). Khi dùng `props: true`, component nhận `id` qua `defineProps({ id: { type: String, required: true } })` — gọn cho việc hiển thị.

**History mode và deploy:** `createWebHistory()` tạo URL đẹp (`/products`) nhưng khi người dùng **F5** ở `/products`, trình duyệt yêu cầu server một file `/products` — nếu server tĩnh không có file đó sẽ báo 404. Cần cấu hình server trả về `index.html` cho mọi đường dẫn (SPA fallback) — với Netlify là file `public/_redirects` ở Buổi 12.

### 11.4 Navigation guards – bảo vệ route

- **Navigation guard** là hàm được gọi trước (hoặc sau) khi quá trình chuyển route diễn ra, dùng để kiểm tra điều kiện: đã đăng nhập chưa, có quyền không, dữ liệu đã tải chưa...

```js
// Global guard: chạy trước MỌI chuyển route
router.beforeEach((to, from) => {
  const { isAuthenticated } = useAuth()

  // to: route sắp đi tới; from: route hiện tại
  if (to.meta.requiresAuth && !isAuthenticated.value) {
    // trả về vị trí route mới → chuyển hướng sang trang đăng nhập, nhớ đường dẫn cũ
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

- Giá trị trả về của `beforeEach`:
  - `true` / `undefined`: cho phép đi tiếp.
  - `false`: hủy việc chuyển route.
  - Một **route location** (chuỗi path hoặc object `{ name, params, query }`): chuyển hướng sang đó.
- Guard chỉ nên kiểm tra thông tin nhanh (token trong localStorage); muốn kiểm tra quyền chi tiết từ server phải gọi API bất đồng bộ (hàm `async`).
- Các loại guard khác: `router.beforeResolve`, `router.afterEach((to, from) => { ... })` (chạy sau khi đã chuyển xong, ví dụ đổi `document.title`); `beforeEnter` cho từng route; `beforeRouteLeave` trong component. Học phần dùng phổ biến nhất là `beforeEach` + `afterEach`.
- Đánh dấu route cần bảo vệ bằng **meta field**:

```js
{ path: '/checkout', name: 'checkout', component: CheckoutView, meta: { title: 'Đặt hàng', requiresAuth: true } }
```

### 11.5 Authentication với Vue (luồng đăng nhập)

**Authentication (xác thực)** là kiểm tra *bạn là ai* (đăng nhập); **Authorization (phân quyền)** là kiểm tra *bạn được làm gì* (ví dụ chỉ admin được xóa sản phẩm).

**Luồng đăng nhập – phiên làm việc:**

```
1. Người dùng nhập email + mật khẩu ở LoginView
2. Gọi API: GET /users?email=...&password=...   (demo json-server)
   → rỗng: sai thông tin → hiện lỗi
   → có user: đăng nhập thành công
3. Lưu phiên: token + user vào state & localStorage (vueshop_token, vueshop_user)
4. Chuyển hướng: về route trong query.redirect (nếu có) hoặc trang chủ
5. Các request sau: interceptor trong api.js tự gắn header Authorization: Bearer <token>
6. Vào route cần bảo vệ: beforeEach kiểm tra meta.requiresAuth + isAuthenticated
7. Làm mới trang (F5): state được khởi tạo lại từ localStorage → vẫn đăng nhập
8. Đăng xuất: xóa state + localStorage, chuyển về trang chủ
```

```js
// Gọi API kiểm tra tài khoản (demo)
const users = await api.get('/users', { params: { email, password } })
if (users.length === 0) { error.value = 'Email hoặc mật khẩu không đúng.'; return }

const { password: _pw, ...safeUser } = users[0]       // không lưu mật khẩu vào phiên
const token = `fake-jwt-${safeUser.id}-${Date.now()}` // thực tế token do backend cấp (JWT)
saveSession(token, safeUser)
```

> ⚠️ **Lưu ý bảo mật (quan trọng khi đi làm):**
> - Ở bài demo, mật khẩu gửi qua query string `GET /users?password=...` và **json-server trả về cả mật khẩu** — chỉ chấp nhận được trong môi trường học tập. Backend thật phải dùng `POST /auth/login` qua HTTPS, băm mật khẩu (bcrypt...), trả về token và **không bao giờ** trả lại password.
> - Token giả lập trong bài (`fake-jwt-...`) chỉ để minh họa; backend thật cấp JWT có chữ ký và thời hạn.
> - `localStorage` đọc được bằng JavaScript nên dễ bị tấn công XSS nếu website có lỗ hổng; các dự án lớn cân nhắc cookie `HttpOnly` hoặc cơ chế refresh token an toàn hơn.
> - Token hết hạn (401): interceptor response nên xử lý đăng xuất và chuyển về `/login` (phần mở rộng).

### 11.6 Chia sẻ state bằng module store (composable)

Khi có nhiều trang (view) cùng cần giỏ hàng, thông tin người dùng, ta không thể để state trong `App.vue` rồi truyền props xuống từng trang. Giải pháp đơn giản với Composition API: khai báo state **ở phạm vi module** (ngoài hàm export), hàm `useXxx()` chỉ trả về state + hành động dùng chung.

```js
// src/stores/counter.js
import { ref, computed } from 'vue'

const count = ref(0)                                  // tạo MỘT LẦN cho toàn app
export function useCounter() {
  const double = computed(() => count.value * 2)
  function increment() { count.value++ }
  return { count, double, increment }
}
```

- Mọi component gọi `useCounter()` đều thấy **cùng một** `count`.
- Có thể kết hợp `watch` để lưu `localStorage`, `computed` cho giá trị dẫn xuất.
- Cách làm này tương đương mô hình **Pinia store** (thư viện state management chính thức của Vue) nhưng không cần cài thêm; Pinia hoạt động cùng ý tưởng: state khai báo một lần, getter (computed) và action (hàm) dùng chung.

---

## 💻 PHẦN 2 — THỰC HÀNH: CHUYỂN VUESHOP THÀNH ỨNG DỤNG NHIỀU TRANG

> Tiếp tục project `vue-shop` sau Buổi 10 (đang chạy `npm run api` ở terminal 1). Buổi này tạo nhiều file mới và **thay hoàn toàn** `App.vue`, `AppHeader.vue`, `ProductCard.vue`. Nên tạo nhánh Git mới (`git checkout -b buoi-11-router`) trước khi refactor để dễ quay lại nếu cần.

### Sơ đồ route cuối cùng

| URL | Tên route | View | Ghi chú |
|---|---|---|---|
| `/` | `home` | `HomeView` | Hero, Flash Sale, sản phẩm bán chạy, InfoTabs |
| `/products` | `products` | `ProductsView` | Bộ lọc + lưới sản phẩm |
| `/products/:id` | `product-detail` | `ProductDetailView` | `props: true`; thông số, số lượng, sản phẩm liên quan |
| `/cart` | `cart` | `CartView` | Giỏ hàng, mã giảm giá |
| `/checkout` | `checkout` | `CheckoutView` | `meta.requiresAuth: true` |
| `/login` | `login` | `LoginView` | Đăng nhập |
| `/orders` | `orders` | `OrdersView` | `meta.requiresAuth: true` |
| `/:pathMatch(.*)*` | `not-found` | `NotFoundView` | 404 |

### Bước 1. Cài Vue Router và tạo thư mục

```bash
npm i vue-router@4
```

Tạo các thư mục `src/router/`, `src/stores/`, `src/views/`.

### Bước 2. Tạo `src/stores/cart.js`

```js
// src/stores/cart.js
import { ref, computed, watch } from 'vue'

const CART_KEY = 'vueshop_cart'

function loadItems() {
  try {
    const raw = localStorage.getItem(CART_KEY)
    const data = raw ? JSON.parse(raw) : []
    return Array.isArray(data) ? data : []
  } catch {
    return []
  }
}

// State khai báo ở phạm vi MODULE → mọi component gọi useCart() dùng chung một giỏ hàng
const items = ref(loadItems())
const appliedCoupon = ref('')          // 'VUESHOP10' nếu mã hợp lệ

// Tự lưu vào localStorage mỗi khi giỏ thay đổi (kể cả quantity của từng item)
watch(
  items,
  (value) => {
    localStorage.setItem(CART_KEY, JSON.stringify(value))
  },
  { deep: true }
)

export function useCart() {
  // ===== Giá trị dẫn xuất =====
  const itemCount = computed(() => items.value.reduce((sum, item) => sum + item.quantity, 0))
  const subtotal = computed(() => items.value.reduce((sum, item) => sum + item.price * item.quantity, 0))
  const discountAmount = computed(() =>
    appliedCoupon.value === 'VUESHOP10' ? Math.round(subtotal.value * 0.1) : 0
  )
  const shippingFee = computed(() => {
    if (subtotal.value === 0) return 0
    return subtotal.value >= 500000 ? 0 : 30000
  })
  const total = computed(() => subtotal.value - discountAmount.value + shippingFee.value)

  // ===== Hành động: trả về { ok, message, type } để view tự hiển thị toast =====
  // (store không phụ thuộc inject('notify') → dùng lại được ở mọi nơi, kể cả khi test)
  function addToCart(product, quantity = 1) {
    if (product.stock === 0) {
      return { ok: false, message: `"${product.name}" đã hết hàng.`, type: 'warning' }
    }

    const existing = items.value.find((item) => item.id === product.id)
    if (existing) {
      const maxAdd = product.stock - existing.quantity
      if (maxAdd <= 0) {
        return { ok: false, message: `Chỉ còn tối đa ${product.stock} sản phẩm "${product.name}" trong kho.`, type: 'warning' }
      }
      const added = Math.min(quantity, maxAdd)
      existing.quantity += added
      return { ok: true, message: `Đã thêm ${added} "${product.name}" vào giỏ hàng.`, type: 'success' }
    }

    const added = Math.min(quantity, product.stock)
    items.value.push({
      id: product.id,
      name: product.name,
      price: product.price,
      image: product.image,
      quantity: added,
      stock: product.stock,
    })
    return { ok: true, message: `Đã thêm ${added} "${product.name}" vào giỏ hàng.`, type: 'success' }
  }

  function increase(item) {
    if (item.quantity < item.stock) {
      item.quantity++
      return null
    }
    return { ok: false, message: `Số lượng tối đa cho "${item.name}" là ${item.stock}.`, type: 'warning' }
  }

  function decrease(item) {
    if (item.quantity > 1) {
      item.quantity--
      return null
    }
    return removeFromCart(item.id)       // đang là 1 mà giảm → xóa dòng
  }

  function removeFromCart(id) {
    items.value = items.value.filter((item) => item.id !== id)
    return { ok: true, message: 'Đã xóa sản phẩm khỏi giỏ hàng.', type: 'info' }
  }

  function clearCart() {
    items.value = []
    appliedCoupon.value = ''
  }

  function applyCoupon(code) {
    const normalized = String(code || '').trim().toUpperCase()
    if (normalized === 'VUESHOP10') {
      appliedCoupon.value = normalized
      return { ok: true, message: 'Áp dụng mã VUESHOP10 thành công: giảm 10% tạm tính.', type: 'success' }
    }
    appliedCoupon.value = ''
    if (normalized === '') return { ok: false, message: 'Vui lòng nhập mã giảm giá.', type: 'warning' }
    return { ok: false, message: `Mã "${code}" không hợp lệ.`, type: 'warning' }
  }

  return {
    items,
    appliedCoupon,
    itemCount,
    subtotal,
    discountAmount,
    shippingFee,
    total,
    addToCart,
    increase,
    decrease,
    removeFromCart,
    clearCart,
    applyCoupon,
  }
}
```

> 💡 Vì sao store **không** tự gọi `notify`? Để tầng dữ liệu không phụ thuộc giao diện: store chỉ trả về `{ ok, message, type }`, view nào gọi thì view đó lấy `inject('notify')` hiển thị. Cách này còn giúp sau này thêm chức năng (ví dụ lưu giỏ lên server) mà không phải sửa toast.
> 💡 `watch(items, ..., { deep: true })`: `items` là mảng các object; `deep: true` bắt cả thay đổi `item.quantity` bên trong để lưu lại. Mở DevTools → Application → Local Storage → `vueshop_cart` để quan sát.

### Bước 3. Tạo `src/stores/auth.js`

```js
// src/stores/auth.js
import { ref, computed } from 'vue'

const TOKEN_KEY = 'vueshop_token'
const USER_KEY = 'vueshop_user'

function loadUser() {
  try {
    const raw = localStorage.getItem(USER_KEY)
    return raw ? JSON.parse(raw) : null
  } catch {
    return null
  }
}

// State phiên đăng nhập: khởi tạo từ localStorage → F5 vẫn còn đăng nhập
const token = ref(localStorage.getItem(TOKEN_KEY) || '')
const user = ref(loadUser())

export function useAuth() {
  const isAuthenticated = computed(() => Boolean(token.value))

  // Lưu phiên mới sau khi đăng nhập thành công
  function saveSession(newToken, newUser) {
    token.value = newToken
    user.value = newUser
    localStorage.setItem(TOKEN_KEY, newToken)
    localStorage.setItem(USER_KEY, JSON.stringify(newUser))
  }

  // Đăng xuất: xóa cả state lẫn localStorage
  function logout() {
    token.value = ''
    user.value = null
    localStorage.removeItem(TOKEN_KEY)
    localStorage.removeItem(USER_KEY)
  }

  return { token, user, isAuthenticated, saveSession, logout }
}
```

### Bước 4. Tạo `src/router/index.js`

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import { useAuth } from '../stores/auth'

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('../views/HomeView.vue'),
    meta: { title: 'Trang chủ' },
  },
  {
    path: '/products',
    name: 'products',
    component: () => import('../views/ProductsView.vue'),
    meta: { title: 'Sản phẩm' },
  },
  {
    path: '/products/:id',
    name: 'product-detail',
    component: () => import('../views/ProductDetailView.vue'),
    props: true,                                 // route.params.id → prop "id" của view
    meta: { title: 'Chi tiết sản phẩm' },
  },
  {
    path: '/cart',
    name: 'cart',
    component: () => import('../views/CartView.vue'),
    meta: { title: 'Giỏ hàng' },
  },
  {
    path: '/checkout',
    name: 'checkout',
    component: () => import('../views/CheckoutView.vue'),
    meta: { title: 'Đặt hàng', requiresAuth: true },
  },
  {
    path: '/login',
    name: 'login',
    component: () => import('../views/LoginView.vue'),
    meta: { title: 'Đăng nhập' },
  },
  {
    path: '/orders',
    name: 'orders',
    component: () => import('../views/OrdersView.vue'),
    meta: { title: 'Đơn hàng của tôi', requiresAuth: true },
  },
  {
    path: '/:pathMatch(.*)*',                    // bắt mọi URL không khớp → 404, đặt CUỐI CÙNG
    name: 'not-found',
    component: () => import('../views/NotFoundView.vue'),
    meta: { title: 'Không tìm thấy trang' },
  },
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  scrollBehavior() {
    return { top: 0 }                            // chuyển trang luôn cuộn lên đầu
  },
})

// Global guard: chạy TRƯỚC mỗi lần chuyển route
router.beforeEach((to) => {
  const { isAuthenticated } = useAuth()

  // Route cần đăng nhập mà chưa đăng nhập → chuyển sang /login, nhớ trang muốn vào
  if (to.meta.requiresAuth && !isAuthenticated.value) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }

  // Đã đăng nhập mà còn vào /login → đưa về trang chủ
  if (to.name === 'login' && isAuthenticated.value) {
    return { name: 'home' }
  }
})

// afterEach: chạy SAU khi chuyển route thành công → cập nhật tiêu đề tab
router.afterEach((to) => {
  document.title = to.meta.title ? `${to.meta.title} – VueShop` : 'VueShop – Cửa hàng công nghệ'
})

export default router
```

### Bước 5. Cập nhật `src/main.js`

```js
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
import './style.css'

createApp(App).use(router).mount('#app')
```

### Bước 6. Thay toàn bộ `src/App.vue`

`App.vue` giờ chỉ còn "khung xương": header – `<RouterView>` – footer – modal – toast – và `provide('notify')`:

```vue
<script setup>
import { ref, reactive, provide } from 'vue'
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import AppToast from './components/AppToast.vue'
import BaseModal from './components/BaseModal.vue'

const shop = reactive({
  name: 'VueShop',
  slogan: 'Công nghệ chính hãng – Giá tốt mỗi ngày',
  hotline: '1900 1234',
  email: 'cskh@vueshop.vn',
  address: '123 Nguyễn Văn Cừ, TP. Hồ Chí Minh',
})

const isDark = ref(false)
const showPolicy = ref(false)
const toasts = ref([])
let toastId = 0

function notify(message, type = 'success') {
  const id = ++toastId
  toasts.value.push({ id, message, type })
  setTimeout(() => dismissToast(id), 3500)
}

function dismissToast(id) {
  toasts.value = toasts.value.filter((t) => t.id !== id)
}

provide('notify', notify)
</script>

<template>
  <div class="d-flex flex-column min-vh-100" :class="{ 'theme-dark': isDark }">
    <AppHeader :is-dark="isDark" @toggle-theme="isDark = !isDark" />

    <main class="flex-grow-1">
      <!-- key theo fullPath: đổi query (ví dụ ?redirect=...) cũng tạo lại view -->
      <RouterView :key="$route.fullPath" />
    </main>

    <AppFooter :shop="shop" @open-policy="showPolicy = true" />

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

    <AppToast :toasts="toasts" @dismiss="dismissToast" />
  </div>
</template>
```

### Bước 7. Thay toàn bộ `src/components/AppHeader.vue`

Header tự lấy số lượng giỏ hàng từ `useCart()` và trạng thái đăng nhập từ `useAuth()`; các link đổi sang `<RouterLink>`:

```vue
<script setup>
import { useRouter } from 'vue-router'
import { useCart } from '../stores/cart'
import { useAuth } from '../stores/auth'

defineProps({
  isDark: { type: Boolean, default: false },
})
const emit = defineEmits(['toggle-theme'])

const { itemCount } = useCart()
const { user, isAuthenticated, logout } = useAuth()
const router = useRouter()

function handleLogout() {
  logout()
  router.push({ name: 'home' })
}
</script>

<template>
  <header>
    <nav class="navbar navbar-expand-lg navbar-dark" style="background: var(--vs-primary-dark)">
      <div class="container flex-wrap gap-2">
        <RouterLink class="navbar-brand fw-bold" :to="{ name: 'home' }">🛍️ VueShop</RouterLink>

        <div class="d-flex flex-wrap align-items-center gap-2 gap-lg-3">
          <div class="d-flex flex-wrap align-items-center gap-1 gap-lg-3">
            <!-- Trang chủ: chỉ tô đậm khi khớp CHÍNH XÁC "/" -->
            <RouterLink class="nav-link text-white-50" active-class="text-white-50" exact-active-class="text-white fw-semibold" :to="{ name: 'home' }">
              Trang chủ
            </RouterLink>
            <RouterLink class="nav-link text-white-50" active-class="text-white fw-semibold" :to="{ name: 'products' }">
              Sản phẩm
            </RouterLink>
            <RouterLink class="nav-link text-white-50" active-class="text-white fw-semibold" :to="{ name: 'cart' }">
              Giỏ hàng ({{ itemCount }})
            </RouterLink>
            <RouterLink v-if="isAuthenticated" class="nav-link text-white-50" active-class="text-white fw-semibold" :to="{ name: 'orders' }">
              Đơn hàng
            </RouterLink>
          </div>

          <div class="d-flex align-items-center gap-2">
            <RouterLink v-if="!isAuthenticated" class="btn btn-sm btn-light" :to="{ name: 'login' }">Đăng nhập</RouterLink>
            <template v-else>
              <span class="small text-white-50 d-none d-md-inline">👋 {{ user?.name }}</span>
              <button type="button" class="btn btn-sm btn-outline-light" @click="handleLogout">Đăng xuất</button>
            </template>

            <button type="button" class="btn btn-sm btn-outline-light" @click="emit('toggle-theme')">
              {{ isDark ? '🌙 Tối' : '☀️ Sáng' }}
            </button>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>
```

### Bước 8. Cập nhật `src/components/ProductCard.vue` – thêm link tới trang chi tiết

Thay khối `<template>` bằng nội dung sau (ảnh và tên sản phẩm là `<RouterLink>` tới `product-detail`; nút "Thêm vào giỏ" vẫn phát `add-to-cart`):

```vue
<template>
  <div class="card h-100 border-0 shadow-sm">
    <RouterLink :to="{ name: 'product-detail', params: { id: product.id } }" class="text-decoration-none">
      <img :src="product.image" :alt="product.name" class="card-img-top product-img">
    </RouterLink>

    <div class="card-body d-flex flex-column">
      <div class="d-flex justify-content-between align-items-start gap-2 mb-2">
        <span class="badge bg-success-subtle text-success-emphasis">{{ product.categoryName }}</span>
        <span v-if="product.isNew" class="badge bg-warning text-dark">Mới</span>
      </div>

      <h3 class="h6 fw-semibold mb-1">
        <RouterLink :to="{ name: 'product-detail', params: { id: product.id } }" class="text-reset text-decoration-none">
          {{ product.name }}
        </RouterLink>
      </h3>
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

> 💡 `<RouterLink>` và `<RouterView>` là component toàn cục sau khi `app.use(router)` — không cần import trong từng file. `<script setup>` của `ProductCard` giữ nguyên như Buổi 8.

### Bước 9. Tạo `src/views/HomeView.vue`

Trang chủ mới: hero + Flash Sale (dùng lại `FlashSaleBanner`), 8 sản phẩm bán chạy qua `ProductGrid` + `ProductCard`, `InfoTabs` và cam kết.

```vue
<script setup>
import { ref, computed, inject, onMounted } from 'vue'
import api from '../services/api'
import { useCart } from '../stores/cart'
import FlashSaleBanner from '../components/FlashSaleBanner.vue'
import ProductGrid from '../components/ProductGrid.vue'
import ProductCard from '../components/ProductCard.vue'
import InfoTabs from '../components/InfoTabs.vue'

const notify = inject('notify')
const cart = useCart()

const products = ref([])
const loading = ref(true)
const error = ref('')

// Flash Sale: minh họa lifecycle (mount → tạo timer, unmount → dọn timer)
const showFlashSale = ref(true)
const flashSaleEnd = Date.now() + 2 * 60 * 60 * 1000

// 8 sản phẩm bán chạy nhất: copy mảng rồi sort để không đổi thứ tự mảng gốc
const bestSellers = computed(() => [...products.value].sort((a, b) => b.sold - a.sold).slice(0, 8))

function handleAddToCart(product) {
  const result = cart.addToCart(product)
  notify(result.message, result.type)
}

async function loadProducts() {
  loading.value = true
  error.value = ''
  try {
    products.value = await api.get('/products')
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(loadProducts)

// Tab thông tin: slot động (Buổi 9)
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
</script>

<template>
  <!-- HERO -->
  <section class="hero-section py-5">
    <div class="container py-4">
      <span class="badge bg-warning text-dark mb-2">Ưu đãi tháng 12</span>
      <h1 class="display-5 fw-bold">Công nghệ chính hãng – Giá tốt mỗi ngày</h1>
      <p class="lead mb-4">
        VueShop – Tai nghe, bàn phím cơ, màn hình 4K và nhiều phụ kiện chính hãng, giao nhanh toàn quốc.
      </p>

      <div class="mb-3" style="max-width: 560px">
        <FlashSaleBanner
          v-if="showFlashSale"
          :end-time="flashSaleEnd"
          title="⚡ Flash Sale cuối tuần"
          @expired="notify('Flash Sale đã kết thúc!', 'warning')"
        />
      </div>

      <div class="d-flex flex-wrap gap-2">
        <RouterLink :to="{ name: 'products' }" class="btn btn-light btn-lg text-success fw-semibold">
          Mua sắm ngay
        </RouterLink>
        <button type="button" class="btn btn-outline-light btn-lg" @click="showFlashSale = !showFlashSale">
          {{ showFlashSale ? 'Ẩn Flash Sale (unmount)' : 'Hiện Flash Sale (mount)' }}
        </button>
      </div>
    </div>
  </section>

  <!-- SẢN PHẨM BÁN CHẠY -->
  <section class="py-5">
    <div class="container">
      <div class="d-flex flex-wrap align-items-end justify-content-between gap-2 mb-3">
        <div>
          <h2 class="h4 fw-bold mb-1">🔥 Sản phẩm bán chạy</h2>
          <p class="text-muted mb-0">8 sản phẩm được yêu thích nhất tại VueShop</p>
        </div>
        <RouterLink :to="{ name: 'products' }" class="link-success fw-semibold">
          Xem tất cả {{ products.length }} sản phẩm →
        </RouterLink>
      </div>

      <div v-if="loading" class="text-center py-5">
        <div class="spinner-border text-success" role="status" aria-hidden="true"></div>
        <p class="mt-3 text-muted mb-0">Đang tải sản phẩm...</p>
      </div>

      <div v-else-if="error" class="alert alert-danger d-flex flex-wrap align-items-center justify-content-between gap-2 mb-0">
        <span>⚠️ {{ error }}</span>
        <button type="button" class="btn btn-sm btn-outline-danger" @click="loadProducts">Thử lại</button>
      </div>

      <ProductGrid v-else :items="bestSellers">
        <template #item="{ product }">
          <ProductCard :product="product" @add-to-cart="handleAddToCart" />
        </template>
      </ProductGrid>
    </div>
  </section>

  <!-- THÔNG TIN HỮU ÍCH -->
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

  <!-- CAM KẾT -->
  <section class="pb-5">
    <div class="container">
      <div class="alert alert-success d-flex align-items-center gap-2 mb-0">
        <span>✅</span>
        <span>Hàng chính hãng 100% – Miễn phí giao hàng từ 500.000₫ – Đổi trả trong 7 ngày</span>
      </div>
    </div>
  </section>
</template>
```

### Bước 10. Tạo `src/views/ProductsView.vue`

Trang danh sách sản phẩm: tải `products` + `categories` song song trong `onMounted`, bộ lọc như Buổi 7, lưới qua `ProductGrid` + scoped slot.

```vue
<script setup>
import { ref, computed, inject, onMounted } from 'vue'
import api from '../services/api'
import { useCart } from '../stores/cart'
import ProductGrid from '../components/ProductGrid.vue'
import ProductCard from '../components/ProductCard.vue'

const notify = inject('notify')
const cart = useCart()

const products = ref([])
const categories = ref([])
const loading = ref(true)
const error = ref('')

// Bộ lọc
const keyword = ref('')
const selectedCategory = ref('all')
const sortBy = ref('default')
const maxPrice = ref(0)
const onlyInStock = ref(false)

const filteredProducts = computed(() => {
  const kw = keyword.value.toLowerCase()
  const list = products.value.filter((p) => {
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

function handleAddToCart(product) {
  const result = cart.addToCart(product)
  notify(result.message, result.type)
}

async function loadData() {
  loading.value = true
  error.value = ''
  try {
    const [productList, categoryList] = await Promise.all([
      api.get('/products'),
      api.get('/categories'),
    ])
    products.value = productList
    categories.value = categoryList
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(loadData)
</script>

<template>
  <section class="py-4">
    <div class="container">
      <h1 class="h3 fw-bold mb-1">Tất cả sản phẩm</h1>
      <p class="text-muted mb-3">Lọc và sắp xếp để tìm sản phẩm phù hợp với bạn.</p>

      <div v-if="loading" class="text-center py-5">
        <div class="spinner-border text-success" role="status" aria-hidden="true"></div>
        <p class="mt-3 text-muted mb-0">Đang tải sản phẩm...</p>
      </div>

      <div v-else-if="error" class="alert alert-danger d-flex flex-wrap align-items-center justify-content-between gap-2">
        <span>⚠️ {{ error }}</span>
        <button type="button" class="btn btn-sm btn-outline-danger" @click="loadData">Thử lại</button>
      </div>

      <template v-else>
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
                <option v-for="category in categories" :key="category.id" :value="category.slug">{{ category.name }}</option>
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

        <ProductGrid
          :items="filteredProducts"
          empty-text="Không tìm thấy sản phẩm phù hợp. Hãy thử từ khóa khác hoặc bấm Xóa bộ lọc."
        >
          <template #item="{ product }">
            <ProductCard :product="product" @add-to-cart="handleAddToCart" />
          </template>
        </ProductGrid>
      </template>
    </div>
  </section>
</template>
```

### Bước 11. (Tùy chọn) Bổ sung thông báo 404 cho interceptor trong `src/services/api.js`

Khi vào `/products/999` (không tồn tại), json-server trả mã 404. Cập nhật nhánh lỗi của response interceptor để thông báo rõ ràng hơn:

```js
// src/services/api.js – thay nhánh lỗi của api.interceptors.response.use
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    let message = 'Không kết nối được máy chủ. Hãy kiểm tra đã chạy "npm run api" chưa!'

    if (error.response?.data?.message) {
      message = error.response.data.message
    } else if (error.response?.status === 404) {
      message = 'Không tìm thấy dữ liệu (404).'
    } else if (error.code === 'ECONNABORTED') {
      message = 'Yêu cầu quá thời gian chờ (timeout).'
    }

    return Promise.reject(new Error(message))
  }
)
```

### Bước 12. Tạo `src/views/ProductDetailView.vue`

Trang chi tiết nhận prop `id` (nhờ `props: true` trong route). Sau khi tải sản phẩm, gọi thêm API lấy sản phẩm cùng danh mục để hiển thị **sản phẩm liên quan**. Sửa tiêu đề tab bằng `document.title`.

```vue
<script setup>
import { ref, computed, inject, onMounted } from 'vue'
import api from '../services/api'
import { formatPrice } from '../utils/format'
import { useCart } from '../stores/cart'
import ProductGrid from '../components/ProductGrid.vue'
import ProductCard from '../components/ProductCard.vue'

const props = defineProps({
  id: { type: String, required: true },        // /products/:id → props.id
})

const notify = inject('notify')
const cart = useCart()

const product = ref(null)
const related = ref([])
const loading = ref(true)
const error = ref('')
const quantity = ref(1)

const discountPercent = computed(() => {
  const p = product.value
  return p && p.oldPrice > p.price ? Math.round((1 - p.price / p.oldPrice) * 100) : 0
})

function changeQuantity(delta) {
  if (!product.value) return
  const max = Math.max(1, product.value.stock)
  quantity.value = Math.min(max, Math.max(1, quantity.value + delta))
}

function handleAddToCart() {
  if (!product.value) return
  const result = cart.addToCart(product.value, quantity.value)
  notify(result.message, result.type)
  if (result.ok) quantity.value = 1
}

function handleAddToCartOfCard(cardProduct) {
  const result = cart.addToCart(cardProduct)
  notify(result.message, result.type)
}

async function loadProduct() {
  loading.value = true
  error.value = ''
  product.value = null
  related.value = []

  try {
    const p = await api.get(`/products/${props.id}`)
    product.value = p
    quantity.value = 1
    document.title = `${p.name} – VueShop`

    // Sản phẩm liên quan: cùng danh mục, bỏ chính nó, lấy tối đa 4 sản phẩm
    const sameCategory = await api.get('/products', { params: { category: p.category } })
    related.value = sameCategory.filter((item) => item.id !== p.id).slice(0, 4)
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(loadProduct)
</script>

<template>
  <section class="py-4">
    <div class="container">
      <!-- Breadcrumb -->
      <nav aria-label="breadcrumb">
        <ol class="breadcrumb small">
          <li class="breadcrumb-item"><RouterLink :to="{ name: 'home' }">Trang chủ</RouterLink></li>
          <li class="breadcrumb-item"><RouterLink :to="{ name: 'products' }">Sản phẩm</RouterLink></li>
          <li class="breadcrumb-item active" aria-current="page">
            {{ product ? product.name : 'Chi tiết sản phẩm' }}
          </li>
        </ol>
      </nav>

      <!-- Đang tải -->
      <div v-if="loading" class="text-center py-5">
        <div class="spinner-border text-success" role="status" aria-hidden="true"></div>
        <p class="mt-3 text-muted mb-0">Đang tải sản phẩm...</p>
      </div>

      <!-- Lỗi: 404 hoặc mất kết nối -->
      <div v-else-if="error || !product" class="alert alert-danger">
        <p class="fw-semibold mb-2">⚠️ {{ error || 'Không tìm thấy sản phẩm.' }}</p>
        <div class="d-flex flex-wrap gap-2">
          <button type="button" class="btn btn-sm btn-outline-danger" @click="loadProduct">Thử lại</button>
          <RouterLink :to="{ name: 'products' }" class="btn btn-sm btn-outline-secondary">
            ← Về danh sách sản phẩm
          </RouterLink>
        </div>
      </div>

      <!-- Chi tiết sản phẩm -->
      <template v-else>
        <div class="card border-0 shadow-sm mb-4">
          <div class="row g-0">
            <div class="col-md-5 bg-white">
              <img
                :src="product.image"
                :alt="product.name"
                class="w-100 h-100 object-fit-contain p-3"
                style="min-height: 320px"
              >
            </div>

            <div class="col-md-7">
              <div class="card-body p-4">
                <div class="d-flex flex-wrap gap-2 mb-2">
                  <span class="badge bg-success">{{ product.categoryName }}</span>
                  <span v-if="product.isNew" class="badge bg-warning text-dark">Hàng mới</span>
                  <span v-if="discountPercent > 0" class="badge bg-danger">-{{ discountPercent }}%</span>
                </div>

                <h1 class="h3 fw-bold">{{ product.name }}</h1>
                <p class="text-muted">
                  ⭐ {{ product.rating }}/5 · Đã bán {{ product.sold }} · Mã sản phẩm #{{ product.id }}
                </p>

                <div class="d-flex flex-wrap align-items-baseline gap-3 mb-3">
                  <span class="fs-3 fw-bold text-success">{{ formatPrice(product.price) }}</span>
                  <span v-if="product.oldPrice > product.price" class="text-muted text-decoration-line-through">
                    {{ formatPrice(product.oldPrice) }}
                  </span>
                </div>

                <p>{{ product.description }}</p>

                <!-- Tình trạng kho -->
                <p class="small mb-3">
                  <span v-if="product.stock === 0" class="text-danger fw-semibold">⛔ Tạm hết hàng</span>
                  <span v-else-if="product.stock < 5" class="text-warning-emphasis fw-semibold">
                    ⚠️ Sắp hết hàng – chỉ còn {{ product.stock }} sản phẩm
                  </span>
                  <span v-else class="text-success">✅ Còn {{ product.stock }} sản phẩm</span>
                </p>

                <!-- Chọn số lượng + thêm vào giỏ -->
                <div v-if="product.stock > 0" class="d-flex flex-wrap align-items-center gap-2">
                  <div class="input-group" style="width: 140px">
                    <button class="btn btn-outline-secondary" type="button" aria-label="Giảm" @click="changeQuantity(-1)">−</button>
                    <input
                      :value="quantity"
                      type="text"
                      class="form-control text-center"
                      readonly
                      aria-label="Số lượng"
                    >
                    <button class="btn btn-outline-secondary" type="button" aria-label="Tăng" @click="changeQuantity(1)">+</button>
                  </div>
                  <button class="btn btn-primary btn-lg" type="button" @click="handleAddToCart">
                    🛒 Thêm vào giỏ hàng
                  </button>
                </div>
                <button v-else class="btn btn-secondary btn-lg" type="button" disabled>Tạm hết hàng</button>

                <p class="small text-muted mt-3 mb-0">
                  <RouterLink :to="{ name: 'cart' }" class="link-success">Xem giỏ hàng</RouterLink>
                  · Miễn phí giao hàng cho đơn từ 500.000₫
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- Thông số kỹ thuật -->
        <div class="card border-0 shadow-sm mb-4">
          <div class="card-body">
            <h2 class="h5 fw-bold mb-3">📋 Thông số kỹ thuật</h2>
            <dl class="row mb-0 small">
              <template v-for="(value, key) in product.specs" :key="key">
                <dt class="col-5 col-sm-4 text-muted fw-normal">{{ key }}</dt>
                <dd class="col-7 col-sm-8 mb-1">{{ value }}</dd>
              </template>
            </dl>
          </div>
        </div>

        <!-- Sản phẩm liên quan -->
        <section v-if="related.length > 0">
          <h2 class="h5 fw-bold mb-3">Có thể bạn cũng thích</h2>
          <ProductGrid :items="related">
            <template #item="{ product: item }">
              <ProductCard :product="item" @add-to-cart="handleAddToCartOfCard" />
            </template>
          </ProductGrid>
        </section>
      </template>
    </div>
  </section>
</template>
```

> 💡 Trong template, biến vòng lặp của slot trùng tên prop `product` nên ta đổi tên khi destructure: `#item="{ product: item }"` rồi truyền `:product="item"`. Đây là cú pháp đổi tên hợp lệ của destructuring JS.
> 💡 Vì `App.vue` dùng `<RouterView :key="$route.fullPath" />`, khi chuyển từ `/products/1` sang `/products/6` view được tạo lại hoàn toàn → `onMounted` chạy lại, không cần `watch` prop `id`. Nếu bỏ `:key` trên `RouterView` thì phải thêm `watch(() => props.id, loadProduct)`.

### Bước 13. Tạo `src/views/CartView.vue`

Giỏ hàng tách thành trang riêng. State lấy từ `useCart()` (đã destructure để template tự unwrap ref); **view** chịu trách nhiệm gọi `notify` theo `{ ok, message, type }` mà store trả về.

```vue
<script setup>
import { ref, inject } from 'vue'
import { formatPrice } from '../utils/format'
import { useCart } from '../stores/cart'
import CartItem from '../components/CartItem.vue'

const notify = inject('notify')

// Destructure các ref + hàm từ store: template dùng trực tiếp tên biến (tự unwrap)
const {
  items,
  appliedCoupon,
  itemCount,
  subtotal,
  discountAmount,
  shippingFee,
  total,
  increase,
  decrease,
  removeFromCart,
  clearCart,
  applyCoupon,
} = useCart()

const couponInput = ref('')

// Các hàm "bọc" xử lý kết quả trả về từ store và hiển thị toast
function handleIncrease(item) {
  const result = increase(item)
  if (result) notify(result.message, result.type)     // null = thành công, không cần thông báo
}

function handleDecrease(item) {
  const result = decrease(item)
  if (result) notify(result.message, result.type)
}

function handleRemove(id) {
  const result = removeFromCart(id)
  if (result) notify(result.message, result.type)
}

function handleClear() {
  if (items.value.length === 0) return
  const confirmed = window.confirm('Bạn có chắc muốn xóa toàn bộ giỏ hàng?')
  if (!confirmed) return
  clearCart()
  notify('Đã xóa toàn bộ giỏ hàng.', 'info')
}

function handleApplyCoupon() {
  const result = applyCoupon(couponInput.value)
  notify(result.message, result.type)
  if (result.ok) couponInput.value = ''
}
</script>

<template>
  <section class="py-4">
    <div class="container">
      <div class="d-flex flex-wrap align-items-center justify-content-between gap-2 mb-3">
        <h1 class="h3 fw-bold mb-0">
          🛒 Giỏ hàng của bạn <span class="badge bg-success">{{ itemCount }}</span>
        </h1>
        <RouterLink :to="{ name: 'products' }" class="btn btn-sm btn-outline-success">
          ← Tiếp tục mua sắm
        </RouterLink>
      </div>

      <!-- Giỏ trống -->
      <div v-if="items.length === 0" class="alert alert-secondary">
        Giỏ hàng đang trống. Hãy chọn sản phẩm ở trang
        <RouterLink :to="{ name: 'products' }" class="alert-link">Sản phẩm</RouterLink>
        hoặc quay về
        <RouterLink :to="{ name: 'home' }" class="alert-link">Trang chủ</RouterLink>.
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
                <CartItem
                  v-for="item in items"
                  :key="item.id"
                  :item="item"
                  @increase="handleIncrease"
                  @decrease="handleDecrease"
                  @remove="handleRemove"
                />
              </tbody>
            </table>
          </div>
          <button type="button" class="btn btn-outline-danger btn-sm mt-3" @click="handleClear">
            Xóa toàn bộ giỏ hàng
          </button>
        </div>

        <div class="col-lg-4">
          <div class="card border-0 shadow-sm">
            <div class="card-body">
              <h2 class="h6 fw-bold mb-3">Tóm tắt đơn hàng</h2>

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

              <!-- Mã giảm giá: submit bằng Enter hoặc nút; Esc xóa nội dung ô -->
              <form @submit.prevent="handleApplyCoupon">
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
                <span v-if="shippingFee > 0">
                  Mua thêm {{ formatPrice(500000 - subtotal) }} để được miễn phí giao hàng.
                </span>
                <span v-else>Đơn hàng đã được miễn phí giao hàng 🎉</span>
              </p>

              <RouterLink :to="{ name: 'checkout' }" class="btn btn-primary w-100 mt-3">
                Tiến hành đặt hàng →
              </RouterLink>
              <p class="small text-muted text-center mt-2 mb-0">
                Cần đăng nhập để đặt hàng — hệ thống sẽ tự chuyển tới trang đăng nhập.
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
```

> 💡 Vì sao phải destructure `const { items, ... } = useCart()` thay vì `const cart = useCart()`? `useCart()` trả về một **object thường** chứa các `ref`/`computed`. Trong template, Vue chỉ tự unwrap các ref nằm **trực tiếp** trong binding cấp cao nhất của `<script setup>`, không unwrap ref lồng trong object (`cart.items` sẽ in ra `[object Object]` hoặc rỗng). Destructure đưa từng ref thành biến riêng → `items`, `subtotal`, `total`... hoạt động đúng.
> 💡 Mở lại trang sau khi đã thêm sản phẩm: giỏ hàng **được giữ nguyên** nhờ `watch` trong `stores/cart.js` lưu vào `localStorage` (key `vueshop_cart`).

### Bước 14. Tạo `src/views/CheckoutView.vue`

Trang đặt hàng được bảo vệ bởi guard (`meta.requiresAuth`). Form điền sẵn thông tin từ `user` đang đăng nhập; đơn gửi lên API có `userId` và `coupon`; thành công thì xóa giỏ và chuyển sang trang Đơn hàng.

```vue
<script setup>
import { reactive, ref, inject } from 'vue'
import { useRouter } from 'vue-router'
import api from '../services/api'
import { formatPrice } from '../utils/format'
import { useCart } from '../stores/cart'
import { useAuth } from '../stores/auth'

const router = useRouter()
const notify = inject('notify')

const {
  items,
  appliedCoupon,
  itemCount,
  subtotal,
  discountAmount,
  shippingFee,
  total,
  clearCart,
} = useCart()
const { user } = useAuth()

// Điền sẵn thông tin từ tài khoản đang đăng nhập (người dùng vẫn sửa được)
const orderForm = reactive({
  fullName: user.value?.name || '',
  phone: user.value?.phone || '',
  email: user.value?.email || '',
  address: user.value?.address || '',
  payment: 'cod',
  note: '',
  agree: false,
})
const formErrors = ref([])
const submitting = ref(false)

function validateOrder() {
  const errors = []
  if (items.value.length === 0) errors.push('Giỏ hàng đang trống, chưa thể đặt hàng.')
  if (orderForm.fullName.trim().length < 2) errors.push('Họ và tên phải có ít nhất 2 ký tự.')
  if (!/^0\d{9}$/.test(orderForm.phone)) errors.push('Số điện thoại phải gồm 10 chữ số và bắt đầu bằng 0.')
  if (!/^\S+@\S+\.\S+$/.test(orderForm.email)) errors.push('Email không đúng định dạng.')
  if (orderForm.address.trim().length < 10) errors.push('Địa chỉ nhận hàng phải có ít nhất 10 ký tự.')
  if (!orderForm.agree) errors.push('Bạn cần đồng ý với chính sách mua hàng của VueShop.')
  return errors
}

async function submitOrder() {
  formErrors.value = validateOrder()
  if (formErrors.value.length > 0) return

  const orderPayload = {
    createdAt: new Date().toISOString(),
    userId: user.value?.id ?? null,
    coupon: appliedCoupon.value || null,
    customer: {
      fullName: orderForm.fullName,
      phone: orderForm.phone,
      email: orderForm.email,
      address: orderForm.address,
    },
    items: items.value.map((item) => ({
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

  submitting.value = true
  try {
    const created = await api.post('/orders', orderPayload)
    notify(`Đặt hàng thành công! Mã đơn #${created.id}.`)
    clearCart()
    formErrors.value = []
    router.push({ name: 'orders' })
  } catch (err) {
    notify(`Đặt hàng thất bại: ${err.message}`, 'danger')
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <section class="py-4">
    <div class="container">
      <h1 class="h3 fw-bold mb-3">📦 Đặt hàng</h1>

      <!-- Giỏ trống: không cho đặt -->
      <div v-if="items.length === 0" class="alert alert-warning">
        Giỏ hàng đang trống nên chưa thể đặt hàng.
        <RouterLink :to="{ name: 'products' }" class="alert-link">Chọn sản phẩm ngay →</RouterLink>
      </div>

      <div v-else class="row g-4">
        <div class="col-lg-8">
          <!-- Danh sách lỗi kiểm tra dữ liệu -->
          <div v-if="formErrors.length > 0" class="alert alert-danger" role="alert">
            <p class="fw-semibold mb-1">Vui lòng kiểm tra lại:</p>
            <ul class="mb-0">
              <li v-for="error in formErrors" :key="error">{{ error }}</li>
            </ul>
          </div>

          <form class="row g-3 card border-0 shadow-sm p-4" novalidate @submit.prevent="submitOrder">
            <div class="col-md-6">
              <label for="fullName" class="form-label">Họ và tên <span class="text-danger">*</span></label>
              <input id="fullName" v-model.trim="orderForm.fullName" type="text" class="form-control" placeholder="Nguyễn Văn A" required>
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
            </div>

            <div class="col-12">
              <div class="form-check">
                <input id="agree" v-model="orderForm.agree" class="form-check-input" type="checkbox">
                <label class="form-check-label" for="agree">Tôi đồng ý với chính sách bảo hành và đổi trả của VueShop.</label>
              </div>
            </div>

            <div class="col-12 d-flex flex-wrap align-items-center justify-content-between gap-2">
              <RouterLink :to="{ name: 'cart' }" class="btn btn-outline-secondary">← Sửa giỏ hàng</RouterLink>
              <button type="submit" class="btn btn-primary btn-lg" :disabled="submitting">
                <span v-if="submitting" class="spinner-border spinner-border-sm me-2" aria-hidden="true"></span>
                {{ submitting ? 'Đang đặt hàng...' : 'Đặt hàng' }}
              </button>
            </div>
          </form>
        </div>

        <!-- Tóm tắt đơn -->
        <div class="col-lg-4">
          <div class="card border-0 shadow-sm">
            <div class="card-body">
              <h2 class="h6 fw-bold mb-3">Đơn hàng của bạn ({{ itemCount }} sản phẩm)</h2>

              <ul class="list-unstyled small mb-3">
                <li v-for="item in items" :key="item.id" class="d-flex justify-content-between gap-2 mb-1">
                  <span>{{ item.name }} <span class="text-muted">× {{ item.quantity }}</span></span>
                  <span class="text-nowrap">{{ formatPrice(item.price * item.quantity) }}</span>
                </li>
              </ul>

              <hr>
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
              <div class="d-flex justify-content-between fw-bold fs-5">
                <span>Tổng cộng</span><span class="text-success">{{ formatPrice(total) }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
```

> 🧩 So sánh với Buổi 7: form gần như giữ nguyên nhưng `submitOrder` giờ `await api.post('/orders', orderPayload)`; sau thành công **không** reset form tại chỗ mà `clearCart()` rồi `router.push({ name: 'orders' })` để người dùng thấy ngay đơn vừa tạo.

### Bước 15. Tạo `src/views/LoginView.vue`

```vue
<script setup>
import { reactive, ref, inject } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import api from '../services/api'
import { useAuth } from '../stores/auth'

const route = useRoute()
const router = useRouter()
const notify = inject('notify')
const { saveSession } = useAuth()

const form = reactive({ email: '', password: '' })
const errors = ref([])       // lỗi kiểm tra dữ liệu phía client
const error = ref('')        // lỗi trả về từ server / sai thông tin đăng nhập
const submitting = ref(false)

// Tài khoản demo có sẵn trong db.json – bấm để điền nhanh khi học
const demoAccounts = [
  { label: '👤 Sinh viên', email: 'sv@fpt.edu.vn', password: '123456' },
  { label: '🛠️ Quản trị viên', email: 'admin@vueshop.vn', password: 'admin123' },
]

function fillDemo(account) {
  form.email = account.email
  form.password = account.password
  errors.value = []
  error.value = ''
}

function validateForm() {
  const list = []
  if (!/^\S+@\S+\.\S+$/.test(form.email)) list.push('Email không đúng định dạng.')
  if (form.password.length < 6) list.push('Mật khẩu phải có ít nhất 6 ký tự.')
  return list
}

async function handleLogin() {
  errors.value = validateForm()
  error.value = ''
  if (errors.value.length > 0) return

  submitting.value = true
  try {
    // DEMO: json-server lọc theo query string.
    // Thực tế: POST /auth/login qua HTTPS, mật khẩu được băm và KHÔNG trả về client.
    const users = await api.get('/users', {
      params: { email: form.email.trim(), password: form.password },
    })

    if (users.length === 0) {
      error.value = 'Email hoặc mật khẩu không đúng.'
      return
    }

    // Không lưu password vào phiên người dùng
    const { password: _password, ...safeUser } = users[0]
    const token = `fake-jwt-${safeUser.id}-${Date.now()}`   // demo; backend thật cấp JWT thật
    saveSession(token, safeUser)
    notify(`Xin chào ${safeUser.name}! Đăng nhập thành công.`)

    // Quay lại trang người dùng muốn vào trước khi bị guard chặn
    const redirect = typeof route.query.redirect === 'string' ? route.query.redirect : null
    router.replace(redirect || { name: 'home' })
  } catch (err) {
    error.value = err.message
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <section class="py-5">
    <div class="container" style="max-width: 480px">
      <div class="card border-0 shadow-sm">
        <div class="card-body p-4">
          <h1 class="h4 fw-bold mb-1">🔐 Đăng nhập VueShop</h1>
          <p class="text-muted small mb-3">Đăng nhập để đặt hàng và xem lịch sử đơn hàng của bạn.</p>

          <!-- Có query.redirect: giải thích vì sao bị chuyển tới đây -->
          <div v-if="route.query.redirect" class="alert alert-info small py-2">
            Bạn cần đăng nhập để tiếp tục tới
            <code>{{ route.query.redirect }}</code>.
          </div>

          <!-- Lỗi kiểm tra dữ liệu -->
          <div v-if="errors.length > 0" class="alert alert-warning py-2" role="alert">
            <ul class="mb-0 small">
              <li v-for="e in errors" :key="e">{{ e }}</li>
            </ul>
          </div>

          <!-- Lỗi đăng nhập / lỗi API -->
          <div v-if="error" class="alert alert-danger py-2 small" role="alert">
            ⚠️ {{ error }}
          </div>

          <form novalidate @submit.prevent="handleLogin">
            <div class="mb-3">
              <label for="loginEmail" class="form-label">Email</label>
              <input
                id="loginEmail"
                v-model.trim="form.email"
                type="email"
                class="form-control"
                placeholder="ban@example.com"
                autocomplete="username"
                required
              >
            </div>

            <div class="mb-3">
              <label for="loginPassword" class="form-label">Mật khẩu</label>
              <input
                id="loginPassword"
                v-model="form.password"
                type="password"
                class="form-control"
                placeholder="Ít nhất 6 ký tự"
                autocomplete="current-password"
                required
              >
            </div>

            <button type="submit" class="btn btn-primary w-100" :disabled="submitting">
              <span v-if="submitting" class="spinner-border spinner-border-sm me-2" aria-hidden="true"></span>
              {{ submitting ? 'Đang đăng nhập...' : 'Đăng nhập' }}
            </button>
          </form>

          <hr class="my-4">

          <p class="small fw-semibold mb-2">🎓 Tài khoản demo (bấm để điền nhanh):</p>
          <div class="d-flex flex-wrap gap-2">
            <button
              v-for="account in demoAccounts"
              :key="account.email"
              type="button"
              class="btn btn-sm btn-outline-success"
              @click="fillDemo(account)"
            >
              {{ account.label }}
            </button>
          </div>
          <p class="small text-muted mt-2 mb-0">
            <code>sv@fpt.edu.vn / 123456</code> · <code>admin@vueshop.vn / admin123</code>
          </p>

          <p class="small text-center mt-3 mb-0">
            <RouterLink :to="{ name: 'home' }" class="link-success">← Về trang chủ</RouterLink>
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
```

> ⚠️ **Đây là cách đăng nhập chỉ dùng cho học tập.** Mật khẩu bị gửi trên URL query và json-server trả lại cả mật khẩu. Khi làm dự án thật: dùng `POST /auth/login` qua HTTPS, mật khẩu được băm (bcrypt/argon2), backend trả về token (JWT) có thời hạn, không bao giờ trả `password`; cân nhắc lưu token trong cookie `HttpOnly` để hạn chế XSS. Ngoài ra, lưu ý phân biệt **xác thực** (bạn là ai) với **phân quyền** (bạn được làm gì — ví dụ `user.role === 'admin'` mới xem trang quản trị, có thể thêm `meta.requiresAdmin` và kiểm tra trong `beforeEach`).

### Bước 16. Tạo `src/views/OrdersView.vue`

Trang được guard bảo vệ nên chắc chắn đã có `user`. Chỉ gọi API lấy đơn có `userId` của người đang đăng nhập (json-server lọc theo query), sắp xếp mới nhất lên đầu.

```vue
<script setup>
import { ref, onMounted } from 'vue'
import api from '../services/api'
import { formatPrice } from '../utils/format'
import { useAuth } from '../stores/auth'

const { user } = useAuth()

const orders = ref([])
const loading = ref(true)
const error = ref('')

// Bảng ánh xạ trạng thái → nhãn + class badge Bootstrap
const statusMap = {
  pending: { label: 'Chờ xử lý', cls: 'bg-warning text-dark' },
  confirmed: { label: 'Đã xác nhận', cls: 'bg-info text-dark' },
  processing: { label: 'Đang xử lý', cls: 'bg-info text-dark' },
  shipping: { label: 'Đang giao hàng', cls: 'bg-primary' },
  delivered: { label: 'Đã giao', cls: 'bg-success' },
  cancelled: { label: 'Đã hủy', cls: 'bg-danger' },
}

const paymentLabels = {
  cod: 'Thanh toán khi nhận hàng (COD)',
  bank: 'Chuyển khoản ngân hàng',
  momo: 'Ví MoMo',
}

function statusOf(status) {
  return statusMap[status] || { label: status || 'Không rõ', cls: 'bg-secondary' }
}

function formatDate(value) {
  return value ? new Date(value).toLocaleString('vi-VN') : '—'
}

async function loadOrders() {
  loading.value = true
  error.value = ''
  try {
    // json-server lọc theo trường userId → chỉ trả đơn của người dùng hiện tại
    const list = await api.get('/orders', { params: { userId: user.value?.id } })
    // Sắp xếp đơn mới nhất lên đầu (copy mảng trước khi sort)
    orders.value = [...list].sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(loadOrders)
</script>

<template>
  <section class="py-4">
    <div class="container">
      <div class="d-flex flex-wrap align-items-end justify-content-between gap-2 mb-3">
        <div>
          <h1 class="h3 fw-bold mb-1">📦 Đơn hàng của tôi</h1>
          <p class="text-muted mb-0">Xin chào {{ user?.name }} — đây là các đơn bạn đã đặt tại VueShop.</p>
        </div>
        <RouterLink :to="{ name: 'products' }" class="btn btn-sm btn-outline-success">
          + Mua thêm sản phẩm
        </RouterLink>
      </div>

      <!-- Đang tải -->
      <div v-if="loading" class="text-center py-5">
        <div class="spinner-border text-success" role="status" aria-hidden="true"></div>
        <p class="mt-3 text-muted mb-0">Đang tải đơn hàng...</p>
      </div>

      <!-- Lỗi -->
      <div v-else-if="error" class="alert alert-danger d-flex flex-wrap align-items-center justify-content-between gap-2">
        <span>⚠️ {{ error }}</span>
        <button type="button" class="btn btn-sm btn-outline-danger" @click="loadOrders">Thử lại</button>
      </div>

      <!-- Chưa có đơn nào -->
      <div v-else-if="orders.length === 0" class="alert alert-secondary">
        Bạn chưa có đơn hàng nào.
        <RouterLink :to="{ name: 'products' }" class="alert-link">Bắt đầu mua sắm →</RouterLink>
      </div>

      <!-- Danh sách đơn -->
      <template v-else>
        <article v-for="order in orders" :key="order.id" class="card border-0 shadow-sm mb-3">
          <div class="card-header bg-body-tertiary d-flex flex-wrap align-items-center justify-content-between gap-2">
            <div>
              <span class="fw-bold">Đơn #{{ order.id }}</span>
              <span class="text-muted small ms-2">🕒 {{ formatDate(order.createdAt) }}</span>
            </div>
            <span class="badge" :class="statusOf(order.status).cls">{{ statusOf(order.status).label }}</span>
          </div>

          <div class="card-body">
            <div class="row g-3">
              <div class="col-lg-7">
                <h2 class="h6 fw-semibold mb-2">Sản phẩm</h2>
                <ul class="list-unstyled small mb-0">
                  <li
                    v-for="item in order.items"
                    :key="item.id"
                    class="d-flex justify-content-between gap-2 border-bottom py-1"
                  >
                    <span>{{ item.name }} <span class="text-muted">× {{ item.quantity }}</span></span>
                    <span class="text-nowrap fw-semibold">{{ formatPrice(item.price * item.quantity) }}</span>
                  </li>
                </ul>
              </div>

              <div class="col-lg-5">
                <h2 class="h6 fw-semibold mb-2">Giao hàng &amp; thanh toán</h2>
                <p class="small mb-1">
                  <strong>{{ order.customer?.fullName }}</strong> · {{ order.customer?.phone }}
                </p>
                <p class="small text-muted mb-1">📍 {{ order.customer?.address }}</p>
                <p class="small mb-1">💳 {{ paymentLabels[order.payment] || order.payment }}</p>
                <p v-if="order.note" class="small text-muted mb-0">📝 {{ order.note }}</p>

                <hr class="my-2">
                <div class="small d-flex justify-content-between">
                  <span>Tạm tính</span><span>{{ formatPrice(order.subtotal) }}</span>
                </div>
                <div v-if="order.discount > 0" class="small d-flex justify-content-between text-success">
                  <span>Giảm giá</span><span>−{{ formatPrice(order.discount) }}</span>
                </div>
                <div class="small d-flex justify-content-between">
                  <span>Phí giao hàng</span>
                  <span v-if="order.shippingFee === 0" class="text-success">Miễn phí</span>
                  <span v-else>{{ formatPrice(order.shippingFee) }}</span>
                </div>
                <div class="d-flex justify-content-between fw-bold mt-1">
                  <span>Tổng cộng</span><span class="text-success">{{ formatPrice(order.total) }}</span>
                </div>
              </div>
            </div>
          </div>
        </article>
      </template>
    </div>
  </section>
</template>
```

> 💡 Vì api.js dùng json-server lọc theo query, đơn của người dùng này không hiện ở người dùng khác: đăng nhập `sv@fpt.edu.vn` → đặt hàng → thấy đơn với `userId: 1`; đăng xuất, đăng nhập `admin@vueshop.vn` → danh sách trống cho tới khi admin đặt đơn (id 2). Trong ứng dụng thật, backend phải tự xác định người dùng từ token chứ không tin `userId` client gửi lên.

### Bước 17. Tạo `src/views/NotFoundView.vue`

```vue
<template>
  <section class="py-5">
    <div class="container text-center py-5">
      <p class="display-1 fw-bold text-success mb-0">404</p>
      <h1 class="h3 fw-bold">Không tìm thấy trang bạn yêu cầu</h1>
      <p class="text-muted mb-4">
        Đường dẫn có thể đã thay đổi hoặc bạn gõ nhầm địa chỉ. Hãy quay về trang chủ
        hoặc xem danh sách sản phẩm của VueShop.
      </p>
      <div class="d-flex flex-wrap justify-content-center gap-2">
        <RouterLink :to="{ name: 'home' }" class="btn btn-primary">Về trang chủ</RouterLink>
        <RouterLink :to="{ name: 'products' }" class="btn btn-outline-success">Xem sản phẩm</RouterLink>
      </div>
    </div>
  </section>
</template>
```

### Bước 18. Kiểm tra tổng thể toàn bộ luồng

Chạy `npm run api` (terminal 1) và `npm run dev` (terminal 2), mở http://localhost:5173. Nên xóa `localStorage` cũ (DevTools → Application → Local Storage → xóa hết) trước khi kiểm tra.

> 🧩 **Thay đổi so với Buổi 10:** phần "thẻ sản phẩm nổi bật" (chọn sản phẩm nổi bật, chọn màu nhấn, công tắc ẩn/hiện mô tả, bảng thông số) đã được **lược bỏ khỏi `HomeView`** để trang chủ tập trung vào hero – Flash Sale – 8 sản phẩm bán chạy – InfoTabs – cam kết. Kiến thức tương ứng vẫn nằm trong dự án: bảng thông số `v-for` object được dùng lại ở `ProductDetailView`, còn `ProductCard` vẫn nhận prop `accentColor` có mặc định nên vẫn tái sử dụng được.

**A. Điều hướng & Router**

| Kịch bản | Thao tác | Kết quả mong đợi |
|---|---|---|
| Trang chủ | Mở `/` | Hero, đồng hồ Flash Sale đếm lùi, 8 sản phẩm bán chạy (Sony, Anker, HyperX, Xiaomi C400...), tab Thông tin hữu ích, cam kết; tab trình duyệt `Trang chủ – VueShop` |
| Chuyển trang không reload | Bấm "Sản phẩm" trên menu | URL đổi `/products`, view đổi, biểu tượng spinner trên tab trình duyệt không quay; mục "Sản phẩm" được tô đậm (`active-class`), "Trang chủ" không còn đậm (nhờ `exact-active-class`) |
| Giữ state giữa các trang | Ở `/products` bấm "Thêm vào giỏ" 2 lần → sang `/cart` | Badge `Giỏ hàng (2)` trên header đúng; sang trang khác vẫn đúng → state dùng chung nhờ store |
| Giỏ hàng bền sau F5 | Ở `/cart` nhấn F5 | Giỏ vẫn còn 2 sản phẩm; DevTools → Local Storage có `vueshop_cart` |
| Tiêu đề tab | Lần lượt vào `/products`, `/products/1`, `/cart` | `Sản phẩm – VueShop`; `Tên sản phẩm – VueShop` (do ProductDetailView ghi đè); `Giỏ hàng – VueShop` |
| Cuộn lên đầu | Ở `/products` cuộn xuống cuối rồi bấm chi tiết một sản phẩm | Trang chi tiết mở ở vị trí đầu trang (`scrollBehavior`) |
| 404 | Gõ tay `/khong-ton-tai` | `NotFoundView`: 404 + nút về trang chủ / sản phẩm |

**B. Chi tiết sản phẩm**

| Kịch bản | Kết quả mong đợi |
|---|---|
| Xem chi tiết | Bấm ảnh hoặc tên Sony WH-1000XM5 ở trang chủ/sản phẩm → URL `/products/1` | Ảnh, nhãn Âm thanh/Hàng mới/-20%, tên, rating, giá `5.990.000 ₫` kèm giá cũ, mô tả, tồn kho, bộ chọn số lượng, bảng 4 thông số, mục "Có thể bạn cũng thích" (HyperX Cloud II, JBL Charge 5 — cùng danh mục Âm thanh, trừ chính nó) |
| Sản phẩm hết hàng | Mở `/products/5` (Logitech, stock 0) | Không có bộ chọn số lượng, nút "Tạm hết hàng" bị disable; mục sản phẩm liên quan vẫn hiện Keychron K2 (cùng danh mục Bàn phím & Chuột) |
| Số lượng | Ở `/products/1` bấm `+` 15 lần | Số lượng tối đa là 12 (= `stock`); bấm `−` không xuống dưới 1 |
| Thêm với số lượng | Chọn số lượng 3 ở `/products/1` → "Thêm vào giỏ" | Toast "Đã thêm 3 ... vào giỏ hàng."; badge giỏ tăng thêm 3; ô số lượng quay về 1 |
| Sản phẩm liên quan | Từ sản phẩm liên quan bấm "Thêm vào giỏ" | Toast xanh, badge giỏ tăng; bấm vào ảnh/tên sản phẩm liên quan → sang trang chi tiết mới (view tạo lại nhờ `:key` trên RouterView) |
| ID không tồn tại | Gõ `/products/999` | Alert đỏ "Không tìm thấy dữ liệu (404)." + nút **Thử lại** + nút **← Về danh sách sản phẩm** (Bước 11) |
| Mất API | Tắt `npm run api` rồi F5 `/products/1` | Alert đỏ "Không kết nối được máy chủ..."; bật lại API, bấm **Thử lại** → tải đúng |

**C. Giỏ hàng & phân quyền**

| Kịch bản | Kết quả mong đợi |
|---|---|
| Tăng/giảm/xóa | Ở `/cart` bấm `+`, `−`, `Xóa` trên `CartItem` | Số lượng, thành tiền, tạm tính, tổng cộng đổi ngay; giảm từ 1 → xóa dòng; toast hiện theo `{ ok, message, type }` |
| Mã giảm giá | Nhập `vueshop10`, Enter | Toast xanh, dòng "Giảm giá (VUESHOP10)" = 10% tạm tính, tổng cộng giảm theo; ô nhập được xóa trắng |
| Mã sai | Nhập `ABC` | Toast vàng `Mã "ABC" không hợp lệ.` |
| Esc | Gõ gì đó trong ô mã rồi nhấn Esc | Ô nhập trống |
| Xóa tất cả | Bấm "Xóa toàn bộ giỏ hàng" → Cancel / OK | Cancel giữ nguyên; OK giỏ trống, hiện thông báo giỏ trống, localStorage `vueshop_cart` thành `[]` |
| Chưa đăng nhập – bấm đặt hàng | Giỏ có hàng, chưa đăng nhập, bấm "Tiến hành đặt hàng →" | Bị guard chặn → chuyển tới `/login?redirect=/checkout`; thông báo xanh "Bạn cần đăng nhập để tiếp tục tới /checkout." |
| Chưa đăng nhập – vào `/orders` | Gõ tay `/orders` | Chuyển tới `/login?redirect=/orders` |
| Đăng nhập – kiểm tra dữ liệu | Bỏ trống form, bấm "Đăng nhập" | Alert vàng liệt kê lỗi email / mật khẩu ít nhất 6 ký tự; không gọi API |
| Đăng nhập – sai mật khẩu | Nhập `sv@fpt.edu.vn` / `sai123` | Alert đỏ "Email hoặc mật khẩu không đúng." |
| Đăng nhập nhanh | Bấm nút "👤 Sinh viên" rồi bấm "Đăng nhập" | Ô nhập được điền `sv@fpt.edu.vn / 123456`; đăng nhập thành công → toast "Xin chào Nguyễn Văn Sinh Viên! Đăng nhập thành công."; chuyển tới `/checkout` (vì có `redirect`); header hiện `👋 Nguyễn Văn Sinh Viên` + nút **Đăng xuất**, có menu **Đơn hàng**, mất nút **Đăng nhập** |
| Phiên đăng nhập | Mở DevTools → Local Storage | Có `vueshop_token` = `fake-jwt-1-...` và `vueshop_user` (JSON có id, email, name, role, phone, address — **không có `password`**) |
| F5 giữ phiên | Nhấn F5 ở `/checkout` | Vẫn ở `/checkout`, không bị đẩy ra trang đăng nhập; header vẫn hiện tên người dùng |
| Đã đăng nhập vào `/login` | Gõ `/login` khi đang đăng nhập | Guard đưa về trang chủ |
| Nút demo trong form | Bấm nút "🛠️ Quản trị viên" | Chỉ điền form, **không** tự submit (nhờ `type="button"`) |

**D. Đặt hàng & đơn hàng**

| Kịch bản | Kết quả mong đợi |
|---|---|
| Form điền sẵn | Đăng nhập sinh viên, có 1 sản phẩm trong giỏ, vào `/checkout` | Họ tên, SĐT, email, địa chỉ đã điền sẵn từ tài khoản; tóm tắt đơn bên phải liệt kê sản phẩm, tạm tính, phí ship (Miễn phí nếu ≥ 500.000₫), tổng cộng |
| Giỏ trống | Xóa giỏ rồi vào `/checkout` | Alert vàng "Giỏ hàng đang trống nên chưa thể đặt hàng." + link chọn sản phẩm |
| Đặt hàng thành công | Nhập mã `VUESHOP10` ở giỏ trước đó, điền lần lượt hợp lệ, tick đồng ý, bấm "Đặt hàng" | Nút "Đang đặt hàng..." → toast xanh "Đặt hàng thành công! Mã đơn #1." → chuyển sang `/orders`; đơn #1 hiện đầu danh sách, badge vàng **Chờ xử lý**, đúng danh sách sản phẩm, giảm giá, phí ship, tổng cộng, phương thức thanh toán, ghi chú; giỏ hàng về 0; `localStorage.vueshop_cart` = `[]` |
| Kiểm tra API | Mở `http://localhost:3001/orders` | Có đơn `id: 1`, `userId: 1`, `coupon: "VUESHOP10"`, `discount` > 0, `status: "pending"`, `customer` đầy đủ |
| Tách dữ liệu theo người dùng | Bấm "Đăng xuất" → đăng nhập admin (`admin@vueshop.vn / admin123`) → vào **Đơn hàng** | Danh sách trống (chưa có đơn `userId: 2`); header hiện `👋 Quản trị viên VueShop`; localStorage `vueshop_token` đổi thành `fake-jwt-2-...` |
| Admin đặt hàng | Admin thêm sản phẩm, đặt hàng | Đơn mới có `userId: 2`; danh sách admin chỉ thấy đơn của admin, không thấy đơn #1 của sinh viên |
| Đăng xuất | Bấm **Đăng xuất** | Về `/`, header hiện lại nút **Đăng nhập**, mất menu **Đơn hàng**; `vueshop_token`, `vueshop_user` bị xóa; vào `/orders` bị đưa về `/login?redirect=/orders`; giỏ hàng vẫn được giữ (vì `vueshop_cart` không phụ thuộc đăng nhập) |
| Giữ chức năng cũ | Bấm "🔔 Nhận tin khuyến mãi" ở footer, "📄 Chính sách mua hàng", nút đổi theme Sáng/Tối | Toast, modal chính sách, theme tối vẫn hoạt động như Buổi 9–10 |

> ⚠️ **Lỗi thường gặp**
> - Quên `app.use(router)` trong `main.js` → `<RouterLink>`/`<RouterView>` không được nhận diện, giao diện trắng hoặc cảnh báo *"Failed to resolve component: RouterLink"*.
> - Dùng `<a href="/products">` thay cho `<RouterLink>` → trang tải lại toàn bộ (mất SPA), hoặc tệ hơn là đường dẫn không tồn tại khi chạy ở chế độ file/hosting chưa cấu hình.
> - Copy ví dụ Vue Router 3 (`mode: 'history'`, `new VueRouter(...)`) → Vue Router 4 báo lỗi; đúng phải là `createRouter({ history: createWebHistory(), routes })`.
> - Nhầm `useRoute` và `useRouter`: `route.push` không tồn tại; `router.query`/`router.params` cũng không có. `useRoute()` = đọc thông tin route hiện tại; `useRouter()` = điều hướng (`push/replace/back`).
> - Quên `props: true` trên route `/products/:id` nhưng view lại `defineProps({ id: ... })` → `id` là `undefined`, gọi `/products/undefined` → lỗi 404. Lưu ý param route luôn là **chuỗi** (`props.id === '1'`, không phải `1`).
> - Trong guard viết `if (to.meta.requiresAuth && !isAuthenticated)` (quên `.value`) → `isAuthenticated` là một object `ComputedRef` luôn truthy → guard không bao giờ chuyển hướng. Trong `.js` thường phải dùng `.value`; trong `<template>` thì không.
> - Guard quên `return` trước route location: `if (...) { { name: 'login', ... } }` (đưa vào block vô nghĩa) → guard trả `undefined` = cho phép đi tiếp, trang vẫn vào được `/checkout`.
> - Quên khai báo `meta: { requiresAuth: true }` cho `/orders` hoặc `/checkout` → guard không kích hoạt, người chưa đăng nhập vẫn vào được.
> - Trong `CartView` viết `const cart = useCart()` rồi template dùng `items`, `total`... (không tồn tại) hoặc `cart.items.length` (không unwrap → `undefined`). Phải destructure các ref ra biến riêng như Bước 13, hoặc dùng `cart.items.value` trong script.
> - Khai báo `const items = ref([])` **bên trong** hàm `useCart()` thay vì ngoài phạm vi module → mỗi component gọi `useCart()` nhận một giỏ hàng **khác nhau**: badge header không khớp trang giỏ, dữ liệu localStorage bị ghi đè lẫn nhau. State dùng chung phải nằm ngoài hàm.
> - Trong `stores/cart.js` dùng `watch(items, () => localStorage.setItem(...))` **không có `{ deep: true }`** → sửa `item.quantity` (thuộc tính bên trong object) không được lưu, F5 số lượng quay về cũ. Vì vậy cần `{ deep: true }`.
> - Đặt `localStorage.getItem` mà không `try/catch` → dữ liệu hỏng trong localStorage làm cả app trắng xóa lúc khởi động. `loadItems`/`loadUser` đã bọc `try/catch`.
> - Lưu cả object `users[0]` vào localStorage (còn trường `password`) → lộ mật khẩu trong trình duyệt và token. Luôn tách bỏ `password` trước khi lưu như `const { password: _password, ...safeUser } = users[0]`.
> - Viết `router.push(route.query.redirect)` mà `redirect` là `undefined` → lỗi; phải kiểm tra kiểu `typeof route.query.redirect === 'string'` rồi mới dùng, không thì về `{ name: 'home' }`. Cũng nên dùng `router.replace` sau khi đăng nhập để nút Back không quay lại trang login.
> - Nút bấm phụ trong `<form>` (nút điền nhanh tài khoản demo, nút xem mật khẩu...) không ghi `type="button"` → mặc định là `submit`, bấm vào sẽ gửi form luôn.
> - Dùng `notify` (inject) trong `stores/cart.js` hoặc `router/index.js` → ngoài component không có `inject` hoạt động như mong đợi; giữ đúng kiến trúc: store trả về kết quả, view gọi `notify`.
> - Bỏ `:key="$route.fullPath"` trên `<RouterView>` rồi thắc mắc vì sao từ `/products/1` sang `/products/2` trang không tải lại; ngược lại, nếu giữ `key` mà muốn giữ state form khi đổi query thì cần cân nhắc bỏ `key` và tự `watch` route.
> - Trong `AppHeader`, `active-class="text-white-50"` cho link Trang chủ làm nó luôn đậm ở mọi trang (vì `/` là tiền tố của mọi URL) → cần `exact-active-class` như code hoặc đặt `active-class` trống cho link trang chủ.
> - Quên import một view trong `router/index.js` (với lazy import là đường dẫn sai chính tả) → lỗi *"Failed to fetch dynamically imported module"* chỉ hiện khi vào đúng route đó.
> - Chạy thử bản build tĩnh rồi F5 ở `/products` bị 404 của server → không phải lỗi code; đó là hệ quả của `createWebHistory`, sẽ xử lý bằng `_redirects` ở Buổi 12.

### ✅ Checklist cuối buổi

- [ ] Đã cài `vue-router@4`, `main.js` có `.use(router)`; tồn tại `src/router/index.js` với đủ 8 route (kể cả `/:pathMatch(.*)*` đặt cuối), lazy import, `meta.title`, `meta.requiresAuth` cho `/checkout` và `/orders`, `props: true` cho `/products/:id`, `scrollBehavior` cuộn lên đầu.
- [ ] Guard `beforeEach`: chưa đăng nhập vào route bảo vệ → `{ name: 'login', query: { redirect: to.fullPath } }`; đã đăng nhập vào `/login` → về `home`. `afterEach` cập nhật `document.title`.
- [ ] `stores/cart.js`: state ở phạm vi module; lưu/đọc `vueshop_cart` (có `try/catch`, `watch` `deep: true`); `useCart()` trả các computed (`itemCount, subtotal, discountAmount, shippingFee, total`) và action (`addToCart, increase, decrease, removeFromCart, clearCart, applyCoupon`) trả `{ ok, message, type }` hoặc `null`.
- [ ] `stores/auth.js`: đọc/ghi `vueshop_token`, `vueshop_user`; `useAuth()` trả `token, user, isAuthenticated, saveSession, logout`.
- [ ] `App.vue` chỉ còn khung: `AppHeader` – `<RouterView :key="$route.fullPath" />` – `AppFooter` – `BaseModal` – `AppToast`, vẫn `provide('notify', notify)`.
- [ ] `AppHeader`: dùng `useCart`, `useAuth`, `useRouter`; menu Giỏ hàng có `itemCount`; menu Đơn hàng chỉ hiện khi đăng nhập; nút Đăng nhập / tên người dùng + Đăng xuất; đổi theme hoạt động.
- [ ] `ProductCard` bọc ảnh và tên bằng `RouterLink` tới `product-detail` (truyền `params.id`).
- [ ] `HomeView`: hero + Flash Sale (ẩn/hiện được) + 8 sản phẩm bán chạy qua `ProductGrid` + `InfoTabs` + cam kết; loading/error/Thử lại.
- [ ] `ProductsView`: tải sản phẩm + danh mục song song; đầy đủ bộ lọc và `resetFilters`; `ProductGrid` + scoped slot.
- [ ] `ProductDetailView`: prop `id` required; tải sản phẩm + sản phẩm liên quan (cùng danh mục, trừ chính nó, tối đa 4); loading / lỗi (có Thử lại + về danh sách) / chi tiết; bộ chọn số lượng giới hạn 1..`stock`; bảng thông số; sản phẩm liên quan; cập nhật `document.title`.
- [ ] `CartView`: destructure `useCart`; dùng `CartItem`; tăng/giảm/xóa/xóa tất cả (có confirm); mã `VUESHOP10`; tóm tắt đơn; nút tới `/checkout`; trạng thái giỏ trống.
- [ ] `CheckoutView`: điền sẵn từ `user`; `validateOrder()`; `POST /orders` có `userId`, `coupon`, `discount`; nút disable khi `submitting`; thành công thì `clearCart()` + chuyển `/orders`; thất bại thì toast đỏ và giữ giỏ.
- [ ] `LoginView`: validate client; gọi `GET /users`; sai → "Email hoặc mật khẩu không đúng."; thành công → bỏ `password`, tạo token demo, `saveSession`, toast, `router.replace` tới `redirect` hoặc `home`; có nút điền nhanh 2 tài khoản demo (`type="button"`).
- [ ] `OrdersView`: đang tải / lỗi + Thử lại / trống / danh sách đơn của riêng người dùng; badge trạng thái, nhãn phương thức thanh toán, định dạng ngày `vi-VN`, tổng tiền.
- [ ] `NotFoundView` cho URL không tồn tại.
- [ ] Đã chạy qua toàn bộ bảng kiểm tra ở Bước 18, không có lỗi/cảnh báo trong Console.

---

## 🧠 Tóm tắt buổi học

- **SPA + Vue Router**: `<RouterView>` hiển thị view khớp route, `<RouterLink>` chuyển trang không reload; dùng `createRouter` + `createWebHistory()` (không dùng `createMemoryHistory` cho app thật) + `.use(router)`; `useRoute()` để đọc (`params`, `query`, `meta`), `useRouter()` để điều hướng (`push`, `replace`, `back`).
- **Route nâng cao**: route động `:id` với `props: true` (param luôn là chuỗi); route lazy `() => import(...)`; route 404 `/:pathMatch(.*)*` đặt cuối; `meta` chứa `title`, `requiresAuth`; `scrollBehavior` cuộn lên đầu; `afterEach` cập nhật `document.title`.
- **Navigation guard**: `router.beforeEach((to, from) => ...)` trả về `true/undefined` (đi tiếp), `false` (hủy), hoặc route location (chuyển hướng). Kết hợp `to.meta.requiresAuth` + `isAuthenticated.value` để bảo vệ trang; nhớ `redirect` query để quay lại sau đăng nhập.
- **Xác thực**: kiểm tra người dùng → lưu token + user (đã bỏ password) vào `localStorage` → interceptor trong `api.js` tự gắn `Authorization` → F5 vẫn giữ đăng nhập nhờ khởi tạo state từ `localStorage` → đăng xuất xóa sạch. Đây là mô hình demo; thực tế dùng HTTPS, POST login, JWT thật, cân nhắc cookie `HttpOnly`, phân quyền theo `role`.
- **Store composable**: state khai báo ngoài hàm `useCart()`/`useAuth()` để mọi component dùng chung; destructure các ref khi dùng trong view; store trả kết quả, view gọi `notify`; `watch` `deep: true` để tự lưu giỏ hàng vào `localStorage`.

## 📝 Bài tập về nhà

1. **Đồng bộ bộ lọc với URL:** trong `ProductsView`, đọc `route.query.category` lúc mount để đặt `selectedCategory`; khi người dùng đổi select danh mục, gọi `router.replace({ query: { ...route.query, category: value || undefined } })` để URL phản ánh bộ lọc (F5 hoặc chia sẻ link vẫn giữ danh mục). Lưu ý vuốt lại `:key` trên `RouterView` hoặc `watch(() => route.query.category, ...)` cho phù hợp.
2. **Chi tiết đơn hàng:** thêm route `/orders/:id` (name `order-detail`, `meta.requiresAuth`) và component `OrderDetailView.vue`: gọi `api.get('/orders/' + id)`, kiểm tra `order.userId === user.value.id`; nếu không phải đơn của mình hiển thị cảnh báo "Bạn không có quyền xem đơn này." và không hiển thị dữ liệu. Ở `OrdersView` thêm nút "Xem chi tiết" cho từng đơn.
3. **Phân quyền admin:** tạo `AdminView.vue` cho route `/admin` với `meta: { requiresAuth: true, requiresAdmin: true }`; hiển thị bảng danh sách `users` (không có password) gọi từ API. Cập nhật `beforeEach`: nếu `to.meta.requiresAdmin && user.value?.role !== 'admin'` thì chuyển về trang chủ (hoặc trang `/403`). Kiểm tra: sinh viên bị chặn, admin vào được.
4. **"Mua ngay":** trong `ProductDetailView`, thêm nút "Mua ngay" bên cạnh "Thêm vào giỏ hàng": thêm đúng số lượng đang chọn vào giỏ (bỏ qua toast lỗi nếu có) rồi `router.push({ name: 'checkout' })` (nếu chưa đăng nhập, guard sẽ tự chuyển sang login kèm `redirect=/checkout`).
5. **Ghi nhớ vị trí cuộn:** nâng cấp `scrollBehavior(to, from, savedPosition)` để khi bấm Back/Forward trả về `savedPosition` (vị trí cũ), còn điều hướng mới vẫn `{ top: 0 }`.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Phân biệt `useRouter()` và `useRoute()`. Cho ví dụ mỗi loại một dòng.</summary>
`useRouter()` trả về **đối tượng router** dùng để điều hướng: `const router = useRouter(); router.push({ name: 'cart' })`. `useRoute()` trả về **route hiện tại** (reactive) để đọc thông tin: `const route = useRoute(); console.log(route.params.id, route.query.redirect, route.meta.title)`. Nhớ: router không có `params/query`; route không có `push`.
</details>

<details>
<summary>2. Vì sao `items` của giỏ hàng phải khai báo ở phạm vi module (ngoài hàm `useCart`) và vì sao view cần destructure khi dùng?</summary>
Nếu khai báo `const items = ref([])` bên trong hàm `useCart()`, mỗi lần component gọi `useCart()` sẽ tạo một `ref` mới → mỗi view có giỏ hàng riêng, badge trên header không khớp trang giỏ hàng và dữ liệu `localStorage` bị ghi đè. Khai báo ngoài hàm → tất cả các lần gọi dùng chung một state. Còn destructure `const { items, total } = useCart()` để đưa các ref ra biến cấp cao nhất trong `<script setup>`; template chỉ tự unwrap ref ở cấp cao nhất đó, không unwrap khi nằm lồng trong object (như `cart.items`).
</details>

<details>
<summary>3. Viết ngắn gọn một global guard bảo vệ các route có `meta.requiresAuth` và giải thích các giá trị trả về.</summary>
```js
router.beforeEach((to) => {
  const { isAuthenticated } = useAuth()
  if (to.meta.requiresAuth && !isAuthenticated.value) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```
Trả về `undefined`/`true` → tiếp tục điều hướng; `false` → hủy; trả về một route location (object/chuỗi) → chuyển hướng sang route đó. Cần `.value` vì đây là file `.js` thường (không phải template).
</details>

<details>
<summary>4. Vì sao dùng `createWebHistory()` cần cấu hình SPA fallback khi deploy, còn `createWebHashHistory()` thì không?</summary>
`createWebHistory()` đổi URL thật (`/products`, `/cart`) bằng History API. Khi F5 hoặc mở trực tiếp các URL này, trình duyệt gửi request tới server; nếu server tĩnh không có file/thư mục tương ứng sẽ trả 404. Cần cấu hình server trả `index.html` cho mọi đường dẫn (ví dụ Netlify: file `public/_redirects` chứa `/* /index.html 200`; Nginx: `try_files $uri $uri/ /index.html`). `createWebHashHistory()` để phần route sau dấu `#` (ví dụ `/#/products`) — trình duyệt không gửi phần sau `#` lên server nên F5 luôn tải lại `index.html`, không cần fallback, nhưng URL kém đẹp và không tốt cho SEO.
</details>

<details>
<summary>5. Giải thích luồng đăng nhập của VueShop từ lúc bấm nút đến khi quay lại trang đang muốn vào. Vì sao phải bỏ `password` trước khi lưu?</summary>
Người dùng vào `/checkout` khi chưa đăng nhập → guard chuyển tới `/login?redirect=/checkout`. Tại `LoginView`, kiểm tra hợp lệ phía client rồi gọi `GET /users?email=...&password=...`; rỗng → báo lỗi, ngược lại tách bỏ trường `password` để lấy `safeUser`, tạo token demo, gọi `saveSession(token, safeUser)` (ghi state + `localStorage` `vueshop_token`, `vueshop_user`), hiện toast và `router.replace(route.query.redirect || { name: 'home' })` → quay lại `/checkout`. Guard cho phép đi tiếp vì `isAuthenticated` giờ là `true`. Bỏ `password` vì `localStorage` đọc được bằng JavaScript bất kỳ (kể cả script độc hại nếu có XSS); lưu mật khẩu ở đó là lộ thông tin đăng nhập. Trong dự án thật, backend cũng không bao giờ trả password về client.
</details>

