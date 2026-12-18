# BÀI THỰC HÀNH GIT INIT VÀ GIT CLONE

## 1. Thông tin bài thực hành

- **Chủ đề:** Khởi tạo kho chứa cục bộ (`git init`) và liên kết/sao chép kho chứa (`git clone`).
- **Môi trường thực hành:** Ubuntu 24.04 trên Killercoda.
- **Công cụ:** Git.
- **Tài khoản thực hành:** root.

## 2. Mục tiêu

- Thành thạo thao tác khởi tạo repository Git bằng `git init`.
- Tìm hiểu cấu trúc và chức năng của thư mục `.git`.
- Biết cách sao chép repository từ GitHub bằng `git clone`.
- Phân biệt repository thông thường và repository bare.
- Biết kiểm tra và quản lý remote bằng `git remote`.

## 3. Nội dung đã thực hiện

### 3.1. Khởi tạo repository

Sử dụng lệnh `git init` để tạo repository mới:

```bash
mkdir du-an-moi
cd du-an-moi
git init
git init du-an-demo
```

### 3.2. Kiểm tra cấu trúc Git

```bash
ls -la
ls -la .git
```

Các thành phần quan trọng trong `.git` gồm HEAD, config, description, hooks, objects và refs.

### 3.3. Sao chép repository

```bash
git clone https://github.com/libgit2/libgit2.git
cd libgit2
git status
```

### 3.4. Clone vào thư mục tùy chỉnh

```bash
git clone https://github.com/libgit2/libgit2.git thu-muc-tuy-chinh
cd thu-muc-tuy-chinh
git remote -v
```

### 3.5. Clone repository dạng bare

```bash
git clone --bare https://github.com/libgit2/libgit2.git libgit2.git
```

Repository bare không có working tree và thường được sử dụng làm kho chứa trung tâm.

### 3.6. Quản lý remote

```bash
cd ~/du-an-moi
git remote add origin <URL_REPOSITORY_GITHUB>
git remote -v
```

### 3.7. Bài tự luyện

Khởi tạo repository:

```bash
mkdir bai-tap-git
cd bai-tap-git
git init
cat .git/config
```

Clone repository Spoon-Knife:

```bash
git clone https://github.com/octocat/Spoon-Knife.git du-an-moi-clone
cd du-an-moi-clone
git remote -v
```

## 4. Kết quả đạt được

- Khởi tạo thành công các repository cục bộ.
- Kiểm tra được cấu trúc thư mục quản trị `.git`.
- Clone thành công repository libgit2 từ GitHub.
- Clone thành công vào thư mục tùy chỉnh.
- Tạo thành công repository bare.
- Kiểm tra được thông tin remote.
- Hoàn thành bài tự luyện với repository Spoon-Knife.

## 5. Kết luận

Qua bài thực hành, em đã nắm được cách khởi tạo repository Git, tìm hiểu cấu trúc quản trị bên trong thư mục `.git`, sao chép repository từ GitHub và kiểm tra thông tin remote. Các thao tác được thực hiện thành công trên môi trường Ubuntu trực tuyến Killercoda.
