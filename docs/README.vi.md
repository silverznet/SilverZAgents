# SilverZAgents — Tiếng Việt

Ứng dụng Windows hỗ trợ cấu hình và theo dõi các tác vụ Facebook trên những hồ sơ trình duyệt bạn đã đăng nhập.

**Đây là kho phân phối chính thức, không phải kho source mở.** Tải bộ cài `.exe` tại [Releases](https://github.com/silverznet/SilverZAgents/releases/tag/v6.10.0-preview.1). Các tệp “Source code” do GitHub tự tạo chỉ chứa tài liệu công khai của kho này.

## 6.10.0 Preview 1 · Big Update

- Comment/Reply kết thúc khi nhận phản hồi Enter; ghi nhận lượt gửi trước phần việc tùy chọn, không chờ Facebook xác nhận hiển thị.
- Cải thiện ngôn ngữ theo nguồn, đúng tác giả/đích Reply và sắp xếp bình luận Mới nhất tùy chọn; thiếu tùy chọn thì dùng thảo luận đang đọc được.
- Extension **3.2.2** phục hồi đọc khi chạy nền, không chuyển tab người dùng và không tự gửi lại thao tác.
- Sửa STOP, giới hạn thời gian/số bài giữa các luồng, lỗi provider, tự lưu và thời gian chờ.
- Sửa nhận nhầm trùng nội dung do cùng câu mở đầu; giữ kiểm tra căn cứ, ngôn ngữ và nội dung thực sự lặp.
- Cập nhật tổng quan phiên, phân trang nhóm và nhật ký từng hồ sơ/phiên. Giữ bộ cài English, Upgrade và tải Qwen riêng mặc định.

## Kế thừa 6.9.0 · Always Live

- Bộ não Always Live: mở ứng dụng tự đánh thức; STOP, nghỉ hoặc thu nhỏ vẫn giữ bộ não thức; thoát hoàn toàn mới tắt model local thuộc ứng dụng. Nhiệm vụ chỉ chạy khi bộ não sẵn sàng.
- Sửa lỗi mất kết nối model khi soạn Reply: giữ kết quả bài chính, không quay Home/F5 liên tục và không gửi lại thao tác Facebook.
- Đọc danh sách nhóm đã tham gia, lọc tại máy, chọn nhóm đưa vào danh sách đăng bài; rời nhóm theo danh sách đã duyệt và xác nhận. Chưa có tìm nhóm theo từ khóa hoặc tự tham gia.
- Giao diện SilverZ Glass, trạng thái bộ não trên logo phiên và bố trí quản lý nhóm rõ hơn. Giữ Việt/Anh, sáng/tối và giảm chuyển động.
- Thay “Giải phóng RAM” bằng “Đánh thức / kết nối lại”. Khi chưa sẵn sàng vẫn mở được cài đặt, sửa model và xem lỗi.

Online kiểm tra một lần khi khởi động hoặc đổi cấu hình và có thể dùng token; sẵn sàng là kết quả kiểm tra gần nhất. Offline giữ model trong RAM/VRAM khi ứng dụng còn mở. Bộ não thức không tự bắt đầu Like/Comment. Cài mới mặc định Qwen, nâng cấp giữ dữ liệu; extension **3.2.2**.

## Kế thừa bộ cài và giao diện

- Kiểm tra tuần tự các thành phần cần thiết; có và tương thích thì dùng lại, thiếu mới cài.
- Bổ sung WebView2, kiểm tra Visual C++ và tải từ Microsoft có xác minh chữ ký; giữ các Python khác trên máy.
- Dùng đường dẫn tạm ngắn, lưu log từng bước; yêu cầu restart được báo riêng.
- Model Offline phải nạp và trả lời thực tế trước khi báo hoàn tất cài đặt.
- Cập nhật màu sắc, chuyển động và trang giới thiệu. Extension giữ **3.2.2**.

## Kế thừa 6.8.0 · Kinh nghiệm vận hành local

- Phân loại lỗi nội dung, tài khoản, API và trình duyệt trước khi phục hồi.
- Lưu bộ đếm kết quả ẩn danh tại máy; chỉ đưa hướng dẫn đã có kết quả kiểm tra đạt vào lượt soạn sau. Không tự train trọng số hoặc tự sửa code.
- Giữ hồ sơ đã chọn khi extension kết nối chậm/từng phần và khi tự lưu.
- STOP thu hồi lệnh trước khi dừng worker, đánh thức kết nối chờ và ngăn trạng thái đến muộn.
- Cải thiện sửa bản nháp, kiểm tra ngữ cảnh ảnh/chữ và ngôn ngữ; không gọi AI cho nguồn Reply quá ngắn để xác minh.
- Kiểm tra lại tọa độ hover cảm xúc; giữ nội dung dựng sẵn, tốc độ đã chọn và chống gửi lại.
- Chỉ báo lỗi API cuối khi chuỗi dự phòng thực sự thất bại.
- Bộ cài English với Upgrade; cài mới mặc định Qwen, nâng cấp giữ thiết lập/model. Extension **3.2.2**.

Bộ đếm kinh nghiệm mới chỉ ở local, không đi vào gói đồng bộ kho chung. Không thu thập Internet, train model, thêm server brain hay tự cập nhật client. Vẫn cần giám sát các giao diện Facebook thực tế; lượt gửi không bảo đảm nội dung xuất hiện công khai.

Thoát hẳn ứng dụng rồi nâng cấp vào đúng thư mục cũ. Bộ đếm là lượt Core ghi nhận gửi, không bảo đảm nội dung đã xuất hiện công khai. Tiếp tục thử phiên nhỏ có giám sát sau nâng cấp.

Đây là bản Preview. Khả năng hoạt động trên mọi máy và mọi giao diện Facebook chưa được chứng nhận; Messenger thực tế vẫn cần kiểm chứng thêm. [Cài đặt/model](INSTALL.md) · [Quản lý](MANAGEMENT.md).

[Chi tiết cơ chế kinh nghiệm local](OPERATIONS.md).

## Chức năng

- Like, Like/Tim xen kẽ hoặc chọn cảm xúc ngẫu nhiên; bình luận bằng nội dung dựng sẵn hoặc AI theo ngữ cảnh.
- Đăng chữ, ảnh, nhiều ảnh, chữ + ảnh, URL và Share vào danh sách nhóm; số bài mỗi nhóm tùy chỉnh.
- Đa hồ sơ/đa trình duyệt Chrome, Edge, Brave, Cốc Cốc; theo dõi từng job và điều kiện dừng riêng.
- Chạy một lần/lặp, theo phút/số bài, nghỉ định kỳ rồi tiếp tục, tổng điều kiện dừng, phạm vi Nhóm hoặc Trang chủ độc lập và F5.
- Bộ não Online với các API được người dùng cấu hình; Offline với model local tải riêng. Nội dung dựng sẵn và đăng chỉ ảnh không cần AI tạo nội dung.
- Nhật ký, bộ nhớ, ngôn ngữ Việt/Anh, sáng/tối, thông báo cuối phiên và ghi nhớ cửa sổ.

## Cài đặt

1. Tải `SilverZAgents-6.10.0-preview.1-Setup.exe` và `SHA256SUMS.txt`, kiểm tra mã SHA-256.
2. Chạy bộ cài, chọn thư mục riêng như `D:\Program Files\SilverZAgentsClient`. Cần Internet nếu thiếu runtime hoặc thư viện.
3. Bộ cài dùng lại Python 3.14 x64 tương thích. Nếu chỉ có Python 3.15/nhánh khác, bộ cài giữ nguyên và có thể cài runtime riêng sau khi bạn chấp nhận giấy phép Python.
4. Cài extension từ cùng một thư mục `extension` vào từng hồ sơ muốn dùng, kiểm tra bản **3.2.2**.
5. Mở tab Facebook bằng tài khoản của bạn, đặt tác vụ nhỏ rồi chủ động bấm bắt đầu.

Xem [hướng dẫn chi tiết và cài bằng CMD](INSTALL.md). Bấm X chỉ thu nhỏ xuống taskbar; thoát hẳn tại **Cài đặt → Thoát hoàn toàn**.

## Trạng thái & dữ liệu

Bản **6.10.0 Preview 1** đang được hoàn thiện. Đã kiểm thử tự động/mô phỏng; chưa nghiệm thu mọi PC khách và mọi giao diện Facebook thực tế. Không bảo đảm bình luận đã xuất hiện chỉ vì đã gửi Enter, cũng không bảo đảm bài được quản trị nhóm phê duyệt.

Online gửi phần ngữ cảnh cần thiết tới API bạn chọn và có thể phát sinh phí theo nhà cung cấp. Offline suy luận tại máy sau khi tải model; Facebook vẫn cần mạng. Không kèm tài khoản hay API key. Hồ sơ và đăng nhập thuộc trình duyệt của người dùng. Chia sẻ thống kê kiến thức là tùy chọn, mặc định tắt; không có dịch vụ máy chủ đi kèm bản này.

Source master không được công bố. Lõi Python đã biên dịch, một số tài nguyên đã mã hóa; extension vẫn có thể được xem. Không có biện pháp chống dịch ngược tuyệt đối. Chữ ký kiểm tra gói không phải chứng thư Windows Authenticode.

Chưa có tự cập nhật client hoặc kích hoạt bản quyền thương mại. Tải và cài bản cập nhật thủ công từ Releases. Chỉ thao tác trên tài khoản/nội dung bạn có quyền quản lý, tôn trọng nội quy nhóm và điều khoản nền tảng.

© 2026 SilverZ.Net · Lập trình bởi Phạm Hồng Quang  
Liên hệ: **hello@silverz.net** · https://silverz.net
