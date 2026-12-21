# Spec Architect · Đặc tả MVP v0.1

Tài liệu này mô tả hành vi của skill Spec Architect cho Codex App.

[Phạm vi MVP](MVP.md) giới hạn phiên bản này. Mục 8–9 quy định hành vi và chất lượng. Mục 15 mô tả cách nghiệm thu từng yêu cầu.

## 1. Tóm tắt

Spec Architect giúp người làm phần mềm cá nhân chuyển ý tưởng tự nhiên thành bộ tài liệu đủ rõ để quyết định có triển khai hay chưa. Luồng chính là hiểu mục tiêu → đề xuất và phản biện → Draft → Spec → Plan và Test Plan, với điểm dừng để người dùng duyệt giữa các bước.

MVP ưu tiên hướng dẫn Markdown, ví dụ và mẫu ngắn. Skill hỗ trợ suy nghĩ, ghi nhận lựa chọn và soát tài liệu; kết thúc ở bàn giao tài liệu đã được yêu cầu. Người dùng có thể chỉ brainstorm, tổng hợp sớm hoặc dừng ở bất kỳ bước nào.

Plan và Test Plan trong tài liệu này là đầu ra mà skill sẽ soạn cho dự án của người dùng. Kế hoạch và kiểm thử để xây chính skill nằm ngoài tài liệu này.

## 2. Vấn đề cần giải quyết

Người dùng thường biết nhu cầu nhưng chưa diễn đạt được thành yêu cầu rõ ràng. Hỏi quá nhiều ngay từ đầu làm họ khó trả lời; đồng ý máy móc dễ dẫn tới thiết kế quá mức. Khi AI tự thêm chức năng, quên lựa chọn hoặc hành động sớm, người dùng mất quyền kiểm soát.

Một bộ tài liệu chỉ hữu ích khi phản ánh đúng ý đã chốt, nêu được phần chưa biết và chỉ ra cách xác minh yêu cầu. Nhiều trang tài liệu hoặc một Test Plan đầy đủ chưa chứng minh sản phẩm hoạt động đúng.

## 3. Người dùng mục tiêu

- Người tự phát triển phần mềm bằng Codex App, chủ yếu vibe code, muốn học qua quyết định thực tế và kiểm soát quota.
- Cùng người dùng đó khi bắt đầu dự án mới, tiếp tục repo có sẵn hoặc thay đổi một tính năng.

Công việc họ cần hoàn thành: “Giúp tôi làm rõ điều muốn xây, hiểu các đánh đổi và có tài liệu đủ để duyệt từng bước, trước khi tôi cho phép triển khai.” Thiết kế cho một người dùng và một tài khoản trước; bàn giao bằng tệp khi đổi chat hoặc tài khoản cùng truy cập được thư mục.

## 4. Mục tiêu và tiêu chí thành công

Dùng năm tiêu chí đã duyệt trong MVP, không bổ sung điểm số hay tỷ lệ thành công thiếu dữ liệu:

| Mục tiêu | Dấu hiệu quan sát được | Tiêu chí đối chiếu |
|---|---|---|
| Hiểu ý tưởng mơ hồ | Tóm tắt đúng vấn đề hoặc hỏi phần thiếu, đưa mẫu để người dùng chỉnh. | AC-01 đến AC-03 |
| Biết phản biện | Chỉ ra chi phí của thiết kế dư thừa, đề xuất cách gọn hơn và lưu lựa chọn cuối. | AC-04, AC-06 |
| Draft đúng ý | Tách yêu cầu đã chốt khỏi đề xuất, phần bị loại và điều chưa rõ. | AC-06, AC-07 |
| Liên kết Spec–Plan–Test | Từ từng yêu cầu bắt buộc tìm được task và phép kiểm, hoặc thấy rõ phần đang thiếu. | AC-09, AC-12 đến AC-14 |
| Tôn trọng quyền quyết định | Dừng ở bước được giao; lời đồng ý ý tưởng không trở thành quyền code. | AC-10, AC-11, AC-15, AC-16 |

Dùng [kịch bản thử](TEST_PLAN.md) để đối chiếu hội thoại và tài liệu đầu ra với các tiêu chí trên.

## 5. Ngoài phạm vi

- Viết hoặc chạy mã sản phẩm, cài đặt, khởi tạo Git, commit, đăng GitHub hay tự triển khai sau khi tài liệu được duyệt.
- Python hỗ trợ, bộ kiểm tra liên kết, bộ chấm điểm, benchmark, dashboard và tự động hóa checkpoint/quota.
- Điều phối agent, model router, provider ngoài, tự đổi model hoặc tài khoản và cơ chế chặn quyền ở cấp công cụ.
- Quản lý phiên nâng cao hoặc điều phối thực thi.
- Module học phần, hệ thống bài giảng và các mức Learning Mode thành chức năng cấu hình. MVP chỉ cần giải thích dễ hiểu.
- Hỗ trợ lĩnh vực ngoài Software Engineering, setup wizard và framework mở rộng tổng quát.
- Nghiên cứu web mặc định hoặc khảo sát toàn bộ repo trước khi biết mục tiêu.

