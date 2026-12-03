# 45 câu hỏi phản biện UniMatch và câu trả lời mẫu

Mỗi lượt, che phần trả lời và tự nói **20–40 giây**. Trả lời thẳng câu hỏi, đưa một căn cứ từ slide hoặc repo, rồi nêu phạm vi nếu cần. Các câu **⭐** nên tập trước. Khi luyện cùng người khác, nhờ họ chọn câu ngẫu nhiên và hỏi tiếp từ chính câu trả lời của bạn.

## Đề tài và đóng góp · Slide 3, 6–7

### 01. ⭐ Đề tài của em giải quyết bài toán gì?

UniMatch hỗ trợ khoa thu hồ sơ và nguyện vọng tập trung, đề xuất cách phân bổ giảng viên theo chuyên môn và chỉ tiêu, rồi cho trưởng khoa rà soát và công bố. Đầu ra em bàn giao gồm cổng ba vai trò và thực nghiệm so sánh các thuật toán dưới cùng điều kiện.

### 02. ⭐ Đóng góp mới của em nằm ở đâu?

Đóng góp của em là thiết kế quy trình cho khoa, xây dựng hồ sơ E4 và môi trường phân bổ có mặt nạ khả thi, sau đó đối chiếu Hungarian, PPO và DQN trên cùng bài toán. Tính mới nằm ở cách đặc tả, tích hợp và đánh giá cho bối cảnh UniMatch. Ba thuật toán là phương pháp có sẵn.

### 03. Google Form kết hợp Excel có làm được bài toán này không?

Có thể thu thông tin và chốt danh sách theo cách đó. UniMatch thêm chuẩn hóa hồ sơ, phân bổ theo chỉ tiêu, đồng bộ trạng thái giữa các vai trò và lưu lịch sử công bố. Muốn định lượng mức tiết kiệm thời gian, em cần đo đối chứng trong một đợt thật.

### 04. Gợi ý giảng viên khác gì phân bổ giảng viên?

Gợi ý xếp hạng giảng viên cho một sinh viên theo mức phù hợp. Phân bổ chọn đồng thời cho toàn đợt, xét chỉ tiêu và các cặp đã xác nhận. Vì vậy, giảng viên đứng đầu danh sách gợi ý có thể hết chỗ khi đưa vào phương án chung.

### 05. Ai có quyền quyết định kết quả cuối cùng?

Trưởng khoa hoặc người điều phối có quyền công bố. Giảng viên xử lý nguyện vọng thuộc phạm vi của mình. Hệ thống tạo phương án và lưu dấu vết để người có thẩm quyền giải trình quyết định.

## Dữ liệu, E4 và sai lệch · Slide 4

### 06. ⭐ Vì sao chia theo học kỳ và em có bao nhiêu hồ sơ?

Tách theo thời gian gần với tình huống dùng dữ liệu lịch sử để đánh giá trên kỳ đến sau. V1 có 87 train và 19 validation, V2 có 46 và 16, V3 có 45 và 11. Tổng cộng 178 train, 46 validation và 19 test ngoài kỳ 2025.3.

### 07. ⭐ Độc lập theo kỳ đã đủ để khẳng định triển khai thật sẽ tốt chưa?

Thực nghiệm dùng dữ liệu hồi cứu từ khóa luận và hồ sơ công khai. Văn bản khóa luận hoàn chỉnh có thể giàu thông tin hơn hồ sơ lúc sinh viên đăng ký. Em cần thu hồ sơ đúng thời điểm phân công và đánh giá tiến cứu để kiểm tra mức độ chuyển giao.

### 08. V1 là năm 2024 hay kéo dài tới tháng 8/2025?

V1 là nhãn nhóm lịch sử của giao thức. Slide dùng tên rút gọn “2024 trở về trước”, trong khi mã đặt cutoff snapshot `2025-08-31`. Khi cần xác định phạm vi thời gian, em dùng quy tắc và danh sách của snapshot, vì nhãn phiên bản và ngày chốt nguồn mô tả hai thông tin khác nhau.

### 09. E1, E2, E3 và E4 là gì? Dấu cộng có nghĩa gì?

