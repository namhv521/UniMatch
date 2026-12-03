# Kịch bản bảo vệ khóa luận UniMatch trong 7–8 phút

**Hoàng Văn Nam · 11236160 · Lớp 65B · GVHD ThS. Nguyễn Quốc Thái**

**Mốc tập nói 7:35**, gồm khoảng **2:00 demo** và **25 giây dự phòng** đến mốc 8:00. Lời thoại nằm trong khối trích dẫn. Phần *thao tác* dùng để nhìn nhanh khi tập.

Slide đi kèm: [Slide thuyết trình UniMatch](Slide_ThuyetTrinh_UniMatch_11236160_HoangVanNam.pptx). Tập trả lời sau phần trình bày bằng [45 câu hỏi phản biện](45_cau_hoi_phan_bien_UniMatch.md).

| Slide | Nội dung | Bắt đầu | Thời lượng |
| --- | --- | ---: | ---: |
| 1 | Chào và giới thiệu đề tài | 0:00 | 0:20 |
| 2 | Bố cục | 0:20 | 0:15 |
| 3 | Bối cảnh và bài toán | 0:35 | 0:45 |
| 4 | Dữ liệu và E4 | 1:20 | 0:45 |
| 5 | Hungarian, PPO và DQN | 2:05 | 0:55 |
| 6 | Bố cục khóa luận và kiến trúc | 3:00 | 0:30 |
| 7 | Ba vai trò và mô-đun chính | 3:30 | 0:30 |
| 8 | Demo sinh viên và giảng viên | 4:00 | 1:05 |
| 9 | Demo trưởng khoa | 5:05 | 0:55 |
| 10 | Kết quả 2025.3 và kiểm thử | 6:00 | 0:55 |
| 11 | Kết luận và hướng tiếp theo | 6:55 | 0:30 |
| 12 | Cảm ơn | 7:25 | 0:10 |

## Slide 1 · 0:00–0:20 · Giới thiệu

> Kính thưa quý thầy cô trong Hội đồng. Em là Hoàng Văn Nam, sinh viên lớp 65B, chuyên ngành Công nghệ thông tin. Dưới sự hướng dẫn của Thạc sĩ Nguyễn Quốc Thái, em thực hiện khóa luận UniMatch, hệ thống hỗ trợ phân bổ sinh viên và giảng viên hướng dẫn khóa luận.

## Slide 2 · 0:20–0:35 · Bố cục

> Bài trình bày gồm bốn phần. Em sẽ bắt đầu với bối cảnh và ý nghĩa của đề tài, sau đó trình bày phương pháp, minh họa sản phẩm cùng kết quả thực nghiệm, rồi kết thúc bằng hướng phát triển.

## Slide 3 · 0:35–1:20 · Bối cảnh và bài toán

> Vào mỗi đợt phân công khóa luận, giảng viên gửi email và đăng thông báo trên website của khoa để hỏi sinh viên muốn làm đề tài gì, có kỹ năng nào và muốn được ai hướng dẫn. Nếu một bạn bỏ lỡ thông báo và chưa điền biểu mẫu, bạn có thể được chia về một giảng viên theo thứ tự tên trong danh sách.
>
> Ví dụ, một bạn muốn làm đề tài về xử lý ngôn ngữ nhưng thông tin đó chưa đến được người phân công. Bạn vẫn có người hướng dẫn, nhưng có thể phải đổi hướng đề tài hoặc mất thêm thời gian để thống nhất cách làm.
>
> Từ tình huống đó, em xây dựng UniMatch để khoa tập trung hồ sơ và nguyện vọng, rồi đề xuất cách ghép theo chuyên môn và chỉ tiêu để trưởng khoa xem xét trước khi công bố.

## Slide 4 · 1:20–2:05 · Dữ liệu và E4

> Để biết một sinh viên phù hợp với giảng viên nào, em bắt đầu từ hồ sơ 17 giảng viên trong khoa và các khóa luận công khai đến tháng 8 năm 2026. V1 gộp dữ liệu lịch sử từ nhiều năm, còn V2 và V3 tương ứng với kỳ 2025.1 và 2025.2. Em giữ riêng 19 hồ sơ kỳ 2025.3 và chỉ dùng để đánh giá sau khi đã chốt mô hình, tránh đưa dữ liệu kỳ sau vào huấn luyện.
>
> Ở bên phải slide là E4, hồ sơ kết hợp đề tài đã chuẩn hóa, lĩnh vực quan tâm và kỹ năng công nghệ. Em dùng TF-IDF để biểu diễn văn bản, rồi dùng cosine để tính độ tương đồng. Trên giao diện, các cặp dưới mốc 15 phần trăm được đánh dấu để rà soát thêm. Từ ma trận điểm này, bước tiếp theo là phân bổ theo chỉ tiêu.

