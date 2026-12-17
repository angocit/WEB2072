# BUỔI 12 — GIỚI THIỆU NUXT.JS & TRIỂN KHAI DỰ ÁN VUE LÊN NETLIFY

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 8 – Giới thiệu framework Nuxt – Deploying
> **Dự án:** VueShop – Build bản production, cấu hình SPA fallback, đưa code lên GitHub, đưa VueShop lên Netlify, (tùy chọn) đưa API json-server lên Render và làm quen nhanh với Nuxt 3

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Hiểu **Nuxt.js** là gì (meta-framework trên Vue.js) và ba chế độ render: **CSR**, **SSR**, **SSG**.
- Phân biệt rõ ưu – nhược điểm của CSR và SSR; so sánh Vue.js (SPA) với Nuxt.js để chọn công cụ phù hợp cho từng loại website.
- Nhận diện cấu trúc thư mục Nuxt, routing dựa trên file trong `pages/`, cách dùng `<NuxtPage />`, `<NuxtLink>`, `useHead`.
- Chuẩn bị một dự án Vue để triển khai: kiểm tra `.env`, `npm run build`, thử `npm run preview`, hiểu `dist/` và SPA fallback bằng `_redirects`.
- Đưa mã nguồn lên **GitHub**, kết nối Netlify với GitHub để tự động build – deploy và khai báo biến môi trường `VITE_API_URL`.
- Tổng kết toàn khóa: checklist nghiệm thu, README, các hướng phát triển tiếp theo.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 11) | VueShop là SPA hoàn chỉnh: 8 route với Vue Router, giỏ hàng lưu `localStorage`, đăng nhập/lưu phiên, đặt hàng và xem đơn theo người dùng, toast + modal, gọi API json-server ở `http://localhost:3001` |
| Học được hôm nay | `public/_redirects`, `npm run build` → `dist/`, `npm run preview`; Git + GitHub; kết nối Netlify (build `npm run build`, publish `dist`, biến môi trường `VITE_API_URL`); kiến thức nền về Nuxt.js để định hướng sau khóa |
| Sau khóa học | Tự nâng cấp: Pinia, backend thật (JWT), TypeScript, Nuxt SSR/SSG cho website cần SEO, domain riêng, CI/CD |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 12.1 Nuxt.js là gì?

- **Nuxt.js** là một **meta-framework** xây dựng **trên nền Vue.js**: ta vẫn viết component `.vue` (SFC), `ref`, `computed`, `v-for`, `v-if`... như các buổi trước, nhưng Nuxt bổ sung sẵn những thứ một ứng dụng thực tế luôn cần: routing theo file, render phía server, quản lý SEO, cấu hình build, server API...
- Slide định nghĩa: Nuxt giúp xây dựng ứng dụng Vue có khả năng **render từ phía server (SSR)** và **tạo trang web tĩnh (SSG)**, đồng thời vẫn hỗ trợ **SPA**.
- Ba chế độ render:
  - **CSR / SPA (Client-Side Rendering)**: server chỉ trả một khung HTML rỗng + file JS; trình duyệt tải JS, chạy Vue và mới dựng nội dung. Đây chính là cách VueShop đang hoạt động (Vue 3 + Vite).
  - **SSR (Server-Side Rendering)**: mỗi khi người dùng yêu cầu trang, server chạy Vue để tạo **HTML đầy đủ nội dung** rồi gửi về; sau đó JS được tải về để trang trở nên tương tác (quá trình **hydration**).
  - **SSG (Static Site Generation)**: các trang được **render sẵn tại thời điểm build** thành HTML tĩnh, đem đưa lên CDN/hosting tĩnh. Nội dung có thể được lấy từ API/CMS lúc build (nên "tĩnh" không có nghĩa là nội dung viết tay cố định — slide ghi "tạo trang web tĩnh từ nội dung động" theo nghĩa này). Có thể kết hợp: một số trang tĩnh, một số trang SSR.
- Về phiên bản: **Nuxt 3** chạy trên Vue 3 + Vite (là phiên bản dùng trong học phần); Nuxt 2 (Vue 2, Webpack) đã cũ. Một số tên gọi trên slide (Vuex, thư mục `store`) thuộc Nuxt 2; Nuxt 3 khuyến nghị **Pinia** hoặc composable `useState()` có sẵn.

```
  Nuxt.js = Vue 3 + Vite + (Router tự động theo file) + (SSR/SSG) + (SEO) + (server API) + (auto-import)
```

### 12.2 Lợi ích khi sử dụng Nuxt.js

Theo slide và thực tế Nuxt 3:

| # | Lợi ích | Giải thích ngắn |
|---|---|---|
| 1 | **Server-Side Rendering (SSR)** | HTML đầy đủ ngay lần đầu → nhanh, tốt cho SEO |
| 2 | **Static Site Generation (SSG)** | `nuxt generate` xuất HTML tĩnh, deploy lên CDN rẻ và nhanh |
| 3 | **Routing tự động** | Mỗi file trong `pages/` là một route, không cần viết mảng `routes` như Vue Router |
| 4 | **Tích hợp quản lý state** | Nuxt 3: `useState()` built-in, Pinia module sẵn (Nuxt 2 dùng Vuex) |
| 5 | **Middleware** | Chạy trước khi vào trang (kiểm tra đăng nhập...) — tương tự `beforeEach` của Vue Router nhưng khai báo theo file |
| 6 | **Plugin & Module** | Mở rộng bằng module chính thức (`@nuxtjs/seo`, `@nuxt/image`, `@pinia/nuxt`...) |
| 7 | **Quản lý cấu hình dễ** | Tập trung ở `nuxt.config.ts`; `runtimeConfig` + biến môi trường cho cả client và server |
| 8 | **Hỗ trợ API (server routes)** | Thư mục `server/api/*.ts` biến Nuxt thành full-stack, gọi `/api/products` ngay trong cùng project |
| 9 | **SEO & Meta tags** | `useHead()`, `useSeoMeta()` đổi `<title>`, description, Open Graph... theo từng trang, hoạt động với SSR |
| 10 | **Tối ưu tốc độ & DX** | Code splitting, prefetch link, auto-import component/composable, tree-shaking, tối ưu ảnh |

### 12.3 So sánh Nuxt.js và Vue.js

