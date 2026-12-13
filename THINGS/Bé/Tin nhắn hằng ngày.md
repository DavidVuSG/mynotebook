---
name: Tin nhắn hằng ngày
description: Dán tin nhắn với bé theo ngày để Claude đọc, phân tích và cập nhật [[Nhật ký Bé]], [[Phân tích Bé]]
---

# Tin nhắn hằng ngày

## Cách dùng

1. Dán tin nhắn trong ngày vào **cuối file**, dưới một tiêu đề ngày mới (`## DD-MM-YYYY`).
2. Không cần dọn định dạng. Ghi rõ ai nói là được, ví dụ `A:` (anh) / `E:` (bé). Có sticker, ảnh thì ghi `[sticker]`, `[ảnh: ...]`.
3. Ghi thêm bối cảnh nếu có (bé đang ở đâu, chuyện gì xảy ra trước đó).
4. Push lên rồi nhắn Claude: "check tin nhắn".

Claude sẽ:
- Ghi điều mới biết vào [[Nhật ký Bé]]
- Cập nhật [[Phân tích Bé]] khi thấy quy luật mới hoặc điều cũ bị sai
- Đánh dấu `✅ Đã phân tích` dưới ngày đã đọc

## Mẫu

```
## DD-MM-YYYY

Bối cảnh: ...

A: ...
E: ...
E: [sticker]
```

---

<!-- Dán tin nhắn mới bên dưới dòng này -->