*Nếu hội đồng hỏi về bảng dữ liệu: V1–V3 có 178 hồ sơ huấn luyện và 46 hồ sơ validation. Bộ TF-IDF được khớp trên 87 hồ sơ huấn luyện V1 rồi giữ cố định qua các kỳ.*

## Slide 5 · 2:05–3:00 · Phương pháp phân bổ

> Em dùng Hungarian làm mốc tối ưu tĩnh. Thuật toán nhìn toàn bộ đợt cùng lúc và chọn phương án có tổng điểm mục tiêu cao nhất trong các phương án hợp lệ. Với PPO và DQN, em xét lần lượt từng sinh viên. Trạng thái 420 chiều mô tả điểm tương thích, nguyện vọng, chỉ tiêu còn lại và mức độ đầy đủ của dữ liệu.
>
> Trước mỗi bước, mặt nạ loại những lựa chọn không hợp lệ và kiểm tra xem các sinh viên phía sau còn ghép đủ được hay không. Ví dụ, nếu bạn sau chỉ có thể vào giảng viên A, hệ thống sẽ giữ chỗ A khi bạn đang xét vẫn có thể vào B. PPO học chính sách chọn hành động, còn DQN học giá trị của từng hành động. Hai mô hình được huấn luyện nối tiếp qua ba phiên bản. Em lưu mốc R4 cuối mỗi phiên bản, tổng cộng sáu checkpoint để đối chiếu.

## Slide 6 · 3:00–3:30 · Bố cục và kiến trúc

> Báo cáo có năm chương, từ hiện trạng và cơ sở lý thuyết đến phương pháp, thiết kế và thực nghiệm. Trên sơ đồ, mô hình được huấn luyện ngoại tuyến. Khi vận hành, giao diện gọi FastAPI để quản lý hồ sơ, nguyện vọng và chạy bộ phân bổ với mô hình đã đóng gói. Cơ sở dữ liệu lưu trạng thái theo học kỳ và lịch sử công bố, để khoa xem lại phương án đã dùng.

## Slide 7 · 3:30–4:00 · Ba vai trò

> Sinh viên khai hồ sơ, xem lý do gợi ý và gửi tối đa ba nguyện vọng. Giảng viên xem hồ sơ, phản hồi theo chỉ tiêu và theo dõi các mốc khóa luận. Trưởng khoa quản lý danh sách, so sánh phương án và chốt kết quả. Bốn mô-đun hỗ trợ quy trình này là chuẩn hóa hồ sơ, ma trận kỹ năng giảng viên, trợ lý RAG có kiểm soát và bộ đối sánh ba thuật toán. Em xin chuyển sang demo.

## Slide 8 · 4:00–5:05 · Demo sinh viên và giảng viên

*4:00–4:40. Chuyển sang trình duyệt, mở Nguyễn Minh Anh đã có hồ sơ. Chỉ phần trước/sau, một gợi ý kèm nhãn và danh sách nguyện vọng. Nếu phản hồi nhanh, bấm “Hồ sơ của em hợp ai?” và chỉ nguồn. Dành nút thử Guardrail cho lúc tập hoặc khi hội đồng hỏi thêm.*

> Đây là hồ sơ đã chuẩn bị của một sinh viên. Từ mô tả ban đầu, UniMatch tạo tên đề tài, tóm tắt và nhãn kỹ năng để giảng viên đọc nhanh. Khi xem gợi ý, sinh viên thấy cả điểm E4 và căn cứ chuyên môn, chẳng hạn nhãn xử lý ngôn ngữ hoặc RAG. Sinh viên có thể gửi tối đa ba nguyện vọng. Trợ lý học vụ bên cạnh dùng nguồn đã lập chỉ mục để trả lời và dẫn nguồn khi có căn cứ.

*4:40–5:05. Chuyển sang giảng viên có yêu cầu chờ, mở hồ sơ và bấm **Nhận hướng dẫn** trên dữ liệu demo. Chỉ trạng thái đã nhận.*

> Ở cổng giảng viên, em mở một nguyện vọng đang chờ và xác nhận nhận hướng dẫn. Hệ thống ghi nhận cặp này và rút những nguyện vọng còn chờ của cùng sinh viên. Khi trưởng khoa chạy phân bổ tự động, thuật toán sẽ giữ cặp đã được xác nhận.

## Slide 9 · 5:05–6:00 · Demo trưởng khoa

