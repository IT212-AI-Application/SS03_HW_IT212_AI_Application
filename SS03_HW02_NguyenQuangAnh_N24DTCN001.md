# BÀI TẬP VỀ NHÀ - SESSION 03

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS03_HW02_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

### 1. Nội dung Prompt sau khi tối ưu

Dưới đây là cấu trúc Prompt áp dụng kỹ thuật phối hợp 5 thành phần cốt lõi (Role - Goal - Context - Constraint - Format) giúp định hình tư duy của AI theo hướng sư phạm, trực quan hóa kiến thức phức tạp thành công cụ tự học hiệu quả:

```text
Vai trò: Hãy đóng vai là một Giảng viên Java giàu kinh nghiệm, có phương pháp giảng dạy trực quan, dễ hiểu cho lập trình viên thực tập.

Bối cảnh: Tôi đang tự học về cơ chế Garbage Collection (GC) trong Java nhưng tài liệu lý thuyết quá dài và khó nhớ. Dưới đây là đoạn văn bản gốc:
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."

Nhiệm vụ: Hãy giúp tôi tóm tắt, hệ thống hóa và trực quan hóa đoạn văn bản trên để phục vụ việc ghi nhớ lâu dài.

Yêu cầu định dạng và ràng buộc đầu ra:
1. Tạo một BẢNG SO SÁNH phân biệt rõ ràng giữa 2 vùng bộ nhớ: Young Generation và Old Generation dựa trên 4 tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, Tốc độ thực thi của GC.
2. Vẽ một SƠ ĐỒ ASCII đơn giản để mô phỏng một cách trực quan "vòng đời và đường đi" của một đối tượng từ lúc khai báo bằng từ khóa `new` cho tới khi bị tác động bởi các đợt GC hoặc thăng cấp lên Old Generation.
3. Giữ ngôn ngữ giải thích ngắn gọn, súc tích bằng tiếng Việt, tập trung vào bản chất kỹ thuật.
```

---

### 2. Nhật ký tương tác và Phản hồi từ AI (Text Block)
Phản hồi nhận được từ hệ thống AI sau khi thực thi Prompt tối ưu:

```text
Chào em, thầy rất vui vì em đã chủ động hệ thống hóa một phần kiến thức cực kỳ quan trọng nhưng cũng rất dễ gây rối trong Java là Garbage Collection (GC). 

Để giúp em nắm bắt cốt lõi vấn đề một cách nhanh nhất, thầy đã tổng hợp tài liệu của em thành bảng so sánh bản chất và sơ đồ luồng di chuyển của đối tượng dưới đây:

### I. BẢNG SO SÁNH: YOUNG GENERATION VS OLD GENERATION

| Tiêu chí phân biệt | Vùng Young Generation | Vùng Old Generation |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Chia làm 3 vùng nhỏ: Eden Space, Survivor 0 (S0), và Survivor 1 (S1). | Không chia nhỏ, là một không gian lưu trữ đồng nhất, lớn. |
| **Loại đối tượng lưu trữ** | Chứa các đối tượng mới được khởi tạo, có vòng đời ngắn (phần lớn chết sớm). | Chứa các đối tượng có thời gian sống dài, đã vượt qua nhiều đợt quét rác ở vùng Young. |
| **Điều kiện kích hoạt GC** | Kích hoạt **Minor GC** khi không gian vùng Eden Space bị đầy. | Kích hoạt **Major GC (hoặc Full GC)** khi không gian vùng Old Generation bị đầy. |
| **Tốc độ thực thi của GC** | **Rất nhanh**, diễn ra thường xuyên do quy mô vùng nhỏ và đối tượng dễ dọn dẹp. | **Rất chậm**, tốn thời gian vì phải duyệt toàn bộ Heap và gây ra hiện tượng **Stop-the-world** (dừng ứng dụng). |

---

### II. SƠ ĐỒ ASCII: VÒNG ĐỜI VÀ ĐƯỜNG ĐI CỦA ĐỐI TƯỢNG TRÊN HEAP

Dưới đây là "bản đồ hành trình" của một đối tượng từ lúc sinh ra đến khi trưởng thành hoặc bị tiêu hủy. Hãy nhìn theo chiều mũi tên để thấy luồng đi của dữ liệu:

 [ Đối tượng mới tạo ] 
        │
        │ (Khai báo bằng từ khóa 'new')
        ▼
 ┌───────────────┐
 │  Eden Space   │ ◄────────────────────────┐
 └───────────────┘                          │
        │                                   │
        │ (Eden đầy -> Khởi chạy Minor GC)  │
        ▼                                   │
 ┌───────────────┐                          │ (Nếu đối tượng CHẾT: 
 │  Survivor S0  │ ─── Minor GC quét lần 2 ─┤  Giải phóng bộ nhớ ngay)
 └───────────────┘                          │
        │                                   │
        │ (Sống sót qua nhiều đợt quét)     │
        ▼                                   │
 ┌───────────────┐                          │
 │  Survivor S1  │ ─────────────────────────┘
 └───────────────┘
        │
        │ (Đạt ngưỡng tuổi quy định / Tăng cấp - Promoted)
        ▼
 ┌──────────────────────────────────────────┐
 │             Old Generation               │
 └──────────────────────────────────────────┘
        │
        │ (Vùng Old đầy -> Khởi chạy Full GC)
        ▼
 [ Stop-the-world: Dừng ứng dụng để quét sạch toàn bộ Heap ]

```