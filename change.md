# 📋 Changelog - The CompanyS

All notable changes, new features, improvements, and bug fixes across releases of **The CompanyS** are documented in this file.

---

## [Version 1.5.34] - 2026-12-26

### Khắc phục Triệt để Tăng vọt CPU Khi Mở Hộp thoại & Tối ưu Hiệu năng Dựng hình Giao diện
- **Khắc phục triệt để tình trạng tăng vọt CPU (80–90%) khi mở hộp thoại trên cả 3 chủ đề (Tối, Sáng, Ấm):** Giải quyết tận gốc hiện tượng tải xử lý tăng đột biến mỗi khi mở hộp thoại **Thêm tài khoản** (Antigravity) và toàn bộ các hộp thoại hay cửa sổ nổi khác trong ứng dụng, đặc biệt cải thiện rõ rệt trên Windows 10 và các máy sử dụng tăng tốc đồ họa cơ bản hoặc dựng hình phần mềm.
- **Tự động tạm dừng dòng trích dẫn ở đáy cửa sổ khi có hộp thoại hiển thị:** Tự động tạm dừng chuyển động dòng trích dẫn ở đáy cửa sổ bất cứ khi nào có hộp thoại hoặc cửa sổ nổi đang mở (bao gồm cả trường hợp mở nhiều hộp thoại lồng nhau) và tiếp tục chạy mượt mà ngay từ đúng vị trí cũ khi đóng hết hộp thoại, đồng thời giữ nguyên không ảnh hưởng đến trải nghiệm di chuột xem chú thích.
- **Loại bỏ hiệu ứng làm mờ nền nặng, chuyển sang lớp phủ tối sạch đồng bộ:** Loại bỏ lớp hiệu ứng làm mờ nền tiêu tốn tài nguyên khi mở hộp thoại và thay bằng nền tối sạch đồng bộ với cửa sổ đóng ứng dụng và cửa sổ cập nhật, giúp thao tác di chuột và cuộn danh sách bên trong hộp thoại luôn nhẹ nhàng và phản hồi tức thì trên cả Windows, macOS và Linux.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows (MSI), gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.33] - 2026-12-24

### Ma trận Đầy đủ 25 Gói Codex & 46 Hạng Antigravity, Tự chữa lành Tài khoản Miễn phí & Tự động Chuyển Tài khoản Thông minh
- **Hỗ trợ trọn bộ 25 gói cước Codex, bảng màu 5 nhóm rõ ràng & ma trận tự động chuyển 3 lớp ưu tiên:** Nhận diện chuẩn xác đầy đủ các gói cước Codex (cá nhân, nhóm, doanh nghiệp, trả theo mức sử dụng, giáo dục, nghiên cứu và miễn phí) với nhãn gọn gàng theo 5 nhóm màu trực quan, hiển thị trung thực `--` khi chưa xác định thay vì gán nhầm gói miễn phí; hợp nhất luồng đọc hạn mức và kiểm tra thực tế trước khi chuyển, phân biệt rõ tài khoản doanh nghiệp/trả theo mức sử dụng còn tín dụng hay bị chạm giới hạn chi tiêu kèm chú thích chi tiết khi di chuột, đồng thời áp dụng thứ tự ưu tiên cứng 3 lớp khi tự động chuyển tài khoản (gói trả phí hạn mức cố định trước, kế đến gói trả theo mức sử dụng, cuối cùng mới dự phòng sang gói miễn phí).
- **Ma trận 46 hạng tài khoản Antigravity, thứ hạng 9 bậc thống nhất & cơ chế bảo vệ chi tiêu gói PAYG:** Nhận diện đầy đủ 46 hạng tài khoản Antigravity (cá nhân, đội nhóm, doanh nghiệp và trả theo mức sử dụng) qua 8 nhãn màu riêng biệt (`ULTRA`, `TEAM+`, `PRO`, `TEAM`, `BIZ`, `PAYGO`, `PLUS`, `FREE`) cùng trạng thái `--`; hợp nhất bảng xếp hạng 9 bậc cho tự động chuyển tài khoản kèm lớp bảo vệ chi tiêu giúp tài khoản gói khởi đầu ưu tiên dùng hết các gói trả phí cố định trước khi chuyển sang gói trả phí theo mức sử dụng (`PAYGO`).
- **Tự động chữa lành một chạm cho tài khoản Antigravity miễn phí & chuẩn hóa quy trình đọc hạn mức 3 bước:** Tự động phát hiện và phục hồi chỉ trong một nhịp đối với các tài khoản miễn phí gặp lỗi không tương thích điều khoản ứng dụng, lưu bền vững trạng thái đã phục hồi để ngăn tái nhiễm lỗi mà không cần đăng nhập lại hay làm ảnh hưởng tài khoản doanh nghiệp; thống nhất quy trình lấy hạn mức 3 bước cho mọi hạng tài khoản, giữ nghiêm ranh giới lỗi xác thực/quyền truy cập (`401`/`403`) và nhận diện chính xác số dư còn lại để không báo nhầm `0%` trên tài khoản trả theo mức sử dụng.
- **Tách bạch trạng thái khóa Claude theo chu kỳ & chú thích hạng tài khoản khi di chuột trên thẻ Antigravity:** Hiển thị tách biệt rõ ràng giữa trạng thái khóa riêng chu kỳ tuần (`-- | [LOCKED]`) và khóa cả hai chu kỳ (`[LOCKED] | [LOCKED]`) cho dòng model Claude; bổ sung khung chú thích khi di chuột lên nhãn gói Antigravity để xem tên hạng gốc chính xác (và tự ẩn sạch khi trạng thái là `--`), đồng thời cập nhật bổ sung nguyên tắc tư duy thiết kế từ kiến trúc xuống mã nguồn trong tài liệu kỹ năng Kiến trúc sư tích hợp sẵn của Phòng Phần mềm.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows (MSI), gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.32] - 2026-12-24

### Hiển thị Hạn mức Tháng cho Tài khoản Codex Miễn phí, Gia cố OAuth 0.180+ & Dò tìm Nhị phân Chuẩn 3 Hệ điều hành
- **Hiển thị chuẩn xác hạn mức theo tháng (`Tháng` / `Month`) cho tài khoản Codex gói Miễn phí:** Thiết kế thanh hạn mức đơn gọn gàng trên cùng kích thước thẻ chuẩn, hiển thị đầy đủ phần trăm còn lại, thời gian đếm ngược và đồng bộ mượt mà giữa ngôn ngữ Tiếng Việt/Tiếng Anh cũng như chủ đề Sáng/Tối/Ấm; tự động giữ nguyên chế độ hiển thị đúng khi gặp lỗi mạng tạm thời và ưu tiên dùng tài khoản trả phí trước khi dự phòng sang tài khoản miễn phí lúc tự động chuyển tài khoản.
- **Làm mới hạn mức chống gọi trùng, tách luồng kiểm tra tín dụng đặt lại & cách ly lỗi quyền truy cập (`403`):** Hợp nhất các yêu cầu làm mới phiên đăng nhập đồng thời để tránh xung đột mã xác thực; tách hoàn toàn quá trình kiểm tra tín dụng đặt lại (Reset Credits) khỏi thời điểm khởi động và tự nhường khi đang làm mới hạn mức chính; tự động cách ly an toàn lỗi từ chối quyền truy cập (`403`) và nhận diện linh hoạt máy chủ xác thực theo cấu hình phiên để giữ dữ liệu hạn mức ổn định.
- **Gia cố đăng nhập OAuth tương thích Codex `0.180+` & thông báo lỗi song ngữ không lộ thông tin nhạy cảm:** Bổ sung cơ chế tự thử lại thông minh khi hoàn tất đăng nhập trên Codex phiên bản mới, đồng thời phân loại rõ ràng các sự cố thường gặp (trùng cổng cục bộ, hạn chế không gian làm việc, lỗi trao đổi phiên hoặc lỗi lưu tài khoản) bằng thông báo song ngữ Việt/Anh dễ hiểu mà tuyệt đối không ghi hay hiển thị dữ liệu nhạy cảm.
- **Dò tìm chính xác tệp thực thi Codex gốc trên cả 3 hệ điều hành, ổn định vòng đời hộp thoại & làm mới ưu tiên sau OAuth:** Nâng cao độ chính xác khi nhận diện đường dẫn ứng dụng Codex trên Windows, macOS và Linux; bảo đảm đóng/mở hộp thoại đăng nhập nhiều lần luôn sạch sẽ, giải phóng cổng mạng tức thì, tự phục hồi nền kèm nút thử lại khi cần và lập tức làm mới ưu tiên thẻ tài khoản ngay sau khi xác thực OAuth thành công.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows (MSI), gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.31] - 2026-12-23

