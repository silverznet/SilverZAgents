<p align="center"><img src="../assets/silverz-brand.png" width="80" alt="SilverZ"></p>
<h1 align="center">SilverZAgents</h1>
<p align="center"><strong>Trợ lý vận hành Facebook trong một không gian làm việc.</strong></p>
<p align="center"><a href="https://github.com/silverznet/SilverZAgents/releases/download/v6.11.0-preview.1/SilverZAgents-6.11.0-preview.1-Setup.exe">Tải bộ cài Windows</a> · <a href="README.md">Tài liệu</a> · <a href="../README.md">English</a> · <a href="https://silverz.net">SilverZ.Net</a></p>

**Phiên bản hiện tại:** [6.11.0 Preview 1 · Big Update](https://github.com/silverznet/SilverZAgents/releases/tag/v6.11.0-preview.1)  
Windows x64 · Online / Offline · Extension **3.3.2** · Giao diện Việt / Anh

SilverZAgents hỗ trợ công việc Facebook lặp lại trên các hồ sơ trình duyệt bạn đã đăng nhập: thả cảm xúc, bình luận theo ngữ cảnh, Reply tùy chọn, đăng lên nhóm và quản lý Page/Profile được chỉ định. Bạn chọn nhiệm vụ, giới hạn và theo dõi từng phiên; bộ não sẵn sàng không tự bắt đầu thao tác Facebook.

<p align="center"><img src="../assets/screenshots/workspace-light.png" width="310" alt="Tổng quan phiên SilverZAgents với tiến trình và điều khiển"></p>
<p align="center"><sub>Ảnh giao diện thật với dữ liệu kiểm thử mô phỏng, không phải hoạt động của khách hàng.</sub></p>

**Cần license để mở ứng dụng:** một key / một PC. Gói tháng, năm, vĩnh viễn hoặc Giveaway sáu tháng; ngoại tuyến tối đa ba ngày sau xác thực thành công. Hãy liên hệ [hello@silverz.net](mailto:hello@silverz.net) lấy key trước khi nâng cấp. Kích hoạt lần đầu cần Internet và có thể yêu cầu quyền quản trị Windows.

## Các nhóm chức năng

| Nhóm | Cấu hình được |
| --- | --- |
| Tương tác | Like, Like/Tim xen kẽ hoặc cảm xúc ngẫu nhiên; nội dung sẵn hoặc AI |
| Reply / Follow | Tùy chọn trả lời bình luận của người khác và Follow; giới hạn riêng theo cấu hình |
| Trang chủ / Nhóm | Phạm vi tương tác độc lập và chu kỳ làm mới có giới hạn |
| Đăng nhóm | Chữ, ảnh, nhiều ảnh, chữ + ảnh, URL và các luồng Share được hỗ trợ |
| Quản lý Page/Profile | Chỉ định tài sản, thông báo phù hợp, xử lý bình luận và hộp thư tùy chọn |
| Đa hồ sơ | Theo dõi từng job, điều kiện dừng riêng, kế thừa hoặc ghi đè cấu hình Global |
| Điều khiển | Chạy một lần/lặp, phút/số bài, nghỉ định kỳ, Play / Pause / Resume / Stop |
| Theo dõi | Nhật ký, thông tin model/tốc độ, con trỏ trong tab và thông báo cuối phiên |

## Cài mới hoặc nâng cấp

1. Tải EXE và SHA256SUMS.txt từ [Release chính thức](https://github.com/silverznet/SilverZAgents/releases/tag/v6.11.0-preview.1); đối chiếu mã SHA-256.
2. Cài vào thư mục ứng dụng riêng. Không cài vào source master hay thư mục hồ sơ trình duyệt.
3. Bộ cài kiểm tra thành phần tương thích; có thì dùng lại, thiếu mới xử lý. Python khác trên máy được giữ nguyên.
4. Cài mới mặc định tải Qwen riêng. Chọn DeepSeek, Vision hoặc bỏ qua model theo nhu cầu.
5. Nâng cấp: STOP → thoát hẳn app → chọn đúng thư mục cũ → **Upgrade**.
6. **Reload extension 3.3.2** trên từng hồ sơ muốn sử dụng.

Model Offline phải nạp và phản hồi thực tế trước khi bộ cài báo hoàn tất. Bộ cài cần Internet khi thiếu thành phần/model. Đây không phải gói chứa sẵn mọi thứ.

[Hướng dẫn cài đặt/CMD](INSTALL.md) · [Chạy phiên đầu tiên](GETTING-STARTED.md)

## Chọn bộ não

- **Online:** nhập key riêng, chọn provider/model; dự phòng qua các nhà cung cấp đã cấu hình. Có thể phát sinh phí và giới hạn theo dịch vụ.
- **Hybrid:** ưu tiên local, API đã cấu hình hỗ trợ khi cần trong cùng giới hạn thời gian.
- **Offline:** Qwen, DeepSeek Distill hoặc model Vision khả dụng sau khi tải riêng. Hiệu năng phụ thuộc PC và số job.
- **Nội dung dựng sẵn:** dùng nguyên văn nội dung/ảnh được cung cấp, không gọi AI để tạo nội dung.

Ngôn ngữ giao diện không quyết định ngôn ngữ Agent viết. AI phải bám ngôn ngữ của nguồn bài/ảnh/bình luận; không xác định được giữa tiếng Anh/Việt thì mặc định tiếng Việt. Nội dung không đạt sau giới hạn tạo sẽ được ghi nhận bỏ qua, không tính là đã gửi.

[Model & phần cứng](MODELS.md) · [Quy trình & giới hạn](WORKFLOWS.md)

## Điểm mới của 6.11

- Giao diện gọn, sáng/tối; tiến trình từng hồ sơ và chỉ số phần cứng.
- Play / Pause / Resume / Stop; tạm dừng giữ số đếm, giới hạn thời gian vẫn tiếp tục.
- Đa chức năng có thể chạy trên các tab riêng trong cùng hồ sơ.
- Hybrid local + API; tối đa hai lần tạo nội dung trong ngân sách 60 giây mỗi mục.
- Củng cố ngôn ngữ, ngữ cảnh và đúng đích Reply; không gửi lặp khi kết quả chưa rõ.
- Kích hoạt trước khi mở app; license ràng buộc PC và thời hạn ngoại tuyến ba ngày.

[Nhật ký phiên bản](../CHANGELOG.md)

## Dữ liệu & giới hạn

Tài khoản, hồ sơ, cookie và mật khẩu thuộc trình duyệt của người dùng; ứng dụng không nhập/xuất hoặc sao chép các dữ liệu đăng nhập đó. Cấu hình, lịch sử nhiệm vụ và nhật ký ứng dụng nằm tại máy và vẫn cần được bảo vệ.

Online có thể gửi ngữ cảnh cần thiết tới provider bạn chọn. Hộp thư mặc định tắt, chỉ dùng khi chủ động cấu hình đúng Page/Profile. Dữ liệu khách hàng không phải kho training chung.

Đây là bản **Preview**. Đã kiểm thử tự động, giao diện compiled/client, cài Qwen CPU và Upgrade; chưa chứng nhận mọi PC hoặc giao diện Facebook thực tế. Lượt gửi không bảo đảm đã xuất bản/phê duyệt. Messenger/Business Suite vẫn phụ thuộc giao diện được hỗ trợ.

Kho này công bố tài liệu và bộ cài đã bảo vệ mã, không phải source mở. Chưa có tự cập nhật client, dịch vụ server brain hoặc tự train trọng số model. Chữ ký kiểm tra gói không phải chứng thư Windows Authenticode.

## Cần hỗ trợ?

[Chẩn đoán lỗi](TROUBLESHOOTING.md) · [Quản lý Page/Profile](MANAGEMENT.md) · [Quyền riêng tư](PRIVACY.md) · [Gửi báo lỗi](../SUPPORT.md)

Bấm **X** thu nhỏ xuống taskbar. Chọn **Cài đặt → Thoát hoàn toàn** để đóng hẳn và tắt runtime local thuộc ứng dụng.

© 2026 **SilverZ.Net** · Lập trình bởi **Phạm Hồng Quang**  
[hello@silverz.net](mailto:hello@silverz.net) · [silverz.net](https://silverz.net)
