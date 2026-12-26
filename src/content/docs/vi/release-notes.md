---
title: "Ghi chú phát hành"
---

Tham gia [Máy chủ Discord](https://link.seria.moe/hb-dc) của chúng tôi để nhận thông báo khi có phiên bản mới.

## v2026.12.26

### Tính năng mới

- Petit Planet giờ đã mở cho tất cả mọi người. Bạn không cần là nhà tài trợ để thêm tài khoản Petit Planet nữa.
- (`/starmigo-market`) Thêm lệnh mới để xem giá cây trồng và hàng trong tiệm của bạn ở Petit Planet, xem bài đăng của người chơi khác trên Bảng Chợ Xanh và Bảng Cửa Hàng, và so sánh giá cây trồng giữa những người dùng Hoyo Buddy trên máy chủ của bạn. Chia sẻ Mã Trời Sao của bạn để xem nên bán cây trồng ở hành tinh nào.
- (`/settings`) Thêm cài đặt Petit Planet để đóng góp dữ liệu chợ (bật theo mặc định, tên và UID của bạn không bao giờ được hiển thị) và chia sẻ Mã Trời Sao (tắt theo mặc định).
- (`/reminders`) Thêm lời nhắc Petit Planet khi vật phẩm trong danh sách mong muốn có hàng trong tiệm, cây trồng đạt giá mục tiêu, các loại cây trồng sắp thay đổi, và khi hôm đó bạn chưa đăng nhập vào game.
- (`/search`) Thêm nút bật/tắt Cường hóa nhân vật cho kỹ năng, Vết Tích và Tinh Hồn của các nhân vật HSR được cường hóa. Phiên bản cường hóa được hiển thị theo mặc định.
- (`/profile hsr`) Thêm dữ liệu thẻ nhân vật Ellen và Astra Yao.

### Cải thiện

- (`/mimo`) Tự động chọn tài khoản Genshin của bạn cho mỗi mùa Mimo Du Lịch, nhờ đó tác vụ tự động vẫn hoạt động mà không cần thiết lập trên HoYoLAB. Nếu bạn có tài khoản ở nhiều khu vực, hãy chọn một khu vực trong cài đặt Mimo Du Lịch của `/settings`.
- Nút cài đặt trong `/accounts`, `/check-in` và `/mimo` giờ mở thẳng menu cài đặt, đồng thời `/check-in` và `/mimo` có thêm nút cài đặt thông báo.
- (`/redeem`, `/gacha-log import`) Thêm nút cài đặt cho các tài khoản hỗ trợ tự động đổi mã hoặc tự động nhập nhật ký gacha.
- (`/notes`) Nút lời nhắc giờ mở menu lời nhắc đầy đủ, nơi bạn có thể chuyển tài khoản và loại lời nhắc.
- (`/notes`) Xóa tùy chọn `user`.

### Sửa lỗi

- (`/gacha-log view`) Sửa lỗi vũ khí Genshin được tăng tỷ lệ có dấu nháy đơn trong tên tiếng Anh, như Đường Cùng Của Sói (Wolf's Gravestone), bị tính là thua 75/25.
- (`/gacha-log view`) Ẩn kết quả 50/50 của Sử Ký Cầu Nguyện vì không thể xác định được từ nhật ký gacha.
- (`/mimo`) Sửa lỗi tự động mua của nhà tài trợ đôi khi bỏ lỡ thời điểm vật phẩm được mở bán lại.
- (`/mimo`) Sửa lỗi tự động mua khi sự kiện kết thúc.
- (`/challenge`) Sửa thêm các lỗi khi xem lịch sử thử thách cũ.
- (`/settings`) Sửa lỗi ở phần chọn nhân vật tự động Ghé Thăm khi một trang chỉ có vài nhân vật.
- Sửa lỗi khi dùng nút trên tin nhắn cũ của một menu đã thay đổi. Giờ bạn sẽ được nhắc chạy lại lệnh.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.20.0...v2026.12.26) trên GitHub.

## v1.20.0

### Tính năng mới

- Hỗ trợ Petit Planet với `/check-in`, `/stats`, `/web-events`, `/redeem` và tự động đổi mã. Hiện chỉ nhà tài trợ mới có thể thêm tài khoản Petit Planet.
- (`/sponsor`) Thêm đặc quyền nhà tài trợ: truy cập sớm các trò chơi mới được hỗ trợ.
- (`/challenge zzz`) Thêm thẻ Chiến Hủy Diệt Giả Lập và Mê Cung Quỷ Vực.
- (`/profile zzz`) Thêm dữ liệu thẻ nhân vật Sunbringer, Kafka và Robin, cùng dữ liệu thẻ trang phục và M6.
- (`/profile zzz`) Thêm ảnh động nhân vật cho Sunbringer, Kafka, Robin, Claret, Roxy, Severian và Phoenix.

### Cải thiện

- Menu giờ vẫn hoạt động sau khi bot khởi động lại. Menu đã hết hiệu lực sẽ nhắc bạn chạy lại lệnh.
- (`/settings`) Làm lại cài đặt Mimo Du Lịch: tự động mua giờ có thể mua tất cả vật phẩm tiền tệ hoặc chỉ vật phẩm đắt nhất, tự động rút thưởng có thể chỉ dùng điểm mà tự động mua không cần đến (nhà tài trợ), và điểm tối thiểu cần giữ giờ cũng áp dụng cho tự động mua.
- (`/settings`) Hiển thị đặc quyền nhà tài trợ Săn hàng ngay khi mở bán lại trong cài đặt Mimo Du Lịch.
- (`/accounts`) Khi người chưa tài trợ đã đạt giới hạn tài khoản mà thử thêm tài khoản, hiển thị giới hạn tài khoản và các đặc quyền nhà tài trợ, kèm nút đăng nhập lại để làm mới các tài khoản đã có.
- (`/characters`) Hiển thị số hiện tại trên nút số nhân vật mỗi trang.
- (`/build zzz`) Chuyển giữa các mục build giờ cập nhật trên chính tin nhắn hiện tại thay vì gửi tin nhắn mới.
- (`/challenge genshin`) Làm dịu chủ đề sáng của thẻ Ảo Cảnh Hiểm Ác.
- Tự động đổi mã không còn gửi DM cho bạn về các mã chỉ dùng được ở khu vực khác.
- Tác vụ tự động không còn bị tắt khi HoYoLAB trả về lỗi mạng tạm thời mà sẽ được thử lại.

### Sửa lỗi

- (`/profile zzz`) Sửa lỗi khi hiển thị Sunbringer, và sửa tỷ lệ bạo kích của Sunbringer.
- (`/profile zzz`) Sửa lỗi với người chơi chưa đặt ảnh đại diện.
- (`/profile zzz`) Sửa lỗi tên nhân vật đôi khi hiển thị thành ID nội bộ (như `Avatar_...`).
- (`/stats`) Sửa lỗi lệnh không mở đúng tài khoản đã chọn.
- (`/challenge`) Sửa lỗi nút bật/tắt Hiển thị UID luôn tắt khi mới mở lệnh.
- (`/search`) Sửa lỗi kết quả vũ khí, lá bài Thất Thánh Triệu Hồi, sách và Nón Ánh Sáng mất nút và menu sau khi tương tác.
- (`/search`) Sửa lỗi giới hạn cấp kỹ năng của nhân vật HSR bị giảm sau khi nhập cấp thấp hơn.
- (`/accounts`) Sửa lỗi menu tài khoản vẫn hiển thị biệt danh cũ sau khi chỉnh sửa.
- (`/mimo`) Vô hiệu hóa nút rút thưởng sau lượt rút cuối cùng.
- Sửa lỗi nút trang tiếp theo vượt quá trang cuối.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.19.0...v1.20.0) trên GitHub.

## v1.19.0

### Tính năng mới

- (`/diary`) Hỗ trợ Honkai: Star Rail.
- (`/diary`) Lưu lại các tháng bạn đã xem để vẫn chọn được sau khi HoYoLAB không còn cung cấp (HoYoLAB chỉ giữ 3 tháng gần nhất).
- (`/accompany`) Thêm phần tổng quan tất cả nhân vật, nơi bạn có thể thêm hoặc bỏ nhân vật tự động Ghé Thăm. Phần này mở mặc định khi chưa chọn nhân vật nào.
- (`/accompany`) Thêm nút Đọc bài viết để nhận điểm Ghé Thăm từ nhiệm vụ đọc hằng ngày. Tự động Ghé Thăm của nhà tài trợ giờ cũng tự động đọc bài viết.
- (`/profile hsr`) Hiển thị Tinh Hồn Kỳ Duyên trên thẻ nhân vật và thẻ đội.
- (`/profile hsr`) Thêm dữ liệu thẻ nhân vật Aeon ★ Aha.
- (`/accounts`) Thêm tùy chọn gửi lại email xác minh khi đăng nhập bằng email và mật khẩu.

