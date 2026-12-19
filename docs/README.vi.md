# SilverZAgents · Hướng dẫn tiếng Việt

**Bản hiện tại: 6.13.1 Preview 1 · extension 3.3.4 · Windows x64.**

[Tải bộ cài](https://github.com/silverznet/SilverZAgents/releases/tag/v6.13.1-preview.1) · [Tài liệu English](README.md) · [Hỗ trợ](mailto:hello@silverz.net)

## Bắt đầu

1. Tải Setup EXE và SHA256SUMS.txt, đối chiếu mã SHA-256.
2. Cài ứng dụng; nếu đã có, chọn **Upgrade** đúng thư mục cũ. Dừng phiên và thoát hẳn ứng dụng trước khi nâng cấp.
3. Bật hoặc reload extension **3.3.4** trong từng hồ sơ trình duyệt muốn dùng; mở Facebook bằng tài khoản đã đăng nhập sẵn.
4. Chọn bộ não, công việc và giới hạn nhỏ; đợi sẵn sàng rồi tự bấm Play.

Bộ cài kiểm tra các thành phần cần thiết: Windows x64, Visual C++ x64, WebView2, Python tương thích, thư viện và model đã chọn. Python khác phiên bản vẫn được giữ nguyên; client cần ABI Python 3.14 x64 tương thích. Cài mới mặc định tải riêng Qwen và kiểm tra chạy model CPU; không báo hoàn tất nếu kiểm tra thất bại.

## Miễn phí và license

Ứng dụng mở bình thường không cần key. **Chỉ tương tác, một hồ sơ** được dùng miễn phí: cảm xúc, Comment, Reply tùy chọn, Follow, Trang chủ/Nhóm và giới hạn phiên hiện có.

Đăng nhóm, Quản lý Page/Profile, quản lý nhóm, đa trình duyệt/đa hồ sơ/đa chức năng và các module trả phí cần license hợp lệ. Kích hoạt trong Cài đặt khi cần dùng. Có key tháng, năm, vĩnh viễn và Giveaway sáu tháng; một key gắn một PC. Sau xác thực, thời gian offline tối đa ba ngày trong hạn license.

## Các công việc

| Chức năng | Nội dung |
| --- | --- |
| Tương tác | Đọc ngữ cảnh, thả cảm xúc, Comment; Reply người khác và Follow tùy chọn |
| Đăng nhóm | Danh sách nhóm chỉ định, nội dung/ảnh từ nguồn đã cấu hình, lịch và giới hạn |
| Quản lý Page/Profile | Mục tiêu chỉ định, thông báo, Like/Reply comment và tin nhắn tùy chọn |
| Đa nhiệm | Các tab/hồ sơ được kết nối, theo cấu hình và giới hạn riêng |

Mở sẵn trình duyệt đã đăng nhập. Agent không nhập, sao chép hoặc lưu cookie/mật khẩu/hồ sơ đăng nhập.

## Bộ não và kho kiến thức

- **Offline:** model trên máy; hiệu năng phụ thuộc phần cứng/model.
- **Online:** API của nhà cung cấp đã cấu hình bằng key của bạn.
- **Hybrid:** Local xử lý text; API có khả năng đọc ảnh xử lý ảnh khi được cấu hình; dự phòng kỹ thuật tùy điều kiện.
- **Dựng sẵn:** dùng nội dung bạn cung cấp, không cần AI soạn lại.

Khi bật kho local, nội dung AI soạn cho Comment/Reply được lưu ngay và có thể tra cứu tối đa hai đoạn tham khảo ở lượt tiếp theo. Không dùng để duyệt hay kiểm thử lại câu trả lời; đây không phải huấn luyện lại model.

Chia sẻ nội dung AI là công tắc riêng, mặc định tắt. Cần máy chủ/key/token trước khi sync; bản này chưa cung cấp dịch vụ root/cloud. Bản gửi che một số email, điện thoại, link và khóa phổ biến nhưng vẫn có thể còn tên riêng. [Chi tiết](OPERATIONS.md)

## Kết hợp Home / Nhóm

Vào **Nhiệm vụ → Công việc & phạm vi → Kết hợp Home / Nhóm**. Thanh trượt chọn tỷ lệ
Home từ 0–100%, Nhóm nhận phần còn lại; nút **50/50** đưa về cân bằng và tự lưu.
Ví dụ một vòng 20 bài, Home 30% = **6 bài Home → 14 bài Nhóm**, trên cùng tab công việc.
Vòng theo phút chia cùng tổng thời gian. Giữ thứ tự nội dung dựng sẵn, bộ đếm và giới hạn chung;
Reply tính riêng. Thiết lập đang chạy được đóng băng; thay đổi áp dụng cho lượt sau.
Hết bài có thể kết thúc dưới chỉ tiêu, không cộng lượt giả hoặc tự chuyển chỉ tiêu thiếu sang nơi khác.

## Play / Pause / Stop

Pause giữ tiến độ và đợi điểm tạm dừng an toàn. Resume chỉ chạy khi đã xác nhận tạm dừng. Stop ngăn công việc tiếp theo, không thu hồi thao tác đã gửi. Giới hạn thời gian vẫn tiếp tục trong Pause.

Số đã gửi dựa trên Enter đã được xác nhận, không bảo đảm Facebook đã đăng/duyệt nội dung. Theo dõi Nhật ký, số lỗi và từng hồ sơ.

## Nhóm bị hạn chế

Danh sách phản ánh hạn chế đã ghi nhận, không phải kiểm tra trực tiếp. Khi dừng phiên, chọn **Xóa danh sách** và xác nhận để xóa nhóm khỏi danh sách tại máy; bộ đếm và nhật ký lỗi vẫn được giữ. Nhóm có hạn chế mới có thể xuất hiện lại; thao tác này không rời nhóm hay gỡ chặn trên Facebook.

## Lưu ý

Preview vẫn cần theo dõi trên phần cứng và giao diện Facebook thực tế. AI có thể hiểu sai. Bộ cài được bảo vệ mã nhưng chưa đồng nghĩa với chữ ký Windows Authenticode; cảnh báo nhà phát hành có thể vẫn xuất hiện.

Không có auto-update client, máy chủ huấn luyện hoặc cam kết tiết kiệm token ở mọi lượt. Gửi báo cáo lỗi riêng cho support sau khi kiểm tra dữ liệu nhạy cảm.

© 2026 SilverZ.Net · Lập trình bởi Phạm Hồng Quang · hello@silverz.net


## Cải tiến trong 6.13.0 Preview 1

Comment/Reply tính hoàn tất khi đã gửi Enter, không chờ Facebook xác nhận xuất hiện. Lỗi popup hoặc nút thuộc bề mặt công việc đã nhận diện sẽ tải lại đúng tab và chuyển bài, giữ lượt đã gửi, không gửi lại thao tác lỗi. Lệnh Stop, yêu cầu xác minh và nội dung người dùng đang nhập vẫn được bảo vệ.

Trong **Quản lý nhóm → Tìm & tham gia nhóm**, nhập từ khóa, ngưỡng thành viên và giới hạn tìm/tham gia/thời gian. Có thể chỉ lập danh sách hoặc tự gửi yêu cầu tới nhóm đủ điều kiện. Câu hỏi gia nhập dùng dữ liệu trả lời bạn cung cấp; thiếu dữ liệu sẽ để lại cho bạn xem xét. Đang chờ duyệt không có nghĩa đã được tham gia.

**Xuất danh sách .txt** lưu các URL nhóm trong bộ lọc hiện tại, bao gồm mọi trang kết quả. Tìm nhóm mới và lọc nhóm đã lưu là hai thao tác riêng.

## Cải tiến trong 6.13.1 Preview 1

Thống nhất phục hồi lỗi Tương tác bài viết cho Offline, Online và Hybrid. Lỗi tạm thời khi đọc bài, dùng Local Brain hoặc thao tác popup/nút sẽ bỏ lượt lỗi, F5 đúng tab và tiếp tục. Nếu F5 chưa sẵn sàng, Agent chờ ngắn rồi thử lại. Giữ lượt Enter đã ghi nhận và không gửi lại thao tác chưa rõ kết quả. Số lỗi đã phục hồi không tự kết thúc phiên; Pause/Stop và các giới hạn phiên vẫn có hiệu lực.

Hybrid giữ cơ chế chọn một đường xử lý phù hợp cho mỗi yêu cầu. Bản này cải thiện luồng tương tác dùng chung, không thêm bước kiểm duyệt nội dung giữa hai bộ não.