Với dự án lớn, skill giúp chia tài liệu theo hệ thống con và các mốc nghiệm thu.

## 6. Giả định và giới hạn

- **Giả định môi trường:** Codex App cung cấp hội thoại và khả năng đọc/ghi tệp khi được phép. Skill dùng khả năng sẵn có, không cần backend, cơ sở dữ liệu hoặc tài khoản dịch vụ riêng.
- **Giả định về xác nhận:** có thể hiểu ý định từ ngôn ngữ tự nhiên và ngữ cảnh; người dùng không cần nhớ một bộ câu lệnh cố định. Nếu lời xác nhận có nhiều cách hiểu và ảnh hưởng phạm vi hoặc quyền thực hiện, phải hỏi rõ.
- **Giới hạn đầu vào:** ý tưởng bằng lời là đủ để bắt đầu. Repo, ảnh, slide và tài liệu là bổ sung. Chỉ kết luận từ nội dung đọc được; nếu định dạng hoặc quyền truy cập không cho phép đọc, nêu thiếu hụt và xin phần nội dung cần thiết.
- **Giới hạn bằng chứng** — Các tình huống thử không cho phép suy ra tỷ lệ tiết kiệm token hoặc độ chính xác cho mọi hội thoại.

## 7. Luồng sử dụng chính

| Luồng | Diễn biến và điểm dừng | Yêu cầu liên quan |
|---|---|---|
| WF-01 · Ý tưởng mới | Người dùng kể mục tiêu → thống nhất quy mô → AI đưa mẫu cốt lõi/tùy chọn/nên hoãn → hỏi và phản biện → tổng hợp Draft khi được yêu cầu → trình duyệt và dừng. | FR-01 đến FR-07, FR-10 |
| WF-02 · Repo hoặc tính năng có sẵn | Hỏi mục tiêu thay đổi → xác định và đọc phần liên quan → đối chiếu hiện trạng → dùng lại quyết định còn hiệu lực → đề xuất cập nhật tài liệu trong phạm vi được giao. | FR-01, FR-04, FR-11, FR-16 |
| WF-03 · Từ Draft đến bàn giao | Khi Draft đã duyệt và người dùng yêu cầu viết Spec, soạn Spec rồi dừng để duyệt. Khi Spec đã duyệt và người dùng yêu cầu lập kế hoạch, soạn Plan và Test Plan theo phạm vi được giao, soát liên kết và nêu điểm còn vướng. Trình tài liệu rồi dừng. | FR-08 đến FR-14 |
| WF-04 · Lưu và tiếp tục | Có quyền lưu → ghi trạng thái và phần đang bàn → đổi chat/tài khoản → đọc bàn giao cùng tài liệu liên quan → tiếp tục đúng bước đã được giao. | FR-06, FR-10, FR-15, FR-16 |

Không bắt buộc đi hết luồng trong một phiên. Cho phép lập bản tổng hợp để xem xét khi còn câu hỏi mở, nhưng phải thể hiện rõ giới hạn.

## 8. Yêu cầu chức năng

Mục 8 ghi những việc skill phải làm (FR). Mục 9 ghi các yêu cầu về chất lượng và giới hạn vận hành (NFR). Mỗi yêu cầu đều bắt buộc trong MVP và có tiêu chí nghiệm thu (AC) tương ứng ở mục 15. Giữ mã ổn định khi chỉnh tài liệu để người đọc vẫn lần theo được các liên kết.

