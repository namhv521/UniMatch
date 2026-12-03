# Kịch bản bảo vệ khóa luận UniMatch trong 7–8 phút

**Hoàng Văn Nam · 11236160 · Lớp 65B · GVHD ThS. Nguyễn Quốc Thái**

**Mốc tập nói 7:35**, gồm khoảng **1:55 demo** và **25 giây dự phòng** đến mốc 8:00. Lời thoại nằm trong khối trích dẫn. Phần *thao tác* dùng để nhìn nhanh khi tập.

Slide đi kèm: [Slide thuyết trình UniMatch](Slide_ThuyetTrinh_UniMatch_11236160_HoangVanNam.pptx). Tập trả lời sau phần trình bày bằng [45 câu hỏi phản biện](45_cau_hoi_phan_bien_UniMatch.md).

| Slide | Nội dung | Bắt đầu | Thời lượng |
| --- | --- | ---: | ---: |
| 1 | Giới thiệu | 0:00 | 0:20 |
| 2 | Nội dung trình bày | 0:20 | 0:15 |
| 3 | Bối cảnh và bài toán | 0:35 | 0:45 |
| 4 | Hướng nghiên cứu và phương pháp thực hiện | 1:20 | 0:45 |
| 5 | Phương pháp phân bổ chi tiết | 2:05 | 0:55 |
| 6 | Kiến trúc & Công nghệ hệ thống UniMatch | 3:00 | 0:35 |
| 7 | Nội dung thực hiện: 3 Vai trò & 4 Mô-đun chính | 3:35 | 0:35 |
| 8 | Demo trực tiếp: Cổng Sinh viên & Cổng Giảng viên | 4:10 | 1:05 |
| 9 | Demo trực tiếp: Cổng Trưởng khoa | 5:15 | 0:50 |
| 10 | Kết quả thực nghiệm (2025.3) & Kiểm thử | 6:05 | 0:50 |
| 11 | Kết luận và Định hướng phát triển | 6:55 | 0:30 |
| 12 | Kết thúc | 7:25 | 0:10 |

## Slide 1 · 0:00–0:20 · Giới thiệu

> Kính thưa Quý Thầy/Cô trong Hội đồng chấm Khóa luận Tốt nghiệp. Em tên là Hoàng Văn Nam, sinh viên lớp 65B, chuyên ngành Công nghệ thông tin. Giảng viên hướng dẫn của em là thầy Nguyễn Quốc Thái. Hôm nay em xin phép trình bày về bài khóa luận của mình có tên là **Hệ thống hỗ trợ phân bổ sinh viên và giảng viên hướng dẫn khóa luận — UniMatch**.

---

## Slide 2 · 0:20–0:35 · Nội dung trình bày

> Bài trình bày gồm bốn phần. Em xin bắt đầu với bối cảnh của đề tài, sau đó trình bày hướng nghiên cứu và phương pháp thực hiện. Phần ba là kiến trúc hệ thống, sản phẩm thực tế và kết quả thực nghiệm. Cuối cùng là kết luận và hướng phát triển.

*(Nhắc nhỏ: trên Slide 2 ở Canva/PowerPoint, bạn nhớ đổi chữ “Bố cục khóa luận” ở mục `03` thành “Kiến trúc hệ thống” cho khớp với Slide 6 mới.)*

---

## Slide 3 · 0:35–1:20 · Bối cảnh và bài toán

> Thực tế mỗi đợt phân công khóa luận tại khoa, em nhận thấy quy trình hiện tại đang khá thủ công và gặp nhiều bất cập: giảng viên vừa phải gửi email vừa phải đăng thông báo trên website của khoa để khảo sát kỹ năng, đề tài dự kiến và nguyện vọng của sinh viên.
>
> Tuy nhiên, có một số sinh viên vì lý do nào đó không nhận được email hoặc không tìm thấy bài đăng trên web khoa, đồng nghĩa không điền được form khảo sát đó; theo quy trình hiện tại, các bạn sẽ được chia đều cho giảng viên theo thứ tự tên từ trên xuống dưới. Cách chia cơ học như vậy khiến sinh viên và giảng viên dễ có nhiều điểm chưa phù hợp với nhau, gây khó khăn từ khâu giao tiếp đến phương pháp làm bài. Do đó, em xây dựng hệ thống **UniMatch** để số hóa và tối ưu toàn bộ quy trình này.

---

## Slide 4 · 1:20–2:05 · Hướng nghiên cứu và phương pháp thực hiện

