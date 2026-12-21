# MVP v0.1 · Phạm vi đã duyệt

**Người dùng đầu tiên** là người làm dự án cá nhân bằng Codex App, muốn hiểu sản phẩm trong lúc xây, tự kiểm soát từng đợt và dùng quota tiết kiệm. V0.1 tập trung vào phần mềm. Mục tiêu là biến một cuộc trò chuyện thành một bộ tài liệu nhỏ đủ để người dùng quyết định có triển khai hay chưa.

## Đầu vào và đầu ra

Đầu vào tối thiểu là ý tưởng bằng lời. Có thể bổ sung repo đang phát triển, tính năng muốn sửa, ảnh, slide hoặc tài liệu. Tôn trọng cấu trúc đã có. Không yêu cầu người dùng chuẩn bị một bộ hồ sơ trước.

Skill tạo Draft, Spec, Plan và tiêu chí kiểm thử tương ứng. Dự án nhỏ có thể dùng các mục trong một tài liệu. Với dự án vừa, có thể dùng DRAFT.md, SPEC.md, PLAN.md và cặp plans/P01… với test-plans/T01… cùng mã mốc. Chỉ ghi tệp khi đã được phép. Một Test Plan mô tả việc phải kiểm tra, chưa phải kết quả chạy test.

## Luồng tối thiểu

| Bước | Hành vi mong đợi | Khi nào dừng |
|---|---|---|
| Hiểu mục tiêu | Nghe người dùng trước. Với dự án có sẵn, xác định phần cần tìm hiểu. Đề xuất quy mô và nêu độ khó riêng. | Chờ thống nhất quy mô trước khi hỏi chi tiết. |
| Đề xuất và phản biện | Đưa mẫu ban đầu, tách phần cốt lõi, tùy chọn và ngoài phạm vi. Hỏi đúng chỗ thiếu. Giải thích đánh đổi bằng ngôn ngữ dễ hiểu. | Chờ quyết định quan trọng hoặc phê duyệt nghiên cứu nếu cần. |
| Draft | Tóm tắt mục tiêu, phạm vi, lựa chọn, lý do, giả định và điều chưa chốt. | Trình người dùng duyệt Draft. |
| Spec | Chuyển Draft đã duyệt thành yêu cầu có thể kiểm chứng. Dùng ID ổn định khi hữu ích. | Trình duyệt Spec, không tự sửa yêu cầu để dễ thực hiện. |
| Plan và Test | Lập roadmap tổng quan, chi tiết đợt gần nhất. Mỗi task có đầu ra, phụ thuộc và phép kiểm liên quan. | Soát thiếu sót, nêu blocker, trình duyệt và dừng. Không tự code. |

## Năm tiêu chí để người dùng đánh giá MVP

1. **Hiểu ý tưởng mơ hồ.** Người dùng chỉ cần mô tả nhu cầu. AI xác định đúng vấn đề hoặc hỏi điểm chưa rõ, đưa ví dụ để người dùng điều chỉnh.
2. **Biết phản biện.** Với app local đơn giản, AI giải thích chi phí hạ tầng dư thừa và đề xuất cách gọn hơn. Nếu người dùng muốn học kiến trúc đó, ghi nhận lý do và tôn trọng lựa chọn.
3. **Draft đúng ý.** Phân biệt yêu cầu do người dùng chốt với gợi ý AI. Không đưa lại phần đã loại bỏ vào phạm vi chính.
4. **Liên kết được Spec, Plan và Test.** Người đọc chọn một yêu cầu bắt buộc, tìm được task phục vụ nó và cách xác minh kết quả. Nếu thiếu thì báo thiếu.
5. **Tôn trọng quyền quyết định.** Câu “ý tưởng ổn” không mở quyền code. Kết thúc từng bước duyệt đúng chỗ. Nếu người dùng chỉ muốn brainstorm thì không tự tạo tệp.

## Giới hạn v0.1

Ưu tiên hướng dẫn bằng Markdown, ví dụ và mẫu ngắn. Có thể tự soát bằng checklist. Chưa cần Python, bộ chấm điểm, tự động hóa checkpoint, bộ kiểm tra liên kết, dashboard, provider ngoài, model router, điều phối agent hoặc module học phần. Learning Mode ở MVP chỉ là cách giải thích dễ hiểu. Research là tùy chọn có xin phép, không mặc định tìm web.

Xem [đặc tả chi tiết](SPEC.md) và [các tình huống thử](TEST_PLAN.md).
