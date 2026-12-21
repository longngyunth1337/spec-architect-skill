# Implementation Plan · Spec Architect v0.1

[Spec đã chốt](SPEC.md) · [Test Plan](TEST_PLAN.md) · Mốc 01

## Kết quả cần bàn giao

Một người dùng mở gói `skills/spec-architect/` trong Codex, mô tả một nhu cầu phần mềm và duyệt từng bước để nhận Draft, Spec, Plan và Test Plan. Nếu chỉ muốn thảo luận, họ có thể dừng mà không có tệp mới. Dùng một đợt vì các phần cùng tạo một luồng hội thoại, có thể thử trọn vẹn mà không cần dịch vụ hay mã chạy riêng.

## Lộ trình v0.1

Trong mốc 01, xây quy tắc chung và điểm vào → hoàn thiện từng bước soạn tài liệu → thử luồng và đối chiếu đầu ra → bàn giao để người dùng tự nghiệm thu. Các hàng P01 bên dưới là công việc của cùng đợt. Mục tiêu của mốc này là kiểm tra luồng tài liệu trong [gói skill](../skills/spec-architect/).

| Việc | Đầu ra và phạm vi | Phụ thuộc | Điều kiện đạt | Kiểm tra |
|---|---|---|---|---|
| P01.01 | `SKILL.md` có tên, mô tả, cách chọn bước, giới hạn quyền, cách giải thích và báo cáo | Spec đã chốt | Chọn đúng việc được giao, dừng đúng bước, dùng được riêng bằng Markdown | T01.10, T01.17, T01.19, T01.21 |
| P01.02 | Hướng dẫn tìm hiểu mục tiêu, chốt quy mô, phản biện, nghiên cứu và viết Draft trong `references/discovery.md` | P01.01 | Ý tưởng mơ hồ và thay đổi tính năng đều có lối vào. Draft giữ đúng trạng thái lựa chọn, không hỏi hoặc tra cứu thừa | T01.01–T01.07, T01.18 |
| P01.03 | Cách soạn và sửa Spec trong `references/specification.md` | P01.02 | Từng yêu cầu có cách kiểm. Khi sửa thấy rõ phần ảnh hưởng và mã đã dùng | T01.08, T01.09, T01.11 |
| P01.04 | Mẫu Plan, Test Plan và cách tự soát trong `references/planning.md` | P01.03 | Từ yêu cầu tìm được việc và phép kiểm đúng mốc. Nêu được phần thiếu, mâu thuẫn, vòng phụ thuộc | T01.12–T01.14 |
| P01.05 | Quy tắc lưu, tiếp tục, tôn trọng cấu trúc cũ trong `SKILL.md` | P01.01 | Bàn giao giữ đúng quyền, việc dở và quyết định. Có cách xử lý khi không ghi được | T01.15, T01.16, T01.20 |
| P01.06 | Kết quả kiểm tra mốc 01 và hướng dẫn tự nghiệm thu | P01.02–P01.05 | Ghi rõ đầu vào, kết quả thực tế, phần chưa thử và cách tự kiểm. Chỉ người dùng quyết định nghiệm thu | T01.21 và kịch bản xuyên suốt |

## Điều kiện bàn giao

Đối chiếu từng dòng trong Test Plan với mục 15 của Spec. Dùng trình kiểm tra định dạng có sẵn khi phát triển và thử một tình huống xuyên suốt. Đọc lại quyết định, liên kết và giới hạn của đầu ra. Nếu thấy lỗi, sửa trong mốc 01 và kiểm lại phần bị ảnh hưởng. Phân biệt rõ soát hướng dẫn với thử hội thoại. Ghi các trường hợp chưa chạy để người dùng biết giới hạn trước khi nghiệm thu.

Mỗi phép kiểm trong Test Plan chỉ rõ yêu cầu và công việc tương ứng. Mốc 01 kết thúc ở bước người dùng đánh giá năm tiêu chí trong [MVP](MVP.md). Không tự mở đợt tiếp theo.