> Để giải quyết bài toán trên, hướng nghiên cứu của em gồm ba phần nối tiếp: chuẩn hóa dữ liệu theo học kỳ, đo mức độ tương thích chuyên môn, và tối ưu phân bổ toàn đợt theo chỉ tiêu.
>
> Thứ nhất về dữ liệu, em sử dụng hồ sơ của 17 giảng viên và các khóa luận công khai đến tháng 8 năm 2026, chia theo học kỳ để chống rò rỉ tương lai: từ cuối năm 2024 trở về trước vào tập V1, nối tiếp V2, V3 và giữ riêng 19 hồ sơ kỳ 2025.3 để đánh giá độc lập. Hồ sơ sinh viên được chuẩn hóa theo bộ 133 khái niệm.
>
> Thứ hai để đo độ phù hợp, hệ thống gộp đề tài, lĩnh vực và kỹ năng thành hồ sơ E4, mã hóa bằng bộ TF-IDF cố định trên 87 hồ sơ V1 rồi tính điểm cosine, kèm mốc 15 phần trăm để nhận biết các cặp cần rà soát thêm.
>
> Thứ ba về tối ưu phân bổ, từ ma trận điểm tương thích và chỉ tiêu, em đối chiếu phương pháp tối ưu tĩnh Exact Hungarian với hai mô hình học tăng cường Maskable PPO và Masked DQN trong mô hình quá trình quyết định Markov (MDP).

---

## Slide 5 · 2:05–3:00 · Phương pháp phân bổ chi tiết

> Cụ thể, với Exact Hungarian, em dùng toàn bộ ma trận điểm và chỉ tiêu để tìm phương án có tổng điểm mục tiêu cao nhất. Đây là mốc cận trên tĩnh để đối chiếu cho hai mô hình học tăng cường.
>
> Với PPO và DQN, mỗi bước hệ thống xét một sinh viên trên không gian trạng thái 420 chiều mô tả hồ sơ, điểm tương thích, nguyện vọng và số chỗ còn lại của 17 giảng viên. Để đảm bảo 0 vi phạm ràng buộc, em dùng mặt nạ hành động bốn lớp có kiểm tra nhìn trước *(look-ahead)*: chẳng hạn, nếu sinh viên đang xét có thể chọn thầy A hoặc thầy B, còn bạn phía sau chỉ có thể vào thầy A, mặt nạ hành động sẽ giữ lại chỗ cuối của thầy A cho bạn phía sau.
>
> Về huấn luyện, em áp dụng học tăng cường liên tục: mô hình V2 học nối tiếp từ V1 và V3 học nối tiếp từ V2, dùng chung cấu trúc mạng và `seed` để đối chiếu công bằng. Trong mỗi kỳ đều đi qua bốn vòng từ R1 đến R4: R1 khởi tạo hoặc kế thừa từ kỳ trước; R2 tích hợp thêm tín hiệu nguyện vọng sinh viên; R3 tích hợp tín hiệu tiếp nhận hướng dẫn từ dữ liệu lịch sử; và R4 là mốc chốt cuối kỳ để đóng gói 6 checkpoint đánh giá — còn việc đưa thêm nhật ký duyệt trực tiếp và điểm bảo vệ thực tế vào vòng R4 là phần em định hướng cho giai đoạn phát triển tiếp theo.

---

## Slide 6 · 3:00–3:35 · Kiến trúc & Công nghệ hệ thống UniMatch

> Chuyển sang phần ba về kiến trúc hệ thống, sản phẩm thực tế và kết quả thực nghiệm. Trên sơ đồ bên trái, hệ thống tách biệt hoàn toàn giai đoạn huấn luyện ngoại tuyến em vừa trình bày ở slide trước với tầng phục vụ trực tuyến. Các checkpoint R4 và bộ TF-IDF được đóng gói cố định; khi vận hành, giao diện web của ba vai trò gọi qua `FastAPI` để xử lý nghiệp vụ, chạy lõi phân bổ Hungarian, PPO, DQN và lưu toàn bộ trạng thái theo từng học kỳ vào cơ sở dữ liệu.
>
> Ở cột bên phải, hệ thống được xây dựng bằng `FastAPI`, `PyTorch`, `Stable-Baselines3`, `SciPy` trên giao diện web thuần gọn nhẹ, hỗ trợ đóng gói `Docker` và có chế độ chạy cục bộ khi không kết nối API mô hình ngôn ngữ bên ngoài. Về nghiệp vụ, hệ thống tách quyền rõ ba vai trò, bảo toàn các cặp giảng viên đã nhận trước, cho phép lưu nháp và bắt buộc ghi lý do kèm lịch sử phiên bản khi chỉnh sửa ngoại lệ.

---

## Slide 7 · 3:35–4:10 · Nội dung thực hiện: 3 Vai trò & 4 Mô-đun chính