### Cải thiện

- (`/diary`) Hiển thị thu nhập trung bình mỗi ngày, và so sánh các tháng theo thu nhập mỗi ngày để tháng hiện tại được so sánh công bằng.
- (`/notes`) Hiển thị SMKP Dự Bị trong tổng quan thể lực.
- (`/accompany`) Thêm gợi ý rằng nhân vật tự động Ghé Thăm cũng có thể được chọn từ danh sách trong `/settings`.

### Sửa lỗi

- (`/accounts`) Sửa lỗi không nhận được email xác minh sau khi hoàn thành captcha lúc đăng nhập bằng email và mật khẩu.
- (`/profile`) Sửa lỗi khi hiển thị nhân vật và Nón Ánh Sáng mới ra mắt chưa có dữ liệu, và chỉnh lại thẻ HSR được vẽ khi thiếu dữ liệu.
- Sửa lỗi các ký hiệu như ★ trong tên Aeon ★ Aha hiển thị thành ô vuông trên thẻ ở một số ngôn ngữ.
- (`/gacha-log view`) Sửa lỗi nhân vật thường trú nhận được từ banner nhân vật Genshin bị tính là thắng 50/50 khi nhân vật đó từng xuất hiện trong Sử Ký Cầu Nguyện.
- (`/gacha-log view`) Sửa lỗi ảnh trên thẻ tổng quan HSR bị kéo giãn.
- (`/build genshin`) Sửa lỗi với nhân vật chưa có build, giờ sẽ hiển thị thông báo không tìm thấy.
- (`/challenge`) Sửa lỗi khi xem lịch sử thử thách cũ.
- (`/challenge`) Sửa lỗi khi nhấn nút Buff sau khi chuyển sang thử thách không có dữ liệu.
- (`/lb akasha`) Sửa lỗi khi chuyển trang từ một trang trống.
- (`/settings`) Sửa lỗi khi mở cài đặt Mimo Du Lịch lúc đang chọn tài khoản của trò chơi không được hỗ trợ.
- (`/sponsor`) Thêm Nguyên Thạch vào mô tả đặc quyền Mimo Du Lịch.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.18.0...v1.19.0) trên GitHub.

## v1.18.0

### Tính năng mới

- (`/diary`) Thêm lệnh mới để xem thu nhập tiền tệ hằng tháng của bạn trong Genshin và ZZZ.
- (`/gacha-log view`) Thêm thẻ tổng quan hiển thị vật phẩm 5 sao gần nhất kèm ảnh, số lượt quay và kết quả 50/50, cùng các vật phẩm 5 sao trước đó, bảo hiểm, thống kê và thứ hạng toàn cầu.
- (`/notes`) Hiển thị tổng quan thể lực của tất cả tài khoản khi bạn có nhiều hơn một tài khoản và không chọn tài khoản nào.
- (`/characters zzz`) Thêm nút Bangboo để xem thẻ Bangboo của bạn.
- (`/profile`) Thêm thanh cường hóa thuộc tính phụ vào thẻ nhân vật và thẻ đội của Genshin và HSR, đồng thời thay các vạch cường hóa của ZZZ bằng cùng kiểu thanh này.
- (`/profile`) Thêm phần chi tiết thuộc tính phụ (tùy chọn) bên dưới thẻ nhân vật, hiển thị tổng giá trị của từng thuộc tính phụ trên tất cả trang bị và số lần được cường hóa.
- (`/profile`) Thêm thẻ nhân vật động cho mẫu thẻ 2 của Genshin và mẫu thẻ 3, 4 của ZZZ.
- (`/profile`) Thêm thẻ đội động dành cho nhà tài trợ, bật/tắt trong mục thiết lập thẻ đội mới của `/card-settings`.
- (`/card-settings`) Nhà tài trợ giờ có thể tải lên GIF, WEBP động và MP4 làm ảnh động nhân vật cho thẻ nhân vật và thẻ đội, kèm tùy chỉnh thu phóng và vị trí.
- (`/settings`) Thêm cài đặt Hiển thị UID để hiển thị đầy đủ UID của bạn trong kết quả lệnh, kể cả khi người khác xem tài khoản của bạn. Khi tắt, một phần UID sẽ bị ẩn. Cũng có thể bật/tắt từ `/profile` và `/challenge`.
- (`/profile`) Hiển thị UID của bạn trên thẻ nhân vật Hoyo Buddy khi bật Hiển thị UID.
- (`/challenge genshin`) Hiển thị UID của bạn trên thẻ La Hoàn Thâm Cảnh và Nhà Hát Giả Tưởng.
- (`/accompany`) Nhà tài trợ giờ có thể tự động Ghé Thăm tối đa 10 nhân vật cho mỗi tài khoản.
- (`/reminders`) Thêm lời nhắc Tùy Tiện Quán cho ZZZ, thông báo khi Tự Động Quản Lý kết thúc, hoặc khi Chu Du, Chế Tạo hay Bán đang nhàn rỗi ở chế độ thủ công.
- (`/reminders`) Thêm lời nhắc trước khi đặt lại hằng ngày cho các nhiệm vụ Mimo Du Lịch không thể tự động hoàn thành.
- (`/mimo`) Nhiệm vụ và lượt mua tự động Mimo Du Lịch của nhà tài trợ giờ chạy mỗi giờ (miễn phí: mỗi 4-5 giờ), và tự động mua sẽ mua ngay Ngọc Ánh Sao, Film Màu và Nguyên Thạch khi vừa mở bán lại.
- (`/settings`) Thêm cài đặt dành riêng cho nhà tài trợ để tự động rút thưởng giữ lại điểm mua vật phẩm tiền tệ khi bật tự động mua.
- (`/redeem`) Hỗ trợ Tears of Themis.

### Cải thiện

- (`/sponsor`) Đổi tên `/supporter` thành `/sponsor`, đồng thời liệt kê các đặc quyền mới về ảnh động và Mimo Du Lịch, cùng cách trở thành nhà tài trợ.
- Hiển thị nút xem đặc quyền nhà tài trợ khi người chưa tài trợ thử dùng một đặc quyền dành cho nhà tài trợ.
- (`/card-settings`) Tải ảnh tự chọn lên trực tiếp trong cửa sổ thêm ảnh. Lệnh `/upload` đã bị xóa.
- (`/profile`) Chuyển nút bật/tắt cường hóa thuộc tính phụ từ cài đặt thẻ của từng nhân vật sang giao diện hồ sơ, cạnh Hiển thị UID, áp dụng cho mọi nhân vật và trò chơi. Lựa chọn trước đây cho từng nhân vật đã được đặt lại.
- (`/challenge genshin`) Thiết kế lại thẻ Ảo Cảnh Hiểm Ác và thêm chủ đề sáng.
- (`/profile zzz`) Căn giữa nhân vật trong ảnh thẻ đội.
- (`/notes`) Phân trang bộ chuyển tài khoản.
- (`/gacha-log view`) Hiển thị tên vật phẩm Thiên Tinh Kỳ Vực bằng ngôn ngữ của bạn, kèm biểu tượng, trên ứng dụng web.
- (`/about`) Liệt kê thành viên nhóm, người đóng góp, nhà tài trợ và người viết hướng dẫn, đổi tên nút Nhật Ký Thay Đổi thành Ghi Chú Phát Hành, và luôn phản hồi ở chế độ riêng tư.
- Xóa lệnh `/changelog`.

### Sửa lỗi

