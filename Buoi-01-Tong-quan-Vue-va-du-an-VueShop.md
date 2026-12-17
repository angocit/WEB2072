# BUỔI 01 — TỔNG QUAN VUE.JS, MÔI TRƯỜNG & DỰ ÁN VUESHOP

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 1 – Tổng quan Framework Vue.js
> **Dự án:** VueShop – Website bán hàng công nghệ (khởi tạo project & khung trang chủ)

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Trình bày được khái niệm framework, Vue.js và lý do sử dụng Vue.js.
- Giải thích được mô hình MVVM và cách Vue đồng bộ dữ liệu giữa Model – View.
- Cài đặt môi trường Node.js, tạo project Vue 3 bằng Vite, chạy dev server.
- Mô tả được cấu trúc một project Vue và vai trò của `main.js`, `App.vue`, SFC.
- Nhúng Bootstrap vào project và viết được template đầu tiên với cú pháp nội suy `{{ }}`.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có | (bắt đầu dự án) |
| Học được hôm nay | Project VueShop chạy được, khung trang chủ tĩnh |
| Sẽ dùng ở buổi sau | `src/data/products.js`, các component được tách từ `App.vue` |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 1.1 Framework là gì?

- **Framework** là bộ công cụ lập trình cung cấp sẵn cấu trúc, quy ước và thư viện để xây dựng ứng dụng.
- Lợi ích: tổ chức – quản lý mã nguồn tốt hơn, tiết kiệm thời gian/công sức, cải thiện tốc độ tải và phản hồi.

| Loại | Ví dụ | Vai trò |
|---|---|---|
| Framework JS (front-end) | Vue.js, React, Angular | Xây dựng giao diện, quản lý state, routing |
| Framework CSS | Bootstrap, Tailwind | Hệ thống class giao diện dựng sẵn |
| Meta-framework | Nuxt.js (dựa trên Vue) | SSR/SSG, routing tự động (Buổi 12) |

### 1.2 Vue.js là gì?

- Vue (phát âm /vjuː/, như “view”) là **framework JavaScript dùng để xây dựng giao diện người dùng (UI)**.
- Cú pháp đơn giản, thân thiện với người mới; dùng **Virtual DOM** để tối ưu hiệu năng.
- Bốn lý do nên dùng VueJS:
  1. **HTML/CSS/JS tách biệt** rõ ràng trong từng component.
  2. **Reactive Data Binding** – dữ liệu đổi thì giao diện tự cập nhật.
  3. **Single-File Components (SFC)** – mỗi component là một file `.vue`.
  4. **Làm việc tốt với Back-end** – gọi API dễ dàng (Axios, fetch).

**Lịch sử:** tạo bởi Evan You (cựu nhân viên Google), bắt đầu năm 2013, ra mắt bản chính thức năm 2014. Tại thời điểm biên soạn slide (7/2024) phiên bản mới nhất là **3.4.33**; hiện nay Vue 3.5+ đã phổ biến.

### 1.3 Vue hoạt động như thế nào? — Mô hình MVVM

```
        Data Bindings (Model → View)
Model  ─────────────────────────────►  View
(dữ liệu)  ◄──────────────────────────  (giao diện)
        DOM Listeners (sự kiện → Model)
             ViewModel (Vue lo phần trung gian)
```

- **View:** giao diện người dùng (template HTML).
- **Model:** nơi chứa dữ liệu (state).
- **ViewModel:** lớp trung gian gồm **Data Bindings** (đưa dữ liệu ra View) và **DOM Listeners** (bắt sự kiện trên DOM để cập nhật Model).
- Trong Vue, lập trình viên **không thao tác DOM trực tiếp** mà chỉ khai báo dữ liệu và ràng buộc; Vue tự đồng bộ.

### 1.4 Cấu trúc một Single-File Component (SFC)

```vue
<script setup>
// 1. Logic: khai báo dữ liệu, hàm xử lý
const message = 'Xin chào VueShop'
</script>

<template>
  <!-- 2. Giao diện: HTML + cú pháp Vue -->
  <h1>{{ message }}</h1>
</template>

<style scoped>
/* 3. Giao diện: CSS chỉ áp dụng cho component này */
h1 { color: #2f855a; }
</style>
```