> Từ kiến trúc đó, quy trình trên UniMatch được khép kín qua ba vai trò nối tiếp nhau. Đầu tiên, **Sinh viên** làm khảo sát năng lực, chuẩn hóa đề tài, xem gợi ý giảng viên với ngưỡng 15 phần trăm, gửi tối đa ba nguyện vọng và hỏi đáp với trợ lý học thuật. Tiếp theo, **Giảng viên** lọc và đọc hồ sơ đã chuẩn hóa, duyệt nhận hướng dẫn theo hạn ngạch cá nhân và theo dõi ba mốc khóa luận. Cuối cùng, **Trưởng khoa** nhập danh sách CSV, khóa nguyện vọng, chạy đối sánh ba thuật toán và công bố kết quả.
>
> Bên dưới là bốn mô-đun kỹ thuật cốt lõi vận hành quy trình này: chuẩn hóa hồ sơ lai kết hợp LLM và bộ taxonomy; ma trận kỹ năng chuẩn hóa cho 17 giảng viên; trợ lý RAG bốn lớp Guardrails kết hợp BM25, E4 và RRF để chặn hỏi ngoài lề hay viết hộ và luôn trích dẫn nguồn; cùng mô-đun đối sánh song song Hungarian, PPO và DQN. Ngay sau đây, em xin minh họa trực tiếp luồng hoạt động trên sản phẩm.

---

## Slide 8 · 4:10–5:15 · Demo trực tiếp: Cổng Sinh viên & Cổng Giảng viên

*(Thao tác song song trên trình duyệt; nếu mạng chậm hoặc không mở live thì chỉ trực tiếp hai ảnh chụp trên slide.)*

> Đầu tiên là **Chặng 1 ở cổng Sinh viên**. Sau khi sinh viên nhập ý tưởng đề tài bằng văn nói tự do, hệ thống chuẩn hóa thành tên đề tài, tóm tắt và các nhãn kỹ năng học thuật chuẩn. Từ đó, hệ thống xếp hạng giảng viên theo điểm tương thích E4 kèm giải thích các kỹ năng trùng khớp để sinh viên chọn tối đa ba nguyện vọng. Ở khung trợ lý RAG bên cạnh, khi hỏi câu đúng phạm vi như *“Hồ sơ của em hợp ai?”*, trợ lý trả lời kèm nguồn kiểm chứng; còn khi thử câu hỏi ngoài lề, lớp Guardrail lập tức từ chối.
>
> Tiếp theo sang **Chặng 2 ở cổng Giảng viên**. Giảng viên có thể lọc sinh viên theo tên, kỹ năng và xem điểm E4 tương ứng. Khi giảng viên bấm **Nhận hướng dẫn**, hệ thống ghi nhận cặp này và tự động rút các nguyện vọng đang chờ khác của sinh viên đó; đồng thời giữ nguyên cặp đã nhận làm ràng buộc cứng khi Trưởng khoa chạy phân bổ toàn đợt.

---

## Slide 9 · 5:15–6:05 · Demo trực tiếp: Cổng Trưởng khoa

> Sang **Chặng 3 ở cổng Trưởng khoa**. Đầu tiên ở bước quản trị đầu vào, Trưởng khoa theo dõi tiến độ hồ sơ của danh sách tám sinh viên nhập từ CSV cùng ma trận kỹ năng của 17 giảng viên.
>
> Bước thứ hai, sau khi khóa nộp nguyện vọng, Trưởng khoa chạy song song ba thuật toán Hungarian, PPO và DQN trên cùng danh sách và chỉ tiêu, trong đó các cặp giảng viên đã nhận trước được giữ nguyên hoàn toàn.
>
> Bước thứ ba và thứ tư, nếu cần điều chỉnh thủ công ở trường hợp ngoại lệ, hệ thống bắt buộc nhập lý do giải trình và lưu lịch sử phiên bản. Khi bấm công bố kết quả chính thức và xuất tệp Excel hoặc CSV, kết quả được đồng bộ ngay sang cổng Sinh viên cùng ba mốc theo dõi khóa luận. Sau phần sản phẩm, em xin trình bày kết quả thực nghiệm và kiểm thử hệ thống.

---

## Slide 10 · 6:05–6:55 · Kết quả thực nghiệm (2025.3) & Kiểm thử

> Trên tập đánh giá ngoài kỳ `2025.3` gồm 19 sinh viên và 17 giảng viên, kết quả nổi bật đầu tiên là cả bảy phương án trên bảng — gồm `Hungarian`, ba checkpoint `PPO` và ba checkpoint `DQN` ở mốc `R4` — đều phân bổ đủ 19 trên 19 sinh viên với **0 vi phạm**.
>
> Xét theo điểm mục tiêu trung bình, **Exact Hungarian** đạt cao nhất là **0,1388**, đóng vai trò cận trên tối ưu tĩnh toàn cục. Trong nhóm học tăng cường, **PPO V2-R4** đạt cao nhất với **0,1130**, tương đương khoảng **81,4 phần trăm** điểm của Hungarian. Tuy nhiên, nếu nhìn sang cột **P10** — tức phân vị 10 phần trăm ở nhóm các cặp có điểm tương thích thấp — thì **PPO V3-R4** lại đạt cao nhất trong nhóm RL là **0,0665**, cho thấy việc học nối tiếp sang V3 giúp cải thiện vùng đáy dù điểm trung bình giảm nhẹ.
>
> Về kiểm thử phần mềm ở góc dưới phải, toàn bộ kiểm thử và build phía giao diện frontend đều đạt; phía backend `pytest` ghi nhận **668 trên 673** ca đạt, 4 ca bỏ qua liên quan môi trường PostgreSQL và 1 ca lỗi ở bài test RL độc lập, không ảnh hưởng tới luồng phục vụ trên web. Tiếp theo em xin trình bày phần kết luận và hướng phát triển.

