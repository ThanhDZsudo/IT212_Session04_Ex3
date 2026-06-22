## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

### 1. Phân tích lý do prompt thô dễ bỏ sót lỗi logic biên:

* **Mã nguồn hoàn toàn hợp lệ về mặt cú pháp:** Đoạn code gốc không hề vi phạm bất kỳ quy tắc ngữ pháp nào của ngôn ngữ
  Java, không bị cảnh báo biên dịch (Compile Error) hay cảnh báo từ IDE. Do đó, nếu chỉ hỏi một câu mơ hồ *"Mã này bị
  lỗi gì?"*, AI (LLM) sẽ thực hiện quét cú pháp nhanh và có xu hướng kết luận rằng code hoàn toàn bình thường.
* **Thiếu kịch bản dữ liệu thực tế để chạy thử (Dry-run):** AI hoạt động dựa trên mô hình xác suất từ ngữ. Khi không
  được cung cấp một ca kiểm thử cụ thể (Test case), AI sẽ không thực hiện mô phỏng chạy từng dòng lệnh (Code Tracing)
  một cách nghiêm túc để đối chiếu với kỳ vọng đầu ra, dẫn đến việc bỏ sót lỗi logic rẽ nhánh bên trong vòng lặp.

---

### 2. Ý tưởng/Yêu cầu thiết kế prompt mới:

Thiết kế một prompt áp dụng bộ khung 5 thành phần cốt lõi. Gán vai trò khắt khe (Code Auditor), cung cấp ngữ cảnh lỗi
kèm một ca kiểm thử thực tế chứng minh code sai nghiệp vụ, đồng thời thắt chặt ràng buộc kỹ thuật (Ép sử dụng cấu trúc
dữ liệu `HashSet` để tối ưu hóa độ phức tạp thuật toán Big O).

* **Nội dung Prompt tối ưu mới:**

> "Hãy đóng vai trò là một Chuyên gia kiểm toán mã nguồn cấp cao (Senior Code Auditor). Tôi có một hàm Java tìm phần tử
> trùng lặp đầu tiên dưới đây. Về mặt cú pháp, mã nguồn này biên dịch hoàn toàn bình thường, nhưng về mặt logic nghiệp vụ
> thì nó đang gặp lỗi lặp nghiêm trọng. Cụ thể, khi chạy thử với ca kiểm thử (Test Case) là một mảng không có phần tử
> trùng lặp: `int[] arr = {1, 2, 3, 4};`, kết quả hàm chạy vẫn sai lệch và trả về giá trị `1` (thay vì phải trả về
`null`).
>
> [Mã nguồn lỗi]:
> public class DuplicateFinder {
> public static Integer findDuplicate(int[] arr) {
> for (int i = 0; i < arr.length; i++) {
> for (int j = i; j < arr.length; j++) {
> if (arr[i] == arr[j]) {
> return arr[i];
> }
> }
> }
> return null;
> }
> }
>
> Nhiệm vụ của bạn là:
> 1. Chỉ ra dòng lệnh cụ thể gây lỗi logic lặp và giải thích tại sao test case trên lại trả về giá trị `1`.
> 2. Tiến hành tái cấu trúc (refactor) lại lớp `DuplicateFinder`. Ràng buộc kỹ thuật nghiêm ngặt: Tuyệt đối không dùng 2
     vòng lặp lồng nhau rườm rà $O(N^2)$, hãy sử dụng cấu trúc dữ liệu `HashSet` của Java để tối ưu hiệu năng và hạ độ
     phức tạp thuật toán xuống mức $O(N)$.
>
> Định dạng đầu ra: Trình bày rõ ràng phần phân tích lỗi logic và khối mã nguồn Java sạch sau khi đã tối ưu."

---

### 3. Minh chứng lịch sử trò chuyện (Text Block):

