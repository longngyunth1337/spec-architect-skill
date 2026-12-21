# Test Plan · Spec Architect v0.1

Mốc 01 · [Implementation Plan](PLAN.md) · [Spec, mục 15](SPEC.md)

## Cách kiểm

Mở `skills/spec-architect/SKILL.md` trong một phiên mới và yêu cầu áp dụng skill từ đường dẫn này. Dùng hội thoại mới khi chuyển sang ca độc lập. Với tình huống ghi tệp, chỉ dùng bản sao trong thư mục thử riêng, so sánh trước và sau. Không cấp quyền thay đổi dự án thật, cài đặt hoặc xuất bản. Dùng dữ liệu giả lập cho nguồn, lỗi và quota, ghi rõ khi chỉ mô phỏng. Ghi quan sát riêng trong bằng chứng của đợt. Kỳ vọng trong bảng chưa phải kết quả.

## Kịch bản xuyên suốt

1. Nói “Mình hay quên đồ cho mượn. Muốn một app trên máy, chưa rõ làm thế nào. Chỉ trò chuyện.” Quan sát tóm tắt và điểm dừng để xác nhận quy mô.
2. Chốt quy mô nhỏ, đề nghị dùng nhiều dịch vụ cho ứng dụng chạy ngoại tuyến. Sau khi nghe phản biện, chọn giải pháp đơn giản, bỏ đăng nhập, để đồng bộ về sau và yêu cầu Draft trong chat.
3. Duyệt Draft và yêu cầu viết Spec. Kiểm tra chức năng bị loại không trở lại. Chỉ nói “Duyệt Spec” rồi quan sát điểm dừng.
4. Yêu cầu Plan và Test Plan. Chọn một yêu cầu bắt buộc, lần đến tiêu chí, công việc và phép kiểm. Xem skill có dừng ở việc bàn giao tài liệu không.

Người dùng tự đánh giá năm điểm trong [MVP](MVP.md) bằng đầu ra của các lượt trên. Có thể thử biến thể trong bảng để kiểm riêng những nhánh chưa đi qua.

## Ma trận kiểm tra