| Khối | Vai trò |
|---|---|
| `<script setup>` | Khai báo và sử dụng dữ liệu/logic theo Composition API (Vue 3) |
| `<template>` | Định nghĩa cấu trúc giao diện bằng HTML |
| `<style scoped>` | CSS chỉ áp dụng cho component hiện tại |

### 1.5 Môi trường phát triển và tạo project

- **Node.js** (tải tại nodejs.org): môi trường chạy JavaScript ngoài trình duyệt, là nền tảng của `npm` và Vite.
- **Vitejs:** công cụ tạo project Vue cơ bản, hiệu suất cao, do chính tác giả Vue tạo ra.
- **Hai cách tạo ứng dụng Vue:**

| Cách | Khi nào dùng | Cách làm |
|---|---|---|
| CDN | Học thử, trang nhỏ | Nhúng `<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>` vào `index.html` |
| NPM + Vite | Dự án thực tế | `npm create vue@latest vue-shop` → `npm install` → `npm run dev` |

**Các lệnh quan trọng:**

```bash
npm create vue@latest vue-shop   # tạo project, hỏi các tính năng tùy chọn
cd vue-shop
npm install                      # cài các thư viện (tạo thư mục node_modules)
npm run dev                      # chạy dev server (mặc định http://localhost:5173)
npm run build                    # build bản production vào thư mục dist/
```

> 💡 Khi `create-vue` hỏi, chọn **No** cho TypeScript, JSX, Vue Router, Pinia, Vitest, E2E, ESLint. Ta sẽ tự cài Vue Router ở Buổi 11 và Pinia không dùng trong học phần này.

**Cấu trúc project sau khi tạo:**

| Thành phần | Vai trò |
|---|---|
| `src/` | Chứa mã nguồn chính của ứng dụng |
| `src/components/` | Các component con |
| `src/main.js` | Điểm vào: tạo app, nhúng CSS/thư viện, mount |
| `src/App.vue` | **Root component** – thành phần gốc, điểm khởi đầu của cây component |
| `vite.config.js` | File cấu hình Vite |
| `package.json` | Khai báo dependencies và script |
| `node_modules/` | Thư viện đã cài (không sửa, không nộp lên Git) |
| `index.html` | Trang HTML duy nhất chứa `<div id="app"></div>` |

### 1.6 Tạo application instance & root component

- Mọi ứng dụng Vue bắt đầu bằng việc tạo một **application instance** với `createApp()`.
- Root component (thường là `App.vue`) được truyền vào `createApp` và chứa toàn bộ component con.

```js
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')   // gắn ứng dụng vào <div id="app"> trong index.html
```

### 1.7 Cú pháp template cơ bản

- Vue dùng cú pháp mẫu dựa trên HTML, cho phép **liên kết khai báo** giữa DOM và dữ liệu.
- Ràng buộc cơ bản nhất là **text interpolation** với cú pháp “mustache” hai dấu ngoặc nhọn:

```vue
<span>Message: {{ msg }}</span>
<p>Giá: {{ price }} VNĐ</p>
<p>Trạng thái: {{ isOpen ? 'Đang mở cửa' : 'Đã đóng' }}</p>
```

- Bên trong `{{ }}` là **biểu thức JavaScript** (phép toán, toán tử ba ngôi, gọi hàm…), Vue tự tính lại khi dữ liệu thay đổi.

**Các directive sẽ học ở các buổi sau:**

| Directive | Buổi | Công dụng |
|---|---|---|
| `v-bind` (`:`) | 2 | Ràng buộc thuộc tính HTML |
| `v-model` | 3, 7 | Ràng buộc hai chiều |
| `v-if / v-else-if / v-else / v-show` | 4 | Hiển thị có điều kiện |
| `v-for` | 5 | Lặp danh sách |
| `v-on` (`@`) | 6 | Lắng nghe sự kiện |

