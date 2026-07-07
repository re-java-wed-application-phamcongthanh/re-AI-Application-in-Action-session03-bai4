# BÀI TẬP SESSION 03 - BÀI 4: PHÂN TÍCH & LỰA CHỌN (KỸ THUẬT PROMPT LẶP VÀ TỐI ƯU - ITERATIVE PROMPTING)

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Đáp án lựa chọn

**Đáp án đúng nhất là: Phương án C.**

---

## 2. Phân tích lý do chọn Phương án C (Tư duy Iterative Prompting)

Quy trình **Iterative Prompting (Prompt lặp và tinh chỉnh)** là cốt lõi của việc làm việc hiệu quả với AI. Bản chất của quy trình này gồm 3 bước lặp: **Đánh giá (Evaluate) -> Nhận diện lỗi (Identify) -> Tinh chỉnh (Refine)**. Phương án C thể hiện xuất sắc quy trình này:

1. **Bước 1: Đánh giá (Evaluate)**
   - Người học đọc và phân tích mã nguồn kiểm tra số nguyên tố do AI sinh ra ở lượt chat đầu tiên. Nhận ra rằng mặc dù code chạy đúng về mặt logic toán học cơ bản, độ phức tạp thuật toán là $O(n)$ (vòng lặp chạy từ $2$ đến $n-1$), dẫn đến hiệu năng cực kỳ kém đối với các số nguyên tố lớn.

2. **Bước 2: Nhận diện lỗi/Điểm hạn chế (Identify)**
   - Xác định được điểm nghẽn hiệu năng (bottleneck) nằm ở điều kiện dừng của vòng lặp `i < n`. Điểm cải tiến cần đạt được là giảm số lượng vòng lặp bằng cách chỉ kiểm tra các ước số tới căn bậc hai của số đó (`i <= Math.sqrt(n)`), giúp giảm độ phức tạp thời gian xuống còn $O(\sqrt{n})$.

3. **Bước 3: Tinh chỉnh chỉ dẫn (Refine)**
   - Giữ nguyên phiên chat cũ để tận dụng bộ nhớ ngữ cảnh (context memory) của AI.
   - Gửi phản hồi mô tả cụ thể điểm chưa tốt: *"vòng lặp chạy đến n-1 quá chậm khi kiểm tra các số lớn"*.
   - Đưa ra định hướng kỹ thuật cụ thể để AI sửa đổi: *"hãy tối ưu lại bằng cách cho vòng lặp chạy đến căn bậc hai của n để giảm độ phức tạp từ O(n) xuống O(sqrt(n))"*.

Thông qua cuộc hội thoại liên tục, AI sẽ học được từ lỗi sai của phiên bản trước và đưa ra phiên bản sửa đổi chất lượng cao hơn mà không cần người học phải tự viết lại toàn bộ code.

---

## 3. Tại sao các phương án khác không mang lại hiệu quả thực tế

### Phương án A (Bỏ cuộc và tự viết tay)
- **Hạn chế:** Thể hiện tư duy một chiều, thiếu kiên nhẫn khi làm việc với AI. AI không phải là một cỗ máy đọc vị ý nghĩ hoàn hảo ngay lập tức; nó hoạt động tốt nhất thông qua quá trình cộng tác (collaboration). Nếu bỏ cuộc ngay từ lần thử đầu tiên, lập trình viên sẽ đánh mất cơ hội tối ưu hóa tốc độ làm việc của mình, quay lại với cách viết code thủ công tốn thời gian.

### Phương án B (Mở phiên chat mới và gửi lại prompt thô)
- **Hạn chế:**
  - **Mất ngữ cảnh:** Khi mở phiên chat mới, AI sẽ quên sạch các đoạn code và bối cảnh đã thảo luận trước đó.
  - **Không cung cấp thêm thông tin mới:** Việc chỉ thay đổi định dạng viết hoa/viết thường mà không cung cấp thêm chỉ dẫn kỹ thuật hoặc chỉ ra lỗi sai cụ thể sẽ không giúp AI nhận ra điểm cần cải tiến. Vì LLM hoạt động dựa trên xác suất từ ngữ, việc nhập lại một prompt thô tương tự nhiều khả năng sẽ tiếp tục nhận về đoạn code duyệt từ $2$ đến $n-1$ chậm chạp như cũ, gây lãng phí thời gian.

---

## 4. Minh họa kết quả mã nguồn Java trước và sau khi áp dụng Iterative Prompting

### 4.1 Mã nguồn ban đầu (AI sinh ra ở lượt 1 - Chưa tối ưu)
```java
public class PrimeChecker {
    // Thuật toán duyệt O(n) - Rất chậm đối với số lớn
    public static boolean isPrime(int n) {
        if (n <= 1) return false;
        for (int i = 2; i < n; i++) { // Duyệt đến n - 1
            if (n % i == 0) {
                return false;
            }
        }
        return true;
    }
}
```

### 4.2 Mã nguồn sau khi phản hồi tinh chỉnh theo Phương án C (Đã tối ưu)
```java
package session3.bai4;

/**
 * Lớp kiểm tra số nguyên tố đã được tối ưu hóa hiệu năng bằng thuật toán O(sqrt(n)).
 */
public class PrimeChecker {

    /**
     * Kiểm tra một số nguyên có phải số nguyên tố hay không.
     * Độ phức tạp thuật toán: O(sqrt(n)) thay vì O(n) như phiên bản cũ.
     */
    public static boolean isPrime(int n) {
        // Trường hợp biên cơ bản
        if (n <= 1) return false;
        if (n <= 3) return true; // 2 và 3 là số nguyên tố

        // Tối ưu hóa: Loại bỏ các số chẵn (ngoại trừ 2) và bội số của 3 trước khi vào vòng lặp
        if (n % 2 == 0 || n % 3 == 0) return false;

        // Vòng lặp chỉ chạy tới căn bậc hai của n (i * i <= n tương đương i <= Math.sqrt(n))
        // Bước nhảy i += 6 giúp bỏ qua các số chia hết cho 2 và 3, tăng tốc độ tính toán lên gấp nhiều lần
        for (int i = 5; i * i <= n; i += 6) {
            if (n % i == 0 || n % (i + 2) == 0) {
                return false;
            }
        }

        return true;
    }

    public static void main(String[] args) {
        int largePrime = 1000000007; // Số nguyên tố lớn
        long startTime = System.nanoTime();
        boolean result = isPrime(largePrime);
        long endTime = System.nanoTime();

        System.out.println("=== KẾT QUẢ KIỂM TRA SỐ NGUYÊN TỐ ===");
        System.out.printf("Số %d có phải số nguyên tố? -> %b%n", largePrime, result);
        System.out.printf("Thời gian thực thi: %d ns (~%.3f ms)%n", 
                          (endTime - startTime), (endTime - startTime) / 1_000_000.0);
    }
}
```