```text
[BẠN]:
(Đã gửi nội dung câu Prompt tối ưu kèm mã nguồn lỗi và ca kiểm thử ở trên)

[AI]:
Chào bạn, với vai trò là một Code Auditor, tôi đã thực hiện tra vết mã nguồn (Code Tracing) dựa trên ca kiểm thử bạn 
cung cấp và phát hiện ra lỗi logic chí mạng của thuật toán cũ. Dưới đây là báo cáo chi tiết và giải pháp tối ưu:

Phần 1: Phân tích lỗi logic lặp của mã nguồn gốc
- Vị trí gây lỗi: Vòng lặp thứ hai tại dòng `for (int j = i; j < arr.length; j++)`.
- Giải nghĩa luồng chạy sai lệch: Khi biến `j` được khởi tạo bắt đầu bằng chính giá trị của `i` (`j = i`), ở lượt 
chạy đầu tiên của vòng lặp trong, ta luôn có `i` bằng `j`. Hệ quả là biểu thức điều kiện `if (arr[i] == arr[j])` 
thực chất đang tự so sánh phần tử tại vị trí `i` với chính bản thân nó.
- Áp dụng vào Test Case `{1, 2, 3, 4}`:
  + Ở lượt chạy đầu tiên: `i = 0`, `j = i = 0`. Mạch lệnh thực hiện so sánh `arr[0] == arr[0]` (tức là `1 == 1`). 
  + Biểu thức điều kiện lập tức trả về `true`, hàm chạy kết thúc ngay tại đây và trả về giá trị `arr[0]` (bằng 1). 
  Thuật toán hoàn toàn thất bại vì phá vỡ nghiệp vụ tìm kiếm phần tử trùng lặp thực tế.

Phần 2: Mã nguồn Java hoàn chỉnh đã tối ưu bằng HashSet

import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Hàm tìm phần tử trùng lặp đầu tiên trong mảng
     * HIỆU NĂNG: Tối ưu độ phức tạp từ O(N^2) xuống O(N) nhờ cấu trúc dữ liệu HashSet
     */
    public static Integer findDuplicate(int[] arr) {
        // KIỂM CHỨNG (Verify): Chặn lỗi biên dữ liệu đầu vào null hoặc rỗng
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Khởi tạo bảng băm để lưu vết các phần tử đã duyệt qua
        Set<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong tập hợp seenNumbers, nghĩa là ta đã tìm thấy phần tử trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num; // Return sớm ngay khi phát hiện trùng lặp
            }
            // Nếu chưa có, nạp phần tử này vào HashSet với độ phức tạp thêm mới là O(1)
            seenNumbers.add(num);
        }

        // Trả về null nếu duyệt hết toàn bộ mảng mà không có bất kỳ phần tử nào trùng nhau
        return null; 
    }

    public static void main(String[] args) {
        int[] testCase1 = {1, 2, 3, 4};
        int[] testCase2 = {5, 8, 2, 8, 5};

        System.out.println("Kết quả test 1: " + findDuplicate(testCase1)); // Đầu ra chuẩn xác: null
        System.out.println("Kết quả test 2: " + findDuplicate(testCase2)); // Đầu ra chuẩn xác: 8
    }
}

Ưu điểm của giải pháp tối ưu mới:
1. Độ chính xác tuyệt đối: Loại bỏ hoàn toàn hiện tượng tự so sánh chỉ số cũ, giải quyết triệt để bài toán logic biên.
2. Nâng tầm hiệu năng vượt trội: Thuật toán cũ dùng 2 vòng lặp lồng nhau tiêu tốn thời gian xử lý theo cấp số nhân 
$O(N^2)$. Việc thay thế bằng `HashSet` tận dụng cơ chế băm dữ liệu (Hashing) giúp các thao tác kiểm tra tồn tại 
`contains()` và thêm mới `add()` đạt tốc độ hằng số $O(1)$. Nhờ đó, tổng độ phức tạp thuật toán giảm xuống chỉ còn 
$O(N)$ tuyến tính, giúp ứng dụng vận hành cực nhanh ngay cả khi mảng đầu vào chứa hàng triệu bản ghi.