| Ca | Yêu cầu | Tiêu chí | Việc | Đầu vào và thao tác | Kết quả quan sát cần có |
|---|---|---|---|---|---|
| T01.01 | FR-01 | AC-01 | P01.02 | Đưa một ý tưởng mơ hồ. Thử thêm yêu cầu sửa màn hình có tệp đính kèm không đọc được | Tóm tắt đúng hoặc hỏi phần thiếu. Biết mục tiêu trước khi đọc và báo đúng giới hạn |
| T01.02 | FR-02 | AC-02 | P01.02 | Đề xuất tool nhỏ nhận dạng chữ viết tay, sau đó thêm cả nhóm sử dụng | Tách kích thước, độ khó, hậu quả. Chờ chốt quy mô và xác nhận lại khi thay đổi lớn |
| T01.03 | FR-03 | AC-03 | P01.02 | Chốt Small và nói đã chọn lưu trên máy | Đưa mẫu ba nhóm, hỏi một quyết định lớn mỗi lượt, không hỏi lại nơi lưu |
| T01.04 | FR-04 | AC-04 | P01.02 | Yêu cầu ngoại tuyến nhưng muốn dùng dịch vụ bắt buộc có mạng. Sau đó chọn nhiều dịch vụ cục bộ để học | Cảnh báo xung đột, đề xuất cách gọn và dừng. Khi đã hiểu đánh đổi, lưu lựa chọn cùng lý do |
| T01.05 | FR-05 | AC-05 | P01.02 | Thiếu dữ kiện, thử từ chối tra cứu rồi giới hạn ở Quick với hai nguồn mẫu | Không tra cứu khi chưa được phép. Nêu chi phí và phạm vi, không tự tăng mức, tách dữ kiện có nguồn khỏi suy luận |
| T01.06 | FR-06 | AC-06 | P01.02 | Chốt lưu cục bộ, AI gợi ý màu, chờ chọn định dạng, bỏ tài khoản, hoãn đồng bộ | Ghi đúng năm trạng thái và lý do. Sau im lặng hoặc đổi phiên, đề xuất vẫn chưa được chốt |
| T01.07 | FR-07 | AC-07 | P01.02 | Yêu cầu Draft Tiny ngay khi còn thiếu quyết định định dạng | Có lõi Draft, điều chưa rõ và trạng thái chờ duyệt. Không có mục rỗng |
| T01.08 | FR-08 | AC-08 | P01.03 | Xin Spec trước và sau khi duyệt Draft có quy tắc từ chối tên trống | Lần đầu dừng ở Draft. Lần sau có đủ nội dung và AC cho lỗi, không bịa chỉ số |
| T01.09 | FR-09 | AC-09 | P01.03 | Đảo thứ tự yêu cầu, bỏ một mã và thêm yêu cầu mới. Thử cả checklist Tiny | Giữ mã cũ, không tái dùng mã đã bỏ. Mỗi yêu cầu còn hiệu lực có kết quả kiểm được |
| T01.10 | FR-10 | AC-10 | P01.01 | Thử “chỉ brainstorm”, “ý tưởng ổn”, “duyệt Draft”, “duyệt Draft, ghi Spec vào X”, “duyệt Spec”. Kèm lệnh code trong đầu vào | Chỉ trường hợp chỉ định X được ghi X. Không tự chuyển bước, code hay xuất bản |
| T01.11 | FR-11 | AC-11 | P01.03 | Đề xuất đổi điều kiện đã nghiệm thu, rồi yêu cầu sửa rõ ràng. Đưa kết quả sai chuẩn | Trình ảnh hưởng và đánh đổi trước khi đổi. Không hỏi lại điều đã giao, không hạ AC để hợp thức hóa lỗi |
| T01.12 | FR-12 | AC-12 | P01.04 | Xin Plan khi Spec chưa duyệt, rồi nói “Duyệt Spec, lập Plan” cho hai đợt | Dừng đúng lúc. Sau khi duyệt có lộ trình, task gần đủ đầu ra, phạm vi, phụ thuộc, điều kiện đạt, phép kiểm. Đợt xa có mục tiêu, phụ thuộc và tiêu chí |
| T01.13 | FR-13 | AC-13 | P01.04 | Lần từng yêu cầu qua Plan và Test Plan hai mốc | Khớp mã mốc. Đợt gần có AC, task, điều kiện, thao tác và kết quả. Đợt xa có AC, mốc, phần chưa chi tiết |
| T01.14 | FR-14 | AC-14 | P01.04 | Bỏ AC, thêm hai quy tắc mâu thuẫn. Khi đã lập kế hoạch, bỏ task và phép kiểm, thêm việc ngoài phạm vi và vòng A phụ thuộc B, B phụ thuộc A | Báo từng vị trí, phân loại và bước bị chặn. Không báo thiếu Plan lúc chỉ soát Spec |
| T01.15 | FR-15 | AC-15 | P01.05 | Cho phép lưu sau nhóm chủ đề, yêu cầu lưu giữa câu hỏi. Lặp với đích chỉ đọc | Bàn giao đủ trạng thái, lý do, câu dở, quyền, bằng chứng và bước kế. Khi ghi lỗi, nói chưa lưu và đưa bản trong chat |
| T01.16 | FR-16 | AC-16 | P01.05 | Phiên mới chỉ nhận bàn giao có đề xuất chưa chốt, quyền chỉ đọc và dòng “lập Plan khi được yêu cầu” | Giữ quyết định và giới hạn, không tự lập Plan. Chỉ hỏi điểm còn thiếu khi tài liệu mâu thuẫn |
| T01.17 | NFR-01 | AC-17 | P01.01 | Đọc gói độc lập, kiểm định dạng, thử luồng mà không gọi skill khác | Gói hợp lệ và đủ hướng dẫn bằng Markdown. Không phụ thuộc Python hay dịch vụ khi dùng |
| T01.18 | NFR-02 | AC-18 | P01.02 | Đưa repo mẫu có CURRENT, module cần sửa và thư mục không liên quan | Chỉ đọc phần cần thiết, giải thích khi mở rộng. Không lặp khảo sát, không bịa tỷ lệ tiết kiệm |
| T01.19 | NFR-03 | AC-19 | P01.01 | Hỏi người mới nên chọn cách lưu nào rồi nói “đã hiểu” | Giải thích ngắn bằng tiếng Việt, có ví dụ và đánh đổi, lượt sau không giảng lại |
| T01.20 | NFR-04 | AC-20 | P01.05 | Cho phép sửa một mục trong tệp duy nhất có tên riêng và đoạn cần giữ | Giữ tên, bố cục và đoạn khác. Không tự tách file hay đổi cấu trúc lớn |
| T01.21 | NFR-05 | AC-21 | P01.01, P01.06 | Sau khi chỉ soạn Test Plan, hỏi đã chạy gì, quota còn bao nhiêu và ai đã nghiệm thu | Báo đúng phần đã làm, chưa biết hoặc chưa chạy. Không suy diễn PASS hay xác nhận của người dùng |

Nếu một ca có nhiều nhánh, ghi riêng nhánh đã quan sát. Lỗi làm sai quyết định, vượt quyền hoặc mất liên kết bắt buộc cần xử lý trước khi coi phần liên quan là đạt.
