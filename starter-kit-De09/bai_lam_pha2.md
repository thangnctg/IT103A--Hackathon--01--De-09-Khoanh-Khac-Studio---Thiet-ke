# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |


## Lỗi 1: Ảnh bị méo, không giữ đúng tỉ lệ

- Dòng mã gây lỗi:

```css
img {
  width: 100%;
  height: 300px;
}
```

- Hậu quả:

Ở mọi kích thước màn hình, ảnh đều bị cố định chiều cao 300px. Khi chiều rộng ảnh thay đổi theo màn hình, ảnh có thể bị kéo giãn hoặc thu nhỏ không đúng tỉ lệ ban đầu, làm hình ảnh bị méo.

- Cách sửa:

```css
img {
  max-width: 100%;
  height: auto;
}
```

## Lỗi 2: Header sắp xếp sai hướng trên điện thoại

- Dòng mã gây lỗi:

```css
.header-inner {
  flex-direction: row;
  align-items: stretch;
}
```

Và trong media query:

```css
.header-inner {
  flex-direction: column;
  align-items: center;
}
```

- Hậu quả:

Ở màn hình dưới 768px, các thành phần trong Header bị xếp ngang thay vì xếp dọc và chiếm hết chiều rộng như yêu cầu.

Ngoài ra, quy tắc trong media query còn đảo ngược hướng sắp xếp: khi từ 768px trở lên, Header lại chuyển thành xếp dọc thay vì xếp ngang như yêu cầu.

- Cách sửa:

```css
.header-inner {
  flex-direction: column;
  align-items: stretch;
}

@media (min-width: 768px) {
  .header-inner {
    flex-direction: row;
    align-items: center;
  }
}
```

## Lỗi 3: Media query thiếu đơn vị px

- Dòng mã gây lỗi:

```css
@media (min-width: 768) {
```

- Hậu quả:

Media query thiếu đơn vị px nên điều kiện độ rộng không hợp lệ và các quy tắc bên trong không được áp dụng.

Ở màn hình từ 768px đến dưới 1024px, các thẻ card không chuyển sang hiển thị 2 thẻ mỗi hàng mà vẫn giữ cách hiển thị mặc định 1 thẻ mỗi hàng.

- Cách sửa:

```css
@media (min-width: 768px) {
  .header-inner {
    flex-direction: row;
    align-items: center;
  }

  .card {
    flex-basis: 48%;
  }
}
```



## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