E1 biểu diễn thông tin đề tài đã chuẩn hóa, E2 là lĩnh vực quan tâm và E3 là kỹ năng công nghệ. E4 đưa các trường đó vào hồ sơ tổng hợp để so khớp. Dấu cộng trên slide chỉ việc kết hợp nguồn đặc trưng, không phải công thức cộng ba điểm cosine.

### 10. ⭐ Tại sao dùng TF-IDF ký tự 3–5 thay vì embedding từ LLM?

TF-IDF ký tự dễ đóng băng và tái lập, chạy nhẹ, đồng thời so khớp được một phần các biến thể chữ viết và thuật ngữ Việt–Anh. Đổi lại, nó có thể bỏ sót hai cách diễn đạt cùng nghĩa nhưng ít ký tự chung. Embedding là một đối chứng hợp lý cho thực nghiệm tiếp theo trên cùng tập chia.

### 11. Vì sao chỉ fit TF-IDF trên 87 hồ sơ V1?

Vì từ vựng và IDF cũng là tham số học từ dữ liệu. Fit trên V1 train rồi giữ cố định giúp tránh dùng thống kê từ kỳ sau và giữ cùng chuẩn biểu diễn khi so sánh. Từ mới ngoài từ vựng có thể làm điểm kém nhạy, nên cần theo dõi độ phủ khi vận hành.

### 12. ⭐ Mốc 15% có phải xác suất thành công? Vì sao vẫn ghép khi dưới ngưỡng?

Đây là mốc hiển thị của điểm cosine E4, `0,15`, để đánh dấu cặp cần xem kỹ hơn. Điểm cosine chưa được hiệu chuẩn thành xác suất khóa luận thành công. Phân bổ vẫn có thể chọn cặp hợp lệ dưới mốc này để đáp ứng toàn bộ chỉ tiêu và các ràng buộc của đợt.

### 13. Vì sao chọn đúng 15%? Nếu đổi mốc thì sao?

Em sử dụng 15% như một quy ước hiển thị thống nhất trong phiên bản trình bày. Nếu thay mốc, số cặp được gắn nhãn đạt ngưỡng sẽ thay đổi. Muốn gọi một mốc là tối ưu nghiệp vụ, em cần kiểm tra độ nhạy và đối chiếu với đánh giá phù hợp từ chuyên gia hoặc dữ liệu vận hành.

### 14. Sinh viên có tên trong CSV nhưng chưa khai hồ sơ thì xử lý thế nào?

Sinh viên vẫn có mặt trong danh sách phân bổ. Với bản ghi thiếu căn cứ so khớp, hệ thống có thể phân theo điều kiện khả thi và chỉ tiêu, đồng thời thể hiện điểm tương thích là chưa có. Cần phân biệt trường hợp thiếu dữ liệu với trường hợp đã chấm và có điểm thấp.

### 15. Ma trận 17/17 giảng viên có chứng minh được công bằng không?

17/17 là độ bao phủ hồ sơ giảng viên. Ma trận theo tám nhóm năng lực giúp bổ sung thông tin cho giảng viên ít công bố theo định dạng mà bộ thu thập dễ nhận diện. Để đánh giá công bằng, em cần kiểm tra độ đầy đủ giữa các nhóm, tải trên mỗi giảng viên và phân bố chất lượng ghép qua nhiều đợt.

## Thuật toán, MDP và huấn luyện · Slide 5

### 16. ⭐ Hungarian xử lý giảng viên có nhiều chỉ tiêu như thế nào?

Mỗi chỉ tiêu được biểu diễn bằng một chỗ. Ví dụ giảng viên A có hai chỉ tiêu thì ma trận có hai cột chỗ cho A. Bộ giải chọn một chỗ cho mỗi sinh viên, loại cặp không hợp lệ, rồi tối đa tổng utility của cả đợt. Repo gọi `linear_sum_assignment` của SciPy để giải bài toán gán chính xác.

### 17. ⭐ Vì sao dùng RL nếu Hungarian đã tối ưu?

Nếu toàn bộ đầu vào đã biết và mục tiêu là tổng utility tĩnh, em chọn Hungarian. RL là nhánh nghiên cứu để xem một chính sách gán tuần tự học được gì khi trạng thái thay đổi và có thể cập nhật qua các kỳ. Để chứng minh giá trị ở bài toán động, cần thực nghiệm thêm với dữ liệu đến dần và các đối chứng được cấp cùng lượng thông tin.