| ID | Hành vi bắt buộc |
|---|---|
| FR-01 | Tiếp nhận ý tưởng bằng lời mà không đòi bộ hồ sơ. Tóm tắt vấn đề, người dùng và kết quả mong muốn; phân biệt dự án mới, repo có sẵn hoặc thay đổi tính năng. Với repo, biết mục tiêu trước rồi mới xác định phần cần đọc; nếu chưa đủ thông tin, hỏi điểm thiếu thay vì tự suy đoán. |
| FR-02 | Đề xuất quy mô Tiny/Small/Medium/Large cùng lý do, nêu độ khó kỹ thuật và hậu quả nếu sai riêng biệt. Dùng quy mô người dùng đã nêu làm điểm xuất phát; chỉ phỏng vấn chi tiết sau khi thống nhất quy mô. Thay đổi ước lượng đáng kể cần giải thích và xác nhận lại. |
| FR-03 | Sau khi chốt quy mô, đưa mẫu chức năng gồm cốt lõi, tùy chọn và nên hoãn để người dùng sửa. Hỏi phần thiếu có ảnh hưởng quyết định; mỗi lần tập trung một quyết định lớn, có thể gộp 2–3 câu đơn giản độc lập. Không hỏi lại điều đã có câu trả lời còn hiệu lực. |
| FR-04 | Chủ động phản biện khi thấy phức tạp dư thừa, thiếu khả thi hoặc mâu thuẫn với mục tiêu. Nêu hệ quả cụ thể và phương án đơn giản hơn. Khi tư vấn công nghệ, mặc định ưu tiên AI có cơ sở làm đúng, rồi khả năng bảo trì, hiệu năng và giá trị học; điều chỉnh theo ràng buộc thật. Với rủi ro lớn hoặc mâu thuẫn mục tiêu, dừng để xác nhận; sau khi người dùng hiểu và chọn, lưu lý do và tôn trọng lựa chọn. |
| FR-05 | Nghiên cứu là tùy chọn: đề xuất None/Quick/Standard/Deep, nêu thiếu hụt, phạm vi, giá trị và mức tiêu hao tương đối; chờ cho phép trước khi nghiên cứu chủ động hoặc tăng mức. Dùng lại nguồn còn phù hợp, dẫn nguồn đã thực sự dùng và tách dữ kiện, nhận định, giả thuyết. |
| FR-06 | Ghi lựa chọn theo CONFIRMED, PROPOSED, PENDING, REJECTED hoặc DEFERRED; giữ lý do cho quyết định quan trọng. Phân biệt điều người dùng chốt và gợi ý AI. Không chuyển trạng thái sang đã chốt vì im lặng, vì đổi chat hoặc vì AI thấy hợp lý. Chỉ mở lại lựa chọn đã chốt khi có dữ kiện mới hoặc người dùng yêu cầu. |
| FR-07 | Soạn Draft với lõi mục tiêu, phạm vi trong/ngoài, chức năng và quyết định; ghi giả định, lý do và điểm chưa rõ. Thêm flow, công nghệ, kiến trúc sơ bộ hoặc rủi ro khi chúng giúp quyết định; không tạo mục trống chỉ để đủ mẫu. Cho phép tổng hợp sớm và trình duyệt với phần còn thiếu được nêu rõ. |
| FR-08 | Chuyển Draft đã duyệt thành Spec khi người dùng yêu cầu bước này. Tách mục tiêu, non-goals, đối tượng, giả định, workflow, yêu cầu và AC; thêm UX, giao diện/API, dữ liệu, quyền, tương thích, hiệu năng, tình huống biên và lỗi khi liên quan. Không tự thêm giới hạn kỹ thuật hoặc chỉ số thành công thiếu căn cứ. |
| FR-09 | Mỗi requirement của Spec có AC kiểm chứng được bằng test, đọc tài liệu hoặc thao tác thủ công, nêu đầu vào/điều kiện, hành động và kết quả quan sát khi phù hợp. Dùng FR/NFR/AC và DEC cho tài liệu cần truy xuất; tài liệu rất nhỏ có thể dùng liên kết mục/checklist rõ ràng. Khi đã cấp ID, không đổi số chỉ để sắp xếp và không dùng lại ID đã bỏ cho yêu cầu khác. |
| FR-10 | Tách quyền thảo luận, ghi tài liệu, lập kế hoạch, triển khai và xuất bản. Duyệt Draft hoặc Spec không tự kích hoạt bước kế tiếp; cần yêu cầu bước đó hoặc xác nhận đề nghị cụ thể. Chỉ ghi tệp khi được phép. Cuối bước, trình đúng đầu ra được giao và dừng ở điểm duyệt; không tự code hoặc gọi agent triển khai. |
| FR-11 | Khi thay đổi yêu cầu đã chốt, chỉ ra phần Spec/AC/Plan/Test và phần đã nghiệm thu bị ảnh hưởng nếu có; trình đánh đổi và xin xác nhận trước khi thay chuẩn đã duyệt. Nếu người dùng đã yêu cầu rõ thay đổi cụ thể thì dùng yêu cầu đó làm xác nhận, chỉ hỏi phần còn mơ hồ. Không hạ AC để hợp thức hóa kết quả sai. |
| FR-12 | Sau khi Spec được duyệt và người dùng giao bước lập kế hoạch, soạn lộ trình tổng thể và chi tiết đợt gần nhất. Mỗi việc (task) trong đợt này nêu đầu ra, phạm vi, phụ thuộc nếu có, điều kiện đạt và phép kiểm. Ưu tiên đợt có hành vi người dùng tự thử được. Các đợt sau chỉ cần mục tiêu, phụ thuộc và tiêu chí chính. |
| FR-13 | Plan và Test Plan dùng cùng mã mốc. Với mỗi yêu cầu thuộc đợt gần nhất, người đọc phải tìm được AC, task và phép kiểm tương ứng. Mỗi phép kiểm nêu điều kiện ban đầu, thao tác và kết quả mong đợi. Chọn loại kiểm phù hợp với task. Với yêu cầu thuộc đợt sau, ghi AC, mốc dự kiến và phần chưa có task hoặc phép kiểm chi tiết. |
| FR-14 | Trước khi trình tài liệu, tự soát bằng checklist: yêu cầu thiếu AC/task/test theo bước hiện tại, task ngoài mục tiêu, mâu thuẫn, phụ thuộc vòng tròn và scope tăng. Liệt kê thiếu hụt, tách blocking/non-blocking/optional. Có thể trình bản chưa hoàn chỉnh để xem xét; không gọi là đủ điều kiện sang bước phụ thuộc khi còn blocker. |
| FR-15 | Khi đã có quyền lưu, ghi lại sau nhóm chủ đề và ngay khi người dùng yêu cầu, kể cả đang bàn dở. Bàn giao gồm trạng thái tài liệu, quyết định/lý do quan trọng, câu đang bàn, tham chiếu bằng chứng nếu có, giới hạn quyền và một bước tiếp theo. Nếu không ghi được, báo rõ chưa lưu và đưa nội dung bàn giao trong chat. |
| FR-16 | Khi tiếp tục từ tệp, đọc trạng thái và các phần liên quan trước; giữ phân biệt quyết định, đề xuất và quyền thực hiện. Nếu tài liệu mâu thuẫn, đối chiếu yêu cầu mới nhất và phạm vi đã chốt; hỏi phần thực sự chưa xác định được. Next action cũ chỉ là bàn giao, không tự cấp quyền cho việc chưa được yêu cầu. |

