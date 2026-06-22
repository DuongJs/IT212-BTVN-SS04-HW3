# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

- **Môn học:** SS04
- **Họ và tên:** Nguyễn Đăng Dương
- **Mã sinh viên:** PTIT-HN-092

---

## 1. Phân tích tại sao prompt chung chung dễ bỏ sót lỗi logic

### Prompt thô: *"Mã này bị lỗi gì?"*

**Lý do dễ bỏ sót lỗi:**

| Nguyên nhân | Giải thích |
|---|---|
| **Lỗi logic, không phải lỗi cú pháp** | Đoạn code `DuplicateFinder.findDuplicate()` hoàn toàn đúng cú pháp, compile không cảnh báo, không runtime exception. Công cụ phân tích tĩnh (static analysis) cũng không phát hiện được. |
| **AI có xu hướng tìm lỗi "hiển nhiên"** | Prompt chung chung khiến AI ưu tiên tìm compilation error, NullPointerException, hoặc lỗi index out of bounds — là những lỗi phổ biến và dễ thấy. |
| **Thiếu ca kiểm thử cụ thể** | Khi không có dữ liệu đầu vào mẫu, AI không có cơ sở để phát hiện hành vi sai. Nhìn vào code, vòng lặp `j = i` trông có vẻ "có chủ đích" — khó thấy là bug. |
| **Hiệu ứng "nhìn quen" (Familiarity bias)** | Code không có smell rõ ràng (không quá dài, không exception), AI dễ cho rằng nó "có vẻ ổn" và bỏ qua kiểm tra kỹ. |
| **Thiếu yêu cầu kiểm thử biên (edge case)** | Không có yêu cầu kiểm tra mảng không trùng lặp → AI không nghĩ đến việc chạy thử case đó. |

### Minh họa:

Với mảng đầu vào `{1, 2, 3, 4}` (không có phần tử trùng lặp):
- Logic đúng phải trả về `null`.
- Nhưng code chạy vẫn trả về `1` vì `j` bắt đầu từ `i`, dẫn đến `arr[0] == arr[0]` luôn đúng.
- Nếu chỉ nhìn code mà không chạy thử, rất dễ bỏ sót.

---

## 2. Prompt tối ưu mới thiết kế

````
Vai trò: Bạn là một Code Auditor chuyên nghiệp, có nhiệm vụ phát hiện lỗi logic (logic bugs) trong mã nguồn Java — bao gồm cả những lỗi không gây ra compile error nhưng dẫn đến kết quả sai.

Ngữ cảnh: Dưới đây là hàm tìm phần tử trùng lặp đầu tiên trong mảng số nguyên:

```java
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
```

Ca kiểm thử cụ thể:
- Đầu vào: `int[] arr = {1, 2, 3, 4};` (mảng không có phần tử trùng lặp)
- Kết quả mong đợi: `null` (không có phần tử trùng)
- Kết quả thực tế khi chạy: `1` (sai)

Mục tiêu:
1. Phân tích nguyên nhân gốc rễ khiến hàm trả về sai kết quả.
2. Sửa lỗi bằng cách điều chỉnh vòng lặp bên trong cho đúng.
3. Tối ưu thuật toán: thay thế giải pháp O(N²) hiện tại bằng cấu trúc dữ liệu HashSet để đạt độ phức tạp O(N).

Ràng buộc:
- Giữ nguyên chữ ký phương thức: `public static Integer findDuplicate(int[] arr)`.
- Xử lý các trường hợp biên: mảng null, mảng rỗng, mảng không có phần tử trùng.
- Sử dụng Java 8+.

Định dạng đầu ra:
1. Phân tích lỗi (Bug Analysis) — chỉ rõ dòng lỗi và nguyên nhân.
2. Mã nguồn Java đã sửa hoàn chỉnh trong khối code markdown.
3. Giải thích độ phức tạp thời gian và không gian của giải pháp mới.
````

---

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên trong mảng số nguyên.
     * Sử dụng HashSet để đạt độ phức tạp O(N).
     *
     * @param arr Mảng số nguyên đầu vào
     * @return Phần tử trùng lặp đầu tiên, hoặc null nếu không có / mảng null/rỗng
     */
    public static Integer findDuplicate(int[] arr) {
        // Xử lý biên: mảng null hoặc rỗng
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            // Nếu đã thấy số này trước đó → tìm thấy phần tử trùng lặp
            if (seen.contains(num)) {
                return num;
            }
            // Thêm số vào tập hợp
            seen.add(num);
        }

        // Không có phần tử trùng lặp
        return null;
    }
}
```

### Giải thích sửa lỗi

**Bug gốc (dòng 6):** `for (int j = i; j < arr.length; j++)` — biến `j` bắt đầu từ `i`, không phải `i + 1`. Điều này khiến phần tử tự so sánh với chính nó (`arr[i] == arr[i]` luôn đúng), dẫn đến kết quả luôn trả về phần tử đầu tiên `arr[0]`.

**Cách sửa:** Vòng lặp đúng phải là `for (int j = i + 1; j < arr.length; j++)`.

**Tối ưu bằng HashSet:** Thay vì hai vòng lặp lồng nhau O(N²), giải pháp dùng HashSet:
- Duyệt mảng một lần duy nhất O(N).
- Với mỗi phần tử, kiểm tra xem đã xuất hiện trong `seen` chưa.
- Nếu có → trả về phần tử đó (phần tử trùng lặp đầu tiên).
- Nếu chưa → thêm vào `seen` và tiếp tục.

### Độ phức tạp

| Phương pháp | Thời gian | Không gian |
|---|---|---|
| Vòng lặp lồng nhau (gốc) | O(N²) | O(1) |
| HashSet (tối ưu) | **O(N)** | **O(N)** |

Đánh đổi: Tăng không gian từ O(1) lên O(N) nhưng giảm thời gian từ O(N²) xuống O(N) — một sự đánh đổi rất đáng giá với mảng lớn.
