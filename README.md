<div align="center">

<img src="./STEM_THTHDHSP_LOGO.png" alt="STEM Club Logo" width="140">

# STEM Club · Hệ Thống Quản Lý Kho Thiết Bị

**Website mượn / trả dụng cụ theo thời gian thực của CLB STEM – Trường THTH ĐHSP TP.HCM**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_Database-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white)
![Built with Claude](https://img.shields.io/badge/AI--assisted-Claude-D97757?style=flat-square)

</div>

---

## Giới thiệu

Đây là website giúp CLB STEM quản lý toàn bộ dụng cụ và thiết bị một cách minh bạch. Thành viên có thể xem kho, đăng ký mượn và theo dõi lịch sử mượn trả ngay trên trình duyệt, không cần đăng nhập hay cài đặt gì thêm. Dữ liệu được đồng bộ **thời gian thực**, nên mọi thay đổi xuất hiện ngay trên mọi thiết bị.

## Đội ngũ phát triển

| Vai trò | Thành viên |
|---|---|
| **Website Founder** | Lai Lý Thủy Tiên |
| **Website Co-Founder** | Nguyễn Hà Phương |

## Tính năng

- **Kho thiết bị:** hiển thị dụng cụ dạng thẻ kèm ảnh, số lượng tồn kho và số lượng đang được mượn.
- **Tìm kiếm và bộ lọc:** tìm theo tên, lọc theo *Sẵn sàng cho mượn*, *Đã mượn hết*, *Cố định*, *Đang sửa chữa*.
- **Đăng ký mượn:** điền họ tên, lớp, số lượng, mục đích, ngày mượn và ngày trả dự kiến. Hệ thống tự kiểm tra số lượng còn lại và tính hợp lệ của ngày.
- **Nhật ký mượn trả:** bảng theo dõi đầy đủ, có trạng thái *Đang mượn / Đã trả*, ghi chú và ảnh minh chứng khi trả, tự gắn nhãn **Quá hạn** khi trễ hẹn.
- **Thống kê nhanh:** tổng loại dụng cụ, số lượng đang mượn, tổng số lượng thiết bị gốc.
- **Song ngữ Việt / Anh:** chuyển ngôn ngữ chỉ với một cú bấm.
- **Chế độ sáng / tối:** ghi nhớ lựa chọn của người dùng.
- **Responsive:** hiển thị tốt trên điện thoại, máy tính bảng và máy tính.
- **Giao diện thương hiệu:** thanh 4 màu và logo STEM phát sáng theo màu logo CLB, đồng bộ với website chính thức.

## Quy trình xây dựng

Website được xây dựng theo vòng lặp **thiết kế → thử → chỉnh → kiểm thử**, với sự hỗ trợ của AI ở khâu viết mã.

```mermaid
flowchart LR
    A[Thiết kế khung] --> B[Prompt]
    B --> C[Chỉnh sửa]
    C --> D[Prompt]
    D --> E[Test và fix bug]
    E --> F[Hoàn thiện]
    E -. còn lỗi .-> D
```

| Bước | Nội dung |
|---|---|
| **1. Thiết kế khung** | Nhóm tự xác định nhu cầu của CLB, các trang cần có, bảng màu thương hiệu theo logo STEM và bố cục tổng thể. |
| **2. Prompt** | Mô tả yêu cầu cho AI để dựng bản mã nguồn đầu tiên. |
| **3. Chỉnh sửa** | Nhóm xem kết quả và điều chỉnh giao diện, nội dung, tính năng cho đúng với thực tế CLB. |
| **4. Prompt** | Tiếp tục mô tả các thay đổi cần làm, lặp lại cho đến khi đạt ý. |
| **5. Test, fix bug** | Nhóm tự kiểm thử trên nhiều thiết bị, báo lỗi và sửa cho đến khi chạy ổn định. |
| **6. Hoàn thiện** | Triển khai lên GitHub Pages và đưa vào sử dụng. |

### Khai báo sử dụng AI

Mã nguồn của website được viết với sự hỗ trợ của **Claude (Anthropic)**. Ý tưởng, thiết kế khung, định hướng giao diện, nội dung, kiểm thử và quyết định cuối cùng đều do nhóm thực hiện. AI đóng vai trò công cụ hỗ trợ lập trình, và toàn bộ sản phẩm đã được nhóm rà soát trước khi sử dụng.

## Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Giao diện | HTML5, CSS3 thuần (không dùng framework) |
| Xử lý | JavaScript ES6+ (ES Modules) |
| Cơ sở dữ liệu | Firebase Realtime Database |
| Font chữ | Inter, Source Serif 4, Fraunces (Google Fonts) |
| Triển khai | GitHub Pages |
| Hỗ trợ lập trình | Claude (Anthropic) |

## Cấu trúc thư mục

```text
.
├── index.html                # Toàn bộ giao diện và logic ứng dụng
├── STEM_THTHDHSP_LOGO.png    # Logo CLB (cũng dùng làm favicon)
├── CLB.jpg                   # Ảnh banner trang chủ
└── README.md
```

## Hướng dẫn cài đặt

### 1. Tải mã nguồn

```bash
git clone https://github.com/<ten-tai-khoan>/<ten-repo>.git
cd <ten-repo>
```

### 2. Chuẩn bị tài nguyên

Đặt hai tệp ảnh sau cùng thư mục với `index.html`:

- `STEM_THTHDHSP_LOGO.png`: logo CLB
- `CLB.jpg`: ảnh banner trang chủ

### 3. Khai báo Firebase

1. Truy cập [Firebase Console](https://console.firebase.google.com/) và tạo một dự án mới.
2. Vào **Build → Realtime Database** và tạo cơ sở dữ liệu.
3. Sao chép **Database URL** của bạn.
4. Mở `index.html`, tìm đoạn cấu hình và thay bằng URL của bạn:

```js
const firebaseConfig = {
    databaseURL: "https://<ten-du-an>-default-rtdb.<khu-vuc>.firebasedatabase.app"
};
```

> **Lưu ý bảo mật:** hãy thiết lập **Realtime Database Rules** phù hợp để bảo vệ dữ liệu của CLB. Không để chế độ cho phép mọi người đọc và ghi khi đưa website vào sử dụng thật.

### 4. Chạy thử trên máy

Vì trang dùng ES Modules, hãy mở bằng một máy chủ cục bộ thay vì nhấp đúp vào tệp:

```bash
# Dùng Python
python -m http.server 8000

# Hoặc dùng Node.js
npx serve .
```

Sau đó truy cập `http://localhost:8000`.

### 5. Triển khai lên GitHub Pages

1. Đẩy mã nguồn lên GitHub.
2. Vào **Settings → Pages**.
3. Ở mục **Source**, chọn nhánh `main` và thư mục `/ (root)`, rồi bấm **Save**.
4. Chờ vài phút, website sẽ khả dụng tại `https://<ten-tai-khoan>.github.io/<ten-repo>/`.

## Cách sử dụng

### Mượn dụng cụ

1. Vào tab **Kho Thiết Bị** và tìm thiết bị cần mượn.
2. Bấm **Mượn Thiết Bị** trên thẻ tương ứng.
3. Điền họ tên, lớp, số lượng, mục đích, ngày mượn và ngày trả dự kiến.
4. Bấm **Xác Nhận Mượn**. Thông tin được ghi vào nhật ký ngay lập tức.

### Theo dõi nhật ký

Vào tab **Nhật Ký Mượn Trả** để xem ai đang mượn gì, hạn trả, trạng thái và ảnh minh chứng khi trả đồ.

### Trả dụng cụ

Khi trả đồ, vui lòng mang dụng cụ đến gặp **Ban chủ nhiệm** để được xác nhận và cập nhật vào hệ thống.

## Cấu trúc dữ liệu

Dữ liệu được lưu trên Firebase Realtime Database theo cấu trúc:

```text
/
├── items/            # Danh sách dụng cụ
│   └── { id, name, totalQty, status, img }
├── logs/             # Nhật ký mượn trả
│   └── { id, itemId, itemName, borrower, className, qty, purpose,
│         borrowDate, returnDate, status, returnNote, returnImg }
└── lastUpdated       # Thời điểm cập nhật gần nhất
```

Trạng thái dụng cụ gồm: `Cho mượn`, `Cố định`, `Đang hư / Cần sửa chữa`.
Trạng thái mượn trả gồm: `Đang mượn`, `Đã trả`.

## Tùy biến

**Đổi màu thương hiệu:** chỉnh các biến CSS trong khối `:root`.

```css
--c-s: #3BA9E8;  /* S - xanh dương */
--c-t: #8DC63F;  /* T - xanh lá   */
--c-e: #FFC20E;  /* E - vàng      */
--c-m: #EF4B5F;  /* M - đỏ        */
```

**Đổi nội dung chữ:** toàn bộ văn bản Việt / Anh nằm trong đối tượng `I18N` ở phần `<script>` cuối tệp `index.html`.

## Liên hệ

| | |
|---|---|
| **Địa chỉ** | 280 An Dương Vương, Phường Chợ Quán, TP. Hồ Chí Minh |
| **Email** | [ththstem@hcmue.edu.vn](mailto:ththstem@hcmue.edu.vn) |
| **Facebook** | [facebook.com/STEMthth](https://www.facebook.com/STEMthth) |
| **Website CLB** | [ththstem.github.io/STEM_THTHDHSP_PAGE](https://ththstem.github.io/STEM_THTHDHSP_PAGE/) |

---

<div align="center">

© 2026 STEM Club – Experimental High School HCMUE. All rights reserved.

</div>