*Chuyển vai trò trưởng khoa. Chỉ danh sách 8 sinh viên. Khóa nguyện vọng nếu kỳ đang mở và chạy so sánh. Nếu đến 5:40 bảng chưa hiện, dùng ảnh trên slide. Sau khi thấy bảng, chỉ một cặp đã nhận và khu vực lưu nháp/công bố. Quay lại slide 10 ở 6:00.*

> Đây là kỳ demo với tám sinh viên. Sau khi khóa nguyện vọng, trưởng khoa có thể so sánh Hungarian, PPO và DQN trên cùng đầu vào. Em kiểm tra cặp vừa được nhận ở bước trước khi xem các phương án.
>
> Sau đó trưởng khoa chọn phương án để rà soát. Hệ thống ghi lịch sử chỉnh sửa, và khi công bố ngoại lệ, trưởng khoa phải nhập lý do. Kết quả chính thức sẽ hiện ở cổng sinh viên và có thể xuất Excel hoặc CSV. Em xin chuyển sang tập đánh giá của khóa luận, gồm 19 hồ sơ.

## Slide 10 · 6:00–6:55 · Kết quả thực nghiệm

> Trên tập ngoài 2025.3, Hungarian và sáu checkpoint RL đều phân bổ đủ 19 trên 19 sinh viên, với không vi phạm các ràng buộc được hậu kiểm. Hungarian đạt điểm mục tiêu trung bình 0,1388. PPO V2-R4 tốt nhất trong nhóm RL theo điểm mục tiêu, đạt 0,1130, tương đương khoảng 81,4 phần trăm điểm của Hungarian.
>
> Nếu nhìn nhóm có điểm tương thích thấp, PPO V3-R4 có P10 cao nhất trong nhóm RL, đạt 0,0665. Hai checkpoint dẫn đầu theo hai tiêu chí khác nhau. Kết quả này ủng hộ việc dùng Hungarian khi đã có đầy đủ dữ liệu của đợt và mục tiêu là tối đa tổng điểm. Ở phần kiểm thử phần mềm, lần chạy được ghi trên slide có 668 ca đạt, 4 ca bỏ qua và 1 ca lỗi ở bộ kiểm thử RL.

## Slide 11 · 6:55–7:25 · Kết luận

> Kết quả chính của đề tài là cổng phân bổ cho ba vai trò và một cách đối chiếu thuật toán trên cùng dữ liệu, cùng ràng buộc. Hiện tập ngoài có 19 hồ sơ hồi cứu và kết quả dựa trên một seed. Bước tiếp theo của em là thu hồ sơ trước lúc phân công, ghi nhận chỉ tiêu và phản hồi thật, rồi đánh giá qua nhiều kỳ và nhiều seed với chuyên gia của khoa.

## Slide 12 · 7:25–7:35 · Kết thúc

> Em xin cảm ơn thầy hướng dẫn và quý thầy cô trong Hội đồng đã lắng nghe. Em xin phép tiếp nhận câu hỏi và góp ý.

## Tập demo và phương án dự phòng

- Chạy từ thư mục gốc bằng `python scripts/run_demo.py --open-browser`. Cờ `--reset` xóa trạng thái demo cục bộ để nạp lại dữ liệu mẫu. Dùng cờ này trước buổi tập nếu cần tạo lại yêu cầu chờ.
- Tập chuyển nhanh theo đúng thứ tự **Nguyễn Minh Anh → Giảng viên → Trưởng khoa**. Dùng hồ sơ đã chuẩn hóa thay vì gõ lại trên sân khấu. Khi tập đủ giờ, có thể thử chọn phương án, công bố trong kỳ demo, rồi quay về cổng sinh viên để thấy kết quả.
- Nếu trình duyệt phản hồi chậm hoặc bộ mô hình không tải được, giữ lời thoại và dùng nội dung slide 8–9. Lời chuyển ngắn: “Em xin minh họa luồng trên slide. Sinh viên gửi nguyện vọng, giảng viên xác nhận, rồi trưởng khoa kiểm tra phương án, xem lịch sử và công bố.”
- Nếu kết thúc demo sớm, dùng khoảng trống để chỉ một cặp đã nhận hoặc giải thích P10. Nếu đến **6:15** mới sang slide 10, bỏ câu về kiểm thử và đi thẳng đến kết luận sau khi nêu điểm Hungarian, PPO V2 và P10 của PPO V3.
- Các mốc là ngân sách thời gian. Tập một lượt có bấm giờ gồm cả chuyển vai trò, chờ tải và chuyển slide để chốt nhịp nói cá nhân.
