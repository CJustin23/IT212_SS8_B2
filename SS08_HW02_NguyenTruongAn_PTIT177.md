# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội dung Prompt gỡ lỗi thiết kế cho AI

**Prompt:**

> Chào bạn, tôi đang gặp một sự cố khi triển khai tính năng lưu giao dịch trong ứng dụng SecureBank. Hệ thống bị sập và ném ra ngoại lệ trên Console. Hãy đóng vai trò là một **Java Debugger chuyên nghiệp**, phân tích Stack Trace và mã nguồn dưới đây để giúp tôi giải quyết triệt để vấn đề.
>
> **1. Mã nguồn hiện tại:**
> ```java
> import java.sql.Connection;
> import java.sql.PreparedStatement;
> 
> public class TransactionRepository {
>     private Connection connection;
> 
>     public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
>         // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
>         // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
>         String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
>         PreparedStatement ps = connection.prepareStatement(sql);
>         ps.setString(1, transactionId);
>         ps.setLong(2, userId);
>         ps.setDouble(3, amount);
>         ps.executeUpdate();
>     }
> }
> ```
>
> **2. Stack Trace từ Console:**
> ```text
> org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
> INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
> at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
> ```
>
> **Yêu cầu của tôi:**
> 1. **Giải nghĩa thông báo lỗi:** Hãy giải thích chi tiết ý nghĩa của ngoại lệ trên và chỉ ra **nguyên nhân gốc rễ (Root Cause)** dựa trên thông tin trong Stack Trace.
> 2. **Tối ưu lại mã nguồn:**
>    - Bổ sung logic kiểm tra sự tồn tại của `userId` trong bảng `Users` trước khi thực hiện lệnh `INSERT`.
>    - Nếu `userId` không tồn tại, ném ra ngoại lệ tùy chỉnh `UserNotFoundException`.
>    - Sử dụng `try-with-resources` để quản lý tài nguyên (PreparedStatement) an toàn theo phong cách Java hiện đại.
>    - Viết luôn định nghĩa class `UserNotFoundException`.

---

## 2. Minh chứng chạy thực tế (AI Response Log)

### Phân tích từ Java Debugger:

**1. Giải nghĩa thông báo lỗi:**
Ngoại lệ bạn gặp phải là `JdbcSQLIntegrityConstraintViolationException`, cụ thể là lỗi **Referential integrity constraint violation** (Vi phạm ràng buộc toàn vẹn tham chiếu).

*   **Nguyên nhân gốc rễ:** Dựa trên thông báo `"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"`, hệ thống đang cố gắng chèn một dòng vào bảng `TRANSACTIONS` với `USER_ID` là một giá trị không tồn tại trong cột `ID` của bảng `USERS`.
*   **Vị trí lỗi:** Stack Trace chỉ rõ lỗi xảy ra tại dòng 13 trong file `TransactionRepository.java`, tương ứng với lệnh `ps.executeUpdate()`.
*   **Hệ quả:** Vì CSDL không tìm thấy "cha" (User) cho "con" (Transaction) này, nó từ chối ghi dữ liệu để bảo vệ tính nhất quán, dẫn đến sập tiến trình nếu không được catch và xử lý đúng cách.

---

**2. Mã nguồn đã được sửa đổi và tối ưu:**

Dưới đây là phiên bản an toàn hơn của `TransactionRepository`, bao gồm logic kiểm tra trước và quản lý tài nguyên tự động.

#### Định nghĩa Ngoại lệ tùy chỉnh:
```java
public class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }
}
```

#### Lớp Repository đã tối ưu:
```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class TransactionRepository {
    private Connection connection;

    /**
     * Lưu giao dịch với cơ chế kiểm tra sự tồn tại của người dùng.
     */
    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // 1. Kiểm tra userId có tồn tại hay không
        if (!isUserExists(userId)) {
            throw new UserNotFoundException("Không tìm thấy người dùng với ID: " + userId);
        }

        // 2. Thực hiện chèn giao dịch sử dụng try-with-resources để tự động đóng PreparedStatement
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            
            ps.executeUpdate();
            System.out.println("Lưu giao dịch thành công: " + transactionId);
        } catch (SQLException e) {
            // Log lỗi hoặc ném lại ngoại lệ tùy vào chiến lược của dự án
            throw new Exception("Lỗi hệ thống khi lưu giao dịch: " + e.getMessage());
        }
    }

    /**
     * Phương thức hỗ trợ kiểm tra User tồn tại trong DB
     */
    private boolean isUserExists(Long userId) throws SQLException {
        String checkSql = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
            ps.setLong(1, userId);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next(); // Trả về true nếu tìm thấy bản ghi
            }
        }
    }
}
```

**Các điểm cải tiến:**
1.  **Fail-fast:** Kiểm tra sự tồn tại của User trước khi gửi lệnh Insert nặng nề xuống DB.
2.  **Custom Exception:** Giúp lớp nghiệp vụ (Service layer) dễ dàng phân biệt giữa "lỗi dữ liệu" (không thấy User) và "lỗi hệ thống" (mất kết nối DB).
3.  **Resource Management:** Sử dụng `try-with-resources` đảm bảo `PreparedStatement` và `ResultSet` luôn được đóng ngay cả khi có lỗi xảy ra, tránh rò rỉ bộ nhớ (memory leak).