---

## Slide 11 · 6:55–7:25 · Kết luận và Định hướng phát triển

> Cuối cùng là phần bốn: **kết luận và hướng phát triển**. Về kết quả đạt được, khóa luận đã xây dựng hoàn chỉnh hệ thống **UniMatch** cho ba vai trò là Sinh viên, Giảng viên và Trưởng khoa, thay thế quy trình gửi biểu mẫu rời rạc bằng luồng xử lý tập trung, tích hợp chuẩn hóa hồ sơ và Trợ lý RAG có bốn lớp Guardrails.
>
> Về mặt thuật toán, cơ chế mặt nạ hành động bốn lớp và bước hậu kiểm giúp toàn bộ các phương án đều phân bổ đủ 100 phần trăm sinh viên với 0 vi phạm trên tập kiểm thử ngoài `2025.3`. Kết quả thực nghiệm cũng định lượng rõ khoảng cách giữa cận trên tối ưu tĩnh Hungarian đạt 0,1388 với PPO V2-R4 đạt khoảng 81,4 phần trăm, đồng thời cho thấy PPO V3-R4 cải thiện tốt hơn ở phân vị thấp P10. Bên cạnh đó, hệ thống tách riêng đề xuất tự động với quyết định công bố của Trưởng khoa và lưu đầy đủ lịch sử chỉnh sửa thủ công.
>
> Tuy vậy, khóa luận vẫn còn hai hạn chế là tập đánh giá ngoài hiện mới gồm 19 hồ sơ, chạy với một hạt giống ngẫu nhiên trên dữ liệu hồi cứu, và vòng R4 chưa có nhật ký duyệt thật cũng như điểm bảo vệ khóa luận. Trong hướng phát triển tiếp theo, em đặt mục tiêu thu thập hồ sơ sinh viên trước thời điểm phân công theo đúng chỉ tiêu thực tế của khoa, bổ sung nhật ký duyệt thật cùng điểm ba mốc và điểm bảo vệ vào chu trình học tăng cường, đồng thời đánh giá lặp với nhiều seed qua nhiều học kỳ liên tiếp cùng ý kiến chuyên gia.

---

## Slide 12 · 7:25–7:35 · Kết thúc

> Em xin trân trọng cảm ơn thầy hướng dẫn **Nguyễn Quốc Thái** và Quý Thầy/Cô trong Hội đồng đã lắng nghe. Em xin phép tiếp nhận các ý kiến góp ý và câu hỏi phản biện từ Quý Thầy/Cô ạ.

## Tập demo và phương án dự phòng

- Chạy từ thư mục gốc bằng `python scripts/run_demo.py --open-browser`. Cờ `--reset` xóa trạng thái demo cục bộ để nạp lại dữ liệu mẫu. Dùng cờ này trước buổi tập nếu cần tạo lại yêu cầu chờ.
- Tập chuyển nhanh theo đúng thứ tự **Nguyễn Minh Anh → Giảng viên → Trưởng khoa**. Dùng hồ sơ đã chuẩn hóa thay vì gõ lại trên sân khấu. Khi tập đủ giờ, có thể thử chọn phương án, công bố trong kỳ demo, rồi quay về cổng sinh viên để thấy kết quả.
- Nếu trình duyệt phản hồi chậm hoặc bộ mô hình không tải được, giữ lời thoại và dùng nội dung slide 8–9. Lời chuyển ngắn: “Em xin minh họa luồng trên slide. Sinh viên gửi nguyện vọng, giảng viên xác nhận, rồi trưởng khoa kiểm tra phương án, xem lịch sử và công bố.”
- Nếu kết thúc demo sớm, dùng khoảng trống để chỉ một cặp đã nhận hoặc giải thích P10. Nếu đến **6:15** mới sang slide 10, bỏ câu về kiểm thử và đi thẳng đến kết luận sau khi nêu điểm Hungarian, PPO V2 và P10 của PPO V3.
- Các mốc là ngân sách thời gian. Tập một lượt có bấm giờ gồm cả chuyển vai trò, chờ tải và chuyển slide để chốt nhịp nói cá nhân.
