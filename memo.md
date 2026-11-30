# Teardown Sản Phẩm AI: Perplexity AI — Lớp Bọc Mỏng Hay Dày?

- **Sản phẩm:** Perplexity AI (`https://www.perplexity.ai`)
- **Họ và tên:** Lê Thái Dương
- **Mã học viên:** 2A202603415
- **Vì sao chọn sản phẩm này:**
  1. **AI đóng vai trò cốt lõi:** Toàn bộ trải nghiệm của Perplexity xoay quanh mô hình "Answer Engine" — dùng LLM kết hợp tìm kiếm web thời gian thực (RAG) để trả lời trực tiếp kèm trích dẫn nguồn.
  2. **Không thuộc hãng model nền:** Perplexity đứng trên model của các hãng khác (OpenAI, Anthropic, Meta Llama fine-tune) và đang đối đầu trực tiếp với chính các hãng model nền khi họ bước vào mảng tìm kiếm (ChatGPT Search, Google AI Mode, Claude Web Search).
  3. **Nguồn công khai phong phú & kiểm chứng được:** Có đầy đủ blog chính thức công bố các nước đi lớn, cộng đồng người dùng đánh giá rộng rãi trên Reddit, G2, Trustpilot, và có thể trực tiếp trải nghiệm bản miễn phí/Pro.

---