### 18. ⭐ Hungarian là cận trên của đại lượng nào?

Của tổng utility hoặc utility trung bình trên cùng tập sinh viên, cùng chỉ tiêu và cặp hợp lệ. Trong mã, utility là `score + 0,1 × preference` với nguyện vọng quan sát được theo cấu hình mặc định. Cận đó áp dụng cho hàm đã tối ưu. P10 và các thước đo công bằng cần đánh giá riêng.

### 19. MDP của em gồm những thành phần nào?

Một episode là một đợt phân công. Mỗi bước xét một sinh viên, hành động là chọn giảng viên còn hợp lệ. Trạng thái chứa thông tin các lựa chọn, chỉ tiêu và hồ sơ đang xét. Sau khi chọn, hệ thống giảm một chỗ, chuyển sang sinh viên tiếp theo và phát reward. Episode kết thúc khi xét hết danh sách.

### 20. ⭐ Vì sao trạng thái đúng 420 chiều?

Mỗi giảng viên có 9 giá trị quan sát, với 17 giảng viên là 153 chiều. Hồ sơ sinh viên có 133 đặc trưng và thêm 133 cờ biết hay thiếu. Cộng một chiều tỷ lệ sinh viên còn lại, ta được `9 × 17 + 2 × 133 + 1 = 420`. Thứ tự giảng viên cố định gắn với hợp đồng checkpoint.

### 21. Tại sao 420 chiều vẫn có thể chưa đủ để phân biệt mọi trạng thái?

Môi trường nội bộ biết cấu trúc cặp hợp lệ và danh sách còn lại. Vector cho chính sách quan sát chỉ có thông tin chi tiết của sinh viên hiện tại và các thống kê tóm tắt. Hai phần bài toán còn lại có thể trông giống nhau trên vector, nên môi trường vẫn dùng dữ liệu đầy đủ khi kiểm tra tính khả thi.

### 22. ⭐ Action mask có bốn lớp nào? Cho ví dụ look-ahead.

Kiểm tra giảng viên tham gia, cặp được phép, chỗ còn lại và khả năng ghép đủ phần còn lại. Ví dụ A và B mỗi người có một chỗ. Sinh viên đầu chọn được A hoặc B, sinh viên sau chỉ có A. Look-ahead loại A cho sinh viên đầu để giữ phương án đầu vào B, sau vào A.

### 23. Tổng chỉ tiêu đủ mà vẫn vô nghiệm được không?

Có. Hai sinh viên cùng chỉ được ghép với giảng viên A có một chỗ. Một chỗ trống ở B không giải quyết được vì cả hai cặp với B đều không hợp lệ. Bộ kiểm tra tính khả thi xét cả quan hệ sinh viên–chỗ, ngoài tổng số chỗ.

### 24. ⭐ “0 vi phạm” đến từ mô hình học hay lớp ràng buộc?

Trong so sánh tự động, lớp ràng buộc loại hành động sai, nhìn trước để giữ tính khả thi và hậu kiểm kết quả cuối. Chính sách RL chọn trong tập còn lại để cải thiện chất lượng. 0 vi phạm là kết quả quan sát trên tập đánh giá và theo những ràng buộc đã đặc tả.

### 25. PPO và DQN khác nhau thế nào trong repo?

Maskable PPO là phương pháp on-policy, cập nhật chính sách từ rollout gần đây và chặn các hành động sai trong phân phối chọn. Masked Double DQN là off-policy, dùng replay buffer, mạng online chọn hành động hợp lệ và mạng target đánh giá hành động đó. Q-value là giá trị kỳ vọng, còn xác suất của PPO là xác suất chọn hành động trong chính sách.

### 26. Reward lúc huấn luyện có giống điểm trên slide 10 không?

Reward gồm điểm tương thích, thành phần nguyện vọng, thay đổi mức cân bằng tải và thưởng hoàn tất episode. Slide dùng objective chung trên mỗi sinh viên để so sánh phương án, rồi báo cáo P10 riêng. Do đó, reward huấn luyện có thêm thành phần so với objective dùng để xếp các phương án trên slide.