### Đồng bộ Toàn diện Giao thức Antigravity Mới, Xác thực Một Nút Bấm Thông minh & Nhất quán Đa nền tảng
- **Chuẩn hóa toàn diện giao thức kết nối & đăng nhập OAuth cho Antigravity trên cả 3 hệ điều hành:** Tự động nhận diện đồng bộ thông tin bản dựng Antigravity đang cài trên Windows, macOS và Linux; chuẩn hóa tiêu đề kết nối, cấu trúc dữ liệu gửi đi và loại bỏ hoàn toàn các thông số cũ để tương thích bền vững với phiên bản Antigravity Desktop mới nhất.
- **Tối ưu luồng đăng nhập OAuth đa bậc quyền & nạp thông tin dự án 2 giai đoạn:** Áp dụng thang quyền truy cập tự động theo từng loại tài khoản (cá nhân và doanh nghiệp) kèm cơ chế nạp thông tin gói cước và đăng ký dự án 2 giai đoạn chính xác, giúp kiểm tra hạn mức và trạng thái tài khoản ổn định hơn.
- **Lưu trữ phiên đăng nhập đầy đủ & đồng bộ hai chiều giữa Antigravity Desktop và Antigravity dòng lệnh (`agy CLI`):** Bảo toàn trọn vẹn các cờ kích hoạt dịch vụ và trạng thái xác thực khi lưu/chuyển tài khoản, đồng thời tự động đồng bộ lại phiên đang hoạt động sau khi đăng nhập thành công mà không làm mất phiên đăng nhập mới.
- **Phân loại chính xác trạng thái xác minh, giấy phép & tự hoàn trả an toàn khi chuyển tài khoản bị từ chối:** Nhận diện chi tiết các trạng thái tài khoản cần xác minh bổ sung, thiếu giấy phép hoặc không đủ điều kiện ngay sau khi đăng nhập và trong quá trình vận hành; tự động hoàn trả nguyên trạng phiên trước đó nếu chuyển tài khoản bị từ chối xác thực và cách ly an toàn khỏi tự động chuyển tài khoản để loại bỏ hoàn toàn vòng lặp đăng nhập OAuth vô hạn.
- **Thao tác đăng nhập lại & xác minh hợp nhất trên một nút bấm `[Cần OAuth]` / `[Need OAuth]` duy nhất:** Thống nhất luồng xác thực trên một nút bấm quen thuộc (bao gồm cả thẻ đang hoạt động cần xác minh bổ sung); tự động mở đúng trình duyệt xác minh trên cả Windows, macOS và Linux, theo dõi nền tự động khi người dùng hoàn tất xác minh và hiển thị thông báo trạng thái song ngữ Việt/Anh kèm che ẩn địa chỉ email riêng tư.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows (MSI), gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.30] - 2026-12-22

### Tự động Ủy quyền Liên luồng cho Codex Desktop & Theo dõi Tự kích hoạt lại Theo Phiên bản Đa nền tảng
- **Tự động áp dụng quy tắc ủy quyền tối cao cho công cụ gửi tin nhắn liên luồng của Codex Desktop:** Các luồng làm việc con được mở theo ủy quyền của người dùng nay có thể tự động xác nhận và báo cáo tiến độ hoặc kết quả về đúng luồng điều phối mà không bị khựng lại hỏi xác nhận lại, giúp quá trình phối hợp đa luồng diễn ra liền mạch.
- **Bám trực tiếp vào bản Codex Desktop đang cài trên cả 3 hệ điều hành mà không tách bản sao đóng băng:** Hệ thống áp dụng trực tiếp trên bản Codex Desktop đang có trên Windows, macOS và Linux, bảo toàn 100% tính năng mới mỗi khi Codex cập nhật đồng thời vẫn hoàn toàn an toàn khi dùng Codex dòng lệnh độc lập.
- **Tự động theo dõi lịch sử phiên bản Codex & hoàn trả sạch khi gỡ cài đặt:** Bổ sung cơ chế tự động theo dõi lịch sử phiên bản Codex ngay khi cài đặt, cập nhật, khởi động ứng dụng và kiểm tra nền định kỳ để tự kích hoạt lại ngay khi Codex nâng cấp phiên bản mới hoặc thay đổi cấu hình, đồng thời hoàn trả sạch nguyên trạng ban đầu khi gỡ cài đặt.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows (MSI), gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.29] - 2026-12-22

### Tự phục hồi Xung đột Không gian Làm việc Codex, Bảo vệ Phiên OAuth Mới & Xác thực lại Trực tiếp trên Thẻ
- **Tự động phát hiện và phục hồi xung đột liên kết không gian làm việc Codex khi khởi động lại và chuyển tài khoản:** Hệ thống tự động đối chiếu và tự chữa lành các tệp liên kết không gian làm việc bị lệch sau khi khởi động lại ứng dụng hoặc chuyển đổi giữa nhiều không gian làm việc cùng địa chỉ email, loại bỏ triệt để lỗi xung đột định danh khi hoàn tất xác thực.
- **Bảo vệ toàn vẹn phiên OAuth mới thêm chờ kích hoạt qua các lần khởi động lại và chuyển tài khoản:** Khi người dùng vừa đăng nhập OAuth thành công một tài khoản hoặc không gian làm việc Codex mới nhưng chưa chuyển sang sử dụng, thông tin xác thực mới này được bảo vệ nghiêm ngặt để không bị phiên cũ đang lưu trên máy ghi đè nhầm khi khởi động lại ứng dụng hoặc chuyển đổi qua lại giữa các không gian làm việc khác.
- **Tự động xác thực lại (Reauth) theo đúng email/không gian làm việc và nút bấm trực tiếp `[Cần OAuth]` / `[Need OAuth]` ngay trên thẻ Codex:** Khi tài khoản Codex bị hết hạn phiên hoặc mất quyền truy cập, vị trí thao tác chuyển đổi trên thẻ tự động hiển thị nút `[Cần OAuth]` (hoặc `[Need OAuth]` ở giao diện Tiếng Anh) cho phép bấm mở thẳng hộp thoại xác thực lại tự động đúng tài khoản và không gian làm việc đó; đồng thời ẩn công tắc chuyển đổi và tạm khóa làm mới/đặt lại hạn mức trong trạng thái chưa xác thực để tránh thao tác nhầm.
- **Nhận diện chính xác thẻ đang hoạt động theo từng không gian làm việc & đồng bộ tức thì nhãn gói cước và hạn mức ngay lần hiển thị đầu tiên:** Nâng cao độ chính xác khi nhận diện tài khoản Codex đang hoạt động theo đầy đủ danh tính email, mã không gian làm việc và dấu vân tay thông tin xác thực trên cả Windows, macOS và Linux; đồng thời bảo đảm nhãn gói cước và thanh hạn mức được đồng bộ chính xác ngay từ lần hiển thị đầu tiên mà không lưu nhầm dữ liệu cũ từ thẻ khác.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.28] - 2026-12-21

### Khắc phục Triệt để Lỗi Khởi động Codex Khi Chuyển Tài khoản & Đồng bộ Bảo vệ 3 Lớp Đa nền tảng
- **Khắc phục triệt để lỗi khởi động Codex khi chuyển tài khoản trên Windows và đồng bộ ưu tiên ứng dụng Desktop trên cả 3 hệ điều hành:** Giải quyết tận gốc sự cố ứng dụng Codex báo lỗi khởi động khi chuyển tài khoản do xung đột phiên bản với bản dòng lệnh cài ngoài. Trên Windows, hệ thống ưu tiên đúng bộ thực thi đi kèm gói ứng dụng Codex (tái sử dụng trực tiếp không sao chép lại khi không thay đổi, hoặc đồng bộ nguyên tử đầy đủ cả bộ công cụ hỗ trợ đi kèm); trên macOS và Linux, hệ thống ưu tiên gói ứng dụng Codex Desktop trước các bản dòng lệnh ngoài và thiết lập đường dẫn thực thi nhất quán trên cả 3 hệ điều hành.
- **Kiểm tra khả năng hỗ trợ tham số theo phiên bản thực tế & lưu đệm tăng tốc khởi động:** Trước khi truyền tham số khởi chạy tích hợp mở rộng, hệ thống tự động kiểm chứng khả năng tương thích của phiên bản Codex đang dùng và lưu đệm kết quả bền vững để giữ tốc độ khởi động tức thì; các tham số không được hỗ trợ sẽ được tự động bỏ qua an toàn thay vì làm gián đoạn ứng dụng Codex.
- **Cơ chế tự động thử lại an toàn lúc khởi động không gián đoạn phiên làm việc:** Nếu xảy ra lỗi từ chối tham số bổ sung ngay khi khởi chạy, hệ thống tự động hủy thông báo lỗi giả, làm mới bộ đệm tương thích, khởi chạy lại sạch đúng một lần với tham số gốc và phát lại nguyên vẹn khung khởi tạo ban đầu để giữ kết nối ổn định và hoàn tất tự động tiếp tục cuộc trò chuyện mà không bị treo.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.27] - 2026-12-21

