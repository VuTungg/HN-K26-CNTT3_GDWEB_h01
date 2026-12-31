# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:Vũ Nam Tùng**
- **Lớp:CNTT3**
- **Link repository:**https://github.com/VuTungg/HN-K26-CNTT3_GDWEB_h01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**\_https://share.gemini.google/yJzcJjiYaqYW

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi                                       | Hậu quả (ở bề rộng nào, thấy gì)                                       | Cách sửa                                                      |
| --- | ----------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------- |
| 1   | (dán dòng media query sai chiều, vd. max-width)       | chiều, vd. max-width) (vd. >= 768px hoặc >= 1024px: ghi đè sai bố cục) | Đổi sang @media (min-width: 768px) và 1024px, đặt 768px trước |
| 2   | (dán dòng thiếu reset align-items trên .header-inner) | (vd. < 768px: header co lệch hoặc không kéo hết ngang)                 | Đặt lại align-items: stretch ở rule gốc mobile                |
| 3   | (dán dòng flex-basis / thiếu flex-wrap: wrap)         | (vd. 390px / 768px / 1280px: tràn ngang hoặc sai số thẻ/hàng)          | Thêm flex-wrap: wrap và chỉnh flex-basis 48% / 31%            |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| ------- | -------------------- | ---------------------------- | ------------------------- |
| 390px   | 1                    | _(Computed width)_           | Không                     |
| 768px   | 2                    | _(Computed width)_           | Không                     |
| 1280px  | 3                    | _(Computed width)_           | Không                     |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

do gap + flex-basis làm tổng vượt 100% hoặc thiếu flex-wrap: wrap.
