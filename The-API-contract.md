# 📜 Hợp đồng chung & API

> **Phiên bản:** `0.1` · **Chốt cho MVP fixture ngày 13/11/2026** · **Chủ sở hữu:** Đông
> Bản chốt đối chiếu với [OpenAPI của commit `e8a3251` trên main](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/blob/e8a32516e18e2e8508146f7ad4118d2d15024661/shared/api-contract/openapi.yaml). Backend đang dùng `app.main:app`. Phạm vi đã chốt là giao diện E1–E7. Kết quả nghiệm thu trên FITS thật được theo dõi trong [QA matrix](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/blob/integration/mvp-12-11/docs/QA-matrix.md).
> Trang này là **luật chung** giữa các bên. Bên làm ra dữ liệu phải trả **đúng** hình dạng ở đây, bên nhận chỉ cần viết code theo đúng trang này. Dữ liệu thật chưa có thì cả hai bên làm trên **file mẫu** trong `api_samples/`.
> **Không ai tự đổi trang này.** Muốn đổi, xem mục [Cách thay đổi hợp đồng](#9-cách-thay-đổi-hợp-đồng).

---

## 1. Ai giao gì cho ai

```
Khôi (dữ liệu) ──► Hữu Hoàng (ảnh) ──► Nguyên (đo sáng, vị trí)
      │                   │                     │
      └───────────────────┴──────► Đông (API) ◄─┘
                                       │
                         ┌─────────────┴─────────────┐
                         ▼                           ▼
              Duy Hoàng (viewer, blink)     Thạch (Aladin, biểu đồ)
```

**Nguyên tắc:** mọi dữ liệu đi qua **Khôi**, mọi API đi qua **Đông**. Khôi, Hữu Hoàng và Nguyên viết **hàm Python thuần**. Đông bọc các hàm đó thành route, đồng thời lo kiểm tra tham số, cache và báo lỗi.

---

## 2. Quy ước đơn vị

Mọi con số trong code **và** trong JSON đều dùng đơn vị dưới đây. Chỉ đổi sang đơn vị khác lúc **hiển thị** cho người dùng.

| Đại lượng | Đơn vị | Tên trường mẫu | Ghi chú |
|---|---|---|---|
| RA, Dec | độ thập phân, ICRS | `ra`, `dec` | Chỉ đổi sang giờ–phút–giây khi hiển thị |
| Thời gian | MJD (UTC) | `mjd` | Kèm chuỗi `iso` để hiển thị. Không dùng giờ địa phương |
| Bước sóng | µm | `wavelength_um` | SIA trả `em_min`, `em_max` bằng **mét**, nhớ nhân 10⁶ |
| Độ rộng dải | µm | `bandwidth_um` | |
| Thông lượng | mJy | `flux_mjy`, `err_mjy` | **Không** trả MJy/sr cho frontend |
| Chuyển động riêng | mas/năm, RA **đã nhân cos(Dec)** | `pmra`, `pmdec` | Giống cột `pmra` của Gaia |
| Góc nhỏ, sai số vị trí | giây cung (″) | `*_arcsec` | |
| Kích thước cutout | độ | `size` | Mặc định **0,1°** |
| Detector | số nguyên 1–6 | `detector` | |
| Pixel trên PNG | pixel, gốc **trên trái** | `*_px` | Xem mục 3 |

**Quy tắc đặt tên trường:** dùng `snake_case`, đuôi tên ghi luôn đơn vị (`_um`, `_mjy`, `_arcsec`, `_px`, `_deg`). Thiếu giá trị thì trả `null`, **không** trả `0`, `-1` hay `NaN`, vì `NaN` không phải JSON hợp lệ.

---

## 3. Quy ước toạ độ pixel ⚠️ hay nhầm

- **FITS** có gốc (0, 0) ở góc **dưới trái**. **PNG và canvas** có gốc ở góc **trên trái**.
- API trả mọi toạ độ pixel (`predicted_px`, `measured_px`) theo **toạ độ PNG**: đã lật trục y, đánh số từ 0, và `[0, 0]` là **tâm** của pixel ở góc trên trái.
- Hữu Hoàng lật trục **một lần** ở backend. Frontend chỉ việc phóng to:

```js
cx = (x + 0.5) * scale;   // cộng 0,5 vì tâm pixel nằm giữa ô
cy = (y + 0.5) * scale;
```

- **Cách kiểm tra:** mở khung của Barnard's Star. Dấu thập phải nằm **trên** ngôi sao. Nếu dấu thập lệch đối xứng qua trục ngang thì là lật trục sai.

---

## 4. Quy ước chung cho mọi endpoint

| Mục | Quy ước |
|---|---|
| Tiền tố | `/api` |
| Định dạng | JSON UTF-8, trừ các route `.png` |
| Phiên bản | Mọi response JSON có trường `"api_version": "0.1"` |
| Chế độ | Dùng `DATA_MODE=fixture` khi chạy MVP. E3 dùng FITS có sẵn hoặc mẫu tổng hợp dự phòng. Cấu hình `DATA_MODE=live` hiện trả `500 INTERNAL` vì bộ nối IRSA của API 0.1 chưa được tích hợp. |
| Tài liệu tự sinh | `/docs` (Swagger) và `/openapi.json`. Frontend sinh kiểu TypeScript từ `/openapi.json` |
| CORS | Cho phép domain frontend và `localhost:5173` |
| Cache ảnh | Route PNG trả header `Cache-Control: public, max-age=86400` |

### Định dạng lỗi (mọi endpoint giống nhau)

```json
{
  "api_version": "0.1",
  "error": {
    "code": "NO_FRAMES",
    "message": "No SPHEREx frames found within 0.1 deg of (133.7951, -7.2451).",
    "details": {"ra": 133.7951, "dec": -7.2451}
  }
}
```

| HTTP | `code` | Khi nào |
|---|---|---|
| 400 | `BAD_COORDS` | RA nằm ngoài [0, 360), Dec nằm ngoài [−90, 90], hoặc không đọc được |
| 400 | `BAD_PARAM` | Tham số khác sai, ví dụ `detector=7` hoặc `size=5` |
| 404 | `UNKNOWN_TARGET` | E2 không tìm thấy tên hoặc query gửi `target_key` ngoài danh mục |
| 404 | `NO_FRAMES` | Các FITS cục bộ đã chọn không phủ lưới vùng trời yêu cầu |
| 404 | `FRAME_NOT_FOUND` | `id` khung không tồn tại |
| 502 | `UPSTREAM_ERROR` | Dành cho lỗi IRSA hoặc Gaia khi tích hợp live |
| 504 | `UPSTREAM_TIMEOUT` | Dành cho timeout upstream khi tích hợp live |
| 500 | `INTERNAL` | Lỗi khác. Phải có log ở backend |

Frontend **chỉ đọc `code`** để chọn thông báo cho người dùng, không dựa vào nội dung `message`.

---

## 5. Danh sách endpoint

| # | Endpoint | Trả về | Lõi Python | Người dùng | File mẫu |
|---|---|---|---|---|---|
| E1 | `GET /api/health` | Trạng thái, chế độ | Đông | Duy Hoàng (CI) | `health.json` |
| E2 | `GET /api/resolve` | Toạ độ và chuyển động riêng theo tên sao | Khôi | Thạch (ô nhập) | `resolve_barnard.json` |
| E3 | `GET /api/frames` | Danh sách khung blink | Hữu Hoàng + Khôi | Duy Hoàng (viewer) | `frames_barnard_d6.json` |
| E4 | `GET /api/frames/{id}.png` | Ảnh một khung | Hữu Hoàng | Duy Hoàng | `png/*.png` |
| E5 | `GET /api/frames/{id}/diff.png` | Ảnh hiệu (khung trừ ảnh tham chiếu) | Hữu Hoàng | Duy Hoàng | `png/*_diff.png` |
| E6 | `GET /api/photometry` | Bảng độ sáng theo thời gian và bước sóng | Nguyên | Thạch (biểu đồ) | `photometry_rdra.json` |
| E7 | `GET /api/astrometry` | Vị trí đo được, vị trí dự đoán, chuyển động riêng khớp được | Nguyên | Thạch | `astrometry_barnard.json` |

> Mọi con số trong các ví dụ dưới đây là **bịa để minh hoạ hình dạng**, không phải dữ liệu thật.

---

### E1. `GET /api/health`

Không có tham số.

```json
{
  "api_version": "0.1",
  "status": "ok",
  "mode": "fixture",
  "fixture_targets": ["barnard", "wise0855", "epsindib", "rwaur", "rdra"],
  "irsa_reachable": null,
  "git_sha": "a1b2c3d"
}
```

- MVP trả `status: "ok"`, `mode: "fixture"` và `irsa_reachable: null`. `null` nghĩa là backend chưa kiểm tra kết nối IRSA. `fixture_targets` là danh sách mục tiêu hỗ trợ và không xác nhận các FITS tương ứng đã được cài.
- Schema dành `status: "degraded"` và `irsa_reachable: true/false` cho luồng kiểm tra kết nối ở chế độ live.

---

### E2. `GET /api/resolve?name=`

| Tham số | Kiểu | Bắt buộc | Ví dụ |
|---|---|---|---|
| `name` | chuỗi | ✔ | `Barnard's Star`, `WISE 0855-0714`, `R Dra` |

```json
{
  "api_version": "0.1",
  "query": "Barnard's Star",
  "target_key": "barnard",
  "name": "Barnard's Star",
  "ra": 269.4521,
  "dec": 4.6934,
  "epoch": "J2016.0",
  "pmra": -801.6,
  "pmdec": 10362.4,
  "parallax_mas": 546.9,
  "kind": "high_pm",
  "source": "targets_table"
}
```

- Tra tên và bí danh của năm mục tiêu trong danh mục cục bộ `shared/targets.json`. Tên ngoài danh mục trả `404 UNKNOWN_TARGET`. Schema dành `source: "simbad"` cho lần tích hợp tra cứu trực tuyến sau.
- `kind` nhận một trong ba giá trị: `"high_pm"` (vật thể di chuyển), `"variable"` (vật thể biến quang), `"other"`.
- `source` nhận `"targets_table"` hoặc `"simbad"`.
- Các trường `pmra`, `pmdec`, `parallax_mas` được phép là `null` nếu không có dữ liệu.

---

### E3. `GET /api/frames`

| Tham số | Kiểu | Bắt buộc | Mặc định | Giới hạn |
|---|---|---|---|---|
| `ra` | số (độ) | ✔ | | [0, 360) |
| `dec` | số (độ) | ✔ | | [−90, 90] |
| `detector` | số nguyên | | `6` | 1–6 |
| `size` | số (độ) | | `0.1` | 0,02–0,3 |
| `max_frames` | số nguyên | | `60` | 1–200 |
| `target_key` | chuỗi | | `null` | Khi có, backend dùng chuyển động riêng của mục tiêu để tính `predicted_px` |

```json
{
  "api_version": "0.1",
  "target": {"ra": 269.4521, "dec": 4.6934, "name": "Barnard's Star", "target_key": "barnard"},
  "detector": 6,
  "grid": {"width": 39, "height": 39, "pixscale_arcsec": 6.15, "projection": "TAN",
           "center_ra": 269.4500, "center_dec": 4.7205},
  "norm": {"vmin": -0.02, "vmax": 1.8, "stretch": "asinh"},
  "reference_frame_id": "2025W20_1A_0123_2D6",
  "frames": [
    {
      "id": "2025W20_1A_0123_2D6",
      "mjd": 60812.41,
      "iso": "2025-05-17T09:50:24Z",
      "wavelength_um": 4.71,
      "bandwidth_um": 0.037,
      "release": "qr3",
      "survey": 1,
      "bad_pixel_frac": 0.03,
      "predicted_px": [19.6, 19.1],
      "png": "/api/frames/2025W20_1A_0123_2D6.png",
      "diff_png": "/api/frames/2025W20_1A_0123_2D6/diff.png"
    }
  ],
  "warnings": ["SATURATION_POSSIBLE"]
}
```

- `frames` được **sắp theo `mjd` tăng dần**. Frontend phát theo đúng thứ tự này.
- Mọi khung dùng **chung lưới `grid` và chung thang `norm`**. Nhờ vậy khi blink chỉ có vật thể thay đổi, nền ảnh giữ nguyên.
- **Tâm lưới** (`center_ra`, `center_dec`) đặt tại vị trí của sao **ở thời điểm giữa chuỗi khung**, không đặt ở toạ độ danh lục. Barnard's Star dịch khoảng 97″ từ 2016 đến 2025, tức khoảng 16 pixel, nên đặt tâm theo toạ độ 2016 thì sao rơi ra mép ảnh.
- `predicted_px` tính theo quy ước ở mục 3. Không có `target_key` thì trả `null`.
- `bad_pixel_frac` là tỉ lệ pixel bị đánh dấu xấu trong FLAGS. Frontend có thể làm mờ khung có giá trị trên 0,2.
- Danh sách `warnings` có thể rỗng. Mã hợp lệ gồm `SATURATION_POSSIBLE`, `FEW_FRAMES` (dưới 3 khung), `TRUNCATED` (bị cắt bớt theo `max_frames`), `MIXED_WAVELENGTH` và `TARGET_OUTSIDE_COVERAGE` (bỏ qua quan sát vì vị trí dự đoán của mục tiêu nằm ngoài vùng phủ của cutout).
- Khi có ảnh phủ lưới nhưng bộ lọc loại hết, E3 trả `200` với `frames: []` và `FEW_FRAMES`. Khi FITS đã chọn không phủ lưới, E3 trả `404 NO_FRAMES`.
- Nếu không tìm thấy FITS cục bộ cho truy vấn, E3 dùng PNG mẫu tổng hợp dự phòng. Triển khai hiện tại dùng tiền tố `observed-` cho khung dựng từ FITS và `fixture-` cho PNG mẫu. Frontend dùng URL trả về trong phản hồi để tải ảnh.

> **Định dạng `id`:** frontend xem ID như một chuỗi định danh và dùng nguyên giá trị. Tiền tố trên mô tả bản triển khai hiện tại. Hợp đồng cho phép backend đổi cách tạo ID.
> ⚠️ **Bước sóng khác nhau giữa các khung.** Do bộ lọc LVF, mỗi khung có `wavelength_um` riêng, kể cả khi cùng detector. Viewer **phải hiển thị** bước sóng của từng khung.

---

### E4, E5. `GET /api/frames/{id}.png` và `/api/frames/{id}/diff.png`

- Trả `image/png`, kích thước bằng `grid.width × grid.height` pixel, gốc toạ độ ở góc trên trái.
- Ảnh khung là ảnh **xám 8-bit**, đã kéo sáng theo `norm` chung của chuỗi.
- Ảnh hiệu dùng thang **đối xứng quanh 0**: pixel xám 128 nghĩa là không thay đổi.
- Frontend tự phóng to và đặt `image-rendering: pixelated` để không làm nhoè pixel.
- PNG được tính khi gọi E3 và lưu vào cache trong bộ nhớ. E4/E5 trả `404 FRAME_NOT_FOUND` nếu ID chưa được tạo hoặc đã mất khỏi cache. Gọi lại E3 để nhận URL của các PNG hiện có.

---

### E6. `GET /api/photometry`

MVP trả số liệu **mẫu tổng hợp** cho `target_key=rdra`. Các mục tiêu khác trả `points: []`. `aperture_arcsec` là bán kính khẩu độ theo hợp đồng và hiện được kiểm tra đầu vào. E6 chưa gọi hàm đo sáng trên FITS.

| Tham số | Kiểu | Bắt buộc | Mặc định |
|---|---|---|---|
| `ra`, `dec` | số (độ) | ✔ | |
| `target_key` | chuỗi | | `null` |
| `detector` | số nguyên | | `null` = tất cả 6 detector |
| `aperture_arcsec` | số | | `12.3` (bằng 2 pixel) ⚠️ Nguyên chốt |

```json
{
  "api_version": "0.1",
  "target": {"ra": 248.1675, "dec": 66.7550, "name": "R Draconis", "target_key": "rdra"},
  "reference_star": {"gaia_source_id": "1234567890123456789", "ra": 248.21, "dec": 66.73},
  "points": [
    {
      "frame_id": "2025W30_2B_0456_1D3",
      "mjd": 60880.12,
      "wavelength_um": 2.05,
      "detector": 3,
      "release": "qr3",
      "survey": 1,
      "flux_mjy": 12.4,
      "err_mjy": 0.6,
      "snr": 20.7,
      "detected": true,
      "flagged": false,
      "is_reference_star": false
    }
  ],
  "variability": {"chi2_reduced": 14.2, "dof": 37, "is_variable": true, "method": "chi2_vs_reference"}
}
```

- `detected` bằng `false` khi `snr < 3`. Lúc đó `flux_mjy` vẫn là giá trị đo được, và biểu đồ vẽ **giới hạn trên** bằng `3 × err_mjy` thay cho một điểm thường.
- `flagged` bằng `true` khi khẩu độ chứa pixel bị đánh dấu OVERFLOW, NONFUNC hay MISSING_DATA. Biểu đồ vẽ điểm này rỗng ruột, nhưng vẫn hiện.
- Điểm của sao tham chiếu cũng nằm trong `points`, với `is_reference_star: true`. Như vậy chỉ cần **một** danh sách cho cả hai.
- Khối `variability` được phép là `null` khi có ít hơn 5 điểm.
- **Biểu đồ dùng được hai kiểu:** đường cong ánh sáng (trục x là `mjd`) và phổ (trục x là `wavelength_um`), cùng một dữ liệu.

---

### E7. `GET /api/astrometry`

MVP trả điểm đo **mẫu tổng hợp** cho `target_key=barnard` ở D6. Với mục tiêu khác, phản hồi có thể cung cấp chuyển động riêng từ danh mục cùng danh sách điểm đo rỗng. E7 chưa gọi hàm đo vị trí trên FITS.

Tham số giống E6: `ra`, `dec`, `target_key`, `detector`.

```json
{
  "api_version": "0.1",
  "target": {"ra": 269.4521, "dec": 4.6934, "name": "Barnard's Star", "target_key": "barnard"},
  "catalog_pm": {"pmra": -801.6, "pmdec": 10362.4, "source": "gaia_dr3", "epoch": "J2016.0"},
  "points": [
    {
      "frame_id": "2025W20_1A_0123_2D6",
      "mjd": 60812.41,
      "measured": {"ra": 269.4500, "dec": 4.7206, "err_arcsec": 0.8},
      "predicted": {"ra": 269.4501, "dec": 4.7205},
      "offset_arcsec": 0.7,
      "measured_px": [19.4, 19.3]
    }
  ],
  "fit": {"pmra": -790.0, "pmdec": 10300.0, "pmra_err": 60.0, "pmdec_err": 55.0,
          "n_points": 12, "baseline_days": 360.0}
}
```

- `predicted` là vị trí tính từ danh lục Gaia và chuyển động riêng (`apply_space_motion`) tại thời điểm `mjd`.
- `measured` là vị trí đo được trên ảnh, bằng cách tìm tâm sao. Khi không đo được, trả `null`.
- `fit` là chuyển động riêng khớp từ các điểm đo. Được phép là `null` khi có ít hơn 3 điểm hoặc khoảng thời gian dưới 30 ngày.
- **Tiêu chí thành công cho demo:** `fit.pmdec` của Barnard's Star cùng dấu và cùng bậc độ lớn với `catalog_pm.pmdec`.

---

## 6. Hàm Python bàn giao giữa các mảng

Các chữ ký dưới đây mô tả luồng bàn giao. MVP đã nối phần tìm FITS và dựng PNG vào E3–E5. Phần đo khoa học dành cho lần tích hợp tiếp theo.

```python
# Khôi – data.py
def resolve(name: str) -> dict | None: ...
def find_frames(ra: float, dec: float, detector: int, size: float,
                max_frames: int) -> list[dict]:           # metadata + đường dẫn FITS
    ...

# Hữu Hoàng – imaging.py
def build_frames(cutouts: list[dict], target: dict | None, size: float
                 ) -> dict:   # {"grid", "norm", "reference_frame_id", "frames", "png_bytes": {id: bytes}, "diff_bytes": {...}}
    ...

# Nguyên – science.py
def photometry(cutouts: list[dict], target: dict, aperture_arcsec: float) -> dict: ...
def astrometry(cutouts: list[dict], target: dict) -> dict: ...
```

- Mỗi `dict` trả về phải khớp được với Pydantic model của endpoint tương ứng.
- Hàm **không được** gọi mạng ở chế độ `fixture`.
- Không có dữ liệu thì hàm trả danh sách rỗng, **không** ném lỗi. Đông tự quyết định khi nào trả 404.

---

## 7. Fixture pack & file mẫu

```
fixtures/
  targets.json           # bảng 5 mục tiêu: toạ độ, pm, epoch, kind (Khôi)
  barnard/
    manifest.json        # toạ độ, pm, ngày tải, bản QR, danh sách file
    cutouts/*.fits       # cutout gốc từ IRSA, giữ nguyên 6 HDU
  wise0855/ …  epsindib/ …  rwaur/ …  rdra/ …
api_samples/             # JSON mẫu đúng hợp đồng, dùng cho MSW và cho test
  health.json
  resolve_barnard.json
  frames_barnard_d6.json
  photometry_rdra.json
  astrometry_barnard.json
  error_no_frames.json
  png/*.png
```

- Mọi file trong `api_samples/` **phải** đi qua bước kiểm tra schema trong CI, để file mẫu không lệch khỏi hợp đồng.
- Duy Hoàng dùng MSW trả về các file này, nhờ đó frontend chạy được khi chưa có backend.
- Với backend hiện tại, đặt `DATA_DIR=data` và dùng `data/fixtures/manifest.json` hoặc pack cũ `data/fixture_pack_v1`. Xem [hướng dẫn backend](https://github.com/MINIONS-WORKFORCE/Human-Binoculars/blob/e8a32516e18e2e8508146f7ad4118d2d15024661/members/dong/README.md) để chuẩn bị FITS và thử Barnard.

---

## 8. Tiêu chí nghiệm thu hợp đồng

Bản chốt xác định giao diện để frontend và backend làm việc cùng nhau. Dùng checklist dưới đây để ghi kết quả kiểm tra trên bản ghép và dữ liệu được chọn cho buổi demo:

- [ ] `/openapi.json` sinh ra từ Pydantic model chứa đủ 7 endpoint ở mục 5.
- [ ] Mỗi file trong `api_samples/` qua được kiểm tra schema.
- [ ] Frontend build thành công với kiểu TypeScript sinh từ `/openapi.json`.
- [ ] Ở chế độ `fixture`, cả 5 mục tiêu trả về `200` từ E3 và mỗi mục tiêu có ít nhất 3 khung.
- [ ] Mỗi endpoint có ít nhất 1 test cho trường hợp đúng và 1 test cho trường hợp lỗi (pytest + TestClient).
- [ ] Mở khung Barnard's Star và kiểm tra bằng mắt: dấu thập `predicted_px` nằm trên ngôi sao.

---

## 9. Cách thay đổi hợp đồng

1. Mở thảo luận trên Discussions với tiêu đề `[API] Đổi …`. Ghi rõ endpoint nào, trường nào, lý do.
2. Gắn tag Đông và **mọi người dùng** endpoint đó, xem cột "Người dùng" ở mục 5.
3. Đông đồng ý thì sửa trang này, tăng `api_version` (ví dụ `0.1` lên `0.2`) và ghi một dòng vào lịch sử thay đổi bên dưới.
4. Cập nhật file mẫu trong `api_samples/` **cùng lúc** với Pydantic model.
5. **Từ 12:00 ngày 14/11:** chỉ được **thêm** trường mới, không đổi tên và không xoá trường cũ.

### Lịch sử thay đổi

| Phiên bản | Ngày | Thay đổi | Người duyệt |
|---|---|---|---|
| 0.1 | 09/11 | Bản nháp đầu tiên | Đông |
| 0.1 | 13/11/2026 | Chốt phạm vi fixture theo `main@e8a3251`, ghi nhận `TARGET_OUTSIDE_COVERAGE` và nguồn dữ liệu của E1–E7 | Đông |

---

## ⚠️ Còn phải xác minh trên dữ liệu thật

| Điểm | Ai kiểm tra |
|---|---|
| Định dạng `id` của khung, lấy từ tên file Level 2 | Khôi |
| Tên cột dải sóng trong TAP (`energy_bandpassname`) và từ khoá thời gian chụp trong header | Khôi |
| Barnard's Star có bị bão hoà (OVERFLOW) ở detector nào không, để chọn `detector` mặc định | Hữu Hoàng |
| WISE 0855 có thấy được trên một khung D6 đơn lẻ không | Nguyên |
| Bán kính khẩu độ mặc định `aperture_arcsec` | Nguyên |
| Toạ độ và chuyển động riêng của Epsilon Indi B, RW Aur, và epoch toạ độ của WISE 0855 | Nguyên |
