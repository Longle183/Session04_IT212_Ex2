# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Java Debugger (Chuyên gia gỡ lỗi Java).

Nhiệm vụ của bạn là phân tích nguyên nhân gây lỗi từ mã nguồn và Stack Trace dưới đây, xác định Root Cause của lỗi, sau đó đề xuất cách sửa an toàn nhất theo nguyên tắc OOP.

Mã nguồn:

import java.util.List;

public class UserManager {

    private List<String> users;

    public void addUser(String user) {
        users.add(user);
    }
}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)

Ràng buộc:
- Giải thích rõ nguyên nhân gốc rễ (Root Cause) của lỗi.
- Phân tích ý nghĩa của từng dòng quan trọng trong Stack Trace.
- Sửa lỗi bằng cách khởi tạo danh sách sử dụng ArrayList.
- Không làm mất tính bao đóng (Encapsulation), không để thuộc tính users ở phạm vi public.
- Trả về mã nguồn Java hoàn chỉnh và giải thích ngắn gọn bằng tiếng Việt.
```

## Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    // Giữ thuộc tính ở phạm vi private để đảm bảo tính bao đóng
    private final List<String> users;

    // Khởi tạo danh sách trong constructor
    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
```

### Giải thích ngắn gọn

**Nguyên nhân gốc rễ (Root Cause):**

Biến `users` chỉ được khai báo nhưng chưa được khởi tạo đối tượng. Khi phương thức `addUser()` gọi `users.add(user)`, biến `users` vẫn mang giá trị `null`, dẫn đến lỗi `NullPointerException`.

**Phân tích Stack Trace:**

* `Cannot invoke "java.util.List.add(Object)" because "this.users" is null`
  → Java xác định đối tượng `users` đang bằng `null` khi gọi phương thức `add()`.

* `at UserManager.addUser(UserManager.java:7)`
  → Lỗi phát sinh tại dòng 7 trong phương thức `addUser()`.

* `at Main.main(Main.java:6)`
  → Phương thức `main()` đã gọi `addUser()`, từ đó dẫn đến lỗi.

**Cách sửa an toàn:**

Khởi tạo `users` bằng `new ArrayList<>()` trong constructor để bảo đảm danh sách luôn tồn tại trước khi sử dụng. Thuộc tính vẫn được giữ ở phạm vi `private`, giúp bảo toàn tính bao đóng (Encapsulation) theo nguyên tắc OOP.
