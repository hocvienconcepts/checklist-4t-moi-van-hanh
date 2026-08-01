# Checklist 4T cho người mới vận hành — Học viện Concepts

Công cụ tự soi nền móng (Tệp – Tâm – Tầm – Tiền) trước khi mở quán hoặc bước vào quản lý cửa hàng F&B, thuộc Học viện Concepts (VCS).

## Nội dung

- `index.html` — ứng dụng web độc lập (single-file HTML/CSS/JS, không cần build), đổi tên từ `15_Checklist_4T_nguoi_moi_van_hanh_VCS_LOCKED.html` để Cloudflare Pages nhận làm trang gốc.

## Deploy lên Cloudflare Pages (qua GitHub)

1. Push nội dung thư mục này lên một repo GitHub (nhánh `main`).
2. Vào Cloudflare Pages → **Create a project** → **Connect to Git** → chọn repo.
3. Cấu hình build:
   - Framework preset: **None**
   - Build command: *(để trống)*
   - Build output directory: `/`
4. Deploy. Trang gốc sẽ tự động load `index.html`.

## Dữ liệu

Điểm số và ghi chú của 20 câu hỏi được lưu tại trình duyệt người dùng (localStorage), không gửi lên server nào. Có thể in/lưu PDF trực tiếp từ giao diện.