### 27. ⭐ R1–R4 tích hợp tín hiệu gì? Có nhật ký giảng viên duyệt thật không?

R1 khởi tạo hoặc kế thừa. R2 dùng nguyện vọng khảo sát ở bản ghi ghép được, lần lượt 0, 1 và 18 sinh viên ghép được qua V1–V3. R3 dùng thông tin người hướng dẫn trong hồ sơ lịch sử làm proxy cho tín hiệu kết quả. R4 là mốc cuối để so sánh. Nhật ký duyệt trực tiếp và điểm bảo vệ thực tế là dữ liệu cần thu thêm.

### 28. 1.572.864 bước là gì? SHA-256 dùng để làm gì?

Mỗi vòng ghi 131.072 bước môi trường. Bốn vòng một phiên bản cho 524.288 bước, ba phiên bản cộng dồn 1.572.864 bước theo mỗi chuỗi thuật toán. Một hồ sơ có thể được gặp qua nhiều episode. SHA-256 đối chiếu đúng nội dung checkpoint đã chốt khi nạp lại để phục vụ hoặc tái lập.

### 29. Dùng cùng MLP và seed đã đủ để bảo đảm so sánh công bằng chưa?

Chung đầu vào, ràng buộc, kích thước mạng và seed giúp giảm một số khác biệt. PPO và DQN vẫn khác lịch cập nhật, khai thác mẫu và độ nhạy siêu tham số. Em báo cáo đây là so sánh theo một cấu hình thực nghiệm, và cần lặp nhiều seed để lượng hóa biến thiên.

## Kết quả và phản biện số liệu · Slide 10–11

### 30. ⭐ Ba kết quả cần nhớ nhất là gì?

Trên 19 hồ sơ kỳ 2025.3, bảy phương án trên slide ghép đủ và có 0 vi phạm. Hungarian đạt objective trung bình **0,1388** và P10 **0,0807**. Trong RL, PPO V2-R4 dẫn theo objective **0,1130**, còn PPO V3-R4 dẫn theo P10 **0,0665**.

### 31. ⭐ P10 là gì? P10 tăng có khẳng định công bằng hơn không?

P10 là phân vị 10% của điểm tương thích các cặp đã gán. Nó giúp quan sát vùng điểm thấp mà trung bình dễ che khuất. Với 19 hồ sơ, chỉ một vài cặp đổi điểm đã có thể làm P10 đổi đáng kể. Em dùng P10 như một chỉ báo chất lượng ở vùng thấp và đánh giá công bằng bằng nhiều chỉ số khác.

### 32. Vì sao PPO V3 có P10 tốt hơn V2 nhưng objective thấp hơn?

PPO V3 đạt P10 0,0665 so với 0,0597 của V2, trong khi objective giảm từ 0,1130 xuống 0,1064. Một phương án có thể nâng điểm của các cặp ở vùng thấp nhưng mất điểm ở các cặp khác. Số liệu cho thấy hai tiêu chí đi theo hai hướng trong lần đánh giá này. Nguyên nhân cần kiểm tra theo từng cặp và nhiều lượt chạy.

### 33. ⭐ PPO/DQN có vượt Greedy hoặc Random trên 2025.3 không?

Theo báo cáo ngoài kỳ, Greedy đạt **0,1156** và Random đạt **0,0958** về objective trung bình. PPO tốt nhất đạt **0,1130**, thấp hơn Greedy. Một số checkpoint RL vượt Random, một số thấp hơn. PPO V3 có P10 **0,0665**, cao hơn **0,0553** của Greedy, nhưng Hungarian vẫn dẫn cả hai chỉ số trên tập này.

### 34. ⭐ “81,4%” tính thế nào? Có phải accuracy không?

Lấy objective trung bình của PPO V2-R4 chia cho Hungarian trên cùng tập, `0,112976 / 0,138818 ≈ 81,4%`. Đây là tỷ số giá trị mục tiêu. Muốn báo cáo accuracy hoặc tỷ lệ phân công đúng, trước hết phải xác định nhãn chuẩn nghiệp vụ để đối chiếu.

### 35. Vì sao bảng trong README khác bảng slide 10?

