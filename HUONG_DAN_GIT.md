# Hướng dẫn sử dụng Git cơ bản cho người mới bắt đầu

Chào mừng bạn đến với thế giới của Git! Git là một hệ thống quản lý phiên bản (Version Control System - VCS) giúp bạn theo dõi các thay đổi trong mã nguồn của mình.

## 1. Kiểm tra và Cài đặt
Trên macOS, Git thường được cài đặt sẵn. Để kiểm tra, bạn mở **Terminal** và gõ:
```bash
git --version
```

## 2. Thiết lập ban đầu (Chỉ cần làm 1 lần)
Bạn cần cho Git biết bạn là ai để các "lịch sử thay đổi" (commits) có tên của bạn. Hãy thay phần trong ngoặc kép bằng thông tin của bạn:

```bash
git config --global user.name "Tên Của Bạn"
git config --global user.email "email@cua-ban.com"
```

## 3. Các lệnh cơ bản thường dùng

### 🔹 Khởi tạo dự án
Để bắt đầu theo dõi một thư mục bằng Git:
```bash
git init
```

### 🔹 Kiểm tra trạng thái
Xem các file nào đã thay đổi, file nào chưa được lưu:
```bash
git status
```

### 🔹 Thêm file vào "hàng chờ" (Staging Area)
Trước khi lưu, bạn cần chọn file muốn lưu:
- Lưu một file cụ thể: `git add ten-file.js`
- Lưu tất cả thay đổi: `git add .`

### 🔹 Lưu thay đổi (Commit)
Lưu các file trong hàng chờ vào lịch sử kèm theo nội dung mô tả:
```bash
git commit -m "Mô tả nội dung thay đổi ở đây"
```

### 🔹 Xem lịch sử
```bash
git log --oneline
```

---

## 4. Làm việc với GitHub (Hoặc Gitlab/Bitbucket)
Nếu bạn muốn đẩy code lên mạng để lưu trữ hoặc chia sẻ:

1. **Kết nối với repo online:**
```bash
git remote add origin https://github.com/user/repo-name.git
```

2. **Đẩy code lên:**
```bash
git push -u origin main
```

3. **Lấy code mới nhất về:**
```bash
git pull origin main
```

---
*Chúc bạn học tốt Git! Nếu có thắc mắc gì, cứ hỏi mình nhé.*
