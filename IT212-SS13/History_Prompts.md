Prompt 1 (Khởi tạo): "Bạn là một IT Consultant & System Analyst. Hãy đóng vai trò là cộng sự thiết kế hệ thống cho tôi. Chúng ta sẽ cùng xây dựng tài liệu Đặc tả Yêu cầu Phần mềm (SRS) cho hệ thống 'Quản lý Giao nhận & Logistics (Delivery Tracking)'. Hệ thống phải có ít nhất 3 Actors (Sender, Driver, Dispatcher) và 3 phân hệ cốt lõi. Hãy bắt đầu bằng việc viết Mục 1: Tổng quan dự án (Project Overview) bao gồm Mục tiêu, Đối tượng người dùng và Phạm vi hệ thống (Scope). Viết chuyên nghiệp, không kèm lời thoại xã giao của AI."

Prompt 2 (Bổ sung Actor nghiệp vụ): "Hệ thống Logistics không thể thiếu người nhận. Hãy bổ sung thêm Actor thứ 4 là Người nhận (Receiver) vào phạm vi hệ thống và định nghĩa rõ vai trò của họ trong quy trình chặng cuối (Last-mile delivery)."

Prompt 3 (Xây dựng User Stories ban đầu): "Dựa trên 4 Actors (Sender, Driver, Dispatcher, Receiver), hãy viết Danh sách chức năng chi tiết và User Stories cho từng Actor theo định dạng chuẩn: 'Là một... Tôi muốn... Để...'. Trình bày dưới dạng bảng bao gồm cả Tiêu chí chấp nhận (Acceptance Criteria)."

Prompt 4 (Làm sâu sắc nghiệp vụ thất bại/tài chính): "Nghiệp vụ hiện tại đang thiếu các trường hợp ngoại lệ. Hãy bổ sung thêm các User Stories cho quy trình: Hủy đơn hàng, Hoàn tiền (Refund), Đổi trả hàng, Giao hàng thu hộ (COD), và Khiếu nại/Đánh giá Driver."

Prompt 5 (Thiết kế sơ đồ Use Case tổng quát): "Hãy thiết kế Sơ đồ Use Case của hệ thống bằng mã Mermaid (flowchart TD). Hãy phân chia rõ các phân hệ và thể hiện các hành động cơ bản của 4 Actors."

Prompt 6 (Chỉnh sửa nâng cao sơ đồ Use Case): "Sơ đồ Use Case đang quá sơ sài. Hãy bổ sung các Use Case bắt buộc gồm: Đăng nhập/Đăng ký (Login/Register) cho tất cả user, Hủy đơn (Cancel Order), Xem lịch sử (View History) cho Sender; Cập nhật GPS (Update GPS), Tải minh chứng giao hàng (Upload Proof of Delivery) cho Driver; Quản lý xe/tài xế (Manage Drivers) và Xem báo cáo doanh thu (View Reports) cho Dispatcher. Thể hiện rõ mối quan hệ <<include>> và <<extend>>."

Prompt 7 (Khởi tạo ERD sơ khai): "Hãy thiết kế sơ đồ Cơ sở dữ liệu ERD bằng mã Mermaid (erDiagram) gồm các bảng cơ bản: Users, Orders, Drivers, Shipments, Payments."

Prompt 8 (Sửa lỗi logic ERD - Chuẩn hóa Driver & User): "Phát hiện lỗi logic: Thực thể Drivers không thể đứng độc lập vì tài xế cũng là một User hệ thống. Hãy sửa lại sơ đồ ERD sao cho bảng Users liên kết 1-1 với bảng Drivers (Tách Driver thành một profile riêng liên kết qua user_id). Bổ sung bảng Vehicles để quản lý phương tiện của tài xế."

Prompt 9 (Sửa lỗi logic ERD - Bổ sung Receiver & Địa chỉ): "Bảng Orders đang thiếu thông tin người nhận và vị trí. Hãy thêm trường receiver_id (liên kết với bảng Users), pickup_address, delivery_address, weight, delivery_fee, created_at, updated_at vào bảng Orders."

Prompt 10 (Sửa lỗi logic ERD - Tối ưu phân hệ Tracking real-time): "Không nên lưu tọa độ GPS real-time trực tiếp vào bảng Shipments vì nó sẽ làm phình to bảng giao dịch. Hãy tách riêng thành một bảng mới tên là Shipment_Tracking để lưu lịch sử di chuyển, gồm các trường: tracking_id, shipment_id, latitude, longitude, timestamp."

Prompt 11 (Hoàn thiện thực thể Tài chính trong ERD): "Hãy cập nhật bảng Payments để phục vụ các bài toán tài chính thực tế, bổ sung các trường: transaction_code, amount, paid_at, refund_status."

Prompt 12 (Xuất toàn bộ mã ERD hoàn chỉnh): "Bây giờ, hãy tổng hợp tất cả các chỉnh sửa trên và xuất lại cho tôi toàn bộ mã nguồn Mermaid ERD hoàn chỉnh và chuẩn xác nhất."

Prompt 13 (Xây dựng Yêu cầu phi chức năng): "Hãy viết Mục 5: Yêu cầu phi chức năng (Non-functional Requirements). Tập trung vào hiệu năng hệ thống khi phải nhận dữ liệu GPS từ 10.000 tài xế cùng lúc, bảo mật dữ liệu khách hàng (AES-256) và tính sẵn sàng cao."

Prompt 14 (Kiểm tra lỗi văn phong và format hình ảnh): "Rà soát lại toàn bộ tài liệu. Loại bỏ hoàn toàn các câu thoại thừa của AI (ví dụ: 'Dưới đây là...'). Đảm bảo không bị mất các ký tự số hoặc đơn vị đo lường (như giây, mét, %). Chuẩn hóa tiêu đề."

Prompt 15 (Tổng hợp SRS hoàn chỉnh): "Hãy xuất bản tài liệu Đặc tả Yêu cầu Phần mềm (SRS) hoàn chỉnh cuối cùng từ Mục 1 đến Mục 5 theo đúng các nội dung chúng ta đã lặp và tối ưu ở trên."