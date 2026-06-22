# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất, thể hiện chính xác tư duy **Iterative Prompting** (Prompt lặp và tối ưu) ở mức độ chuyên nghiệp khi làm việc với các bài toán thuật toán.

---

## 2. Giải thích lý do lựa chọn Phương án B

Phương án B đạt hiệu quả thực tế cao nhất nhờ việc cung cấp một phản hồi (feedback) mang tính kỹ thuật sâu sắc, định hướng tuyệt đối cho AI thông qua các thông số và ràng buộc rõ ràng:

* **Chỉ rõ lỗi biên và định lượng cụ thể:** Thay vì nói chung chung, prompt chỉ thẳng ra nguyên nhân khiến ứng dụng bị treo là do độ phức tạp thời gian tăng theo cấp số nhân $O(2^N)$ khi chạm mốc dữ liệu $n = 50$.
* **Chỉ định chính xác giải pháp công nghệ:** Prompt yêu cầu AI áp dụng trực tiếp kỹ thuật **Quy hoạch động (Dynamic Programming)** thông qua hai hướng tiếp cận cụ thể là *Tabulation (Khử đệ quy - Bottom-up)* hoặc *Memoization (Đệ quy có nhớ - Top-down)*. Điều này thu hẹp phạm vi tìm kiếm giải pháp của AI, tránh việc AI thử nghiệm sai hướng.
* **Áp đặt ràng buộc hiệu năng (SLA thuật toán):** Prompt đặt ra cái đích cụ thể về mặt toán học cho AI: Hạ độ phức tạp thời gian xuống $O(N)$ và khống chế độ phức tạp không gian ở mức $O(1)$ hoặc $O(N)$.
* **Bảo toàn tính tương thích (Ràng buộc nghiệp vụ):** Lệnh *"Giữ nguyên kiểu trả về long"* đảm bảo mã nguồn sau khi tối ưu có thể thay thế trực tiếp vào vị trí cũ trong dự án mà không gây lỗi biên dịch ở các lớp đang gọi hàm này.

---

## 3. Phân tích nhược điểm của các phương án còn lại

### Phương án A:
> *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."*

* **Nhược điểm:** Đây là một prompt quá thô và mơ hồ, thiếu hoàn toàn các thông số kỹ thuật.
* **Nguy cơ lỗi:** AI không biết "chậm" ở ngưỡng dữ liệu nào và không biết định hướng "tối ưu hơn" của dự án là gì. AI hoàn toàn có thể sinh ra một thuật toán khác nhưng chưa chắc đã phải là Quy hoạch động (ví dụ: đệ quy có đuôi - tail recursion nhưng không được JVM tối ưu tốt), khiến người dùng phải lặp lại chu kỳ chat nhiều lần một cách lãng phí.

### Phương án C:
> *"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."*

* **Nhược điểm:** Sai lầm nghiêm trọng về mặt tư duy tối ưu hóa hiệu năng hệ thống.
* **Nguy cơ lỗi:** Bản chất của thuật toán đệ quy Fibonacci cổ điển bị chậm là do **trùng lặp bài toán con** (phải tính đi tính lại `fib(n-1)` và `fib(n-2)` vô số lần). Bản thân độ phức tạp là $O(2^N)$ - một con số khổng lồ khi $n \ge 50$. 
* Nếu ép AI sử dụng `parallelStream()`, hệ thống sẽ phân chia các nhánh đệ quy trùng lặp này cho nhiều luồng (Thread) CPU xử lý song song. Việc này không những không làm giảm số lượng phép tính mà còn gây quá tải bộ đệm, tranh chấp tài nguyên luồng (Thread contention) và khiến hệ thống sập nhanh hơn vì cạn kiệt tài nguyên máy tính (Out of Memory / StackOverflow).