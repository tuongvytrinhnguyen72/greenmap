# GreenMap

Web học biến đổi khí hậu theo địa phương cho học sinh Tiểu học – THCS:
bấm vào tỉnh trên bản đồ Việt Nam, chọn thiên tai, học hậu quả và kiến thức
cụ thể, rồi nhập vai xử lý tình huống như người dân nơi đó.

- Tỉnh đang mở: Lạng Sơn, Cần Thơ, An Giang (10 vấn đề).
- Mỗi trang: Khái niệm – Nguyên nhân (yếu tố khách quan / chủ quan) –
  Hậu quả – Cách ứng phó – Bạn có biết, số liệu gắn nguồn, dòng
  “Bổ trợ cho” môn/lớp/bài/trang/nhà xuất bản sách giáo khoa.
- Game 3D nhập vai trong trang: Triều Cường (Cần Thơ), sạt lở đất và
  rét hại Mẫu Sơn (Lạng Sơn), sụt lún (An Giang).

## Cấu trúc

Toàn bộ sản phẩm nằm trong một file `index.html` tự chứa (hình ảnh và
game đã nhúng inline), không cần cài đặt, không cần biến môi trường,
không có API key phía client.

## Chạy thử tại máy

Mở trực tiếp `index.html` bằng trình duyệt, hoặc chạy máy chủ tĩnh:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

## Phát hành lên Vercel

Cách một chạm: mở link sau, đăng nhập Vercel bằng tài khoản GitHub
chủ repo rồi bấm **Deploy**:

https://vercel.com/new/clone?repository-url=https://github.com/tuongvytrinhnguyen72/greenmap

Hoặc thủ công: Vercel → **Add New → Project** → Import repo
`tuongvytrinhnguyen72/greenmap` → Framework Preset: **Other** →
Root Directory: mặc định → **Deploy**. Cấu hình tĩnh đã khai trong
`vercel.json` (không build, xuất thư mục gốc).

Sau lần deploy đầu, mỗi lần push lên nhánh `main` Vercel tự phát hành
bản mới.

## Cập nhật sản phẩm

Thay `index.html` bằng bản xuất mới rồi commit/push lên `main`.
Không commit file `.env`, khóa hay token (đã chặn trong `.gitignore`).
