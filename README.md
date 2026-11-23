# Đạo Tâm – Thư viện Nhân Quả

Website tĩnh tiếng Việt, chạy trực tiếp trên GitHub Pages.

## Tính năng
- Giao diện responsive, phong cách Phật giáo, hỗ trợ chế độ sáng/tối.
- Thư viện 108 bài học, tìm kiếm và lọc theo chủ đề.
- Đọc văn bản tiếng Việt qua Web Speech API của trình duyệt/thiết bị.
- Nhật ký tu tập, tiến trình đọc và giao diện được lưu bằng `localStorage`.
- Âm chuông và âm ngân tĩnh tâm được tạo bằng Web Audio API.
- Không cần backend, framework, API key hoặc bước build.

## Chạy thử
Mở `index.html` trong trình duyệt hiện đại. Tính năng giọng đọc/âm thanh cần thao tác người dùng và tùy thuộc trình duyệt, hệ điều hành và gói giọng đọc đã cài.

## Triển khai GitHub Pages
1. Đưa `index.html` vào thư mục gốc của repository.
2. Vào **Settings → Pages**.
3. Chọn **GitHub Actions** làm Build and deployment source.
4. Push lên nhánh `main`; workflow `.github/workflows/deploy.yml` sẽ triển khai tự động.
5. Mở URL GitHub Pages được hiển thị trong Settings → Pages.

## Lưu ý dữ liệu và âm thanh
Nhật ký và tiến trình đọc lưu trong bộ nhớ cục bộ của trình duyệt trên thiết bị hiện tại; xóa dữ liệu trình duyệt có thể làm mất dữ liệu. Đây chưa phải đồng bộ đám mây. Giọng đọc là giọng TTS do thiết bị/trình duyệt cung cấp, không phải dịch vụ AI cloud. Chỉ thêm tệp tụng kinh/niệm Phật khi bạn có quyền sử dụng hoặc tệp thuộc phạm vi công cộng.

## Tùy chỉnh
Nội dung 108 bài hiện được tạo từ bộ chủ đề biên tập trong `index.html`; hãy rà soát và thay bằng bài viết đã được biên tập/duyệt trước khi phát hành chính thức.
