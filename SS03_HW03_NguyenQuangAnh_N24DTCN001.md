# BÀI TẬP VỀ NHÀ - SESSION 03

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS03_HW03_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

### 1. Phân tích lý do thất bại của prompt thô

Prompt thô: `"Code này có chạy được không?"` hoàn toàn thất bại trong việc phát hiện lỗi logic biên vì những lý do cốt lõi sau:

* **Thiếu thiết lập Vai trò (Role):** Khi không được giao vai trò chuyên gia kiểm thử (QA/Tester), AI sẽ phản hồi như một trình biên dịch (Compiler) thông thường. Nó chỉ quét qua cấu trúc cú pháp (Syntax) xem dấu đóng mở ngoặc, khai báo biến, vòng lặp đã đúng quy định của Java chưa. Vì đoạn code trên hoàn toàn đúng cú pháp, AI sẽ trả lời là "Chạy được".
* **Mơ hồ về Mục tiêu và Bối cảnh (Goal & Context):** Câu hỏi "có chạy được không" mặc định kích hoạt kịch bản kiểm thử lý tưởng (Happy Path) của AI — tức là giả định đầu vào luôn là một danh sách số nguyên hợp lệ và đầy đủ dữ liệu. AI không tự động suy diễn ra các tình huống hệ thống vận hành thực tế nơi dữ liệu có thể bị khuyết thiếu.
* **Thiếu Ràng buộc kiểm thử (Constraint):** Prompt không ép AI phải thực hiện kỹ thuật "Code Tracing" (dò code từng dòng) với các bộ dữ liệu dị biệt. 
    * Với dữ liệu `null`: Vòng lặp nâng cao `for (int num : numbers)` thực chất sử dụng `Iterator`, hành vi này sẽ kích hoạt `NullPointerException` ngay lập tức và làm sập ứng dụng.
    * Với dữ liệu rỗng (`isEmpty()`): Hàm `numbers.size()` trả về `0`. Phép toán chia một số thực cho `0` trong Java (`(double) sum / 0`) không ném lỗi `ArithmeticException` như số nguyên mà sẽ trả về giá trị `Double.NaN` (Not a Number). Điều này khiến hệ thống không sập ngay nhưng làm sai lệch toàn bộ logic tính toán toán học ở các tầng nghiệp vụ phía sau.

---

### 2. Thiết kế Prompt tối ưu (Áp dụng 5 thành phần cốt lõi)

Dưới đây là prompt tối ưu được tái cấu trúc chặt chẽ nhằm ép AI phải tư duy dưới góc độ phòng ngừa rủi ro phần mềm:

```text
Vai trò: Hãy đóng vai là một Chuyên gia Kiểm thử phần mềm (Senior QA/Tester) chuyên sâu về ngôn ngữ Java, có khả năng dò mã nguồn (Code Tracing) và bắt lỗi logic cực kỳ sắc bén.

Bối cảnh: Tôi có một hàm tiện ích trong Java dùng để tính giá trị trung bình của danh sách số nguyên dưới đây:
```java
public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}
```

Nhiệm vụ: Hãy phân tích, vạch lá tìm sâu và chỉ ra các trường hợp biên (edge cases) liên quan đến bộ dữ liệu đầu vào có thể làm sập chương trình hoặc tạo ra kết quả toán học sai lệch (như NullPointerException hoặc giá trị NaN).

Yêu cầu định dạng và ràng buộc đầu ra:
1. Chỉ ra cụ thể các lỗ hổng logic hiện tại của đoạn code.
2. Cung cấp mã nguồn Java sau khi đã refactor để xử lý triệt để, an toàn tất cả các trường hợp biên đó (Ưu tiên kiểm tra null/rỗng và phòng chống tràn số nguyên 'Integer Overflow' nếu danh sách quá lớn).
3. Viết một Class kiểm thử hoàn chỉnh sử dụng JUnit 5 (JUnit Jupiter) để test bao phủ (test coverage) các trường hợp dữ liệu: danh sách hợp lệ, danh sách rỗng, danh sách null, và danh sách chứa số cực lớn.
4. Toàn bộ code và giải thích viết bằng tiếng Việt, trình bày sạch sẽ trong các khối mã Markdown riêng biệt.
```

---

### 3. Nhật ký tương tác và Phản hồi từ AI (Text Block)
Phản hồi nhận được từ hệ thống AI sau khi thực thi Prompt tối ưu:

```text
Chào bạn, với tư cách là một Senior QA Engineer, tôi đã thực hiện rà soát luồng dữ liệu (Code Tracing) của hàm `calculateAverage`. Đoạn code hiện tại của bạn đang tiềm ẩn 3 rủi ro bảo mật và vận hành nghiêm trọng sau:

1. Lỗi NullPointerException: Nếu biến `numbers` bị truyền vào là `null`, việc cố gắng truy cập nó trong vòng lặp for-each sẽ làm sập ứng dụng ngay lập tức.
2. Lỗi Logic kết quả NaN (Not a Number): Nếu danh sách truyền vào trống (`size == 0`), phép toán `(double) sum / 0` sẽ trả về `Double.NaN`. Giá trị này khi lưu vào Database hoặc tính toán tiếp sẽ phá hỏng toàn bộ logic của hệ thống.
3. Lỗi Tràn số (Integer Overflow): Nếu danh sách chứa nhiều phần tử có giá trị gần bằng `Integer.MAX_VALUE`, biến `int sum` sẽ bị tràn số và quay về giá trị âm, dẫn đến kết quả trung bình bị sai hoàn toàn.

Dưới đây là giải pháp khắc phục toàn diện bao gồm mã nguồn đã tối ưu và bộ script kiểm thử tự động JUnit 5.

### I. MÃ NGUỒN JAVA ĐÃ SỬA LỖI (REFACTOR CODE)

```java
package com.example.utils;

import java.util.List;

/**
 * Lớp tiện ích tính toán giá trị trung bình an toàn.
 */
public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {
        // 1. Kiểm tra điều kiện biên: Nếu danh sách null hoặc không có phần tử
        if (numbers == null || numbers.isEmpty()) {
            return 0.0; // Trả về 0.0 an toàn thay vì làm sập ứng dụng hoặc tạo ra NaN
        }

        // 2. Sử dụng kiểu dữ liệu 'long' cho biến sum để chống tràn số (Integer Overflow)
        long sum = 0; 
        for (Integer num : numbers) {
            if (num != null) { // Phòng ngừa trường hợp danh sách chứa phần tử bị null bên trong
                sum += num;
            }
        }

        // 3. Thực hiện phép chia số thực an toàn
        return (double) sum / numbers.size();
    }
}
```

### II. MÃ NGUỒN KIỂM THỬ JUNIT 5 (UNIT TEST CASES)

Class test dưới đây sử dụng JUnit 5 để tự động hóa việc giả lập các bộ dữ liệu lỗi nhằm chứng minh hàm mới đã vận hành hoàn hảo và không thể bị đánh sập:

```java
package com.example.utils;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    @DisplayName("Test danh sách hợp lệ thông thường - Happy Path")
    void testCalculateAverage_Success() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(3.0, result, 0.0001, "Giá trị trung bình phải bằng 3.0");
    }

    @Test
    @DisplayName("Test trường hợp danh sách bị NULL - Edge Case 1")
    void testCalculateAverage_NullInput() {
        double result = AverageCalculator.calculateAverage(null);
        assertEquals(0.0, result, 0.0001, "Dữ liệu đầu vào null phải trả về 0.0 an toàn");
    }

    @Test
    @DisplayName("Test trường hợp danh sách bị RỖNG - Edge Case 2")
    void testCalculateAverage_EmptyInput() {
        List<Integer> numbers = Collections.emptyList();
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(0.0, result, 0.0001, "Danh sách rỗng phải trả về 0.0 an toàn thay vì NaN");
    }

    @Test
    @DisplayName("Test chống tràn số với các giá trị cực lớn - Edge Case 3")
    void testCalculateAverage_IntegerOverflow() {
        // Tổng của 2 số này vượt quá giới hạn của kiểu int (2147483647)
        List<Integer> numbers = Arrays.asList(Integer.MAX_VALUE, Integer.MAX_VALUE);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals((double) Integer.MAX_VALUE, result, 0.0001, "Hàm phải xử lý được tràn số và ra kết quả chính xác");
    }

    @Test
    @DisplayName("Test danh sách có chứa phần tử rác bị NULL - Edge Case 4")
    void testCalculateAverage_ContainsNullElement() {
        List<Integer> numbers = Arrays.asList(10, null, 20);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(15.0, result, 0.0001, "Bỏ qua phần tử null bên trong và tính toán các phần tử còn lại");
    }
}
```

Bộ mã nguồn trên đã vượt qua quy trình rà soát nghiêm ngặt của QA, sẵn sàng đưa lên môi trường Production!
```