- (`/profile`) Sửa lỗi ảnh tĩnh lộ ra phía sau thẻ động.
- (`/profile`) Sửa lỗi một số thẻ động, như thẻ của Yuzuha, bị hiển thị thành thẻ tĩnh do dung lượng quá lớn.
- (`/profile zzz`) Dùng trang phục mặc định khi trang phục đã chọn không có dữ liệu thẻ, và chọn Mặc định trong bộ chọn trang phục khi trang phục hiện tại không có trong danh sách.
- (`/profile zzz`) Sửa lỗi thuộc tính phụ được tô sáng mặc định trên Đĩa không khớp với chỉ số của nhân vật.
- (`/profile genshin`) Sửa lỗi tên Thánh Di Vật và vũ khí đôi khi hiển thị thành số.
- (`/challenge hsr`) Sửa lỗi thẻ Kể Chuyện Hư Cấu ở Chế Độ Hướng Đến Biển Sao không vẽ được và tên màn hiển thị kèm nhãn chế độ.
- (`/gacha-log view`) Sửa lỗi tỷ lệ thắng của banner vũ khí Genshin bị ghi là 50/50 thay vì 75/25.
- (`/mimo`) Sửa lỗi tự động mua bỏ qua Nguyên Thạch và dừng lại ở vật phẩm không thể mua.
- (`/notes`) Sửa lỗi không tải được Ghi Chép Thời Gian Thực của Honkai Impact 3rd.
- (`/notes`) Sửa lỗi hiển thị tài khoản riêng tư khi xem Ghi Chép Thời Gian Thực của người khác.
- (`/characters`) Sửa lỗi khi chuyển trang trong lúc bảng bộ lọc đang mở.
- (`/build genshin`) Sửa lỗi khi một nhân vật có các build trùng tiêu đề.
- (`/settings`) Sửa lỗi khi mở cài đặt Ghé Thăm lúc đang chọn tài khoản Miyoushe.
- Sửa lỗi một số liên kết tài liệu dẫn đến trang không tồn tại.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.17.0...v1.18.0) trên GitHub.

## v1.17.0

### Tính năng mới

- (`/supporter`) Thêm lệnh mới để xem đặc quyền nhà tài trợ và trạng thái tài trợ của bạn.
- (`/reminders`) Thêm lệnh mới để quản lý mọi lời nhắc ở cùng một nơi: Ghi Chép Thời Gian Thực, cày nguyên liệu và sự kiện web.
- (`/profile`) Thêm thẻ nhân vật động dành cho nhà tài trợ: mẫu thẻ 1 của ZZZ, mẫu thẻ 1 và 2 của HSR, và mẫu thẻ 1 của Genshin (dùng ảnh động từ lá bài Thất Thánh Triệu Hồi).
- (`/profile`) Thêm bộ chọn trang phục nhân vật cho các mẫu thẻ vẽ nhân vật theo trang phục.
- (`/card-settings`) Thêm nút bật/tắt ảnh động cho từng nhân vật, mặc định bật.
- (`/card-settings`) Thêm mục cài đặt hàng loạt để áp dụng mẫu thẻ, chủ đề tối và tùy chọn ảnh động của nhân vật hiện tại cho tất cả nhân vật.
- (`/settings`) Thêm tính năng tự động nhập nhật ký gacha cho nhà tài trợ, nhập nhật ký gacha mới của Genshin và ZZZ mỗi 6 giờ. Thông báo nhập thành công mặc định tắt.
- (`/exploration`) Thêm Nod-Krai, Snezhnaya, Windrest Peak và Temple of Space, kèm cấp độ khu định cư.
- (`/profile zzz`) Thêm dữ liệu thẻ nhân vật Phoenix và Severian.

### Cải thiện

- Người chưa tài trợ giờ có thể có tối đa 6 tài khoản, 5 ảnh tự chọn cho mỗi nhân vật và tạo 5 ảnh AI mỗi ngày (đặt lại lúc 00:00 UTC+8). Tài khoản và ảnh hiện có vẫn được giữ nguyên.
- (`/settings`) Chuyển nhắc nhở Ghi Chép Thời Gian Thực sang `/reminders`.
- (`/notes`) Thay nút Cài đặt bằng nút Lời nhắc, mở nhắc nhở Ghi Chép Thời Gian Thực của tài khoản đó.
- (`/profile zzz`) Khi chọn chỉ số phụ HP/ATK/DEF, cả dạng cố định lẫn dạng % trên Đĩa đều được tô sáng.
- Hiển thị các lệnh tạo ảnh như `/profile`, `/notes`, `/challenge`, `/characters` và `/exploration` theo bố cục Components V2 mới của Discord.
- Xuất ảnh được tạo dưới dạng WEBP thay vì PNG.

### Sửa lỗi

- (`/profile`) Sửa lỗi thẻ được vẽ lại đôi khi vẫn hiển thị ảnh cũ.
- (`/profile hsr`) Sửa lỗi không tải được biểu tượng nón ánh sáng và nhân vật.
- (`/accounts`) Sửa lỗi gửi lại mã xác minh qua điện thoại cho tài khoản Miyoushe.
- (`/settings`) Sửa lỗi thông báo không tìm thấy tài khoản liệt kê sai trò chơi.
- Sửa lỗi nhắc nhở Ghi Chép Thời Gian Thực đôi khi ngừng hoạt động cho đến khi bot khởi động lại.
- Sửa lỗi thông báo DM của tác vụ tự động đôi khi bị gửi trễ hàng giờ.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.24...v1.17.0) trên GitHub.

## v1.16.24

### Tính năng mới

- (`/lunar-arcana`) Thêm lệnh mới để xem bộ sưu tập thẻ Thánh Bài Ánh Trăng trong Nhà Hát Giả Tưởng, kèm số lượng thẻ trùng và giao diện xem từng thẻ. Không hỗ trợ tài khoản Miyoushe.
- (`/gacha-log import`) Thêm nhập lịch sử cầu nguyện bằng một nút cho tài khoản Genshin HoYoLAB, không cần URL.
- (`/farm`) Thêm Snezhnaya.
- (`/profile zzz`) Thêm dữ liệu thẻ nhân vật ZZZ 3.2.
- (`/profile zzz`) Hỗ trợ đặc tính Ngự Kích, bao gồm hiển thị DMG Nhuệ Bạo trên thẻ của nhân vật Ngự Kích.
- (`/characters zzz`) Thêm Ngự Kích vào bộ lọc đặc tính.
- (`/profile hsr`) Thêm dữ liệu thẻ nhân vật Pearl.

### Cải thiện

- (`/farm`) Thay các nút thành phố bằng menu lựa chọn.

### Sửa lỗi

- (`/gacha-log import`) Sửa lỗi bản ghi ZZZ nhập từ tệp UIGF không có dữ liệu độ hiếm bị lưu với độ hiếm không hợp lệ.
- (`/profile zzz`) Sửa lỗi đôi khi không hiển thị hình ảnh của các nhân vật mới ra mắt.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.23...v1.16.24) trên GitHub.

## v1.16.23

### Tính năng mới

- (`/search hsr`) Thêm mục Kẻ Địch.
- (`/challenge hsr`) Thêm Chế Độ Hướng Đến Biển Sao vào thẻ Hồi Ức Hỗn Độn, Kể Chuyện Hư Cấu, và Ảo Ảnh Tận Thế.
- (`/challenge zzz`) Thêm Chế Độ Khó vào thẻ Tập Kích Nguy Cấp.
- (`/gacha-log import`) Thêm một-nút nhặp Lịch Sử Chỉnh Kênh cho Tài Khoản ZZZ HoYoLAB
- (`/mimo`) Thêm "Coi Lịch Sử Điểm".
- (`/accounts`) Thêm trạng thái và lần chạy tự động gần nhất cho tài khoản được chọn. 
- (`/profile zzz`) Thêm dử liệu thẻ nhân vật Sigrid.

### Cải thiện

- (`/search`) Tách thành các lệnh con `/search genshin` và `/search hsr`, tương tự như lệnh `/profile`..
- (`/gacha-log import`) Chỉ lấy các bản ghi mới thay vì toàn bộ lịch sử trong mỗi lần nhập dữ liệu.
- (`/gacha-log view`) Tự động cập nhật danh sách vật phẩm trong banner tiêu chuẩn để đảm bảo số liệu thống kê tỷ lệ thắng 50/50 luôn chính xác khi các vật phẩm giới hạn được đưa vào nhóm vật phẩm tiêu chuẩn.
- (`/challenge hsr`) Hiển thị đọi Hướng Đến Biển Sao dù màn Hướng Đến Biển Sao chưa được vượt qua.
- (`/challenge genshin stygian`) Khôi phục thông tin về điểm yếu và điểm mạnh của kẻ địch.
- (`/accompany`) Hiển thị nút bật/tắt tự động Ghé Thăm trong giao diện nhân vật.
- (`/notes`) Xóa cột và thông báo nhắc nhở về tính năng thám hiểm trong HSR, vì tính năng này không còn tồn tại trong trò chơi nữa.
- Ngừng gửi thông báo tin nhắn trực tiếp (DM) cho các tác vụ tự động đã được xếp hàng sau khi cài đặt tương ứng bị tắt, đồng thời hiển thị thời gian thực hiện hành động trên mỗi thông báo.
- Gộp tối đa 10 thông báo tác vụ tự động vào một tin nhắn trực tiếp (DM) duy nhất và loại bỏ các thông báo về tác vụ thành công đã cũ hơn 12 giờ.

### Sửa lỗi

