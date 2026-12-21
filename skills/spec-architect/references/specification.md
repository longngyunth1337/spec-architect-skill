# Đặc tả và kiểm soát thay đổi

Để viết Spec mới, kiểm tra Draft nào đã được duyệt và người dùng đã giao bước viết Spec chưa. Nếu thiếu, dừng ở phần cần xác nhận. Khi soát hoặc sửa Spec đã có, lấy chính phiên bản đã chốt làm chuẩn. Giữ phạm vi hẹp hơn nếu người dùng đã chốt MVP riêng.

## Từ Draft đến Spec

1. Đối chiếu từng quyết định. Giữ phần đã chốt, đưa điều đã loại hoặc hoãn vào ngoài phạm vi. Đề xuất chưa duyệt vẫn là đề xuất. Không biến giả định hoặc ví dụ thành cam kết.
2. Tách **vấn đề và đối tượng**, **mục tiêu và dấu hiệu thành công**, **ngoài phạm vi**, **giả định**, **luồng chính**, **yêu cầu**, **tiêu chí nghiệm thu** và **điểm chưa rõ**. Gộp thành đoạn ngắn nếu đủ. Bỏ phần không liên quan.
3. Với mỗi luồng, tìm trường hợp bình thường, dữ liệu biên, lỗi hoặc quyền bị thiếu có thể làm đổi kết quả. Chỉ nêu giao diện, API, lưu dữ liệu, quyền, hiệu năng, tương thích và rủi ro có căn cứ. Hỏi nếu còn thiếu điều kiện bắt buộc. Không tự đặt ngưỡng thời gian hoặc chỉ số thành công.
4. Viết từng yêu cầu theo người thực hiện, hành động, đối tượng và kết quả. Tách hành vi (FR) khỏi ràng buộc chất lượng (NFR). Mỗi FR và NFR có ít nhất một tiêu chí nghiệm thu (AC) mà người khác có thể kiểm bằng đọc tài liệu, thao tác hoặc thử nghiệm. Nêu điều kiện ban đầu, hành động và dấu hiệu quan sát. Khi cần truy xuất, liên kết tới quyết định (DEC) tương ứng.

Ví dụ cho một dự án đã chốt chức năng ghi đồ cho mượn và quy tắc tên bắt buộc.

| Yêu cầu | Tiêu chí nghiệm thu |
|---|---|
| FR-01 · Người dùng ghi một món đồ và tên người mượn | AC-01 · Từ danh sách rỗng, lưu “Sách” cho “An”. Danh sách hiện đúng một dòng “Sách — An”. |
| FR-02 · Từ chối tên người mượn để trống | AC-02 · Khi đã nhập “Sách” nhưng tên trống, bấm lưu sẽ hiện nhắc nhập tên và số dòng vẫn như cũ. |

Dự án Tiny có thể dùng checklist ghép yêu cầu và cách kiểm trên một dòng. Giữ mọi mã đã cấp khi đổi thứ tự. Khi bỏ yêu cầu, ghi mã cũ và lý do ở phần ngoài phạm vi, không cấp lại mã đó cho nghĩa khác.

## Khi soát hoặc sửa

- Đối chiếu luồng với phạm vi. Tìm yêu cầu thiếu AC, AC mơ hồ, quy tắc xung đột, chức năng tự thêm và phần bị loại quay lại. Nêu vị trí, hệ quả và cách xử lý. Ở bước Spec, không coi việc chưa lập Plan hoặc Test Plan là lỗi.
- Với thay đổi đã chốt trước đây, giữ chuẩn hiện hành trong khi phân tích. Dùng một dòng cho mỗi điểm ảnh hưởng theo mẫu **đổi gì → đánh đổi → FR/NFR và AC → task và phép kiểm → kết quả đã nghiệm thu cần xem lại**. Nếu chưa có phần tương ứng, ghi rõ. Không tự sửa tệp ngoài phạm vi.
- Trình thay đổi và xin xác nhận trước khi thay chuẩn. Nếu người dùng đã giao thay đổi rõ ràng, dùng luôn xác nhận đó và báo phần bị ảnh hưởng. Khi kết quả thực tế sai AC, giữ chuẩn và báo sai lệch. Không hạ AC để biến lỗi thành đạt.
- Trình bản cần duyệt, chỉ rõ bước bị chặn nếu có. Dừng trước việc lập kế hoạch.