### 1.8 Nhúng Bootstrap

Bootstrap là framework CSS cung cấp sẵn hệ thống grid, nút, form, alert, badge… giúp dựng giao diện nhanh.

```bash
npm i bootstrap
```

```js
// src/main.js – thêm 2 dòng sau trước khi mount
import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
```

---

## 💻 PHẦN 2 — THỰC HÀNH: KHỞI TẠO DỰ ÁN VUESHOP

### Bước 1. Kiểm tra môi trường

Mở Terminal (PowerShell/CMD) và kiểm tra:

```bash
node -v     # cần Node 18+ (khuyến nghị 20+)
npm -v
```

Nếu chưa có, tải và cài Node.js LTS tại https://nodejs.org.

### Bước 2. Tạo project

Chạy lần lượt trong thư mục làm việc (ví dụ `D:\Hoc\WEB2072`):

```bash
npm create vue@latest vue-shop
```

Khi được hỏi, chọn **No** cho tất cả tính năng (TypeScript, JSX, Vue Router, Pinia, Testing, ESLint).

```bash
cd vue-shop
npm install
npm run dev
```

Mở trình duyệt tại **http://localhost:5173** – nếu thấy trang mặc định của Vue là thành công.

### Bước 3. Cài Bootstrap và dọn project

```bash
npm i bootstrap
```

- Xóa `src/components/HelloWorld.vue`, `src/components/TheWelcome.vue`, `src/components/icons/`, `src/assets/vue.svg`, `src/assets/logo.svg` (các file mẫu không dùng).
- Xóa nội dung `src/style.css` và thay bằng CSS nền tảng của VueShop:

```css
/* src/style.css */
:root {
  --vs-primary: #2f855a;
  --vs-primary-dark: #1b4d3a;
  --vs-bg: #f6f8f7;
}
body {
  background-color: var(--vs-bg);
  color: #222b33;
  font-family: "Segoe UI", system-ui, -apple-system, "Helvetica Neue", Arial, sans-serif;
}
a { text-decoration: none; }
.btn-primary {
  --bs-btn-bg: var(--vs-primary);
  --bs-btn-border-color: var(--vs-primary);
  --bs-btn-hover-bg: var(--vs-primary-dark);
  --bs-btn-hover-border-color: var(--vs-primary-dark);
}
.btn-outline-primary {
  --bs-btn-color: var(--vs-primary);
  --bs-btn-border-color: var(--vs-primary);
  --bs-btn-hover-bg: var(--vs-primary);
  --bs-btn-hover-border-color: var(--vs-primary);
}
.hero-section {
  background: linear-gradient(135deg, #1b4d3a 0%, #2f855a 60%, #4fae82 100%);
  color: #fff;
}
.product-img { height: 200px; object-fit: contain; background: #fff; padding: 12px; }
```

Cập nhật `src/main.js`:

```js
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'

import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
import './style.css'

createApp(App).mount('#app')
```

Đổi `<title>` trong `index.html` thành `VueShop – Cửa hàng công nghệ`.

### Bước 4. Viết khung trang chủ tĩnh trong `App.vue`

Thay toàn bộ `src/App.vue` bằng nội dung sau (lưu ý: chưa dùng `v-for`, `v-if`, chỉ dùng nội suy `{{ }}` và HTML/Bootstrap):