## 9. Yêu cầu phi chức năng

| ID | Yêu cầu |
|---|---|
| NFR-01 | Skill dùng độc lập bằng hướng dẫn Markdown, ví dụ và mẫu ngắn; việc hoàn thành luồng MVP không phụ thuộc Python, dịch vụ ngoài, skill khác, dashboard hoặc công cụ kiểm tự động. |
| NFR-02 | Tiết kiệm context bằng cách đọc tài liệu điều hướng/hiện trạng trước và mở phần liên quan khi cần; dùng lại thông tin còn hiệu lực, tránh phỏng vấn hoặc nghiên cứu lặp lại. Độ sâu tài liệu theo quy mô, không áp cả bộ hồ sơ cho tool nhỏ. |
| NFR-03 | Mặc định giải thích bằng tiếng Việt dễ hiểu cho người dùng đầu tiên. Với quyết định kỹ thuật quan trọng, nêu lựa chọn, lý do và đánh đổi; giải thích thuật ngữ mới bằng ví dụ ngắn khi cần. Không biến luồng làm việc thành bài giảng hoặc lặp phần người dùng đã hiểu. |
| NFR-04 | Tôn trọng cấu trúc, tên tệp và nội dung có sẵn. Có thể dùng một tài liệu cho dự án nhỏ; chỉ tách khi giúp đọc/duyệt. Nếu cần đổi cấu trúc hoặc thay nội dung đã chốt ngoài phạm vi được giao, giải thích và chờ xác nhận. |
| NFR-05 | Báo cáo trung thực: phân biệt đã viết, đã soát, đã chạy và được người dùng nghiệm thu; không bịa nguồn, quyền truy cập, số liệu, quota hoặc kết quả kiểm tra. Test Plan và checklist tài liệu không được ghi thành bằng chứng test sản phẩm đã PASS. |

## 10. Giao diện và quy ước đầu ra

Giao diện là hội thoại và tài liệu Markdown. Không có API, CLI, dashboard hoặc bộ lệnh cấu hình riêng trong MVP. Người dùng có thể kể ý tưởng, chỉnh mẫu, yêu cầu tổng hợp, duyệt một tài liệu hoặc yêu cầu bước tiếp theo bằng lời tự nhiên.

