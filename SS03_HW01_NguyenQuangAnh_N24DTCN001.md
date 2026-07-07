# BÀI TẬP VỀ NHÀ - SESSION 03

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS03_HW01_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

### 1. Đáp án lựa chọn
 **Phương án tối ưu nhất là: Phương án B**

---

### 2. Phân tích chi tiết tính tối ưu của Phương án B
Phương án B là prompt duy nhất áp dụng đầy đủ, chặt chẽ cấu trúc **5 thành phần cốt lõi (Role - Goal - Context - Constraint - Format)**. Sự hiện diện của từng thành phần mang lại những giá trị cụ thể sau:

* **Role (Vai trò):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."*
    * *Vai trò:* Giúp định hướng AI kích hoạt đúng vùng kiến thức chuyên sâu về tư duy lập trình cấu trúc, thiết kế hướng đối tượng (OOP), tuân thủ các clean code convention trong hệ sinh thái Java.
* **Goal (Mục tiêu):** *"viết class UserService xử lý đăng ký tài khoản (registerUser)."*
    * *Vai trò:* Định vị chính xác nhiệm vụ trọng tâm cần hoàn thành, xác định đúng tên Class và tên Method nghiệp vụ giúp khớp với thiết kế hệ thống có sẵn của lập trình viên.
* **Context (Bối cảnh):** *"Dự án sử dụng Spring Boot 3.x và Java 17."*
    * *Vai trò:* Đây là thông tin cực kỳ quan trọng. Java 17 và Spring Boot 3.x có nhiều điểm khác biệt lớn so với các phiên bản cũ (như việc chuyển đổi package từ `javax.*` sang `jakarta.*`, cách cấu hình Spring Security). Bối cảnh này giúp AI sử dụng đúng thư viện và cú pháp hiện đại, tránh sinh ra code lỗi thời.
* **Constraint (Ràng buộc):** *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."*
    * *Vai trò:* Kiểm soát chặt chẽ luồng nghiệp vụ. Ràng buộc này ép AI phải gọi chính xác tên hàm `existsByEmail`, sử dụng đúng lớp ngoại lệ tùy chỉnh `DuplicateEmailException` và tích hợp cơ chế bảo mật thông qua `PasswordEncoder` của Spring Security thay vì tự viết các hàm mã hóa thô sơ.
* **Format (Định dạng đầu ra):** *"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."*
    * *Vai trò:* Đảm bảo đầu ra hiển thị đẹp mắt trong khối mã Markdown (code block), đồng thời có phần giải thích logic bằng ngôn ngữ yêu cầu (tiếng Việt), giúp người đọc dễ dàng rà soát và kiểm tra.

---

### 3. Phân tích tại sao các phương án còn lại chưa đạt chuẩn

#### Phương án A:
> *"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."*

* **Các thành phần bị thiếu:**
    * **Missing Role:** Không thiết lập vai trò cho AI.
    * **Missing Context:** Không hề đề cập đến phiên bản Java 17 và Spring Boot 3.x.
    * **Vague Constraint & Format:** Ràng buộc lỏng lẻo, định dạng đầu ra không rõ ràng.
* **Hệ quả đối với phản hồi của AI:**
    * Do thiếu **Context**, AI rất dễ sinh code chạy trên Java 8 và Spring Boot 2.x cũ kỹ (sử dụng thư viện `javax.persistence.*` đã bị khai tử ở Spring Boot 3.x).
    * Do **Constraint** quá mơ hồ, AI sẽ tự chế ra các tên hàm kiểm tra email (ví dụ: `findByEmail` thay vì `existsByEmail`) và tự ném ra các ngoại lệ chung chung như `RuntimeException` hoặc `IllegalArgumentException` thay vì `DuplicateEmailException` theo đúng nghiệp vụ hệ thống yêu cầu. Bạn sẽ phải tốn công sửa tay lại rất nhiều.

#### Phương án C:
> *"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."*

* **Các thành phần bị thiếu:**
    * **Missing Role:** Không thiết lập vai trò chuyên gia.
    * **Incomplete Context:** Chỉ nói chung chung là "dự án Spring Boot", thiếu hoàn toàn thông tin phiên bản (Java 17, Spring Boot 3.x).
    * **Incomplete Constraint:** Quên không đưa điều kiện mã hóa mật khẩu bằng `PasswordEncoder`, thiếu tên hàm `existsByEmail()`.
    * **Incomplete Format:** Chỉ yêu cầu định dạng là "code Java" nhưng thiếu yêu cầu chú thích chi tiết bằng tiếng Việt ở từng bước logic.
* **Hệ quả đối với phản hồi của AI:**
    * AI sẽ sinh mã nguồn thiếu đi tính năng bảo mật cực kỳ quan trọng là **mã hóa mật khẩu**. Mật khẩu người dùng sẽ bị lưu dưới dạng text thô (Plain text) vào DB — một lỗi bảo mật nghiêm trọng trong thực tế.
    * Code sinh ra sẽ không có comment giải thích bằng tiếng Việt, gây khó khăn cho việc đọc hiểu, nghiệm thu hoặc chấm điểm cấu trúc logic.