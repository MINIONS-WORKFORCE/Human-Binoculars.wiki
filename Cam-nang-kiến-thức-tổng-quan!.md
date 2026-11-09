# Cẩm nang kiến thức cho Leader – SPHEREx Sky Viewer

Leader không cần giỏi nhất mọi mảng. Leader cần hiểu đủ sâu để nhận ra khi ai đó sai, chia việc đúng và trả lời giám khảo. Tài liệu này gom mọi kiến thức nền mà cả 6 người cần, theo thứ tự nên đọc.

## Cách dùng tài liệu này

Đọc theo 3 vòng. Mỗi vòng xong thì làm phần câu hỏi tự kiểm tra tương ứng ở cuối tài liệu.

| Vòng | Đọc phần | Thời gian | Mục tiêu |
| --- | --- | --- | --- |
| 1 – Nền | Đề bài, Thiên văn nền tảng, Kính SPHEREx | khoảng 3 giờ | Giải thích được sản phẩm cho người ngoài ngành |
| 2 – Dữ liệu | Dữ liệu SPHEREx, Truy cập IRSA, 5 mục tiêu | khoảng 4 giờ | Tự chạy được một truy vấn và mở được một file FITS |
| 3 – Xử lý | Xử lý ảnh, Phân tích khoa học, Bẫy thường gặp | khoảng 4 giờ | Duyệt được code và kết quả của Hữu Hoàng, Nguyên, Khôi |

Gợi ý chia cho team: Khôi và Đông đọc kỹ vòng 2; Hữu Hoàng và Nguyên đọc kỹ vòng 3; Thạch và Duy Hoàng đọc kỹ vòng 1 và phần Bẫy thường gặp. Ai cũng phải đọc phần Bẫy thường gặp, vì đó là chỗ team dễ mất điểm "Validity" nhất.

Mọi số liệu kỹ thuật đã được đối chiếu với tài liệu chính thức của IRSA, JPL và các bài báo khoa học. Nguồn nằm ở cuối tài liệu. Chỗ nào chỉ là ước tính, tài liệu ghi rõ "khoảng" hoặc "ước tính".

## Đề bài hiểu đúng

Sản phẩm là một web công khai: người dùng nhập tọa độ RA/Dec, web lấy các ảnh SPHEREx chụp vùng trời đó ở nhiều thời điểm và phát lần lượt như một đoạn phim. Cách xem này gọi là blink: vật đứng yên thì đứng yên, vật chuyển động thì nhảy vị trí, vật biến quang thì sáng tối thay đổi.

Những gì sản phẩm phải làm được:

1. Nhận RA/Dec (hoặc tên mục tiêu) và tìm mọi ảnh SPHEREx phủ vị trí đó.
2. Cắt ảnh nhỏ (cutout) quanh mục tiêu, căn về cùng một lưới tọa độ, kéo sáng giống nhau.
3. Phát các khung theo thời gian, có nút dừng, tua, bước từng khung, ghi ngày giờ và bước sóng mỗi khung.
4. Điểm cộng: vẽ đường cong ánh sáng, phổ, ảnh hiệu (difference image), chồng catalog Gaia để so vị trí.

5 mục tiêu thử nghiệm mà đề đưa ra chia làm hai loại. Barnard's Star, Epsilon Indi B và WISE 0855 là vật **chuyển động nhanh**. RW Aurigae và R Draconis là vật **biến quang**. Sản phẩm phải cho thấy được cả hai hiện tượng.

### Giám khảo chấm gì

