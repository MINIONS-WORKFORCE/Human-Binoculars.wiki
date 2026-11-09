# 🛰️ PlanetX vs SPHEREx – Wiki kiến thức của team

> Đây là nơi cả team học trước khi vào **NASA Space Apps Challenge 2026** (14–15/11/2026).
> Đọc trang chung, rồi đọc trang vai trò của **mình** và của **hai người đứng cạnh** trong vòng dự phòng.

---

## 🎯 Chúng ta đang làm gì?

Một **trang web công khai**: người dùng nhập toạ độ trên bầu trời (RA/Dec). Trang web hiện **chuỗi ảnh SPHEREx chụp cùng vùng trời ở các thời điểm khác nhau**, phát nối tiếp như một đoạn video ("blink"). Nhờ vậy, ai cũng nhìn thấy được:

- **Vật thể di chuyển:** những ngôi sao rất gần có chuyển động riêng lớn, dịch chỗ sau vài tháng.
- **Vật thể biến quang:** những ngôi sao sáng lên, tối đi theo thời gian.

**5 mục tiêu dùng để chứng minh công cụ hoạt động:**

| Mục tiêu | Loại | Điều cần thấy được |
|---|---|---|
| Barnard's Star | Sao lùn đỏ M4V, cách 1,83 pc | Chuyển động riêng ≈ 10,4″/năm |
| WISE 0855−0714 | Sao lùn nâu lạnh nhất đã biết (~285 K) | Chuyển động ≈ 8,15″/năm, chỉ sáng ở bước sóng dài |
| Epsilon Indi B | Cặp sao lùn nâu T1–1,5 + T6 | Chuyển động riêng lớn |
| RW Aurigae | Sao T Tauri đôi | Độ sáng thay đổi thất thường |
| R Draconis | Sao biến quang Mira, chu kỳ 245,6 ngày | Độ sáng thay đổi theo chu kỳ |

---

## 📚 Lộ trình đọc

1. **Mọi người:** đọc [[Cẩm nang Leader|Cẩm nang kiến thức cho Leader – SPHEREx Sky Viewer 🕵🏻‍♂️]] phần 1–4. Đây là kiến thức nền về SPHEREx, ảnh FITS, toạ độ và chuyển động riêng.
2. **Mọi người:** đọc [[Hợp đồng chung & API|The API contract]]. Đây là quy ước đơn vị, các endpoint và JSON mẫu. **Không ai được tự đổi trang này** khi chưa thảo luận.
3. **Trang vai trò của bạn:** đọc hết các mục 🟥 bắt buộc, sau đó đến 🟨 nên biết.
4. **Trang của hai người đứng cạnh bạn:** đọc ít nhất mục 🟥, để thay được họ khi cần.
5. Làm **bài luyện** ở cuối trang vai trò của bạn, rồi đánh dấu vào danh sách tự kiểm tra ở cuối mỗi trang.

---

## 👥 Vai trò & vòng dự phòng

| Người | Vai trò chính | Trang kiến thức | Đỡ cho |
|---|---|---|---|
| **Thạch** | Frontend B, UI/UX, điều phối (Aladin, biểu đồ, slide, video) | [Vai trò Thạch](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/wiki/The-domain-knowledge-for-each-role!-%F0%9F%8D%A5) | Nguyên, Duy Hoàng |
| **Duy Hoàng** | Frontend A, DevOps, kiểm thử | [Vai trò Duy Hoàng](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/wiki/The-domain-knowledge-for-each-role!-%F0%9F%8D%A5) | Thạch, Đông |
| **Đông** | Backend API, cache | [Vai trò Đông](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/wiki/The-domain-knowledge-for-each-role!-%F0%9F%8D%A5) | Duy Hoàng, Khôi |
| **Khôi** | Dữ liệu IRSA, SQLite, bộ dữ liệu mẫu (fixture) | [Vai trò Khôi](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/wiki/The-domain-knowledge-for-each-role!-%F0%9F%8D%A5) | Đông, Hữu Hoàng |
| **Hữu Hoàng** | Xử lý ảnh (căn ảnh, cắt, chuẩn hoá) | [Vai trò Hữu Hoàng](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/wiki/The-domain-knowledge-for-each-role!-%F0%9F%8D%A5) | Khôi, Nguyên |
| **Nguyên** | Khoa học: quang phổ, đường cong ánh sáng, kiểm chứng | [Vai trò Nguyên](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/wiki/The-domain-knowledge-for-each-role!-%F0%9F%8D%A5) | Hữu Hoàng, Thạch |

```
Thạch → Duy Hoàng → Đông → Khôi → Hữu Hoàng → Nguyên → Thạch
```

**Luồng dữ liệu:** mọi dữ liệu đi qua **Khôi**, mọi API đi qua **Đông**. Hai người này mà kẹt thì cả team kẹt theo, nên những người đỡ cho họ cần đọc kỹ nhất.

---

## 🗓️ Mốc thời gian

| Thời gian | Việc |
|---|---|
| Từ nay đến 13/11 | **Học và luyện tập.** Đọc wiki, tập gọi IRSA, tập Aladin Lite, chạy thử hợp đồng API bằng dữ liệu giả. |
| 12/11 | Xong bản MVP **tập dượt** để cả team hiểu việc của mình. |
| 13/11 | Chốt hợp đồng API. Đọc hướng dẫn nộp bài và chấm giải 2026 khi ban tổ chức phát hành. |
| **14/11, 09:00** | **Bắt đầu viết sản phẩm thật trong repo mới.** |
| 15/11, 23:59 | Hạn nộp bài. |

> ⚠️ **Luật cuộc thi:** bài nộp phải là nội dung tạo ra cho Space Apps, và phải ghi nguồn mọi tài nguyên bên ngoài, kể cả mã nguồn mở. Code tập dượt trước 14/11 **không đưa vào bài nộp**. Phần được mang vào ngày thi là kiến thức, kinh nghiệm và hợp đồng API. Nếu có điểm nào chưa chắc, hỏi Local Lead trước.

---

## 🧭 Ký hiệu dùng trong wiki

| Ký hiệu | Nghĩa |
|---|---|
| 🟥 | Bắt buộc biết trước ngày 14/11 |
| 🟨 | Nên biết, giúp làm nhanh hơn |
| 🟩 | Nâng cao, đọc khi còn thời gian |
| ⚠️ | Chưa xác minh trên dữ liệu SPHEREx thật, cần kiểm tra lại |

---

## 💬 Hỏi đáp & góp ý

- Ở cuối **mỗi trang** có nút mở thảo luận trên **Discussions**.
- Đặt tiêu đề theo mẫu `[Wiki] Tên trang – câu hỏi ngắn`.
- Thấy thông tin sai thì mở **Báo lỗi nội dung**, đừng âm thầm sửa trang.
- Khi câu hỏi đã được trả lời, bấm **Mark as answer** để người sau tìm được.

---

## 🔗 Nguồn chính thức

- [SPHEREx Data Products (IRSA)](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products)
- [SPHEREx Data Access (IRSA)](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-access)
- [IRSA tutorial – SPHEREx intro](https://caltech-ipac.github.io/irsa-tutorials/spherex-intro)
- [SPHEREx Explanatory Supplement](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/SPHEREx_Expsupp_QR.pdf)
- [Aladin Lite v3](https://cds-astro.github.io/aladin-lite)
- [Space Apps – Judging & Awards Guide](https://www.spaceappschallenge.org/resources/judging-awards-guide)

Danh sách đầy đủ ở trang [[Nguồn tham khảo|Nguon-tham-khao]].