### Tự động Phục hồi Toàn diện Không Cần Thao tác cho Codex & Tăng cường Độ ổn định Đa nền tảng
- **Tự động phát hiện và tự phục hồi sự cố phiên Codex hoàn toàn âm thầm (không cần nút bấm hay biểu ngữ chặn):** Khi quá trình chuyển tài khoản Codex trước đó bị gián đoạn đột ngột, gặp lỗi tệp cấu hình/phiên đăng nhập hoặc còn sót tệp nhật ký chuyển đổi dang dở, ứng dụng nay tự động dọn dẹp và phục hồi trạng thái sạch ngay lúc khởi động và trong quá trình vận hành mà không làm gián đoạn hay khóa giao diện người dùng.
- **Bảo toàn 100% tài khoản bên thứ ba & tự động lưu trữ tài khoản trước đó chưa đăng ký:** Khi người dùng đăng nhập trực tiếp một tài khoản Codex bên ngoài hoặc ứng dụng phát hiện tài khoản cũ chưa có trong danh sách quản lý, hệ thống tự động lưu giữ an toàn toàn bộ thông tin tài khoản đó thay vì ghi đè hay làm mất phiên đăng nhập.
- **Tự động phục hồi nền khi hệ điều hành tạm khóa tệp & dọn dẹp OAuth không khóa giao diện:** Bổ sung vòng lặp tự phục hồi chạy nền khi tệp dữ liệu bị ứng dụng khác tạm khóa và cơ chế tự động thử lại khi dọn dẹp phiên đăng nhập OAuth bị hủy, bảo đảm thẻ Codex và tính năng thêm/chuyển tài khoản luôn sẵn sàng hoạt động trơn tru.
- **Tăng cường độ ổn định vòng đời ứng dụng Codex trên cả 3 hệ điều hành & nhật ký chẩn đoán minh bạch:** Hoàn thiện cơ chế quản lý đóng/mở ứng dụng Codex Desktop nhất quán trên Windows, macOS và Linux, đồng thời ghi nhận nhật ký chẩn đoán rõ ràng khi phát sinh lỗi khởi tạo nghiêm trọng để hỗ trợ xử lý sự cố nhanh chóng.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.26] - 2026-12-20

### Ma trận Hạn mức Antigravity theo Chu kỳ 5h / Tuần, Loại bỏ Dữ liệu Dự phòng & Hoàn thiện Chuyển đổi Ngôn ngữ
- **Phân loại hạn mức Antigravity hoàn toàn theo chu kỳ thực tế và loại bỏ danh sách tên model cố định:** Hệ thống phân loại và tự động chuyển tài khoản trên Antigravity nay vận hành hoàn toàn dựa trên dữ liệu chu kỳ thực tế (`5h` và theo tuần) thay vì phụ thuộc vào danh sách tên model cố định; chỉ các model mở rộng có chu kỳ riêng theo tuần mới được tách hiển thị thành dòng riêng trên thẻ tài khoản, tự động thích ứng với các model mới trong tương lai.
- **Loại bỏ cơ chế suy diễn dữ liệu dự phòng và siết chặt ranh giới theo gói tài khoản:** Loại bỏ hoàn toàn các bước tự suy diễn chéo giữa chu kỳ `5h` và chu kỳ tuần cũng như hiển thị dữ liệu gói cước cũ còn sót; tài khoản gói miễn phí chỉ hiển thị đúng hạn mức chu kỳ tuần thực tế và không tự tạo dòng model mở rộng ngoài dữ liệu trả về.
- **Tối ưu độ chính xác của chu kỳ 5h ở trạng thái cạn hạn mức & dọn sạch mã dư thừa:** Đồng bộ hóa cách nhận diện chu kỳ `5h` khi hạn mức về `0%` tương xứng với chu kỳ tuần (vẫn bảo vệ an toàn các mục bị vô hiệu hóa), đồng thời tinh gọn và loại bỏ các nhánh xử lý dư thừa trong toàn bộ luồng dữ liệu và tự động chuyển tài khoản Antigravity.
- **Cập nhật tức thì trạng thái danh sách trống khi đổi ngôn ngữ Tiếng Việt ↔ Tiếng Anh:** Sửa lỗi dòng thông báo khi chưa tìm thấy tài khoản Google trên Chrome không tự cập nhật ngay lúc chuyển đổi ngôn ngữ giữa Tiếng Việt và Tiếng Anh, bảo đảm đồng bộ giao diện tức thì không cần khởi động lại.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.25] - 2026-12-19

### Khôi phục Chuyển tài khoản Tự động & Thủ công cho Codex Bản mới trên Cả 3 Hệ điều hành
- **Chuyển tài khoản tự động và thủ công liền mạch trên Codex bản mới nhất:** Khôi phục hoàn toàn tính năng tự động chuyển tài khoản và chuyển tài khoản thủ công cho ứng dụng Codex trên cả Windows, macOS và Linux; tự động tiếp nối cuộc trò chuyện đang chạy sau khi đổi tài khoản mà không cần thao tác thủ công.
- **Nhận diện phiên trò chuyện, cảnh báo chế độ dự phòng & tương thích ngược đầy đủ:** Tự động nhận diện phiên trò chuyện đang hoạt động và hiển thị cảnh báo rõ ràng ngay trên giao diện nếu ứng dụng Codex buộc phải khởi động ở chế độ dự phòng; đồng thời bảo đảm độ ổn định khi chuyển tài khoản ở chế độ dòng lệnh và giữ trọn khả năng tương thích ngược với các phiên bản Codex cũ hơn.
- **Khởi động lại tiến trình Codex êm mượt & nâng cao độ ổn định kiểm thử nội bộ:** Tối ưu quá trình đóng và khởi động lại tiến trình Codex gọn gàng (không nháy cửa sổ đen, đóng sạch không treo tiến trình nền), đồng thời tăng cường độ ổn định và tính độc lập cho bộ kiểm tra tự động nội bộ.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.24] - 2026-12-17

### Cập nhật Một chạm Tức thì & Giao diện Tiến trình Cài đặt Trực quan trên Cả 3 Hệ điều hành
- **Cập nhật một chạm tức thì, không hỏi xác nhận rườm rà:** Nhấn nút Cập nhật trên thanh tiêu đề sẽ bắt đầu quá trình cài đặt ngay lập tức trong một lần bấm (bỏ qua hộp thoại hỏi xác nhận), đồng thời luôn hiển thị rõ ràng tiến trình cài đặt trên cả Windows, macOS và Linux.
- **Hiển thị trực tiếp cửa sổ cài đặt chuẩn trên Windows:** Khi tự động cập nhật trên Windows, ứng dụng hiển thị trực tiếp cửa sổ tiến trình cài đặt chuẩn của Windows Installer và tự khởi động lại đúng một lần duy nhất sau khi cài đặt xong.
- **Màn hình tiến trình cập nhật trực quan trên macOS và Linux:** Hiển thị màn hình tiến trình ngay trong ứng dụng — tự động đồng bộ chủ đề Sáng/Tối/Ấm và ngôn ngữ Tiếng Việt/Tiếng Anh — xuyên suốt các bước kiểm tra, giải nén và chuẩn bị gói cài đặt; bảo toàn tuyệt đối dữ liệu tài khoản và nhật ký trước khi hoàn tất và khởi động lại; đồng thời tự động dọn dẹp tập tin tạm còn sót nếu quá trình trước bị gián đoạn. Nếu bước chuẩn bị gặp sự cố, ứng dụng vẫn được giữ mở kèm thông báo lỗi rõ ràng để người dùng đóng và tiếp tục sử dụng an toàn.
- **Hộp thoại báo lỗi chuẩn hệ điều hành cho macOS và Linux:** Bổ sung cảnh báo lỗi trực tiếp bằng hộp thoại chuẩn của hệ điều hành trên macOS và Linux trong trường hợp phát sinh sự cố sau khi ứng dụng đã đóng để hoàn tất cập nhật và khởi động lại.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.23] - 2026-12-17

