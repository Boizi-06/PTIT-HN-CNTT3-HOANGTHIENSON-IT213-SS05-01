# BÀI 1: Phân tích & Lựa chọn - Thiết kế mô tả Tool (Metadata Description) tối ưu (Mức độ Khá)

## Đề bài & Các phương án thiết kế

**Bối cảnh nghiệp vụ:** Để trợ lý AI đặt phòng AI Booking Agent có thể tự động tra cứu trạng thái phòng trống (`getRoomAvailability`) và tính toán tổng chi phí đặt phòng (`calculateTotalPrice`), đội ngũ phát triển cần cấu hình siêu dữ liệu mô tả (Metadata Description) cho các công cụ này trong Spring AI. Nếu các mô tả quá sơ sài hoặc trùng lặp ý nghĩa, mô hình AI sẽ bị nhầm lẫn giữa hai công cụ, dẫn đến việc gọi sai hàm hoặc truyền thiếu các tham số bắt buộc.

---

## Bài Làm

### Phương án lựa chọn:
**Phương án B**

---

### Phân tích phương án chọn:

**1. Cơ chế hoạt động của Function Calling trong Spring AI:**
Trong kiến trúc Spring AI, khi đăng ký công cụ (Tool/Function) thông qua annotation `@Bean` + `@Description` hoặc `@Tool(description = "...")`, các siêu dữ liệu mô tả này (Metadata Description) cùng với JSON Schema được suy luận từ tham số đầu vào sẽ được đóng gói thành định dạng chuẩn OpenAPI/JSON Schema (tương thích với OpenAI Function Calling Protocol) để gửi kèm trong `System Prompt` / `Tools Specification` tới LLM. Mô hình LLM hoàn toàn không có quyền truy cập vào mã nguồn Java hay CSDL phía backend, mà **chỉ phụ thuộc hoàn toàn vào văn bản mô tả này** để:
- **Nhận diện ý định (Intent Recognition):** Xác định khi nào người dùng cần tra cứu phòng trống và khi nào cần tính tổng chi phí.
- **Quyết định chọn Tool (Tool Selection):** Đảm bảo chọn đúng hàm và tránh nhầm lẫn giữa các hàm có liên quan đến giá phòng.
- **Trích xuất tham số (Argument Extraction):** Chuyển đổi ngôn ngữ tự nhiên thành đúng các kiểu dữ liệu và định dạng mà hàm Java yêu cầu.

**2. Các ưu điểm kỹ thuật vượt trội của Phương án B:**
- **Định dạng & Ràng buộc tham số rõ ràng (Format & Constraint Explicitly):** 
  - Đưa ra định dạng chuẩn bắt buộc `yyyy-MM-dd` cho `checkInDate` và `checkOutDate`. Điều này giúp LLM chủ động parse các cụm từ thời gian tự nhiên (như "ngày mai", "cuối tuần này") thành chuỗi ngày đúng format trước khi binding vào POJO `RoomCheckRequest`.
  - Cung cấp các ví dụ thực tế cho `roomType` (`Deluxe`, `Standard`) giúp LLM dễ matching các từ khóa người dùng nhập vào.
  - Thiết lập điều kiện ràng buộc `numberOfDays > 0` giúp tránh việc LLM truyền tham số không hợp lệ (số ngày <= 0).
- **Phân định rõ ràng mục đích nghiệp vụ (Business Intent Isolation):** 
  - `getRoomAvailability`: Tập trung vào kiểm tra phòng trống và trả về **đơn giá mỗi đêm**.
  - `calculateTotalPrice`: Tập trung vào **tổng chi phí lưu trú**.
  - Sự tách biệt khái niệm "đơn giá theo đêm" vs "tổng chi phí" giúp LLM phân biệt chính xác giai đoạn tra cứu thông tin ban đầu và giai đoạn tính toán tổng tiền.
- **Xác định điều kiện & Thứ tự thực thi (Execution Workflow / Preconditions):**
  - Mô tả của `calculateTotalPrice` quy định rõ: *"Công cụ này chỉ được gọi sau khi đã xác định được loại phòng (roomType) và tổng số ngày lưu trú thực tế..."*. 
  - Điều này hoạt động như một **Chỉ dẫn luồng suy luận (Chain of Thought Guidance)**, ngăn LLM gọi hàm tính toán tổng tiền quá sớm khi chưa có thông tin đầu vào chính xác từ bước kiểm tra phòng.

---

### Phân tích các phương án loại trừ:

#### **1. Phân tích rủi ro của Phương án A (Mô tả tối giản):**
- **Rủi ro mơ hồ ý nghĩa (Semantic Ambiguity):** Hai mô tả *"Check phòng trống khách sạn"* và *"Tính toán giá tiền phòng"* quá ngắn và chung chung. Khi người dùng đưa ra câu hỏi mang tính tổng hợp như *"Tôi muốn đặt phòng Deluxe 3 đêm từ ngày mai thì tổng hết bao nhiêu tiền?"*, LLM dễ bị nhầm lẫn giữa việc tra cứu phòng còn hay không với việc tính tiền phòng, dẫn đến gọi sai thứ tự hoặc bỏ qua bước tra cứu trạng thái phòng trống.
- **Nguy cơ sai lệch định dạng tham số (Parameter Format Hallucination):** Do không có định dạng ngày chuẩn (`yyyy-MM-dd`), LLM có thể trích xuất tham số dạng chuỗi tự do (như `20/10/2026`, `2026.10.20`, hoặc `Hôm nay`), dẫn đến lỗi ném ngoại lệ `DateTimeParseException` hoặc `IllegalArgumentException` khi Spring AI binding dữ liệu vào Java Class.
- **Rủi ro thiếu tham số bắt buộc (Missing Required Arguments):** Không có hướng dẫn cụ thể về tham số, LLM có thể truyền giá trị mặc định sai (như `numberOfDays = 0`) gây ra kết quả tính toán sai lệch.

#### **2. Phân tích rủi ro của Phương án C (Mô tả kỹ thuật nội bộ):**
- **Nhiễu thông tin ngữ cảnh (Context Noise & Irrelevant Information):** Các chi tiết triển khai nội bộ như *"phương thức getRoomAvailability từ class BookingService"*, *"bảng room_status trong MySQL DB qua JPA"*, *"trả về kiểu double đại diện cho tích..."* hoàn toàn không mang giá trị ngữ cảnh đối với LLM. Mô hình AI suy luận dựa trên ngữ nghĩa của người dùng và mục đích nghiệp vụ (Business Domain), chứ không trực tiếp tương tác với mã Java hay CSDL MySQL.
- **Lãng phí Context Window & Tăng chi phí API Token:** Việc đưa các mô tả kỹ thuật không cần thiết vào Tool Description khiến dung lượng Prompt bị phình to, lãng phí cửa sổ ngữ cảnh (Context Window) và làm tăng chi phí Token khi gọi các mô hình LLM lớn.
- **Thất bại trong việc hướng dẫn trích xuất tham số:** Phương án C giải thích hàm xử lý code như thế nào, nhưng lại hoàn toàn bỏ qua việc hướng dẫn LLM cách trích xuất, chuẩn hóa tham số đầu vào từ câu thoại tự nhiên của người dùng.
