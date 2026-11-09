# Kiến thức chuyên môn theo vai trò – SPHEREx Sky Viewer

Nov 8, 2026 · @NhungcmAI

Mỗi thành viên có một phần riêng ghi đúng những gì họ phải nắm để làm vai trò của mình vào ngày 14 – 15/11. Tài liệu này đi kèm [Cẩm nang kiến thức cho Leader](https://claude.ai/artifact/XmbmLmzuSfHgu5XfEUkUXm): cẩm nang là nền chung cả team phải đọc, còn đây là phần chuyên sâu theo vai trò.

## Cách dùng

1. Ai cũng đọc phần **Hợp đồng chung** trước. Đó là ranh giới giữa các vai trò: ai giao gì, cho ai, theo định dạng nào.
2. Sau đó mỗi người đọc kỹ phần của mình, và đọc lướt phần của hai người đứng cạnh trong vòng dự phòng (Thạch – Duy Hoàng – Đông – Khôi – Hữu Hoàng – Nguyên – Thạch). Khi một người kẹt, người bên cạnh phải đủ hiểu để nhảy vào.
3. Mỗi phần chia kiến thức làm ba mức. **Bắt buộc**: thiếu là sản phẩm không chạy hoặc sai về khoa học. **Nên biết**: làm sản phẩm tốt hơn rõ rệt. **Nâng cao**: chỉ đụng tới khi còn thời gian.
4. Cuối mỗi phần có bài luyện. Đây chỉ là bài học và thực hành, không phải xây sản phẩm trước. Đúng theo luật, team chỉ xây sản phẩm trong 2 ngày thi.

Các đoạn code trong tài liệu là khung mẫu để hiểu cách gọi thư viện, chưa được chạy trên dữ liệu SPHEREx thật. Tên endpoint và trường JSON trong phần Hợp đồng chung là đề xuất; Đông chốt lại trước ngày 13.

## Hợp đồng chung

Sáu người làm song song được là nhờ một bộ quy ước chung: ai giao gì, cho ai, theo định dạng nào. Giữ đúng phần này thì không ai phải chờ ai: mỗi người làm trên dữ liệu giả (fixture, mock) cùng định dạng cho đến khi dữ liệu thật tới.

&#91;embedded content: luồng giao nhận giữa 6 vai trò\]

Khôi và Đông là hai điểm nút: nếu một trong hai người kẹt, cả team kẹt theo. Vì vậy fixture pack và API chế độ fixture phải có sớm nhất, và Hữu Hoàng cùng Duy Hoàng là người dự phòng trực tiếp cho hai vị trí này.

### Quy ước đơn vị (cả team dùng giống nhau)

| Đại lượng | Đơn vị trong code và JSON | Ghi chú |
| --- | --- | --- |
| RA, Dec | độ thập phân, ICRS | Chỉ đổi sang giờ – phút – giây khi hiển thị |
| Thời gian | MJD (UTC), kèm chuỗi ISO để hiển thị | Không dùng giờ địa phương |
| Bước sóng | µm | SIA trả `em_min`/`em_max` bằng mét, nhớ nhân 10⁶ |
| Thông lượng | mJy | Không trả MJy/sr cho frontend |
| Chuyển động riêng | mas/năm, RA đã nhân cos(Dec) | Giống cột `pmra` của Gaia |
| Kích thước cutout | độ (mặc định 0,1° = 6′, để còn phủ kín lưới 4′ sau khi xoay) |  |
| Detector | số nguyên 1 – 6 |  |

### API đề xuất

| Endpoint | Trả về | Người làm phần lõi | Người dùng |
| --- | --- | --- | --- |
| `GET /api/resolve?name=` | Tọa độ, chuyển động riêng, epoch của một tên sao | Khôi | Thạch (ô nhập) |
| `GET /api/frames?ra=&dec=&detector=&size=` | Danh sách khung blink, thang sáng chung, lưới ảnh | Hữu Hoàng + Khôi | Duy Hoàng (viewer) |
| `GET /api/frames/{id}.png` và `/diff.png` | Ảnh khung và ảnh hiệu đã kéo sáng | Hữu Hoàng | Duy Hoàng |
| `GET /api/photometry?ra=&dec=` | Bảng đo độ sáng (dùng cho cả phổ và đường cong ánh sáng) | Nguyên | Thạch (biểu đồ) |
| `GET /api/astrometry?ra=&dec=` | Vị trí đo được và vị trí dự đoán theo thời gian | Nguyên | Thạch |
| `GET /api/health` | Trạng thái, chế độ (live hoặc fixture) | Đông | Duy Hoàng (CI) |

Đông sở hữu toàn bộ lớp API: route, kiểm tra tham số, cache, lỗi. Cột "người làm phần lõi" là người viết hàm Python thuần mà route gọi tới.

### Hình dạng JSON mẫu

```json
{
  "target": {"ra": 269.4521, "dec": 4.6934, "epoch_mjd": 61350.0, "name": "Barnard's Star"},
  "detector": 6,
  "grid": {"width": 39, "height": 39, "pixscale_arcsec": 6.15},
  "norm": {"vmin": -0.02, "vmax": 1.8, "stretch": "asinh"},
  "frames": [
    {
      "id": "2025W20_1A_0123_2D6",
      "mjd": 60812.41, "iso": "2025-05-17T09:50:24",
      "wavelength_um": 4.71, "bandwidth_um": 0.037,
      "release": "qr3", "bad_pixel_frac": 0.03,
      "predicted_px": [19.6, 19.1],
      "png": "/api/frames/2025W20_1A_0123_2D6.png",
      "diff_png": "/api/frames/2025W20_1A_0123_2D6/diff.png"
    }
  ]
}
```

```json
{
  "points": [
    {"mjd": 60812.41, "wavelength_um": 4.71, "flux_mjy": 12.4, "err_mjy": 0.6,
     "detector": 6, "release": "qr3", "survey": 1, "is_reference_star": false}
  ]
}
```

Mọi con số trong hai mẫu trên là giá trị bịa ra để minh họa hình dạng, không phải dữ liệu thật.

### Fixture pack (Khôi giao, cả team dùng)

```text
fixtures/
  barnard/
    manifest.json      # tọa độ, chuyển động riêng, ngày tải, bản QR, danh sách file
    cutouts/*.fits     # cutout gốc từ IRSA, giữ nguyên 6 HDU
  wise0855/ …  epsindib/ …  rwaur/ …  rdra/ …
  api_samples/         # JSON mẫu của từng endpoint, cho frontend mock
```

## Khôi – Dữ liệu IRSA, Gaia, SQLite, fixture pack

Khôi là cửa dữ liệu của cả team: mọi file FITS và mọi tọa độ đều đi qua Khôi. Giao sớm một fixture pack đúng là việc quan trọng nhất, vì 4 người khác làm việc trên nó.

**Đầu vào:** tên hoặc tọa độ mục tiêu. **Đầu ra:** danh sách ảnh (có thời gian, detector, bước sóng, URL), file cutout, tọa độ đã hiệu chỉnh chuyển động riêng, bảng SQLite.

### Bắt buộc

**1. Truy vấn theo chuẩn Virtual Observatory.** Hiểu ba giao thức: SIA2 (tìm ảnh theo vị trí), TAP (hỏi bảng bằng ADQL, giống SQL có thêm hàm hình học trên mặt cầu), ObsCore (bộ cột chuẩn mô tả một ảnh: `access_url`, `t_min`, `t_max`, `em_min`, `em_max`, `s_region`…). Với SPHEREx dùng bộ `spherex_qr3` (Wide) làm mặc định.

**2. ADQL hình học.** Các hàm cần thuộc: `POINT('ICRS', ra, dec)`, `CIRCLE('ICRS', ra, dec, r_deg)`, `CONTAINS(a, b) = 1` (a nằm trong b), `DISTANCE(p1, p2)` (độ). Lưu ý `CONTAINS` trả về số 1 hoặc 0, không phải true/false.

**3. Cutout.** Thêm `?center=RA,DEC&size=ĐỘ` vào `access_url`. Cutout giữ nguyên 6 HDU và header, nên WCS của cutout vẫn dùng được. Tải song song 7 – 12 luồng, thử lại khi lỗi mạng, ghi log URL nào hỏng.

**4. Hiệu chỉnh chuyển động riêng.** Đây là lỗi dễ mắc nhất của vai trò này. Phải đưa tọa độ về đúng ngày chụp trước khi cắt cutout:

```python
from astropy.coordinates import SkyCoord, Distance
from astropy.time import Time
import astropy.units as u

def position_at(ra, dec, pmra, pmdec, parallax_mas, ref_epoch, mjd):
    c = SkyCoord(ra=ra*u.deg, dec=dec*u.deg,
                 pm_ra_cosdec=pmra*u.mas/u.yr, pm_dec=pmdec*u.mas/u.yr,
                 distance=Distance(parallax=parallax_mas*u.mas),
                 obstime=Time(ref_epoch, format="jyear"))
    return c.apply_space_motion(new_obstime=Time(mjd, format="mjd"))
```

Với Gaia DR3, `ref_epoch` = 2016.0. Khi đề chỉ cho tọa độ mà không có epoch (như WISE 0855), phải tìm ra epoch của tọa độ đó trước. Nếu chưa chắc, truy vấn với bán kính lớn (ví dụ 3′) để không bỏ sót.

**5. Gaia DR3.** Nguồn tọa độ và chuyển động riêng chuẩn nhất. Bảng `gaiadr3.gaia_source`, các cột cần: `source_id`, `ra`, `dec`, `pmra`, `pmdec` (mas/năm), `parallax` (mas), `phot_g_mean_mag`, `ref_epoch`.

```python
from astroquery.gaia import Gaia
q = """SELECT source_id, ra, dec, pmra, pmdec, parallax, phot_g_mean_mag, ref_epoch
FROM gaiadr3.gaia_source
WHERE 1 = CONTAINS(POINT('ICRS', ra, dec), CIRCLE('ICRS', 269.45, 4.69, 0.1))
ORDER BY phot_g_mean_mag"""
stars = Gaia.launch_job_async(q).get_results()
```

WISE 0855 quá mờ ở ánh sáng khả kiến nên không có trong Gaia; lấy số liệu từ SIMBAD và ghi rõ nguồn trong manifest.

**6. Thiết kế SQLite.** Ba bảng là đủ:

```sql
CREATE TABLE targets (id TEXT PRIMARY KEY, name TEXT, ra REAL, dec REAL,
  pmra REAL, pmdec REAL, parallax REAL, ref_epoch REAL, source TEXT);
CREATE TABLE images (obs_id TEXT, detector INTEGER, mjd REAL, release TEXT,
  access_url TEXT, cloud_access TEXT, em_min_um REAL, em_max_um REAL,
  PRIMARY KEY (obs_id, detector));
CREATE TABLE cutouts (target_id TEXT, obs_id TEXT, detector INTEGER, size_deg REAL,
  path TEXT, fetched_at TEXT, ok INTEGER, error TEXT);
CREATE INDEX idx_images_det_mjd ON images(detector, mjd);
```

Bật `PRAGMA journal_mode=WAL` để backend đọc trong khi Khôi đang ghi.

### Nên biết

- **pyvo**, thư viện VO gốc mà astroquery dựa vào. Khi astroquery thiếu tham số nào đó thì dùng thẳng pyvo.
- **SIMBAD và bộ phân giải tên.** `SkyCoord.from_name("Barnard's Star")` trả về tọa độ nhưng **không kèm chuyển động riêng**. Endpoint `/api/resolve` nên ưu tiên bảng `targets` đã chuẩn bị sẵn cho 5 mục tiêu.
- **Tên file và OBSID.** Ví dụ `level2_2025W18_2B_0001_1D1_spx_l2b-v12-2025-164.fits`: tuần lập kế hoạch, lần xoay lớn, lần xoay nhỏ, detector, phiên bản pipeline, ngày xử lý.
- **Độ trễ dữ liệu.** SIA chậm hơn thư mục duyệt khoảng một ngày, và số ảnh tăng mỗi tuần. Manifest phải ghi ngày tải.

### Nâng cao

- Đọc file thẳng từ AWS qua cột `cloud_access` (bỏ qua máy chủ IRSA khi IRSA chậm).
- Tải thêm sản phẩm hiệu chuẩn Spectral WCS (CWAVE, CBAND) cho Nguyên.

### Giao cho ai

| Giao | Cho | Khi nào |
| --- | --- | --- |
| Fixture pack 5 mục tiêu | Hữu Hoàng, Nguyên, Đông | Sớm nhất có thể trong ngày thi; trước đó chỉ luyện script |
| Bảng `targets` có chuyển động riêng | Nguyên, Thạch | Cùng lúc |
| `api_samples/*.json` | Duy Hoàng, Thạch | Ngay sau khi Đông chốt contract |

### Bài luyện trước ngày 14

1. Chạy notebook "Introduction to Spectral Images" của IRSA từ đầu đến cuối trên máy mình.
2. Viết một truy vấn TAP trả về số ảnh theo từng detector cho R Draconis; ghi lại chính tả đúng của cột detector.
3. Mở một header IMAGE thật, tìm từ khóa ghi thời điểm chụp.
4. Tính vị trí Barnard's Star ngày 15/11/2026 từ số liệu Gaia, so với tọa độ J2000 trên Wikipedia: chênh lệch phải vào khoảng 4,6′.

## Hữu Hoàng – Xử lý ảnh

Hữu Hoàng biến cutout thô thành chuỗi khung blink sạch và ảnh hiệu. Chất lượng của đoạn demo mà giám khảo nhìn thấy phụ thuộc trực tiếp vào phần này. Nền AI giúp ở thao tác mảng và xử lý ảnh; cái mới cần học là **WCS**, vì ảnh thiên văn không được xử lý như ảnh chụp thường.

**Đầu vào:** các file cutout FITS của một detector, tọa độ mục tiêu theo từng ngày chụp (từ Khôi). **Đầu ra:** mảng ảnh đã căn trên cùng lưới, ảnh tham chiếu, ảnh hiệu, PNG đã kéo sáng theo một thang chung, siêu dữ liệu từng khung. Quy ước với Duy Hoàng: predicted\_px tính theo tọa độ PNG (gốc trên trái, đã lật), tức y\_png = height − 1 − y\_fits.

### Bắt buộc

**1. FITS bằng astropy.** `fits.open(path)` trả về danh sách HDU; truy cập bằng tên (`hdul["IMAGE"]`). Mảng FITS có trục `[y, x]` (hàng trước, cột sau), và gốc (0, 0) ở **góc dưới trái** khi hiển thị (`origin="lower"` trong matplotlib). Khi xuất PNG phải lật dọc (`np.flipud`), vì PNG có gốc ở góc trên trái.

**2. WCS.** WCS là công thức đổi pixel sang RA/Dec, lưu trong header. Các thao tác cần thành thạo:

```python
from astropy.wcs import WCS
from astropy.coordinates import SkyCoord
w = WCS(hdul["IMAGE"].header)            # WCS không gian (có méo SIP)
x, y = w.world_to_pixel(SkyCoord(ra, dec, unit="deg"))  # tọa độ → pixel (bắt đầu từ 0)
sky = w.pixel_to_world(x, y)              # pixel → tọa độ
from astropy.wcs.utils import proj_plane_pixel_scales
scale_arcsec = proj_plane_pixel_scales(w) * 3600  # khoảng 6,15″
```

Lưu ý: astropy đếm pixel từ 0, còn header FITS (`CRPIX`) đếm từ 1. Không tự cộng trừ 1 khi đã dùng hàm của astropy.

**3. Che pixel xấu bằng cờ.** Dùng bảng cờ trong cẩm nang. Pixel xấu thành `NaN`, và mọi phép tính sau dùng bản `nan` của numpy (`np.nanmedian`, `np.nanmean`). Không che cờ SOURCE.

**4. Trừ nền.** Trừ HDU ZODI, rồi trừ trung vị đã lọc ngoại lai: `mean, median, std = sigma_clipped_stats(img, sigma=3)`. Giá trị `std` chính là mức nhiễu nền, dùng cho bước kéo sáng và để Nguyên ước tính tỉ lệ tín hiệu trên nhiễu.

**5. Reproject về lưới chung.** Cutout mỗi lần chụp xoay một góc khác (kính quét theo mùa), nên không thể chồng pixel lên pixel. Tự dựng lưới đích cố định: tâm là vị trí mục tiêu, phép chiếu TAN, Bắc lên trên, Đông sang trái, 6,15″/pixel.

```python
import numpy as np
from astropy.wcs import WCS
from reproject import reproject_interp

def make_grid(ra, dec, size_px=39, scale_arcsec=6.15):   # 39 px ≈ 4′
    w = WCS(naxis=2)
    w.wcs.ctype = ["RA---TAN", "DEC--TAN"]
    w.wcs.crval = [ra, dec]
    w.wcs.crpix = [(size_px + 1) / 2, (size_px + 1) / 2]
    w.wcs.cdelt = [-scale_arcsec / 3600, scale_arcsec / 3600]   # RA âm: Đông sang trái
    return w, (size_px, size_px)

grid_wcs, shape = make_grid(ra_center, dec_center)
aligned, footprint = reproject_interp((img, src_wcs), grid_wcs, shape_out=shape)
aligned[footprint == 0] = np.nan                     # vùng ngoài cutout
```

Tâm lưới nên đặt ở **vị trí trung bình** của mục tiêu trong các ngày chụp, không phải vị trí tại một ngày. Như vậy vật chuyển động sẽ "đi ngang qua" tâm khung khi blink, nhìn rõ hơn.

**6. Kéo sáng chung.** Tính `vmin`, `vmax` một lần từ tất cả khung (ví dụ ZScale hoặc phân vị 0,5% và 99,5% của mọi pixel hợp lệ), rồi áp dụng cho từng khung với `AsinhStretch`. Asinh giữ được cả lõi sao sáng lẫn nền mờ trong một ảnh.

```python
from astropy.visualization import ImageNormalize, ZScaleInterval, AsinhStretch
from PIL import Image
all_pix = np.concatenate([f[np.isfinite(f)] for f in frames])
norm = ImageNormalize(all_pix, interval=ZScaleInterval(), stretch=AsinhStretch())
def to_png(frame, path):
    v = np.asarray(norm(np.nan_to_num(frame, nan=norm.vmin)))   # NaN vẽ thành màu nền tối
    Image.fromarray((np.clip(np.flipud(v), 0, 1) * 255).astype(np.uint8)).save(path)
```

**7. Ảnh tham chiếu và ảnh hiệu.** Ảnh tham chiếu = `np.nanmedian(frames, axis=0)`. Ảnh hiệu = khung − tham chiếu, hiển thị bằng thang màu đối xứng quanh 0 (đỏ dương, xanh âm), giới hạn ±5 lần `std` nền. Vật chuyển động hiện thành cặp đỏ – xanh; vật biến quang thành một đốm một màu.

Với vật chuyển động rất nhanh như Barnard's Star, trung vị không xóa hết nó nếu nó nằm gần một chỗ trong hơn nửa số khung. Khi đó dùng "tham chiếu trừ mục tiêu": che một vòng tròn nhỏ quanh vị trí dự đoán ở mỗi khung trước khi lấy trung vị.

### Nên biết

- **Khác biệt PSF giữa các khung.** Sao trên mỗi khung có độ nhòe hơi khác (header `PSF_FWHM`). Trừ thẳng hai ảnh khác độ nhòe sẽ để lại vành dương âm quanh mọi ngôi sao. Cách đơn giản: làm nhòe tất cả khung bằng `astropy.convolution.Gaussian2DKernel` về cùng độ nhòe của khung tệ nhất.
- **Nội suy và NaN.** `reproject_interp` lan NaN ra xung quanh; vài pixel NaN gần mục tiêu có thể làm thủng ảnh. Ghi tỉ lệ pixel xấu vào `bad_pixel_frac` để frontend có thể ẩn khung quá tệ.
- **Giả ảnh của SPHEREx:** bóng ma từ sao sáng, ảnh âm lệch khoảng 32 hàng do crosstalk, vệt vệ tinh, điện tích tồn dư (cờ PERSIST). Biết nhận ra để không báo nhầm.
- **Hiệu năng.** Lưới đích chỉ 39 × 39 pixel nên xử lý rất nhanh. Cutout phải lớn hơn lưới khoảng 1,5 lần (0,1° ≈ 58 pixel) để khi xoay ảnh vẫn phủ kín lưới; phần chậm là tải file. Lưu kết quả đã xử lý (`.npy` hoặc PNG) để Đông cache.

### Nâng cao

- `reproject_exact` (bảo toàn thông lượng) cho ảnh mà Nguyên dùng để đo, `reproject_interp` cho ảnh chỉ để xem.
- Ảnh ba màu giả (D1, D3, D6 vào ba kênh R, G, B) bằng `astropy.visualization.make_lupton_rgb`, rất hiệu quả cho slide với WISE 0855: nó hiện một màu rất khác với các sao xung quanh.
- Phát hiện tự động đốm trên ảnh hiệu bằng `photutils.detection.DAOStarFinder`, ngưỡng 5 σ.

### Giao cho ai

| Giao | Cho |
| --- | --- |
| Hàm `build_frames(cutouts, target) → frames, ref, diffs, norm, grid_wcs` | Đông (gắn vào route), Nguyên (đo trên ảnh đã căn) |
| PNG khung, PNG ảnh hiệu, siêu dữ liệu từng khung | Duy Hoàng qua API |
| Ảnh ba màu, ảnh so sánh D1 và D6 | Thạch (slide) |

### Bài luyện trước ngày 14

1. Lấy 2 cutout bất kỳ của cùng một vùng (cùng detector), reproject về lưới chung, kiểm tra bằng mắt rằng các sao trùng nhau.
2. Xuất hai PNG: một PNG với thang sáng riêng, một PNG với thang chung; so sánh để thấy vì sao phải dùng thang chung.
3. Kiểm tra hướng: đặt PNG cạnh vùng trời tương ứng trên Aladin Lite. Nếu lệch gương thì đang sai `flipud` hoặc dấu `cdelt`.
4. Tạo một ảnh hiệu từ hai khung và đếm có bao nhiêu "đốm" do khác độ nhòe gây ra.

## Nguyên – Khoa học, phổ, đường cong ánh sáng, kiểm chứng

Nguyên biến ảnh thành con số có sai số, và là người nói "cái này đúng" hay "cái này sai" về khoa học. Tiêu chí Validity gần như nằm trọn ở phần này. Nền khoa học máy tính giúp ở thống kê và khớp mô hình; cái mới cần học là quang trắc và hiểu biết về từng loại sao.

**Đầu vào:** cutout gốc và vị trí dự đoán từng khung (từ Khôi), mức nhiễu nền (từ Hữu Hoàng). **Đầu ra:** bảng photometry, bảng astrometry, kết luận ngắn cho từng mục tiêu, nội dung khoa học cho slide.

### Bắt buộc

**1. Quang trắc khẩu trên cutout gốc.** Đo trên cutout chưa reproject, dùng WCS riêng của cutout đó để đổi vị trí dự đoán ra pixel. Reproject nội suy pixel, nên làm thay đổi nhẹ thông lượng và làm sai sai số.

```python
import numpy as np
from photutils.aperture import CircularAperture, CircularAnnulus, ApertureStats, aperture_photometry

OMEGA_SR = (6.15 / 206265) ** 2      # góc khối 1 pixel, khoảng 8,89e-10 sr
TO_MJY = 1e6 * OMEGA_SR * 1e3         # MJy/sr × Ω → Jy → mJy, khoảng 0,889

def measure(img, var, x, y, r=1.5, r_in=4, r_out=7):
    ap = CircularAperture((x, y), r=r)
    ann = CircularAnnulus((x, y), r_in=r_in, r_out=r_out)
    bkg = ApertureStats(img, ann).median                 # nền trên mỗi pixel
    t = aperture_photometry(img, ap, error=np.sqrt(var))
    flux = (t["aperture_sum"][0] - bkg * ap.area) * TO_MJY
    err = t["aperture_sum_err"][0] * TO_MJY
    return flux, err
```

Bán kính tính bằng pixel. Chọn quanh 1 – 1,5 lần `PSF_FWHM` (đổi FWHM sang pixel trước). Khẩu nhỏ bị hụt một phần ánh sáng của sao; điều này không sao khi so các khung với nhau, miễn là mọi khung dùng cùng bán kính. Muốn ra thông lượng tuyệt đối thì cần hiệu chỉnh khẩu từ PSF (nâng cao).

Nếu bản photutils cài được khác với mẫu, kiểm tra tên cột bằng `t.colnames`.

**2. Sai số và tỉ lệ tín hiệu trên nhiễu (SNR).** Sai số lấy từ HDU VARIANCE: sai số 1 pixel = căn bậc hai phương sai; sai số tổng = căn của tổng phương sai các pixel trong khẩu. SNR = thông lượng / sai số. Quy ước của team: SNR < 3 thì ghi là "không phát hiện" và vẽ giới hạn trên, không vẽ điểm đo. Điều này quan trọng với WISE 0855 ở D1 – D3.

**3. Gắn bước sóng cho từng lần đo.** Bước sóng của một lần đo là bước sóng tại đúng pixel ngôi sao, tính bằng WCS phổ:

```python
from astropy.wcs import WCS
sw = WCS(hdul["IMAGE"].header, fobj=hdul, key="W")
sw.sip = None
wl, bw = sw.pixel_to_world(x, y)        # µm: bước sóng trung tâm và độ rộng dải
```

**4. Kiểm định biến quang bằng chi bình phương.** Câu hỏi: các lần đo (ở cùng bước sóng) có khớp với một độ sáng không đổi hay không?

```latex
\bar F = \frac{\sum F_i/\sigma_i^2}{\sum 1/\sigma_i^2}, \qquad \chi^2_\nu = \frac{1}{N-1}\sum_{i=1}^{N} \left(\frac{F_i - \bar F}{\sigma_i}\right)^2
```

Nếu χ²ν gần 1, số liệu khớp với sao không đổi. Nếu lớn hơn nhiều (ví dụ trên 5) thì có dấu hiệu biến quang, hoặc sai số đang bị ước thấp. Cách phân biệt hai trường hợp: tính cùng chỉ số này cho 2 – 3 sao đối chứng cạnh mục tiêu. Sao đối chứng có χ²ν gần 1 còn mục tiêu thì cao, đó là bằng chứng tốt. Nếu cả hai đều cao, hệ số nâng sai số = căn bậc hai χ²ν của sao đối chứng.

**5. Ghép phổ và đường cong ánh sáng từ cùng một bảng.** Mỗi lần đo là một dòng (mjd, bước sóng, thông lượng, sai số, detector, lượt khảo sát).

- **Phổ:** nhóm theo lượt khảo sát, vẽ thông lượng theo bước sóng. Muốn mượt hơn thì gộp các điểm trong mỗi khoảng bước sóng bằng trung bình có trọng số 1/σ².
- **Đường cong ánh sáng:** chỉ lấy các điểm có bước sóng cách nhau dưới một độ rộng dải. Nếu quá ít điểm, chia thông lượng cho phổ trung bình của chính sao đó tại bước sóng tương ứng, rồi vẽ tỉ số này theo thời gian. Một sao không đổi sẽ cho tỉ số quanh 1.

**6. Đo vị trí và khớp chuyển động riêng.** Đo tâm sáng bằng `photutils.centroids.centroid_2dg` trong một ô nhỏ quanh vị trí dự đoán, đổi ra RA/Dec bằng WCS của cutout. Sau đó khớp đường thẳng theo thời gian:

```python
t_yr = (mjd - mjd.mean()) / 365.25
dx = (ra - ra.mean()) * np.cos(np.radians(dec.mean())) * 3.6e6   # mas, hướng Đông
dy = (dec - dec.mean()) * 3.6e6                                   # mas, hướng Bắc
pmra_fit, _ = np.polyfit(t_yr, dx, 1, w=1/sig_mas)
pmdec_fit, _ = np.polyfit(t_yr, dy, 1, w=1/sig_mas)
```

So `pmra_fit`, `pmdec_fit` với số của Gaia. Khớp được Barnard's Star vào khoảng 10 400 mas/năm tổng là một kết quả rất mạnh cho slide. Thị sai (dưới 0,6″) nhỏ hơn nhiều so với chuyển động riêng nên có thể bỏ qua ở mức này. Độ chính xác tâm sáng phụ thuộc SNR; dùng độ lệch của sao đối chứng (vốn đứng yên) để ước tính `sig_mas` thực tế.

**7. Hiểu từng loại sao để biết kết quả "trông đúng" ra sao.**

| Loại | Mục tiêu | Phổ ở 0,75 – 5 µm thường trông thế nào |
| --- | --- | --- |
| Sao lùn đỏ M | Barnard's Star | Sáng nhất quanh 1 µm rồi giảm dần về phía dài; có các dải hấp thụ hơi nước |
| Sao lùn nâu T | Epsilon Indi B | Các "lõm" mê-tan sâu quanh 1,6 – 1,7, 2,2 và 3,3 µm; có cửa sáng quanh 4 µm |
| Sao lùn nâu Y | WISE 0855 | Gần như không có gì dưới 2 µm; ánh sáng dồn về 4 – 5 µm |
| Sao T Tauri | RW Aurigae | Dư hồng ngoại do đĩa bụi nóng: phổ không tụt nhanh về phía bước sóng dài như sao thường |
| Sao Mira | R Draconis | Rất sáng, dải hấp thụ hơi nước mạnh; độ sáng đổi theo chu kỳ 245,6 ngày |

Bảng này là mô tả định tính để kiểm tra hợp lý, không phải ngưỡng định lượng. Nếu phổ đo được lệch hẳn khỏi mô tả, hãy nghi pipeline trước khi nghi ngôi sao.

### Nên biết

- **Gấp pha** cho R Draconis: pha = phần lẻ của (MJD − MJD₀) / 245,6. Vẽ thông lượng theo pha, lặp lại hai chu kỳ trên trục (pha 0 – 2) để mắt nhìn dễ hơn.
- **Lomb-Scargle** (`astropy.timeseries.LombScargle(t, y, dy).autopower()`) tìm chu kỳ khi không biết trước. Với vài chục điểm lấy mẫu theo lượt 6 tháng, kết quả dễ bị chu kỳ giả (alias). Chỉ nói "tìm lại được chu kỳ đã biết", không nói "phát hiện chu kỳ mới".
- **Pha trộn sao** với pixel 6,15″: một sao hàng xóm trong khẩu làm tăng thông lượng và kéo tâm sáng. Với vật chuyển động, sao hàng xóm có thể lọt vào khẩu ở một số khung rồi ra khỏi ở khung khác, tạo biến quang giả. Kiểm tra bằng Gaia.
- **Bão hòa:** khung có cờ OVERFLOW trong khẩu thì loại khỏi photometry (vẫn có thể dùng cho vị trí).

### Nâng cao

- Quang trắc PSF bằng ePSF của IRSA (`photutils.psf`), cho thông lượng tuyệt đối và xử lý được sao chồng nhau.
- So phổ đo được với phổ từ tài liệu hoặc với cấp sao 2MASS và WISE có sẵn để kiểm tra hiệu chuẩn.

### Giao cho ai

| Giao | Cho |
| --- | --- |
| Hàm `photometry(cutouts, positions) → bảng` và `astrometry(...) → bảng + pm khớp được` | Đông (route), Thạch (biểu đồ) |
| Một đoạn kết luận 2 – 3 câu tiếng Anh cho mỗi mục tiêu | Thạch (slide, giao diện) |
| Danh sách các câu "không được nói" (những khẳng định quá mức) | Cả team |

### Bài luyện trước ngày 14

1. Tạo dữ liệu giả: 20 lần đo của một sao không đổi, sai số 5%. Tính χ²ν, kiểm tra nó quanh 1. Sau đó cộng một sóng sin biên độ 20% và xem χ²ν tăng thế nào.
2. Với cùng dữ liệu giả có chu kỳ 245,6 ngày nhưng chỉ lấy mẫu mỗi 183 ngày, chạy Lomb-Scargle và quan sát chu kỳ giả.
3. Chạy quang trắc khẩu trên một cutout thật; kiểm tra thông lượng thay đổi thế nào khi đổi bán kính từ 1 đến 3 pixel.
4. Viết sẵn 5 đoạn mô tả ngắn bằng tiếng Anh cho 5 mục tiêu (loại sao, khoảng cách, vì sao thú vị), có nguồn.

## Đông – Backend API, cache, deploy backend

Đông giữ lớp nối: gói các hàm Python của Khôi, Hữu Hoàng, Nguyên thành API ổn định, nhanh, không sập khi IRSA chậm. Nền backend sẵn có; phần cần học thêm là đặc thù của tác vụ khoa học: tính toán nặng, chặn luồng, tải file lớn từ bên ngoài.

**Đầu vào:** các hàm Python thuần của ba bạn kia. **Đầu ra:** API chạy được công khai, tài liệu OpenAPI tại `/docs`, chế độ chạy từ fixture.

### Bắt buộc

**1. FastAPI và code chặn luồng.** astropy, reproject, photutils là code đồng bộ và tốn CPU. Quy tắc: route gọi chúng khai báo bằng `def` thường (FastAPI tự chạy trong threadpool), hoặc bọc bằng `await run_in_threadpool(...)`. Gọi trực tiếp trong `async def` sẽ làm cả server đứng im trong lúc tính.

```python
from fastapi import FastAPI, Query, HTTPException, Response
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="SPHEREx Sky Viewer API")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["GET"])

@app.get("/api/frames", response_model=FramesOut)
def frames(ra: float = Query(..., ge=0, lt=360), dec: float = Query(..., ge=-90, le=90),
           detector: int = Query(6, ge=1, le=6), size: float = Query(0.1, gt=0, le=0.2)):
    key = ("frames", round(ra, 5), round(dec, 5), detector, size)
    if key in cache:
        return cache[key]
    try:
        result = build_frames_for(ra, dec, detector, size)   # hàm của Khôi + Hữu Hoàng
    except IrsaUnavailable:
        raise HTTPException(502, "IRSA đang không phản hồi, thử lại sau")
    if not result.frames:
        raise HTTPException(404, "Không có ảnh SPHEREx phủ vị trí này")
    cache.set(key, result, expire=7 * 24 * 3600)
    return result
```

**2. Pydantic model = hợp đồng.** Viết model cho mọi response theo phần Hợp đồng chung. FastAPI sinh OpenAPI từ đó; Duy Hoàng sinh kiểu TypeScript từ `/openapi.json`, nên khi contract đổi thì frontend báo lỗi ngay lúc build.

**3. Cache hai tầng bằng diskcache.** Tầng 1: file cutout thô theo khóa `(obs_id, detector, ra, dec, size)`, giữ lâu vì ảnh cũ không đổi. Tầng 2: kết quả đã xử lý (JSON, PNG) theo khóa request. `Cache("./cache", size_limit=5 * 2**30)` giới hạn 5 GB. diskcache an toàn khi nhiều luồng cùng dùng.

**4. Chế độ fixture.** Biến môi trường `DATA_MODE=live|fixture`. Ở chế độ fixture, mọi hàm tải dữ liệu đọc từ thư mục `fixtures/` thay vì gọi IRSA. Demo trước giám khảo luôn chạy được dù mạng hỏng. `/api/health` trả về chế độ hiện tại.

**5. Giới hạn tải song song và thời gian chờ.** Dùng một `ThreadPoolExecutor(max_workers=8)` chung cho toàn app để không dội quá nhiều request vào IRSA khi nhiều người cùng dùng. Mỗi lần tải có timeout (120 giây như notebook IRSA) và thử lại tối đa 3 lần. Đặt giới hạn số khung mỗi request (ví dụ 60) để request đầu tiên không chạy quá lâu.

**6. Trả ảnh PNG.** `Response(content=png_bytes, media_type="image/png", headers={"Cache-Control": "public, max-age=86400"})`. PNG tính một lần khi xử lý chuỗi rồi lưu cache; route PNG chỉ đọc ra, không tính lại.

### Nên biết

- **Request chạy lâu.** Với tọa độ mới, lần đầu có thể mất cả phút để tải cutout. Phương án đơn giản: làm nóng cache cho 5 mục tiêu trước giờ demo. Phương án tốt hơn: trả `202` kèm `job_id`, frontend hỏi lại `/api/jobs/{id}` mỗi 2 giây, và hiển thị tiến độ "đã tải 12/40 khung".
- **Kiểm thử bằng pytest + `TestClient`** ở chế độ fixture. Mỗi endpoint có ít nhất một test trường hợp đúng và một test lỗi (tọa độ sai, không có ảnh).
- **Deploy.** Đóng gói Docker (ảnh nền Python 3.11 hoặc 3.12, cài astropy, reproject, photutils, astroquery). Các dịch vụ như Render, Railway, Fly.io chạy được container; cần kiểm tra gói miễn phí có đĩa lưu lâu dài cho cache không, và có bị "ngủ" khi không dùng không. Nếu không có đĩa lưu lâu, đóng fixture và cache nóng vào chính ảnh Docker.
- **Bộ nhớ.** Mỗi file SPHEREx đầy đủ khoảng 70 MB; luôn dùng cutout và đóng file ngay sau khi đọc (`with fits.open(...)`).

### Nâng cao

- Gửi tiến độ bằng Server-Sent Events thay cho hỏi lại định kỳ.
- Đọc dữ liệu từ AWS (`cloud_access`) khi backend được deploy trên AWS cùng vùng với dữ liệu.

### Giao cho ai

| Giao | Cho | Khi nào |
| --- | --- | --- |
| Pydantic model + OpenAPI cho mọi endpoint | Duy Hoàng, Thạch | Giờ đầu tiên ngày thi |
| API chạy chế độ fixture | Duy Hoàng | Trước mốc giờ 9 |
| URL backend công khai | Cả team | Trước mốc giờ 24 |

### Bài luyện trước ngày 14

1. Viết một app FastAPI nhỏ có một route `def` gọi `time.sleep(5)` và một route `async def` gọi `time.sleep(5)`. Gửi 5 request cùng lúc vào mỗi route để thấy khác biệt.
2. Viết route nhận ra, dec, tải một cutout SPHEREx thật và trả về PNG đen trắng. Đo thời gian lần đầu và lần hai (có cache).
3. Deploy app đó lên một dịch vụ miễn phí, ghi lại thời gian khởi động lạnh và dung lượng ảnh Docker.

## Duy Hoàng – Frontend viewer, blink, kiểm thử, CI, deploy

Duy Hoàng làm trái tim của sản phẩm: trình xem blink. Đồng thời giữ cho cả hệ thống luôn chạy được: test, CI, link công khai. Nền fullstack sẵn có; phần mới là hiển thị ảnh khoa học đúng (pixel to, tọa độ lật) và hoạt ảnh mượt.

**Đầu vào:** JSON `/api/frames` và các PNG, hoặc file mẫu trong `api_samples/`. **Đầu ra:** component viewer, bộ test, pipeline CI, URL frontend công khai.

### Bắt buộc

**1. Tải trước toàn bộ khung rồi mới phát.** Blink chỉ có ý nghĩa khi đổi khung tức thì. Nếu khung chưa tải xong, ảnh nhấp nháy và người xem tưởng là thay đổi thật.

```ts
async function preload(urls: string[], onProgress: (n: number) => void) {
  let done = 0;
  return Promise.all(urls.map(async (u) => {
    const img = new Image();
    img.src = u;
    await img.decode();          // chắc chắn đã giải mã xong
    onProgress(++done);
    return img;
  }));
}
```

**2. Vẽ bằng canvas, giữ pixel vuông.** Ảnh chỉ khoảng 39 × 39 pixel, phóng lên khoảng 10 lần. Tắt làm mịn (`ctx.imageSmoothingEnabled = false`, hoặc CSS `image-rendering: pixelated`) để thấy đúng từng pixel SPHEREx. Làm mịn sẽ tạo cảm giác ảnh nét hơn thực tế, không trung thực về khoa học.

**3. Vòng lặp phát.** Dùng `requestAnimationFrame` và tính thời gian tích lũy, không dùng `setInterval` trần (bị lệch khi tab bận). Chỉ số khung hiện tại nằm trong một reducer thuần (`next`, `prev`, `goto`, `toggle`) để test dễ. Nhớ hủy vòng lặp trong hàm dọn của `useEffect`.

**4. Điều khiển tối thiểu.** Phát/dừng (phím cách), lùi/tới từng khung (mũi tên trái/phải), thanh trượt chọn khung, chọn tốc độ (1 – 10 khung/giây), chuyển "Ảnh gốc / Ảnh hiệu", chọn detector. Mỗi khung hiển thị ngày giờ UTC, bước sóng, detector.

**5. Dấu thập vị trí dự đoán và bẫy lật trục.** FITS có gốc ở góc dưới trái, PNG và canvas có gốc ở góc trên trái. Cần thống nhất với Hữu Hoàng: `predicted_px` trong API tính theo tọa độ PNG (gốc trên trái, đã lật). Khi đó frontend chỉ nhân với hệ số phóng: `cx = (x + 0.5) * scale`, `cy = (y + 0.5) * scale` (cộng 0,5 vì tâm pixel nằm giữa ô). Kiểm tra bằng mắt: dấu thập phải nằm trên ngôi sao.

**6. Mock API bằng MSW.** Dùng Mock Service Worker trả về các file trong `api_samples/`. Frontend làm xong mà không cần backend, và cùng bộ mock dùng lại cho test. Sinh kiểu TypeScript từ OpenAPI của Đông bằng `openapi-typescript` để hai bên không lệch tên trường.

**7. Kiểm thử.**

| Lớp | Công cụ | Kiểm tra gì |
| --- | --- | --- |
| Đơn vị | Vitest | Reducer blink (quấn vòng khung cuối → khung đầu), hàm đổi giờ – phút – giây sang độ, định dạng ngày |
| Component | Vitest + React Testing Library + MSW | Viewer hiển thị đúng số khung, phím cách đổi trạng thái, lỗi 404 hiện thông báo dễ hiểu |
| Đầu cuối | Playwright | Nhập tọa độ → thấy khung → bấm phát → khung đổi; chạy với backend ở chế độ fixture |
| Khói (smoke) | Script gọi `/api/health` và 5 mục tiêu | Chạy trước mỗi lần demo |

**8. CI và deploy.** GitHub Actions chạy lint, kiểm tra kiểu, Vitest, build trên mỗi lần push. Frontend là trang tĩnh sau khi build, deploy lên Vercel, Netlify hoặc GitHub Pages. Địa chỉ backend đọc từ biến `VITE_API_BASE`. Kiểm tra CORS ngay sau lần deploy đầu tiên.

### Nên biết

- **Giải thích blink cho người lạ.** Chèn một dòng hướng dẫn ngắn trên viewer: "Watch the crosshair: a moving star jumps between frames."
- **Hiệu năng.** 60 PNG nhỏ chỉ vài trăm KB, nhưng nên bật cache trình duyệt (backend đã gửi `Cache-Control`).
- **Trạng thái chờ lâu.** Nếu Đông làm cơ chế job, hiển thị tiến độ thay vì biểu tượng xoay vô hạn.
- **Truy cập:** nút có nhãn, điều khiển được bằng bàn phím, chữ đủ tương phản trên nền tối.

### Nâng cao

- Chế độ "so sánh hai khung": thanh gạt dọc giữa khung đầu và khung cuối.
- Xuất chuỗi blink thành GIF hoặc video ngắn để dùng cho video nộp bài 30 giây.

### Giao cho ai

| Giao | Cho |
| --- | --- |
| Component `<BlinkViewer frames=… />` độc lập | Thạch (ghép vào trang) |
| Workflow CI, script smoke test | Cả team |
| URL frontend công khai | Thạch (điền vào bài nộp) |

### Bài luyện trước ngày 14

1. Lấy 10 PNG bất kỳ (ví dụ các khung xuất từ bài luyện của Hữu Hoàng, hoặc ảnh tự vẽ 39 × 39 có một chấm di chuyển), dựng một trang blink có đủ điều khiển.
2. Vẽ dấu thập tại một pixel cho trước, đổi hệ số phóng và kiểm tra dấu thập vẫn nằm đúng tâm pixel.
3. Viết một test Playwright cho trang đó và chạy trong GitHub Actions.
4. Deploy trang lên Vercel hoặc Netlify, gọi thử một API ở domain khác để gặp và xử lý lỗi CORS một lần.

## Thạch – UI/UX, Aladin Lite + Gaia, biểu đồ, slide, video, điều phối

Thạch quyết định sản phẩm trông và được kể lại như thế nào: trang chính, bản đồ bầu trời, biểu đồ, slide, video, và giữ nhịp cho cả team. Hai tiêu chí Presentation và Influence phụ thuộc nhiều nhất vào phần này.

**Đầu vào:** component blink (Duy Hoàng), bảng photometry và astrometry (Nguyên), ảnh minh họa (Hữu Hoàng). **Đầu ra:** trang web hoàn chỉnh, 7 slide hoặc video 30 giây, bài nộp tiếng Anh.

### Bắt buộc

**1. Luồng người dùng một màn hình.** Người lạ phải thấy blink trong dưới 10 giây. Bố cục đề xuất: trên cùng là ô nhập và 5 nút mục tiêu mẫu; giữa là viewer blink (lớn nhất) cạnh bản đồ Aladin; dưới là hai biểu đồ và một đoạn giải thích của Nguyên. Nút mục tiêu mẫu là lối vào chính của giám khảo, vì họ không thuộc tọa độ.

**2. Ô nhập tọa độ chấp nhận nhiều dạng.** Các dạng phải nhận: `133.7951 -7.2451` (độ), `08h55m10.831s -07d14m42.53s`, `08:55:10.83 -07:14:42.5`, và tên sao (gọi `/api/resolve`). Bẫy: trong dạng dấu hai chấm, số đầu của RA là **giờ** (nhân 15), còn số đầu của Dec là **độ**. Dec âm như `-00:30:00` phải giữ dấu trừ dù phần độ bằng 0. Luôn hiển thị lại tọa độ đã hiểu để người dùng tự kiểm tra.

**3. Aladin Lite v3.** Bản đồ bầu trời tương tác của CDS Strasbourg, cho người xem biết mục tiêu nằm đâu và xung quanh có gì. Cài bằng `npm i aladin-lite` hoặc tải script từ CDS (dùng URL có số phiên bản cố định, không dùng `latest`).

```js
import A from "aladin-lite";
A.init.then(() => {
  const aladin = A.aladin("#aladin", { survey: "P/2MASS/color", fov: 0.1, target: "133.795 -7.245" });
  const gaia = A.catalogFromVizieR("I/355/gaiadr3", "133.795 -7.245", 0.05, { onClick: "showPopup" });
  aladin.addCatalog(gaia);
  aladin.gotoRaDec(269.4521, 4.6934);   // đổi mục tiêu: RA, Dec bằng độ
});
```

`I/355/gaiadr3` là mã catalog Gaia DR3 trên VizieR. Survey `P/2MASS/color` là ảnh hồng ngoại gần, gần với cách SPHEREx nhìn hơn ảnh quang học DSS; kiểm tra tên survey trong danh sách HiPS của Aladin trước khi dùng. Gaia là vị trí năm 2016, nên với Barnard's Star điểm Gaia lệch khỏi vị trí trong ảnh SPHEREx 2025 – 2026 khoảng 1,7 – 1,9′ (10 năm × 10,39″/năm). Đây là một cách minh họa chuyển động rất trực quan.

**4. Biểu đồ khoa học với Plotly.** Chọn Plotly vì có sẵn thanh sai số (Chart.js cần plugin riêng).

```js
Plotly.newPlot("lc", [{
  x: pts.map(p => p.mjd), y: pts.map(p => p.flux_mjy), mode: "markers", type: "scatter",
  error_y: { type: "data", array: pts.map(p => p.err_mjy), visible: true },
  marker: { color: pts.map(p => p.wavelength_um), colorscale: "Viridis", showscale: true,
            colorbar: { title: "λ (µm)" } },
}], { xaxis: { title: "MJD" }, yaxis: { title: "Flux (mJy)" } });
```

Quy tắc biểu đồ khoa học: mọi trục có đơn vị; mọi điểm có thanh sai số; điểm "không phát hiện" vẽ bằng mũi tên giới hạn trên; nếu dùng cấp sao thì đảo trục (`autorange: "reversed"`); tô màu theo bước sóng để người xem thấy hiệu ứng LVF; biểu đồ chuyển động vẽ vị trí đo được chồng lên đường dự đoán từ Gaia.

**5. Màu và giao diện tối.** Giao diện thiên văn quen dùng nền tối để ảnh nổi bật. Ảnh gốc dùng thang xám; ảnh hiệu dùng thang phân kỳ (đỏ – trắng – xanh) với 0 ở giữa; biểu đồ dùng thang tuần tự đều về cảm nhận (Viridis), an toàn với người mù màu. Không dùng thang cầu vồng (jet) vì nó tạo ranh giới giả.

**6. Kể chuyện cho giám khảo.** Cấu trúc 7 slide đề xuất:

1. Vấn đề: dữ liệu SPHEREx rất giàu nhưng khó dùng với người không chuyên.
2. Giải pháp: một ảnh chụp viewer, một câu mô tả.
3. Cách hoạt động: sơ đồ IRSA → cutout → căn ảnh → blink và đo đạc.
4. Kết quả chuyển động: quỹ đạo Barnard's Star đo được so với Gaia.
5. Kết quả biến quang: R Draconis hoặc RW Aurigae, kèm sao đối chứng.
6. Tính đúng đắn và giới hạn: hiệu ứng LVF, cách team kiểm chứng, WISE 0855 chỉ hiện ở D5 – D6.
7. Tác động và bước tiếp theo, tên team.

Nếu chọn video 30 giây: 5 giây vấn đề, 15 giây quay màn hình blink Barnard's Star, 10 giây kết quả và link.

**7. Yêu cầu nộp bài (theo hướng dẫn mùa trước, kiểm tra lại khi bản 2026 ra).** Viết bằng tiếng Anh. Demo là 7 slide hoặc video tối đa 30 giây. Link dự án công khai. Liệt kê mọi code, công cụ, dữ liệu và AI đã dùng. Tích xác nhận tác phẩm gốc và bấm "Submit for Judging" trước 23:59 Chủ nhật.

**8. Điều phối.** Giữ ba nhịp: standup ngắn đầu mỗi mốc, luật "kẹt 30 phút thì báo", và các cổng kiểm tra ở giờ 9, 15, 24, 30. Ở mỗi cổng, Thạch quyết định cắt tính năng nào để giữ phần lõi (blink cho 5 mục tiêu) chạy được.

### Nên biết

- **Figma hoặc Excalidraw** để chốt wireframe trước ngày 14; chỉ cần một màn hình.
- **Ngôn ngữ cho người không chuyên:** "moves across the sky" thay cho "proper motion" ở tiêu đề; thuật ngữ chuyên môn để trong chú thích.
- **Những câu không được nói:** "phát hiện vật thể mới", "đo chính xác hơn Gaia", hay bất cứ kết luận nào Nguyên chưa xác nhận.

### Nâng cao

- Chồng PNG blink lên Aladin đúng vị trí (Aladin v3 có `A.image` và `displayJPG`, cần thông tin WCS; kiểm tra tài liệu API trước khi hứa).
- Chia sẻ trạng thái qua URL (`?ra=&dec=&det=`) để giám khảo mở lại đúng màn hình.

### Giao cho ai

| Giao | Cho |
| --- | --- |
| Wireframe chốt, danh sách thành phần giao diện | Duy Hoàng |
| Slide, video, bài nộp | Ban giám khảo |
| Quyết định cắt hoặc giữ tính năng tại mỗi cổng | Cả team |

### Bài luyện trước ngày 14

1. Dựng một trang HTML có Aladin Lite, nhập tọa độ Barnard's Star, bật lớp Gaia DR3, quan sát điểm Gaia lệch khỏi ngôi sao trên ảnh 2MASS (2MASS chụp khoảng năm 1997 – 2001).
2. Vẽ bằng Plotly một đường cong ánh sáng giả có thanh sai số và tô màu theo bước sóng.
3. Viết hàm phân tích tọa độ và thử với 10 chuỗi, trong đó có `-00:30:00` và cả 5 mục tiêu.
4. Làm bản nháp cấu trúc 7 slide bằng tiếng Anh với ảnh tạm, để ngày thi chỉ còn thay ảnh và số thật. Đây là bài luyện cấu trúc, không phải sản phẩm nộp.

## Nguồn tham khảo

| Nguồn | Dành cho | Dùng để |
| --- | --- | --- |
| [Cẩm nang kiến thức cho Leader](https://claude.ai/artifact/XmbmLmzuSfHgu5XfEUkUXm) | Cả team | Nền thiên văn, cấu trúc dữ liệu, bẫy thường gặp |
| [SPHEREx Data Products](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-products) | Khôi, Hữu Hoàng, Nguyên | 6 HDU, dải sóng, sản phẩm hiệu chuẩn |
| [SPHEREx Data Access](https://caltech-ipac.github.io/spherex-archive-documentation/spherex-data-access) | Khôi, Đông | SIA2, bộ dữ liệu, độ trễ |
| [Notebook: Introduction to Spectral Images](https://caltech-ipac.github.io/irsa-tutorials/spherex-intro) | Khôi, Hữu Hoàng, Nguyên | Truy vấn, đọc file, WCS phổ |
| [Notebook: Spectral Image Cutouts](https://caltech-ipac.github.io/irsa-tutorials/spherex-cutouts) | Khôi, Đông | TAP, cutout, tải song song |
| [Notebook: PSF in Spectral Image Cutouts](https://caltech-ipac.github.io/irsa-tutorials/spherex-psf/) | Nguyên | PSF, quang trắc nâng cao |
| [SPHEREx Explanatory Supplement](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/SPHEREx_Expsupp_QR.pdf) | Hữu Hoàng, Nguyên | Cờ, giả ảnh, cách quét |
| [SPHEREx Cutout Capabilities](https://irsa.ipac.caltech.edu/data/SPHEREx/docs/cutout_tool.html) | Khôi | Cú pháp cutout |
| [Gaia ADQL examples](https://gea.esac.esa.int/tap-server/tap/examples) | Khôi | Truy vấn Gaia DR3 |
| [reproject](https://reproject.readthedocs.io/) | Hữu Hoàng | Căn ảnh theo WCS |
| [Aladin Lite v3](https://cds-astro.github.io/aladin-lite) và [API reference](https://aladin.cds.unistra.fr/AladinLite/doc/API) | Thạch | Bản đồ bầu trời, lớp catalog |
| [Space Apps Judging & Awards Guide](https://spaceappschallenge.org/resources/judging-awards-guide) | Thạch | 5 tiêu chí chấm |

Tài liệu chính thức của các thư viện dùng trong code mẫu (astropy, photutils, astroquery, FastAPI, diskcache, Vitest, Playwright, Plotly) không được mở lại khi soạn tài liệu này. Tên hàm và tham số có thể khác giữa các phiên bản, nên ai phụ trách thư viện nào thì kiểm tra lại trên tài liệu của phiên bản mình cài.
