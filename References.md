# 🔗 Nguồn tham khảo

> Đây là danh sách nguồn **chính thức** mà wiki dùng. Khi hai nguồn nói khác nhau, tin theo thứ tự sau: **tài liệu IRSA/Caltech → bài báo khoa học → tài liệu thư viện → blog, diễn đàn.**
> Trong bài nộp cho Space Apps, mọi tài nguyên bên ngoài phải được ghi vào mục **References**, kể cả mã nguồn mở. Trang này là điểm khởi đầu cho danh sách đó.

**Cột "Ai đọc":** 🛰️ Khôi · 🖼️ Hữu Hoàng · 🔭 Nguyên · ⚙️ Đông · 🧪 Duy Hoàng · 🎨 Thạch · 👥 cả team

---

## 1. Sứ mệnh SPHEREx

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [NASA – SPHEREx mission](https://science.nasa.gov/mission/spherex/) | Tổng quan sứ mệnh, mục tiêu khoa học | 👥 |
| [Caltech – SPHEREx](https://spherex.caltech.edu/) | Thiết bị, 6 dải bước sóng, độ phân giải phổ | 🔭 🖼️ |
| [SPHEREx Explanatory Supplement (PDF)](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/SPHEREx_Expsupp_QR.pdf) | **Tài liệu quan trọng nhất.** Cấu trúc file, các bit FLAGS (Bảng 10), đơn vị, hiệu chuẩn | 🛰️ 🖼️ 🔭 |

## 2. Dữ liệu và truy cập IRSA

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [SPHEREx Data Products](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products) | File Level 2 MEF và 6 HDU: IMAGE, FLAGS, VARIANCE, ZODI, PSF, WCS-WAVE | 🛰️ 🖼️ |
| [SPHEREx Data Access](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-access) | SIA2, TAP, các collection `spherex_qr2`, `spherex_qr3`, truy cập qua AWS | 🛰️ ⚙️ |
| [SPHEREx Cutout Capabilities](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/cutout_tool.html) | Cắt ảnh bằng tham số `center` và `size` | 🛰️ 🖼️ ⚙️ |
| [IRSA tutorial – SPHEREx intro](https://caltech-ipac.github.io/irsa-tutorials/spherex-intro) | Notebook mẫu: tìm ảnh, mở FITS, đọc WCS bước sóng | 🛰️ 🖼️ 🔭 |
| [IRSA tutorial – SPHEREx cutouts](https://caltech-ipac.github.io/irsa-tutorials/spherex-cutouts) | Notebook mẫu: cắt ảnh hàng loạt quanh một toạ độ | 🛰️ 🖼️ |
| [astroquery – IRSA](https://astroquery.readthedocs.io/en/latest/ipac/irsa/irsa.html) | `Irsa.query_sia`, `Irsa.query_tap` | 🛰️ |

## 3. Danh lục sao và toạ độ

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [Gaia Archive – ADQL examples](https://gea.esac.esa.int/tap-server/tap/examples) | Truy vấn Gaia DR3 theo vùng trời. Gaia DR3 có epoch 2016.0 | 🛰️ 🔭 |
| [SIMBAD](https://simbad.u-strasbg.fr/simbad/) | Toạ độ, chuyển động riêng và loại phổ của 5 mục tiêu | 🔭 🛰️ |
| [astropy – coordinates](https://docs.astropy.org/en/stable/coordinates/) | `SkyCoord`, `apply_space_motion` để tính vị trí sao theo thời gian | 🔭 🖼️ |

**Tra nhanh 5 mục tiêu trên SIMBAD:**
[Barnard's Star](https://simbad.u-strasbg.fr/simbad/sim-id?Ident=Barnard%27s+star) ·
[WISE 0855−0714](https://simbad.u-strasbg.fr/simbad/sim-id?Ident=WISE+J085510.83-071442.5) ·
[Epsilon Indi B](https://simbad.u-strasbg.fr/simbad/sim-id?Ident=eps+Ind+B) ·
[RW Aurigae](https://simbad.u-strasbg.fr/simbad/sim-id?Ident=RW+Aur) ·
[R Draconis](https://simbad.u-strasbg.fr/simbad/sim-id?Ident=R+Dra)

> ⚠️ Toạ độ và chuyển động riêng của Epsilon Indi B và RW Aur, cùng epoch của toạ độ WISE 0855, **chưa được kiểm tra lại**. Nguyên đối chiếu với SIMBAD rồi cập nhật [[Hop-dong-chung]].

## 4. Xử lý ảnh và đo sáng (Python)

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [astropy – FITS](https://docs.astropy.org/en/stable/io/fits/) | Mở file MEF, đọc header | 🛰️ 🖼️ |
| [astropy – WCS](https://docs.astropy.org/en/stable/wcs/) | Chuyển đổi giữa pixel và toạ độ trời | 🖼️ |
| [reproject](https://reproject.readthedocs.io/) | `reproject_interp`, `reproject_exact` để đưa các ảnh về cùng một lưới | 🖼️ |
| [photutils](https://photutils.readthedocs.io/) | Đo sáng trong khẩu độ, tìm tâm sao | 🔭 🖼️ |
| [astropy – visualization](https://docs.astropy.org/en/stable/visualization/) | Kéo giãn độ sáng kiểu asinh, chuẩn hoá ảnh | 🖼️ 🎨 |

## 5. Backend

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [FastAPI](https://fastapi.tiangolo.com/) | Route, model Pydantic, trang tài liệu `/docs` tự sinh | ⚙️ 🧪 |
| [Pydantic](https://docs.pydantic.dev/) | Kiểm tra kiểu dữ liệu của JSON | ⚙️ |
| [diskcache](https://grantjenks.com/docs/diskcache/) | Cache ảnh và kết quả trên đĩa | ⚙️ |
| [SQLite – WAL mode](https://www.sqlite.org/wal.html) | Cho phép đọc và ghi cùng lúc | 🛰️ ⚙️ |

## 6. Frontend và kiểm thử

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [Aladin Lite v3](https://cds-astro.github.io/aladin-lite) | Bản đồ bầu trời tương tác | 🎨 |
| [Aladin Lite – API reference](https://aladin.cds.unistra.fr/AladinLite/doc/API) | `A.init`, `A.aladin`, `gotoRaDec`, `setFov`, `catalogFromVizieR` | 🎨 |
| [React](https://react.dev/) | Thư viện giao diện | 🧪 🎨 |
| [Vite](https://vite.dev/) | Công cụ build và chạy dev server | 🧪 |
| [Plotly.js](https://plotly.com/javascript/) | Biểu đồ đường cong ánh sáng có thanh sai số | 🎨 🔭 |
| [MSW – Mock Service Worker](https://mswjs.io/) | Giả lập API để frontend làm việc mà không cần chờ backend | 🧪 🎨 |
| [Vitest](https://vitest.dev/) | Unit test | 🧪 |
| [Playwright](https://playwright.dev/) | Kiểm thử end-to-end trên trình duyệt | 🧪 |
| [GitHub Actions](https://docs.github.com/en/actions) | Tự động chạy test mỗi khi push | 🧪 |

## 7. Cuộc thi Space Apps

| Nguồn | Nội dung chính | Ai đọc |
|---|---|---|
| [Judging & Awards Guide](https://www.spaceappschallenge.org/resources/judging-awards-guide) | 5 tiêu chí chấm: Influence, Creativity, Validity, Relevance, Presentation | 👥 |
| [Participant Terms (Legal)](https://www.spaceappschallenge.org/legal/) | Quy định về nội dung gốc, ghi nguồn, quyền loại bài | 👥 |
| [Participant FAQs](https://www.spaceappschallenge.org/resources/participant-faqs/) | Câu hỏi thường gặp, liên hệ Local Lead | 👥 |

> ⚠️ Hướng dẫn nộp bài và chấm giải 2026 phát hành ngày **13/11**. Thạch đọc lại và cập nhật mục này ngay ngày đó.

---

## ➕ Cách thêm nguồn mới

1. Chỉ thêm nguồn bạn **đã tự mở và đọc**.
2. Ghi đủ ba cột: tên kèm link, một câu về nội dung chính, và ai cần đọc.
3. Nếu nguồn mới mâu thuẫn với wiki, **đừng sửa thẳng**. Mở **Báo lỗi nội dung** ở cuối trang và ghi cả hai nguồn để team cùng quyết định.
4. Nguồn nào dùng trong sản phẩm thì đánh dấu ⭐ để sau này chép sang mục References của bài nộp.
