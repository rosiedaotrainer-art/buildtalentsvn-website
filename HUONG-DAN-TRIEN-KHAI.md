# Website buildtalentsvn.com – Hướng dẫn triển khai

Website tĩnh (HTML/CSS/JS thuần), không cần WordPress, không cần cơ sở dữ liệu. Chạy được trên mọi hosting.

## Cấu trúc

| Tệp | Nội dung |
|---|---|
| index.html | Trang chủ |
| gioi-thieu.html | Thư ngỏ, tầm nhìn, sứ mệnh, giá trị Tín–Tâm–Tầm–Tốc, đội ngũ, phương pháp luận, khách hàng |
| tuyen-dung.html | Tuyển dụng cấp cao (Executive Search), quy trình 4 bước, mô hình MAC |
| tu-van.html | 4 nhóm dịch vụ tư vấn, mô hình 5D |
| dao-tao.html | Học viện: 70-20-10, 5D Action Learning, 6 khóa public, lộ trình, in-house |
| du-an.html | 5 câu chuyện thành công |
| ung-vien.html | Trang ứng viên + form gửi hồ sơ |
| lien-he.html | Thông tin liên hệ + form yêu cầu (4 loại) |
| viec-lam.html | Việc làm, có bộ lọc; dữ liệu trong assets/jobs.js |
| goc-chia-se.html, bv-*.html | Góc chia sẻ và 5 bài viết |
| danh-gia-nhan-su.html | Bài tự đánh giá sức khỏe nhân sự 12 câu |
| chinh-sach-bao-mat.html | Chính sách bảo mật dữ liệu (Nghị định 13/2023) – nên nhờ luật sư rà lại |
| assets/docs/ | Hồ sơ năng lực PDF cho khách tải |
| 404.html | Trang lỗi |
| assets/styles.css, assets/app.js | Giao diện và tương tác dùng chung |
| assets/img/ | Logo, ảnh, logo khách hàng |
| sitemap.xml, robots.txt | Cho Google |

## Đưa lên mạng (chọn 1 cách)

1. **Hosting hiện tại (cPanel):** vào File Manager → thư mục `public_html` → sao lưu website cũ → tải toàn bộ nội dung thư mục này lên (giữ nguyên cấu trúc) → xong.
2. **Netlify / Cloudflare Pages (miễn phí, có SSL tự động):** kéo thả cả thư mục vào Netlify Drop, sau đó trỏ tên miền buildtalentsvn.com về Netlify.

## Cấu hình marketing (mở assets/app.js, sửa phần CẤU HÌNH ở đầu tệp)

- `formEndpoint`: địa chỉ nhận form (ví dụ từ Formspree). Khi có, mọi form (liên hệ, ứng viên, bản tin) gửi thẳng về hộp thư, kèm nguồn chiến dịch (UTM) và trang khách gửi.
- `ga4`: mã Google Analytics 4 (dạng G-XXXXXXX).
- `metaPixel`: mã Meta Pixel để chạy quảng cáo Facebook.
Khi có mã đo lường, website tự hiện thông báo cookie và chỉ đo khi khách đồng ý. Các sự kiện đã gắn sẵn: generate_lead, click_call, click_zalo, click_email, newsletter_signup, quiz_complete.

## Thêm việc làm

Mở assets/jobs.js, thêm mỗi vị trí một dòng theo mẫu trong tệp. Để trống thì trang hiển thị thông báo "đang tuyển kín" và mời gửi hồ sơ.

## Việc cần làm ngay

- **Sửa chứng chỉ SSL:** website hiện tại báo lỗi chứng chỉ không khớp tên miền (ERR_CERT_COMMON_NAME_INVALID), trình duyệt chặn khách truy cập. Cần cài SSL (Let's Encrypt miễn phí) cho cả `buildtalentsvn.com` và `www.buildtalentsvn.com`.
- **Form liên hệ:** hiện form mở ứng dụng email của người dùng với nội dung soạn sẵn gửi tới rosie@buildtalentsvn.com. Muốn nhận form trực tiếp không qua email của khách, đăng ký Formspree (hoặc Getform), rồi báo để gắn đường dẫn nhận form.
- **Google:** khai báo sitemap tại Google Search Console: `https://buildtalentsvn.com/sitemap.xml`.

## Sửa nội dung

Mọi trang được sinh từ tệp nguồn (_source_build.py, _source_build2.py) để đầu trang, chân trang luôn đồng bộ. Sửa chữ nhỏ có thể sửa trực tiếp trong tệp .html; sửa lớn nên nhờ Claude cập nhật nguồn rồi xuất lại.

## Bản tiếng Anh

Thư mục `en/` chứa bản tiếng Anh của mọi trang (cùng tên tệp). Nút VI · EN ở góc trên chuyển qua lại. Bản tiếng Anh được sinh tự động từ bản tiếng Việt bằng bảng dịch trong `_source_en/`; khi sửa nội dung tiếng Việt, cần cập nhật bảng dịch rồi xuất lại.

## Việc làm song ngữ

Trong `assets/jobs.js`, mỗi vị trí có phần `en: {...}` là bản tiếng Anh. Xóa dòng khi tuyển xong.

## Form và đo lường đã cấu hình (30/11/2026)

- Form gửi qua FormSubmit về rosie@buildtalentsvn.com. LẦN GỬI ĐẦU TIÊN sau khi lên hosting: FormSubmit gửi một email kích hoạt, cần bấm link trong email đó thì các lần sau mới nhận được nội dung form.
- Google Analytics: tài khoản "Build Talents", property "buildtalentsvn.com", mã Google tag GTM-N3FCGMKQ (đã gắn trong assets/app.js). Chỉ đo khi khách bấm "Đồng ý" cookie.
- Meta Pixel: đã gắn pixel có sẵn trong tài khoản quảng cáo của chị (ID 2418316391776255, tên "Build Talents Website"). Pixel chỉ chạy sau khi khách bấm "Đồng ý" cookie.
