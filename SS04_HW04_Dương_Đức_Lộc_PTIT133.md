## Đáp án lựa chọn: **B**

### Giải thích lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì nó áp dụng đúng tinh thần của **Iterative Prompting**: không chỉ nói rằng kết quả hiện tại chưa tốt mà còn chỉ rõ:

1. **Vấn đề hiện tại**

   * Hàm Fibonacci đang dùng đệ quy cổ điển.
   * Độ phức tạp thời gian rất lớn (thực tế là xấp xỉ (O(2^N))).
   * Khi `n = 50` có thể gây chậm hoặc treo ứng dụng.

2. **Giải pháp mong muốn**

   * Sử dụng **Dynamic Programming**.
   * Cho phép AI chọn giữa:

     * Memoization (Top-Down).
     * Tabulation (Bottom-Up).

3. **Ràng buộc kỹ thuật rõ ràng**

   * Thời gian phải giảm xuống **O(N)**.
   * Không gian chấp nhận **O(1)** hoặc **O(N)**.
   * Giữ nguyên kiểu trả về `long`.

4. **Kết quả mong muốn có thể kiểm chứng**

   * Có tiêu chí đánh giá cụ thể bằng độ phức tạp thuật toán.
   * AI khó đi chệch hướng sang các giải pháp không liên quan.

Đây là một prompt có:

* Mục tiêu rõ ràng.
* Nguyên nhân rõ ràng.
* Ràng buộc rõ ràng.
* Tiêu chí tối ưu rõ ràng.

---

## Phân tích nhược điểm của phương án A

### Prompt A

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

### Nhược điểm

**Quá chung chung**

* Không chỉ ra nguyên nhân là đệ quy Fibonacci.
* Không yêu cầu Dynamic Programming.
* Không đề cập độ phức tạp mong muốn.

AI có thể:

* Chỉ tối ưu cú pháp.
* Chuyển sang đệ quy khác.
* Thêm cache không đầy đủ.
* Hoặc thậm chí chỉ refactor tên biến.

### Rủi ro

Không đảm bảo đạt được:

```text
O(2^N) → O(N)
```

Do đó kết quả rất khó kiểm soát.

---

## Phân tích nhược điểm của phương án C

### Prompt C

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

### Nhược điểm

**Tập trung sai vấn đề**

Vấn đề gốc là:

```text
Thuật toán không hiệu quả
```

chứ không phải:

```text
Thiếu khả năng chạy song song
```

Nếu vẫn giữ bản chất đệ quy Fibonacci:

```java
fib(n - 1) + fib(n - 2)
```

thì dù dùng Stream API hay Parallel Stream:

* Vẫn thực hiện lượng phép tính khổng lồ.
* Vẫn lặp lại các bài toán con rất nhiều lần.

### Sai hướng tối ưu

Song song hóa không giải quyết được:

```text
F(40)
 ├─ F(39)
 ├─ F(38)
 └─ ...
```

các lời gọi lặp lại vẫn tồn tại.

Trong khi Dynamic Programming loại bỏ hoàn toàn việc tính lại kết quả đã biết.

### Kết luận

Phương án C tối ưu ở mức thực thi (execution), nhưng không tối ưu ở mức thuật toán (algorithm), nên không giải quyết nguyên nhân gốc rễ.

---

## Kết luận

**Chọn: B**

Vì phương án B là prompt duy nhất mô tả chính xác:

* Vấn đề hiệu năng hiện tại.
* Độ phức tạp cần cải thiện.
* Kỹ thuật phải sử dụng (Dynamic Programming).
* Các ràng buộc kỹ thuật cần giữ nguyên.

Nhờ đó AI có đủ thông tin để chuyển từ thuật toán Fibonacci đệ quy có độ phức tạp khoảng **O(2^N)** sang giải pháp **O(N)** bằng **Memoization** hoặc **Tabulation**, đúng với mục tiêu của kỹ thuật **Iterative Prompting**.
