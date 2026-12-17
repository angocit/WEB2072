# BÀI GIẢNG 12 BUỔI — WEB2072 FRONT-END FRAMEWORK (VUE.JS)

**Dự án xuyên suốt:** VueShop – Website bán hàng công nghệ, xây dựng tuần tự từ Buổi 1 đến Buổi 12.

## 1. Lộ trình 12 buổi

| Buổi | Chủ đề | Slide nguồn | Sản phẩm dự án sau buổi học |
|---|---|---|---|
| 01 | Tổng quan Vue.js, môi trường, Vite, Bootstrap | Slide 1 | Khung trang chủ tĩnh VueShop |
| 02 | Reactivity, ref/reactive, nội suy, v-bind | Slide 2 (P1) | Dữ liệu sản phẩm, khối thông tin cửa hàng, thẻ nổi bật |
| 03 | v-model, class binding, style binding | Slide 2 (P2) | Tùy biến giao diện thẻ sản phẩm (theme, nhãn giảm giá) |
| 04 | Conditional rendering: v-if, v-show | Slide 3 (P1) | Trạng thái tồn kho, ẩn/hiện mô tả, banner khuyến mãi |
| 05 | List rendering: v-for, :key, object, template | Slide 3 (P2) | Danh sách sản phẩm, danh mục, thông số kỹ thuật |
| 06 | Event handling: v-on, modifiers, key modifiers | Slide 4 (P1) | Giỏ hàng cơ bản: thêm/xóa/tăng/giảm, tổng tiền |
| 07 | Form binding: v-model, .trim/.number/.lazy | Slide 4 (P2) | Bộ lọc tìm kiếm – danh mục – sắp xếp, form đặt hàng |
| 08 | Component: props, emit, SFC | Slide 5 (P1) | Tách AppHeader, AppFooter, ProductCard, CartItem |
| 09 | Slot (named/scoped/dynamic), provide/inject | Slide 5 (P2) | BaseModal, ProductGrid, toast + provide/inject |
| 10 | Lifecycle hooks, Axios, gọi API | Slide 6 | json-server API, tải sản phẩm, loading/error, POST đơn hàng |
| 11 | Vue Router, dynamic/named/nested routes, Authentication | Slide 7 | 8 trang, navigation guard, đăng nhập, đơn hàng của tôi |
| 12 | Nuxt.js, SSR/CSR, triển khai Netlify | Slide 8 | Build + deploy dự án, demo Nuxt, tổng kết |

## 2. Danh sách file

- `Buoi-01-Tong-quan-Vue-va-du-an-VueShop.md`
- `Buoi-02-Reactivity-ref-reactive-va-v-bind.md`
- `Buoi-03-Two-way-binding-class-style-binding.md`
- `Buoi-04-Conditional-rendering.md`
- `Buoi-05-List-rendering.md`
- `Buoi-06-Event-handling.md`
- `Buoi-07-Form-binding.md`
- `Buoi-08-Component-Props-Emit.md`
- `Buoi-09-Slots-Provide-Inject.md`
- `Buoi-10-Lifecycle-Axios-va-Call-API.md`
- `Buoi-11-Vue-Router-va-Authentication.md`
- `Buoi-12-Nuxt-va-trien-khai-du-an.md`

## 3. Cấu trúc dự án cuối khóa

```
vue-shop/
├─ db.json                      # CSDL giả lập cho json-server (Buổi 10)
├─ .env                         # VITE_API_URL=http://localhost:3001 (Buổi 10, không commit)
├─ .env.example                 # Mẫu biến môi trường (Buổi 12)
├─ public/_redirects            # SPA fallback cho Netlify (Buổi 12)
├─ src/
│  ├─ components/               # AppHeader, AppFooter, AppToast, BaseModal,
│  │                            # ProductCard, ProductGrid, CartItem, FlashSaleBanner, InfoTabs
│  ├─ data/                     # products.js, categories.js – dữ liệu tĩnh (Buổi 2 → Buổi 9);
│  │                            # xóa thư mục này ở Buổi 10 khi chuyển sang gọi API json-server
│  ├─ router/index.js           # Định tuyến + navigation guard (Buổi 11)
│  ├─ services/api.js           # Axios instance + interceptors (Buổi 10)
│  ├─ stores/cart.js, auth.js   # State dùng chung (Buổi 11)
│  ├─ utils/format.js           # formatPrice()
│  ├─ views/                    # Home, Products, ProductDetail, Cart, Checkout,
│  │                            # Login, Orders, NotFound (Buổi 11)
│  ├─ App.vue
│  ├─ main.js
│  └─ style.css
└─ vite.config.js
```

> 📌 `src/data/products.js` và `src/data/categories.js` được tạo ở Buổi 2, dùng xuyên suốt Buổi 2–9; khi làm Buổi 10 (gọi API) thì toàn bộ `src/data/` được thay bằng dữ liệu trong `db.json`.

## 4. Quy ước chung

- **Tên project:** `vue-shop` (chữ thường, không dấu, không khoảng trắng).
- **Dữ liệu mẫu:** 12 sản phẩm công nghệ, 5 danh mục, 2 tài khoản, giá tính bằng VNĐ.
- **Tài khoản demo (Buổi 11):** `sv@fpt.edu.vn / 123456` và `admin@vueshop.vn / admin123`.
- **API (Buổi 10):** `http://localhost:3001` chạy bằng `npm run api` (json-server).
- **Phong cách code:** Composition API + `<script setup>`; mỗi buổi chỉ dùng kiến thức đã học đến buổi đó.
- **Ghi chú trong bài:** `> 💡` là mẹo, `> ⚠️` là lỗi thường gặp, `> 🧩` là kiến thức mở rộng ngoài slide.

## 5. Cách dùng bộ bài giảng

1. Giảng viên: dùng phần **Lý thuyết** để trình bày, demo trực tiếp các đoạn mã; phần **Thực hành** tổ chức sinh viên code theo từng bước, đối chiếu **Checklist** cuối buổi.
2. Sinh viên: đọc lý thuyết trước, thực hành trên chính project `vue-shop`; mã nguồn mỗi buổi được cộng dồn nên phải hoàn thành buổi trước mới làm tiếp buổi sau.
3. Cuối mỗi buổi có **Bài tập về nhà** và **Câu hỏi ôn tập** (đáp án trong khối `<details>`).

## 6. Đánh giá

| Thành phần | Tỉ lệ | Minh chứng |
|---|---|---|
| Chuyên cần, thực hành trên lớp | 20% | Checklist từng buổi |
| Bài tập về nhà (5 bài lớn) | 20% | Nộp qua Git |
| Kiểm tra giữa kỳ (Buổi 7) | 20% | Chức năng lọc + giỏ hàng + form |
| Dự án cuối kỳ (Buổi 11–12) | 40% | Website chạy được, deploy thành công |