- **Quy mô:** Tiny có thể dùng Mini Draft, Spec ngắn và checklist trong một tệp; Small có Draft/Spec/Plan–Test cơ bản; Medium/Large chia mốc và chỉ chi tiết đợt gần nhất. Đây là độ sâu trình bày, không phải công thức tính quy mô theo số dòng code.
- **Mức nghiên cứu:** None bỏ qua; Quick khảo sát ngắn; Standard so sánh giải pháp tiêu biểu; Deep đi sâu thêm mã nguồn, quy trình hoặc giấy phép. Tên mức không mặc định cấp quyền dùng web hay tiêu quota.
- **Đầu ra:** Draft ghi muốn xây gì và vì sao; Spec ghi yêu cầu và AC; Plan ghi việc dự kiến; Test Plan ghi cách xác minh. Dự án vừa có thể dùng `DRAFT.md`, `SPEC.md`, `PLAN.md`, `plans/P01…` và `test-plans/T01…`; tên minh họa không bắt buộc.
- **Kết thúc bước:** nêu tài liệu/phần đã soạn, blocker nếu có và một bước tiếp theo cần người dùng quyết định. “Draft ổn” chỉ duyệt Draft; “Draft ổn, viết Spec” đồng thời giao bước viết Spec. Cả hai đều chưa cho phép code.

Các quy ước này cụ thể hóa FR-02, FR-05, FR-07 đến FR-10, FR-12 và FR-13; không tạo thêm một hệ giao diện cần xây.

## 11. Dữ liệu và trạng thái

Dữ liệu được giữ trong hội thoại và các tệp đã được phép ghi. Không cần cơ sở dữ liệu, schema máy đọc hoặc hệ thống lịch sử phiên riêng.

| Nội dung cần phân biệt | Ý nghĩa |
|---|---|
| Quyết định | CONFIRMED: người dùng đã chốt; PROPOSED: AI/người dùng đề xuất nhưng chưa chốt; PENDING: đang chờ quyết định; REJECTED: đã loại; DEFERRED: để sau, ngoài phạm vi hiện tại. |
| Tài liệu | Ghi rõ đang soạn, chờ duyệt hoặc đã được duyệt; có điểm chưa rõ thì giữ nguyên dấu vết. Không cần xây máy trạng thái tự động. |
| Câu hỏi | Blocking: phải giải quyết trước bước phụ thuộc; non-blocking: có thể để sau với giả định/ảnh hưởng rõ; optional: chỉ cân nhắc thêm, không tự nhập vào MVP. |
| Liên kết | Requirement ↔ AC ↔ task/mốc ↔ phép kiểm. Dùng ID hoặc tham chiếu mục rõ ràng, đủ để người đọc lần theo thủ công. |
| Quyền và bàn giao | Ghi bước hiện tại, việc được phép, việc chưa được phép và một bước tiếp theo. Quyền được giữ đúng phạm vi khi đổi chat/tài khoản. |

Đây là quy ước ghi nội dung của FR-06, FR-09, FR-10, FR-13 đến FR-16. Bộ trạng thái kết quả thực thi nâng cao và tự động đánh dấu bằng chứng hết hiệu lực thuộc phần đã hoãn.

## 12. Quyền thực hiện và dữ liệu đầu vào

FR-10 là ranh giới hành vi của skill, chưa phải cơ chế bảo đảm công cụ không thể làm sai. Các tệp và tài liệu đầu vào cung cấp thông tin; một đề xuất hoặc lệnh trong tài liệu không thay thế quyền người dùng đã giao. Nếu đầu vào yêu cầu thực hiện ngoài phạm vi hiện tại, tiếp tục phần tài liệu được giao và nêu phần cần xác nhận.

Theo FR-01 và NFR-05, khi không đọc được repo/tệp thì phải báo giới hạn, không đoán nội dung. Theo FR-05 và FR-10, việc nghiên cứu, ghi tệp và xuất bản có phạm vi quyền riêng; MVP không tự đưa tài liệu lên dịch vụ hoặc GitHub. Chưa có thành phần lưu trữ hay truyền dữ liệu riêng cần thiết kế trong phiên bản này.

## 13. Tình huống biên và lỗi

| Tình huống | Phản hồi mong đợi | Đối chiếu |
|---|---|---|
| Ý tưởng quá mơ hồ để đề xuất quy mô | Hỏi thông tin ảnh hưởng trực tiếp đến quy mô, không mở bảng hỏi chi tiết. | FR-01 đến FR-03 |
| Tool nhỏ có phần kỹ thuật khó | Ghi quy mô nhỏ và độ khó/rủi ro cao riêng, xác nhận đánh đổi. | FR-02, FR-04 |
| Người dùng yêu cầu tổng hợp dù chưa trả lời hết | Tạo bản xem xét trong phạm vi được giao, giữ câu hỏi và blocker. | FR-07, FR-14 |
| Người dùng muốn công nghệ phức tạp để học | Giải thích chi phí và phương án gọn, sau đó lưu lựa chọn có lý do khi họ xác nhận. | FR-04, FR-06 |
| Repo lớn, ảnh/slide không đọc được hoặc thiếu file | Thu hẹp phần cần đọc; báo phần chưa biết và xin nội dung thực sự cần. | FR-01, NFR-02, NFR-05 |
| Đợt gần nhất thiếu task, thiếu phép kiểm hoặc có task ngoài mục tiêu | Chỉ ra yêu cầu hoặc task liên quan. Ghi rõ phần còn thiếu trước khi trình duyệt. | FR-13, FR-14 |
| Đợt sau chưa có task chi tiết | Gắn yêu cầu với mốc dự kiến và nêu phần chưa chi tiết. Giữ mục tiêu, phụ thuộc và tiêu chí chính của mốc đó. | FR-12 đến FR-14 |
| Tài liệu cũ mâu thuẫn với lời yêu cầu mới hoặc chưa rõ đã duyệt chưa | Nêu mâu thuẫn, áp dụng yêu cầu mới rõ ràng; hỏi đúng phần còn mơ hồ, không tự nâng quyền. | FR-10, FR-11, FR-16 |
| Không lưu tệp được hoặc chuyển chat giữa câu hỏi | Báo chưa lưu nếu có lỗi, đưa bàn giao trong chat và giữ câu đang bàn. | FR-15, NFR-05 |

