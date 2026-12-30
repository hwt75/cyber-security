# Bài kiểm tra đầu vào

> Bài này đã được làm và chấm ngày 30/12/2026. Số tuần ở bảng cuối trang tính theo lịch 24 tuần ban đầu.

**90 phút, 100 điểm.** Không tra cứu, không dùng AI. Mỗi câu trả lời 1–4 dòng. Không biết thì ghi "không biết": đoán mò sẽ làm lịch học sai.

Gửi câu trả lời vào thread của dự án, ghi theo số câu (ví dụ `A1: ...`). Claude sẽ chấm và chỉnh lịch.

## Phần 0: Thông tin (không tính điểm)

1. Bạn làm developer bao nhiêu năm, dùng ngôn ngữ và framework nào?
2. Bạn đọc tài liệu kỹ thuật tiếng Anh ở mức nào: thoải mái, chậm, hay cần bản dịch?
3. Tài khoản TryHackMe của bạn là Free, Premium hay MAX? Bạn đăng ký khóa nào?
4. Máy của bạn có bao nhiêu RAM, hệ điều hành gì, đã cài Docker chưa?
5. Ngân sách cho công cụ và chứng chỉ? Bạn muốn chuyển việc vào khoảng khi nào?
6. Công ty hiện tại có cho bạn tham gia việc bảo mật không?

## Phần A: Mạng (24 điểm, mỗi câu 3)

1. Bạn gõ `https://example.com` rồi nhấn Enter. Kể các bước chính cho tới khi trang hiện ra.
2. TCP khác UDP ở điểm nào? Cho một ví dụ dùng mỗi loại.
3. `10.0.5.0/24` có bao nhiêu địa chỉ gán được cho máy? Dải này có truy cập trực tiếp từ Internet được không?
4. TLS bảo vệ được gì, và không bảo vệ được gì?
5. Các cổng 22, 53, 443, 3306 thường dùng cho dịch vụ nào? Cổng nào không nên mở ra Internet?
6. Reverse proxy là gì? Vì sao server không nên tin tuyệt đối vào header `X-Forwarded-For`?
7. Khi quét bằng Nmap, `open`, `closed` và `filtered` khác nhau thế nào?
8. Máy A ping được máy B nhưng không mở được web trên B. Nêu ba nguyên nhân và cách kiểm tra.

## Phần B: Linux (18 điểm, mỗi câu 3)

1. Giải thích quyền `-rwxr-x---` và viết dạng số.
2. Viết lệnh tìm tiến trình đang lắng nghe cổng 8080.
3. Log có địa chỉ IP ở cột đầu tiên. Viết lệnh liệt kê 5 IP xuất hiện nhiều nhất trong `access.log`.
4. SUID là gì? Vì sao file SUID thuộc root có thể nguy hiểm?
5. Vì sao không nên chạy ứng dụng web bằng tài khoản root?
6. Vì sao đăng nhập SSH bằng khóa thường an toàn hơn mật khẩu? Private key nên có quyền file nào?

## Phần C: Bảo mật web (32 điểm, mỗi câu 4)

1. Phân biệt authentication và authorization. Cho một ví dụ lỗi của mỗi loại.
2. Stored, reflected và DOM-based XSS khác nhau thế nào? Nêu cách phòng chính.
3. CSRF hoạt động ra sao? `SameSite` giúp được gì?
4. Vì sao prepared statement chặn được SQL injection? Nêu một trường hợp nó không giúp được.
5. SSRF là gì? Vì sao nguy hiểm hơn khi ứng dụng chạy trên cloud?
6. CORS có phải cơ chế ngăn người khác gọi API của bạn không? Giải thích.
7. Nên lưu mật khẩu thế nào? Vì sao SHA-256 đơn thuần không phù hợp?
8. Một API dùng JWT. Nêu bốn điều bạn sẽ kiểm tra.

## Phần D: Đọc code (26 điểm)

Với mỗi đoạn: nêu lỗi, cách khai thác, và viết lại cho an toàn. Code dùng Node.js/Express; `requireLogin` đã xác thực người dùng đúng cách.

**D1 (8 điểm)**

```js
app.get('/api/invoices/:id', requireLogin, async (req, res) => {
  const invoice = await Invoice.findByPk(req.params.id);
  if (!invoice) return res.sendStatus(404);
  res.json(invoice);
});
```

**D2 (9 điểm)**

```js
app.get('/products', async (req, res) => {
  const { q = '', sort = 'name' } = req.query;
  const rows = await db.query(
    `SELECT id, name, price FROM products WHERE name LIKE $1 ORDER BY ${sort}`,
    [`%${q}%`]
  );
  res.json(rows);
});
```

**D3 (9 điểm)**

```js
app.patch('/api/me', requireLogin, async (req, res) => {
  const user = await User.findByPk(req.user.id);
  await user.update(req.body);
  res.json(user);
});
```

## Kết quả ảnh hưởng tới lịch thế nào

| Phần | Điểm | Điều chỉnh |
|---|---|---|
| A | Từ 18/24 | Bỏ tuần 1, chỉ làm bài phân tích HTTPS |
| B | Từ 14/18 | Tuần 2 chỉ còn dựng lab |
| C + D | Từ 43/58 | Gộp tuần 3–4 |
| C + D | Dưới 25/58 | Thêm 1–2 tuần nền tảng web trước tuần 4 |

Đây không phải bài thi đỗ hay trượt. Điểm thấp ở phần nào thì phần đó được dạy kỹ hơn.
