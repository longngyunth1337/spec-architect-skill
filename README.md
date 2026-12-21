# Spec Architect

Skill tiếng Việt cho Codex, giúp bạn biến một ý tưởng phần mềm thành yêu cầu có thể kiểm tra. Bạn có thể dừng ở bước thảo luận hoặc đi tiếp đến bản nháp, đặc tả, kế hoạch triển khai và kế hoạch kiểm thử.

## Dùng cùng [Context Guardian](https://github.com/longngyunth1337/context-guardian-skill#readme)

| Bạn đang ở đâu? | Dùng trước | Sau đó |
|---|---|---|
| Có ý tưởng mới | `$spec-architect` để chốt phạm vi, Draft, Spec và kế hoạch kiểm thử | `$context-guardian` lưu quyết định mỗi khi cần bàn giao, kể cả giữa chừng |
| Đổi chat, đã có `CURRENT.md` | `$context-guardian` đọc bàn giao và kiểm tra phần đang dở | Quay lại `$spec-architect` nếu còn cần sửa yêu cầu hoặc kế hoạch |
| Đã duyệt kế hoạch và muốn viết code | Giao Codex triển khai riêng Plan 1 và chạy kiểm thử | `$context-guardian` lưu kết quả, rồi dừng để bạn tự nghiệm thu |

**[Xem hướng dẫn kết hợp và các lời nhắn mẫu](docs/WORKFLOW.md)** · Từ ý tưởng đến lúc thử Plan 1, có cả cách tiếp tục khi đổi chat.

## Thử với một ý tưởng

Mở thư mục repo trong Codex và gửi yêu cầu sau.

> Dùng skill tại `skills/spec-architect/SKILL.md`. Mình hay quên đã cho ai mượn đồ. Mình muốn làm ứng dụng dùng trên một máy, kể cả khi mất mạng. Trước mắt chỉ trao đổi trong chat.

Skill sẽ tóm tắt nhu cầu, đề xuất quy mô và nêu rủi ro để bạn cân nhắc. Chẳng hạn, đánh dấu nhầm một món là đã trả có thể khiến bạn tưởng mình đã nhận lại nó.

## Từ ý tưởng đến phép kiểm

Sau khi thống nhất quy mô, bạn có thể yêu cầu từng bước.

| Bạn muốn làm gì | Ví dụ yêu cầu |
|---|---|
| Xác định phạm vi | “Ghi món đồ và tên người mượn, đánh dấu khi trả. Bỏ đăng nhập, hoãn đồng bộ. Tóm tắt Draft để mình duyệt.” |
| Viết đặc tả | “Duyệt Draft. Viết Spec trong chat, nêu cả cách xử lý tên trống.” |
| Lập kế hoạch | “Duyệt Spec. Lập Plan và Test Plan. Cho mình xem mỗi yêu cầu sẽ được kiểm tra thế nào.” |

Ví dụ, với yêu cầu tên người mượn phải có nội dung, bạn có thể thử nhập ba dấu cách rồi bấm lưu. Kết quả mong đợi là ứng dụng nhắc nhập tên và số bản ghi giữ nguyên.

Skill dừng ở tài liệu. Bạn quyết định khi nào được ghi tệp, nghiên cứu thêm hoặc chuyển sang bước tiếp theo. Các phép kiểm được đề xuất vẫn cần người thực hiện và xác nhận kết quả.

## Dùng trong dự án khác

Sao chép cả thư mục [spec-architect](skills/spec-architect/) để giữ các hướng dẫn đi kèm. Trong chat, chỉ định đường dẫn tới [SKILL.md](skills/spec-architect/SKILL.md) và nêu phần dự án muốn làm rõ. Gói chỉ gồm Markdown và không cần cài thêm thư viện.

## Tài liệu v0.1

- [Phạm vi MVP](docs/MVP.md)
- [Đặc tả và tiêu chí nghiệm thu](docs/SPEC.md)
- [Kịch bản thử và 21 ca kiểm tra](docs/TEST_PLAN.md)
- [Kế hoạch triển khai](docs/PLAN.md)
- [Lộ trình dự kiến](docs/ROADMAP.md)