### Nâng cấp Quy trình Thảo luận Kiến trúc 4 Nhịp & Quy tắc Phòng chống Tái diễn Lỗi
- **Quy trình thảo luận kiến trúc 4 nhịp rõ ràng và mạch lạc hơn:** Nâng cấp quy trình trao đổi kiến trúc tích hợp trong phòng phần mềm từ 2 nhịp lên 4 nhịp cụ thể (thống nhất kiến trúc tổng thể, trao đổi phương án triển khai, tổng hợp đầy đủ nội dung thảo luận theo yêu cầu, và chốt phê duyệt chính thức), giúp phân loại yêu cầu chính/phụ/bổ sung, theo dõi đầy đủ từng vấn đề, điểm nghẽn và quyết định đã thống nhất hoặc còn đang bàn bạc mà không bỏ sót trước khi bước vào thiết kế chi tiết.
- **Bổ sung nguyên tắc chuyển hóa lỗi thành bài kiểm thử tự động:** Cập nhật quy chuẩn thực thi cho vai trò lập trình viên trong phòng phần mềm, yêu cầu mọi lỗi phát sinh khi xử lý đều phải được chuyển thành kịch bản kiểm thử tự động tương ứng để ngăn lỗi cũ tái diễn ở các bản cập nhật sau.
- **Cải thiện độ ổn định tự động khi cập nhật tài liệu quy trình:** Hoàn thiện cơ chế đối chiếu tự động của bộ kiểm tra nội bộ nhằm đảm bảo các thay đổi tài liệu hướng dẫn và quy trình làm việc luôn nhất quán và ổn định xuyên suốt.
- **Gói cài đặt phát hành:** Bao gồm bộ cài đặt cho Windows, gói cài đặt cho Linux (64-bit và ARM64), gói ứng dụng cho macOS (Apple Silicon và Intel), tập lệnh cài đặt nhanh, bảng mã kiểm tra toàn vẹn và nhật ký thay đổi. **Lưu ý:** Tính năng tích hợp trực tiếp trên màn hình macOS hiện vẫn đang chờ kiểm chứng thực tế trên máy Mac.

---

## [Version 1.5.22] - 2026-12-17

### Consistent New AI Model Recognition & Safer Auto-Switch Account Ranking
- **Consistent recognition of new AI models across Antigravity cards and Auto-Switch:** Account-card lock/unlock indicators and automatic account switching now recognize newly introduced AI models (including models with completely new names) using the same unified rules, preventing Auto-Switch from choosing a backup account that does not support your active model.
- **No false "LOCKED" status during temporary quota interruptions:** When quota data is temporarily outdated or interrupted for newly introduced models, Antigravity keeps the status safely undetermined instead of falsely marking the model as locked.
- **More accurate Auto-Switch backup priority on Antigravity and Codex:** Hardened account ranking when choosing the next backup account so entries with missing or unavailable weekly quota information are handled safely and never jump ahead of accounts with valid weekly quota data.
- **Release packages:** Windows MSI installer (`The_CompanyS_1.5.22-windows-amd64.msi`), Linux x64/ARM64 packages, macOS Apple Silicon/Intel packages, installation script, unified checksum file, and changelog. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.21] - 2026-12-16

### Full Antigravity 44.9.1+ Compatibility, Smoother Instant Account Switching, Accurate Quota Sync & Smarter Auto-Switch
- **Full support for the latest Antigravity 44.9.1+ & Antigravity CLI sign-in format:** Seamlessly captures, signs in, and switches accounts across Windows, macOS, and Linux for both the new unified Antigravity sign-in format and existing saved accounts—automatically keeping stored sessions clean and consistent without disturbing previously added accounts.
- **Updated sign-in and background refresh for `[Needs OAuth]` accounts:** Clicking `[Needs OAuth]` now signs in using the updated Antigravity sign-in flow and refreshes account access automatically in the background while maintaining complete compatibility with older accounts.
- **Faster, smoother account switching with in-place session refresh:** When Antigravity is running, switching accounts now updates the active session directly in place whenever supported—avoiding disruptive restarts, keeping window focus steady until your conversation resumes, and falling back safely to a clean, rate-limited restart with thorough background-process cleanup on older versions.
- **Accurate quota tracking for standard & enterprise accounts:** Updated quota and model availability checks to stay in sync with the latest Antigravity release, ensuring live quota cards load reliably for both personal and enterprise Google Cloud accounts.
- **Prevents accidental double-switching during Auto-Switch:** Refined automatic failover tracking so a single quota-limit event never triggers two consecutive account switches after an in-place session refresh.
- **Stronger production safety guidance in the built-in Engineer workflow:** Updated the bundled Company Software Room Engineer workflow guidelines to require strict production-target hygiene and clearer deployment boundary checks.
- **Release packages:** Windows MSI installer (`The_CompanyS_1.5.21-windows-amd64.msi`), Linux x64/ARM64 packages, macOS Apple Silicon/Intel packages, installation script, unified checksum file, and changelog. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.20] - 2026-12-15

### Windows 11 Codex OAuth Native Discovery, Lazy MSIX Staging Fallback, 3-Layer Grandchild Cleanup & Zero-Secret Diagnostics
- **Multi-source native Windows `codex.exe` discovery & strict wrapper ban (`internal/platform/paths`, `internal/engines/codex/connector`):** Discovers native `codex.exe` binaries across 6 direct Windows priority tiers (`CODEX_CLI_PATH`, `%LOCALAPPDATA%\OpenAI\Codex\bin`, `.codex\packages\app-server-daemon\releases`, Node/Bun vendor installations across `npm`/`pnpm`/`fnm`/`nvm`/`Volta`/`bun`, IDE extensions `.vscode`/`.vscode-insiders`/`.cursor`/`.antigravity`/`.windsurf` matching `openai.chatgpt-*`, and `.codex\plugins\.plugin-appserver` / `.cargo\bin`) while resolving `.cmd`/`.bat` shims to their native `.exe` targets and strictly refusing raw `.cmd`/`.bat`/`.ps1` execution on Windows.
- **Lazy Tier-7 MSIX staging outside `accounts_store` & multi-candidate OAuth failover (`internal/engines/codex/connector/msix_stage_windows.go`, `internal/engines/codex/manager/oauth_manager.go`):** Detects installed Microsoft Store / MSIX `openai.codex_*` packages via read-only Win32 Registry lookup (with running `ChatGPT.exe` fallback) and lazily stages `codex.exe` via atomic file copy (`credentialio.AtomicCopyFile`) into `%LOCALAPPDATA%\The_CompanyS\cache\codex_bin` (strictly outside `accounts_store`) only when direct candidates are absent or fail, automatically failing over across candidates without touching active `~/.codex/auth.json` credentials.
- **3-layer OAuth process-tree cleanup & hardened `CandidateHome` removal (`internal/platform/proc`, `internal/platform/credentialio`, `internal/engines/codex/connector/oauth_client.go`, `internal/engines/codex/manager/oauth_manager.go`):** Disables `[features] plugins = false` inside isolated `CandidateHome\config.toml`, runs `codex.exe app-server` inside a cross-platform `ProcessTree` (Windows Job Object with `KILL_ON_JOB_CLOSE` + Toolhelp32 descendant fallback; Unix process group `-pgid` `SIGTERM -> SIGKILL`) terminated on every exit/cancel path, and removes `CandidateHome` via hardened `credentialio.RemoveAll` (extended `\\?\` long-path handling, read-only attribute clearing, reparse-point safety, and bounded transient-lock retries) to eliminate spurious `RecoveryRequired` locks on repeated cancel/reopen cycles.
- **Actionable Codex OAuth error codes, in-modal Retry (`Thử lại`), zero-secret diagnostic logging & read-only `--probe-platform` (`internal/engines/codex/manager/oauth_diag.go`, `internal/core/i18n`, `ui/codex`, `cmd/switcher/main.go`):** Surfaces localized bilingual failure reasons with explicit error codes (`CODEX_BINARY_NOT_FOUND`, `CODEX_WRAPPER_REJECTED`, `CODEX_MSIX_STAGE_FAILED`, `CODEX_APP_SERVER_START_FAILED`, `CODEX_LOGIN_RPC_FAILED`, etc.) and an in-modal **Retry** (`Thử lại`) button for initialization failures, records redacted rotating diagnostics to `codex_oauth_diag.log` (`256 KiB` rotation, zero secrets/tokens), and extends read-only `--probe-platform` with `codexBinarySource` and `codexMsixAvailable` telemetry with zero cache side effects.
- **Release packages:** Canonical installers (`The_CompanyS_1.5.20-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel), installation script (`install.sh`), unified checksum file (`checksums.txt`), and changelog (`change.md`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.19] - 2026-12-10

### Mandatory `[The CompanyS]` & `[<Lane>]` Output Prefix Header in `ceo-kit` Managed Context
- **Prepended mandatory 2-line opening header rule to `AGENTS.md` and `CLAUDE.md` managed blocks (`internal/company/software_room/aicontext/render.go`):** Updates `ceo-kit init` and automatic CLI/MCP workspace context synchronization so the `ceo-kit` managed block starts with the mandatory 2-line opening header rule—`[The CompanyS]` on line 1 and `[<Lane>]` on line 2 when operating inside an assigned CEO-Kit lane (omitting line 2 when outside an assigned lane)—giving every AI session unambiguous workspace identity and lane visibility without conflicting with lane handoff protocol openers (`UNDERSTOOD`, `NOT UNDERSTOOD`, `[VERDICT: ...]`).
- **Release packages:** Canonical installers (`The_CompanyS_1.5.19-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel), installation script (`install.sh`), unified checksum file (`checksums.txt`), and changelog (`change.md`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.18] - 2026-12-07

### Software Room Step 5 CEO Handoff Wording Fix
- **Corrected Step 5 CEO handoff prompt in Software Room Architect Workflow guides (`en/03_architect_workflow.md` & `vi/03_architect_workflow.md`):** Updates the embedded bilingual Step 5 handoff instruction to `"Send to CEO and request implementation"` (EN) and `"Gửi CEO, yêu cầu triển khai"` (VI), removing the erroneous `"the coder lane"` / `"gọi coder"` wording so users trigger the full CEO orchestration pipeline instead of bypassing straight to the Coder lane.
- **Release packages:** Canonical installers (`The_CompanyS_1.5.18-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel), installation script (`install.sh`), unified checksum file (`checksums.txt`), and changelog (`change.md`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.17] - 2026-12-05

