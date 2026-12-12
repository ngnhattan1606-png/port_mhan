# Portfolio Nguyễn Thị Minh Hân — hướng dẫn sử dụng

Website tĩnh (HTML + CSS + JavaScript thuần), **không cần cài đặt gì**, không tự đăng lên mạng.

## 1. Xem thử (preview) trên máy
- **Cách nhanh nhất:** bấm đúp vào `index.html` (mở bằng Chrome/Edge/Safari). Địa chỉ các trang có dạng `index.html#about`, `#project-lavi`…. Cần có internet để tải font (Oswald, Playfair Display, Be Vietnam Pro); không có internet vẫn chạy nhưng font sẽ tạm khác.
- **Cách khác (giống như khi đăng thật):** mở Terminal trong thư mục này, chạy `python3 -m http.server 8000`, rồi vào http://localhost:8000
- **Xem giao diện điện thoại:** trong Chrome bấm F12 → biểu tượng điện thoại (Toggle device toolbar).
- Sửa file nội dung → lưu → bấm F5 trên trình duyệt là thấy thay đổi.

## 2. File nào điều khiển phần nào
| Muốn sửa | File |
|---|---|
| Tên, giới thiệu, triết lý, quy trình, thế mạnh, skills, tools, học vấn, email/SĐT, LinkedIn | `content/site.js` |
| 3 case study (chữ, ảnh, timeline, gallery) | `content/projects.js` |
| Other Works (ảnh + mô tả) | `content/other-works.js` |
| Màu, font, khoảng cách | đầu file `css/style.css` (khối `:root`) |
| Logic hiển thị (thường không cần đụng) | `js/app.js` |

## 3. Thay ảnh / video
- Ảnh nằm trong `assets/img/<lavi | la | story | other | profile>/`.
- Thay ảnh: **giữ nguyên tên file** và chép đè, hoặc đổi đường dẫn `src` trong file nội dung.
- Ảnh nên là .jpg/.webp/.png, cạnh dài ≤ 1600px để web nhẹ.
- Chỗ nào chưa có ảnh sẽ hiện **khung gạch chéo** ghi rõ tên file cần thêm (ví dụ `assets/img/lavi/research-competitors.jpg`). Chép ảnh vào đúng tên đó rồi đổi block `placeholder` thành `media` hoặc `gallery` (xem mẫu bên dưới).
- Video TikTok (One Fact A Day): đang dùng ảnh bìa bấm để mở link TikTok. Muốn gắn video file MP4 riêng, bảo mình để thêm block `video`.
- Link video "4 năm Văn hoá học": điền vào trường `url` trong `content/other-works.js` khi có.

## 4. Thêm / xóa mục trong gallery
Trong `content/projects.js`, mỗi gallery là một danh sách `items`:
```js
{ src: "assets/img/story/event-day-01.jpg", alt: "Mô tả ảnh cho người khiếm thị", title: "Tiêu đề", text: "Chú thích ngắn" },
```
- Thêm: copy một dòng, đổi nội dung. Xóa: xóa dòng đó. Lightbox, nút Trước/Sau tự cập nhật.
- Thay khung gạch chéo bằng ảnh thật:
```js
{ type: "media", src: "assets/img/lavi/research-price.jpg", alt: "Bảng so sánh giá", title: "So sánh phân khúc giá", text: "" }
```
- Other Works: thêm/xóa dòng trong `items` của `content/other-works.js`. Danh mục không có sản phẩm tự ẩn (hiện Graphic Design đang ẩn).

## 5. Cập nhật sau concert 19.12.2026
Trong `content/projects.js` → dự án `the-story`: đổi khối `status` ở Overview, thêm gallery ảnh sự kiện ở phần Outcome (thay khung "Ảnh & kết quả sự kiện"), và sửa câu "đang trong giai đoạn chuẩn bị".

## 6. Chuẩn bị đăng (khi bạn muốn)
Website **chưa được đăng ở đâu**. Khi bạn đã duyệt xong:
1. Xóa dòng `<meta name="robots" content="noindex,nofollow">` trong `index.html` (hiện đang chặn Google).
2. Điền `portfolioUrl` trong `content/site.js` và đổi `og:image` nếu muốn.
3. Tải **cả thư mục này** lên một hosting tĩnh (GitHub Pages, Netlify, Vercel, Cloudflare Pages…). Không cần build.
Mình chỉ làm bước này khi bạn yêu cầu rõ ràng.

## 7. Cấu trúc
```
index.html            khung trang
css/style.css         giao diện
js/app.js             điều hướng, lightbox, hiệu ứng
content/              TOÀN BỘ nội dung chữ + đường dẫn ảnh
assets/img/           ảnh theo từng dự án
```