- (`/gacha-log view`) Khắc phục lỗi các nhân vật hạng S trong ZZZ quay được từ banner tăng tỷ lệ của chính họ lại bị tính là thua cơ chế 50/50.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.22...v1.16.23) trên GitHub.

## v1.16.22

### Tính năng mới

- (`/accompany`) Thêm lệnh Ghé Thăm để xem nhân vật ghé thăm HoYoLAB, đặt nhân vật bạn yêu thích, và bật tự động check-in.
- (`/settings`) Thêm các cài đặt mới liên quan tới ghé thăm nhân vật HoYoLAB và tự động check-in.
- (`/profile genshin`) Thêm kiểu thẻ Enka cho Genshin Impact.
- (`/profile hsr`) Thêm dử liệu cho nhân vật mới cho HSR, trong đó có Himeko SP.
- (`/profile zzz`) Thêm dử liệu cho nhân vật mới cho ZZZ v3.1.
- (`/profile zzz`) Thêm hỗ trợ cho nguyên tố Lưu Minh.
- (`/card-settings`)  Thêm hỗ trợ hiển thị roll thuộc tính phụ cho loại thẻ Enka của Genshin và HSR.

### Cải thiện

- (`/card-settings`)  Thiết kế lại Cài đặt hình ảnh và gộp vào cài đặt thẻ; nút cài đặt thẻ riêng trong `/profile` đã bị xóa.
- (`/card-settings`) Cho phép sử dụng hình ảnh riêng, với một cảnh báo khi chọn kiểu thẻ không hổ trợ chúng.
- (`/card-settings`) Hiển thị bản xem trước ảnh vẻ chỉnh thức dựa trên ảnh vẻ thẻ thực tế.
- (`/card-settings`) Đã loại bỏ sử dụng Pixiv cho ảnh tùy chỉnh, vì dịch vụ cung cắp tính năng không còn hoạt động.
- (`/profile genshin`) Đã loại bỏ kiểu thẻ hattvr; các cài đặt hiện có đã được chuyển sang kiểu thẻ Enka.
- Cải thiện tốc độ tự động hoàn thành và độ tin cậy cho lệnh Genshin và HSR.

### Sửa lỗi

- (`/profile`) Sửa lỗi Nhà Lữ Hành lựa chọn trước khi được chuyển dưới dạng thông số.
- (`/profile zzz`) Sửa lỗi cho W-Engine không có thuộc tính phụ.
- (`/profile zzz`) Sửa ID Skin sai của nhân vật Velina.
- (`/card-settings`) Sửa lỗi làm hổng do ID nhân vật va chạm giữa các trò chơi.
- (`/card-settings`) Sửa bộ chọn ảnh không mở trong trang ảnh hiện tại.
- (`/characters zzz`) Sửa lỗi hỏng khi có hơn 25 tùy chọn lọc phe phái.
- (`/characters genshin`) Sửa lỗi khi gửi lựa chọn bộ lọc trống.
- (`/challenge`) Hiển thị lịch sử khi giai đoạn hiện tại không có dử liệu.
- (`/challenge genshin`) Sửa lỗi phần thông tin sát thương của La Hoàn Thâm Cảnh biến mất khi một số cấp bậc không có dữ liệu.
- (`/events`) Khắc phục lỗi khi phần thưởng sự kiện có độ hiếm không xác định.
- (`/search`) Khắc phục lỗi tự động hoàn thành cho các mục phiên bản beta.
- Sửa lỗi liên kết tài liệu mở sai ngôn ngữ..

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.21...v1.16.22) trên GitHub.

## v1.16.21

### Tính năng mới

- (`/profile hsr`) Thêm đử liệu thẻ nhân vật HSR v4.3.
- (`/profile zzz`) Thêm đử liệu thẻ nhân vật ZZZ v3.0.
- (`/profile`) Thêm kiểu thẻ nhân vật Enka cho HSR và ZZZ.
- (`/profile zzz`) Hỗ trợ nhân vật với thuộc tính Phong.
- (`/characters zzz`) Hiển thị W-Engine và Trình độ kỹ năng.

### Cải thiện

- (`/profile`) Tăng tốc độ hiển thị thẻ bằng cách lưu trữ hình ảnh đã được thay đổi kích thước vào bộ nhớ cache.
- (`/characters`) Lưu vào bộ nhớ cache các trang đã được hiển thị để điều hướng nhanh hơn.
- (`/events`) Hiển thị thông báo rõ ràng về tính năng không được hỗ trợ đối với các trò chơi không có lịch sự kiện.
- (`/notes`) Hiển thị văn bản nhắc nhở trong thông báo đẩy trên thiết bị di động.

### Sửa lỗi

- (`/challenge hsr`) Xử lý dữ liệu Ải không đầy đủ trong Trọng Tài Dị Tướng, Hòi Ức Hỗn Độn và Kể Chuyện Hư Cấu mà không gây lỗi.
- (`/profile`) Sửa lỗi chỉ số cộng sát thương trong Genshin Impact mặc định sai là hệ Phong.
- (`/profile`) Khắc phục lỗi thẻ bài Genshin Impact do thiếu dữ liệu chỉ số và hình ảnh trang phục.
- (`/profile zzz`) Sửa vị trí hình ảnh của mẫu thẻ 2 cho các nhân vật ZZZ 3.0.
- (`/card-settings`) Khắc phục lỗi xác thực khi cấu hình nhân vật nhà lữ hành cho Genshin.
- (`/search`) Khắc phục lỗi khi mở trang Trích dẫn hoặc Truyện cho các nhân vật không có dữ liệu..
- (`/redeem`) Cải thiện việc xử lý lỗi khi đổi mã..
- Khắc phục lỗi tắt thông báo không có hiệu lực, điều này có thể dẫn đến việc tự động đổi tin nhắn trực tiếp không mong muốn.
- Nếu không có ngôn ngữ nào được thiết lập trong cài đặt, Discord sẽ tự động chuyển về ngôn ngữ mặc định của ứng dụng.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.20...v1.16.21) trên GitHub.

## v1.16.20

### Tính năng mới

- (`/profile zzz`) Thêm dữ liệu thẻ ZZZ v2.8.
- (`/profile zzz`) Thểm dữ liệu skin Miyabi cho thẻ nhân vật.

### Cải thiện

- (`/profile hsr`) Cải thiện logic hiển thị chỉ số trong thẻ nhân vật, bao gồm cả chỉ số tăng sát thương khi sử dụng nhân vật Vui Vẻ.

### Sửa lỗi

- (`/profile zzz`) Sửa một số nhân vật ZZZ thiếu Phim Ý Cảnh.
- (`/profile`) Giữ nguyên thứ tự các ký tự được truyền làm tham số..
- (`/gacha-log`) Hiển thị hình ảnh giữ chỗ cho các biểu tượng mục gacha bị thiếu.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.19...v1.16.20) trên GitHub.

## v1.16.19

### Tính năng mới

- (`/challenge hsr anomaly`) Giờ lấy dữ liệu từ 3 lần chạy gần nhất.
- (`/mimo`) Hỗ trợ hoàn thành các nhiệm vụ coi video bên Genshin.
- (`/notes`) Hỗ trợ nút mở ZZZ Bản Cloud Quốc Tế.
- (`/profile hsr`) Hiển thị Vạn Mệnh của Nhà Khai Phá thay vì yếu tố.

### Cải thiện

- (`/profile`) Thêm hỗ trợ cho các nhân vật HSR mới và Nhà Khai Phá - Vui Vẻ.
- (`/challenge zzz shiyu`) Ẩn chữ Thời gian hoàn thành trong các thẻ bố cục mới.

### Sửa lỗi

- (`/challenge hsr anomaly`) Sửa vị trí icon cho các khối ký tự trống.
- (`/profile zzz`) Sửa vị trí hiển thị hoặc thiếu hình ảnh skin cho nhân vật Aria và Nangong Yu.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.18...v1.16.19) trên GitHub.

## v1.16.18

### Tính năng mới

- (`/profile` ) Thêm hỗ trợ cho các nhân vật ZZZ 2.7 và HSR 4.1

### Sửa lỗi

- (`/characters zzz`) Sửa vấn đề hiệu năng khi có quá nhiều nhân vật.
- (`/events hsr`) Sữa Trọng Tài Dị Tướng hiển thị sai tên trong menu thả xuống.
- (`/card-settings`) Sửa lỗi truy vấn không hợp lệ cho ZZZ.
- (`/notes`) Khắc phục lỗi khi chuyển đổi tài khoản trong giao diện người dùng.
- (`/search`) Khắc phục lỗi khi tìm kiếm sách trong HSR.
- (`/profile zzz`) Sửa ảnh nhân vật Ảia hiển thi không chính sác trong thẻ đội hình.
- (`/profile zzz`) Sửa lỗi thiếu dử liệu thẻ skin nhân vận Pan Yinhu

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.17...v1.16.18) trên GitHub.

