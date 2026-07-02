# BÀI LÀM: PHÂN TÍCH & LỰA CHỌN PROMPT TỐI ƯU HÓA MÃ NGUỒN

## 1. Đáp án lựa chọn

**Phương án tối ưu nhất là: Phương án B**

---

## 2. Phân tích chi tiết lý do lựa chọn Phương án B

Phương án B là một prompt hoàn hảo vì nó đáp ứng đầy đủ và xuất sắc cấu trúc **5 thành phần cốt lõi của một prompt chuyên nghiệp**:

###  1. Vai trò (Role)

* **Thể hiện trong prompt:** *"Hãy đóng vai trò là một Java Senior Developer."*
* **Lý do tối ưu:** Việc định hình vai trò giúp AI "kích hoạt" vùng kiến thức chuyên sâu về lập trình, định hướng tư duy theo tiêu chuẩn của một lập trình viên cao cấp (chú trọng Clean Code, hiệu năng, và khả năng bảo trì).

###  2. Mục tiêu (Objective/Task)

* **Thể hiện trong prompt:** *"Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."*
* **Lý do tối ưu:** Mục tiêu cực kỳ cụ thể. Thay vì nói chung chung, prompt chỉ đích danh kỹ thuật cần áp dụng là **Guard Clauses (return sớm)** để giải quyết triệt để vấn đề "nested if-else" (mũi tên mã nguồn).

###  3. Ngữ cảnh (Context)

* **Thể hiện trong prompt:** Đi kèm đoạn code gốc của class `DiscountService` đang gặp vấn đề rẽ nhánh phức tạp từ dự án cũ.
* **Lý do tối ưu:** Cung cấp đầy đủ nguyên liệu đầu vào để AI hiểu được hiện trạng hệ thống và logic nghiệp vụ cần xử lý.

###  4. Ràng buộc (Constraints)

* **Thể hiện trong prompt:** *"Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11."*
* **Lý do tối ưu:** Đây là phần quan trọng nhất trong việc refactor. Ràng buộc này đảm bảo AI không tự ý sáng tạo ra logic mới làm sai lệch bài toán kinh doanh, không làm vỡ các hàm đang gọi đến lớp này (`signature` của hàm giữ nguyên), và giới hạn phiên bản công nghệ (Java 11) để tránh sử dụng các cú pháp quá mới hoặc quá cũ.

###  5. Định dạng đầu ra (Output Format)

* **Thể hiện trong prompt:** *"Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."*
* **Lý do tối ưu:** Giúp người dùng nhận ngay kết quả có thể copy-paste được (khối mã nguồn hoàn chỉnh) và dễ dàng thấu hiểu tư duy của AI thông qua phần giải thích bằng ngôn ngữ bản địa.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

###  Phương án A: *"Tái cấu trúc code Java trên để nó đẹp hơn."*

* **Nhược điểm lớn nhất:** Quá mơ hồ và thiếu thông tin.
* **Nguy cơ:** * Từ "đẹp hơn" mang tính cảm tính. AI có thể hiểu nhầm là chỉ cần căn lề (reformat), đổi tên biến, hoặc thậm chí chuyển sang dùng toán tử ba ngôi (`? :`) lồng nhau – điều này còn làm code trở nên tồi tệ và khó đọc hơn.
* Thiếu hoàn toàn các thành phần: Vai trò, Ràng buộc, Định dạng đầu ra. AI có thể trả về một đoạn code chắp vá hoặc đổi luôn logic nghiệp vụ của bạn.



###  Phương án C: *"Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."*

* **Nhược điểm lớn nhất:** Sai lệch về mặt tư duy kiến trúc và công nghệ (Dùng sai công cụ).
* **Nguy cơ lỗi logic & kỹ thuật:**
* **Sai bản chất của Stream API:** Java Stream API được thiết kế để xử lý các tập hợp dữ liệu (Collection/Array) theo phong cách functional programming. Trong khi đó, bài toán này là logic rẽ nhánh cho **một đối tượng đơn lẻ** (dựa trên `type`, `amount`, `isHoliday`). Việc cố đấm ăn xôi ép Stream API vào đây (như tạo `List.of()` ảo rồi filter) sẽ khiến code cực kỳ cồng kềnh, tối nghĩa, giảm hiệu năng và vi phạm nghiêm trọng nguyên tắc Clean Code.
* **Lệch đề bài:** Yêu cầu ban đầu của bạn là chuyển sang *Guard Clauses*, nhưng prompt C lại ép AI dùng *Stream API*.
* **Thiếu ràng buộc:** Không yêu cầu giữ nguyên nghiệp vụ, dễ dẫn đến việc AI viết ngắn gọn nhưng làm mất đi các trường hợp (edge cases) của hàm gốc (ví dụ: trường hợp `amount <= 500` ở nhánh `else`).