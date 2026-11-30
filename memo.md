# Lab Ngày 16 · Elicit: Khi model viết được báo cáo, ai giữ quy trình kiểm chứng?

- **Sản phẩm:** Elicit
- **Họ và tên:** Bùi Quang Hiếu
- **Mã học viên:** 2A202603639
- **Ngày phân tích:** 30/11/2026
- **Vì sao chọn:** AI làm các bước cốt lõi như tìm, sàng lọc, trích xuất và tổng hợp tài liệu, nhưng Elicit cũng cho nhóm nghiên cứu xem và sửa các bước đó [1] [2]. Sản phẩm có nhiều mốc công khai và có phản hồi từ người đã dùng thử trên OEGlobal [10]. Phạm vi bài là **nhóm tổng quan tài liệu khoa học**, không phải mọi người dùng Elicit. Bài dựa trên nguồn công khai, không tuyên bố đã tự dùng sản phẩm.

## §1 · Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| --- | --- | --- | --- | --- |
| 20/02/2025 | Ra mắt **Systematic Review** với các bước tìm/nhập bài, sàng lọc và trích xuất có thể sửa. | OpenAI vừa ra Deep Research ngày 02/02/2025, đưa nghiên cứu web nhiều bước vào ChatGPT. | Elicit không chỉ trả lời câu hỏi: nhóm có thể áp tiêu chí riêng và ghi đè quyết định của AI trước khi dùng kết quả. | [Elicit][1] · [OpenAI][9] |
| 26/02/2025 | Ra mắt **Reports**, tự động chạy một lượt tổng quan nhanh. | Elicit vừa ra workflow Systematic Review; phần xử lý của workflow này được dùng lại trong Reports. | Người dùng có thể bắt đầu từ câu hỏi thay vì thiết lập toàn bộ quy trình, nhưng vẫn xem và sửa các bước trung gian. | [Reports][2] · [Systematic Review][1] |
| 15/07/2026 | Mở **API và máy chủ MCP** cho tìm kiếm, báo cáo và tổng quan hệ thống. | Deep Research đã hỗ trợ kết nối ứng dụng và MCP từ tháng 02/2026. | Elicit có thể bán năng lực tổng hợp bằng chứng ngay trong pipeline của khách hoặc trong Claude/ChatGPT, thay vì buộc người dùng mở giao diện Elicit. | [Elicit][16] · [OpenAI][9] |
| 17/09/2026 | Biến **Library** thành thư viện dùng chung, cho phép nối bộ sưu tập với Projects. | Theo Elicit, tài liệu làm căn cứ cho quyết định thường nằm rải rác trong trình quản lý tài liệu cá nhân, lượt tìm cũ và file dự án. | Bài đã được nhóm chọn có thể trở thành đầu vào cho những câu hỏi sau, thay vì chỉ là kết quả của một lần tìm. | [Library][12] |
| 30/09/2026 | Ra mắt **Routines** chạy nghiên cứu định kỳ hằng ngày hoặc hằng tuần. | Routines phát triển từ Alerts, vốn báo khi có bài mới; Library dùng chung vừa ra mắt. | Elicit chuyển từ báo có tài liệu mới sang giúp xem bằng chứng nào đáng chú ý và cập nhật nội dung để người dùng duyệt. | [Routines][11] · [Library][12] |

## §2 · JTBD và bốn lực

**Nhóm người dùng:** điều phối viên một nhóm tổng quan bằng chứng trong khoa học sức khỏe. **JTBD giả định:** “Khi nhóm phải bàn giao hoặc cập nhật một tổng quan tài liệu, tôi muốn lọc nghiên cứu theo tiêu chí đã thống nhất và đối chiếu từng kết quả với bài gốc, để đồng nghiệp có thể kiểm tra và sử dụng bản tổng hợp.”

**Cách cũ:** tìm theo từ khóa trong cơ sở dữ liệu chuyên ngành, quản lý danh mục và bản PDF, đọc tiêu đề/tóm tắt theo tiêu chí rồi trích dữ liệu vào bảng để tổng hợp. Elicit cũng lưu ý rằng với các bài tổng quan dùng để công bố hoặc nộp cơ quan quản lý, người dùng thường vẫn cần tìm kiếm truyền thống rồi nhập kết quả, thay vì chỉ dựa vào tìm kiếm ngữ nghĩa [1] [18].