## v1.16.17a

### Cải thiện

- Cập nhật tin nhắn mẹo "Bạn có biết" - ngày 1 tháng 4 năm 2026

## v1.16.17

### Tính năng mới

- (`/profile hsr`) Thêm hỗ trợ cho các nhân vật mới trong Honkai: Star Rail 4.0, bao gồm Vận Mệnh Vui Vẻ mới.
- (`/challenge zzz shiyu`) Thêm hỗ trợ cho Bảo Vệ Trụ Shiyu v2.
- (`/profile zzz`) Thêm dữ liệu thẻ cho các nhân vật ZZZ 2.6.

### Sửa lỗi

- (`/challenge zzz shiyu`) Sửa lỗi render thẻ và xử lý lỗi khi tải dữ liệu Bảo Vệ Trụ Shiyu.
- (`/characters hsr`) Sửa lỗi bộ lọc bị hỏng khi thiếu số lượng nhân vật theo vận mệnh.
- (`/events zzz`) Sửa lỗi phân tích đối tượng vũ khí.
- (`/profile hsr`) Sửa lỗi định dạng phần trăm xếp hạng cho các build hạng cao.
- (`/notes`) Sửa lỗi thiếu khoảng thời gian nhắc nhở Thể Lực cho Honkai Impact 3rd.
- Sửa lỗi xuống dòng trong ngôn ngữ zh-CN và các ngôn ngữ khác.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.16...v1.16.17) trên GitHub.

## v1.16.16

### Tính năng mới

- (`/profile zzz`) Thêm dữ liệu thẻ nhân vật ZZZ 2.5, bao gồm trang phục của Jane Doe.
- (`/profile hsr`) Thêm hỗ trợ ban đầu cho loại Vận Mệnh Vui Vẻ.
- (`/gacha-log`) Thêm hỗ trợ cho các loại banner mới của ZZZ (chỉ nhập chính thức).
- (`/build zzz`) Hiển thị tác giả hướng dẫn và ngày cập nhật cuối trong tổng quan.

### Cải tiến

- (`/build zzz`) Cải thiện khoảng cách và khả năng đọc của các phần hướng dẫn.

### Sửa lỗi

- (`/gacha-log upload`) Sửa lỗi nhập UIGF v4.1 không hoạt động.
- (`/notes`) Cho phép đặt thời gian thông báo ghi chú thực tế lên 0 giờ trước (tức là thông báo chính xác vào lúc đó).
- (`/mimo`) Vô hiệu hóa tính năng rút thăm tự động cho Genshin Du Lịch Mimo.
- (`/mimo`) Xử lý lỗi -510001 khi lấy nhiệm vụ của Genshin Du Lịch Mimo.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.15...v1.16.16) trên GitHub.

## v1.16.15

### Tính năng mới

- (`/build zzz`) Thêm lệnh để hiển thị build nhân vật cho ZZZ.
- (`/profile hsr`) Thêm dữ liệu thẻ The Dahlia.
- (`/mimo`) Bật lại hỗ trợ Mimo Du Lịch cho Genshin Impact.
- (`/mimo`) Thêm hỗ trợ cho các loại nhiệm vụ Mimo Du Lịch mới của Genshin Impact.
- Cải thiện phát hiện phông chữ để xử lý tốt hơn tiếng Ả Rập và các chữ viết không phải La-tinh.

### Cải tiến

- (`/profile hsr`) Cải thiện màu sắc thẻ của Dahlia.
- Triển khai cập nhật không gián đoạn – bot sẽ không còn bị offline trong quá trình cập nhật mã.

### Sửa lỗi

- (`/profile genshin`) Sửa KeyError khi chuyển đổi nhân vật Genshin Impact từ HoYoLAB.
- (`/gacha-log view`) Sửa lỗi thiếu biểu tượng vật phẩm cho nhật ký gacha HSR và ZZZ.
- (`/gacha-log view`) Sửa lỗi giao diện trên các thiết bị màn hình nhỏ.
- Sửa lỗi công tắc không trả về đúng `False` (Sai) khi tắt.
- Sửa một số vấn đề triển khai và lên lịch nội bộ.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.14...v1.16.15) trên GitHub.

## v1.16.14

### Tính năng mới

- (`/profile`) Thêm hỗ trợ các nhân vật mới cho ZZZ.
- (`/exploration`) Thêm các vùng mới.
- (`/events`) Thêm hỗ trợ cho ZZZ.

### Cải tiến

- (`/characters`) Mặc định lọc nhân vật theo cấp.
- (`/characters`) Thêm hiệu ứng phát sáng nhẹ của độ hiếm nhân vât cho nền thẻ nhân vật.
- (`/about`) Sử dụng URL giao thức Discord cho liên kết người dùng.
- Thêm nút cài đặt giả để diều hướng người dùng sử dụng `/settings`.

### Sửa lỗi

- (`/challenge genshin`) Sửa lỗi tràn văn bản cho thẻ Ảo Cảnh Hiểm Ác và thẻ Nhà Hát Giả Tưởng.
- (`/challenge genshin theater`) Sửa lỗi Thử Thách Thánh Bài không hiển thị khi ngôn ngử là Tiếng Việt.
- (`/challenge hsr anomaly`) Sửa lỗi tràn văn bản trong tên mùa.
- (`/settings`) Sửa lỗi không thể chọn tài khoản cho cài đặt Du Lịch Mimo.
- (`/settings`) Sửa lỗi tài khoản TOT có thể truy cập cài đặt nhắc nhở.
- (`/profile hsr`) Sửa lỗi vị trí vết tích trong thẻ nhân vật.
- (`/profile hsr`) Sửa lỗi thiếu biểu tượng thông kê cho một số nhân vật.
- (`/search`, `/profile zzz`) Sửa lỗi thiếu nhân vật như Ellen, Chiến Binh 11 trong tự động hoàn thành.
- (`/settings`) Sửa lổi cài đặt sai bị thay đổi khi nhấp vào các nút công tắc thông báo đổi quà.
- (`/profile zzz`) Sửa lỗi ảnh nhân vật Rina không được canh giữa trong thẻ đội.
- Đổi ẩn UID bằng ký tự 'x' thay vì '*' để tránh lỗi markdown.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.13...v1.16.14) trên GitHub.

## v1.16.13

### Tính năng mới

- (`/profile`) Hỗ trợ các nhân vật mới cho HSR và ZZZ.
- (`/challenge genshin theater`) Thêm hỗ trợ cho các Thử Thách Thánh Bài.
- (`/profile hsr`) Thêm thuộc tính nón ánh sáng cho các nhân vật HoYoLAB/Miyoushe.
- (`/challenge hsr anomaly`) Thêm hỗ trợ cho Trọng Tài Dị Tướng.
- (`/profile genshin`) Thêm hỗ trợ cho Người Mẫu Nam và Nữ.
- (`/gacha-log`) Thêm hỗ trợ cho Thiên Tinh Kỳ Vực.
- (`/settings`) Cải tiến giao diện người dùng cho lệnh cài đặt.

### Cải tiến

- (`/gacha-log view`) Cải tiến hiệu năng cho trình xem nhật ký Gacha.
- Cải tiến hiệu năng cho tự động điểm danh, tự động đổi mã, và các tác vụ tự động cho Mimo Du lịch.
- Cải thiện hiệu suất tổng thể của bot.

### Sửa lỗi

Có quá nhiều để liệt kê, vui lòng xem nhật ký thay đổi bên dưới.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.12...v1.16.13) trên GitHub.

## v1.16.12

Lưu Ý: Phiên bản này đã tạm thời vô hiệu hóa Du Lịch Mimo cho Genshin Impact do dich vụ gỡ bỏ bên HoYoLAB. Tính năng sẽ được kích hoạt lại khi dịch vụ được khôi phục.

### Tính năng mới

