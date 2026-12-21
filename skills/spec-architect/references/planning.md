# Lập hoặc soát Plan và Test Plan

Chỉ lập kế hoạch khi Spec đã được duyệt và người dùng giao bước này. Nếu người dùng chỉ muốn soát tài liệu, báo phát hiện trong phạm vi được yêu cầu. Nếu chỉ giao một phần, đánh dấu phần chưa được giao, không tự mở rộng sang tệp khác.

## Lộ trình và đợt gần nhất

Đi từ hành vi người dùng có thể thử. Chia mốc khi có phụ thuộc thật hoặc kết quả nghiệm thu độc lập. Với dự án nhỏ, một checklist ghép việc và phép kiểm có thể đủ. Giữ quy ước đánh mã sẵn có. Nếu cần đặt mã mới, P01.01 và T01.01 cùng thuộc mốc 01. Một việc có thể phục vụ nhiều AC hoặc cần nhiều phép kiểm.

- **Toàn dự án** — từng mốc nêu mục tiêu, yêu cầu và AC liên quan, phụ thuộc, tiêu chí chính.
- **Đợt gần nhất** — từng việc nêu đầu ra, giới hạn, phụ thuộc hoặc “không có”, điều kiện đạt và phép kiểm. Nêu điều người dùng có thể tự thử cuối đợt hoặc vì sao chưa thể thử riêng.
- **Đợt sau** — ghi trong lộ trình mục tiêu, phụ thuộc, FR/NFR, AC và tiêu chí chính. Nêu rõ phần chưa tách việc hoặc chưa có phép kiểm chi tiết. Khi người dùng yêu cầu kế hoạch nhiều mốc, mặc định chỉ lập bảng công việc và phép kiểm chi tiết cho đợt gần nhất. Chưa tự đặt mã task hoặc phép kiểm cho mốc sau. Giữ chi tiết đã có trong tài liệu gốc.
- **Test Plan** — chọn kiểm thủ công, kiểm từng phần, tích hợp, hồi quy hay toàn luồng theo rủi ro. Mỗi phép kiểm có điều kiện, thao tác và kết quả mong đợi. Trình bày dưới dạng dự kiến, không gán kết quả đã chạy.

## Ví dụ cho hai yêu cầu đã chốt

Mốc 01 cho phép tự ghi một món đồ cho mượn và kiểm tra trường bắt buộc. Phụ thuộc vào Spec đã duyệt.

| Yêu cầu → AC | Việc và giới hạn | Phụ thuộc | Điều kiện đạt | Phép kiểm |
|---|---|---|---|---|
| FR-01 → AC-01 | P01.01 · Nhập món đồ, người mượn và thêm vào danh sách trên máy | Không có | Lưu một lần tạo đúng một dòng | T01.01 |
| FR-02 → AC-02 | P01.02 · Chặn lưu khi tên người mượn trống | P01.01 | Nhắc nhập tên và không thêm dòng | T01.02 |

| Kiểm thủ công | Ban đầu | Thao tác | Mong đợi |
|---|---|---|---|
| T01.01 | Danh sách rỗng | Nhập “Sách”, “An” rồi lưu một lần | Chỉ có một dòng “Sách — An” |
| T01.02 | Danh sách có một dòng | Nhập “Bút”, bỏ trống tên và lưu | Thấy nhắc nhập tên. Dòng cũ còn nguyên và không có dòng mới |

Nếu Spec đã chốt thêm một yêu cầu cho đợt xa, có thể ghi “Mốc 02 · FR-03 / AC-03 · Tìm theo tên sau khi có danh sách ở mốc 01. Chỉ hiện dòng khớp tên. Chưa tách việc và phép kiểm chi tiết.” Không nhập ví dụ vào phạm vi dự án đang làm.

## Soát trước khi bàn giao

1. Đi xuôi từ từng FR/NFR bắt buộc đến AC, mốc, task, phép kiểm. So kết quả mong đợi với AC, kể cả luồng lỗi. Chỉ ra chỗ thiếu hoặc sai mã ở đúng mốc.
2. Đi ngược từ từng task và phép kiểm về yêu cầu. Tìm việc ngoài mục tiêu, phạm vi tự tăng, điều bị loại quay lại và mâu thuẫn giữa tài liệu.
3. Kiểm thứ tự phụ thuộc. Nếu A chờ B và B lại chờ A, ghi cả vòng và đề nghị tháo phụ thuộc cụ thể. Với mỗi lỗi, nêu mã hoặc vị trí, hệ quả và bước bị chặn. Tách điểm có thể để sau và tùy chọn.
4. Nếu đợt gần nhất thiếu phép kiểm bắt buộc, báo thiếu. Nếu đợt sau mới có mốc, nêu mức chi tiết hiện có. Với nhiều mốc, đối chiếu từng hàng vừa tạo trong bảng chi tiết với mốc đang làm. Nếu vô tình chia việc cho mốc xa, chuyển phần đó về dòng lộ trình tương ứng trước khi trình. Hướng dẫn người dùng tự kiểm, trình duyệt và dừng ở tài liệu.
