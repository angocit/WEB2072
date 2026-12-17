# BUỔI 10 — LIFECYCLE HOOKS, AXIOS & GỌI API VỚI JSON-SERVER

> **Học phần:** WEB2072 – Lập trình Front-End với Framework Vue.js
> **Thời lượng:** 4 tiết (Lý thuyết 1,5 tiết – Thực hành 2,5 tiết)
> **Slide tham chiếu:** Slide 6 – Lifecycle trong Vue – Sử dụng Axios và Call API
> **Dự án:** VueShop – Chuyển từ dữ liệu tĩnh sang API thật (json-server): tải sản phẩm/danh mục, trạng thái loading – error – thử lại, đồng hồ Flash Sale (lifecycle), gửi đơn hàng bằng `POST /orders`

---

## 🎯 Mục tiêu buổi học

Sau buổi học, sinh viên có thể:
- Trình bày được vòng đời của một component Vue và các hook tương ứng ở Options API / Composition API.
- Sử dụng `onMounted`, `onBeforeUnmount`, `onUnmounted`, `onUpdated` đúng mục đích; dọn dẹp tài nguyên (timer, sự kiện) khi component bị hủy.
- Cài đặt và cấu hình **Axios**: instance, `baseURL`, `timeout`, interceptors; gọi `GET`, `POST` với `async/await`, xử lý lỗi bằng `try/catch`.
- Dựng REST API giả lập bằng **json-server** từ file `db.json`, dùng biến môi trường `VITE_API_URL`.
- Áp dụng vào VueShop: tải dữ liệu trong `onMounted`, hiển thị loading/error/retry, đồng hồ đếm ngược Flash Sale có dọn timer, đặt hàng qua `POST /orders`.

---

## 🗺️ Vị trí trong dự án

| Hạng mục | Nội dung |
|---|---|
| Đã có (Buổi 9) | Giao diện hoàn chỉnh với component, slot, toast; dữ liệu vẫn đọc từ `src/data/products.js`, `categories.js`; đơn hàng chỉ lưu tạm trong mảng `orders` trên client |
| Học được hôm nay | `db.json` + `npm run api`; `src/services/api.js`; `App.vue` tải dữ liệu bằng `onMounted` + `Promise.all`, có loading/error; `FlashSaleBanner.vue`; `submitOrder` gọi `POST /orders` |
| Sẽ dùng ở buổi sau | Buổi 11: các view gọi API qua `api.js`, `auth` đăng nhập `GET /users`, `orders` lọc theo `userId`, router guard dùng token lưu bởi interceptor |

---

## 📚 PHẦN 1 — LÝ THUYẾT

### 10.1 Lifecycle (vòng đời component) là gì?

Mỗi component Vue trải qua các giai đoạn: **khởi tạo → gắn vào DOM (mount) → cập nhật khi state đổi (update) → gỡ khỏi DOM (unmount)**. Vue cho phép đăng ký hàm chạy tại từng thời điểm gọi là **lifecycle hooks**.

```
            ┌───────────────┐
            │   setup()     │  khởi tạo state, computed, watch, provide...
            └──────┬────────┘
                   ▼
            ┌───────────────┐
            │  onBeforeMount│  sắp chèn DOM (template đã biên dịch)
            └──────┬────────┘
                   ▼
            ┌───────────────┐
     ┌────► │   onMounted   │  DOM đã sẵn sàng → gọi API, tạo timer, khởi tạo thư viện
     │      └──────┬────────┘
     │             ▼
     │      ┌───────────────┐     state/props đổi
     │      │ onBeforeUpdate│ ───────────────┐
     │      ├───────────────┤                │
     │      │   onUpdated   │ ◄──────────────┘  DOM đã cập nhật
     │      └──────┬────────┘
     │             │  component bị gỡ (v-if false, đổi trang...)
     │             ▼
     │      ┌───────────────────┐
     │      │  onBeforeUnmount  │  dọn dẹp trước khi gỡ
     │      └──────┬────────────┘
     │             ▼
     │      ┌───────────────────┐
     └──────┤   onUnmounted     │  đã gỡ khỏi DOM → clear timer, hủy listener
   (mount lại)└─────────────────┘
```

**Đối chiếu hook Options API và Composition API:**

| Giai đoạn | Options API | Composition API (import từ `'vue'`) | Thường dùng để |
|---|---|---|---|
| Khởi tạo | `beforeCreate`, `created` | `setup()` / `<script setup>` | Khai báo state, computed, gọi `provide` |
| Trước khi mount | `beforeMount` | `onBeforeMount()` | Chuẩn bị dữ liệu trước khi render lần đầu |
| Sau khi mount | `mounted` | `onMounted()` | **Gọi API**, thao tác DOM, khởi tạo timer/thư viện |
| Trước khi cập nhật | `beforeUpdate` | `onBeforeUpdate()` | Đọc DOM trước khi Vue vá |
| Sau khi cập nhật | `updated` | `onUpdated()` | Thao tác DOM sau khi dữ liệu đổi (hạn chế dùng) |
| Trước khi gỡ | `beforeUnmount` | `onBeforeUnmount()` | Dọn dẹp trước khi component bị hủy |
| Sau khi gỡ | `unmounted` | `onUnmounted()` | **clearInterval**, hủy event listener, hủy request |
| Bắt lỗi con cháu | `errorCaptured` | `onErrorCaptured()` | Ghi log lỗi component con |
| (keep-alive) | `activated` / `deactivated` | `onActivated()` / `onDeactivated()` | Component được cache bởi `<KeepAlive>` |

> ⚠️ **Lưu ý sửa lỗi slide:** mục lục Slide 6 ghi `onUpdate()` — tên API đúng trong Vue 3 là **`onUpdated()`**. Ngoài ra `beforeCreate` / `created` không có hook tương ứng trong Composition API vì mọi thứ đặt trong `setup()` sẽ chạy trước hai thời điểm đó.