- (`/profile`) Thêm hỗ trợ cho các nhân vật mới trong ZZZ và HSR.
- (`/gacha-log import`) Sử dụng [script riêng](https://github.com/studiobutter/gacha-stuff) để nhập nhật ký Gacha.
- (`/challenge zzz shiyu`) Thay Thời Gian Hoàn Thành Nhanh Nhất cho Tổng Thời Gian Hoàn Thành.
- (`/challenge genshin stygian`) Thêm điểm yêu của kẻ thù và thông tin sức mạnh.
- Thêm hỗ trợ cho thành phố Nod-Krai.

### Cải tiến

- (`/profile`) Thêm khả năng xử lý lỗi mạnh mẽ hơn cho các yêu cầu API của Enka Network.
- (`/profile`) Thêm xử lý lỗi cho các yêu cầu API đội hình Enka Network.
- (`/profile`) Thêm xử lý lỗi cho API tạo thẻ của bên thứ ba.
- (`/accounts`) Xử lý lỗi API Discord OAuth2
- (`/notes`) Thêm mô tả cho các đầu vào khác nhau trong hộp thoại cài đặt lời nhắc.
- Do lỗi Discord, hình ảnh WEBP không thể sao chép được, vì vậy hiện tại chúng tôi gửi đồ họa thông tin dưới dạng PNG.

### Sửa lỗi

- (`/gacha-log view`) Sửa lỗi các nhân vật trong Duyên Phận Tinh Tú không được coi là 50/50 thua (lệch).
- (`/gacha-log view`) Sửa độ hiểm của vật phẩm không đúng cho một số vật phẩm trong ZZZ.
- (`/search`) Sửa lỗi các nhân vật ZZZ chưa phát hành thỉnh thoảng được hiển thị trong tự động hoàn thành.
- (`/upload`) Sửa vấn đề tải ảnh lên.
- (`/challenge genshin stygian`) Sửa lỗi tràn văn bản cho một số kẻ thù.
- (`/challenge zzz assault`) Sửa lỗi về truy cập icons bangboo cho những lần thử thách trước
- (`/gacha-log view`) Xử lý nhập loại banner không hợp lệ.
- (`/challenge`) Sửa lỗi vấn đề với menu thả xuống giai đoạn thử thách khi có hơn 25 thử thách.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.11...v1.16.12) trên GitHub.

## v1.16.11

### Tính năng mới

- (`/search`) Thêm Nhà Khai Phá (Băng).
- (`/accounts`) Thêm ID thiết bị cho đăng nhập bằng email, nên bạn có thể thấy thiết bị Hoyo Buddy trong Trung Tâm Tài Khoản HoYoverse.

### Sửa lỗi

- (`/profile zzz`) Thêm enka.py để hợp với định dạng API mới.
- (`/profile`) Sửa lỗi kết quả Enka luôn đưa ra bằng tiếng Anh.
- (`/exploration`) Sửa lỗi tràn văn bản cho Danh Vọng Bộ Tộc.
- Sửa lỗi phiên dịch với ngôn ngữ en-GB.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.10...v1.16.11) trên GitHub.

## v1.16.10

### Tính năng mới

- (`/profile hsr`) Hỗ trợ các nhân vật mới: Hysilens & Cerydra.
- (`/gacha-log upload`) Hiển thị lỗi khi tài khoản game và dữ liệu nhập từ game khác nhau.

### Cải tiến

- (`/gacha-log import`) Cải thiện hiệu năng nhập dữ liệu
- Lưu trữ dữ liệu thường dùng như cài đặt và cài đặt thẻ để cải thiện hiệu suất.
- Che đi 5 số trong UID thay vì 3.

### Sửa lỗi

- (`/profile zzz`) Sửa lỗi thiếu hình ảnh trang phục cho thẻ đội hình.
- (`/profile zzz`) Sửa lỗi thiếu dữ liệu cho Trang Phục Mùa Hè của Alice
- (`/profile zzz`) Sửa lỗi gây ra bởi dữ liệu trang phục
- (`/profile zzz`) Sửa lỗi các build trên Enka Network thỉnh thoảng không hiện lên.
- (`/search`) Sửa lỗi "nội dung chưa phát hành" được hiển thị trong tìm kiếm tự động hoàn thành bình thường

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.9...v1.16.10) trên GitHub.

## v1.16.9

### Tính năng mới

- (`/profile zzz`) Thêm hỗ trợ cho Enka Network.
- (`/about`) Thêm links vào trong lệnh.
- Thêm lệnh `/changelog`, `/invite` và `/help`.
- Thêm hỗ trợ cho Wiki với ngôn ngữ Trung Quốc Giản Thể và Tây Ban Nha.
- Thêm [trang trạng thái](https://status.seria.moe/?category=Hoyo%20Buddy) để kiểm tra trạng thái bot.

### Cải tiến

- (`/settings`) Lệnh này bây giờ chỉ bạn có thể thấy thôi.

### Sửa lỗi

- (`/accounts`) Sửa lỗi về vấn để đăng nhập
- (`/gacha-log manage`) Sửa lỗi vật sai hạng cho tính năng xuất của ZZZZ
- (`/gacha-log view`) Sửa lỗi tên vật là "???" cho banner Hợp Tác Nhân Vật và Nón Ánh Sáng của HSR.
- (`/profile genshin`) Sửa lỗi tin nhắn nhúng không có người chơi được hiển thị khi nguồn dữ liệu chính là HoYoLAB

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.8...v1.16.9) trên GitHub.

## v1.16.8

### Tính năng mới

- (`/challenge zzz shiyu`) Thêm thời gian hoàn thành.
- (`/challenge hsr`) Ẩn Màn Hoàn Thành Nhanh.
- (`/challenge hsr`) Thêm lựa chọn "Hiển thị UID".
- (`/gacha-log`) Hổ trợ banner hợp tác HSR
- (`/profile zzz`) Thêm hỗ trợ nhân vật mới: Alice và Yuzuha.
- (`/profile zzz`) Thêm hỗ trợ cho trang phục nhân vật.
- Bot sẽ không ngoại tuyến khi cập nhật mã nguồn.

### Cải tiến

- (`/profile hsr`) Cải thiện vị trí chữ cho Mẩu thẻ 2.
- (`/events`) Cải thiện độ tương phản màu sắc trong chế độ sáng.
- (`/gacha-log view`) Thay đổi đường dẫn ứng dụng web khi đổi loại banner.
- (`/search`) Câu chuyên nhân vật HSR giờ hiển thị một cách gọn gàng hơn.
- Cải thiện hiệu suất tính năng tạo ảnh bằng bộ nhớ đệm tốt hơn.
- Lưu ảnh dưới dạng webp thay vì png để giảm kích thước của tập tin.

### Sửa lỗi

- (`/redeem`) Sửa lỗi mã viết thường không tính là đã đổi.
- (`/characters genshin`) Sửa một vài vấn đề về vị trí chữ.
- (`/characters genshin`) Sữa ảnh của một số nhân vật được hiển đưới phong cách khác
- (`/profile hsr`) Sửa một số lỗi phong chứ trong tên của nón ánh sáng trong mẫu thẻ 2

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.7...v1.16.8) trên GitHub.

## v1.16.7

### Tính năng mới

- Thêm hỗ trợ Tiếng Ả Rập
- (`/challenge genshin`) Thêm tính năng tạo thẻ Ảo Cảnh Hiểm Ác
- (`/profile zzz`) Thêm từ viết tắt cho "Tự Tích Thiểm Năng" cho mẫu thẻ 4.

### Cải tiến

- (`/accounts`) Hiển thị một trang khi lấy tài khoản.
- (`/accounts`) Cập nhật đường dẫn file APK cho đăng nhập bằng Miyoushe.
- (`/accounts`) Cập nhật đường dẫn URL cho đăng nhập qua Miyoushe.
- (`/accounts`) Thêm trường nhập dữ liệu cho aaid khi thêm tài khoản Miyoushe.
- Tạo hình ảnh nhanh hơn bằng cách sử dụng nhiều lõi CPU.
- Vị trí văn bản trong hình ảnh chính xác hơn.

### Sửa lỗi

- (`/profile zzz`) Sửa vị trí hình ảnh của Yixuan cho mẫu thẻ 1.
- (`/profile zzz`) Sửa lỗi thuộc tính "Xuyên Giáp" không được dịch ở mẫu thẻ 4.
- (`/search`) Vô hiệu hóa mục La Hoàn Thâm Cảnh.
- (`/search`) Sửa lỗi không có lựa chọn tự động hoàn thành cho danh mục đĩa.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.6...v1.16.7) trên GitHub.

## v1.16.6

### Tính năng mới

- (`/profile zzz`) Hỗ trợ dữ liẹu nhân vật ZZZ v2.0.
- (`/profile zzz`) Thêm hỗ trợ cho Người Đại Diên Mệnh Phá và dữ liệu Lục Quán Xuyến.
- (`/gacha-log import`) Xử lý các ngoại lệ authkey.
- Thêm ngày kỷ niệm có thể bỏ qua.

### Cải tiến

- (`/profile zzz`) Bỏ khoảng cách trong tên Người Đại Diện trong nền.

### Sửa lỗi

- (`/characters genshin`) Xử lý nhân vật không có nguyên tố.
- (`/challenge genshin theater`) Xử lý ID không hợp lệ của các nhân vật.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.5...v1.16.6) trên GitHub.