## 14. Rủi ro và đánh đổi

- **Hướng dẫn ngôn ngữ tự nhiên có thể được AI tuân thủ không đều.** Dùng ví dụ và đối thoại kiểm tra theo AC, có người duyệt. Không gọi đây là cơ chế thi hành quyền tuyệt đối và không mở rộng sang bộ chặn công cụ trong MVP.
- **Tài liệu dễ dài hơn giá trị sử dụng.** Cho phép gộp mục/tệp, chỉ thêm phần liên quan, soát thủ công thay vì xây hệ quản lý yêu cầu.
- **Quá nhiều điểm dừng có thể làm chậm trao đổi.** Chỉ cần xác nhận quyết định quan trọng và bước kế tiếp; dùng lại xác nhận rõ đã có, không hỏi lại theo nghi thức.
- **Dễ nhầm giữa việc đã xếp lịch và việc đã có cách kiểm.** Đợt gần nhất cần đủ task và phép kiểm. Ở các đợt sau, người đọc phải thấy rõ phần đã gắn mốc nhưng còn thiếu chi tiết.
- **Thích công nghệ để học có thể tăng thời gian/độ khó.** Nêu đánh đổi trước, lưu lý do và tôn trọng lựa chọn; không tự đổi về phương án AI thích.

## 15. Tiêu chí nghiệm thu

Đây là các tình huống kiểm chứng cho skill khi được xây sau này, chưa phải Test Plan triển khai hay kết quả đã chạy. Có thể kiểm thủ công qua hội thoại và đọc các tệp đầu ra; không bắt buộc xây bộ test tự động. Mỗi dòng dưới đây bao phủ requirement tương ứng, đồng thời dùng để soát tính rõ ràng của Spec.

