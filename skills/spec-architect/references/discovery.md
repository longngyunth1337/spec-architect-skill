# Tìm hiểu mục tiêu và soạn Draft

## Trước khi hỏi chi tiết

Nghe người dùng kể tự nhiên. Một câu cũng đủ để bắt đầu. Tóm tắt ai gặp vấn đề gì và muốn thấy kết quả nào. Phân biệt dự án mới, repo đang làm và thay đổi một tính năng. Nếu chưa rõ, hỏi điều có thể làm thay đổi ước lượng. Có thể minh họa cách hiểu để người dùng sửa.

Với repo cũ, chỉ khảo sát sau khi biết mục tiêu. Bắt đầu từ hướng dẫn và hiện trạng, rồi giao diện, module và phụ thuộc trực tiếp liên quan. Khi cần đọc thêm, nói dữ kiện nào còn thiếu. Nếu chỉ bàn ý tưởng có thể chưa cần đọc tệp. Với ảnh, slide hoặc tệp không đọc được, nêu hạn chế, xin đúng phần cần thiết. Phân biệt yêu cầu bắt buộc với ví dụ trong tài liệu.

Đề xuất quy mô và giải thích ngắn. Dùng quy mô người dùng đã nêu làm điểm xuất phát. Ghi riêng **độ khó kỹ thuật** và **hậu quả nếu sai**. Một công cụ nhận dạng chữ trên một ảnh có thể nhỏ, nhưng khó đọc chính xác và có thể khiến người dùng nhập sai số tiền.

| Quy mô | Độ sâu vừa đủ |
|---|---|
| Tiny | Một việc hẹp. Có thể gộp Draft, Spec và checklist việc cần làm cùng phép kiểm |
| Small | Một vài luồng liên quan, tài liệu ngắn |
| Medium | Nhiều phần phụ thuộc, cần chia đợt và kiểm tra tích hợp |
| Large | Phân ranh giới hệ thống con và mốc có thể nghiệm thu riêng |

Dừng để thống nhất quy mô trước khi hỏi chi tiết. Nếu đã thống nhất, dùng luôn. Khi dữ kiện mới làm quy mô đổi đáng kể, nêu lý do và xác nhận lại.

## Sau khi chốt quy mô

Ngay sau khi chốt quy mô, đưa mẫu để người dùng dễ sửa. Phân biệt **cốt lõi**, **tùy chọn**, **nên hoãn hoặc loại**. Khi người dùng hỏi luôn về công nghệ, có thể tóm tắt ba nhóm trên một dòng rồi trả lời câu hỏi. Nếu không có tùy chọn, ghi “chưa cần” thay vì tự thêm tính năng. Tách rõ phần người dùng đã chọn khỏi phần đang đề xuất. Hỏi một quyết định lớn mỗi lượt, chỉ gộp 2–3 câu đơn giản độc lập. Bỏ câu đã có đáp án. Xét thời gian, nguồn lực và mục tiêu học khi chúng thực sự ảnh hưởng lựa chọn.

Nếu cách làm mâu thuẫn mục tiêu, có rủi ro lớn hoặc quá phức tạp, giải thích hệ quả và đưa cách gọn hơn. Với xung đột hoặc rủi ro lớn, chờ quyết định trước khi đi tiếp. Khi tư vấn công nghệ, ưu tiên lựa chọn có tài liệu và ví dụ đủ để AI làm đúng, rồi khả năng bảo trì, hiệu năng, giá trị học. Điều chỉnh theo ràng buộc thực tế và giải thích vì sao.

> “Nếu chỉ ghi đồ cho mượn trên một máy, chạy ba dịch vụ khiến bạn phải cài, khởi động và bảo trì cả ba. Lưu trực tiếp trên máy sẽ gọn hơn. Bạn muốn ưu tiên dùng được sớm hay học cách các dịch vụ phối hợp?”

Nếu người dùng hiểu và vẫn chọn cách phức tạp để học, lưu lý do, tôn trọng lựa chọn. Chỉ mở lại khi có dữ kiện mới hoặc người dùng yêu cầu.

## Khi thiếu bằng chứng

Mặc định **None**, dùng thông tin sẵn có. Không tự tìm web. Khi thật sự thiếu dữ kiện, đề xuất phạm vi, câu hỏi cần giải đáp, giá trị và mức tiêu hao tương đối. **Quick** khảo sát ngắn, ít tốn nhất trong các mức tra cứu. **Standard** so sánh vài giải pháp tiêu biểu. **Deep** đi sâu thêm mã nguồn, quy trình hoặc giấy phép và tốn nhiều hơn.

Chờ được phép trước khi nghiên cứu chủ động hoặc tăng mức. Dùng lại nguồn phù hợp, dừng khi đủ để quyết định. Dẫn nguồn đã đọc ngay cạnh dữ kiện. Phân biệt nhận định của mình và giả thuyết chưa kiểm. Nếu bị từ chối hoặc thiếu quyền truy cập, nêu phần chưa biết và ảnh hưởng, tiếp tục phần không phụ thuộc.

## Draft để duyệt

Tổng hợp khi được yêu cầu, kể cả còn câu hỏi. Khi đã đủ thông tin, đề nghị chốt. Dùng các mục dưới đây theo độ sâu cần thiết.

- **Mục tiêu và người dùng** — vấn đề, kết quả mong muốn.
- **Phạm vi** — chức năng đã chốt, giới hạn, phần loại hoặc hoãn. Chỉ đưa lựa chọn đã xác nhận vào phạm vi cam kết.
- **Quyết định và lý do** — ghi ai đề xuất, ai chốt và đánh đổi quan trọng. Dùng mã DEC khi cần tham chiếu.
- **Giả định và điều chưa rõ** — phân loại theo ảnh hưởng. Chỉ thêm luồng, công nghệ, kiến trúc hay rủi ro khi giúp đưa ra quyết định.

Trong Draft và bàn giao, gắn nhãn dưới đây cho từng lựa chọn. Có thể nhóm các lựa chọn cùng nhãn trên một dòng. Chỉ dùng nhãn có dữ liệu.

| Trạng thái | Ví dụ ghi trong Draft |
|---|---|
| CONFIRMED | Người dùng chốt lưu trên máy để dùng ngoại tuyến |
| PROPOSED | AI gợi ý lọc theo màu, chưa được duyệt |
| PENDING | Cần người dùng quyết định định dạng xuất |
| REJECTED | Người dùng loại đăng nhập |
| DEFERRED | Đồng bộ để sau phiên bản này |

Trước khi trình, đối chiếu với lời người dùng. Giữ cả lý do và các phần đã loại để chúng không quay lại ở Spec. Bỏ mục rỗng, ghi trạng thái chờ duyệt và nêu đúng điểm còn chặn.
