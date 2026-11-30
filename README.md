<div align="center">

<br/>

# ⛓️ BLOCKCHAIN E-LEARNING PLATFORM

### Nền tảng Học tập & Mô phỏng Tương tác Trực quan Công nghệ Blockchain

<br/>

<kbd>⚛️ React</kbd> &nbsp; <kbd>📘 TypeScript</kbd> &nbsp; <kbd>⚡ Vite</kbd> &nbsp; <kbd>🥟 Bun</kbd> &nbsp; <kbd>🎓 Giáo trình TS. Nguyễn Hoài Đức</kbd>

<br/><br/>

> *Biến những khái niệm mật mã học và mạng phi tập trung phức tạp thành trải nghiệm trực quan sinh động.*  
> **Xây dựng và chuyển thể dựa trên giáo trình học thuật của TS. Nguyễn Hoài Đức** *(được tác giả cấp phép phát triển)*.

<br/>

[✨ Phân hệ mô phỏng](#-các-phân-hệ-mô-phỏng-chính) &nbsp;•&nbsp; [🏗️ Kiến trúc luồng](#️-luồng-hoạt-động--kiến-trúc-mô-phỏng) &nbsp;•&nbsp; [🚀 Cài đặt](#-hướng-dẫn-cài-đặt--khởi-chạy) &nbsp;•&nbsp; [📂 Cấu trúc mã nguồn](#-cấu-trúc-thư-mục)

<br/>

</div>

---

## 🎯 Tổng quan dự án

**Blockchain E-Learning Platform** là môi trường thực hành tương tác trực tiếp trên trình duyệt (**Interactive Sandbox**), giúp sinh viên và người nghiên cứu tự tay kiểm chứng cách một hệ thống Blockchain vận hành từ tầng dữ liệu đến tầng mạng mà không cần cài đặt node phức tạp.

> 💡 **Điểm khác biệt:** Thay vì chỉ đọc định nghĩa lý thuyết, người học có thể **tự tạo khóa, ký giao dịch, thay đổi dữ liệu khối để quan sát hiệu ứng tuyết lở, đào khối (Mining) và theo dõi sự đồng thuận giữa các nút mạng P2P** theo thời gian thực.

---

## ✨ Các phân hệ mô phỏng chính

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 1. Mật mã học & Ví điện tử</h3>
      <ul>
        <li><b>Tạo cặp khóa (Keypair Generation):</b> Sinh khóa công khai (<code>Public Key</code>) và khóa bí mật (<code>Private Key</code>).</li>
        <li><b>Chữ ký số (Digital Signature):</b> Ký xác thực giao dịch và kiểm tra tính hợp lệ chống giả mạo.</li>
        <li><b>Quản lý Ví (Wallet Detail):</b> Mô phỏng địa chỉ ví, số dư và lịch sử giao dịch.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧱 2. Cấu trúc Khối & Hàm băm</h3>
      <ul>
        <li><b>Liên kết chuỗi (Hash Chain):</b> Trực quan hóa mối liên kết bất biến qua <code>Previous Hash</code>.</li>
        <li><b>Hiệu ứng tuyết lở (Avalanche Effect):</b> Thay đổi 1 ký tự nhỏ và quan sát sự biến đổi toàn bộ chuỗi băm.</li>
        <li><b>Cây Merkle (Merkle Tree):</b> Tối ưu hóa việc kiểm chứng toàn vẹn dữ liệu giao dịch.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⛏️ 3. Đồng thuận Proof of Work</h3>
      <ul>
        <li><b>Mô phỏng đào khối (Mining):</b> Tìm kiếm giá trị <code>Nonce</code> thỏa mãn điều kiện độ khó (<code>Difficulty</code>).</li>
        <li><b>Đo lường hiệu năng:</b> Theo dõi thời gian tìm khối và tác động của độ khó lên mạng lưới.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 4. Mạng P2P & Mempool</h3>
      <ul>
        <li><b>Hàng đợi giao dịch (Mempool):</b> Quan sát các giao dịch chờ xác nhận trước khi đóng gói vào khối.</li>
        <li><b>Lan truyền mạng ngang hàng:</b> Mô phỏng đồng bộ dữ liệu giữa các Node và cơ chế giải quyết phân nhánh (Fork).</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏗️ Luồng hoạt động & Kiến trúc mô phỏng

```mermaid
graph LR
    A[🔑 Tạo Ví & Cặp Khóa] -->|Ký số giao dịch| B[📥 Mempool]
    B -->|Gom giao dịch & Tính Merkle Root| C[⛏️ Đào Khối PoW]
    C -->|Tìm thấy Nonce hợp lệ| D[🧱 Khối Mới]
    D -->|Phát tán & Xác thực| E[🌐 Mạng P2P Consensus]
    E -->|Liên kết Previous Hash| F[⛓️ Chuỗi Khối Bất Biến]
```

---

## 🚀 Hướng dẫn cài đặt & Khởi chạy

### Yêu cầu hệ thống
* **Bun** (khuyên dùng để tối ưu tốc độ) hoặc **Node.js** phiên bản `18.0+`.

### Cài đặt trên máy cá nhân (Local)

```bash
# 1. Sao chép mã nguồn về máy
git clone https://github.com

# 2. Truy cập vào thư mục dự án
cd blockchain-elearning

# 3. Cài đặt các gói thư viện phụ thuộc
bun install
# (Hoặc sử dụng: npm install)

# 4. Khởi chạy môi trường phát triển
bun run dev
# (Hoặc sử dụng: npm run dev)
```

Sau khi khởi chạy thành công, mở trình duyệt tại địa chỉ **`http://localhost:5173`** để bắt đầu trải nghiệm các bài Lab.

---

## 📂 Cấu trúc thư mục

```text
blockchain-elearning/
├── 📁 public/                 # Tài nguyên tĩnh (favicon, icons, media)
├── 📁 src/                    # Mã nguồn ứng dụng chính (React + TypeScript)
│   ├── Components & Modals    # Giao diện trực quan hóa Wallet, Block, P2P, Timeline
│   └── Simulation Logic       # Thuật toán băm, chữ ký số, đồng thuận PoW
├── 📁 scripts/                # Các công cụ hỗ trợ kiểm thử và tự động hóa
├── 📄 CONTENT_GUIDELINES.md   # Quy chuẩn biên soạn nội dung học thuật
├── 📄 index.html              # Giao diện gốc (Entry point)
├── 📄 package.json            # Danh sách thư viện và kịch bản chạy
└── 📄 vite.config.ts          # Cấu hình đóng gói Vite
```

---

## 🎓 Ghi nhận bản quyền học thuật

Toàn bộ khung kiến thức, kịch bản mô phỏng và nội dung bài giảng trong dự án được phát triển dựa trên giáo trình chuyên ngành của **TS. Nguyễn Hoài Đức** *(đã được tác giả cấp phép sử dụng cho mục đích phát triển nền tảng giáo dục)*.

---

<div align="center">

Phát triển bởi **[@phantanlongzzz](https://github.com/phantanlongzzz)** • *Học tập trực quan — Làm chủ công nghệ Blockchain*

</div>
