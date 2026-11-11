 tui đang làm CI cho product tụi mình đang làm
nói ngắn gọn thì CI là sẽ test phần mọi người push lên mở pull request vào main, nó sẽ test phần mọi người muốn merge với cái main hiện có xem có tương thích với main không, dùng cho lúc mọi người update lên ver mới hoặc fix bug
_CI đã chạy trên GitHub, kiểm tra 4 thứ:
File mẫu api_samples/ khớp model backend của Đông.
Frontend: lint, kiểu TypeScript, unit test, build.
Test giao diện tự động bằng Playwright (mở trình duyệt thật, bấm thử viewer).
Toàn bộ test JS hiện có trong members/ và shared/.
Nhưng code Python của mọi người chưa được CI kiểm tra gì cả .
Câu hỏi chung cho ai có code Python:

Lệnh chạy test của bạn là gì, chạy từ thư mục nào? (vd: cd members/dong && pytest tests)
Các package bạn dùng đã ghi hết vào requirements.txt chưa? Có gói nào chỉ cài trên máy bạn mà quên ghi không?
Test nào gọi mạng (IRSA, SIMBAD, MAST, Gaia…)? Mình sẽ cho chạy riêng để server ngoài chậm hoặc sập thì không làm CI đỏ oan.
Test có cần file dữ liệu không có trên git (FITS, cutout trong data/…) không? Nếu có, mình cần một file mẫu thật nhỏ, hoặc bạn đổi sang tự tạo dữ liệu giả trong test.
Test chạy mất khoảng bao lâu?
Trong phần của bạn, điều gì mà sai là sản phẩm hỏng? Mình sẽ đảm bảo có test canh điều đó.

Câu hỏi riêng cho từng người:

👤 Đông (backend)

Test trong members/dong/tests cần biến môi trường nào không (DATA_MODE, FRAMES_MODE…)?
Có test nào phụ thuộc thời gian hoặc job chạy nền, thỉnh thoảng hỏng không rõ lý do không?
Lệnh khởi động backend ở chế độ fixture là gì? Mình cần để CI chạy frontend nói chuyện với backend thật.
Khi deploy backend, dự kiến URL là gì? Mình cần để cấu hình CORS và địa chỉ API cho frontend.

👤 Hữu Hoàng (xử lý ảnh)

test_pipeline.py và test_tasks_def.py có cần file nào ngoài thư mục tạm không, hay tự tạo FITS giả hết?
Hai file test chạy mất bao lâu? (astropy và reproject khá nặng, mình cần ước lượng thời gian CI)
Điều gì về ảnh xuất ra phải luôn đúng? (vd: luôn 39×39, predicted_px trùng vị trí sao, gốc tọa độ trên trái)

👤 Khôi (dữ liệu IRSA)

test_irsa.py gọi IRSA thật hay có chế độ chạy offline?
shared/pipeline/irsa.py có hàm nào chạy được mà không cần mạng để mình viết test không?
fixtures_manifest.json có quy tắc định dạng nào nên được CI tự kiểm tra không (trường bắt buộc, đơn vị…)?
Khi nào nhánh issue-15 / issue-21 dự kiến merge vào main?

👤 Nguyên (khoa học)
test_astropy.py có tra SIMBAD hay dịch vụ ngoài không?
Các file CSV trong reports/ là kết quả sinh ra (không cần commit) hay dữ liệu tham chiếu mà CI nên kiểm tra là không bị sửa sai?
Có con số khoa học nào nên được test cố định không? (vd: chuyển động riêng dự kiến của Barnard giữa hai đợt chụp)
Khi nào nhánh day03-04 dự kiến merge vào main?

👤 Thạch (UI + điều phối)

Trang chính của sản phẩm sẽ nằm ở đâu: ghép vào frontend/ hay thư mục riêng? Cái này quyết định CI build và deploy cái gì.
Có cần mỗi PR tự có link xem trước để review giao diện không? (Vercel/Netlify làm được)
Phần aladin-gaia và charts có gì nên test thêm ngoài tính toán dữ liệu biểu đồ không?