## §1 Timeline: 5 Nước Đi Lớn Của Perplexity AI

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| :--- | :--- | :--- | :--- | :--- |
| **07/2024** | Ra mắt **Publishers' Program** (chương trình chia sẻ doanh thu và hợp tác với các tòa soạn lớn) | Perplexity vừa bị nhiều tờ báo (Forbes, Wired...) chỉ trích mạnh về việc cào dữ liệu không xin phép và lấy nội dung không trả phí; rủi ro pháp lý bản quyền tăng cao. | Chuyển từ thế đối đầu sang mô hình chia sẻ doanh thu với nhà xuất bản để xây tính chính danh, bảo vệ nguồn dữ liệu đầu vào và tạo lòng tin thương hiệu. | [Perplexity Blog](https://www.perplexity.ai/hub/blog/introducing-the-perplexity-publishers-program) |
| **10/2024** | Ra mắt **Spaces & Internal Knowledge Search** (tìm kiếm đồng thời web công khai + tài liệu nội bộ trong không gian làm việc nhóm) | Google đã mở rộng AI Overviews và OpenAI sắp tung ChatGPT Search (cuối 10/2024); tìm kiếm web đơn thuần không còn là sân chơi độc quyền của Perplexity. | Bước chuyển chiến lược từ công cụ hỏi-đáp cá nhân sang không gian làm việc nhóm gắn với dữ liệu riêng của khách hàng (B2B/team). | [Perplexity Blog](https://www.perplexity.ai/hub/blog/introducing-internal-knowledge-search-and-spaces) |
| **02/2025** *(11/02)* | Ra mắt **New Sonar** (model tìm kiếm riêng fine-tune từ Llama 3.3 70B, chạy tốc độ cao trên hạ tầng Cerebras) | Chi phí gọi API bên thứ ba lớn trong khi chính các nhà cung cấp model (OpenAI, Anthropic) đã trở thành đối thủ trực tiếp ở mảng tìm kiếm AI. | Giảm sự phụ thuộc vào model của đối thủ cho các truy vấn phổ thông, kiểm soát tốc độ phản hồi và biên lợi nhuận ở lớp tìm kiếm cốt lõi. | [Perplexity Blog](https://www.perplexity.ai/hub/blog/meet-new-sonar) |
| **02/2025** *(14/02)* | Ra mắt **Perplexity Deep Research** (agent tự chạy hàng chục truy vấn, đọc hàng trăm nguồn để viết báo cáo chuyên sâu, mở miễn phí có giới hạn) | Chỉ 12 ngày sau khi OpenAI tung Deep Research (02/02/2025) độc quyền cho gói Pro \$200/tháng. | Phản công nhanh vào phân khúc nghiên cứu chuyên sâu với mức giá dễ tiếp cận hơn nhiều, củng cố định vị "công cụ nghiên cứu" thay vì chỉ hỏi đáp nhanh. | [Perplexity Blog](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research) |
| **07/2025** | Ra mắt trình duyệt AI **Comet** (nhân Chromium, tích hợp trợ lý agentic ngay thanh bên để tóm tắt, so sánh tab, nối Gmail/Calendar, tự động hóa tác vụ) | Google đã tung AI Mode trong Search (03/2025) và nắm lợi thế phân phối khổng lồ qua Chrome; người dùng đại chúng ít có thói quen tự mở thêm một trang web riêng cho Perplexity. | Đánh chiếm trực tiếp lớp **kênh phân phối** và môi trường làm việc hằng ngày (trình duyệt), thoát khỏi thế bị động của một ứng dụng web rời rạc. | [Perplexity Comet](https://www.perplexity.ai/comet) |

---

## §2 JTBD và Bốn Lực

### Nhóm người dùng mục tiêu cụ thể
Chuyên viên phân tích thị trường, Product Manager, nghiên cứu viên hoặc sinh viên làm luận văn — những người thường xuyên phải tổng hợp thông tin cập nhật từ nhiều nguồn web đáng tin cậy trong thời gian ngắn để viết báo cáo hoặc ra quyết định.

### JTBD chính
> **"Khi cần tìm hiểu nhanh một chủ đề mới, kiểm chứng số liệu cập nhật hoặc tổng hợp bối cảnh thị trường từ nhiều nguồn, tôi muốn nhận ngay một bản tổng hợp súc tích có gắn đường dẫn tới nguồn gốc ngay bên cạnh từng ý, để tiết kiệm hàng chục phút lọc rác SEO mà vẫn tự tin kiểm tra chéo trước khi đưa vào báo cáo hoặc quyết định."**

### Cách làm cũ trước đây
Gõ nhiều cụm từ khóa liên tiếp trên Google Search → lướt qua các kết quả quảng cáo và bài blog chuẩn SEO dài dòng → mở 10–15 tab trình duyệt (báo chí, diễn đàn Reddit, báo cáo PDF) → tự đọc lướt, đối chiếu số liệu và copy-paste tổng hợp thủ công vào Google Docs/Notion.

### Bảng Bốn Lực

| Lực | Phân tích cụ thể cho Perplexity AI | Bằng chứng / Ghi chú |
| :--- | :--- | :--- |
| **Đẩy** *(Cách cũ phiền ở đâu?)* | Google Search ngày càng nhiễu vì quảng cáo, bài SEO rác và nội dung do AI tạo tràn lan; tự mở hàng chục tab để tổng hợp tốn rất nhiều thời gian. Dùng chatbot truyền thống (như ChatGPT thời đầu) thì hay bịa thông tin hoặc không có dữ liệu thời gian thực. | Phản ánh phổ biến của người dùng chuyển từ Google sang Perplexity trên [G2 Reviews](https://www.g2.com/products/perplexity/reviews). |
| **Kéo** *(Perplexity hút ở điểm nào?)* | Trả lời thẳng vào trọng tâm kèm trích dẫn inline từng câu dễ bấm kiểm chứng; lọc được nguồn (Academic, Social/Reddit, Web); một gói Pro \$20/tháng cho phép chuyển đổi giữa nhiều model mạnh (Sonar, GPT, Claude) và chạy Deep Research nhanh. | Tính năng công bố trên [Perplexity Deep Research](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research) và đánh giá người dùng trên [G2](https://www.g2.com/products/perplexity/reviews). |
| **Thói quen** *(Điều gì giữ ở cách cũ?)* | Phản xạ gõ trực tiếp vào thanh địa chỉ Chrome/Google Search đã hình thành hàng chục năm; nhiều người đã trả phí sẵn gói ChatGPT Plus hoặc Google Workspace/Gemini nên ngại đổi thói quen sang mở thêm một công cụ khác cho việc tìm kiếm hằng ngày. | *Giả định hành vi phổ biến*, củng cố bởi việc Google AI Mode và ChatGPT Search nằm sẵn trong công cụ người dùng mở mỗi ngày. |
| **Nỗi lo** *(Lo gì khi đổi sang?)* | Lo gặp lỗi **"trích dẫn ma" (ghost citation)** — AI viết số liệu có vẻ rất chắc chắn và gắn link thật, nhưng khi bấm vào thì bài gốc không hề chứa số liệu đó; lo mất ngữ cảnh gốc khi AI tóm tắt nguồn kém uy tín; ngoài ra một số người dùng lo ngại về thanh toán tự động/hỗ trợ khách hàng kém hoặc rủi ro bảo mật khi tải tài liệu nội bộ lên Spaces. | Phàn nàn thực tế của người dùng về lỗi citation trên Reddit và vấn đề billing/support trên [Trustpilot](https://www.trustpilot.com/review/perplexity.ai). |

### Lực nào mạnh nhất? Vì sao?
- **Lực mạnh nhất hiện tại là Lực thói quen (ở cách cũ — Google Search & ChatGPT sẵn có).**
- **Lý do:** Giai đoạn 2023–2024, **Lực kéo** (trả lời có nguồn real-time) và **Lực đẩy** (chán rác SEO trên Google) từng là lực mạnh nhất giúp Perplexity tăng trưởng nhanh. Tuy nhiên, từ cuối 2024–2025 khi OpenAI tích hợp **ChatGPT Search** và Google tung **AI Overviews / AI Mode**, khoảng cách của lực kéo đã bị thu hẹp đáng kể. Với người dùng phổ thông, lợi ích vượt trội của Perplexity chưa đủ lớn để phá vỡ thói quen dùng ngay Chrome/Google hoặc ô chat ChatGPT họ đã mở sẵn. Chính vì lực thói quen quá mạnh nên Perplexity mới buộc phải ra trình duyệt **Comet** (07/2025) để đánh trực tiếp vào điểm chạm hằng ngày.

---

## §3 Wrapper hay Moat: Lớp Bọc Dày Tới Đâu?

### Bậc 1 · Bóc lớp & Bậc 2 · Thử "Model ngày mai"

| Lớp | Có? | Bằng chứng | Thử "Model ngày mai" (Nhãn + Lý do) |
| :--- | :---: | :--- | :--- |
| **Model nền** | **Một phần** *(chủ yếu đi thuê, tự fine-tune một phần)* | Cho người dùng Pro chọn model của OpenAI (GPT), Anthropic (Claude); tự fine-tune dòng **Sonar** từ open-weights (Llama 3.3) trên hạ tầng Cerebras ([Meet New Sonar](https://www.perplexity.ai/hub/blog/meet-new-sonar)). | **Bù model yếu (Giá trị loại một):** Perplexity không tự huấn luyện frontier model từ đầu; Sonar tối ưu tốc độ và chi phí tìm kiếm nhưng năng lực suy luận sâu vẫn phải dựa vào frontier model của đối thủ. |
| **Giao diện và prompt** | **Có** | Giao diện tối ưu cho hỏi-đáp có trích dẫn inline, thẻ nguồn, câu hỏi gợi ý tiếp theo, chọn bộ lọc nguồn (Web/Academic/Social) và chế độ Deep Research ([Perplexity](https://www.perplexity.ai)). | **Bù model yếu (Giá trị loại một):** Model nền và app chính chủ (ChatGPT Search, Google AI Mode) đều đã tự làm được trích dẫn inline và chế độ nghiên cứu sâu ngay trong giao diện của họ. |
| **Quy trình** | **Có (mức trung bình)** | **Spaces** cho phép tạo không gian nghiên cứu chung, gắn hướng dẫn hệ thống (custom instructions), mời đồng nghiệp cộng tác trên cùng tập nguồn ([Spaces Blog](https://www.perplexity.ai/hub/blog/introducing-internal-knowledge-search-and-spaces)). | **Bền (Giá trị loại hai):** Quy trình nghiên cứu theo nhóm và tái sử dụng bộ nguồn chuẩn hóa là thứ gắn với cách tổ chức làm việc, không tự biến mất chỉ vì model thông minh hơn. |
| **Tích hợp vào việc hằng ngày** | **Đang xây** | Ra mắt trình duyệt **Comet** (07/2025) nhúng trợ lý vào từng tab, kết nối Gmail, Google Calendar và triển khai quản trị MDM cho doanh nghiệp ([Comet](https://www.perplexity.ai/comet)). | **Bền (Giá trị loại hai):** Nếu chiếm được trình duyệt làm việc mặc định, sản phẩm nắm được ngữ cảnh xuyên suốt các tab/email/lịch — thứ một ô chat rời rạc không tự có. |
| **Dữ liệu riêng của khách** | **Có (ở gói Pro/Enterprise)** | **Internal Knowledge Search** cho phép tải file nội bộ (PDF, báo cáo công ty) để tìm kiếm kết hợp với web công khai, cam kết không dùng dữ liệu doanh nghiệp để train model ([Spaces Blog](https://www.perplexity.ai/hub/blog/introducing-internal-knowledge-search-and-spaces)). | **Bền (Giá trị loại hai):** Model nền không tự tiếp cận được kho tài liệu nội bộ và phân quyền truy cập của từng doanh nghiệp. |
| **Cách đánh giá chất lượng** | **Yếu** | Chưa có hội đồng chuyên gia ngành độc lập chấm chất lượng đầu ra theo từng lĩnh vực đặc thù (như Harvey có luật sư chấm); chủ yếu dựa vào benchmark công khai và phản hồi cộng đồng; người dùng vẫn phàn nàn lỗi *ghost citation*. | **Bù model yếu (Giá trị loại một):** Khi chưa có tiêu chuẩn đánh giá chuyên môn ngành riêng, chất lượng câu trả lời vẫn phụ thuộc lớn vào năng lực giảm ảo giác của model nền và chất lượng retrieval chung. |
| **Kênh và lòng tin** | **Có (nhưng chưa áp đảo)** | Thương hiệu mạnh ở nhóm người dùng công nghệ/nghiên cứu ("Answer Engine"); có **Publishers' Program** hợp tác tòa soạn ([Blog](https://www.perplexity.ai/hub/blog/introducing-the-perplexity-publishers-program)); nhưng không có kênh phân phối mặc định lớn như Chrome/Android/Windows. | **Bền (Giá trị loại hai) — nhưng còn mong manh:** Lòng tin thương hiệu và quan hệ nhà xuất bản là tài sản ngoài model, nhưng vẫn dễ bị tổn thương khi gặp lỗi trích dẫn sai hoặc bị chèn ép về kênh phân phối. |
| **Phụ thuộc model** | **Trung bình → Thấp dần** | Kiến trúc multi-model router cho phép đổi giữa GPT, Claude, và tự chủ một phần bằng **Sonar** (Llama fine-tune) ([Meet New Sonar](https://www.perplexity.ai/hub/blog/meet-new-sonar)). | **Bền (Giá trị loại hai) ở khía cạnh vận hành:** Khả năng đổi model linh hoạt giúp giảm rủi ro bị 1 hãng model bóp giá API, dù với tác vụ suy luận phức tạp nhất Perplexity vẫn khó bỏ hoàn toàn frontier model của OpenAI/Anthropic. |

#### Nối với Bước 2 (JTBD và Bốn lực)
- **Lớp giúp làm JTBD tốt nhất:** Lớp **Giao diện & RAG trích dẫn inline + Deep Research** trực tiếp giải quyết việc tổng hợp nhanh và kiểm chứng nguồn. Tuy nhiên, đây lại là lớp thuộc **giá trị loại một** đang bị các hãng model nền bắt kịp nhanh nhất.
- **Lớp tạo ra lực giữ mạnh nhất:** Lớp **Dữ liệu riêng của khách (Spaces / Internal Knowledge Search)** và **Tích hợp vào việc hằng ngày (Comet browser)**. Chỉ khi người dùng lưu kho tài liệu nhóm trong Spaces hoặc dùng Comet làm trình duyệt chính thì chi phí chuyển đổi (switching cost) mới thực sự xuất hiện.

---

### Bậc 3 · Thử "Chép trong 6 tháng"

#### 1. Đối thủ / hãng model muốn chép các lớp bền thì cần gì?
- **Chép lớp Quy trình (Spaces) & Dữ liệu riêng:** Cần xây hạ tầng phân quyền doanh nghiệp (SSO, SOC 2, HIPAA, lưu trữ file nội bộ) và quan trọng nhất là **thời gian thuyết phục bộ phận IT/lãnh đạo doanh nghiệp** tin tưởng đưa dữ liệu vào. Về mặt kỹ thuật không quá khó (OpenAI có Projects/ChatGPT Enterprise, Anthropic có Claude Projects), nhưng khó ở khâu bán hàng B2B và lòng tin.
- **Chép lớp Tích hợp hằng ngày (Comet browser):** Cần công sức kỹ thuật lớn để duy trì trình duyệt Chromium an toàn, cùng **kênh phân phối và sức thuyết phục người dùng bỏ Chrome**. Đây là lớp tốn thời gian nhất, nhưng trớ trêu thay Google lại đang nắm sẵn Chrome và Gemini.
- **Chép lớp Kênh & Publishers' Program:** Cần ngân sách chia sẻ doanh thu và **quan hệ đàm phán pháp lý** với hàng loạt tòa soạn lớn — tốn thời gian và quan hệ, nhưng OpenAI và Google cũng đã ký nhiều thỏa thuận bản quyền tin tức tương tự.

#### 2. Đã có hãng model nào bước vào mảng này chưa?
**Có — và bước vào rất trực diện:**
- **OpenAI:** Ra mắt **ChatGPT Search** (10/2024 — [OpenAI Blog](https://openai.com/index/introducing-chatgpt-search/)) và **Deep Research** (02/2025 — [OpenAI Blog](https://openai.com/index/introducing-deep-research/)), đánh thẳng vào hai tính năng lõi của Perplexity.
- **Google:** Ra mắt **AI Mode trong Google Search** (03/2025 — [Google Blog](https://blog.google/products/search/ai-mode-search/)), đưa trải nghiệm hỏi-đáp nhiều bước kèm nguồn vào thẳng công cụ tìm kiếm mặc định của hàng tỷ người dùng.

#### 3. Các lớp bền có ghép khớp chặt với nhau chưa?
**Chưa thật sự ghép chặt.**
- Ở hiện tại, phần lớn người dùng cá nhân vẫn vào `perplexity.ai` như một công cụ tìm kiếm độc lập: gõ câu hỏi, lấy kết quả rồi rời đi. Nếu ngày mai họ chuyển sang ChatGPT Search hoặc Google AI Mode, họ gần như không mất lịch sử công việc hay quy trình nhóm cốt lõi nào.
- Các lớp bền mà Perplexity đang xây (**Comet browser** + **Spaces dữ liệu nội bộ** + **Enterprise Pro MDM**) có tiềm năng ghép khớp thành một hệ sinh thái công việc khép kín, nhưng chúng mới chỉ ở giai đoạn đầu triển khai (2024–2025) và chưa đạt độ phủ đủ lớn để khóa chặt người dùng.

---

### Bậc 4 · Kết luận: Lớp bọc dày tới đâu?

- **Độ dày lớp bọc:** **Vừa** *(thiên về mỏng ở mảng tìm kiếm cá nhân, đang xây dày lên ở mảng trình duyệt Comet và Enterprise Pro).*

> **Kết luận:** *"Lớp bọc của Perplexity ở mức **vừa**, vì giá trị lõi ban đầu (tìm kiếm web có trích dẫn và nghiên cứu sâu) là giá trị loại một đã bị OpenAI và Google sao chép trực tiếp, trong khi các lớp bền mới xây (Spaces dữ liệu nội bộ, trình duyệt Comet, Enterprise Pro) vẫn chưa ghép đủ chặt và chưa tạo được chi phí chuyển đổi cao cho số đông người dùng. **Kết luận này sai nếu** trong 12–18 tháng tới Comet chiếm được thị phần trình duyệt làm việc hằng ngày đáng kể (giữ ngữ cảnh tab, email, lịch) và ghép chặt với Spaces/Enterprise Pro thành kho tri thức mặc định của doanh nghiệp — khi đó lớp bọc của Perplexity sẽ chuyển sang **dày**."*

---

## §4 Dự Đoán (6–12 Tháng Tới)

### Dự đoán 1: Perplexity sẽ đẩy mạnh phân phối Comet (hợp tác OEM/nhà mạng) và mở rộng tác vụ agentic nối sâu vào công cụ văn phòng
- **Dựa trên lớp ở §3:** Đầu tư mạnh vào lớp **Tích hợp vào việc hằng ngày** và **Kênh phân phối** (Comet browser), giảm phụ thuộc vào cuộc đua chất lượng trả lời thuần túy ở giao diện web.
- **Lập luận:** Trỏ về nước đi ra mắt **Comet (07/2025)** ở §1 và **Lực thói quen** là lực mạnh nhất ở §2. Khi Google AI Mode nằm sẵn trên Chrome và ChatGPT Search nằm sẵn trong app ChatGPT, Perplexity không thể thắng nếu chỉ chờ người dùng nhớ để gõ `perplexity.ai`. Họ buộc phải chiếm lấy trình duyệt mặc định và kết nối sâu với Gmail, Calendar, Slack để tự tạo ra thói quen mới.

### Dự đoán 2: Chuyển trọng tâm doanh thu từ gói Pro cá nhân (\$20/tháng) sang B2B (Enterprise Pro) và hạ tầng tìm kiếm (Sonar API)
- **Dựa trên lớp ở §3:** Đầu tư sâu vào lớp **Dữ liệu riêng của khách + Quy trình** (Enterprise Pro/Spaces) và lớp **Hạ tầng tìm kiếm độc lập** (Sonar API), thay vì chỉ cạnh tranh đốt tiền ở gói người dùng cá nhân nơi lớp giao diện/prompt là "bù model yếu".
- **Lập luận:** Trỏ về chuỗi nước đi **Spaces & Internal Knowledge Search (10/2024)** và **New Sonar (02/2025)** ở §1. Người dùng cá nhân có độ trung thành thấp (dễ quay về ChatGPT Plus hoặc Google miễn phí), trong khi khách hàng doanh nghiệp khi đã tích hợp kho tài liệu nội bộ + quản trị bảo mật MDM trên Comet sẽ có chi phí chuyển đổi cao hơn nhiều và tạo biên lợi nhuận bền vững hơn.

---

## §5 AI Log

| Việc | AI hay bạn? | Kiểm lại thế nào |
| :--- | :---: | :--- |
| Tìm kiếm và tổng hợp 5 mốc thời gian lớn của Perplexity (Publishers' Program, Spaces, Sonar, Deep Research, Comet) và các nước đi của OpenAI/Google | AI | Mở trực tiếp từng link blog chính thức của Perplexity, OpenAI và Google để đối chiếu đúng ngày công bố, loại bỏ các đường dẫn redirect và chỉ giữ link gốc mở được. |
| Tổng hợp phản hồi người dùng (ưu điểm & phàn nàn về lỗi *ghost citation*, billing) từ G2, Reddit, Trustpilot | AI | Kiểm tra lại trang đánh giá G2/Trustpilot và đối chiếu với trải nghiệm tự dùng thử Perplexity thực tế *(cần tự xác nhận lại khi dùng thử trước khi nộp)*. |
| Chốt câu JTBD theo đúng mẫu, chọn lực mạnh nhất ở §2 và lập luận vì sao lực thói quen đang lớn hơn lực kéo | Bạn + AI | Tự đối chiếu khung 4 lực với trải nghiệm tìm kiếm hằng ngày giữa Google, ChatGPT và Perplexity để xác nhận lập luận sát thực tế, không viết theo tính năng. |
| Đánh giá 8 lớp, gắn nhãn `Bù model yếu` / `Bền`, chốt độ dày **Vừa** và viết vế **"Kết luận này sai nếu..."** | Bạn + AI | Tự áp câu hỏi *"Nếu model nền ngày mai tự làm được thì lớp này còn gì?"* cho từng lớp để tránh bẫy gắn nhãn lớp nào cũng "bền", và kiểm tra tính phản chứng được của vế "sai nếu". |
| Viết 2 dự đoán 6–12 tháng tới và móc nối về §1, §2, §3 | Bạn + AI | Soát lại xem mỗi dự đoán có trỏ rõ về một lớp cụ thể ở §3 và một nước đi ở §1 hoặc lực ở §2 hay chưa. |
