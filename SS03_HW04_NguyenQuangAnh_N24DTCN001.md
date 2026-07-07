# BÀI TẬP VỀ NHÀ - SESSION 03

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS03_HW04_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

### 1. Đáp án lựa chọn
 **Phương án đúng quy trình nhất là: Phương án C**

---

### 2. Nhật ký tương tác và Phản hồi từ AI (Text Block)
Phản hồi nhận được từ hệ thống AI sau khi thực thi Prompt tối ưu:

```text
[PROMPT GỬI AI]
Tôi có một hàm Java kiểm tra số nguyên tố đang chạy với thuật toán duyệt tuyến tính từ 2 đến n-1, tốc độ rất chậm và độ phức tạp là O(n). Hãy tối ưu lại hàm này bằng cách thay đổi điều kiện vòng lặp chỉ duyệt từ 2 đến căn bậc hai của n (Math.sqrt(n)) để hạ độ phức tạp thuật toán xuống O(sqrt(n)), giúp hệ thống xử lý mượt mà các số nguyên tố lớn. Định dạng đầu ra là mã nguồn Java sạch kèm giải thích ngắn gọn bằng tiếng Việt.
```

```text
[AI PHẢN HỒI]
Chào bạn, dưới đây là mã nguồn Java kiểm tra số nguyên tố đã được tối ưu hóa hiệu năng theo đúng yêu cầu, giảm độ phức tạp từ O(n) xuống O(sqrt(n)):

public class PrimeChecker {
    public static boolean isPrime(int n) {
        if (n <= 1) return false;
        if (n == 2) return true;
        if (n % 2 == 0) return false; // Loại bỏ nhanh các số chẵn lớn hơn 2

        // Tối ưu: Chỉ duyệt đến căn bậc hai của n
        int boundary = (int) Math.sqrt(n);
        for (int i = 3; i <= boundary; i += 2) { // i += 2 để chỉ kiểm tra các số lẻ
            if (n % i == 0) {
                return false; // Tìm thấy ước số, không phải số nguyên tố
            }
        }
        return true; // Không tìm thấy ước số nào, là số nguyên tố
    }
}

Giải thích giải thuật tối ưu:
- Việc kiểm tra đến n-1 là dư thừa. Nếu n có một ước số lớn hơn căn bậc hai của n, thì chắc chắn nó phải có một ước số cặp tương ứng nhỏ hơn hoặc bằng căn bậc hai của n.
- Việc giới hạn vòng lặp đến Math.sqrt(n) kết hợp với bước nhảy i += 2 (bỏ qua số chẵn) giúp giảm số lượng phép toán một cách đáng kể, tối ưu hóa tuyệt đối tốc độ xử lý khi gặp các số lớn hàng tỷ.
```

---

### 3. Phân tích chi tiết tư duy kỹ thuật

#### Tại sao Phương án C thể hiện đúng tư duy Iterative Prompting?
Phương án C tuân thủ chặt chẽ bản chất của quy trình **Iterative Prompting** (Hội thoại lặp tinh chỉnh) thông qua các bước tiến tiến trình rõ ràng:
* **Đánh giá & Nhận diện (Evaluate & Identify):** Người dùng rà soát mã nguồn ở lượt tương tác trước, phát hiện ra lỗi phi chức năng (hiệu năng kém, độ phức tạp $O(n)$) khi chạy các bộ số lớn.
* **Tinh chỉnh chỉ dẫn (Refine Chỉ dẫn):** Thay vì bỏ cuộc, người dùng trực tiếp đưa ra giải pháp kỹ thuật cụ thể (thay bằng `Math.sqrt(n)`, hạ độ phức tạp xuống $O(\sqrt{n})$) để ép AI tái cấu trúc lại đoạn mã theo đúng mục tiêu nghiệp vụ.
* **Kế thừa ngữ cảnh (Context Retention):** Việc giữ nguyên phiên chat cũ giúp LLM tận dụng bộ nhớ ngắn hạn về cấu trúc code đã sinh trước đó, không bắt người dùng phải giải thích lại từ đầu, từ đó tối ưu hóa thời gian tương tác.

#### Tại sao Phương án A và B không mang lại hiệu quả?
* **Phương án A (Tự viết tay):** Đi ngược lại tư duy làm chủ công nghệ và tối ưu năng suất bằng AI. Việc từ bỏ quá sớm khi AI chưa ra kết quả tốt ở lần đầu (vốn do prompt ban đầu quá sơ sài) khiến lập trình viên mất đi kỹ năng điều khiển và cộng tác với các mô hình ngôn ngữ lớn.
* **Phương án B (Mở chat mới và VIẾT HOA):** LLM hoạt động dựa trên phân tích ngữ nghĩa (Semantics) chứ không thay đổi tư duy dựa trên việc viết hoa chữ. Việc mở một phiên chat mới làm mất hoàn toàn ngữ cảnh (Context) trước đó, buộc AI phải đoán mò lại từ đầu và dễ dàng lặp lại sai lầm cũ.
```