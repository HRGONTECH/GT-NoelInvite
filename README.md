# GT-NoelInvite — Thư Mời Giáng Sinh Gon tech 25.12

Trang thư mời Giáng Sinh tương tác của **Gon tech** (25.12.2026 · Từ 17:00 · Dress Code: Xanh Lá Cây, Đỏ & Trắng), tự động triển khai lên GitHub Pages qua GitHub Actions CI/CD.

## Link xem trực tuyến
- **Trang chính:** https://hrgontech.github.io/GT-NoelInvite/
- **Cá nhân hóa lời chào theo tên khách mời:** thêm `?to=Tên` vào cuối link, ví dụ:
  `https://hrgontech.github.io/GT-NoelInvite/?to=Minh`

## Quy trình CI/CD
- Workflow: `.github/workflows/deploy-pages.yml`
- Mỗi khi push lên nhánh `main` (hoặc chạy tay qua **Actions → Deploy Christmas Invitation to GitHub Pages → Run workflow**):
  1. Kiểm tra tính hợp lệ của `index.html`.
  2. Đóng gói sạch `index.html` và `.nojekyll` vào thư mục `_site/`.
  3. Tự động deploy lên môi trường `github-pages`.