README trình bày một bộ đánh giá Final Test đóng băng khác với các tập V1, V2, V3 có 4, 14 và 11 hồ sơ. Slide 10 dùng báo cáo ngoài kỳ 2025.3 có 19 hồ sơ để đối chiếu sáu checkpoint R4. Em luôn nêu tên tập và kích thước mẫu khi trích số.

### 36. Nên chọn PPO V2-R4 chỉ vì nó tốt nhất trong nhóm RL trên test ngoài không?

Con số này mô tả thứ hạng sau khi xem tập ngoài. Nếu chọn mô hình để triển khai, em xác định tiêu chí từ trước và lựa chọn trên validation. Nếu muốn ra quyết định dựa vào quan sát 2025.3, em cần thêm một tập độc lập để kiểm chứng quyết định đó.

### 37. ⭐ Với 19 mẫu và một seed, em dám kết luận đến đâu?

Em kết luận các phương án ghép đủ, ràng buộc được hậu kiểm và có thứ hạng như báo cáo trên cấu hình này. Muốn suy rộng qua nhiều khóa, cần dữ liệu tiến cứu nhiều kỳ, nhiều seed, thêm baseline đơn giản và đánh giá của giảng viên về chất lượng ghép.

## Sản phẩm, AI và vận hành · Slide 7–9, 11

### 38. ⭐ RAG lấy dữ liệu ở đâu và xếp kết quả thế nào?

Trợ lý truy hồi hồ sơ giảng viên và tài liệu công khai đã đưa vào chỉ mục. BM25 tìm theo từ khóa, cosine E4 bổ sung mức tương tự hồ sơ, rồi hệ thống kết hợp thứ hạng theo RRF có trọng số. Ứng dụng dùng kết quả truy hồi để tạo câu trả lời và gắn nguồn cho những nội dung có căn cứ.

### 39. Bốn guardrails là gì? Chúng có chặn được mọi trường hợp không?

Các lớp kiểm tra gồm dấu hiệu thao túng hoặc truy cập dữ liệu ngoài quyền, yêu cầu viết hộ, câu hỏi ngoài phạm vi học vụ và yêu cầu có căn cứ nguồn. Chúng bao phủ các tình huống đã đặc tả. Cần mở rộng kiểm thử với cách diễn đạt mới và đo cả tỷ lệ chặn nhầm lẫn bỏ lọt.

### 40. Mất mạng hoặc không có API key thì demo thế nào?

Chuẩn hóa và RAG có đường xử lý cục bộ theo taxonomy, hồ sơ đã lập chỉ mục và quy tắc dựng câu trả lời. Chất lượng diễn đạt có thể khác chế độ LLM. Demo có thể mở hồ sơ chuẩn bị sẵn, xem gợi ý, chuyển vai trò và minh họa phân bổ bằng các thành phần cục bộ khi dữ liệu và mô hình đã có trên máy.

### 41. “XAI” trên slide giải thích chính xác điều gì?

Giao diện giải thích căn cứ gợi ý từ điểm tương thích và các nhãn hoặc nhóm chuyên môn giao nhau. Giải thích đó giúp người dùng biết vì sao hệ thống đề xuất một cặp. Muốn giải thích một kết quả phân bổ toàn đợt còn phải xét chỉ tiêu, nguyện vọng và các cặp được giữ trước.

### 42. ⭐ Có thể chỉnh tay vượt chỉ tiêu hoặc đổi cặp đã nhận không?

Lõi tự động giữ cặp đã nhận và kiểm tra chỉ tiêu. Luồng thủ công hiện có thể ghi nhận vượt chỉ tiêu hoặc đổi cặp đã nhận dưới dạng ngoại lệ. Khi công bố có ngoại lệ, backend yêu cầu lý do và lưu lịch sử. Phạm vi 0 vi phạm trên slide là các lần chạy thuật toán tự động trên tập 2025.3.

### 43. Làm sao biết sinh viên hay giảng viên chỉ thấy dữ liệu thuộc quyền?

Backend kiểm tra người đăng nhập và vai trò trước thao tác. Sinh viên đọc hồ sơ của mình, giảng viên thao tác trên yêu cầu hoặc sinh viên thuộc phạm vi được giao, trưởng khoa quản lý kỳ. Nếu hội đồng hỏi cách kiểm thử, em nêu ví dụ gửi yêu cầu của sai vai trò và xác nhận máy chủ từ chối, kể cả khi gọi trực tiếp API.