**Quy tắc sử dụng hook:**
- Chỉ gọi hook **đồng bộ** trong `setup`/`<script setup>` (không gọi trong hàm `async`, trong `setTimeout`, trong điều kiện...).
- `onMounted` chạy khi DOM của component (và component con) đã được gắn; không đảm bảo dữ liệu bất đồng bộ đã có.
- `onUpdated` chạy sau **mỗi lần** component re-render → cẩn thận nếu bên trong lại ghi state (dễ lặp vô hạn). Không nên đặt logic chính trong `onUpdated`.
- Component bị gỡ bởi `v-if` → chạy `onBeforeUnmount` + `onUnmounted`. Bị ẩn bởi `v-show` → **không** bị gỡ (không chạy hai hook này) — nhắc lại Buổi 4.
- Trong `onUnmounted`, DOM/ref của component đã bị gỡ nên không truy cập phần tử DOM nữa; chỉ dọn tài nguyên bên ngoài (timer, listener, WebSocket...).

```vue
<script setup>
import { onMounted, onUpdated, onBeforeUnmount, onUnmounted } from 'vue'

onMounted(() => console.log('Đã gắn vào DOM'))
onUpdated(() => console.log('Vừa cập nhật DOM'))
onBeforeUnmount(() => console.log('Sắp bị gỡ'))
onUnmounted(() => console.log('Đã bị gỡ'))
</script>
```

### 10.2 Axios – thư viện gọi HTTP

- **Axios** là thư viện HTTP client dựa trên Promise, chạy được ở trình duyệt và Node.js. So với `fetch` có sẵn:
  - Tự động **parse JSON** (fetch phải `.json()` thủ công) và tự đặt `Content-Type: application/json` khi gửi object.
  - Có **interceptors** để xử lý chung request/response (gắn token, bóc dữ liệu, chuẩn hóa lỗi).
  - Ném lỗi với mọi mã HTTP ngoài 2xx (fetch không ném lỗi khi 404/500).
  - Có **timeout**, hỗ trợ `params`, hủy request (AbortController), tiện ghi đè cấu hình mặc định.

```bash
npm i axios
```

**Các phương thức thường dùng** (đều trả về Promise):

| Phương thức | Ý nghĩa | Ví dụ |
|---|---|---|
| `axios.get(url, config)` | Lấy dữ liệu | `axios.get('/products', { params: { category: 'man-hinh' } })` |
| `axios.post(url, data)` | Tạo mới | `axios.post('/orders', orderPayload)` |
| `axios.put(url, data)` | Cập nhật/thay thế toàn bộ | `axios.put('/products/1', product)` |
| `axios.patch(url, data)` | Cập nhật một phần | `axios.patch('/products/1', { stock: 10 })` |
| `axios.delete(url)` | Xóa | `axios.delete('/orders/3')` |

**Cấu trúc phản hồi của Axios (khi chưa bóc qua interceptor):**

```js
const response = await axios.get('http://localhost:3001/products')
response.data      // dữ liệu JSON thực sự (mảng 12 sản phẩm)
response.status    // 200
response.headers   // headers phản hồi
```

**Cấu hình chung bằng `axios.create`:**

```js
import axios from 'axios'

const api = axios.create({
  baseURL: 'http://localhost:3001',
  timeout: 10000,
  headers: { 'Content-Type': 'application/json' },
})
```

**Gọi API với `async/await` và xử lý lỗi:**

```js
const loading = ref(false)
const error = ref('')
const products = ref([])

async function fetchProducts() {
  loading.value = true
  error.value = ''
  try {
    const res = await api.get('/products')
    products.value = res.data
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false       // luôn tắt loading dù thành công hay thất bại
  }
}

onMounted(() => {
  fetchProducts()
})
```

**Interceptors** – hàm chạy "chặn" trước mọi request và sau mọi response:

```js
// Request: thêm token vào header Authorization nếu đã đăng nhập
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('vueshop_token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// Response: bóc response.data, đổi lỗi kỹ thuật thành thông báo dễ hiểu
api.interceptors.response.use(
  (response) => response.data,
  (error) => Promise.reject(new Error('Không kết nối được máy chủ.'))
)
```

> ⚠️ Nếu response interceptor trả về `response.data` thì nơi gọi `await api.get('/products')` nhận **trực tiếp mảng** (không còn `.data` nữa). Hãy thống nhất quy ước cho cả dự án — VueShop dùng quy ước này trong `src/services/api.js`.

### 10.3 json-server – REST API giả lập từ file JSON

- **json-server** biến một file JSON thành REST API đầy đủ chỉ trong vài giây: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, hỗ trợ `params` lọc, phân trang, sort, tìm kiếm.
- Dùng cho giai đoạn phát triển front-end khi chưa có back-end thật.

```bash
npm i -D json-server@0.17.4       # ghim bản 0.17.4: cú pháp --watch quen thuộc
```

Thêm script vào `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "api": "json-server --watch db.json --port 3001"
  }
}
```

```bash
npm run api      # cửa sổ terminal 1: http://localhost:3001
npm run dev      # cửa sổ terminal 2: http://localhost:5173
```

**Các endpoint theo cấu trúc `db.json`:**

| Request | Ý nghĩa |
|---|---|
| `GET /products` | Danh sách sản phẩm |
| `GET /products/1` | Sản phẩm id = 1 (404 nếu không có) |
| `GET /products?category=man-hinh` | Lọc theo thuộc tính |
| `GET /products?price_gte=3000000&_sort=price&_order=asc` | Lọc nâng cao, sắp xếp |
| `GET /products?q=tai+nghe` | Tìm full-text |
| `POST /orders` | Tạo đơn mới (server tự thêm `id`) |
| `PUT /orders/1` / `PATCH /orders/1` | Thay thế / cập nhật một phần |
| `DELETE /orders/1` | Xóa |