| Lực | Phân tích cho nhóm này |
| --- | --- |
| **Đẩy** | Cách cũ phải lặp lại việc đọc, áp cùng tiêu chí và nhập cùng các trường trên nhiều bài. Khi cần cập nhật, nhóm phải tìm và sàng lọc đợt tài liệu mới [1] [11]. |
| **Kéo** | AI tạo lượt sàng lọc và trích xuất đầu tiên; nhóm có thể sửa tiêu chí, ghi đè quyết định và đối chiếu đoạn trích. Trên OEGlobal, người dùng `@Enkerli` kể đã phát hiện một bài sát hướng nghiên cứu mà trước đó chưa biết; `@ifrank` xem Elicit là điểm khởi đầu và vẫn sẽ tìm ở công cụ khác. Đây là trải nghiệm cá nhân với bản cũ, không phải đo lường hiệu quả hiện tại [1] [10]. |
| **Thói quen** | **Giả định:** nhóm tiếp tục dùng truy vấn từ khóa và kho tài liệu quen thuộc vì đã có cách bàn giao và rà lại kết quả; nếu Elicit chỉ hỗ trợ một khâu thì ít lý do chuyển toàn bộ. Việc Elicit cho nhập PDF và xuất CSV giúp nhóm kết hợp hai cách [1]. |
| **Nỗi lo** | Bỏ sót bài đủ điều kiện có thể làm lệch kết luận dù báo cáo đọc trôi chảy. Nghiên cứu độc lập trên bốn ca ghi nhận độ nhạy trung bình 39,5% với phiên bản/chế độ Elicit được thử, so với 94,5% ở các tổng quan gốc; số này không đại diện cho mọi workflow hay phiên bản hiện tại [18]. |

**Lực mạnh nhất: nỗi lo bỏ sót bằng chứng** *(giả định cho nhóm cần bàn giao kết quả kiểm tra được)*, vì bản nháp nhanh không bù được việc bỏ sót một nghiên cứu có thể đổi kết luận; do đó Elicit dễ được thuê để tăng tốc một số bước hơn là thay toàn bộ phương pháp ngay [1] [18].

## §3 · Wrapper hay moat?

### Bậc 1–3 · Bóc lớp, thử “model ngày mai” và “chép trong 6 tháng”

Giả định model ngày mai có thể tự tìm bài phù hợp từ nguồn được cấp, sàng lọc và viết báo cáo có dẫn nguồn tốt. **Bền (loại hai)** nghĩa là vẫn có ích trong tình huống đó, không có nghĩa là độc quyền. Cột cuối là **giả định** về điều kiện sao chép trong sáu tháng, không phải cam kết về thời gian.

