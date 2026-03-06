# PhyGen - Nền Tảng Giáo Dục & Tạo Đề Thi Vật Lý Tự Động

<p align="center">
  <img src="./Images/phygen.jpeg" alt="PhyGen Header" width="100%">
</p>

## 📌 Giới Thiệu
**PhyGen** là một hệ sinh thái giáo dục toàn diện, chuyên sâu về lĩnh vực Vật lý. Dự án cung cấp giải pháp quản lý chương trình học thông minh, ngân hàng câu hỏi đa dạng và đặc biệt là hệ thống **tạo đề thi tự động** dựa trên ma trận kiến thức chuẩn xác.

Hệ thống được thiết kế với hiệu suất cao, bảo mật chặt chẽ và trải nghiệm người dùng tối ưu, hỗ trợ cả giáo viên trong việc soạn thảo đề thi và học sinh trong quá trình ôn luyện.

---

## ✨ Tính Năng Nổi Bật

### 🔹 Hệ Thống Quản Lý Đào Tạo (LMS)
- **Cấu trúc dữ liệu linh hoạt**: Tổ chức theo phân cấp Chương trình -> Môn học -> Chương -> Chủ đề -> Mục.
- **Ngân hàng câu hỏi thông minh**: Hỗ trợ đa dạng loại hình (trắc nghiệm, tự luận), đính kèm media và phân loại theo độ khó.

### 🔹 Công Nghệ Tạo Đề Thi Tự Động
- **Matrixized Exam**: Xây dựng ma trận đề thi chi tiết theo yêu cầu kiến thức và tỉ lệ độ khó.
- **Xuất bản chuyên nghiệp**: Hỗ trợ xuất đề đề thi và đáp án sang định dạng **Word (DOCX)** và **PDF**.

### 🔹 Trải Nghiệm & Tiện Ích
- **Thanh toán trực tuyến**: Tích hợp cổng **PayOS** cho các giao dịch khóa học và tài liệu.
- **Bảo mật đa lớp**: Xác thực OTP qua Email, phân quyền người dùng (RBAC) và bảo mật JWT.
- **Hỗ trợ thời gian thực**: Hệ thống thông báo tự động và Chatbox tư vấn trực tuyến.

---

## 🛠 Công Nghệ Sử Dụng

### 🖥️ Backend (PhyGen_BE)
- **Framework**: [.NET 8.0](https://dotnet.microsoft.com/) (Clean Architecture & DDD)
- **Database**: [PostgreSQL](https://www.postgresql.org/) với Entity Framework Core
- **Caching**: [Redis](https://redis.io/)
- **Integrations**: Cloudinary (Media), PayOS (Payment)
- **Containerization**: Docker & Docker Compose

### 🌐 Frontend (PhyGen_FE)
- **Framework**: [ReactJS](https://react.dev/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **State Management**: React Context / Redux (Cấu trúc hiện đại)

---

## 🏗 Kiến Trúc Hệ Thống
Dự án áp dụng mô hình **Clean Architecture** tại Backend để đảm bảo tính tách biệt và dễ dàng bảo trì:
- **Domain**: Chứa logic nghiệp vụ cốt lõi và các Entities.
- **Application**: Xử lý Commands/Queries (sử dụng mẫu CQRS).
- **Infrastructure**: Giao tiếp với Database và các dịch vụ bên ngoài.
- **API**: Cung cấp các RESTful endpoints chuẩn hóa.

---

## 🚀 Hướng Dẫn Cài Đặt

### 1. Yêu cầu hệ thống
- .NET 8 SDK & Node.js (Lateast LTS)
- PostgreSQL & Redis
- Docker Desktop (Khuyến nghị)

### 2. Triển khai Backend
```bash
# Di chuyển vào thư mục Backend
cd PhyGen_BE

# Cập nhật Database
dotnet ef database update --project PhyGen.Infrastructure --startup-project PhyGen.API

# Chạy ứng dụng
dotnet run --project PhyGen.API
```

### 3. Triển khai Frontend
```bash
# Di chuyển vào thư mục Frontend
cd PhyGen_FE

# Cài đặt thư viện
npm install

# Khởi chạy chế độ Development
npm run dev
```

---

## 📄 Tài Liệu API
Toàn bộ API được cung cấp thông qua **Swagger UI** tại địa chỉ: `http://localhost:<port>/swagger` khi ứng dụng Backend đang chạy.

## 🤝 Đội Ngũ Phát Triển
Dự án được phát triển và duy trì bởi đội ngũ kỹ thuật **PhyGen**. Chúng tôi luôn chào đón mọi đóng góp và ý kiến phản hồi để hoàn thiện sản phẩm.

---
© 2024 PhyGen Team. All rights reserved.