| Tiêu chí | Vue.js (Vue 3 + Vite – như VueShop) | Nuxt.js (dựa trên Vue 3) |
|---|---|---|
| Kiểu framework | Front-end (SPA) | Meta-framework/Front-end (có thể full-stack với `server/`) |
| Routing | Cấu hình thủ công trong `router/index.js` | Tự động theo file trong `pages/` |
| SSR | Không hỗ trợ sẵn (mặc định CSR; muốn có phải tự dựng hoặc dùng thêm plugin như `vite-ssg`) | Hỗ trợ mặc định, SSR mỗi request |
| SEO | Khó tối ưu hơn (bot thấy HTML gần như rỗng nếu chỉ CSR) | Tối ưu nhờ SSR/SSG + `useSeoMeta` |
| Cấu trúc thư mục | Tự do theo quy ước nhóm | Chuẩn hóa: `pages/`, `components/`, `layouts/`, `middleware/`, `plugins/`... |
| Ứng dụng phù hợp | Web app dùng "nặng" sau đăng nhập: quản lý, dashboard, bán hàng, hệ thống nội bộ — hoặc nơi SEO không quan trọng | Website cần SEO và tốc độ lần đầu: tin tức, blog, landing page, thương mại điện tử |
| Hiệu suất (cảm nhận) | Phụ thuộc SPA, lần tải đầu cần chờ JS | Nhanh hơn ở lần đầu nhờ HTML render sẵn (SSR/SSG) |
| Học/phức tạp | Gọn, dễ kiểm soát | Nhiều khái niệm hơn (SSR, hydration, client vs server) |

> 💡 **Vậy VueShop có sai không khi làm bằng Vue thuần?** Không. VueShop có nhiều tương tác sau đăng nhập (giỏ hàng, đặt hàng, đơn hàng cá nhân), SEO không phải là tiêu chí quyết định, nên SPA Vue 3 là lựa chọn hợp lý và đơn giản để học nền tảng. Nếu muốn trang sản phẩm được Google index tốt hơn, có thể chuyển sang Nuxt (SSR) hoặc SSG các trang sản phẩm — phần lõi component, store vẫn dùng lại được gần như nguyên vẹn.

### 12.4 CSR – SSR – SSG: hoạt động thế nào?

**a) Client-Side Rendering (CSR)**

1. Trình duyệt tải file HTML gần như rỗng, chỉ có `<div id="app"></div>` và `<script src="app.js">`.
2. Trình duyệt tải JS, Vue chạy, gọi API (nếu có), rồi mới tạo nội dung vào DOM.
3. Người dùng lần đầu có thể thấy trang trắng/khung chờ; nhấn `Ctrl+U` (View Source) chỉ thấy `div id="app"` rỗng.

```html
<!-- index.html của ứng dụng Vue (CSR) -->
<!DOCTYPE html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <title>VueShop</title>
  </head>
  <body>
    <!-- Vue sẽ render vào đây sau khi JavaScript chạy -->
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

**b) Server-Side Rendering (SSR)**

1. Trình duyệt yêu cầu trang; server render component Vue, gọi API cần thiết, gửi về **HTML hoàn chỉnh có nội dung**.
2. Trình duyệt hiển thị nội dung ngay (nên bot tìm kiếm đọc được); sau đó tải JS để gắn tương tác (hydration) mà không re-render lại từ đầu.

```html
<!-- HTML server trả về cho trình duyệt khi dùng SSR -->
<div id="__nuxt">
  <div id="app">
    <h1>VueShop</h1>
    <p>Tai nghe, bàn phím cơ, màn hình chính hãng...</p>
  </div>