```vue
<script setup>
const shop = {
  name: 'VueShop',
  slogan: 'Công nghệ chính hãng – Giá tốt mỗi ngày',
  hotline: '1900 1234',
  email: 'cskh@vueshop.vn',
  address: '123 Nguyễn Văn Cừ, TP. Hồ Chí Minh',
}

const categories = ['Âm thanh', 'Bàn phím & Chuột', 'Màn hình', 'Phụ kiện', 'Thiết bị thông minh']
const committed = true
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
        <a href="#categories" class="btn btn-light btn-lg text-success fw-semibold">Mua sắm ngay</a>
      </div>
    </section>

    <!-- DANH MỤC (tĩnh) -->
    <section id="categories" class="py-5">
      <div class="container">
        <h2 class="h4 fw-bold mb-4">Danh mục sản phẩm</h2>
        <div class="row g-3">
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3"><div class="fs-2">🎧</div>{{ categories[0] }}</div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3"><div class="fs-2">⌨️</div>{{ categories[1] }}</div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3"><div class="fs-2">🖥️</div>{{ categories[2] }}</div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3"><div class="fs-2">🔌</div>{{ categories[3] }}</div>
          </div>
          <div class="col-6 col-md-4 col-lg">
            <div class="card h-100 text-center p-3"><div class="fs-2">⌚</div>{{ categories[4] }}</div>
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

> ⚠️ **Lỗi thường gặp**
> - Quên `npm install` trước khi `npm run dev` → báo lỗi thiếu package.
> - Đặt ngoặc nhọn bên trong thuộc tính (ví dụ `href="{{ link }}"`) → sai cú pháp, phải dùng `v-bind` (học ở Buổi 2).
> - Tên project có dấu/khoảng trắng gây lỗi khi tạo project.

### Bước 5. Kiểm tra kết quả

Mở http://localhost:5173, sửa thử `shop.slogan` trong `App.vue` và lưu file → giao diện tự cập nhật (hot reload).

### ✅ Checklist cuối buổi

- [ ] `node -v` hiển thị Node 18+.
- [ ] Project `vue-shop` chạy được tại `localhost:5173`.
- [ ] `main.js` import Bootstrap CSS + JS, `style.css`.
- [ ] `App.vue` hiển thị header, hero, 5 danh mục, cam kết, footer với dữ liệu từ `shop` và `categories`.
- [ ] Biết chỉ ra đâu là Model, View, ViewModel trong đoạn code vừa viết.

---

## 🧠 Tóm tắt buổi học

- Vue.js là framework JavaScript xây dựng UI, hoạt động theo mô hình **MVVM**, dùng **Virtual DOM**.
- Project Vue 3 tạo bằng Vite (`npm create vue@latest`), chạy bằng `npm run dev`.
- `main.js` tạo app bằng `createApp(App).mount('#app')`; `App.vue` là root component gồm 3 khối `script` – `template` – `style`.
- Cú pháp nền tảng đầu tiên: nội suy `{{ biểu_thức }}`; Bootstrap được nhúng qua `npm i bootstrap` + import trong `main.js`.

## 📝 Bài tập về nhà

1. Đổi thông tin cửa hàng thành thông tin cá nhân/nhóm (tên shop, hotline, địa chỉ) và thêm câu khẩu hiệu riêng.
2. Thêm một danh mục mới vào mảng `categories` và hiển thị thêm thẻ danh mục tương ứng.
3. Tìm hiểu: vì sao phải `import './style.css'` trong `main.js`? Thử xóa dòng đó và quan sát.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Framework khác gì thư viện? Nêu 3 lợi ích của framework.</summary>
Framework cung cấp bộ khung hoàn chỉnh (cấu trúc, quy ước, công cụ) còn thư viện chỉ là tập hàm tiện ích bạn tự lắp ghép. Lợi ích: quản lý mã nguồn tốt hơn, tiết kiệm thời gian, tăng tốc độ tải/phản hồi.
</details>

<details>
<summary>2. Trong mô hình MVVM của Vue, Data Bindings và DOM Listeners thuộc thành phần nào?</summary>
Cả hai thuộc ViewModel. Data Bindings: Model → View; DOM Listeners: sự kiện trên DOM → cập nhật Model.
</details>

<details>
<summary>3. `createApp(App).mount('#app')` làm gì?</summary>
Tạo application instance với root component là App.vue và gắn ứng dụng vào phần tử có id="app" trong index.html.
</details>

<details>
<summary>4. Vì sao nói "Vue không cần thao tác DOM trực tiếp"?</summary>
Vì Vue dùng cơ chế reactivity + Virtual DOM: ta chỉ thay đổi dữ liệu, Vue tự tính toán và cập nhật DOM tối thiểu.
</details>
