# C1. Việc đến hạn hôm nay - Phân tích diff bản agent

## Định nghĩa đúng

Việc đến hạn hôm nay là việc **chưa xong** (`!t.done`) và có **hạn đúng bằng ngày hôm nay theo giờ máy** (`t.due === todayLocal(now)`).

## Diff bản agent (đang sai)

```diff
+function dueToday(tasks, now) {
+  const today = now.toISOString().slice(0, 10);
+  return tasks.filter(t => t.due === today);
+}
```

## Phân tích từng dòng

### Dòng 1: `const today = now.toISOString().slice(0, 10);`

`toISOString()` luôn trả về thời gian theo **UTC**, không theo giờ máy. Ở múi giờ VN (UTC+7), lúc 06:30 sáng thì UTC vẫn là 23:30 của **ngày hôm trước**, nên `today` bị lùi một ngày; ngược lại, ở New York (UTC-5) lúc 23:30 tối thì UTC đã sang **ngày hôm sau**. Hậu quả: ngày "hôm nay" tính sai vào sáng sớm hoặc tối muộn tùy múi giờ, nên mục hiện ra sai việc. Phải dùng `todayLocal(now)` để lấy ngày theo giờ máy.

### Dòng 2: `return tasks.filter(t => t.due === today);`

Thiếu điều kiện `!t.done`, nên việc **đã xong** vẫn bị lọt vào danh sách (ví dụ T5 "Đặt phòng họp" đã `done: true` với hạn 2026-12-07 vẫn hiện ra lúc 07/12). Ngoài ra `today` ở dòng này lấy từ nguồn sai (UTC) phía trên nên phép so sánh cũng sai ngày. Phải lọc `!t.done && t.due === today` với `today = todayLocal(now)`.

## Bản sửa đúng

```js
function dueToday(tasks, now) {
  const today = todayLocal(now);
  return tasks.filter(t => !t.done && t.due === today);
}
```

## Bảng ví dụ (theo giờ máy)

| Thời điểm (giờ máy) | Mong đợi | Giải thích |
|---|---|---|
| 09:00 ngày 07/12 | T2 | T2 hạn 2026-12-07, chưa xong. T5 cùng hạn nhưng đã xong nên bị loại. |
| 06:30 ngày 08/12 | T4, T6 | T4 và T6 hạn 2026-12-08, chưa xong. Bản UTC sẽ lùi về ngày 07/12 nên ra sai. |