</div>
<!-- JavaScript tải sau để trang có thể tương tác -->
```

**c) Static Site Generation (SSG)**

Các trang đã được render sẵn từ lúc build thành các file `.html`, `.js`, `.css`; khi người dùng truy cập, server tĩnh/CDN chỉ việc trả file có sẵn — nhanh nhất, rẻ nhất, không cần server render theo từng request. Phù hợp blog, landing page, tài liệu, trang sản phẩm ít thay đổi (rebuild khi có nội dung mới).

> 💡 Cách tự kiểm chứng: ở VueShop đang chạy `npm run dev`, bấm `Ctrl+U` xem View Source → trong `<div id="app"></div>` gần như không có nội dung (nội dung do JS chèn sau). Với một trang Nuxt SSR, View Source sẽ thấy đầy đủ thẻ `<h1>`, `<p>`...

### 12.5 Tại sao dùng SSR? Bảng chọn chế độ render

**Lợi ích của SSR (theo slide):**

1. **Tải trang nhanh** – người dùng thấy nội dung ngay vì HTML đã có sẵn nội dung.
2. **Tối ưu SEO** – bot tìm kiếm crawl được nội dung ngay, cải thiện thứ hạng.
3. **Trải nghiệm người dùng tốt** – giảm thời gian chờ, nội dung hiện sớm (cải thiện LCP).
4. **Quản lý trạng thái/tái sử dụng dữ liệu** – dữ liệu tải trên server có thể chuyển thẳng xuống client.
5. **Bảo mật** – giữ bí mật thông tin nhạy cảm (API key, gọi API nội bộ) ở phía server.
6. **Tương thích** – trang vẫn có nội dung cơ bản cho trình duyệt yếu/thiết bị cũ không chạy tốt JS.

**Nhược điểm cần biết:** server phải render theo từng request → tốn CPU, cấu hình phức tạp hơn; TTFB (thời gian byte đầu tiên) có thể chậm hơn CSR tải file tĩnh; dễ gặp lỗi *hydration mismatch* khi một số API chỉ có ở trình duyệt (`window`, `document`, `localStorage`, `Date.now()`) làm lệch kết quả server – client.

| Tiêu chí | CSR (Vue + Vite) | SSR (Nuxt) | SSG (Nuxt generate) |
|---|---|---|---|
| HTML ban đầu | Rỗng (`<div id="app"></div>`) | Đầy đủ nội dung | Đầy đủ nội dung (tạo lúc build) |
| Bot tìm kiếm đọc được nội dung | Khó | Có | Có |
| Tốc độ hiển thị lần đầu | Chậm hơn (chờ JS) | Nhanh | Nhanh nhất |
| Chi phí server | Thấp (chỉ hosting tĩnh/CDN) | Cao hơn (server chạy Node mỗi request) | Thấp (hosting tĩnh/CDN) |
| Dữ liệu thay đổi liên tục | Tốt (gọi API phía client) | Tốt (render mỗi request) | Cần rebuild khi dữ liệu đổi |
| Trường hợp điển hình | Dashboard, web app sau đăng nhập, VueShop | E-commerce, blog lớn, tin tức | Blog, landing page, tài liệu |

### 12.6 Cài đặt và cấu trúc Nuxt 3

**Cài đặt (demo trên lớp):**

```bash
npx nuxi@latest init nuxt-demo     # tạo dự án Nuxt mới
cd nuxt-demo
npm i
npm run dev                          # http://localhost:3000
```

**Cấu trúc thư mục (Nuxt 3 – theo slide, điều chỉnh theo thực tế):**

| Thư mục/File | Vai trò |
|---|---|
| `app.vue` | Component gốc của ứng dụng; thường chứa `<NuxtLayout><NuxtPage /></NuxtLayout>` |
| `pages/` | Mỗi file `.vue` trong đây tự động sinh thành một route |
| `components/` | Component Vue tái sử dụng, được **auto-import** (không cần viết `import` khi dùng) |
| `layouts/` | Khung trang (header/footer chung...) dùng qua `<NuxtLayout>` |
| `middleware/` | Hàm chạy trước khi vào trang (kiểm tra đăng nhập, phân quyền...) |
| `plugins/` | Đăng ký thêm tính năng/thư viện khi khởi động app |
| `composables/` | Hàm như `useAuth`, `useCart` — auto-import |
| `server/` | API nội bộ (`server/api/products.get.ts` → `/api/products`), cấu hình server |
| `public/` | File tĩnh phục vụ nguyên trạng (`favicon.ico`, ảnh, `_redirects`...) |
| `nuxt.config.ts` | Cấu hình chính: modules, css, runtimeConfig, `ssr: true/false`... |
| `store/` (Nuxt 2, Vuex) | Nuxt 3 dùng Pinia (`@pinia/nuxt`) hoặc `useState()`; slide ghi "store: các module Vuex" |
| `assets/` | CSS/ảnh cần xử lý qua bundler |

> 🧩 **Lưu ý phiên bản:** Slide được viết theo Nuxt 2/3 với `app.vue`, `pages/` ở thư mục gốc. Nuxt 4 (2025) gom các thư mục ứng dụng vào trong `app/` (`app/app.vue`, `app/pages/...`); nếu cài Nuxt phiên bản mới nhất, hãy xem cấu trúc thực tế được tạo ra. Nguyên lý file-based routing, `<NuxtPage>`, `<NuxtLink>` vẫn không đổi.

**Routing dựa trên file (`pages/`) – Nuxt dùng Vue Router ở bên dưới nhưng tự sinh route:**

| File trong `pages/` | Route tương ứng |
|---|---|
| `pages/index.vue` | `/` |
| `pages/about.vue` | `/about` |
| `pages/products/index.vue` | `/products` |
| `pages/products/[id].vue` | `/products/:id` (đọc `route.params.id`) |
| `pages/[...slug].vue` | mọi đường dẫn còn lại (giống route 404 của Vue Router) |

```vue
<!-- app.vue -->
<template>
  <div>
    <header>
      <nav>
        <NuxtLink to="/">Trang chủ</NuxtLink> |
        <NuxtLink to="/about">Giới thiệu</NuxtLink> |
        <NuxtLink to="/products/1">Sản phẩm 1</NuxtLink>
      </nav>
    </header>

    <!-- Nơi Nuxt chèn component theo route hiện tại (tương đương RouterView) -->
    <NuxtPage />
  </div>
</template>
```

```vue
<!-- pages/index.vue -->
<script setup>
useHead({ title: 'Trang chủ – Nuxt Demo' })
</script>

<template>
  <main>
    <h1>Xin chào Nuxt 3!</h1>
    <p>Trang này được render trên server (SSR) nên Ctrl+U sẽ thấy ngay nội dung.</p>
  </main>
</template>
```

```vue
<!-- pages/about.vue -->
<template>
  <main>
    <h1>Giới thiệu</h1>
    <p>Nuxt.js là meta-framework dựa trên Vue.js.</p>
  </main>
</template>
```

```vue
<!-- pages/products/[id].vue -->
<script setup>
const route = useRoute()
useHead({ title: `Sản phẩm ${route.params.id} – Nuxt Demo` })
</script>

<template>
  <main>
    <h1>Chi tiết sản phẩm #{{ route.params.id }}</h1>
    <NuxtLink to="/">← Về trang chủ</NuxtLink>
  </main>
</template>
```

- `<NuxtPage />` tương đương `<RouterView />`, `<NuxtLink>` tương đương `<RouterLink>` — nhưng Nuxt **tự import** nên không cần khai báo route cũng không cần import trong từng file.
- Nuxt auto-import cả các API Vue thường dùng (`ref`, `computed`, `onMounted`...), composable trong `composables/` và component trong `components/`. Khi làm quen với Nuxt, nên biết mình đang dùng auto-import — vẫn có thể viết import tường minh nếu muốn.
- **Build Nuxt:** `npm run build` tạo thư mục `.output/` (`.output/server/index.mjs` để chạy server SSR, `.output/public` chứa tài nguyên tĩnh); `npx nuxt generate` tạo bản tĩnh trong `.output/public`. Khác với Vite của Vue thuần: thư mục build là **`dist/`**.

### 12.7 Triển khai (Deploy) – từ GitHub đến Netlify

- **Deploy (triển khai)** là quá trình đưa ứng dụng từ mã nguồn trên máy thành phiên bản chạy thật mà người dùng truy cập được qua Internet.
- **Build production** (`npm run build` với Vite): gộp, rút gọn (minify), tree-shake mã thừa, tách mã theo route (code splitting), băm tên file (`index-abc123.js`) để cache lâu dài → kết quả là thư mục tĩnh `dist/` (gồm `index.html`, `assets/`, và mọi thứ chép từ `public/`).
- **Netlify** là nền tảng triển khai hosting tĩnh + CI/CD theo mô hình JAMstack (JavaScript, APIs, Markup): kết nối GitHub → mỗi lần push lên nhánh `main`, Netlify tự chạy build và xuất bản phiên bản mới; có HTTPS và tên miền tạm miễn phí, hỗ trợ cấu hình redirect.

**Quy trình chuẩn (6 bước chính):**

```
1. Chuẩn bị project Vue (chạy tốt local, .env đúng, .gitignore sạch)
2. Tạo/kiểm tra build local: npm run build → dist/ → npm run preview
3. Thêm public/_redirects để xử lý SPA fallback khi F5 ở route con
4. Đưa mã nguồn lên GitHub
5. Netlify ← GitHub: New site from Git → repo → Build command: npm run build
   → Publish directory: dist → thêm biến môi trường VITE_API_URL → Deploy