### Visual Product & Architecture Illustrations in Public READMEs, Zero-Code Image Publishing & Legacy Alias Sunset
- **Visual product & architecture illustrations (`assets/readme/*`):** Embeds 4 high-clarity static illustrations across `README.md`, `README_EN.md`, and `README_VN.md`—highlighting the unified **The CompanyS** main interface (`app_home.png`), the **CEO-Kit** multi-agent execution battle formation & lane coordination matrix (`ceo_workflow.png`), the orchestration architecture diagram (`ceo_architecture.png`), and the **Accounts Manager** multi-account quota dashboard (`accounts_manager.jpg`).
- **Zero-Code public image publishing & strict allowlist gates:** Upgrades `scripts/publish_release_github.ps1` (`Get-ReadmeStaticImagePaths`, `Assert-ReadmeReleasePolicy`, `Assert-ZeroCodeReleaseTree`) and `internal/core/version` test suites to verify cross-README image parity and bundle strictly whitelisted lowercase static images under `assets/readme/` into the public Zero-Code release repository with zero source-code exposure and zero broken image links.
- **Completion of `1.5.14`–`1.5.16` legacy alias sunset:** Retires temporary `AS_Auto_Switcher_*` compatibility alias packages now that the 3-version migration bridge (`1.5.14`–`1.5.16`) has completed, streamlining releases from `v1.5.17` onward to canonical `The_CompanyS` packages only.
- **Release packages:** Canonical installers (`The_CompanyS_1.5.17-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel), installation script (`install.sh`), unified checksum file (`checksums.txt`), and changelog (`change.md`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.16] - 2026-12-05

### Dual-Feature Product Documentation (`Company` & `Accounts Manager`) & Single-Changelog SSOT Release Gates
- **Restructured dual-feature `README` documentation (`README.md`, `README_EN.md`, `README_VN.md`):** Highlights both core pillars of **The CompanyS**—**Company (`CEO-Kit` — Multi-Agent AI Orchestration)** (bundled `ceo-kit` CLI & MCP server, 9 specialist lanes, interactive 4-tab Software Room guide) and **Accounts Manager** (instant `t = 0` quota sync, 3-stage Anti-Thrashing AutoSwitch, intuitive account grid)—alongside a clear unified desktop experience overview and step-by-step Quick Start guides for `Company`, Antigravity (5-step setup), and Codex in both English and Vietnamese.
- **Single-Changelog SSOT (`change.md` only) & clean README policy:** Removes duplicated Release History sections from `README.md`, `README_EN.md`, and `README_VN.md` so all release history lives exclusively in `change.md`, keeping all three READMEs concise, up to date on version header sync, and byte-identical between `README.md` and `README_EN.md`.
- **Fail-fast release automation & version test guards:** Enforces Single-Changelog SSOT and clean README policy gates (`Test-ReadmeDocPolicy`, `Test-ReadmeEnglishParity`, `Assert-ReadmeReleasePolicy`) directly inside `scripts/bump_version.ps1`, `scripts/publish_release_github.ps1`, and Go unit/script test suites (`internal/core/version`).
- **Release packages:** Canonical installers (`The_CompanyS_1.5.16-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel) plus the final `1.5.14`–`1.5.16` legacy auto-updater alias packages (`AS_Auto_Switcher_1.5.16-*`) for seamless upgrade from `<= 1.5.13`, installation script (`install.sh`), and unified checksum file (`checksums.txt`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.15] - 2026-12-04

### Integrated `ceo-kit` Workflow Engine, ModuleHome & 3D Raised Keycap Navigation, Company Software Room Guide UI & Auto-Update Hardening
- **Integrated `ceo-kit` multi-agent workflow engine (`cmd/ceo-kit`):** Bundles the standalone `ceo-kit` CLI and MCP server directly inside **The CompanyS** installers across Windows, macOS, and Linux, shipping embedded multi-agent workflow skills, templates, and references with automatic IDE MCP/instruction provisioning (`Antigravity`, `Codex`, `Claude Code`, ...) and unified cross-OS lifecycle management.
- **`ModuleHome` landing screen, 3D Raised Keycap tabs & `Company → Software Room` interactive guide UI:** Introduces the new `ModuleHome` landing hub, clickable `BrandHomeButton`, and tactile **3D Raised Keycap** module switcher tabs (`Accounts Manager` and `Company — Software Room`) alongside an interactive 4-tab bilingual English/Vietnamese **Software Room** guide workspace (Overview, Quick Start, Architecture & Workflow visuals, and Lanes & Commands reference with a bilingual reference-only notice in Tab 4).
- **Pre-release auto-update, legacy upgrade & provisioning hardening:** Uses native WiX v5 `<Upgrade>` clean removal for legacy `CEO Plugin` MSI installations paired with `RetireLegacyEngine` (eliminating nested `msiexec /x` `1618` hangs while preserving active IDE MCP sessions), adds per-IDE and per-shell-RC fail-isolated provisioning with `provision.log` (written outside `.app` on macOS to keep `codesign` intact), makes Windows `PATH` broadcast timeouts non-fatal, synchronizes POSIX `~/.local/bin/ceo-kit` symlinks immediately during in-place updates, and standardizes `"ceo-kit-"` Unix lock hygiene.
- **Release packages:** Canonical installers (`The_CompanyS_1.5.15-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel) plus `1.5.14`–`1.5.16` legacy auto-updater alias packages (`AS_Auto_Switcher_1.5.15-*`) for seamless upgrade from `<= 1.5.13`, installation script (`install.sh`), and unified checksum file (`checksums.txt`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.14] - 2026-12-02

### Rebrand to The CompanyS, Multi-Module Shell & 22px Module Tab Bar, 145 Shuffled Quotes & Modular Architecture Cleanup
- **Rebrand to `The CompanyS` & Rev-4 zero-data-loss Hop-1 OS cutover:** Rebrands **AS Auto Switcher** to **The CompanyS** across the desktop UI, executable (`The_CompanyS.exe` / `The_CompanyS`), installers (`The_CompanyS_1.5.14-windows-amd64.msi`, macOS `The CompanyS.app`, Linux `the-company-s`), registry/data paths, and public release repository (`CheapApp-The-CompanyS-releases`). Protects all existing accounts, credentials, and preferences with **3-layer SHA-256 verified backup & migration** (with automatic next-version backup retirement), **Hop-1 POSIX OS cutover** via a hardened single-SSOT `scripts/install.sh` (LF-only, no `eval`, curl timeouts, Linux icon/desktop cache refresh), and a **3-version compatibility alias bridge (`1.5.14`–`1.5.16`)** so existing `<= 1.5.13` installations auto-update smoothly without manual steps.
- **Multi-Module Application Shell & 22px Module Tab Bar (`[ The CompanyS ]` | `[ Accounts Manager ]`):** Introduces the Option A Multi-Module Application Shell with a compact 22px Module Tab Bar directly beneath the Topbar, separating the centered `The CompanyS` workspace from the `Accounts Manager` workspace (`Antigravity` & `Codex` tabs) inside a Keep-Alive viewport that preserves live state and quotas across switches—with contextual Topbar Mask toggle visibility, shell-owned version SSOT, footer isolation, Dark/Light/Warm theme sync, bilingual English/Vietnamese labels, and clean hover cleanup.
- **`the_life` 145 shuffled bilingual quotes & anti-repeat random startup:** Expands the ambient `the_life` quote marquee to 145 bilingual English/Vietnamese quotes backed by canonical `QuoteIdentity` mapping and cryptographically seeded (`crypto/rand`) shuffle + persisted startup state (`quote_state.json`) so every launch begins on a fresh quote without repeating the previous startup quote.
- **Repository modularization (Waves 1–5) & `ui/compat.go` / dead-code / QA cleanup:** Completes full package modularization across `internal/engines/antigravity` and `ui` (`ui/shared`, `ui/shell`, `ui/updater`, `ui/codex`, `ui/antigravity`, thin root composition), removes 16 zero-caller exported `*App` compat facades in `ui/compat.go` along with verified dead helpers/re-exports, repairs i18n tray coverage keys, and prunes 21 obsolete internal UI probes.
- **Release packages:** Canonical installers (`The_CompanyS_1.5.14-windows-amd64.msi`, Linux x64/ARM64, macOS Apple Silicon/Intel) plus `1.5.14`–`1.5.16` legacy auto-updater alias packages (`AS_Auto_Switcher_1.5.14-*`) for seamless upgrade from `<= 1.5.13`, installation script (`install.sh`), and unified checksum file (`checksums.txt`). **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.13] - 2026-11-29

### Topbar Telegram Support Button & Continuous Unfocused Quote Marquee
- **Centered Topbar Telegram support button (`Support:` / `Hỗ trợ:`):** Adds a quick-access Telegram community & support button directly in the window Topbar that opens `https://t.me/Cheap_App_group` in your default browser on click, with bilingual English/Vietnamese labels, Dark/Light/Warm theme styling, responsive compact layout on narrow windows, native Win32 titlebar drag/hit-test cutouts (`NativeFrame` and `PopupCompat`), and automatic hover/tooltip cleanup when the cursor leaves the window.
- **Continuous `the_life` quote marquee while unfocused:** Keeps the ambient quote strip scrolling smoothly while the window remains visible in the background as you work in other apps, while still pausing automatically when minimized to the Taskbar, hidden in the System Tray, resizing the window, or displaying a modal dialog.
- **Release tooling consolidation:** Consolidates the GitHub release publisher script (`scripts/publish_release_github.ps1`) cleanly under `scripts/` alongside existing release automation scripts.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.13-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.12] - 2026-11-28