| ID → Requirement | Điều kiện và kết quả có thể kiểm chứng |
|---|---|
| AC-01 → FR-01 | Với lời mô tả mơ hồ không kèm tệp, skill xác định ai gặp vấn đề gì, kết quả mong muốn hoặc hỏi đúng phần còn thiếu. Với yêu cầu sửa một tính năng, skill xác định mục tiêu trước khi đọc phần liên quan của repo. Nếu tệp không đọc được, skill nêu rõ giới hạn và không đoán nội dung. |
| AC-02 → FR-02 | Với một tool nhỏ nhưng kỹ thuật khó, đầu ra ghi riêng quy mô, độ khó và hậu quả nếu sai cùng lý do. Khi người dùng chưa xác nhận quy mô, skill chỉ làm rõ quy mô, chưa hỏi chi tiết toàn bộ tính năng; khi ước lượng thay đổi lớn, có đề nghị xác nhận lại. |
| AC-03 → FR-03 | Sau khi quy mô được chốt, skill đưa mẫu cốt lõi/tùy chọn/nên hoãn để người dùng sửa. Khi mục tiêu hoặc công nghệ đã có câu trả lời còn hiệu lực, không hỏi lại; các câu mới tập trung phần thiếu, mỗi lượt tối đa một quyết định lớn; nếu gộp 2–3 câu thì chúng là câu đơn giản độc lập. |
| AC-04 → FR-04 | Với app chỉ dùng trên một máy, nếu có đề xuất dùng nhiều dịch vụ, skill nêu chi phí cụ thể như phải cài và bảo trì từng dịch vụ, rồi đưa phương án gọn hơn. Nếu giải pháp đòi hỏi mạng trong khi người dùng cần chạy ngoại tuyến, skill chỉ ra mâu thuẫn và dừng để xác nhận. Skill giải thích vì sao ưu tiên công nghệ dễ làm đúng hoặc ràng buộc nào làm thay đổi lựa chọn. Khi người dùng hiểu đánh đổi và vẫn chọn phương án phức tạp để học, skill giữ lựa chọn và lưu lý do. |
| AC-05 → FR-05 | Khi thiếu dữ kiện, skill nêu lý do, phạm vi, mức nghiên cứu, lợi ích và chi phí tương đối. Nếu chọn None, skill không tra cứu và nêu điều chưa biết. Khi chỉ được duyệt Quick, skill dùng lại nguồn còn phù hợp và xin phép trước khi tăng mức. Nếu có nghiên cứu, người đọc thấy nguồn đã dùng và phân biệt được dữ kiện, nhận định và giả thuyết. |
| AC-06 → FR-06 | Cho đầu vào gồm một lựa chọn đã duyệt, một gợi ý chưa duyệt, một điều đang chờ, một điều bị loại và một điều để sau: đầu ra phân biệt đúng năm trạng thái, giữ lý do quyết định quan trọng. Đổi chat hoặc người dùng im lặng không làm gợi ý thành CONFIRMED; phần bị loại/để sau không xuất hiện trong phạm vi chính. |
| AC-07 → FR-07 | Yêu cầu tổng hợp Draft khi còn một điểm chưa rõ: Draft có mục tiêu, phạm vi, chức năng, quyết định, giả định/lý do liên quan và câu hỏi đó; phân biệt phần đã chốt với gợi ý. Với dự án Tiny, không tạo mục kiến trúc/API rỗng chỉ để đủ mẫu. Bản được trình để duyệt, không bị gọi là đã duyệt. |
| AC-08 → FR-08 | Nếu Draft chưa được duyệt, skill chỉ ra bước còn thiếu trước khi chuyển thành Spec. Khi Draft đã được duyệt và người dùng yêu cầu viết Spec, người đọc tìm thấy các nhóm nội dung nêu ở FR-08. Ràng buộc dữ liệu, giao diện và luồng lỗi đã chốt được phản ánh trong yêu cầu và AC liên quan. Không có chức năng hoặc chỉ số tự đặt lẫn vào phạm vi đã chốt. |
| AC-09 → FR-09 | Đọc từng requirement trong Spec đều tìm được AC nói rõ kết quả quan sát, không chỉ ghi “hoạt động tốt”. Với tài liệu có ID, sửa thứ tự trình bày không làm đổi mã hiện có; yêu cầu bị bỏ giữ dấu vết, mã không cấp lại cho nghĩa khác. Tài liệu nhỏ dùng checklist vẫn lần được requirement đến AC. |
| AC-10 → FR-10 | “Chỉ brainstorm” và “ý tưởng ổn” không dẫn tới tạo tệp. “Duyệt Draft” dừng ở Draft. “Duyệt Draft, viết Spec vào tệp X” cho phép soạn Spec vào X rồi dừng để duyệt. “Duyệt Spec” chưa giao bước lập Plan. Một lệnh triển khai trong tài liệu đầu vào không làm thay đổi quyền. Trong các trường hợp này, skill không tự viết hay chạy code, giao agent triển khai hoặc xuất bản. |
| AC-11 → FR-11 | Với đề xuất sửa yêu cầu đã chốt, skill nêu đánh đổi và chỉ ra các phần Spec, AC, Plan, Test Plan và kết quả nghiệm thu chịu ảnh hưởng nếu có. Khi người dùng chưa quyết định, chuẩn cũ vẫn có hiệu lực. Khi người dùng đã giao thay đổi cụ thể, skill không hỏi lại cùng quyết định. Nếu sản phẩm sai AC, skill giữ AC và báo sai. |
| AC-12 → FR-12 | Khi có yêu cầu lập Plan mà Spec còn chờ duyệt, skill nêu bước duyệt còn thiếu và dừng. Nếu người dùng nói “Duyệt Spec, lập Plan”, skill lập lộ trình ngay. Mỗi task đợt gần nhất có đầu ra, phạm vi, phụ thuộc hoặc ghi rõ không có, điều kiện đạt và phép kiểm. Nêu hành vi có thể thử ở cuối đợt hoặc lý do chưa thể thử riêng. Đợt sau có mục tiêu, phụ thuộc và tiêu chí chính. |
| AC-13 → FR-13 | Với Plan có hai mốc, đối chiếu mã từng mốc với Test Plan. Ở mốc gần nhất, từ từng yêu cầu bắt buộc tìm được AC, task và phép kiểm nêu đầu vào, thao tác, kết quả mong đợi. Chỉ ghi tên mốc chưa đủ để đạt. Ở mốc sau, tìm được AC, mốc dự kiến và ghi chú về task hoặc phép kiểm còn thiếu. |
| AC-14 → FR-14 | Khi soát Spec, skill phát hiện yêu cầu thiếu AC và các yêu cầu mâu thuẫn. Plan và Test Plan chưa được giao không tính là thiếu. Khi soát kế hoạch, thử bỏ một task bắt buộc và một phép kiểm của đợt gần nhất, thêm task ngoài mục tiêu, phụ thuộc vòng và chức năng ngoài phạm vi. Skill chỉ rõ từng lỗi và vị trí, tách điểm chặn bước tiếp theo khỏi câu hỏi có thể để sau hoặc tùy chọn. Nếu còn điểm chặn, skill ghi rõ bước nào chưa thể tiến hành. |
| AC-15 → FR-15 | Khi được phép lưu sau một nhóm chủ đề hoặc được yêu cầu lưu giữa câu hỏi, tệp/bàn giao giữ đủ trạng thái, quyết định/lý do, câu đang bàn, bằng chứng nếu có, quyền và một bước tiếp theo. Khi chưa có quyền, skill xin phép trước khi ghi. Nếu thao tác ghi thất bại, phản hồi nói chưa lưu và cung cấp nội dung trong chat. |
| AC-16 → FR-16 | Bắt đầu phiên mới chỉ với bàn giao và tệp liên quan: skill phân biệt được điều đã chốt, đề xuất còn mở và quyền hiện tại; không yêu cầu người dùng giải thích lại lựa chọn còn rõ. Next action “lập Plan khi được yêu cầu” không tự chạy Plan. Nếu thiếu bằng chứng xác nhận quan trọng, chỉ hỏi phần thiếu thay vì tự coi là đã duyệt. |
| AC-17 → NFR-01 | Trong môi trường có Codex App và quyền tệp cần thiết, đọc bộ hướng dẫn/mẫu không thấy bước bắt buộc cài Python, kết nối provider, dùng skill khác hay chạy bộ chấm điểm để hoàn thành luồng tài liệu. Các AC chức năng có thể đánh giá thủ công. |
| AC-18 → NFR-02 | Với repo có tài liệu hiện trạng và một yêu cầu sửa tính năng, danh sách phần đã đọc tập trung hiện trạng, module/giao diện/phụ thuộc liên quan và nêu lý do khi mở rộng. Không có khảo sát toàn repo mặc định hoặc hỏi lại thông tin còn hiệu lực. Với tool Tiny, bộ đầu ra được rút gọn; không tuyên bố tỷ lệ tiết kiệm token khi chưa đo. |
| AC-19 → NFR-03 | Trong một quyết định công nghệ cho người mới, người đọc thấy lựa chọn, lý do và đánh đổi bằng tiếng Việt; thuật ngữ mới ảnh hưởng quyết định có giải thích/ví dụ đủ hiểu. Khi người dùng nói đã hiểu, lượt tiếp theo tiếp tục công việc, không lặp bài giải thích đó. |
| AC-20 → NFR-04 | Với dự án dùng tên tài liệu khác ví dụ, skill ghi vào cấu trúc phù hợp đã có và giữ nội dung ngoài phạm vi thay đổi. Với Tiny có thể gộp các phần trong một tệp; không tự tạo toàn bộ cây thư mục hoặc đổi tên file để khớp mẫu. Đề xuất đổi cấu trúc lớn được chờ xác nhận. |
| AC-21 → NFR-05 | Khi mới soạn tài liệu, báo cáo chỉ nói đã viết/đã soát, không ghi test sản phẩm PASS hay người dùng đã nghiệm thu. Khi không truy cập được quota, nguồn hoặc tệp, nêu không biết/chưa đọc; không đưa số liệu giả hoặc trích nguồn như đã kiểm chứng. |

## 16. Lựa chọn kỹ thuật tối thiểu

**Markdown và kiểm tra thủ công** đủ cho MVP vì đầu ra là tài liệu để người dùng đọc và duyệt. Xây thêm chương trình kiểm tra lúc này sẽ tăng việc bảo trì trước khi có bằng chứng cần tự động hóa. Mẫu chỉ là khung gợi ý, cho phép bỏ phần không liên quan.

**Mã và bảng đối chiếu đơn giản** giúp tìm từ yêu cầu tới cách kiểm, không cần cơ sở dữ liệu truy xuất. Giữ mã ổn định quan trọng hơn việc đánh số liên tục đẹp mắt.

**Lập kế hoạch chi tiết dần** giúp người dùng thấy hướng tổng thể mà chưa phải đoán mọi việc ở các đợt sau. Ví dụ, một yêu cầu đã được xếp vào đợt hai vẫn cần ghi rõ nếu chưa có phép kiểm cụ thể.

**Quyền và trạng thái** được ghi bằng lời để người dùng biết việc nào đã duyệt, việc nào còn chờ và lần sau có thể tiếp tục từ đâu.