> 🧩 json-server 0.17.4 mặc định cho phép CORS nên gọi từ `http://localhost:5173` không cần cấu hình thêm. Có thể thêm `--delay 500` sau `--port 3001` để phản hồi chậm nửa giây, dễ quan sát trạng thái loading.

### 10.4 Biến môi trường trong Vite (`.env`)

- Vite chỉ đưa các biến có tiền tố **`VITE_`** trong file `.env` vào code client qua `import.meta.env`.
- Dùng để đổi địa chỉ API khi deploy mà không sửa code:

```ini
# .env
VITE_API_URL=http://localhost:3001
```

```js
const baseURL = import.meta.env.VITE_API_URL || 'http://localhost:3001'
```

- Sau khi sửa `.env` phải **khởi động lại** `npm run dev` mới thấy giá trị mới. Không đưa thông tin bí mật thật (mật khẩu, secret key) vào biến `VITE_*` vì chúng nằm trong mã nguồn gửi xuống trình duyệt.

---

## 💻 PHẦN 2 — THỰC HÀNH: CHUYỂN VUESHOP SANG DỮ LIỆU API

> Tiếp tục project `vue-shop` sau Buổi 9. Cần mở **2 terminal**: một terminal chạy `npm run api` (json-server), một terminal chạy `npm run dev` (Vite).

### Bước 1. Cài Axios, json-server và thêm script `api`

```bash
npm i axios
npm i -D json-server@0.17.4
```