| Lớp | Có không? Bằng chứng | Model ngày mai | Chép trong 6 tháng: cần gì, ghép với gì? |
| --- | --- | --- | --- |
| **Model nền** | **Có, dùng model bên ngoài.** Elicit công bố Claude Opus 4.5 của Anthropic đã được đưa vào các gói Pro, Team và Enterprise tháng 12/2025. Đó là bằng chứng triển khai tại một mốc, không phải danh sách model hiện tại [14]. | **Bù model yếu (loại một):** chất lượng sinh đáp án từ việc chọn model tốt hơn có thể bị san bằng khi các bên tiếp cận model tương đương. | Không tính là moat riêng. |
| **Giao diện và prompt** | **Có.** Reports nhận câu hỏi tự nhiên, gợi ý làm rõ câu hỏi và cho hỏi tiếp về báo cáo [2]. | **Bù model yếu (loại một):** chat, gợi ý câu hỏi và viết bản tóm tắt dễ bị hấp thụ vào trợ lý đa dụng; giao diện rà từng bước được tính riêng ở lớp quy trình. | Không tính là moat riêng. |
| **Quy trình** | **Có.** Có tiêu chí sàng lọc, quyết định có thể ghi đè, trường trích xuất, đoạn trích nguồn, xuất CSV và cộng tác trong review [1]. | **Bền:** model tạo được câu trả lời nhưng dự án vẫn cần giữ quyết định của người duyệt và bằng chứng để người khác rà lại. | Có thể dựng các màn hình, bảng và bước duyệt; khó hơn là giữ lý do loại bài và liên kết đoạn trích qua nhiều lần sửa. Phải ghép với tài liệu của nhóm và kiểm tra chất lượng. |
| **Tích hợp vào việc hằng ngày** | **Có.** API/MCP đưa tìm kiếm và review vào pipeline, Claude hoặc ChatGPT; Routines chạy định kỳ. Chưa có số liệu độc lập cho thấy mức sử dụng hằng ngày [16] [11]. | **Bền:** khách vẫn cần đưa kết quả vào đúng công cụ, đúng lịch và đúng bước duyệt, bất kể model sinh kết quả là gì. | Dựng đầu nối là khả thi; muốn thay Elicit trong pipeline thật phải giữ luồng nhập/xuất, lịch chạy và hồ sơ duyệt. Lớp này ghép với quy trình và lòng tin; chuẩn MCP cũng làm đầu nối dễ thay hơn. |
| **Dữ liệu riêng của khách** | **Có ở cấp nhóm.** Có PDF nhóm nhập, bộ sưu tập nhóm chọn và tài liệu gắn với Projects. Từng bài có thể công khai; phần riêng là bộ chọn, ngữ cảnh và quyết định của nhóm, không phải quyền sở hữu kho bài báo [1] [12]. | **Bền:** model mạnh hơn không tự có tập bài từng nhóm đã duyệt hoặc lý do họ giữ một bài. | Có thể chép chức năng thư viện, nhưng cần khách cấp dữ liệu và chuyển ngữ cảnh dự án. CSV làm giảm chi phí chuyển một phần; chưa có bằng chứng toàn bộ trạng thái dự án không thể chuyển. Giá trị chỉ tăng nếu nhóm thực sự tái sử dụng dữ liệu trong workflow. |
| **Đánh giá chất lượng** | **Có.** Nhóm dùng tiêu chí của mình và có quyền sửa. Elicit so quyết định sàng lọc với 58 tổng quan đã công bố; thử nghiệm Reports có người đánh giá trình độ tiến sĩ. Đây là đánh giá do hãng tổ chức, không phải mọi đầu ra đều có chuyên gia duyệt [1] [3] [4]. | **Bền:** tiêu chuẩn phù hợp không tự xuất hiện khi model mạnh lên; vẫn phải rà bỏ sót, kiểm nguồn và đánh giá sau mỗi lần đổi model. | Cần bộ bài chuẩn, người hiểu phương pháp tổng quan và thời gian xử lý bất đồng. Có thể bắt đầu bằng tài liệu công khai; phần khó là đưa bài kiểm thử vào từng bước sàng lọc/trích xuất và chạy lại khi thay model. |
| **Kênh và lòng tin** | **Có.** Tự đăng ký qua Reports, phân phối qua MCP và Elicit công bố SOC 2 Type II. Đây là tín hiệu về kiểm soát bảo mật, không phải chứng nhận báo cáo khoa học đúng [2] [15] [16]. | **Bền:** model không tự làm cho khách yên tâm giao tài liệu; vẫn cần điều kiện mua sắm và đầu ra có căn cứ để kiểm tra. | Đối thủ có thể mở kênh tự phục vụ; muốn thay công cụ đã được duyệt cần qua bước kiểm tra bảo mật và chứng minh chất lượng trên dự án thật. Lòng tin ghép với tích hợp và khả năng rà lại quyết định, không nằm ở nhãn SOC 2 một mình. |
| **Phụ thuộc model** | **Có.** Hãng benchmark model từ nhiều nhà cung cấp và có ví dụ đưa Claude Opus 4.5 vào sản phẩm; chưa rõ có chuyển hãng nhanh mà giữ chất lượng, chi phí và độ trễ hay không [14]. | **Bù model yếu (loại một):** chọn model tốt cho từng tác vụ có ích khi model còn chênh nhau; chưa đủ bằng chứng gọi khả năng thay hãng là moat. Phần kiểm thử khi thay model thuộc lớp đánh giá. | Không tính là moat riêng. |

**Hãng model đã vào mảng này:** OpenAI đưa Deep Research vào ChatGPT ngày 02/02/2025 để tự tìm và tổng hợp nhiều nguồn; bản cập nhật 10/02/2026 thêm kết nối MCP/app và giới hạn tìm trên các website tin cậy [9]. Đây là phản chứng rõ với lợi thế “báo cáo có nguồn” hoặc “có đầu nối” nếu đứng riêng. Elicit cũng phân phối qua ChatGPT, nên hãng model vừa là đối thủ ở mặt báo cáo, vừa là kênh ở mặt quy trình chuyên ngành [16].

