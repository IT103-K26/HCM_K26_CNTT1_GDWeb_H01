# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:** Phan Gia Hiển
- **Lớp:** CNTT1
- **Link repository:** https://github.com/IT103-K26/HCM_K26_CNTT1_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://chatgpt.com/share/e/6b35c3df-c588-83ee-afc7-ed706978a740**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ảnh banner và ảnh lớp tập bị ép cao 300px ở mọi bề rộng, làm sai tỉ lệ ảnh; ví dụ ảnh banner gốc 1200 × 400 bị kéo thành 390 × 300 ở màn 390px. | Dùng `img { max-width: 100%; height: auto; }` để ảnh không vượt khung và giữ tỉ lệ. |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px`, nên trình duyệt bỏ qua toàn bộ media query. Ở 768px, header và các ô thống kê vẫn xếp dọc, thẻ vẫn chiếm cả hàng thay vì 2 thẻ. | Sửa thành `@media (min-width: 768px)`. |
| 3 | Khối `@media (min-width: 1024px)` đặt trước khối `@media (min-width: 768)` | Sau khi sửa lỗi 2, cả hai media query cùng áp dụng từ 1024px; quy tắc `.card { flex-basis: 48%; }` viết sau ghi đè `23%`, khiến màn 1280px chỉ có 2 thẻ mỗi hàng. | Đặt media query 768px trước media query 1024px để quy tắc desktop ghi đè quy tắc tablet. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 390 | Không |
| 768px | 2 | 368,63 | Không |
| 1280px | 4 | 276 | Không |

Các số đo đều đáp ứng Mục 4.7. Kiểm tra thêm ở 320px và 1400px: trang không cuộn ngang.