Mở `package.json`, bổ sung dòng `"api"` trong `"scripts"` (giữ các script còn lại):

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "api": "json-server --watch db.json --port 3001"
}
```

### Bước 2. Tạo `db.json` ở thư mục gốc project (ngang hàng `package.json`)

```json
{
  "products": [
    { "id": 1, "name": "Tai nghe chống ồn Sony WH-1000XM5", "category": "am-thanh", "categoryName": "Âm thanh", "price": 5990000, "oldPrice": 7490000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=Sony+WH-1000XM5", "description": "Tai nghe over-ear chống ồn chủ động hàng đầu, pin 30 giờ, sạc nhanh 3 phút dùng 3 giờ.", "stock": 12, "rating": 4.8, "sold": 320, "isNew": true, "specs": { "Thương hiệu": "Sony", "Kết nối": "Bluetooth 5.2", "Thời lượng pin": "30 giờ", "Bảo hành": "12 tháng" } },
    { "id": 2, "name": "Tai nghe gaming HyperX Cloud II", "category": "am-thanh", "categoryName": "Âm thanh", "price": 1990000, "oldPrice": 2390000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=HyperX+Cloud+II", "description": "Tai nghe chụp tai giả lập vòm âm 7.1, đệm tai da mềm, micro khử ồn tháo rời.", "stock": 25, "rating": 4.6, "sold": 540, "isNew": false, "specs": { "Thương hiệu": "HyperX", "Kết nối": "USB / 3.5mm", "Trọng lượng": "300 g", "Bảo hành": "24 tháng" } },
    { "id": 3, "name": "Loa Bluetooth JBL Charge 5", "category": "am-thanh", "categoryName": "Âm thanh", "price": 2890000, "oldPrice": 3290000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=JBL+Charge+5", "description": "Loa di động công suất lớn, chống nước IP67, pin 20 giờ, kiêm sạc dự phòng.", "stock": 8, "rating": 4.7, "sold": 210, "isNew": true, "specs": { "Thương hiệu": "JBL", "Công suất": "30 W", "Chống nước": "IP67", "Bảo hành": "12 tháng" } },
    { "id": 4, "name": "Bàn phím cơ Keychron K2 V2", "category": "ban-phim", "categoryName": "Bàn phím & Chuột", "price": 2190000, "oldPrice": 2590000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=Keychron+K2+V2", "description": "Bàn phím cơ compact 75%, kết nối không dây đa thiết bị, đèn nền RGB.", "stock": 15, "rating": 4.7, "sold": 180, "isNew": false, "specs": { "Thương hiệu": "Keychron", "Kết nối": "Bluetooth / USB-C", "Layout": "75%", "Bảo hành": "12 tháng" } },
    { "id": 5, "name": "Chuột không dây Logitech MX Master 3S", "category": "ban-phim", "categoryName": "Bàn phím & Chuột", "price": 2490000, "oldPrice": 2790000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=MX+Master+3S", "description": "Chuột công thái học cho dân văn phòng, cảm biến 8.000 DPI, cuộn ngang, sạc USB-C.", "stock": 0, "rating": 4.9, "sold": 95, "isNew": true, "specs": { "Thương hiệu": "Logitech", "Kết nối": "Bluetooth / Logi Bolt", "DPI": "8000", "Bảo hành": "12 tháng" } },
    { "id": 6, "name": "Màn hình LG UltraGear 27GP850 27\" 2K", "category": "man-hinh", "categoryName": "Màn hình", "price": 5490000, "oldPrice": 6490000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=LG+27GP850", "description": "Màn hình gaming 27 inch QHD 165Hz, tấm nền Nano IPS, hỗ trợ G-Sync.", "stock": 6, "rating": 4.8, "sold": 130, "isNew": true, "specs": { "Thương hiệu": "LG", "Kích thước": "27 inch", "Tần số quét": "165 Hz", "Bảo hành": "24 tháng" } },
    { "id": 7, "name": "Màn hình Dell P2422H 24\" Full HD", "category": "man-hinh", "categoryName": "Màn hình", "price": 3190000, "oldPrice": 0, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=Dell+P2422H", "description": "Màn hình văn phòng 24 inch chân đế xoay dọc, chống chói ComfortView Plus.", "stock": 18, "rating": 4.5, "sold": 260, "isNew": false, "specs": { "Thương hiệu": "Dell", "Kích thước": "23.8 inch", "Độ phân giải": "1920 x 1080", "Bảo hành": "36 tháng" } },
    { "id": 8, "name": "Màn hình ASUS TUF VG247Q1A 24\" 165Hz", "category": "man-hinh", "categoryName": "Màn hình", "price": 3690000, "oldPrice": 4190000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=ASUS+VG247Q1A", "description": "Màn hình gaming 24 inch Full HD 165Hz, 1ms, tấm nền VA cho màu đen sâu.", "stock": 3, "rating": 4.6, "sold": 88, "isNew": false, "specs": { "Thương hiệu": "ASUS", "Kích thước": "23.8 inch", "Tần số quét": "165 Hz", "Bảo hành": "36 tháng" } },
    { "id": 9, "name": "Sạc dự phòng Anker PowerCore 20.000mAh", "category": "phu-kien", "categoryName": "Phụ kiện", "price": 890000, "oldPrice": 1090000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=Anker+PowerCore", "description": "Sạc dự phòng dung lượng lớn, công suất 22.5W, sạc được 2 thiết bị cùng lúc.", "stock": 40, "rating": 4.6, "sold": 610, "isNew": false, "specs": { "Thương hiệu": "Anker", "Dung lượng": "20.000 mAh", "Công suất": "22.5 W", "Bảo hành": "18 tháng" } },
    { "id": 10, "name": "Đế tản nhiệt laptop CoolCold X6", "category": "phu-kien", "categoryName": "Phụ kiện", "price": 320000, "oldPrice": 0, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=CoolCold+X6", "description": "Đế tản nhiệt 6 quạt, 5 mức chỉnh góc nghiêng, đèn LED dịu mắt.", "stock": 30, "rating": 4.3, "sold": 150, "isNew": false, "specs": { "Thương hiệu": "CoolCold", "Số quạt": "6 quạt", "Kích thước hỗ trợ": "Lên đến 17 inch", "Bảo hành": "6 tháng" } },
    { "id": 11, "name": "Đồng hồ thông minh Xiaomi Watch S1", "category": "thong-minh", "categoryName": "Thiết bị thông minh", "price": 2790000, "oldPrice": 3290000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=Xiaomi+Watch+S1", "description": "Đồng hồ thông minh mặt kính sapphire, đo nhịp tim – SpO2, pin dùng đến 12 ngày.", "stock": 9, "rating": 4.5, "sold": 175, "isNew": true, "specs": { "Thương hiệu": "Xiaomi", "Màn hình": "AMOLED 1.43 inch", "Pin": "12 ngày", "Bảo hành": "12 tháng" } },
    { "id": 12, "name": "Camera an ninh Xiaomi C400", "category": "thong-minh", "categoryName": "Thiết bị thông minh", "price": 750000, "oldPrice": 890000, "image": "https://placehold.co/600x400/e2f0ea/1b4d3a?text=Xiaomi+C400", "description": "Camera trong nhà độ phân giải 2K, xoay quét 360 độ, đàm thoại hai chiều.", "stock": 0, "rating": 4.4, "sold": 230, "isNew": false, "specs": { "Thương hiệu": "Xiaomi", "Độ phân giải": "2K", "Kết nối": "Wi-Fi 2.4 GHz", "Bảo hành": "12 tháng" } }
  ],
  "categories": [
    { "id": 1, "slug": "am-thanh", "name": "Âm thanh", "icon": "🎧", "description": "Tai nghe, loa Bluetooth" },
    { "id": 2, "slug": "ban-phim", "name": "Bàn phím & Chuột", "icon": "⌨️", "description": "Phím cơ, chuột văn phòng & gaming" },
    { "id": 3, "slug": "man-hinh", "name": "Màn hình", "icon": "🖥️", "description": "Màn hình văn phòng, đồ họa, gaming" },
    { "id": 4, "slug": "phu-kien", "name": "Phụ kiện", "icon": "🔌", "description": "Sạc dự phòng, cáp, đế tản nhiệt" },
    { "id": 5, "slug": "thong-minh", "name": "Thiết bị thông minh", "icon": "⌚", "description": "Đồng hồ, camera an ninh" }
  ],
  "users": [
    { "id": 1, "email": "sv@fpt.edu.vn", "password": "123456", "name": "Nguyễn Văn Sinh Viên", "role": "customer", "phone": "0901234567", "address": "123 Nguyễn Văn Cừ, TP. Hồ Chí Minh" },
    { "id": 2, "email": "admin@vueshop.vn", "password": "admin123", "name": "Quản trị viên VueShop", "role": "admin", "phone": "19001234", "address": "123 Nguyễn Văn Cừ, TP. Hồ Chí Minh" }
  ],
  "orders": []
}
```

Chạy thử terminal 1:

```bash
npm run api
```

Mở trình duyệt: `http://localhost:3001/products` → thấy mảng 12 sản phẩm; `http://localhost:3001/products/1` → sản phẩm Sony; `http://localhost:3001/users` → 2 tài khoản; `http://localhost:3001/orders` → `[]`.

> ⚠️ Tên file là **`db.json`** (chữ thường) đúng như trong script `"api"`. Sai tên sẽ báo lỗi không tìm thấy file. Nên commit `db.json` lên Git để cả nhóm dùng chung dữ liệu mẫu.

### Bước 3. Tạo file `.env` ở thư mục gốc

```ini
VITE_API_URL=http://localhost:3001
```

### Bước 4. Tạo `src/services/api.js`

Tạo thư mục `src/services/` và file:

```js
// src/services/api.js
import axios from 'axios'

// Instance dùng chung cho toàn app: cấu hình baseURL, timeout, header mặc định
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3001',
  timeout: 10000,
  headers: { 'Content-Type': 'application/json' },
})

// 1. Request interceptor: tự gắn token (nếu có) vào header Authorization
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('vueshop_token')
    if (token) config.headers.Authorization = `Bearer ${token}`
    return config
  },
  (error) => Promise.reject(error)
)

// 2. Response interceptor: trả thẳng response.data và chuẩn hóa thông báo lỗi
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const message =
      error.response?.data?.message ||
      (error.code === 'ECONNABORTED'
        ? 'Yêu cầu quá thời gian chờ (timeout).'
        : 'Không kết nối được máy chủ. Hãy kiểm tra đã chạy "npm run api" chưa!')
    return Promise.reject(new Error(message))
  }
)

export default api
```

> 💡 Nhờ interceptor response trả về `response.data`, khi dùng `const list = await api.get('/products')` thì `list` **chính là mảng sản phẩm** (không viết `res.data`). Khi lỗi, `catch (err)` nhận `Error` với `err.message` tiếng Việt như trên.

### Bước 5. Tạo `src/components/FlashSaleBanner.vue` (minh họa lifecycle)

```vue
<script setup>
import { ref, computed, onMounted, onBeforeUnmount, onUnmounted } from 'vue'

const props = defineProps({
  endTime: { type: Number, required: true },        // timestamp kết thúc (ms)
  title: { type: String, default: '⚡ Flash Sale' },
})
const emit = defineEmits(['expired'])

const now = ref(Date.now())
let timerId = null                                 // không cần reactive: chỉ dùng để clear

const remaining = computed(() => Math.max(0, props.endTime - now.value))
const hours = computed(() => String(Math.floor(remaining.value / 3600000)).padStart(2, '0'))
const minutes = computed(() => String(Math.floor((remaining.value % 3600000) / 60000)).padStart(2, '0'))
const seconds = computed(() => String(Math.floor((remaining.value % 60000) / 1000)).padStart(2, '0'))
const isExpired = computed(() => remaining.value === 0)

onMounted(() => {
  console.log('[FlashSaleBanner] onMounted: tạo setInterval đếm ngược mỗi giây')
  timerId = setInterval(() => {
    now.value = Date.now()
    if (remaining.value === 0) {
      clearInterval(timerId)
      timerId = null
      emit('expired')
    }
  }, 1000)
})

onBeforeUnmount(() => {
  console.log('[FlashSaleBanner] onBeforeUnmount: component sắp bị gỡ khỏi DOM')
})

onUnmounted(() => {
  console.log('[FlashSaleBanner] onUnmounted: clearInterval để không rò rỉ bộ nhớ')
  if (timerId) clearInterval(timerId)
})
</script>

<template>
  <div class="alert alert-warning d-flex flex-wrap align-items-center justify-content-between gap-2 mb-0">
    <span class="fw-semibold">{{ title }} – kết thúc sau</span>
    <span v-if="!isExpired" class="fs-5 fw-bold font-monospace">{{ hours }}:{{ minutes }}:{{ seconds }}</span>
    <span v-else class="badge bg-danger">Đã kết thúc</span>
  </div>
</template>
```

> 💡 Vì sao cần `onUnmounted` để `clearInterval`? Nếu component bị gỡ (bởi `v-if`) mà timer vẫn chạy, cứ mỗi giây callback vẫn chạy, giữ component trong bộ nhớ → **rò rỉ bộ nhớ (memory leak)** và có thể gọi `emit` trên component đã chết.

### Bước 6. Thay toàn bộ `<script setup>` trong `App.vue`

Xóa 2 import `products`/`categories` từ `src/data/` (có thể xóa luôn thư mục `src/data/` sau khi hoàn thành). Thay `<script setup>` bằng:

```vue
<script setup>
import { ref, reactive, computed, provide, onMounted } from 'vue'
import api from './services/api'
import { formatPrice } from './utils/format'
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import ProductCard from './components/ProductCard.vue'
import CartItem from './components/CartItem.vue'
import BaseModal from './components/BaseModal.vue'
import AppToast from './components/AppToast.vue'
import ProductGrid from './components/ProductGrid.vue'
import InfoTabs from './components/InfoTabs.vue'
import FlashSaleBanner from './components/FlashSaleBanner.vue'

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

// ================= DỮ LIỆU TỪ API (Buổi 10) =================
const products = ref([])        // rỗng lúc đầu, được điền sau khi gọi API
const categories = ref([])
const loading = ref(true)       // true → hiển thị spinner
const error = ref('')           // '' → không có lỗi

// Flash Sale: minh họa lifecycle (mount tạo timer, unmount dọn timer)
const showFlashSale = ref(true)
const flashSaleEnd = Date.now() + 2 * 60 * 60 * 1000   // 2 giờ kể từ lúc mở trang

// ===== Giá trị dẫn xuất, an toàn khi products còn rỗng =====
const featured = computed(() => products.value[featuredIndex.value] ?? products.value[0] ?? null)
const featuredOptions = computed(() => [0, 1, 9, 4].map((i) => products.value[i]).filter(Boolean))
const discountPercent = computed(() => {
  const p = featured.value
  return p && p.oldPrice > p.price ? Math.round((1 - p.price / p.oldPrice) * 100) : 0
})
const savings = computed(() => {
  const p = featured.value
  return p && p.oldPrice > p.price ? p.oldPrice - p.price : 0
})
const stockPercent = computed(() => (featured.value ? Math.min(featured.value.stock * 4, 100) : 0))

// ================= GIỎ HÀNG =================
const cart = ref([])
const couponInput = ref('')
const appliedCoupon = ref('')

function addToCart(product) {
  if (product.stock === 0) return
  const existing = cart.value.find((item) => item.id === product.id)

  if (existing) {
    if (existing.quantity < product.stock) {
      existing.quantity++
    } else {
      notify(`Chỉ còn tối đa ${product.stock} sản phẩm "${product.name}" trong kho.`, 'warning')
      return
    }
  } else {
    cart.value.push({
      id: product.id,
      name: product.name,
      price: product.price,
      image: product.image,
      quantity: 1,
      stock: product.stock,
    })
  }
  notify(`Đã thêm "${product.name}" vào giỏ hàng.`)
}

function increase(item) {
  if (item.quantity < item.stock) {
    item.quantity++
  } else {
    notify(`Số lượng tối đa cho "${item.name}" là ${item.stock}.`, 'warning')
  }
}

function decrease(item) {
  if (item.quantity > 1) item.quantity--
  else removeFromCart(item.id)
}

function removeFromCart(id) {
  cart.value = cart.value.filter((item) => item.id !== id)
  notify('Đã xóa sản phẩm khỏi giỏ hàng.', 'info')
}

function clearCart() {
  if (cart.value.length === 0) return
  const confirmed = window.confirm('Bạn có chắc muốn xóa toàn bộ giỏ hàng?')
  if (!confirmed) return
  cart.value = []
  appliedCoupon.value = ''
  couponInput.value = ''
  notify('Đã xóa toàn bộ giỏ hàng.', 'info')
}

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

const itemCount = computed(() => cart.value.reduce((sum, item) => sum + item.quantity, 0))
const subtotal = computed(() => cart.value.reduce((sum, item) => sum + item.price * item.quantity, 0))
const discountAmount = computed(() =>
  appliedCoupon.value === 'VUESHOP10' ? Math.round(subtotal.value * 0.1) : 0
)
const shippingFee = computed(() => {
  if (subtotal.value === 0) return 0
  return subtotal.value >= 500000 ? 0 : 30000
})
const total = computed(() => subtotal.value - discountAmount.value + shippingFee.value)

// ================= BỘ LỌC SẢN PHẨM =================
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

// ================= FORM ĐẶT HÀNG =================
const orderForm = reactive({
  fullName: '',
  phone: '',
  email: '',
  address: '',
  payment: 'cod',
  note: '',
  agree: false,
})
const formErrors = ref([])
const orders = ref([])          // các đơn đã đặt trong phiên làm việc (lấy từ response POST)
const lastOrder = ref(null)
const submitting = ref(false)   // đang gửi POST /orders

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

async function submitOrder() {
  formErrors.value = validateOrder()
  if (formErrors.value.length > 0) return

  const orderPayload = {
    createdAt: new Date().toISOString(),
    userId: null,                 // Buổi 11: gán id người dùng đang đăng nhập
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

  submitting.value = true
  try {
    // POST /orders: json-server tự sinh id và trả về bản ghi vừa tạo
    const created = await api.post('/orders', orderPayload)
    orders.value.unshift(created)
    lastOrder.value = created
    notify(`Đặt hàng thành công! Mã đơn #${created.id}.`)

    // Reset form và giỏ hàng sau khi đặt thành công
    Object.assign(orderForm, {
      fullName: '',
      phone: '',
      email: '',
      address: '',
      payment: 'cod',
      note: '',
      agree: false,
    })
    cart.value = []
    appliedCoupon.value = ''
    couponInput.value = ''
  } catch (err) {
    notify(`Đặt hàng thất bại: ${err.message}`, 'danger')
  } finally {
    submitting.value = false
  }
}

// ================= TAB THÔNG TIN + SLOT ĐỘNG =================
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

// ================= MODAL CHÍNH SÁCH + TOAST =================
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

// ================= LIFECYCLE: TẢI DỮ LIỆU KHI MOUNT =================
async function loadData() {
  loading.value = true
  error.value = ''
  try {
    // Gọi song song 2 API, chờ cả hai xong
    const [productList, categoryList] = await Promise.all([
      api.get('/products'),
      api.get('/categories'),
    ])
    products.value = productList
    categories.value = categoryList
  } catch (err) {
    error.value = err.message
    notify(err.message, 'danger')
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  console.log('[App] onMounted: bắt đầu tải dữ liệu từ json-server')
  loadData()
})
</script>
```

### Bước 7. Cập nhật `<template>` trong `App.vue`

**(a) Bọc nội dung chính bằng trạng thái loading / error** – ngay sau `<AppHeader ... />`, thêm:

```html
<!-- Đang tải dữ liệu -->
<div v-if="loading" class="container py-5 text-center">
  <div class="spinner-border text-success" role="status" aria-hidden="true"></div>
  <p class="mt-3 text-muted mb-0">Đang tải dữ liệu VueShop...</p>
</div>

<!-- Tải thất bại -->
<div v-else-if="error" class="container py-5">
  <div class="alert alert-danger d-flex flex-wrap align-items-center justify-content-between gap-2 mb-0">
    <span>⚠️ {{ error }}</span>
    <button type="button" class="btn btn-sm btn-outline-danger" @click="loadData">Thử lại</button>
  </div>
</div>

<!-- Thành công: bọc toàn bộ các section từ HERO đến CAM KẾT -->
<template v-else>
```

Sau đó, tìm thẻ `<AppFooter :shop="shop" @open-policy="showPolicy = true" />` và thêm dòng `</template>` **ngay trước** nó để đóng nhánh `v-else`. (Modal `BaseModal`, `AppToast` vẫn nằm ngoài, luôn hoạt động.)

> ⚠️ Khi `products` còn rỗng (lúc loading), mọi biểu thức dùng `featured`, `products.length`... sẽ lỗi nếu nằm ngoài `v-else`. Vì vậy **toàn bộ** section HERO, sản phẩm nổi bật, InfoTabs, sản phẩm, danh mục, giỏ hàng, đặt hàng, cam kết phải nằm trong `<template v-else>`.

**(b) Thêm Flash Sale vào hero** – trong `<div class="container py-4">` của hero, chèn khối sau ngay **trước** khối `<div class="alert py-2 px-3 ...">` (thông báo freeship):

```html
<div class="mb-3" style="max-width: 560px">
  <FlashSaleBanner
    v-if="showFlashSale"
    :end-time="flashSaleEnd"
    title="⚡ Flash Sale cuối tuần"
    @expired="notify('Flash Sale đã kết thúc!', 'warning')"
  />
</div>
<button type="button" class="btn btn-sm btn-outline-light mb-3" @click="showFlashSale = !showFlashSale">
  {{ showFlashSale ? 'Ẩn Flash Sale (unmount component)' : 'Hiện Flash Sale (mount component)' }}
</button>
```

**(c) Nút "Đặt hàng" có trạng thái đang gửi** – thay nút submit trong form đặt hàng bằng:

```html
<button type="submit" class="btn btn-primary btn-lg" :disabled="submitting">
  <span v-if="submitting" class="spinner-border spinner-border-sm me-2" aria-hidden="true"></span>
  {{ submitting ? 'Đang đặt hàng...' : 'Đặt hàng' }}
</button>
```

### Bước 8. Kiểm tra (chạy ở 2 terminal)

| Kịch bản | Cách làm | Kết quả mong đợi |
|---|---|---|
| API hoạt động | Mở `http://localhost:3001/products` | Mảng JSON 12 sản phẩm |
| Tải dữ liệu | `npm run dev`, mở `http://localhost:5173` (có thể bật Network → Slow 3G để thấy spinner) | Lúc đầu thấy spinner "Đang tải dữ liệu VueShop...", sau đó trang hiện đủ 12 sản phẩm, 5 danh mục từ API |
| Lỗi kết nối | Tắt terminal `npm run api` (Ctrl+C) rồi tải lại trang | Sau ~10s hoặc ngay lập tức hiện alert đỏ "Không kết nối được máy chủ..." + nút "Thử lại"; đồng thời toast đỏ |
| Thử lại | Bật lại `npm run api` rồi bấm "Thử lại" | Trang tải lại dữ liệu thành công |
| Lifecycle Flash Sale | Quan sát đồng hồ đếm lùi mỗi giây; mở Console | Thấy log `[App] onMounted...`, `[FlashSaleBanner] onMounted...` |
| Dọn timer | Bấm "Ẩn Flash Sale (unmount component)" rồi bật lại | Console lần lượt: `onBeforeUnmount` → `onUnmounted` (khi ẩn), `onMounted` (khi hiện); đồng hồ dừng khi ẩn và đếm tiếp từ thời gian thực khi hiện lại |
| Đặt hàng qua API | Thêm sản phẩm, điền form hợp lệ, bấm "Đặt hàng" | Nút chuyển "Đang đặt hàng..." (disable) rồi toast xanh "Đặt hàng thành công! Mã đơn #1."; alert xanh xác nhận hiện ra; giỏ trống. Mở `http://localhost:3001/orders` thấy đơn mới có `id: 1`, `status: "pending"` |
| Đặt hàng thất bại | Tắt `npm run api`, thêm sản phẩm, điền form, bấm "Đặt hàng" | Toast đỏ "Đặt hàng thất bại: Không kết nối được máy chủ..."; nút trở lại "Đặt hàng"; giỏ hàng **không** bị xóa (nhờ `catch` không reset) |
| Không còn dùng dữ liệu tĩnh | Tìm trong `App.vue` | Không còn `from './data/...'`; có thể xóa thư mục `src/data/` |

> ⚠️ **Lỗi thường gặp**
> - Quên chạy `npm run api` → mọi request lỗi `ERR_CONNECTION_REFUSED`; interceptor đổi thành thông báo "Không kết nối được máy chủ...". Kiểm tra terminal 3001 trước tiên.
> - Cài `json-server` bản mới nhất (v1 beta) → script `--watch` không còn phù hợp, báo lỗi cú pháp. Luôn ghim `json-server@0.17.4` như hướng dẫn.
> - Đặt `db.json` sai thư mục hoặc sai tên → json-server không tìm thấy file dữ liệu.
> - Viết `const list = await api.get('/products'); products.value = list.data` → `list` đã là mảng (do response interceptor bóc `data`), `list.data` là `undefined` → template lỗi. Quy ước: `api.get/post...` trả về **dữ liệu đã bóc**.
> - Quên `await` trong `submitOrder` (`const created = api.post(...)`) → `created` là Promise, `created.id` undefined, đơn vẫn có thể được tạo nhưng thông báo sai; luôn `await`.
> - Quên `try/catch/finally` → khi lỗi, `submitting` mãi là `true`, nút bị khóa vĩnh viễn.
> - Đặt logic chính trong `onUpdated` mà bên trong lại ghi state → vòng lặp render vô hạn.
> - `setInterval` trong `onMounted` nhưng không `clearInterval` khi unmount → nhiều timer cùng chạy, log/emit lặp lại sau mỗi lần bật/tắt. Luôn dọn trong `onUnmounted`.
> - Đặt `onMounted` sau một câu lệnh `await` hoặc bên trong hàm → hook không được đăng ký, Vue cảnh báo *"onMounted is called when there is no active component instance"*.
> - Template còn dùng `products.length`/`featured.name` ngoài vùng `v-else` → khi đang loading, `featured` là `null` → lỗi `Cannot read properties of null`. Bọc đúng `<template v-else>`.
> - Dùng `onMounted(async () => { ... })` dài dòng: bản thân `onMounted` **không** chờ Promise; nên tách hàm `loadData()` gọi bên trong như bài.
> - Quên `import { onMounted } from 'vue'` → `onMounted is not defined`.
> - Sửa `.env` mà không khởi động lại `npm run dev` → `import.meta.env.VITE_API_URL` vẫn là giá trị cũ.

### ✅ Checklist cuối buổi

- [ ] `npm i axios`, `npm i -D json-server@0.17.4`; `package.json` có script `"api": "json-server --watch db.json --port 3001"`.
- [ ] `db.json` ở thư mục gốc đủ 12 sản phẩm, 5 danh mục, 2 người dùng, `orders: []`; truy cập `http://localhost:3001/products` chạy.
- [ ] `.env` có `VITE_API_URL=http://localhost:3001`.
- [ ] `src/services/api.js` tạo instance `axios.create` với `baseURL` từ biến môi trường (có fallback), `timeout`, 2 interceptor (request gắn token `vueshop_token`, response bóc `data` + chuẩn hóa lỗi).
- [ ] `FlashSaleBanner.vue` đếm ngược từ `endTime`; `onMounted` tạo interval; `onBeforeUnmount` log; `onUnmounted` clear interval; hết giờ phát `expired` một lần.
- [ ] `App.vue` có `products`, `categories`, `loading`, `error`; `loadData()` dùng `Promise.all` gọi `/products` và `/categories`; `onMounted` gọi `loadData`.
- [ ] Template có 3 nhánh `v-if="loading"` / `v-else-if="error"` (kèm nút Thử lại) / `v-else` bọc nội dung; có nút bật/tắt Flash Sale trong hero.
- [ ] `submitOrder` là `async`: `await api.post('/orders', orderPayload)`; có `submitting` disable nút; thành công thì lưu `lastOrder`, reset form, xóa giỏ; thất bại thì toast đỏ và giữ nguyên giỏ.
- [ ] Đã xóa import từ `src/data/`; thao tác giỏ, mã giảm giá, đặt hàng vẫn hoạt động như các buổi trước.

---

## 🧠 Tóm tắt buổi học

- Vòng đời component: `setup` → `onBeforeMount` → `onMounted` → (`onBeforeUpdate` → `onUpdated`) → `onBeforeUnmount` → `onUnmounted`; gọi API trong `onMounted`, dọn timer/listener trong `onUnmounted`; tên đúng là `onUpdated` (không phải `onUpdate`).
- Axios: `axios.create({ baseURL, timeout, headers })`; interceptor request gắn token, interceptor response bóc `response.data` và chuẩn hóa lỗi; gọi API bằng `async/await` + `try/catch/finally`; luôn có state `loading`, `error` và nút thử lại.
- json-server 0.17.4 đọc `db.json` tạo REST API tại cổng 3001; Vite đọc biến môi trường tiền tố `VITE_` từ `.env` qua `import.meta.env`.

## 📝 Bài tập về nhà

1. Thêm nút "Xóa đơn" cho từng đơn? Chưa có trang đơn hàng — thay vào đó, trong `submitOrder` sau khi tạo đơn, gọi thêm `api.patch('/products/' + item.id, { stock: item.stock - item.quantity })` cho từng sản phẩm trong đơn để trừ tồn kho trên server (dùng `Promise.all`). Sau đó tải lại trang kiểm tra số lượng tồn kho đã giảm.
2. Tạo component `ServerStatus.vue`: khi mount gọi `api.get('/products')` sau mỗi 10 giây (dùng `setInterval`), hiển thị "🟢 API hoạt động" / "🔴 Mất kết nối"; nhớ `clearInterval` trong `onUnmounted`.
3. Thêm `onUpdated` vào `FlashSaleBanner` để đếm số lần component cập nhật (biến thường `let updateCount = 0`) và `console.log`; giải thích vì sao một phút có khoảng 60 lần cập nhật.
4. Vì sao cần `finally { submitting.value = false }`? Nếu chỉ đặt `submitting.value = false` sau `await api.post(...)` (không có `finally`) thì điều gì xảy ra khi API lỗi?

## ❓ Câu hỏi ôn tập nhanh

<details>
<summary>1. Vì sao gọi API nên đặt trong `onMounted` mà không phải trong thân `<script setup>` (hoặc `onUpdated`)?</summary>
Thân `setup` chạy trước khi component được gắn vào DOM và trước khi toàn bộ computed/template sẵn sàng; gọi API ở đó làm chậm quá trình render ban đầu và khó quản lý trạng thái loading. `onMounted` chạy sau khi component đã hiển thị lần đầu, phù hợp để bắt đầu tải dữ liệu. `onUpdated` chạy sau mỗi lần cập nhật — đặt gọi API ở đó sẽ gây gọi lặp vô hạn khi dữ liệu tải về làm component cập nhật.
</details>

<details>
<summary>2. Hook nào dùng để dọn `setInterval`? Điều gì xảy ra nếu quên?</summary>
Dùng `onUnmounted` (hoặc `onBeforeUnmount` nếu cần dọn trước khi DOM bị gỡ). Nếu quên `clearInterval`, timer tiếp tục chạy sau khi component bị gỡ khỏi DOM: tốn tài nguyên, giữ tham chiếu đến component (rò rỉ bộ nhớ), và callback vẫn gọi `emit`/sửa state trên component không còn tồn tại.
</details>

<details>
<summary>3. Vì sao dùng `axios.create` tạo instance `api.js` thay vì gọi `axios.get('http://localhost:3001/...')` rải rác?</summary>
Tập trung cấu hình `baseURL`, `timeout`, header, interceptor ở một chỗ; đổi môi trường chỉ cần đổi `VITE_API_URL`; mọi request tự động gắn token và xử lý lỗi thống nhất; code ở component gọn (`api.get('/products')`), dễ bảo trì và thay đổi (ví dụ đổi sang back-end thật chỉ sửa một file).
</details>

<details>
<summary>4. Trong `loadData`, vì sao dùng `Promise.all` thay vì `await api.get('/products')` rồi mới `await api.get('/categories')`?</summary>
`Promise.all` chạy hai request **song song**, tổng thời gian chờ xấp xỉ request chậm nhất; nếu `await` lần lượt thì phải cộng dồn thời gian của cả hai. Nếu một trong hai lỗi, `Promise.all` reject và `catch` xử lý chung.
</details>

<details>
<summary>5. `err.message` trong `catch` của `App.vue` lấy từ đâu?</summary>
Từ response interceptor trong `api.js`: khi có lỗi mạng hoặc HTTP ngoài 2xx, interceptor nhận `error`, tự tạo `new Error(message tiếng Việt)` và `Promise.reject` nó. Nhờ vậy `catch (err)` ở mọi nơi gọi API đều nhận được thông báo thân thiện thay vì `AxiosError: Request failed with status code 404`.
</details>