### 44. ⭐ Một ca backend lỗi thì báo cáo thế nào? Vì sao README ghi khác?

Slide ghi kết quả một lần chạy: **668 đạt, 4 bỏ qua, 1 lỗi**. README hiển thị một tổng khác là **600 đạt, 4 bỏ qua**. Khi trích số, em gắn với lần chạy và phạm vi bộ test tương ứng. Bốn ca PostgreSQL được báo bỏ qua do điều kiện cấu hình. Với ca RL lỗi, em sẽ mở log của lượt chạy để nói chính xác về nguyên nhân và tác động.

### 45. Nếu khoa muốn triển khai từ kỳ tới, em làm gì trước?

Em đề xuất chạy song song trong một đợt với quy trình đang dùng. Thu hồ sơ trước phân công, xác nhận chỉ tiêu thật, ghi nhật ký duyệt và đánh giá chất lượng các cặp sau khi công bố. Ưu tiên Hungarian làm phương án cho bài toán tĩnh. Tiếp tục thử RL trên quy trình động khi có đủ tín hiệu và đối chứng.

## Luyện câu hỏi nối tiếp

| Câu mở đầu | Hỏi tiếp | Điều phải nêu được |
| --- | --- | --- |
| Vì sao vẫn thử RL? | Greedy còn cao hơn PPO, em giữ RL để làm gì? | Vai trò nghiên cứu, số Greedy 0,1156, thiết kế đối chứng cho bài toán động |
| 0 vi phạm nghĩa là gì? | Trưởng khoa đổi cặp đã nhận thì sao? | Hậu kiểm trên tập ngoài, ngoại lệ thủ công có lý do và lịch sử |
| Vì sao 15%? | Hungarian trung bình 0,1388, vậy ghép có hợp lệ không? | Ngưỡng hiển thị khác điều kiện ghép, cosine khác xác suất |
| PPO V3 tốt nhất đúng không? | Nếu chỉ dùng objective thì chọn bản nào? | V3 dẫn P10 trong RL, V2 dẫn objective trong RL, Hungarian dẫn cả hai trên tập này |
| Thực nghiệm đã thực tế chưa? | R3 có xác nhận thật và V1 có gì đặc biệt? | Dữ liệu hồi cứu, proxy người hướng dẫn, cutoff snapshot và nhu cầu đánh giá tiến cứu |

## Nguồn mở khi cần đối chiếu

| Nội dung | Nguồn trong workspace |
| --- | --- |
| Số liệu 19 hồ sơ, cả Greedy và Random | [Báo cáo 2025.3](../outputs/external_2025.3_strict_github_all_versions.json) |
| Kỳ dữ liệu, cutoff, fit encoder và chỉ tiêu thực nghiệm | [Pipeline theo học kỳ](../src/features/semester_suite.py), [bộ mã hóa ký tự](../src/features/fresh_suite.py) |
| Dữ liệu nguyện vọng và tín hiệu R3 | [Báo cáo tín hiệu phản hồi](../outputs/semester_rl_20261111_trusted_year_github/strict/feedback_optimization_only/readiness.json) |
| 420 chiều, reward, look-ahead, Hungarian và P10 | [MDP](../src/environment/rebuild_env.py), [ràng buộc và mask](../src/domain/rebuild_matching.py), [bộ giải đối chứng](../src/baselines/rebuild_baselines.py), [chỉ số đánh giá](../src/evaluation/rebuild_benchmark.py) |
| Ngưỡng, công bố và ngoại lệ thủ công | [Giao diện cổng](../frontend/thesis.js), [API khóa luận](../backend/app/thesis.py), [lịch sử và ngoại lệ](../backend/app/thesis_history.py) |
| AI và chuẩn bị demo | [Trợ lý RAG](../src/serving/rag_agent.py), [chuẩn hóa hồ sơ](../src/serving/profile_normalizer.py), [launcher demo](../scripts/run_demo.py) |
| Bộ đánh giá khác và số kiểm thử trong README | [README](../README.md), [slide gốc](Slide_ThuyetTrinh_UniMatch_11236160_HoangVanNam.pptx) |