## v1.16.5

### Tính năng mới

- (`/profile hsr`) Thêm dử liệu thẻ nhân vật v3.3
- (`/profile hsr`) Thêm hỗ trợ cho nhân vật đi Vận Mệnh Ký Ức để sử dụng mẫu thẻ StarRailCard.
- (`/profile`) Xử lý lỗi thời gian chờ yêu cầu API của Enka Network.
- (`/search`) Bật lại danh mục nội dung chưa phát hành.

### Sửa lỗi

- (`/redeem`) Xóa tham số 'người dùng' khỏi lệnh.
- (`/mimo`) Xóa mờ UID khi nhúng tác vụ Mimo Du Lịch tự động.
- (`/upload`) Xử lý các tệp hình ảnh quá lớn.
- (`/search`) Sửa lỗi công thức tính toán không chính xác cho chỉ số nhân vật và hình nón ánh sáng.
- (`/accounts`) Sửa lỗi tùy chọn 'trang tiếp theo' không hoạt động khi người dùng có hơn 25 tài khoản.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.4...v1.16.5) trên GitHub.

## v1.16.4

### Tính năng mới

- (`/profile genshin`) Hỗ trợ Nhà Lữ Hành không nguyên tố.
- Thêm phông chữ Hindi.

### Cải tiến

- (`profile`) Loại bỏ dữ liệu nhân vật từ bộ nhớ đệm.
- Thêm hạn chế cho bộ lọc nhật ký Gacha

### Sửa lỗi

- (`/events`) Sữa lỗi không tìm thấy banner thông báo.
- (`/challenge genshin theater`) Sữa lỗi không hiển thị dử liệu Nhà Hát Giả Tưởng.
- (`/profile`) Sữa lỗi tương thích liên quan đến Build trên Enka Network.
- (`/mimo`) Sửa lỗi người dùng Miyoushe có thể truy cập lệnh.
- (`/notes`) Bỏ qua lỗi bảo trì khi kiểm tra ghi chú thời gian thực.
- (`/lb view`) Loại bỏ bảng xếp hạng thành tựu cho Honkai Impact 3
- (`/farm reminder`) Đã sửa lỗi tên mục là "..."

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.3...v1.16.4) trên GitHub.

## v1.16.3

### Tính năng mới

- (`/profile zzz`) Đã thêm dữ liệu thẻ của Vivian & Hugo.
- Đã thêm bản dịch tiếng Bồ Đào Nha (Brazil).
- Đã thêm bản dịch tiếng Nhật.

### Cải tiến

- (`/profile zzz`) Đã điều chỉnh vị trí hình ảnh của một số nhân vật.
- (`/profile zzz`) Các lớp hình ảnh được cải thiện cho các mẫu thẻ.

### Sửa lỗi

- (`/notes`) Đã sửa lỗi thông báo biến áp tham số không hoạt động.
- (`/gacha-log upload`) Đã sửa lỗi độ hiếm của mục sai đối với một số phương thức nhập ZZZ.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.2...v1.16.3) trên GitHub.

## v1.16.2

### Tính năng mới

- (`/profile hsr`) Thêm dữ liệu thẻ cho Castorice & Anaxa.

### Sửa lỗi

- (`/profile zzz`) Sửa vị trí thẻ hình của Pulchra trong Mẫu thẻ Hoyo Buddy 2.
- (`/build genshin`) Sửa lỗi di vật vị trí emoji không được hiển thị đúng cách trong ứng dụng của tôi.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.1...v1.16.2) trên GitHub.

## v1.16.1

### Tính năng mới

- (`/gacha-log upload`) Thêm hỗ trợ nhập dữ liệu gacha từ trình khởi chạy [Starward](https://github.com/Scighost/Starward)
- (`/redeem`) Thêm cài đặt thông báo
- (`/accounts`) Thêm hướng dẫn để lấy aaid để thêm các tài khoản Miyoushe.
- Thêm nút ẩn UI

### Cải Tiến

- (`/search`) Đã xóa danh mục "nội dung chưa phát hành", hãy xem [tin nhắn này](https://discord.com/channels/1000727526194298910/1042428379120545873/1346413266737561660) để biết lý do.
- (`/characters`) Cho phép không chọn gì cho các bộ lọc.
- Tăng hiệu suất cho các tác vụ tự động.

### Sửa Lỗi

Đã sửa nhiều lỗi khác nhau, hãy xem nhật ký thay đổi bên dưới để biết thêm chi tiết.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.16.0...v1.16.1) trên GitHub.

## v1.16.0

### Tính năng mới

- (`/profile`) Thêm Xem trước Mẫu thẻ trong cài đặt thẻ
- (`/profile`) Hiển thị ảnh tùy chỉnh sẵn có trong menu mẫu thẻ
- (`/notes`) Tăng giới hạn Sức mạnh Khai Phá lên 300.
- (`/notes`) Thêm nút mở trò chơi.
- (`/search zzz`) Thêm menu cấp độ Kỹ Năng Cốt Lõi.
- (`/gacha-log import`) So sánh UID của nhật ký đến với UID của tài khoản đang được nhập vào.
- Tự động cài đặt ngôn ngữ của người dùng mới dựa trên ngôn ngữ của ứng dụng Discord.

### Cải Tiến

- (`/redeem`) Cải thiện UX bằng cách sữa không phản hồi khi đang đổi mã.
- (`/gacha-log`) Làm tham số tài-khoản bắt buộc để tránh sự bối rối.
- Hiển thị thông báo lỗi tốt hơn cho lỗi "Thiếu quyền" và "Tin nhắn bị AutoMod chặn".
- Hiển thị văn bản đơn giản trong quá trình thiết lập tài khoản.

### Sửa Lỗi

- Sửa nhiều lỗi và cải tiến.
- Cải thiện phiên dịch Tiếng Việt.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.15.7...v1.16.0) trên GitHub.

## v1.15.7

### Tính năng mới

- (`/web-events`) Đã thêm lệnh mới để xem các sự kiện web đang diễn ra và đặt thông báo để nhắc bạn khi có sự kiện mới.
- (`/notes`) Thêm nhắc nhở Tiến Độ Ủy Thác Trao Thưởng and Điểm Số Ridu Hàng Tuần cho ZZZ.
- (`/about`) Thêm nút Nhật Ký Cập Nhật.

### Cải Tiến

- (`/gacha-log view`) Cải thiện hiệu suất trang nhật ký gacha bằng cách khắc phục sự cố bộ đệm.
- (`/about`) Đã loại bỏ các thay đổi git mới nhất.
- (`/mimo`) Sắp xếp các mặt hàng của Du Lịch Mimo shop từ đắt nhất đến rẻ nhất khi tự động mua.
- Cải thiện các phiên dịch của các ngôn ngữ khác.
  
### Sửa Lỗi

- (`/characters genshin`) Sửa lỗi KeyError gây ra bởi Nhà Lữ Hành Không Nguyên Tố.
- (`/characters genshin`) Sửa cấp độ Thiên Phú không chính sác cho Kamisato Ayaka.
- (`/stats`) Sửa lỗi "Không tìm thấy bản ghi thẻ cho ..." cho ZZZ.
- (`/build genshin`) Sửa lỗi "Không có danh sách khối để vẽ".
- (`/gacha-log view`) Sửa lỗi tỉ lệ thắng 50/50 không chính sác.
- (`/gacha-log view`) Sửa lỗi xác thực 422 trên ứng dụng web.
- (`/gacha-log view`) Xử lý kích thước đầu vào không hợp lệ.
- (`/gacha-log import`) Xử lý các loại Banner không hợp lệ khi nhập nhật ký gacha.
- (`/gacha-log import`) Sữa lỗi nhập UIGF.
- (`/mimo`) Xác nhận trạng thái nhiệm vụ hoàn thành trước khi gửi thông báo.
- (`/mimo`) Đã thêm khoảng thời gian ngủ giữa các lần hoàn thành nhiệm vụ để tránh bị giới hạn tốc độ.
- (`/mimo`) Loại bỏ thẻ HTML trên tên nhiệm vụ.
- (`/mimo`) Sửa lỗi sau khi mua một vật phẩm.
- (`/profile`) Sửa lỗi cài đặt thẻ từ các trò chơi khác bị trùng lập.
- (`/profile genshin`) Sửa lỗi Thiên Phú bổ sung được hiển thị trong thẻ đội.
- (`/profile genshin`) Sửa lỗi xác nhận cho nhân vật Mavuika.
- (`/search`) Đã sửa lỗi bộ chọn tinh chỉnh W-Engine không cập nhật giá trị đã chọn.
- (`/notes`) Sửa lỗi xác nhận cho Honkai Impact 3.
- (`/challenge zzz assault`) Đã sửa lỗi biểu tượng buff không được hiển thị.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.15.6...v1.15.7) trên GitHub.

