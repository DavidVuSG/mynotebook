---
name: Tin nhắn hằng ngày
description: Dán tin nhắn với bé theo ngày để Claude đọc, phân tích và cập nhật [[Nhật ký Bé]], [[Phân tích Bé]]
---

# Tin nhắn hằng ngày

## Cách dùng

1. Dán tin nhắn trong ngày vào cuối file, dưới một tiêu đề ngày mới (`## DD-MM-YYYY`).
2. Không cần dọn định dạng. Chỉ cần ghi rõ ai nói, ví dụ `A:` là anh, `E:` là bé. Có sticker, ảnh thì ghi `[sticker]`, `[ảnh: ...]`.
3. Dán tin nhắn cả hai chiều, cả đoạn nhạt và đoạn hiểu lầm chứ đừng chỉ chọn đoạn vui. Có giờ gửi thì giữ lại, vì ai nhắn trước và trả lời nhanh hay chậm cũng nói lên nhiều điều.
4. Ghi thêm bối cảnh nếu có (bé đang ở đâu, chuyện gì xảy ra trước đó).
5. Push lên rồi nhắn Claude: "check tin nhắn".

Claude chỉ lấy lời và hành động của bé làm bằng chứng, còn nhận xét của anh là bối cảnh. Mỗi nhận định có mức 🟢, 🟡 hoặc 🔴 (xem mục 0 trong [[Phân tích Bé]]), và kết quả có thể không như anh mong. Đọc xong, Claude ghi điều mới vào [[Nhật ký Bé]], sửa [[Phân tích Bé]] khi thấy quy luật mới hoặc điều cũ sai, rồi đánh dấu `✅ Đã phân tích` dưới ngày đó.

## Mẫu

```
## DD-MM-YYYY

Bối cảnh: ...

[20:15] A: ...
[20:32] E: ...
E: [sticker]
```

---

<!-- Dán tin nhắn mới bên dưới dòng này -->