Space Apps chấm theo 5 tiêu chí ngang nhau ([Judging & Awards Guide](https://spaceappschallenge.org/resources/judging-awards-guide)). Bảng dưới ghi ý nghĩa của từng tiêu chí với riêng đề này.

| Tiêu chí | Giám khảo hỏi | Với team mình nghĩa là |
| --- | --- | --- |
| Influence | Dự án giúp được bao nhiêu người, vấn đề lớn hay nhỏ | Ai cũng dùng được, không cần biết Python hay FITS |
| Creativity | Cách làm mới hay chỉ cải tiến nhỏ | Ảnh hiệu, dự đoán vị trí từ Gaia, chọn khung cùng bước sóng |
| Validity | Giải pháp có đúng về khoa học không | Không trộn detector, có thanh sai số, tính chuyển động riêng đúng |
| Relevance | Có đúng đề, đầy đủ, dùng được không | Chạy được cả 5 mục tiêu, link công khai hoạt động |
| Presentation | Kể câu chuyện có rõ không | 7 slide hoặc video 30 giây, tiếng Anh |

Guide này là bản của mùa trước; các tiêu chí ít khi đổi, nhưng hãy đối chiếu lại khi guide 2026 ra.

## Thiên văn nền tảng

Phần này là bộ từ vựng tối thiểu để đọc tài liệu IRSA và nói chuyện với giám khảo. Nắm chắc 7 khái niệm dưới đây là đủ.

### 1. Tọa độ trên bầu trời: RA và Dec

Hãy tưởng tượng kinh độ và vĩ độ của Trái Đất được chiếu lên bầu trời.

- **Dec (xích vĩ, Declination)** giống vĩ độ: từ +90° (cực Bắc trời) đến −90° (cực Nam trời). Viết dạng độ ° phút ′ giây ″.
- **RA (xích kinh, Right Ascension)** giống kinh độ, nhưng thường đo bằng **giờ**: 0h đến 24h. 24h = 360°, nên **1h = 15°**, 1 phút giờ = 15′, 1 giây giờ = 15″.
- Hệ tọa độ chuẩn hiện nay là **ICRS**, gần như trùng với **J2000**. Khi thấy hai chữ này, cứ hiểu là cùng một khung tọa độ.

Ví dụ đổi tọa độ WISE 0855 trong đề sang độ thập phân (đơn vị mà API dùng):

```text
RA  = 08h55m10.831s = (8 + 55/60 + 10.831/3600) × 15 = 133.79513°
Dec = −07°14′42.53″ = −(7 + 14/60 + 42.53/3600)   = −7.24515°
```

Trong code, đừng tự đổi tay. Dùng `SkyCoord('08h55m10.831s', '-07d14m42.53s')` của astropy rồi lấy `.ra.deg`, `.dec.deg`.

### 2. Đơn vị góc

1° = 60′ (arcmin) = 3600″ (arcsec). 1 mas (mili-arcsec) = 0,001″. Trăng tròn trên trời rộng khoảng 0,5° = 30′. Một pixel SPHEREx rộng 6,15″, tức khoảng 1/300 đường kính Mặt Trăng. Một điểm cần nhớ: khoảng cách theo RA trên bầu trời phải nhân với cos(Dec), vì các đường RA chụm lại ở gần cực, giống kinh tuyến trên Trái Đất.

### 3. Chuyển động riêng (proper motion) và epoch

Sao không đứng yên. Chuyển động riêng là tốc độ một ngôi sao trôi ngang trên bầu trời, đo bằng ″/năm hoặc mas/năm. Sao càng gần thường trôi càng nhanh. Barnard's Star trôi khoảng 10,4″/năm, nhanh nhất trong các sao.

Vì sao trôi, một tọa độ luôn đi kèm **epoch**, tức thời điểm sao ở đúng vị trí đó. Catalog Gaia DR3 dùng epoch 2016.0. Tọa độ trên Wikipedia thường là epoch 2000. Để biết sao nằm đâu vào ngày SPHEREx chụp, phải tính:

```latex
\alpha(t) = \alpha_0 + \frac{\mu_{\alpha*}}{\cos\delta}(t - t_0), \qquad \delta(t) = \delta_0 + \mu_\delta (t - t_0)
```

Ở đây μα\* là chuyển động theo RA đã nhân cos(Dec), như Gaia ghi trong cột `pmra`. Trong code dùng `SkyCoord(..., pm_ra_cosdec=..., pm_dec=..., distance=..., obstime=...)` rồi `.apply_space_motion(new_obstime=...)`.

### 4. Thị sai (parallax) và khoảng cách

Trái Đất quay quanh Mặt Trời, nên sao gần nhìn như lắc qua lắc lại mỗi năm. Góc lắc đó là thị sai p. Khoảng cách tính bằng parsec: d = 1 / p (p tính bằng giây cung). 1 parsec ≈ 3,26 năm ánh sáng. WISE 0855 có thị sai 0,439″, nên cách ta 1/0,439 ≈ 2,28 pc. Thị sai của 5 mục tiêu đều nhỏ hơn 0,6″, tức chưa tới 1/10 pixel, nên mắt thường chỉ thấy chuyển động riêng.

### 5. Độ sáng: cấp sao và Jansky

- **Cấp sao (magnitude)** là thang ngược và logarit: số càng lớn càng tối. Chênh 5 cấp = chênh 100 lần độ sáng; chênh 1 cấp ≈ 2,512 lần.
- **Jansky (Jy)** là đơn vị thông lượng, dùng nhiều trong hồng ngoại. Hệ cấp sao AB nối hai thang: m\_AB = 0 tương ứng 3631 Jy.

```latex
m_{AB} = -2.5\,\log_{10}\left(\frac{F_\nu}{3631\ \mathrm{Jy}}\right)
```

- **MJy/sr** (megajansky trên steradian) là đơn vị của ảnh SPHEREx. Đây là **độ sáng bề mặt**, tức độ sáng trên mỗi đơn vị diện tích bầu trời, chứ chưa phải độ sáng của ngôi sao. Muốn ra thông lượng một ngôi sao, nhân giá trị mỗi pixel với góc khối của pixel rồi cộng qua các pixel của sao (xem phần Phân tích khoa học).

### 6. Hồng ngoại và bước sóng

Mắt người thấy ánh sáng từ khoảng 0,4 đến 0,7 µm. SPHEREx nhìn từ 0,75 đến 5,0 µm, vùng **hồng ngoại gần**. Vật càng lạnh thì phát sáng mạnh nhất ở bước sóng càng dài (định luật Wien):

```latex
\lambda_{\max} \approx \frac{2898\ \mu\mathrm{m\cdot K}}{T}
```

Mặt Trời (khoảng 5800 K) sáng nhất ở khoảng 0,5 µm. Một sao lùn đỏ như Barnard's Star (khoảng 3200 K) sáng nhất ở khoảng 0,9 µm. WISE 0855 chỉ khoảng 285 K, sáng nhất ở khoảng 10 µm, ngoài tầm SPHEREx. Vì thế nó gần như vô hình ở 1 µm và chỉ ló ra ở đuôi dài của dải SPHEREx, quanh 4,5 µm.

### 7. Phổ và độ phân giải phổ

Phổ là biểu đồ độ sáng theo bước sóng. Các phân tử như nước, CO, CH₄ hay băng đá hấp thụ ở những bước sóng riêng, tạo thành các "vết lõm" đặc trưng trên phổ. Độ phân giải phổ R cho biết máy tách được hai bước sóng gần nhau tới đâu: R = λ / Δλ. Với R = 41 ở 1,5 µm, mỗi "kênh" rộng khoảng 1,5 / 41 ≈ 0,037 µm. Đó là phổ thô (spectrophotometry), đủ để thấy hình dáng tổng thể và các dải hấp thụ lớn, nhưng không thấy vạch mảnh.

## Kính SPHEREx

SPHEREx là kính vũ trụ nhỏ của NASA chụp **phổ của toàn bộ bầu trời** ở 102 bước sóng hồng ngoại, lặp lại khoảng 6 tháng một lần. Chính việc chụp lặp lại này khiến đề bài blink khả thi.

### Thông số chính

| Thông số | Giá trị | Nguồn |
| --- | --- | --- |
| Tên đầy đủ | Spectro-Photometer for the History of the Universe, Epoch of Reionization, and Ices Explorer | [JPL](https://www.jpl.nasa.gov/press-kits/spherex/quick-facts/) |
| Phóng | 11/3/2025 (giờ Mỹ), tên lửa Falcon 9, cùng chuyến với PUNCH | [Wikipedia](https://en.wikipedia.org/wiki/SPHEREx) |
| Quỹ đạo | Đồng bộ Mặt Trời, khoảng 700 km, chu kỳ khoảng 90 phút, bay dọc đường ranh giới ngày – đêm | Wikipedia, JPL |
| Gương | 20 cm, 3 gương | JPL |
| Trường nhìn | 3,5° × 11,3°, chia làm hai nửa qua một gương tách sóng (dichroic) | [SPHEREx Caltech](https://spherex.caltech.edu/page/instrument) |
| Detector | 6 mảng HgCdTe H2RG, mỗi mảng 2040 × 2040 pixel dùng được | SPHEREx Caltech, IRSA |
| Cỡ pixel | 6,15″ | [Explanatory Supplement](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/SPHEREx_Expsupp_QR.pdf) |
| Dải sóng | 0,75 – 5,0 µm, 102 kênh phổ | JPL |
| Thời gian phơi sáng | 113,58 giây mỗi ảnh | Explanatory Supplement |
| Nhiệm vụ chính | 4 lượt phủ toàn bầu trời, khoảng 6 tháng mỗi lượt | JPL |
| Làm lạnh | Thụ động hoàn toàn; detector dài sóng dưới 55 K | SPHEREx Caltech |

### 3 mục tiêu khoa học

1. **Lạm phát vũ trụ:** đo vị trí hàng trăm triệu thiên hà để tìm dấu vết của giây đầu tiên sau Vụ Nổ Lớn.
2. **Lịch sử thiên hà:** đo tổng ánh sáng mờ mà mọi thiên hà phát ra qua thời gian.
3. **Băng đá và nước:** đo phổ hấp thụ của nước đá, CO₂, CO trong các đám mây phân tử ở Ngân Hà.

Việc dùng SPHEREx để tìm vật chuyển động và biến quang **không phải mục tiêu chính** của kính. Đó là một cách khai thác phụ của bộ dữ liệu. Điều này nên nói rõ với giám khảo, vì nó là điểm sáng tạo.

### Bộ lọc biến thiên tuyến tính (LVF): điều quan trọng nhất phải hiểu

Mỗi detector được phủ một **bộ lọc biến thiên tuyến tính** (Linear Variable Filter). Bộ lọc này cho qua một bước sóng khác nhau tùy theo vị trí: mép này của detector đo bước sóng ngắn, mép kia đo bước sóng dài. Hãy tưởng tượng một tấm kính cầu vồng đặt trước camera.

Hệ quả trực tiếp cho team:

- **Một ảnh = một bước sóng cho mỗi ngôi sao.** Một ngôi sao trong một ảnh chỉ được đo ở đúng bước sóng của vị trí nó rơi vào trên detector.
- **Muốn có phổ, phải ghép nhiều ảnh.** Kính dịch nhẹ sau mỗi lần chụp để ngôi sao trượt qua từng kênh. Mỗi nhóm gồm 17 lần trỏ, cách nhau đúng một độ rộng kênh. Lượt 3 và 4 lệch nửa kênh so với lượt 1 và 2, nên sau cả nhiệm vụ phổ được lấy mẫu dày hơn.
- **Hai ảnh của cùng một ngôi sao thường ở hai bước sóng khác nhau**, kể cả khi cùng detector. Nên khi blink, ngôi sao có thể sáng tối thay đổi chỉ vì bước sóng đổi, không phải vì nó biến quang. Đây là bẫy khoa học số 1 của đề này (xem phần Bẫy thường gặp).

### 6 detector (dải)

Số liệu từ trang [SPHEREx Data Products](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products) của IRSA. Trang instrument của Caltech ghi giá trị R thiết kế hơi khác (41, 41, 41, 35, 110, 130); bảng dưới dùng số đo thực của IRSA.

| Detector | Bước sóng (µm) | R | Nhìn thấy gì nổi bật |
| --- | --- | --- | --- |
| D1 | 0,75 – 1,09 | 39 | Sao nóng, sao lùn đỏ sáng |
| D2 | 1,10 – 1,62 | 41 | Gần bang J, H quen thuộc |
| D3 | 1,63 – 2,41 | 41 | Gần bang H, K; bụi ít che |
| D4 | 2,42 – 3,82 | 35 | Băng nước (khoảng 3 µm), PAH |
| D5 | 3,83 – 4,41 | 112 | CO₂ băng (khoảng 4,27 µm) |
| D6 | 4,42 – 5,00 | 128 | CO băng (khoảng 4,67 µm); nơi sao lùn nâu rất lạnh sáng nhất |

D1 – D3 nằm trên một mặt tiêu (detector 2,5 µm), D4 – D6 nằm trên mặt tiêu còn lại (detector 5,3 µm). Hai mặt tiêu nhìn cùng một vùng trời cùng lúc, nên mỗi lần chụp cho ra 6 file, mỗi detector một file.

### Vùng sâu (Deep Fields)

Có hai vùng gần cực Bắc và cực Nam hoàng đạo được chụp lặp rất dày. Vật trong vùng này có nhiều khung hơn hẳn, lý tưởng cho đường cong ánh sáng. R Draconis (Dec khoảng +66,8°) cách cực Bắc hoàng đạo (RA 18h, Dec +66,6°) khoảng 9°, nên có thể không nằm trong vùng sâu; Khôi kiểm tra bằng một truy vấn vào bộ spherex\_qr3\_deep. IRSA khuyên: muốn dữ liệu đều toàn bầu trời thì dùng bộ Wide và bỏ bộ Deep.

## Dữ liệu SPHEREx

Sản phẩm dùng một loại file duy nhất: **Spectral Image MEF (Level 2)**. Mỗi lần chụp sinh 6 file, mỗi detector một file, khoảng 70 MB mỗi file. Vì nặng, team không tải cả file mà tải **cutout** (một mảnh nhỏ quanh mục tiêu). Cutout giữ nguyên cấu trúc và header của file gốc.

### FITS là gì

FITS là định dạng ảnh chuẩn của thiên văn. Một file FITS gồm nhiều **HDU** (Header Data Unit) nối đuôi nhau. Mỗi HDU có một **header** (danh sách từ khóa = giá trị, như `DETECTOR = 3`) và một phần **data** (mảng ảnh hoặc bảng). File có nhiều HDU gọi là MEF (Multi-Extension FITS). Đọc bằng `astropy.io.fits`.

### 6 phần mở rộng của một ảnh SPHEREx

| HDU | Tên | Chứa gì | Đơn vị, kích thước | Ai dùng |
| --- | --- | --- | --- | --- |
| 1 | IMAGE | Độ sáng bề mặt đã hiệu chuẩn. **Chưa trừ ánh sáng hoàng đạo** | MJy/sr, 2040 × 2040 | Hữu Hoàng, frontend |
| 2 | FLAGS | Bản đồ cờ (bitmap) cho biết pixel nào hỏng, bão hòa, bị tia vũ trụ… | Bitmap, 2040 × 2040 | Hữu Hoàng, Nguyên |
| 3 | VARIANCE | Phương sai của IMAGE; căn bậc hai = sai số 1σ | (MJy/sr)² | Nguyên (thanh sai số) |
| 4 | ZODI | Mô hình ánh sáng hoàng đạo (ánh sáng Mặt Trời tán xạ trên bụi trong Hệ Mặt Trời). Không bị trừ sẵn | MJy/sr | Hữu Hoàng (trừ nền) |
| 5 | PSF | 121 ảnh "điểm sáng chuẩn" cho 11 × 11 vùng của detector, mỗi ảnh 101 × 101, lấy mẫu dày gấp 10 | Khối 101 × 101 × 121 | Nguyên (quang trắc PSF) |
| 6 | WCS-WAVE | Bảng tra bước sóng và độ rộng dải tại từng vị trí pixel | Bảng 1 dòng: X, Y, VALUES | Khôi, Nguyên |

Nguồn: [SPHEREx Data Products](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products). IRSA khuyên dùng sản phẩm hiệu chuẩn ePSF (có từ QR3) thay cho HDU PSF khi làm quang trắc nghiêm túc.

### Hai hệ tọa độ trong cùng một ảnh

Header của IMAGE chứa hai **WCS** (World Coordinate System, công thức đổi pixel sang toạ độ thực):

- **WCS không gian (mặc định):** pixel (x, y) → (RA, Dec). Có hệ số méo ảnh SIP. Dùng `WCS(header)`.
- **WCS phổ (khóa "W"):** pixel (x, y) → (bước sóng, độ rộng dải). Dùng `WCS(header, fobj=hdulist, key="W")`, rồi phải tắt SIP bằng `spectral_wcs.sip = None`, vì bước sóng không phụ thuộc méo quang học.

Bảng WCS-WAVE nội suy song tuyến tính, độ chính xác khoảng 1 nm, đủ cho hiển thị. Khi cần số khoa học chính xác, IRSA khuyên dùng ảnh CWAVE (bước sóng trung tâm) và CBAND (độ rộng dải) trong sản phẩm Spectral WCS riêng.

### Cờ (FLAGS): pixel nào không được tin

Mỗi pixel có một số nguyên; mỗi bit bật là một cờ. Kiểm tra bit b bằng `(flags >> b) & 1` hoặc `flags & (1 << b)`. Bảng dưới theo Table 10 của [Explanatory Supplement](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/SPHEREx_Expsupp_QR.pdf).

| Bit | Tên | Ý nghĩa | Xử lý |
| --- | --- | --- | --- |
| 0 | TRANSIENT | Tia vũ trụ hoặc sự kiện tức thời | Che |
| 1 | OVERFLOW | Gần bão hòa (khoảng nửa giếng đầy) | Che; quan trọng với Barnard's Star |
| 2 | SUR\_ERROR | Lỗi checksum khi xử lý trên tàu | Che |
| 6 | NONFUNC | Pixel chết vĩnh viễn | Che |
| 7 | DICHROIC | Góc tối của D3, D4, thông lượng thấp | Che hoặc cẩn thận |
| 9 | MISSING\_DATA | Mất dữ liệu khi truyền | Che |
| 10 | HOT | Pixel nhiễu trong ảnh này | Che |
| 11 | COLD | Pixel không phản ứng | Che |
| 12 | FULLSAMPLE | Chỉ là thông tin | Bỏ qua |
| 14 | PHANMISS | Không hiệu chỉnh được | Che |
| 15 | NONLINEAR | Không hiệu chỉnh phi tuyến được | Che |
| 17 | PERSIST | Điện tích tồn dư từ ảnh trước (bóng ma) | Che |
| 19 | OUTLIER | Pixel ngoại lai | Che |
| 21 | SOURCE | Pixel thuộc một nguồn đã biết | **Không** che khi đo sao; che khi đo nền |

Lưu ý: đừng che pixel có cờ SOURCE khi đo ngôi sao, vì đó chính là ngôi sao. Header FLAGS cũng liệt kê tên cờ qua các từ khóa `MP*`, nên code nên đọc từ header thay vì gõ cứng số bit.

### Header cần biết

| Từ khóa | Ý nghĩa |
| --- | --- |
| `DETECTOR` | Số detector 1 – 6. Blink chỉ được ghép các khung cùng giá trị này |
| `OBSID` | Mã lần chụp, ví dụ `2025W18_2B_0001_1` (tuần lập kế hoạch, lần xoay lớn, lần xoay nhỏ) |
| `BUNIT` | Đơn vị, MJy/sr |
| `PSF_FWHM` | Độ rộng điểm sáng – dùng để chọn bán kính khẩu đo |
| `CRVAL1`, `CRVAL2` | RA, Dec tâm ảnh |
| `FINAST` | Chất lượng giải toạ độ; 0 là tốt. Loại khung khác 0 khỏi blink |
| `CRPIX1A`, `CRPIX2A` | Đổi toạ độ pixel cutout về pixel file gốc |

Thời điểm chụp: tài liệu ghi header có giờ bắt đầu (UTC) và thời lượng phơi sáng, nhưng không nêu tên từ khóa. Cách chắc nhất: lấy cột thời gian từ kết quả truy vấn (`t_min`/`t_max` của SIA, hoặc `time_bounds_lower` của TAP), rồi Khôi mở một header thật để xác nhận tên từ khóa.

### Các bản phát hành (Quick Release)

| Bản | Bắt đầu | Trạng thái | Bộ dữ liệu |
| --- | --- | --- | --- |
| QR3 | 9/2026 | Đang dùng, cập nhật hàng tuần | `spherex_qr3`, `spherex_qr3_deep` |
| QR2 | 10/2025 | Vẫn có, hiệu chuẩn cũ hơn | `spherex_qr2`, `spherex_qr2_deep` |
| QR1 | 7/2025 | Đã gỡ khỏi IRSA từ 2/2026 | – |

Nguồn: [IRSA SPHEREx overview](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/overview_qr.html). Trộn QR2 và QR3 trong cùng một đường cong ánh sáng có thể gây lệch hiệu chuẩn; IRSA có sản phẩm Flux Corrections (QR3) để ghép hai bản.

## Truy cập dữ liệu IRSA

Dữ liệu SPHEREx nằm ở IRSA (kho lưu trữ hồng ngoại của NASA tại Caltech). Luồng chuẩn gồm 3 bước: **tìm ảnh phủ tọa độ → lấy đường dẫn → tải cutout**. Có hai cách tìm: SIA2 (đơn giản) và TAP (linh hoạt hơn).

### Các cửa vào

| Cửa | Địa chỉ / cách gọi | Dùng khi |
| --- | --- | --- |
| SIA2 | `https://irsa.ipac.caltech.edu/SIA?COLLECTION=spherex_qr3&POS=circle+RA+DEC+R` | Tìm ảnh theo vị trí; cách nhanh nhất |
| astroquery | `Irsa.query_sia(...)`, `Irsa.query_tap(...)` | Gọi từ Python; cách team nên dùng |
| TAP (ADQL) | Bảng `spherex.plane`, `spherex.artifact` | Lọc theo detector, thời gian, ghép ngay URL cutout |
| Cutout | `<URL file>?center=RA,DEC&size=KÍCH_THƯỚC` | Tải mảnh nhỏ thay vì cả file 70 MB |
| Thư mục duyệt | `https://irsa.ipac.caltech.edu/ibe/data/spherex/` | Tải hàng loạt bằng wget/curl |
| Đám mây AWS | Cột `cloud_access` trong kết quả SIA | Chạy trên AWS; xem [hướng dẫn](https://irsa.ipac.caltech.edu/cloud_access/#spherex) |
| Giao diện web | SPHEREx Data Explorer | Kiểm tra bằng mắt trước khi viết code |

Nguồn: [SPHEREx Data Access](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-access), [Cutout Capabilities](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/cutout_tool.html).

### Cách 1: SIA bằng astroquery

Đoạn này theo notebook chính thức của IRSA ([SPHEREx intro](https://caltech-ipac.github.io/irsa-tutorials/spherex-intro)), đổi sang QR3 và thêm bước cutout.

```python
import astropy.units as u
from astropy.coordinates import SkyCoord
from astropy.io import fits
from astropy.utils.data import conf
from astroquery.ipac.irsa import Irsa

conf.remote_timeout = 120          # file SPHEREx đọc lâu hơn mức mặc định

coord = SkyCoord("08h55m10.831s", "-07d14m42.53s")    # WISE 0855 (xem Bẫy: epoch!)
res = Irsa.query_sia(pos=(coord, 30 * u.arcsec), collection="spherex_qr3")
print(len(res), res.colnames)      # mỗi dòng = một ảnh của một detector

row = res[0]
url = row["access_url"] + f"?center={coord.ra.deg},{coord.dec.deg}&size=0.05"   # 0,05° = 3′
with fits.open(url) as hdul:
    hdul.info()                    # IMAGE, FLAGS, VARIANCE, ZODI, PSF, WCS-WAVE
    img = hdul["IMAGE"].data
    det = hdul["IMAGE"].header["DETECTOR"]
```

Một số cột hữu ích trong kết quả SIA (theo chuẩn ObsCore): `access_url` (link tải), `cloud_access` (link AWS), `em_min`/`em_max` (biên bước sóng, đơn vị mét), `t_min`/`t_max` (thời gian, MJD). Gọi `res.colnames` để xem đầy đủ.

### Cách 2: TAP – lọc và ghép URL cutout ngay trong truy vấn

Đoạn ADQL này lấy từ notebook [SPHEREx cutouts](https://caltech-ipac.github.io/irsa-tutorials/spherex-cutouts) của IRSA. Nó trả về URL cutout cho một detector, xếp theo thời gian, đúng thứ tự cần cho blink.

```python
ra, dec, size, band = coord.ra.deg, coord.dec.deg, 0.05, "SPHEREx-D6"
query = f"""
SELECT 'https://irsa.ipac.caltech.edu/' || a.uri || '?center={ra},{dec}d&size={size}' AS uri,
       p.time_bounds_lower
FROM spherex.artifact a
JOIN spherex.plane p ON a.planeid = p.planeid
WHERE 1 = CONTAINS(POINT('ICRS', {ra}, {dec}), p.poly)
  AND p.energy_bandpassname = '{band}'
ORDER BY p.time_bounds_lower
"""
results = Irsa.query_tap(query).to_table()
```

Giá trị `SPHEREx-D6` trong đoạn trên là phỏng đoán, chưa xác nhận. Trước khi dùng, Khôi chạy một truy vấn `SELECT DISTINCT energy_bandpassname FROM spherex.plane` để xác nhận chính tả. Notebook này mặc định dùng bản mới nhất; kiểm tra thêm cột phiên bản nếu cần tách QR2 và QR3.

### Tải song song và cache

- Tải tuần tự 84 cutout mất khoảng 1,4 phút; chạy 10 luồng song song (`ThreadPoolExecutor(max_workers=10)`) còn khoảng 0,1 phút. IRSA gợi ý 7 – 12 luồng cho máy 8 nhân.
- Luôn thử lại khi lỗi `TimeoutError`, `HTTPError`, `IncompleteRead` (tối đa 3 lần, nghỉ tăng dần).
- Lưu mọi cutout đã tải vào cache của backend (diskcache) theo khóa `(obs_id, detector, ra, dec, size)`. Ngày thi không ai nên phụ thuộc vào tốc độ mạng tới IRSA.
- Dữ liệu mới vào SIA trễ khoảng 1 ngày so với thư mục duyệt. Số dòng kết quả thay đổi theo tuần, nên fixture pack phải ghi ngày tải.

## Xử lý ảnh

Mục tiêu của phần xử lý là biến một đống cutout lệch nhau thành một chuỗi khung **cùng lưới, cùng nền, cùng thang sáng**. Chỉ khi đó mắt người mới thấy được chuyển động thật thay vì nhiễu. Chuỗi xử lý gồm 7 bước, đúng thứ tự:

1. **Chọn khung.** Giữ các khung cùng một detector. Loại khung có `FINAST` khác 0, khung mà mục tiêu nằm sát mép, khung mà vùng quanh mục tiêu bị cờ quá nhiều.
2. **Che pixel xấu.** Biến pixel có cờ xấu (xem bảng cờ) thành `NaN`. Không đặt thành 0, vì 0 là một giá trị thật và sẽ làm sai trung bình.
3. **Trừ nền.** Ảnh SPHEREx chưa trừ ánh sáng hoàng đạo, và ánh sáng này thay đổi theo mùa và hướng nhìn. Cách đơn giản: trừ HDU ZODI. Cách chắc hơn: trừ thêm trung vị đã lọc ngoại lai của cutout (`astropy.stats.sigma_clipped_stats`), vì nền thực còn gồm ánh sáng thiên hà và sai số mô hình.
4. **Căn ảnh (reproject).** Các cutout có hướng xoay và tâm khác nhau. Chọn một lưới đích (ví dụ phép chiếu TAN, tâm là mục tiêu, bắc lên trên, 6,15″/pixel) rồi đưa mọi khung về lưới đó bằng `reproject_interp` (nhanh) hoặc `reproject_exact` (bảo toàn thông lượng, chậm hơn). Không tự xoay ảnh bằng thư viện ảnh thường; phải đi qua WCS.
5. **Kéo sáng (stretch).** Ảnh thiên văn có dải sáng rất rộng: sao sáng gấp hàng nghìn lần nền. Dùng `ZScaleInterval` hoặc `PercentileInterval(99.5)` kết hợp `AsinhStretch` của `astropy.visualization`. **Tính thang sáng một lần cho cả chuỗi**, không tính riêng từng khung; nếu không, cả khung sẽ nhấp nháy khi blink dù không có gì thay đổi.
6. **Cộng ảnh (co-add).** Lấy trung vị của mọi khung đã căn. Kết quả là ảnh tham chiếu sạch, ít nhiễu, và vật chuyển động bị xóa mờ. Nên dùng trung vị thay vì trung bình để loại tia vũ trụ còn sót.
7. **Ảnh hiệu (difference image).** Lấy mỗi khung trừ ảnh tham chiếu. Sao đứng yên và không đổi biến mất. Vật chuyển động hiện thành một cặp điểm sáng và tối cạnh nhau. Vật biến quang hiện thành một điểm dương hoặc âm tại chỗ. Hiển thị bằng thang màu đối xứng quanh 0 (ví dụ đỏ – trắng – xanh).

```python
import numpy as np
from astropy.wcs import WCS
from astropy.stats import sigma_clipped_stats
from astropy.visualization import ImageNormalize, ZScaleInterval, AsinhStretch
from reproject import reproject_interp

BAD = (1<<0)|(1<<1)|(1<<2)|(1<<6)|(1<<7)|(1<<9)|(1<<10)|(1<<11)|(1<<14)|(1<<15)|(1<<17)|(1<<19)

def clean(hdul):
    img = hdul["IMAGE"].data.astype(float) - hdul["ZODI"].data
    img[(hdul["FLAGS"].data & BAD) != 0] = np.nan
    _, med, _ = sigma_clipped_stats(img)
    return img - med, WCS(hdul["IMAGE"].header)

# target_wcs, shape: lưới đích chung tự dựng quanh mục tiêu
frames = [reproject_interp((img, w), target_wcs, shape_out=shape)[0] for img, w in cleaned]
ref = np.nanmedian(frames, axis=0)
diffs = [f - ref for f in frames]
norm = ImageNormalize(np.concatenate([f.ravel() for f in frames]),
                      interval=ZScaleInterval(), stretch=AsinhStretch())  # một thang cho cả chuỗi
```

Các bit trong `BAD` lấy từ bảng cờ ở phần Dữ liệu. Đoạn code là khung sườn để hiểu luồng, chưa chạy thử trên dữ liệu thật; Hữu Hoàng cần thử trên fixture pack trước.

### Ba điều đặc thù SPHEREx khi xử lý ảnh

- **Pixel to (6,15″):** một ngôi sao chỉ chiếm vài pixel, nên khi reproject nên giữ cỡ pixel gốc hoặc chỉ phóng nhỏ vừa phải. Phóng to quá không thêm thông tin.
- **Nền khác nhau theo bước sóng:** do LVF, mỗi vị trí trong cutout có bước sóng hơi khác, nên nền không hoàn toàn phẳng. Với cutout nhỏ (vài phút cung) thì ảnh hưởng này nhỏ.
- **Giả ảnh đã biết:** bóng ma từ sao sáng, ánh sáng lạc từ Mặt Trăng ở mép detector, vệt vệ tinh, vạch phát xạ của khí quyển (He ở 1,083 µm), bóng âm lệch khoảng 32 hàng do nhiễu chéo (crosstalk). Một đốm sáng "mới" trong ảnh hiệu rất có thể là một trong các thứ này, chưa chắc là vật thật.

### Blink trên web

Backend nên trả mỗi khung thành PNG 8-bit đã kéo sáng sẵn (cùng một thang), kèm siêu dữ liệu: thời điểm (MJD và ngày giờ UTC), detector, bước sóng tại vị trí mục tiêu. Frontend chỉ cần xếp chồng ảnh và đổi khung theo nhịp (2 – 5 khung/giây dễ nhìn). Nên có dấu thập nhỏ đánh dấu vị trí dự đoán của mục tiêu trong từng khung, tính từ chuyển động riêng, để người xem biết nhìn vào đâu.

## Phân tích khoa học

Blink cho mắt thấy; phân tích cho con số để chứng minh. Ba phép đo cần biết: quang trắc (đo độ sáng), đường cong ánh sáng và phổ, đo vị trí.

### 1. Quang trắc khẩu (aperture photometry)

Ý tưởng: vẽ một vòng tròn quanh ngôi sao, cộng mọi pixel bên trong, trừ phần nền đo trong một vành khuyên bên ngoài. Dùng `photutils.aperture` (`CircularAperture`, `CircularAnnulus`, `aperture_photometry`). Bán kính khẩu chọn khoảng 1 – 1,5 lần `PSF_FWHM`.

Đổi đơn vị từ MJy/sr sang thông lượng: nhân mỗi pixel với góc khối của nó rồi cộng lại.

```latex
F_\nu = \sum_{\text{pixel}} I_\nu \, \Omega_{\text{pix}}, \qquad \Omega_{\text{pix}} \approx \left(\frac{6.15''}{206265''}\right)^2 \approx 8.89\times10^{-10}\ \mathrm{sr}
```

Như vậy 1 MJy/sr trên một pixel ≈ 0,89 mJy. Góc khối thật thay đổi nhẹ theo vị trí do méo ảnh; IRSA có sản phẩm Solid Angle Pixel Map để dùng giá trị chính xác.

Sai số: cộng VARIANCE của các pixel trong khẩu (đã nhân Ω²), rồi lấy căn bậc hai. **Mọi điểm trên biểu đồ phải có thanh sai số.** Giám khảo khoa học nhìn vào điểm này đầu tiên.

Với pixel 6,15″, sao gần nhau dễ chồng lên nhau. Khi có sao hàng xóm trong khẩu, quang trắc PSF (khớp hình dạng điểm sáng chuẩn, dùng ePSF của IRSA) cho kết quả đúng hơn. Đây là việc nâng cao, chỉ làm nếu còn thời gian.

### 2. Đường cong ánh sáng và phổ – hai góc nhìn của cùng một bảng số

Mỗi lần đo cho một dòng: **(thời điểm, bước sóng, thông lượng, sai số)**. Từ bảng này vẽ được hai biểu đồ:

- **Phổ:** trục ngang là bước sóng, trục dọc là thông lượng, tô màu theo thời điểm (hoặc theo lượt khảo sát).
- **Đường cong ánh sáng:** trục ngang là thời gian (MJD), trục dọc là thông lượng, **chỉ lấy các điểm có bước sóng gần nhau** (ví dụ trong cùng một kênh, sai khác nhỏ hơn độ rộng dải).

Cách nhận ra vật biến quang một cách trung thực: trên biểu đồ phổ, nếu các lượt khảo sát khác nhau cho ra các "đường phổ" lệch hẳn nhau, vượt quá thanh sai số, thì vật đã thay đổi độ sáng giữa hai lượt. Với sao không biến quang, các lượt chồng khít lên nhau. Đây là cách đúng cho dữ liệu SPHEREx, vì nó không nhầm sự đổi bước sóng với sự đổi độ sáng.

Nên có một **sao đối chứng** gần mục tiêu, được đo cùng cách. Nếu sao đối chứng cũng "biến quang" thì lỗi nằm ở pipeline, không phải ở bầu trời. Đây là bằng chứng mạnh nhất cho tiêu chí Validity.

### 3. Đo vị trí và phát hiện chuyển động

Đo tâm sáng (centroid) của mục tiêu trong từng khung bằng `photutils.centroids.centroid_2dg` (hoặc `centroid_com`), rồi đổi ra RA/Dec bằng WCS của khung đó. Với sao sáng, tâm đo được chính xác tới một phần nhỏ của pixel, nên chuyển động 1 – 2 pixel là phát hiện được.

So sánh với dự đoán: lấy vị trí và chuyển động riêng từ Gaia DR3 (epoch 2016.0), tính vị trí tại thời điểm từng khung, vẽ đường dự đoán và các điểm đo lên cùng biểu đồ. Nếu điểm đo bám đường dự đoán, pipeline đúng. Đây là biểu đồ thuyết phục nhất trong slide.

Ước tính độ dịch trên ảnh SPHEREx (tính từ chuyển động riêng chia cho 6,15″/pixel):

| Mục tiêu | Chuyển động riêng | Pixel / năm | Giữa 2 lượt (6 tháng) | Trong khoảng 1,5 năm dữ liệu |
| --- | --- | --- | --- | --- |
| Barnard's Star | 10,39″/năm | 1,7 | khoảng 0,8 px | khoảng 2,5 px |
| WISE 0855 | 8,15″/năm | 1,3 | khoảng 0,7 px | khoảng 2 px |
| Epsilon Indi B | khoảng 4,7″/năm (theo sao A) | 0,8 | khoảng 0,4 px | khoảng 1,1 px |

Hệ quả: blink bằng mắt sẽ thấy rõ nhất khi so khung đầu tiên với khung cuối cùng. Với Epsilon Indi B, chuyển động chỉ khoảng 1 pixel, nên cần có biểu đồ vị trí đo được so với dự đoán mới thuyết phục. Khoảng 1,5 năm là ước tính từ tháng 5/2025 đến tháng 11/2026; số thật phụ thuộc ngày của khung đầu và khung cuối có trong dữ liệu.

## 5 mục tiêu thử nghiệm

Mỗi mục tiêu kiểm tra một khả năng khác của sản phẩm. Leader nên thuộc cột "Khó ở đâu", vì đó là chỗ giám khảo sẽ hỏi.

| Mục tiêu | Loại | Khoảng cách | Đặc điểm chính | Khó ở đâu |
| --- | --- | --- | --- | --- |
| [Barnard's Star](https://en.wikipedia.org/wiki/Barnard%27s_Star) | Sao lùn đỏ M4V | 1,83 pc | Chuyển động riêng 10,39″/năm, lớn nhất trong các sao; J = 5,24 | Rất sáng, dễ chạm cờ OVERFLOW; tọa độ J2000 đã lệch khoảng 4,6′ |
| [WISE 0855−0714](https://en.wikipedia.org/wiki/WISE_0855%E2%88%920714) | Sao lùn nâu Y4 | 2,28 pc | Lạnh nhất đã biết (khoảng 285 K); 8,15″/năm; J ≈ 25, W2 (4,6 µm) = 13,89 | Gần như vô hình ở D1 – D3; không có trong Gaia |
| [Epsilon Indi B](https://ar5iv.labs.arxiv.org/html/2205.08077) | Cặp sao lùn nâu T1 + T6 | 3,64 pc | Hai sao lùn nâu quay quanh nhau khoảng 10 năm; cùng trôi với sao Epsilon Indi A (khoảng 4,7″/năm) | Chỉ dịch khoảng 1 pixel; hai sao gộp thành một đốm |
| [RW Aurigae](https://arxiv.org/pdf/1511.01688) | Cặp sao T Tauri trẻ, biến quang | 140 pc | Có đĩa bụi; từng mờ đi khoảng 2 cấp năm 2011 và 2014 – 2015; khi mờ, hồng ngoại J, H, K giảm khoảng 1,9 cấp | Biến quang không theo chu kỳ; hai sao A, B cách 1,4″ gộp thành một đốm |
| [R Draconis](https://britastro.org/vss/obj-dra.html) | Sao biến quang Mira (sao khổng lồ đỏ) | – | Chu kỳ 245,6 ngày; cấp sao khả kiến 6,2 – 13,5 | Lượt chụp 6 tháng không khớp chu kỳ, mỗi lần rơi vào một pha khác |

Tọa độ tham khảo (J2000): Barnard's Star 17h57m48,50s +04°41′36,1″; WISE 0855 08h55m10,83s −07°14′42,5″; R Draconis 16h32m40s +66°45′17″. Với Epsilon Indi B và RW Aurigae, Khôi tra tọa độ và chuyển động riêng trên SIMBAD hoặc Gaia DR3 rồi ghi vào fixture pack.

### Kỳ vọng thấy gì với từng mục tiêu

**Barnard's Star – bài kiểm tra chuyển động dễ nhất.** Nó trôi khoảng 1,7 pixel mỗi năm, nên khung đầu và khung cuối lệch nhau vài pixel. Vì rất sáng, lõi sao có thể bị cờ OVERFLOW trong nhiều khung; khi che cờ, lõi thành lỗ trống nhưng vị trí vẫn đo được từ phần rìa. Nên chọn khung có ít cờ OVERFLOW nhất để demo.

**WISE 0855 – bài kiểm tra "chọn đúng detector".** Nó quá lạnh nên gần như không phát sáng dưới 2 µm. Khả năng cao là chỉ thấy được ở D5 – D6 (quanh 4 – 5 µm), và có thể chỉ rõ sau khi cộng nhiều khung. Muốn dự đoán vị trí, phải lấy chuyển động riêng từ các bài báo đo thị sai (tra trên SIMBAD), vì Gaia không thấy nó. Nếu blink D1 không thấy gì, đó là kết quả đúng về vật lý, không phải lỗi. Hãy biến nó thành một slide: cùng một vùng trời, D1 trống trơn, D6 hiện một chấm.

**Epsilon Indi B – bài kiểm tra độ chính xác.** Chuyển động tổng chỉ khoảng 1 pixel, nên mắt thường khó thấy khi blink. Cần biểu đồ tâm đo được so với đường dự đoán. Sao lùn nâu loại T có dải hấp thụ mê-tan mạnh, nên phổ của nó có "lõm" rõ quanh 1,6 – 1,7 µm, 2,2 µm và 3,3 µm. Đây là một điểm cộng khoa học nếu Nguyên ghép được phổ.

**RW Aurigae – bài kiểm tra biến quang bất thường.** Độ sáng thay đổi theo từng lần bụi trong đĩa che khuất. Không có chu kỳ để dự đoán, nên chỉ cần cho thấy các lượt khảo sát cho độ sáng khác nhau vượt quá sai số, và sao đối chứng cạnh đó thì không. Không hứa trước là sẽ thấy một đợt mờ lớn trong dữ liệu SPHEREx; phải xem dữ liệu thật rồi mới nói.

**R Draconis – bài kiểm tra biến quang có chu kỳ.** Sao Mira là sao khổng lồ đỏ co giãn đều đặn. Biên độ trong hồng ngoại thường nhỏ hơn nhiều so với khả kiến (độ chênh 7 cấp ở khả kiến không có nghĩa là 7 cấp ở SPHEREx), nhưng vẫn đủ lớn để thấy. Hai lượt cách nhau khoảng 183 ngày tương ứng 183 / 245,6 ≈ 0,75 chu kỳ, nên mỗi lượt bắt sao ở một pha khác. Nếu đủ điểm, có thể "gấp" đường cong theo chu kỳ 245,6 ngày đã biết (phase folding) để ra một đường cong mượt: pha = phần lẻ của (MJD − MJD₀) / 245,6. Do nằm khá gần cực hoàng đạo, nó có thể được chụp nhiều lần hơn mục tiêu ở gần xích đạo; Khôi xác nhận bằng số dòng truy vấn.

## Bẫy thường gặp

Đây là những lỗi khiến sản phẩm trông chạy được nhưng sai về khoa học. Leader dùng bảng này như checklist duyệt kết quả trước khi đưa lên demo.

| # | Bẫy | Vì sao sai | Cách tránh | Ai canh |
| --- | --- | --- | --- | --- |
| 1 | Trộn khung khác detector khi blink | Mỗi detector là một dải sóng khác; ngôi sao "đổi sáng" vì màu, không phải vì biến quang | Lọc theo `DETECTOR`; ghi detector trên mỗi khung | Hữu Hoàng |
| 2 | Coi mọi thay đổi độ sáng là biến quang | Do LVF, cùng detector vẫn khác bước sóng giữa hai khung | So ở cùng bước sóng; dùng biểu đồ phổ tô màu theo lượt; có sao đối chứng | Nguyên |
| 3 | Truy vấn bằng tọa độ cũ với bán kính nhỏ | Barnard's Star đã trôi khoảng 4,6′ từ năm 2000; WISE 0855 trôi khoảng 2′ từ lần WISE chụp năm 2010 | Đưa tọa độ về ngày quan sát bằng `apply_space_motion` trước khi cắt cutout | Khôi |
| 4 | Kéo sáng từng khung riêng | Cả khung nhấp nháy, che mất thay đổi thật | Một thang sáng chung cho cả chuỗi | Hữu Hoàng |
| 5 | Không trừ ánh sáng hoàng đạo | Nền khác nhau theo mùa, làm sai độ sáng và gây nhấp nháy | Trừ ZODI rồi trừ thêm trung vị cục bộ | Hữu Hoàng |
| 6 | Bỏ qua cờ hoặc đặt pixel xấu bằng 0 | Tia vũ trụ, bóng ma, pixel chết hiện thành "vật mới" | Che bằng NaN; không che cờ SOURCE khi đo sao | Hữu Hoàng |
| 7 | Biểu đồ không có sai số | Không biết thay đổi là thật hay nhiễu | Lấy sai số từ VARIANCE | Nguyên |
| 8 | Xoay, lật ảnh không qua WCS | Đảo chiều Đông – Tây, sai vị trí | Luôn reproject bằng WCS; trên bầu trời Bắc lên, Đông sang **trái** | Hữu Hoàng, Thạch |
| 9 | Nhầm trục ngược của cấp sao | Giám khảo thấy sao "sáng lên" khi thật ra mờ đi | Trục cấp sao đảo ngược, hoặc dùng mJy | Thạch |
| 10 | Trộn QR2 và QR3 không ghi chú | Hiệu chuẩn khác nhau tạo bước nhảy giả | Ghi bản phát hành trên từng điểm; ưu tiên QR3 | Khôi |
| 11 | Nhầm MJD với ngày dương lịch | Trục thời gian sai | `astropy.time.Time(mjd, format="mjd").iso` | Đông |
| 12 | Phụ thuộc IRSA trong lúc demo | Mạng chậm hoặc IRSA bảo trì là demo hỏng | Cache sẵn 5 mục tiêu; có chế độ chạy từ fixture | Đông, Duy Hoàng |
| 13 | Gọi một đốm trên ảnh hiệu là "phát hiện mới" | Có thể là bóng ma, crosstalk, vệt vệ tinh | Kiểm tra đốm có xuất hiện ở ít nhất 2 khung không; nói thận trọng | Nguyên |

Về bẫy 3: tọa độ WISE 0855 trong đề (08h55m10,831s −07°14′42,53″) trùng với tên catalog WISE của nó, tức vị trí lúc WISE chụp khoảng năm 2010. Đến cuối 2026 nó đã trôi khoảng 16 × 8,15″ ≈ 130″, tức khoảng 21 pixel SPHEREx. Cutout 3′ vẫn chứa nó, nhưng sẽ không nằm ở tâm. Epoch chính xác của tọa độ này cần Khôi xác nhận trong catalog AllWISE.

Về bẫy 8: bản đồ bầu trời nhìn từ dưới lên, nên khi Bắc ở trên thì Đông nằm bên trái, ngược với bản đồ địa lý. Aladin Lite và DS9 đều hiển thị theo quy ước này.

## Thuật ngữ Anh – Việt

Bài nộp và slide viết bằng tiếng Anh, nên team dùng thống nhất các từ tiếng Anh dưới đây.

| Thuật ngữ | Nghĩa | Giải thích một dòng |
| --- | --- | --- |
| Right Ascension (RA) | Xích kinh | "Kinh độ" trên bầu trời, đo bằng giờ hoặc độ |
| Declination (Dec) | Xích vĩ | "Vĩ độ" trên bầu trời, từ −90° đến +90° |
| ICRS / J2000 | Hệ tọa độ chuẩn | Khung tọa độ mọi catalog hiện đại dùng |
| Epoch | Thời điểm của tọa độ | Ngôi sao ở đúng vị trí đó vào lúc nào |
| Proper motion | Chuyển động riêng | Tốc độ trôi ngang trên bầu trời, ″/năm |
| Parallax | Thị sai | Góc lắc hàng năm, cho ra khoảng cách |
| Parsec (pc) | Parsec | 3,26 năm ánh sáng |
| Arcsec (″), arcmin (′) | Giây cung, phút cung | 1/3600 và 1/60 độ |
| Magnitude | Cấp sao | Thang độ sáng ngược, logarit |
| Jansky (Jy) | Jansky | Đơn vị thông lượng |
| Surface brightness | Độ sáng bề mặt | Độ sáng trên mỗi góc khối, MJy/sr |
| Steradian (sr) | Steradian | Đơn vị góc khối |
| Near-infrared | Hồng ngoại gần | Khoảng 0,75 – 5 µm |
| Spectrum / spectroscopy | Phổ / quang phổ học | Độ sáng theo bước sóng |
| Spectrophotometry | Trắc quang phổ | Phổ độ phân giải thấp ghép từ nhiều ảnh |
| Resolving power (R) | Độ phân giải phổ | λ / Δλ |
| Linear Variable Filter (LVF) | Bộ lọc biến thiên tuyến tính | Bước sóng đổi theo vị trí trên detector |
| Detector / band | Detector / dải | Một trong 6 mảng cảm biến, mỗi cái một dải sóng |
| Zodiacal light | Ánh sáng hoàng đạo | Ánh Mặt Trời tán xạ trên bụi liên hành tinh |
| PSF (Point Spread Function) | Hàm trải điểm | Hình dạng một ngôi sao trên ảnh |
| FWHM | Độ rộng nửa cực đại | Độ rộng của PSF |
| FITS, HDU, header | Định dạng FITS | File ảnh thiên văn; phần mở rộng; phần mô tả |
| WCS | Hệ tọa độ thế giới | Công thức pixel → RA/Dec (hoặc bước sóng) |
| SIP | Đa thức méo ảnh | Hiệu chỉnh méo quang học trong WCS |
| Cutout | Ảnh cắt | Mảnh nhỏ quanh mục tiêu |
| Reproject | Chiếu lại | Đưa ảnh về lưới tọa độ chung |
| Co-add / stack | Cộng ảnh | Gộp nhiều khung để giảm nhiễu |
| Difference imaging | Ảnh hiệu | Khung trừ ảnh tham chiếu |
| Stretch | Kéo sáng | Ánh xạ giá trị pixel sang mức xám |
| Blink comparison | So sánh nhấp nháy | Phát xen kẽ các khung để mắt thấy thay đổi |
| Aperture photometry | Quang trắc khẩu | Cộng ánh sáng trong một vòng tròn |
| Centroid | Tâm sáng | Vị trí trung bình có trọng số của ngôi sao |
| Light curve | Đường cong ánh sáng | Độ sáng theo thời gian |
| Phase folding | Gấp pha | Xếp điểm theo pha của một chu kỳ đã biết |
| MJD | Ngày Julian sửa đổi | Số ngày đếm liên tục, dùng cho trục thời gian |
| Brown dwarf | Sao lùn nâu | Quá nhỏ để đốt hydro bền vững; loại L, T, Y theo nhiệt độ giảm dần |
| Red dwarf | Sao lùn đỏ | Sao nhỏ, lạnh, loại M |
| T Tauri star | Sao T Tauri | Sao rất trẻ còn đĩa bụi |
| Mira variable | Sao biến quang Mira | Sao khổng lồ đỏ co giãn chu kỳ vài trăm ngày |
| SIA / TAP / ADQL | Giao thức truy vấn | Chuẩn Virtual Observatory để tìm ảnh và bảng |
| IRSA | Kho hồng ngoại của NASA | Nơi lưu dữ liệu SPHEREx |
| Quick Release (QR) | Bản phát hành nhanh | Đợt dữ liệu công khai, cập nhật hàng tuần |

## Câu hỏi tự kiểm tra

Trả lời được hết một vòng thì chuyển vòng tiếp. Đáp án nằm ngay dưới mỗi câu; hãy tự trả lời trước khi đọc. Có thể dùng bộ câu này để hỏi cả team trong buổi standup.

### Vòng 1 – Nền

1. Giải thích sản phẩm trong 2 câu cho người không học thiên văn.
   - Nhập một vị trí trên bầu trời, web phát các ảnh hồng ngoại NASA chụp vị trí đó qua nhiều tháng như một đoạn phim. Thứ gì di chuyển hoặc đổi độ sáng sẽ lộ ra ngay.
2. RA = 12h tương ứng bao nhiêu độ?
   - 12 × 15 = 180°.
3. Vì sao tọa độ của Barnard's Star trên Wikipedia không dùng được trực tiếp?
   - Đó là vị trí năm 2000; sao đã trôi khoảng 4,6′ từ đó, phải tính lại theo chuyển động riêng.
4. Sao cấp 10 sáng hơn hay tối hơn sao cấp 5, bao nhiêu lần?
   - Tối hơn 100 lần.
5. Vì sao WISE 0855 hầu như không thấy ở 1 µm?
   - Nó chỉ khoảng 285 K, phát sáng mạnh nhất quanh 10 µm; ở 1 µm gần như không phát gì.

### Vòng 2 – Dữ liệu

6. Một lần chụp của SPHEREx sinh ra bao nhiêu file, mỗi file có mấy HDU?
   - 6 file (mỗi detector một file), mỗi file 6 HDU: IMAGE, FLAGS, VARIANCE, ZODI, PSF, WCS-WAVE.
7. Đơn vị của IMAGE là gì, và vì sao không cộng thẳng ra độ sáng ngôi sao được?
   - MJy/sr, là độ sáng bề mặt; phải nhân góc khối pixel (khoảng 8,89 × 10⁻¹⁰ sr) rồi mới cộng.
8. ZODI đã bị trừ khỏi IMAGE chưa?
   - Chưa. Phải tự trừ.
9. Nên truy vấn bộ nào: `spherex_qr3` hay `spherex_qr3_deep`?
   - `spherex_qr3` (Wide) cho độ phủ đều; chỉ thêm Deep nếu mục tiêu nằm trong vùng sâu.
10. Làm sao tải một mảnh 3′ quanh mục tiêu thay vì cả file 70 MB?
    - Thêm `?center=RA,DEC&size=0.05` vào `access_url`.

### Vòng 3 – Xử lý và khoa học

11. Hai khung cùng detector, ngôi sao sáng hơn 30% ở khung thứ hai. Nó có biến quang không?
    - Chưa kết luận được: có thể do khác bước sóng (LVF). Phải so ở cùng bước sóng, có sai số, và xem sao đối chứng.
12. Vì sao phải dùng một thang sáng chung cho cả chuỗi blink?
    - Nếu mỗi khung tự kéo sáng, cả khung nhấp nháy và che mất thay đổi thật.
13. Trên ảnh hiệu, vật chuyển động trông thế nào?
    - Một cặp đốm dương và âm cạnh nhau.
14. Pixel có cờ SOURCE có nên che khi đo ngôi sao không?
    - Không. Đó là pixel của chính nguồn sáng.
15. Epsilon Indi B dịch bao nhiêu pixel trong khoảng 1,5 năm, và điều đó ảnh hưởng demo thế nào?
    - Khoảng 1 pixel; mắt khó thấy, cần biểu đồ vị trí đo được so với dự đoán.
16. Giám khảo hỏi: "Làm sao biết pipeline của các bạn không tự tạo ra biến quang giả?" Trả lời thế nào?
    - "Chúng tôi đo một sao đối chứng bình thường bằng cùng pipeline; nó cho độ sáng ổn định trong sai số, còn mục tiêu thì không."

## Nguồn tham khảo

Các trang dưới đây đã được mở và đối chiếu khi soạn tài liệu. Tài liệu chính thức của IRSA luôn được ưu tiên khi có mâu thuẫn.

Tài liệu chính thức về dữ liệu SPHEREx (đọc theo thứ tự này):

1. [IRSA – SPHEREx Quick Release overview](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/overview_qr.html): các bản phát hành, cửa truy cập.
2. [SPHEREx Data Products](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products): 6 HDU, bảng dải sóng, sản phẩm hiệu chuẩn.
3. [SPHEREx Data Access](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-access): SIA2, bộ dữ liệu, độ trễ.
4. [SPHEREx Explanatory Supplement (PDF)](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/SPHEREx_Expsupp_QR.pdf): bảng cờ, cách quét, giả ảnh. Khôi và Hữu Hoàng nên đọc chương về cờ và giả ảnh.
5. [Notebook: Introduction to Spectral Images](https://caltech-ipac.github.io/irsa-tutorials/spherex-intro): code truy vấn và đọc file.
6. [Notebook: Spectral Image Cutouts](https://caltech-ipac.github.io/irsa-tutorials/spherex-cutouts): TAP, cutout, tải song song.
7. [SPHEREx Cutout Capabilities](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/cutout_tool.html): cú pháp cutout.
8. [Notebook: PSF in Spectral Image Cutouts](https://caltech-ipac.github.io/irsa-tutorials/spherex-psf/): dành cho Nguyên nếu làm quang trắc PSF.

Về sứ mệnh và thiết bị:

- [JPL – SPHEREx Quick Facts](https://www.jpl.nasa.gov/press-kits/spherex/quick-facts/)
- [SPHEREx Caltech – Instrument](https://spherex.caltech.edu/page/instrument)
- [Wikipedia – SPHEREx](https://en.wikipedia.org/wiki/SPHEREx)

Về các mục tiêu:

- [Wikipedia – Barnard's Star](https://en.wikipedia.org/wiki/Barnard%27s_Star)
- [Wikipedia – WISE 0855−0714](https://en.wikipedia.org/wiki/WISE_0855%E2%88%920714)
- [Precise Dynamical Masses of ε Indi Ba and Bb (arXiv 2205.08077)](https://ar5iv.labs.arxiv.org/html/2205.08077)
- [The nature of the 2014–2015 dim state of RW Aur (arXiv 1511.01688)](https://arxiv.org/pdf/1511.01688)
- [BAA Variable Star Section – R Draconis](https://britastro.org/vss/obj-dra.html)

Về cuộc thi:

- [Space Apps – Judging & Awards Guide](https://spaceappschallenge.org/resources/judging-awards-guide)

Một số điểm chưa xác minh được từ nguồn và cần team kiểm tra trên dữ liệu thật:

- [ ] Chính tả giá trị `energy_bandpassname` trong bảng TAP `spherex.plane`
- [ ] Tên từ khóa thời gian chụp trong header IMAGE
- [ ] Epoch của tọa độ WISE 0855 mà đề bài đưa ra
- [ ] Tọa độ và chuyển động riêng của Epsilon Indi B và RW Aurigae trên SIMBAD hoặc Gaia DR3
- [ ] Barnard's Star có bị cờ OVERFLOW ở detector nào
- [ ] WISE 0855 có thấy được trong một khung D6 đơn lẻ hay phải cộng nhiều khung
- [ ] R Draconis có bao nhiêu khung trong `spherex_qr3` và có nằm trong vùng sâu không