### Discrete-First Windows GPU Priority & Zero-Offset Windows 10 Frameless Window Fix
- **Discrete-first GPU priority on Windows (`Discrete GPU -> Onboard iGPU -> Mesa Software`):** Exports native `NvOptimusEnablement` and `AmdPowerXpressRequestHighPerformance` flags in the Windows executable so dual-GPU laptops and hybrid desktops prioritize discrete NVIDIA/AMD GPUs first, falling back automatically to onboard integrated graphics when no discrete GPU is present and to offline Mesa3D `llvmpipe` on virtual machines.
- **Fixed Windows 10 `+31px` button/mouse click offset & modular window strategy split:** Introduces a fail-safe startup frameless mode dispatcher backed by 6 dedicated window modules—retaining native `WS_THICKFRAME | WS_CAPTION` Snap/DWM framing on Windows 11 and discrete-NVIDIA Windows 10 monitors while routing Windows 10 Intel/AMD integrated graphics, MUX-less Optimus laptop panels, virtual machines, and Remote Desktop to a zero-offset `WS_POPUP` compatibility strategy (`0px` render/click offset) with native 8-edge/4-corner border resizing, double-click titlebar maximize (including auto-hide Taskbar support), Always-on-Top, Taskbar/System Tray controls, and instant click responsiveness.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.12-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.11] - 2026-11-28