6. Kiểm tra site online: đổi URL, F5, đặt hàng; mỗi push sau đó tự deploy lại
```

**Vấn đề quan trọng nhất của SPA khi deploy – SPA fallback:**

- VueShop dùng `createWebHistory()` nên URL là `/products/1`, `/cart`... Khi người dùng bấm F5 ở `/products/1`, trình duyệt yêu cầu Netlify tìm file `/products/1` — không có file vật lý nào như vậy (trên hosting chỉ có `index.html` và `assets/`), nên Netlify trả **404**.
- Cách sửa: thêm file `public/_redirects` (Vite sẽ chép vào `dist/_redirects` khi build) với nội dung:

```text
/*    /index.html   200
```

Nghĩa là: mọi đường dẫn (`/*`) sẽ **rewrite nội bộ** trả về `/index.html` với mã `200`, giữ nguyên URL trên trình duyệt; Vue Router đọc URL đó và render đúng view. (Đây không phải chuyển hướng `301` — nếu dùng `301`, thanh địa chỉ bị đổi hết về `/`.)

**Biến môi trường trên Netlify:**

- `VITE_API_URL` là biến **lúc build**: Vite nhúng giá trị vào bundle JS. Vì vậy khai báo biến trong Netlify → Site configuration → Environment variables rồi phải **redeploy** (Deploy → Trigger deploy → Clear cache and deploy site) thì mới có hiệu lực.
- Không đặt bí mật (mật khẩu, secret key) vào biến `VITE_*`: mọi người dùng đều xem được giá trị trong mã nguồn JS gửi xuống trình duyệt.
- Khi chạy local ở chế độ production (`npm run preview`), Vite vẫn đọc `.env` (`VITE_API_URL=http://localhost:3001`) vì `vite preview` chạy trên máy cá nhân. Trên Netlify, không có json-server của máy bạn → biến môi trường phải trỏ tới một API **online**.

**API cho bản deploy – đưa json-server lên Render (tùy chọn nhưng nên làm để demo đủ chức năng):**

- Trang Netlify chỉ là các file tĩnh; gọi `http://localhost:3001` từ trình duyệt người khác sẽ trỏ tới máy của họ → mọi request thất bại. Cần một API công khai:
  - Cách nhanh nhất: tạo repository `vueshop-api` trên GitHub chứa `db.json` + `package.json` (để `json-server@0.17.4` trong `dependencies`), deploy dạng **Web Service** trên Render, Start Command: `npx json-server --watch db.json --port $PORT --host 0.0.0.0`. Render cấp URL HTTPS dạng `https://vueshop-api-xxxx.onrender.com`.
  - Lưu ý gói miễn phí của Render: service **ngủ** sau thời gian không truy cập (request đầu tiên có thể chậm 30–50 giây) và dữ liệu ghi vào `db.json` có thể **mất khi service khởi động lại** (hệ thống file tạm) — chấp nhận được với dự án học tập, không dùng cho sản phẩm thật.
  - Có thể thay bằng các dịch vụ mock API khác (mockapi.io, Railway, Fly.io...) hoặc tự viết backend bằng Express/Node + database thật.
- Chỉ dùng giao thức **HTTPS** cho URL API khi frontend chạy trên Netlify (HTTPS); nếu dùng API `http://...` sẽ bị trình duyệt chặn do *mixed content*.

---

## 💻 PHẦN 2 — THỰC HÀNH: BUILD & DEPLOY VUESHOP LÊN NETLIFY

> Tiếp tục project `vue-shop` sau Buổi 11. Cần chuẩn bị: tài khoản GitHub (bắt buộc), tài khoản Netlify đăng nhập bằng GitHub (miễn phí), tài khoản Render nếu muốn API online (miễn phí). Terminal 1 vẫn chạy `npm run api` khi làm việc ở máy.

### Bước 1. Rà soát dự án trước khi build

Kiểm tra lần lượt:

1. `npm run api` và `npm run dev` chạy ổn; đi qua nhanh các luồng chính: trang chủ, `/products`, chi tiết, giỏ hàng (F5 còn hàng), đăng nhập, đặt hàng, `/orders`, 404.
2. Thư mục `src/data/` đã xóa (hoặc chắc chắn không còn file nào import nó). Dự án không còn dữ liệu tĩnh trùng với `db.json`.
3. Tìm trong `src/` chuỗi `localhost:3001`: chỉ được xuất hiện duy nhất ở giá trị dự phòng trong `src/services/api.js`; địa chỉ chính thức lấy từ `.env`:

```ini
# .env
VITE_API_URL=http://localhost:3001
```

Tạo thêm file `.env.example` (để người khác biết cần biến gì, không chứa giá trị bí mật):

```ini
# .env.example
VITE_API_URL=http://localhost:3001
```

4. Mở `.gitignore` kiểm tra có ít nhất các dòng sau (file mẫu của `create-vue` đã có):

```gitignore
node_modules
dist
dist-ssr
*.local
.DS_Store
```

Không ignore `db.json` (cần dữ liệu mẫu cho API). Không commit thư mục `dist/` vì Netlify sẽ tự build lại.
5. **Kiểm tra chữ hoa/chữ thường của đường dẫn import:** trên Windows tên file không phân biệt hoa thường nên `import ProductCard from './components/productcard.vue'` vẫn chạy; nhưng môi trường build của Netlify (Linux) **phân biệt hoa thường** → build lỗi *"Could not resolve ./components/productcard.vue"*. Rà lại mọi import component/views đúng PascalCase như tên file (`ProductCard.vue`, `ProductDetailView.vue`...).
6. (Tùy chọn) Xóa hoặc giữ các `console.log` trong `FlashSaleBanner`/`loadData` — giữ lại cũng không sao, chỉ nên biết chúng sẽ hiện trên Console của người dùng.

### Bước 2. (Tùy chọn nhưng nên làm) Đưa API json-server lên Render

Bản VueShop trên Netlify là HTTPS; trình duyệt sẽ **chặn** gọi API `http://localhost:3001` từ trang HTTPS (mixed content) và người xem khác cũng không có json-server của bạn. Vì vậy để demo đủ chức năng, tạo một repository riêng `vueshop-api` trên GitHub:

1. Tạo thư mục/repo `vueshop-api` gồm 2 file: `db.json` (sao chép từ project VueShop — có thể để `orders: []` cho sạch) và `package.json`:

```json
{
  "name": "vueshop-api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "json-server --watch db.json --port $PORT --host 0.0.0.0"
  },
  "dependencies": {
    "json-server": "0.17.4"
  }
}
```

2. Đẩy lên GitHub (`git init`, `git add .`, `git commit`, `git branch -M main`, `git remote add origin ...`, `git push -u origin main`).
3. Vào Render → **New +** → **Web Service** → kết nối GitHub → chọn repo `vueshop-api`. Cấu hình:
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free
4. Bấm **Create Web Service**, chờ log hiện `JSON Server started` và trạng thái *Live*. Copy URL HTTPS dạng `https://vueshop-api-xxxx.onrender.com`.
5. Kiểm tra trong trình duyệt: `https://vueshop-api-xxxx.onrender.com/products` → thấy mảng 12 sản phẩm; `/users` → 2 tài khoản; `/orders` → `[]`.

> ⚠️ **Hạn chế của gói miễn phí Render:** service không truy cập một lúc sẽ **ngủ** — request đầu tiên có thể chờ 30–50 giây rồi mới trả dữ liệu (VueShop sẽ hiện spinner/hoặc lỗi timeout 10 giây → bấm Thử lại sau khi service tỉnh). Dữ liệu ghi vào `db.json` chỉ tồn tại trong thời gian service chạy, **mất khi service khởi động lại**. Đây là môi trường demo học tập; đồ án thực tế cần backend + database thật.

### Bước 3. Tạo `public/_redirects` (bắt buộc cho SPA của Vue Router)

Trong thư mục `public/` (cùng chỗ với `favicon.ico` nếu có), tạo file tên chính xác là **`_redirects`** (không có đuôi mở rộng) với nội dung:

```text
/*    /index.html   200
```

- Vite chép nguyên nội dung `public/` vào `dist/` khi build → `dist/_redirects` là file Netlify đọc khi deploy.
- Ý nghĩa: mọi URL (`/*`) đều trả nội dung của `/index.html` với mã `200` (rewrite giữ nguyên URL), để Vue Router tiếp quản việc chọn view. Nhờ đó F5 ở `/products/1` hay vào trực tiếp `/cart` không bị 404.
- Lưu ý: khi người dùng vào URL lạ như `/khong-ton-tai`, Netlify vẫn trả `index.html` (mã 200) rồi `NotFoundView` của Vue Router hiển thị 404 trong ứng dụng — chấp nhận được với SPA; muốn mã HTTP 404 thật cho SEO phải dùng SSR/Netlify Functions.

### Bước 4. Build production và kiểm tra local

```bash
npm run build
npm run preview
```

Quan sát:

1. Kết quả lệnh `npm run build` liệt kê các file trong `dist/` kèm kích thước (kB) và cảnh báo nếu chunk quá lớn.
   - `dist/index.html`, `dist/assets/index-<hash>.js`, `dist/assets/index-<hash>.css`, `dist/_redirects`.
   - Nhiều file nhỏ `HomeView-<hash>.js`, `ProductsView-<hash>.js`, `ProductDetailView-<hash>.js`... được tách riêng nhờ route **lazy-load** `() => import(...)` → **code splitting**: trình duyệt chỉ tải chunk của route đang vào.
2. Mở `dist/index.html` trong editor: chỉ thấy thẻ `<script type="module" src="/assets/index-xxxx.js">` và `<link rel="stylesheet" ...>` với tên file có **hash** (đổi khi nội dung đổi → trình duyệt/CDN cache an toàn).
3. Mở `http://localhost:4173` (cổng preview của Vite) khi `npm run api` vẫn đang chạy: trang chạy đúng như bản dev (Vite preview đọc `.env` với `VITE_API_URL=http://localhost:3001`).
   - Thử `http://localhost:4173/products/1` rồi F5, vào `/cart`, đăng nhập, đặt hàng.
   - Ghi chú: `vite preview` tự có SPA fallback nên local không thấy lỗi 404; file `_redirects` mới là thứ giúp Netlify làm điều tương tự.
4. (Tùy chọn) Test "không có fallback": dừng preview, chạy `npx serve dist` rồi mở `/products` → thấy 404 của server `serve` (vì không biết luật `_redirects`, và không có flag `-s`). Điều này mô phỏng đúng lỗi sẽ gặp trên Netlify nếu quên Bước 3.

### Bước 5. Đưa mã nguồn lên GitHub

1. Tạo repository mới **rỗng** trên GitHub (không tick "Add a README"): tên `vue-shop`, chế độ Public (nộp bài) hoặc Private (chia sẻ cho giảng viên nếu cần).
2. Trong thư mục project, mở terminal và chạy (lần đầu dùng Git cần cấu hình `user.name`, `user.email`):

```bash
git init
git add .
git commit -m "feat: hoàn thiện VueShop sau 12 buổi học"
git branch -M main
git remote add origin https://github.com/<username>/vue-shop.git
git push -u origin main
```

3. Vào lại GitHub kiểm tra: có `src/`, `public/`, `db.json`, `package.json`, `vite.config.js`, `.gitignore`, `.env.example`, `README.md`... **không** có `node_modules/`, `dist/`.
4. Viết `README.md` cho project (có thể làm sau khi deploy để dán link):
   - Giới thiệu VueShop, ảnh chụp màn hình (tùy chọn).
   - Công nghệ: Vue 3 (`<script setup>`), Bootstrap 5, Axios, Vue Router 4, json-server.
   - Chức năng theo các buổi (có thể liệt kê từ Buổi 3 → Buổi 11).
   - Sơ đồ route, 2 tài khoản demo.
   - Cách chạy local (`npm i`, `npm run api`, `npm run dev`).
   - Link demo online (Netlify + API).
5. Nếu `git push` bị từ chối vì remote đã có commit (ví dụ bạn lỡ tạo repo kèm README): chạy `git pull --rebase origin main` rồi `git push -u origin main`.

### Bước 6. Kết nối Netlify với GitHub và deploy

1. Truy cập https://www.netlify.com → **Log in** → chọn **GitHub** để đăng nhập/đăng ký.
2. Trên dashboard chọn **Add new site** → **Import an existing project** (giao diện cũ ghi *New site from Git*) → **GitHub**.
3. Cấp quyền cho Netlify truy cập repository (chọn *Only select repositories* → `vue-shop` → Install) rồi chọn repo `vue-shop`.
4. Ở trang **Site settings / Build settings**, điền:
   - **Branch to deploy:** `main`
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
   - Mở mục **Environment variables** (hoặc *Add environment variables* → *New variable*): key `VITE_API_URL`, value là URL API HTTPS từ Bước 2 (`https://vueshop-api-xxxx.onrender.com`, **không** có dấu `/` ở cuối). Nếu chưa làm Bước 2 và chỉ muốn xem giao diện tĩnh, có thể tạm để trống — nhưng mọi trang gọi API sẽ báo lỗi.
5. Bấm **Deploy site**. Theo dõi log build (các bước: clone repo → cài dependency → `npm run build` → publish `dist`). Khi thành công, Netlify cấp URL tạm dạng `https://random-name-123456.netlify.app`.
6. Đổi tên miền miễn phí: **Site configuration** → **Site details** → **Change site name** → ví dụ `vueshop-nguyenvana` → URL `https://vueshop-nguyenvana.netlify.app`.
7. (Tùy chọn) **Domain management → Add a domain** để gắn tên miền riêng; Netlify tự cấp chứng chỉ HTTPS (Let's Encrypt).

> 💡 **Từ giờ mỗi lần `git push` lên `main`**, Netlify tự động build và deploy bản mới (CI/CD). Mở tab **Deploys** để xem lịch sử, log từng lần build; muốn quay lại bản cũ: chọn deploy cũ → **Publish deploy**. Muốn bỏ cache cũ sau khi đổi biến môi trường/cập nhật phụ thuộc: **Deploys → Trigger deploy → Clear cache and deploy site**.

### Bước 7. Kiểm tra bản online

Mở URL Netlify (lần đầu có thể chờ API Render tỉnh giấc; nếu VueShop báo lỗi kết nối, chờ ~30 giây rồi bấm **Thử lại**):

| Kịch bản | Kết quả mong đợi |
|---|---|
| Trang chủ | Mở DevTools → Network: request `GET https://vueshop-api-xxxx.onrender.com/products` thành công (200), không còn `localhost:3001`; 8 sản phẩm bán chạy hiển thị, Flash Sale đếm ngược, InfoTabs hoạt động |
| Điều hướng | Bấm menu Sản phẩm/Giỏ hàng/Đăng nhập: URL đổi, không tải lại trang; tiêu đề tab đổi theo route |
| SPA fallback | Gõ trực tiếp `https://...netlify.app/products/1` hoặc đang ở đó nhấn F5 | Trang chi tiết sản phẩm hiển thị (không bị 404 của Netlify) |
| URL lạ | Gõ `https://...netlify.app/khong-ton-tai` | Hiển thị `NotFoundView` của VueShop (404 trong ứng dụng) với nút về trang chủ |
| Sản phẩm không tồn tại | Mở `/products/999` | Alert "Không tìm thấy dữ liệu (404)." + Thử lại + về danh sách |
| Đăng nhập | Dùng nút điền nhanh tài khoản sinh viên → Đăng nhập | Thành công, chuyển về trang chủ (hoặc `redirect` nếu trước đó bị chặn), header hiện tên |
| Giỏ hàng | Thêm sản phẩm → `/cart` → F5 → đặt hàng | Giỏ vẫn còn sau F5; đặt hàng thành công, chuyển tới `/orders` thấy đơn vừa tạo (đơn nằm trên Render; nếu Render khởi động lại, danh sách đơn có thể trở về rỗng) |
| Đăng xuất | Bấm Đăng xuất → thử vào `/orders` | Bị chuyển tới `/login?redirect=/orders` |
| Giao diện | Thu nhỏ cửa sổ về kích thước điện thoại (~375px) | Navbar, lưới sản phẩm, form đặt hàng, bảng giỏ hàng hiển thị gọn không tràn ngang |
| Console | Mở DevTools → Console | Không có lỗi đỏ (cảnh báo mixed content, 404 asset, lỗi hydration...) |

### Bước 8. (Tùy chọn) Làm quen nhanh với Nuxt 3

Chạy tại thư mục trống nằm ngoài project VueShop:

```bash
npx nuxi@latest init nuxt-demo
cd nuxt-demo
npm i
npm run dev
```

Mở http://localhost:3000, sau đó:

1. Mở `app.vue`, thay nội dung bằng đoạn `<template>` có `<NuxtLink>` và `<NuxtPage />` như mục 12.6.
2. Tạo `pages/index.vue`, `pages/about.vue`, `pages/products/[id].vue` với nội dung như mục 12.6. Quan sát: chỉ cần thêm file là có route mới, không viết cấu hình router.
3. Mở `http://localhost:3000/products/1` → F5 bình thường; bấm `Ctrl+U` (View Source) → thấy **nội dung HTML đầy đủ** trong mã nguồn (khác hẳn VueShop với `<div id="app"></div>` trống) → minh họa SSR.
4. (Tùy chọn) Chạy `npx nuxt generate` → xem thư mục `.output/public` chứa HTML tĩnh của từng trang; có thể deploy lên Netlify với Build command `npx nuxt generate`, Publish directory `.output/public`.

> 🧩 Ghi nhớ nhanh khi làm việc với Nuxt: `app.vue` + `<NuxtPage />` là bộ khung; `pages/` sinh route; component trong `components/` tự dùng được không cần import; muốn dùng `window`/`localStorage`/`document` phải đảm bảo đang ở phía trình duyệt (`onMounted`, hoặc `import.meta.client` — tránh dùng ở top-level `<script setup>` vì server cũng chạy đoạn đó).

### ✅ Checklist nghiệm thu cuối khóa

- [ ] `public/_redirects` tồn tại với đúng nội dung `/*    /index.html   200` và có trong `dist/` sau build.
- [ ] `npm run build` chạy không lỗi, `npm run preview` chạy được; `dist/` có hash tên file, các chunk view tách riêng, không chứa `node_modules`.
- [ ] Repo GitHub `vue-shop` sạch: có `src/`, `public/`, `db.json`, `.env.example`, `README.md`; không có `node_modules/`, `dist/`.
- [ ] (Nên có) API `vueshop-api` chạy online HTTPS trên Render, `/products` trả 12 sản phẩm.
- [ ] Netlify kết nối repo GitHub: Build command `npm run build`, Publish directory `dist`, biến môi trường `VITE_API_URL` trỏ API HTTPS.
- [ ] Site online chạy đủ 8 route; F5 ở `/products/1` không 404; đăng nhập – giỏ hàng – đặt hàng – xem đơn hoạt động với API online.
- [ ] `README.md` có mô tả project, công nghệ, chức năng, tài khoản demo, hướng dẫn chạy local và link demo.
- [ ] Console không lỗi trên bản online; giao diện dùng được trên màn hình điện thoại.
- [ ] Giải thích được: vì sao cần `_redirects`; vì sao đổi `VITE_API_URL` phải redeploy; vì sao không để bí mật trong biến `VITE_*`.
- [ ] Phân biệt được CSR – SSR – SSG và nêu 2 tình huống nên dùng Nuxt thay vì Vue thuần.

> ⚠️ **Lỗi thường gặp**
> - F5 hoặc mở trực tiếp `/products/1` trên Netlify bị **Page not found (404)**: thiếu `public/_redirects`, sai tên file (thành `_redirects.txt`), đặt sai vị trí (phải nằm trong `public/` để Vite chép vào `dist/`), hoặc sai cú pháp (`/* /index.html 200` – đừng dùng `301`). Kiểm tra `dist/_redirects` sau khi build.
> - Trang online báo "Không kết nối được máy chủ" hoặc lỗi mixed content: chưa cấu hình `VITE_API_URL` trên Netlify, cấu hình nhưng **chưa redeploy** (Clear cache and deploy site), URL API vẫn là `localhost`, hoặc dùng `http://` từ trang HTTPS. Kiểm tra tab Network xem request thực tế gọi đi đâu.
> - Đổi biến môi trường trên Netlify mà trang vẫn dùng giá trị cũ: biến `VITE_*` được **nhúng lúc build**, không đọc lúc chạy → phải build lại.
> - Không lưu được đơn hàng / đơn biến mất trên bản online: API Render đang ngủ (chờ request đầu) hoặc service khởi động lại làm reset `db.json`. Thử gọi URL API trước cho tỉnh rồi thao tác lại; chấp nhận đây là giới hạn của json-server miễn phí.
> - Build trên Netlify thất bại báo *"Could not resolve ..."* dù chạy tốt ở Windows: sai chữ hoa/thường trong đường dẫn `import` (Netlify chạy Linux, phân biệt hoa thường). Sửa import đúng y tên file (`ProductCard.vue`, `ProductDetailView.vue`...).
> - Build lỗi do khác phiên bản Node (local dùng Node mới, Netlify dùng Node cũ): khai báo biến môi trường `NODE_VERSION` trên Netlify (ví dụ `20`) hoặc thêm file `.nvmrc`; đảm bảo đã commit `package-lock.json`.
> - Trang tải ra màu trắng, asset 404: kiểm tra `base` trong `vite.config.js`. Mặc định `base: '/'` đúng cho Netlify; nếu deploy vào đường dẫn con (GitHub Pages dạng `https://user.github.io/vue-shop/`) phải đặt `base: '/vue-shop/'`.
> - Lỡ commit `node_modules/` hoặc `dist/`: xóa khỏi Git (`git rm -r --cached node_modules dist`), kiểm tra `.gitignore`, commit lại — không cần xóa thư mục trên máy.
> - Đưa `.env` chứa thông tin nhạy cảm lên GitHub: biến `VITE_*` vốn công khai, đừng bao giờ đặt secret/password vào đó hoặc vào `.env` bị commit; chỉ commit `.env.example`.
> - Chạy `npm run preview` mà quên bật `npm run api` → trang gọi `http://localhost:3001` thất bại; bật API lên rồi tải lại.
> - (Nuxt) Dùng `window`, `localStorage`, `document` ở top-level trong `<script setup>` → lỗi hoặc crash phía server *"window is not defined"*; chuyển vào `onMounted` hoặc kiểm tra `import.meta.client`. Quên `<NuxtPage />` trong `app.vue` → trang trong `pages/` không hiển thị. Dùng `<a href>` thay `<NuxtLink>` → tải lại toàn trang, mất lợi ích điều hướng phía client.
> - (Nuxt) Nhầm thư mục publish khi deploy bản tĩnh Nuxt: dùng `.output/public`, còn cấu hình hiện chỉ là SPA build nên cần API riêng (vd `vueshop-api.onrender.com`, không còn chạy `npm run api` local); Vue/Vite thuần là `dist`. Nuxt SSR thì không publish tĩnh kiểu này mà cần hosting chạy Node/preset của Netlify.

---

## 🧠 Tóm tắt buổi học

- **Nuxt.js** là meta-framework dựa trên Vue.js, hỗ trợ sẵn **SSR**, **SSG** và **CSR/SPA**, routing tự động theo file trong `pages/`, `<NuxtPage>`, `<NuxtLink>`, auto-import, SEO (`useHead`), server API (`server/api`), cấu hình tập trung ở `nuxt.config.ts`. Nuxt phù hợp website cần SEO/tốc độ tải lần đầu (tin tức, e-commerce); Vue thuần (SPA) phù hợp web app sau đăng nhập (như VueShop) vì đơn giản, dễ kiểm soát.
- **CSR**: HTML rỗng, JS chạy ở trình duyệt mới có nội dung (khó SEO, chậm lần đầu). **SSR**: server render HTML đầy đủ mỗi request (tốt SEO, cần server, chú ý hydration). **SSG**: render sẵn lúc build, deploy tĩnh/CDN (nhanh, rẻ, cần rebuild khi nội dung đổi).
- **Deploy VueShop**: rà soát dự án (nhất là chữ hoa/thường đường dẫn) → `public/_redirects` (`/* /index.html 200`) cho SPA fallback → `npm run build` tạo `dist/` (hash, code splitting) → `npm run preview` kiểm tra → push GitHub → Netlify kết nối GitHub (build `npm run build`, publish `dist`, env `VITE_API_URL`) → trỏ API HTTPS online (Render…) vì biến `VITE_*` là công khai và được nhúng lúc build.
- Mỗi lần push lên `main`, Netlify tự build – deploy; đổi biến môi trường phải Clear cache and deploy lại. Với Nuxt static: build ra `.output/public`; với Vue/Vite thuần: `dist`.

## 📝 Bài tập về nhà (đồ án cuối khóa)

1. **Hoàn thiện deploy:** dán link Netlify + link API vào `README.md`, thêm ảnh chụp màn hình trang chủ và trang chi tiết sản phẩm, gửi link repo cho giảng viên.
2. **Viết README chuẩn:** bảng chức năng – buổi học đã thực hiện; bảng route; tài khoản demo; công nghệ; cách chạy local (2 terminal); danh sách biến môi trường; giới hạn đã biết (Render ngủ, dữ liệu đơn tạm thời).
3. **Nâng cấp tính năng (chọn 1):**
   - Trang quản trị `/admin` cho tài khoản `admin`: xem danh sách sản phẩm dạng bảng, thêm sản phẩm mới và xóa sản phẩm bằng `POST /products`, `DELETE /products/:id`, cập nhật lại danh sách sau mỗi thao tác; bảo vệ bằng `meta.requiresAdmin` trong guard.
   - Hoặc lưu giỏ hàng theo từng người dùng (khi đăng nhập đọc/ghi trên `/carts` hoặc gắn `userId`), để mỗi tài khoản có giỏ riêng.
   - Hoặc thêm bộ lọc đồng bộ URL như bài tập Buổi 11 (query `category`, `keyword`) để chia sẻ link giữ bộ lọc.
4. **Nghiệm thu sau khi nâng cấp:** push lên GitHub → chờ Netlify auto deploy → chạy lại bảng kiểm tra Bước 7 trên bản online. Ghi lại 3 khó khăn gặp phải và cách xử lý (2–3 dòng mỗi ý).
5. (Tùy chọn, điểm cộng) Làm một trang demo Nuxt 3 hiển thị dữ liệu `/products` từ API của bạn bằng `useFetch`, đối chiếu View Source khi đang SSR (thấy nội dung) với khi `ssr: false` (không thấy nội dung); ghi 5 dòng nhận xét.

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Nuxt.js là gì? Kể tên và mô tả ngắn 3 chế độ render.</summary>
Nuxt.js là meta-framework xây dựng trên Vue.js, giúp tạo ứng dụng Vue có nhiều chế độ render và nhiều tiện ích sẵn có (routing theo file, SEO, server API, auto-import...). Ba chế độ: **CSR/SPA** – HTML ban đầu rỗng, JS trong trình duyệt render nội dung; **SSR** – server render HTML đầy đủ cho mỗi request rồi trình duyệt hydrate để tương tác; **SSG** – render sẵn HTML tại thời điểm build, phục vụ như website tĩnh qua CDN.
</details>

<details>
<summary>2. Vì sao bot tìm kiếm khó đọc nội dung của ứng dụng Vue SPA (CSR) nhưng lại đọc được với Nuxt SSR? VueShop có nên chuyển sang SSR không?</summary>
Với CSR, HTML đầu tiên chỉ có `<div id="app"></div>`, nội dung chỉ xuất hiện sau khi trình duyệt tải và chạy JS; bot có thể chỉ thấy khung rỗng. Với SSR, nội dung đã nằm sẵn trong HTML server trả về nên bot đọc được ngay. VueShop không bắt buộc phải chuyển vì SEO không phải yếu tố then chốt của ứng dụng có nhiều tương tác sau đăng nhập; nếu cần SEO mạnh, có thể chuyển các trang cần thiết sang Nuxt SSR/SSG — phần lớn component/store giữ lại được.
</details>

<details>
<summary>3. Trên Netlify, vì sao F5 ở `/products/1` thường bị 404 dù điều hướng từ trang chủ vẫn bình thường? Cách sửa?</summary>
Điều hướng từ trang chủ do Vue Router xử lý phía client (History API), không gửi request lên server. Khi F5, trình duyệt gửi request thật tới Netlify cho đường dẫn `/products/1`; hosting tĩnh chỉ có `index.html` và `assets/`, không có file `/products/1` nên trả 404. Cách sửa: thêm `public/_redirects` nội dung `/*    /index.html   200` để Netlify trả `index.html` (mã 200, giữ nguyên URL) cho mọi đường dẫn; build lại và deploy.
</details>

<details>
<summary>4. Vì sao đổi `VITE_API_URL` trên Netlify không có hiệu lực cho tới khi redeploy? Vì sao không được đặt mật khẩu/secret trong biến `VITE_*`?</summary>
Vite chỉ đọc `import.meta.env.VITE_*` tại **thời điểm build** và nhúng giá trị vào file JS (thay thế biến lúc biên dịch), không đọc khi người dùng mở trang. Vì vậy sau khi đổi biến môi trường phải build lại (Trigger deploy → Clear cache and deploy site) thì bundle mới mới chứa giá trị mới. Các giá trị này nằm trong file JavaScript gửi xuống trình duyệt nên ai cũng đọc được — tuyệt đối không đặt bí mật trong biến `VITE_*`.
</details>

<details>
<summary>5. So sánh cách routing của Vue Router (trong VueShop) và Nuxt. `<NuxtPage>` và `<NuxtLink>` tương ứng component nào của Vue Router?</summary>
VueShop: cấu hình thủ công mảng `routes` trong `router/index.js` (`createRouter` + `createWebHistory`), khai báo `<RouterView />` trong `App.vue` và `<RouterLink>` để điều hướng. Nuxt: **file-based routing** — mỗi file trong `pages/` tự sinh route (`pages/index.vue` → `/`, `pages/products/[id].vue` → `/products/:id`), không viết cấu hình route; `<NuxtPage>` tương đương `<RouterView />`, `<NuxtLink>` tương đương `<RouterLink>`; ngoài ra Nuxt còn tự import component/composable và hỗ trợ SSR/SSG.
</details>