## v1.15.6

### Tính năng mới

- (`/mimo`) Thêm hỗ trợ cho Genshin Du Lịch Mimo (sự kiện đã kết thúc từ thời điểm viết).
- (`/mimo`) Đã thêm tính năng rút thưởng tự động.
- (`/challenge zzz`) Thêm hỗ trợ cho Tập Kích Nguy Cấp.
- (`/profile hsr`) Thêm Mẫu thẻ 2.
- (`/notes`) Thêm thông tin Tiến Độ Ủy Thác Treo Thưởng và Điểm Số Ridu Hàng Tuần cho ZZZ

### Cải Tiến

- (`/check-in`) Giảm các yêu cầu API điểm danh trùng lặp.

### Sửa Lỗi

- (`/mimo`) Sửa lỗi gửi thông báo khi không có nhiệm vụ nào được hoàn thành và không có điểm nào được nhận.
- (`/mimo`) Sửa lỗi cách xác định các vật phẩm có giá trị.
- (`/mimo`) Xử lý lỗi -510001.
- (`/mimo`) Đã khắc phục sự cố trong đó các vật phẩm có giá trị được tính làm đồ trang trí cho HSR.
- (`/mimo`) Vô hiệu hóa nút rút thăm xổ số khi đạt đến giới hạn.
- (`/challenge zzz`) Sửa lỗi icon Bangboo sai trong thẻ.
- (`/events`) Sửa lỗi tiến trình của La Hoàn Thâm Cảnh.
- (`/gacha-log view`) Đã sửa lỗi số lần quay gacha từ độ hiếm cuối cùng.
- Đã sửa lỗi logic tạo thư mục hình ảnh tĩnh.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.15.5...v1.15.6) trên GitHub.

## v1.15.5

### Tính năng mới

- (`/mimo`) Tự động hoàn thành tác vụ yêu cầu bình luận trên một bài viết.
- (`/mimo`) Tự động hoàn thành tác vụ yêu cầu theo dõi một đề mục.
- (`/mimo`) Thêm tính năng rút thưởng.
- (`/mimo`) Thêm cài đặt thông báo.
- (`/profile zzz`) Thêm cài đặt hình ảnh để sử dùng ảnh Phim Ý Cảnh 3 cho thẻ nhân vật.
- (`/profile zzz`) Thêm dử liệu nhân vật Harusama và Miyabi
- (`/search`) Ẩn mục "nội dung chưa phát hành" trong một số máy chủ.

### Cải Tiến

- (`/mimo`) Hiển thị tiến độ tác vụ cho một số tác vụ nhất định.
- (`/mimo`) Hiển thị tên các tác vụ đã hoàn thành trong thông báo.
- (`/mimo`) Cải thiện hiệu suất của các tác vụ tự động.
- (`/challenge zzz shiyu`) Cập nhật bố cục của thẻ.
- (`/challenge zzz shiyu`) Tranh lấy dữ liệu người đại diện hai lần.
- Hiển thị liên kết mời máy chủ Discord trong phần chân trang bị lỗi.
- Bỏ đặt trạng thái tải mục khi có lỗi.
- Thêm nhãn bật/tắt cho các nút chuyển đổi.
- Logic yêu cầu API proxy được cải thiện.
- Cải thiện logic xử lý lỗi tác vụ tự động.

### Sửa Lỗi

- (`/mimo`) Đã thêm khoảng thời gian ngủ sau khi đổi mã quà tặng phần thưởng MMimo.
- (`/mimo`) Sửa lỗi tác vụ bị thiếu trong danh sách tác vụ.
- (`/mimo`) Sửa lỗi nhiệm vụ bình luận không được hoàn thành.
- (`/mimo`) Sửa lỗi gửi thông báo khi không có nhiệm vụ nào được hoàn thành.
- (`/mimo`) Chỉ hiển thị tài khoản HoYoLAB trong phần tự động điền.
- (`/mimo`) Sửa lỗi `QuerySetError` trong các tác vụ tự động.
- (`/mimo`) Đã sửa lỗi bình luận bài viết không bị xóaa.
- (`/mimo`) Xử lý các trường hợp Mimo Du Lịch không có sẵn cho trò chơi.
- (`/profile zzz`) Sửa lỗi điểm nổi bật của chỉ số phụ không được thêm vào thẻ.
- (`/profile zzz`) Sửa lỗi người đại diện được xác định là được lưu trong bộ nhớ đệm trong khi thực tế không được lưu.
- (`/characters zzz`) Sữa lỗi đếm sai số lượng người đại diện.
- (`/gacha-log upload`) Đã khắc phục sự cố khi nhập Nhật ký Gacha từ zzz.rng.moe.
- (`/redeem`) Sửa lỗi tài khoản Miyoushe được hiển thị trong tự động điền.
- (`/build genshin`) Xử lý tỷ lệ sử dụng bị thiếu đối với một số ký tự.
- (`/events`) Đã sửa lỗi các banner Bước Nhảy HSR trong tương lai được hiển thị là "chưa có sẵn".
- Thích ứng với các khóa ZenlessData mới.
- Đã khắc phục sự cố với API Hakushin.
- Nắm bắt các ngoại lệ chung trong phương thức `dm_user`.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.15.4...v1.15.5) trên GitHub.

## v1.15.4

### Tính năng mới

- (`/build genshin`) Hiển thị thông tin về sức mạnh tổng hợp của một nhân vật.
- (`/mimo`) Thêm lênh quản lý Mimo Du Lịch

### Cải Tiến

- (`/build genshin`) Cải thiện thiết kế thẻ nhân vật
- (`/notes`) Sử dụng API Lịch Sự Kiện để kiểm tra Sự kiện Vị Diện Nứt Vỡ.

### Sửa lỗi

- (`/build genshin`) Sửa một số vấn đề về UI.
- (`/events`) Sửa một số vấn đề làm cho lệnh không thể truy cập được.
- (`/gacha-log upload`) Sửa lỗi `ValidationError` với dữ liệu UIGF.
- (`/gacha-log upload`) Sửa lỗi `KeyError` với UIGF phiên bản cũ hơn 3.0.
- (`/search`) Sửa các lựa chọn tự động hoàn thành trùng lặp.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.15.3...v1.15.4) trên GitHub.

## v1.15.3

Lỗi code trong phiên bản trước đã xẩy ra lỗi "nhiều yêu cầu quá, vui lòng thử lại" khi người dùng đăng nhập, vui lòng xem [bài đăng này](/vi/too-many-requests/) để biết thêm thông tin.

### Tính năng mới

- (`/profile zzz`) Thêm bộ chọn để chọn thuộc tính phụ mà bạn muốn tô đậm.
- (`/profile hsr`) Thêm dữ liệu thẻ Fugue và Sunday.

### Cải Tiến

- (`/redeem`) Ẩn link mã đổi bằng chính mã đó.
- (`/challenge genshin theater`, `/challenge genshin abyss`) Hiển thị nguyên tố Nhà Lữ Hành trong thẻ.
- (`/accounts`) Thêm thông báo lỗi tùy chỉnh cho lỗi "nhiều yêu cầu quá".

### Sửa lỗi

- Sửa lỗi nơi các lệnh không được dịch sang ngôn ngữ khác.
- Sửa lỗi nơi các cách thức hết thời gian chờ không được đóng đúng cách.
- Sửa API logic thử lại và logic xử lý lỗi.
- Sửa lỗi `ValueError` trong một số lệnh.
- Sửa lỗi cách thức hết thời gian chờ quá ngắn.
- Xử lý lỗi `KeyError` trong điểm cuối chuyển hướng máy chủ web.
- (`/profile`) Xử lý lỗi `EnkaAPIError` khi lấy dữ liệu từ Enka Network API.
- (`/profile`) Xử lý lỗi Enka Network API hết thời gian chờ cổng kết nối một cách nhẹ nhàng.
- (`/profile`) Sửa lỗi `BadRequestError` khi tạo ảnh AI.
- (`/profile`) Sửa lỗi `BadRequestError` khi tải ảnh lên.

### Nhật ký thay đổi

Xem [danh sách thay đổi đầy đủ](https://github.com/seriaati/hoyo-buddy/compare/v1.15.2...v1.15.3) trên GitHub.

## v1.15.2 và trước đó

Các ghi chú phát hành trước đó đã được viết trong kênh #updates trong [Máy chủ Discord](https://link.seria.moe/hb-dc) của chúng tôi.