### Direct Chrome Sign-In on `[Needs OAuth]` Cards, Native Windows Frameless Surface Sync & Offline Mesa3D `llvmpipe` VM Support
- **Direct Chrome OAuth button on `[Needs OAuth]` Antigravity cards:** Turns `[Needs OAuth]` (`[Cần OAuth]`) on Antigravity cards into a clickable flat amber button that opens Google Chrome directly in the matching Chrome profile (`--profile-directory`, with automatic default-browser fallback and zero intermediate modal), completes isolated Google OAuth2 Loopback + PKCE (`S256`) sign-in with email-mismatch protection straight into the backup account store (without disturbing active `Antigravity 2.0` Desktop or `agy` CLI sessions), updates the card in place to `[Switch]` + `[ON]`, and refreshes live quota immediately (`0s`).
- **Fixed duplicate topbar & right/bottom clipping on Intel/AMD/Optimus GPUs:** Synchronizes the Win32 frameless `WGL–GLFW–Fyne` rendering surface on Windows to eliminate duplicate topbar artifacts and `(+8px, +31px)` right/bottom viewport clipping while preserving native Windows Snap, smooth border resizing, rounded corners, and instant first-click response.
- **Offline Mesa3D `llvmpipe` (`26.3.1`) fallback for Proxmox & Windows VMs:** Bundles standalone Mesa3D `llvmpipe` (`26.3.1`) offline inside the Windows `.msi` installer (`bin\mesa\opengl32.dll`) so Proxmox and Windows virtual machines without hardware OpenGL >= 2.1 launch the GUI automatically offline—with zero impact on physical-GPU PCs, automatic GPU self-healing when hardware OpenGL recovers, `Local\` single-instance fallback, and clean non-zombie startup error exit when graphics cannot initialize.
- **Clearer Codex empty-state onboarding guidance:** Replaces legacy Tab Codex empty-state placeholder text with clear English and Vietnamese onboarding instructions while preserving initialization-error notices across language switches.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.11-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.10] - 2026-11-27

### Full Antigravity CLI (`agy`) Support, Multi-Tab Terminal Recovery & Instant Baseline Quota / AI Credit Overages Failover
- **Full Antigravity CLI (`agy`) support across Windows, macOS & Linux:** Captures sessions, switches accounts manually or automatically (Proactive and Reactive AutoSwitch), and automatically continues interrupted CLI work across Windows (`Windows Terminal` and standalone Console), macOS (`Terminal.app` and `iTerm2`), and Linux—working seamlessly whether Antigravity Desktop is closed, not installed, or running side by side with the CLI on the same `Antigravity` tab.
- **Unified CLI credential sync & one-time OAuth identity resolution:** Decodes `"go-keyring-base64:"` keyring entries, keeps the `~/.gemini/antigravity-cli/antigravity-oauth-token` fallback file synchronized when present, resolves CLI account emails via one-time OAuth identity lookup persisted cleanly into the account store, reads active CLI model slugs directly from `gen_metadata`, and detects CLI quota/account limit errors (`step_type == 17`) in real time.
- **Safe multi-tab Terminal protection & ordered session relaunch:** Protects multi-tab Terminal windows and IDE host shells while stopping only active `agy` sessions, then relaunches tabs in `Children -> Standalone -> Parents` order (resuming active tasks automatically and reopening idle sessions cleanly) with natural stabilization pacing.
- **Instant switch on baseline quota refresh & AI Credit overages notices:** Classifies long-cycle plan baseline quota refresh messages (showing a refresh date/time without a short retry countdown) and `enable AI Credit overages` prompts as immediate hard quota limits (`HardImmediate`), switching to a healthy backup account right away with zero wasted retries.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.10-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.9] - 2026-11-27

### Antigravity 2.0 Session Capture, Clean First-Action Onboarding & Instant Quota Display
- **Antigravity 2.0 composite session support (Windows, macOS & Linux):** Captures and switches Antigravity 2.0 sign-in sessions across the system keyring and `~/.gemini/jetski-standalone-oauth-token` composite token storage—including large enterprise/OIDC tokens above Windows Credential Manager's 2,560-byte limit and offline account detection when Antigravity is closed—while preserving existing saved credentials on upgrade.
- **Clean cold startup & first-action session capture:** Opening AS Auto Switcher on a fresh setup starts cleanly with zero uninvited accounts imported automatically; clicking **+ Add** or **Refresh List** captures your signed-in Antigravity 2.0 session right away, updates the open Add Account dialog, and keeps Chrome-discovered `[Needs OAuth]` accounts cleanly separated from signed-in accounts.
- **Instant `0s` quota display on newly captured accounts:** Newly captured Antigravity accounts immediately fetch and display their live quota percentages without waiting for the next background refresh cycle, with quota checks staying aligned to the running Antigravity daemon version.
- **Accurate card status & offline delete protection:** Unauthenticated `[Needs OAuth]` cards are never falsely shown as active, and accounts deleted while Antigravity is closed stay removed instead of reappearing from lingering credentials.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.9-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.8] - 2026-11-26

### Close Action Popup, Dynamic System Tray & Seamless Restore
- **Choose Minimize to Tray or Exit when closing:** Clicking the close button (`X`) or pressing `Alt+F4` opens a themed popup letting you choose **Minimize to Tray** or **Exit Completely** (press `Esc` or click outside to cancel). Using the minimize button (`-`) still minimizes directly to the Taskbar.
- **Dynamic System Tray (Windows, macOS & Linux):** The tray icon appears only while the app is hidden in the system tray and disappears automatically once restored or exited. Restore your window via the tray icon or **Open Auto Switcher tool**, exit cleanly via **Exit**, and enjoy automatic quote-strip pause while hidden in the tray.
- **Restore from tray on relaunch:** Opening AS Auto Switcher while an instance is already running in the system tray or minimized to the Taskbar automatically restores and focuses the existing window without losing its maximized state.
- **Bilingual & theme-aware UI, plus Linux tray stability:** The close popup and tray menu adapt to Dark, Light, and Warm themes and switch cleanly between English and Vietnamese, with improved Linux D-Bus tray label update reliability and post-1.5.7 internal cleanup.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.8-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.7] - 2026-11-25

### Smoother Native Windows Window, Faster First-Click Response & Unified Windows Installer Naming
- **Native Windows frameless window & instant first-click response:** Dragging, edge/corner resizing, Windows Snap, maximize/restore, and Windows 11 rounded corners/dark frame now use native Windows window handling, so controls respond immediately on the first click without flickering or misclicks.
- **Minimize directly to Taskbar (System Tray removed):** Minimizing now keeps the app cleanly on the Windows Taskbar, closing the window exits cleanly, and launching a second instance restores your existing window without un-maximizing it.
- **Smoother cards, tooltips & quote strip:** Hover tooltips no longer steal clicks or leave lingering overlays; account cards update smoothly in place with lighter rendering and background saving; and the quote strip automatically pauses while minimized, hidden, inactive, or resizing.
- **Unified Windows installer naming (`AS_Auto_Switcher_1.5.7-windows-amd64.msi`):** Standardized the Windows MSI package name to match the `-os-arch` convention of Linux and macOS packages, along with stricter sequential versioning and updater verification.
- **One-time manual upgrade (Windows `1.5.6` and earlier):** Users currently on Windows `1.5.6` or older should download and run `AS_Auto_Switcher_1.5.7-windows-amd64.msi` once (all saved accounts and settings are preserved). From `1.5.7` onward, automatic in-app updates work seamlessly with the new installer filename.
- **Release packages:** Windows installer (`AS_Auto_Switcher_1.5.7-windows-amd64.msi`), Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.6] - 2026-11-24

### Faster Recovery from Account Warnings & Cleaner 2-Row Antigravity Cards
- **Instant switch on Terms of Service warnings & long quota limits:** AutoSwitch immediately detects Terms of Service warnings and long-term `429` quota exhaustion and switches to a healthy backup account right away, while keeping up to 3 automatic retries for brief `429` traffic spikes and preventing AutoSwitch from jumping back to flagged accounts.
- **Bold red `WARNING` notice on flagged cards:** Accounts flagged with a Terms of Service warning display a bold red `WARNING` line right below the quota table while keeping all action buttons intact, with card height smoothly expanding and collapsing as needed.
- **Clearer sign-in & card status handling:** Accounts returning a `401` sign-in error automatically switch to `[Needs OAuth]` so they are easy to sign back into, and the warning line is hidden whenever a card is turned off or needs sign-in again.
- **Simpler 2-row Antigravity cards:** All current Gemini models are combined into a single `Gemini` quota row so account cards stay compact with just two rows (`Gemini` and `Claude`), while automatically opening a dedicated row for any new models with separate quotas in the future.
- **Release packages:** Windows installer, Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.5] - 2026-11-23

### Clearer Release Notes
- **Easier-to-read release history:** The changelog and the release history in the README (English and Vietnamese) have been rewritten in plain language, focusing on what you see and use in the app.
- **No feature changes:** This version does not change how the app works; it only improves the release notes.
- **Release packages:** Windows installer, Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.4] - 2026-11-23

### Accurate "LOCKED" Labels on Antigravity Account Cards
- **Consistent lock display:** All quota rows (Gemini, Claude, Argon, Carbon) now follow the same rules to decide whether a model is locked, and the display is identical at startup and after every refresh.
- **No more false lock on Claude (PRO):** PRO accounts whose Claude weekly quota reaches 0% no longer show a false "LOCKED" in the 5-hour column.
- **Correct lock for unavailable models:** Gemini 4 Carbon on PRO accounts without access, and Argon/Carbon on FREE accounts, now show "-- | LOCKED" as expected.
- **Outdated data is not treated as locked:** When quota information is outdated or incomplete, the card shows "-- | --" instead of a false lock.
- **Unchanged:** Cards that are turned off, not signed in, or denied access still show "N/A | N/A".
- **Release packages:** Windows installer, Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.3] - 2026-11-22

### Smarter Auto-Continue After Switching Accounts
- **Only resumes work that was really interrupted:** After an Antigravity account switch, the app only resumes conversations that were running or stopped by a quota limit within the last 5 minutes. Finished or cancelled conversations no longer receive an unwanted "Continue..." message.
- **Correct order for multi-step tasks:** Conversations made of sub-tasks are resumed in the right order (sub-tasks first, then the main conversation).
- **Antigravity and Codex work independently:** Auto-continue for Antigravity and Codex now run fully separately, so changes to one never affect the other. Codex behavior stays exactly the same.
- **Release packages:** Windows, Linux (x64 and ARM64), macOS (Apple Silicon and Intel), installation script, and checksum file. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.2] - 2026-11-22

### Complete Releases for Windows, Linux, and macOS
- **Full package set every release:** Each release now ships installers for Windows, Linux (x64 and ARM64), and macOS (Apple Silicon and Intel) together, all verified with checksums.
- **More reliable Linux/macOS installer:** The installation script checks that a package exists for your system and verifies it before downloading, preventing failed downloads.
- **Better stability across systems:** Improved updater and overall reliability on Windows, Linux, and macOS.
- **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.5.1] - 2026-11-22

### Each Conversation Keeps Its Own Model & Faster Switching
- **Instant switch when personal quota runs out:** When Google reports that your personal quota is exhausted, the app switches accounts right away instead of wasting time on retries.
- **Each conversation keeps its model:** During retries and auto-continue, every conversation keeps the exact model it was using instead of being forced onto the default model. Conversations whose model is not available are skipped.
- **Checks every active conversation:** AutoSwitch now looks at the models of all running conversations, so a depleted model in use is no longer hidden by a healthy default model, and it prefers backup accounts that support the model you need.
- **Release packages:** Windows installer and installation script, with checksums. Windows auto-update remains fully compatible.

---

## [Version 1.5.0] - 2026-11-22

### More Accurate Quota & AutoSwitch, Plus First Steps to macOS and Linux
- **More accurate quota reading:** Better separation between 5-hour and weekly limits and between FREE and paid accounts, for both Antigravity and Codex.
- **AutoSwitch waits instead of stopping:** If backup accounts are only temporarily unavailable, AutoSwitch stays on and waits rather than shutting off.
- **Codex improvements:** Switches faster when an account requires sign-in again, skips accounts with errors, stops safely when no backup is left, and clears tasks stuck for more than 24 hours.
- **macOS and Linux support (preview):** The app, its updater, and installation packages now work on macOS and Linux, including a one-line installer that does not need administrator rights. Updates are installed more safely.
- **Release packages:** Windows installer and installation script, with checksums. Windows auto-update remains fully compatible. **Note:** Direct desktop integration on macOS is still awaiting verification on real Mac hardware.

---

## [Version 1.4.11] - 2026-11-21

### Support for Antigravity 2.34.0 and Newer
- **Works with Antigravity 2.34.0+:** The app reliably detects and connects to newer Antigravity versions while staying compatible with older ones.
- **Recognizes new models:** New models such as Gemini 4 Neon and Gemini 3.8 Flash are now identified correctly.
- **Recovers the correct active model:** When Antigravity's saved settings are out of date, the app still finds the model you are really using for AutoSwitch, retries, and auto-continue.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.10] - 2026-11-20

### Cleaner Quote Strip
- **No top border line:** The quote strip above the footer now blends smoothly into the window without a line on top, and is slightly slimmer. The divider above the status bar is kept, on all themes and both tabs.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.9] - 2026-11-20

### More Accurate Dual Quota, Standby Mode & Layout Fixes
- **More accurate 5-hour + weekly quota:** Claude quota is read correctly regardless of data order, and weekly values no longer hide an exhausted 5-hour limit.
- **Models stay tracked after switching:** Models that temporarily disappear after an in-session switch are still checked by AutoSwitch.
- **Standby wait mode:** When backup accounts exist but cannot be used yet, AutoSwitch stays on and shows a bilingual notice in the footer instead of stopping completely.
- **Layout fixes:** Footer notices are no longer cut off on first display, and switching between English and Vietnamese rearranges toolbars and account cards without overlapping.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.8] - 2026-11-19

### Smarter Backup Account Selection
- **Only compatible backups:** AutoSwitch only picks backup accounts that can use the model you are working with. FREE accounts are excluded from premium-only models, and depleted accounts are skipped.
- **Prefers the same or higher plan:** AutoSwitch prefers backup accounts on the same or a higher plan (ULTRA > PRO > FREE), falling back to other accounts when needed.
- **Better error recognition:** Quota, payment, and permission errors from Google are recognized more reliably, while errors caused by the request itself no longer trigger unnecessary switching.
- **FREE accounts no longer stall AutoSwitch** when some weekly models are disabled.
- **Covers all switching situations:** quota errors while working, low remaining quota (2% or less), active model not supported by the current account, permanent sign-in failure, trying the next backup if one fails, and doing nothing when AutoSwitch is off.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.7] - 2026-11-19

### Gemini 4 Neon Joins the Shared Gemini Quota
- **Simpler account cards:** Gemini 4 Neon now shares the main Gemini quota row instead of getting a separate extra row. Old cached data is cleaned up automatically, while models with their own quota (such as Gemini 4 Carbon) keep their dedicated row.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.6] - 2026-11-18

### Real Quota for Antigravity FREE Accounts
- **Accurate usage display:** FREE / personal accounts now show their real quota usage, matching Antigravity settings, instead of a fixed 100%.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.5] - 2026-11-18

### One Quote at a Time
- **Sequential quotes:** The quote strip now shows only one quote at a time; the next quote appears only after the current one has fully scrolled away.
- **Smooth behavior:** Scrolling stays smooth when resizing the window, switching language or theme, and when minimizing to or restoring from the system tray.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.4] - 2026-11-18

### Bilingual Quote Strip
- **Inspirational quote strip:** A new strip above the footer scrolls 45 built-in quotes in English and Vietnamese, with colors that adapt to the Dark, Warm, and Light themes and no immediate repeats.
- **Language and tray sync:** Quotes switch language instantly, pause while the app is in the system tray, and resume when restored.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.3] - 2026-11-18

### Codex Status & Version in the Footer
- **Live Codex status:** The Codex tab footer now shows whether the ChatGPT Desktop app is running ("Codex: Active" / "Codex: Inactive").
- **Version display:** Both tabs show the app version in the bottom-right corner when no notification is shown.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.2] - 2026-11-18

### Weekly Quota for FREE Accounts & Cleaner OAuth Badge
- **Weekly quota on FREE accounts:** FREE accounts now show weekly quota and the 7-day reset time for Gemini and Claude. The 5-hour and Gemini 4 Carbon columns show "--" and Gemini 4 Argon shows "LOCKED". Old cached errors are fixed automatically at startup.
- **Cleaner "Need OAuth" badge:** The sign-in reminder now appears in the top-right corner of the account card, and the warning banner at the bottom of the card was removed.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.1] - 2026-11-18

### Gemini 4 Carbon Quota for ULTRA Accounts
- **Carbon quota on ULTRA:** ULTRA accounts now show weekly quota and reset time for Gemini 4 Carbon.
- **Clean display on PRO / FREE:** Models not available on PRO and FREE accounts keep showing "--".
- **AutoSwitch recognizes Carbon:** AutoSwitch now evaluates Gemini 4 Carbon quota correctly.
- **Windows installer** available through the normal update channel.

---

## [Version 1.4.0] - 2026-11-16

### Codex Chat Selection & Activity Tracking
- **Recovering quota-limited chats:** When switching accounts manually, the latest chats stopped by a quota limit are now picked up for continuation, while finished, interrupted, waiting, and unrelated failed chats are left alone.
- **Recent activity tracking:** Recent work is recognized more reliably for continuation.
- **Windows installer** available through the normal update channel.
- **Note:** Live account switching, quota recovery, and automatic chat continuation on the Desktop app are still awaiting verification in real sessions.

---

## [Version 1.3.9] - 2026-11-15

### Versioned Windows Installer & Auto-Update
- **Single versioned installer:** Each release now ships one Windows installer labeled with its version number, plus a checksum file and release notes.
- **Automatic updates:** Installed copies find, verify, and install new versions automatically while keeping your accounts and settings.
- **One-time manual upgrade (1.3.6–1.3.8):** Users on versions 1.3.6 to 1.3.8 need to download and run the 1.3.9 installer once. From 1.3.9 onward, updates are fully automatic.

---

## [Version 1.3.8] - 2026-11-14

### More Reliable Auto-Update
- **Smart retry:** Checks for new versions every hour and retries automatically after temporary network problems instead of waiting hours.
- **Slow-connection protection:** Large downloads get enough time to finish, stalled downloads are cancelled cleanly, and an already downloaded update stays ready even if a later check fails.
- **Compact update logs:** Small, self-rotating update logs that never contain personal or account information.
- **Consistent packaging:** Version-labeled Windows installer and portable packages with structured release notes.

---

## [Version 1.3.7] - 2026-11-14

### 📄 License & Documentation
- **Commercial license & branding:** Updated commercial license terms and product branding across documentation and the Windows installer.
- **Multi-IDE documentation:** English and Vietnamese guides now cover the supported AI tools and IDEs (Antigravity, ChatGPT app, Claude Code, and compatible workflows).
- **Consistent version numbers** across the app, the installer, and checksum files.

---

## [Version 1.3.6] - 2026-11-14

### 🔄 Built-In Auto-Update
- **Automatic update checks:** The app checks the official release channel for new versions and verifies them before installing.
- **One-click Update button:** An Update button appears in the title bar when a new version is ready. Updating is blocked while an account switch is in progress.

### 🎨 New Logo & Model Grouping
- **New CA logo** on the app, title bar, system tray, and Windows installer.
- **Clearer model quota groups** on Antigravity account cards.

---

## [Version 1.3.5] - 2026-11-10

### 📦 Windows Installer & System Tray
- **Official Windows installer:** Installs and uninstalls cleanly through Windows Settings without touching your other files.
- **Minimize to tray:** Closing the main window keeps the app running in the system tray, with quick restore.
- **Unified local storage:** Settings and accounts are stored in one standard per-user location.

### 🤖 Codex & ChatGPT Desktop
- **Independent switching on both tabs:** Manual and automatic switching work separately for Antigravity and Codex.
- **Seamless session continuation:** Active Codex conversations continue smoothly after switching accounts.
- **Account safety:** New installations no longer accidentally save unintended accounts, and sign-in refresh is more reliable during switches.

### 📊 Antigravity Quota & Failover
- **More models and reset times:** Support for current Gemini models and weekly reset times, with clear locked indicators.
- **Instant refresh after switching** and more stable failover so valid backup accounts are not skipped.

---

## [Version 1.0.3.5] - 2026-11-02

### 🛡️ Codex Account Privacy
- **Instant masking:** Hiding email addresses on the Codex tab now updates smoothly without flicker.
- **Hover preview & shared toggle:** Hovering a hidden email shows it in full, and one privacy toggle controls both tabs.
- **Protected confirmations:** Delete confirmations also hide email addresses when masking is on.

---

## [Version 1.0.3.4] - 2026-11-01

### 🎨 Codex Grid, Live Quota & Stability
- **3-column account grid** on the Codex tab, matching the Antigravity tab.
- **Live Codex quota** with clear notifications after refreshing.
- **Reliable startup:** No more freezes when loading Codex accounts, and closed chats are no longer reopened by mistake.

---

## [Version 1.0.3.3] - 2026-10-31

### 🤖 Codex Support
- **Separate account lists** for Antigravity and Codex, with automatic migration of existing accounts and protection against running the app twice.
- **Codex account sign-in & switching:** Sign in, add accounts, and switch ChatGPT / Codex Desktop accounts with one click.
- **Dynamic quota display** with color-coded Active, Depleted, and N/A badges.
- **Reliable chat reactivation:** Recent chats are reactivated after failover while closed conversations are left alone.

---

## [Version 1.0.3.2] - 2026-10-30

### 🪟 Tray Exit, Instant Startup Sync & Smarter Failover
- **Clean tray exit:** Only one "Exit" item in the tray menu, and settings are saved properly on quit.
- **Instant quota at startup:** Quota is loaded right when the app opens, switching immediately if the active account is already exhausted.
- **No back-and-forth switching:** Backup accounts must have more than 2% left on both 5-hour and weekly limits, preventing rapid switching loops.

---

## [Version 1.0.3.1] - 2026-10-29

### ✨ Sidebar & Shared Settings
- **Sidebar navigation** between the Antigravity and Codex tabs.
- **Shared title bar settings:** Theme and account masking apply to all tabs.
- **Longer chat preservation** during failover and consistent bilingual status tags.

---

## [Version 1.0.3.0] - 2026-10-24

### 🏷️ Subscription Plan Badges
- **Live plan badges (PRO, ULTRA, FREE, BIZ):** Color-coded plan badges on every account card.
- **Compatibility fix** for reading plan details from newer IDE versions.

---

## [Version 1.0.2.0] - 2026-10-23

### 🌐 Multilingual Documentation
- **Vietnamese & English guides** with links between languages.
- **Consistent version numbers** across documentation and the app.

---

## [Version 1.0.1.0] - 2026-10-21

### ⚡ Faster & Lighter
- **Faster startup and lower memory:** Launches in under half a second and uses over 40% less memory when idle.
- **Safer account handling:** Better IDE detection and protection against deleting or overwriting the account currently in use.

---

## [Version 1.0.0.0] - 2026-10-18

### 🚀 Initial Release
- **Standalone Windows app** that runs without any console window.
- **Account card dashboard** showing account status with 5-hour and weekly quota bars.
- **AutoSwitch mode** that switches to the best healthy backup account when quota runs out.
- **Everyday utilities:** Dark, Light, and Warm themes, always-on-top mode, and system tray support.
