<div align="center">

<img src="./STEM_THTHDHSP_LOGO.png" alt="STEM Club Logo" width="140">

# STEM Club · Equipment Inventory System

**STEM Club - Experimental High School HCMUE**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_Database-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white)
![Built with Claude](https://img.shields.io/badge/AI--assisted-Claude-D97757?style=flat-square)

**[🇬🇧 English](#english) · [🇻🇳 Tiếng Việt](#tiếng-việt)**

</div>

---

<a id="english"></a>

# 🇬🇧 English

## About

A real-time equipment borrowing and returning website for the STEM Club of Experimental High School HCMUE (Ho Chi Minh City University of Education). It helps the club manage all of its tools and devices transparently. Members can browse the inventory, register to borrow items and follow the borrowing history right in the browser, with no sign-in or installation required. Data is synced in **real time**, so every change appears instantly on every device.

## Development Team

| Role | Member |
|---|---|
| **Website Founder** | Lai Lý Thủy Tiên |
| **Website Co-Founder** | Nguyễn Hà Phương |

## Features

- **Equipment inventory:** tools shown as cards with a photo, the stock quantity and the quantity currently borrowed.
- **Search and filters:** search by name and filter by *Available*, *All borrowed*, *Fixed* and *Under repair*.
- **Borrow registration:** enter full name, class, quantity, purpose, borrow date and expected return date. The system automatically checks the remaining stock and the validity of the dates.
- **Borrow log:** a complete tracking table with *Borrowing / Returned* status, return notes and proof photos, and an automatic **Overdue** label for late returns.
- **Quick statistics:** total equipment types, items currently borrowed and total original quantity.
- **Bilingual Vietnamese / English:** switch languages with a single click.
- **Light / dark mode:** remembers the user's choice.
- **Responsive:** looks great on phones, tablets and desktops.
- **Brand identity:** a 4-color stripe and a glowing STEM logo that follows the club's logo colors, consistent with the official website.

## Development Process

The website was built through a loop of **design → try → refine → test**, with AI assistance for writing code.

```mermaid
flowchart LR
    A[Design the framework] --> B[Prompt]
    B --> C[Refine]
    C --> D[Prompt]
    D --> E[Test and fix bugs]
    E --> F[Done]
    E -. bugs remain .-> D
```

| Step | Description |
|---|---|
| **1. Design the framework** | The team defines the club's needs, the pages required, the brand palette based on the STEM logo and the overall layout. |
| **2. Prompt** | Describe the requirements to the AI to build the first version of the source code. |
| **3. Refine** | The team reviews the result and adjusts the interface, content and features to match the club's real needs. |
| **4. Prompt** | Keep describing the changes needed, repeating until the result is satisfactory. |
| **5. Test and fix bugs** | The team tests on multiple devices, reports issues and fixes them until the site runs stably. |
| **6. Done** | Deploy to GitHub Pages and put it into use. |

### AI Usage Disclosure

The website's source code was written with the assistance of **Claude (Anthropic)**. The ideas, design framework, interface direction, content, testing and final decisions were all made by the team. AI served as a programming assistant, and the entire product was reviewed by the team before use.

## Tech Stack

| Component | Technology |
|---|---|
| Interface | HTML5, plain CSS3 (no framework) |
| Logic | JavaScript ES6+ (ES Modules) |
| Database | Firebase Realtime Database |
| Fonts | Inter, Source Serif 4, Fraunces (Google Fonts) |
| Deployment | GitHub Pages |
| Coding assistant | Claude (Anthropic) |

## Project Structure

```text
.
├── index.html                # The entire interface and application logic
├── STEM_THTHDHSP_LOGO.png    # Club logo (also used as favicon)
├── CLB.jpg                   # Home page banner image
└── README.md
```

## Installation Guide

### 1. Get the source code

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Prepare the assets

Place these two image files in the same folder as `index.html`:

- `STEM_THTHDHSP_LOGO.png`: the club logo
- `CLB.jpg`: the home page banner image

### 3. Configure Firebase

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Open **Build → Realtime Database** and create a database.
3. Copy your **Database URL**.
4. Open `index.html`, find the configuration block and replace it with your URL:

```js
const firebaseConfig = {
    databaseURL: "https://<your-project>-default-rtdb.<region>.firebasedatabase.app"
};
```

> **Security note:** set up proper **Realtime Database Rules** to protect the club's data. Do not leave the database open for anyone to read and write once the website is in real use.

### 4. Run locally

Because the page uses ES Modules, open it through a local server instead of double-clicking the file:

```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .
```

Then visit `http://localhost:8000`.

### 5. Deploy to GitHub Pages

1. Push the source code to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. Wait a few minutes, and the website will be available at `https://<your-username>.github.io/<your-repo>/`.

## Usage

### Borrow equipment

1. Open the **Equipment** tab and find the item you need.
2. Click **Borrow** on the matching card.
3. Fill in your full name, class, quantity, purpose, borrow date and expected return date.
4. Click **Confirm Borrow**. The details are recorded in the log immediately.

### Follow the log

Open the **Borrow Log** tab to see who is borrowing what, the due dates, the status and the return proof photos.

### Return equipment

When returning items, please bring them to the **Executive Board** so they can be confirmed and updated in the system.

## Data Structure

Data is stored in Firebase Realtime Database with the following structure:

```text
/
├── items/            # Equipment list
│   └── { id, name, totalQty, status, img }
├── logs/             # Borrow log
│   └── { id, itemId, itemName, borrower, className, qty, purpose,
│         borrowDate, returnDate, status, returnNote, returnImg }
└── lastUpdated       # Time of the latest update
```

Equipment statuses: `Cho mượn` (available to borrow), `Cố định` (fixed), `Đang hư / Cần sửa chữa` (broken / needs repair).
Borrow statuses: `Đang mượn` (borrowing), `Đã trả` (returned).

## Customization

**Change the brand colors:** edit the CSS variables in the `:root` block.

```css
--c-s: #3BA9E8;  /* S - blue   */
--c-t: #8DC63F;  /* T - green  */
--c-e: #FFC20E;  /* E - yellow */
--c-m: #EF4B5F;  /* M - red    */
```

**Change the text:** all Vietnamese / English strings live in the `I18N` object in the `<script>` section at the bottom of `index.html`.

## Contact

| | |
|---|---|
| **Address** | 280 An Dương Vương, Chợ Quán Ward, Ho Chi Minh City |
| **Email** | [ththstem@hcmue.edu.vn](mailto:ththstem@hcmue.edu.vn) |
| **Facebook** | [facebook.com/STEMthth](https://www.facebook.com/STEMthth) |
| **Club Website** | [ththstem.github.io/STEM_THTHDHSP_PAGE](https://ththstem.github.io/STEM_THTHDHSP_PAGE/) |

<div align="right"><a href="#english">⬆ Back to top</a></div>

---

<a id="tiếng-việt"></a>

# 🇻🇳 Tiếng Việt
# STEM Club · Hệ Thống Quản Lý Kho Thiết Bị

## Giới thiệu

Đây là website mượn / trả dụng cụ theo thời gian thực của CLB STEM – Trường THTH ĐHSP TP.HCM, giúp CLB quản lý toàn bộ dụng cụ và thiết bị một cách minh bạch. Thành viên có thể xem kho, đăng ký mượn và theo dõi lịch sử mượn trả ngay trên trình duyệt, không cần đăng nhập hay cài đặt gì thêm. Dữ liệu được đồng bộ **thời gian thực**, nên mọi thay đổi xuất hiện ngay trên mọi thiết bị.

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

<div align="right"><a href="#tiếng-việt">⬆ Về đầu phần</a></div>

---

<div align="center">

© 2026 STEM Club – Experimental High School HCMUE. All rights reserved.

</div>