**Nối với §2:** Quy trình và đánh giá chất lượng phục vụ JTBD trực tiếp nhất: từ một số liệu trong bảng có thể quay lại đoạn trích, xem tiêu chí và sửa quyết định [1] [4]. **Giả định:** nếu nhóm đã dùng Elicit qua nhiều đợt, thứ giữ họ lại mạnh nhất là trạng thái review cộng với thư viện dùng chung, không phải giọng văn của báo cáo. Làm lại một báo cáo thì dễ hơn chuyển danh mục đã chọn, quyết định đã duyệt và cách cập nhật định kỳ [1] [11] [12]. Ngược lại, nhóm chỉ dùng để tìm bài sơ bộ có ít lý do ở lại [18].

### Bậc 4 · Kết luận

Lớp bọc của Elicit **vừa**, vì khi báo cáo có nguồn trở thành tính năng phổ thông, nhóm nghiên cứu vẫn cần quy trình duyệt ghép với thư viện và tiêu chí riêng, nhưng chưa có bằng chứng rằng tổ hợp đó khó sao chép hoặc khó chuyển đến mức tạo moat dày. Kết luận này sai nếu một hãng model cung cấp workflow tương đương và các nhóm có thể chuyển sang đó mà vẫn giữ tiêu chí, lý do loại bài, trích dẫn và lịch cập nhật mà không phải làm lại review.

## §4 · Dự đoán 6–12 tháng

**Giả định có thể kiểm tra (30/05–30/11/2027):** Elicit sẽ công bố tính năng cho phép chạy định kỳ trên một **Systematic Review đang có**, đưa bài mới vào hàng chờ để người dùng duyệt theo tiêu chí đã lưu, thay vì chỉ gửi kết quả trong phiên Research Agent. Dự đoán dựa trên lớp **quy trình** ghép với **dữ liệu dự án** (§3): Library đã nối bằng chứng của nhóm với Projects, còn Routines đã biến việc theo dõi thành tác vụ lặp (§1) [12] [11]. Hàng chờ duyệt giải quyết trực tiếp nỗi lo ở §2: nhóm có thể xem bài mới trước khi thay đổi kết luận. **Cách chấm:** xem changelog hoặc tài liệu chính thức trong cửa sổ trên; chỉ tính đúng nếu có cả chạy định kỳ, tái dùng tiêu chí và duyệt bài ngay trong review đang có. Email báo bài mới hoặc báo cáo định kỳ riêng lẻ không tính.

## §5 · AI log

| Việc | AI hay học viên? | Đã kiểm lại thế nào? |
| --- | --- | --- |
| Chọn Elicit, tìm nguồn và viết timeline | AI (OpenCode) | Đọc ngày hiển thị trong bài công bố, không lấy ngày metadata; đối chiếu mốc OpenAI và ngày Elicit công bố [1] [2] [9]. Đọc chia sẻ dùng thử trên OEGlobal thay vì gán trải nghiệm đó cho học viên [10]. |
| Viết JTBD, bốn lực, gắn nhãn lớp và dự đoán | AI (OpenCode) | Tách mô tả tính năng với suy luận; không coi thử model là bằng chứng chuyển nhà cung cấp dễ. So phần đánh giá của hãng với phản chứng độc lập và giới hạn số liệu theo bốn ca [4] [14] [18]. |
| Tự phán đoán lực mạnh nhất và nhãn “vừa”, soát chéo nếu có bạn cùng bàn | Học viên | Kiểm lại quyền sửa, nước đi của OpenAI và giới hạn của nghiên cứu; Dùng thử và rà soát. |

## Sources

Các số trích dẫn trong bài liên kết đến nguồn công khai.

[1]: https://elicit.com/blog/systematic-review
[2]: https://elicit.com/blog/introducing-elicit-reports
[3]: https://elicit.com/blog/elicit-reports-eval
[4]: https://elicit.com/blog/how-we-evaluated-elicit-systematic-review
[9]: https://openai.com/index/introducing-deep-research
[10]: https://connect.oeglobal.org/t/eliciting-effectiveness-of-elicit-ai-research-lit-review-tool/4191
[11]: https://elicit.com/blog/introducing-routines-research-that-keeps-working
[12]: https://elicit.com/blog/library-into-resesearch-hub
[14]: https://elicit.com/blog/evaluating-claude-opus-4-5
[15]: https://elicit.com/blog/elicit-achieves-soc-2
[16]: https://elicit.com/blog/the-elicit-api-and-mcp-powering-autonomous-research-engines
[18]: https://pmc.ncbi.nlm.nih.gov/articles/PMC12483133
