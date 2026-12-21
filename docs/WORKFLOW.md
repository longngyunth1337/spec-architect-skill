# Dùng Spec Architect và Context Guardian trong cùng dự án

**Bắt đầu từ ý tưởng?** Dùng [Spec Architect](https://github.com/longngyunth1337/spec-architect-skill#readme) để chốt xem cần làm gì và kiểm tra thế nào. Ngay khi có quyết định cần giữ, bạn có thể dùng [Context Guardian](https://github.com/longngyunth1337/context-guardian-skill#readme) để lưu tiến độ, kể cả khi chưa viết xong bản nháp.

**Vừa đổi chat hoặc tài khoản?** Nếu đã có bản bàn giao, đi thẳng đến [bước 4](#4-tiếp-tục-trong-chat-mới). Phiên mới cần đọc được cùng thư mục dự án. Nếu dự án đã có code nhưng chưa có bàn giao, hãy nói rõ tính năng muốn làm và yêu cầu Spec Architect xem phần liên quan trước khi đề xuất phạm vi.

## Chuẩn bị một lần

Sao chép nguyên hai thư mục [spec-architect](https://github.com/longngyunth1337/spec-architect-skill/tree/main/skills/spec-architect) và [context-guardian](https://github.com/longngyunth1337/context-guardian-skill/tree/main/skills/context-guardian) vào `.agents/skills/` của **dự án bạn đang làm**. Nếu đã có cả hai skill trong Codex, bỏ qua bước sao chép.

```text
du-an/
└── .agents/
    └── skills/
        ├── spec-architect/
        │   ├── SKILL.md
        │   └── references/
        └── context-guardian/
            ├── SKILL.md
            ├── agents/
            ├── assets/
            ├── references/
            └── scripts/
```

Mở phiên mới trong thư mục dự án. Nếu Codex chưa nhận tên skill, thay `$spec-architect` hoặc `$context-guardian` trong lời nhắn bằng đường dẫn đến `SKILL.md` tương ứng. Quy trình dưới đây dùng được khi chưa cài Python hoặc bật hook.

## Ví dụ làm ứng dụng ghi đồ cho mượn

Gửi từng lời nhắn khi đến đúng bước. Các tên tệp dưới đây là ví dụ. Nếu dự án đã có nơi lưu tiến độ, dùng lại tệp đó thay cho `CURRENT.md` trong cả hai skill.

### 1. Chốt phạm vi và bản nháp

> Dùng $spec-architect. Mình hay quên đã cho ai mượn đồ. Mình muốn một ứng dụng dùng trên một máy, kể cả khi mất mạng. Hãy đề xuất quy mô nhỏ nhất mình có thể tự thử và chỉ ra phần dễ làm quá phức tạp. Chỉ bàn trong chat.

Sau khi thống nhất quy mô, yêu cầu bản nháp (Draft).

> Đợt đầu chỉ cần thêm món đồ và tên người mượn, không cho lưu tên trống. Đánh dấu đã trả để đợt sau. Bỏ đăng nhập và đồng bộ. Tóm tắt Draft trong chat để mình duyệt.

Nếu cần đổi chat ngay tại đây, sang bước 3. Bản nháp vẫn có thể ở trạng thái chờ duyệt.

### 2. Viết đặc tả rồi lập kế hoạch kiểm thử

Khi đồng ý với Draft, giao bước viết đặc tả (Spec).

> Duyệt Draft. Dùng $spec-architect viết đặc tả vào `docs/SPEC.md`. Nêu rõ tên chỉ có khoảng trắng cũng tính là trống. Dừng để mình đọc, chưa viết code.

Đọc lại Spec. Nếu điều kiện đạt đã đúng, tiếp tục bằng lời nhắn sau.

> Duyệt Spec. Dùng $spec-architect lập lộ trình trong `docs/PLAN.md` và kế hoạch kiểm thử trong `docs/TEST_PLAN.md`. Chỉ chia nhỏ Plan 1, ghép từng việc với phép kiểm và chỉ mình cách tự thử. Dừng ở tài liệu.

Bạn có thể đối chiếu kết quả với hai ví dụ sau.

| Việc trong Plan 1 | Cách tự thử | Kết quả mong đợi |
|---|---|---|
| P01.01 · Lưu một món đồ | T01.01 · Từ danh sách rỗng, nhập “Sách” và “An”, bấm lưu một lần | Có đúng một dòng “Sách — An” |
| P01.02 · Chặn tên trống | T01.02 · Nhập “Bút” và ba dấu cách vào tên người mượn, bấm lưu | Có nhắc nhập tên, danh sách vẫn chỉ có dòng cũ |

Đây là các phép kiểm dự kiến. Chỉ ghi đạt sau khi thực sự chạy và quan sát kết quả.

### 3. Lưu trước khi đổi chat

> Dùng $context-guardian lưu bàn giao vào `CURRENT.md`. Ghi bước đang dở, quyết định đã chốt, phần chờ duyệt, giới hạn quyền và một việc tiếp theo. Dẫn tới đúng phần tài liệu nếu đã có. Nếu nội dung mới chỉ ở trong chat, tóm tắt đủ để phiên sau tiếp tục. Chỉ ghi tệp bàn giao.

Ví dụ sau bước 2, hãy kiểm tra bản bàn giao có nêu **Spec đã duyệt, Plan 1 và Test Plan chờ duyệt, chưa giao viết code, chưa chạy T01.01 và T01.02**. Nếu dừng ở bước 1, chỉ ghi đúng trạng thái Draft lúc đó.

Đợi Codex xác nhận đã lưu trước khi rời phiên. Nếu không ghi được, giữ bản bàn giao trong chat để dán sang phiên mới. Hook tùy chọn chỉ sao lưu nội dung đã ghi ra đĩa.

### 4. Tiếp tục trong chat mới

Mở cùng dự án và dùng Context Guardian trước.

> Dùng $context-guardian đọc `CURRENT.md`, đối chiếu các tệp liên quan. Báo ngắn gọn mình đang ở bước nào, phần nào chưa kiểm chứng và việc tiếp theo cần mình duyệt. Chỉ xem.

- Nếu đang chờ duyệt Draft hoặc Spec, dùng lại Spec Architect ở bước 2 sau khi duyệt.
- Nếu Plan 1 chưa ổn, yêu cầu Spec Architect sửa đúng phần vướng.
- Nếu đang làm dở một task, kiểm tra thay đổi và kết quả thử gần nhất trước khi giao tiếp phần còn lại.

### 5. Giao Codex làm riêng Plan 1 rồi dừng

Spec Architect dừng ở tài liệu. Khi đã sẵn sàng triển khai, giao việc trực tiếp cho Codex trong một lời nhắn riêng.

> Mình duyệt Plan 1 và Test Plan tương ứng. Bắt đầu code riêng Plan 1. Chạy các phép kiểm có thể chạy, báo rõ phần chưa chạy và hướng dẫn mình tự thử. Dùng $context-guardian cập nhật `CURRENT.md` với kết quả thực tế, rồi dừng chờ mình nghiệm thu. Chưa làm Plan 2.

Tự thử hai ca ở bước 2. Nếu nhập ba dấu cách vẫn thêm được “Bút”, bạn có thể phản hồi ngay.

> T01.02 chưa đạt. Hãy sửa riêng lỗi này, kiểm tra lại cả hai ca và cập nhật bàn giao. Vẫn dừng ở Plan 1.

Khi đã hài lòng, bạn có thể yêu cầu Context Guardian ghi nhận Plan 1 đã nghiệm thu. Đến lúc chuẩn bị Plan 2, dùng Spec Architect để lập chi tiết và phép kiểm cho đợt đó. Lặp lại từ bước 3 khi cần bàn giao.
