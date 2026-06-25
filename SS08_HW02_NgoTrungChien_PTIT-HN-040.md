# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Phân tích sự cố

### Mã nguồn gây lỗi

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId,
                                Long userId,
                                double amount) throws Exception {

        // Lỗi logic:
        // Không kiểm tra userId có tồn tại trong bảng Users hay không

        String sql =
                "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

---

### Stack Trace thực tế

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:

"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";

SQL statement:
INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

[23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)
```

---

## 2. Phân tích Root Cause

### Bước 1: Đọc loại Exception

```text
JdbcSQLIntegrityConstraintViolationException
```

Ý nghĩa:

- Đây là lỗi vi phạm ràng buộc toàn vẹn dữ liệu.
- Dữ liệu gửi xuống CSDL không thỏa mãn các quy tắc đã được khai báo.

---

### Bước 2: Đọc phần thông báo quan trọng

```text
FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)
```

Ý nghĩa:

- Cột transactions.user_id là khóa ngoại.
- Nó phải tham chiếu tới một bản ghi có thật trong bảng users.

---

### Bước 3: Đọc giá trị gây lỗi

```text
(99)
```

Ý nghĩa:

Hệ thống đang cố lưu:

```text
user_id = 99
```

nhưng trong bảng Users không tồn tại:

```text
id = 99
```

---

### Bước 4: Xác định nguyên nhân gốc rễ

Nguyên nhân gốc rễ (Root Cause):

Phương thức saveTransaction() thực hiện INSERT trực tiếp mà không kiểm tra userId có tồn tại trong bảng Users hay không.

Luồng lỗi:

```text
Application
    ↓
saveTransaction()
    ↓
INSERT transactions
    ↓
Database kiểm tra Foreign Key
    ↓
Không tìm thấy userId
    ↓
Ném IntegrityConstraintViolationException
    ↓
Ứng dụng bị lỗi
```

---

## 3. Prompt gỡ lỗi tối ưu

```text
Bạn là Java Debugger cấp cao, chuyên phân tích Stack Trace, JDBC và các lỗi liên quan đến cơ sở dữ liệu quan hệ.

NHIỆM VỤ

Phân tích mã nguồn và Stack Trace dưới đây.

Hãy xác định:

1. Ngoại lệ nào đã xảy ra.
2. Ý nghĩa của ngoại lệ.
3. Dòng code gây lỗi.
4. Root Cause thực sự.
5. Tại sao Database lại từ chối câu lệnh INSERT.
6. Đề xuất cách sửa theo hướng Production Ready.

MÃ NGUỒN

import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId,
                                Long userId,
                                double amount) throws Exception {

        String sql =
            "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps =
            connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}

STACK TRACE

org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement:
INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)

at Main.main(Main.java:10)

YÊU CẦU SỬA CODE

1. Tạo UserNotFoundException.

2. Trước khi INSERT phải kiểm tra userId có tồn tại trong bảng Users hay không.

3. Nếu không tồn tại:
   - Không gọi INSERT.
   - Ném UserNotFoundException.

4. Chỉ INSERT khi user tồn tại.

5. Viết lại TransactionRepository hoàn chỉnh.

6. Giải thích chi tiết từng thay đổi.

ĐỊNH DẠNG ĐẦU RA

Bước 1:
Giải nghĩa Stack Trace.

Bước 2:
Xác định Root Cause.

Bước 3:
Mô tả thuật toán sửa lỗi.

Bước 4:
Sinh mã nguồn:
- UserNotFoundException
- TransactionRepository

Bước 5:
Giải thích cách hoạt động sau khi sửa.
```

---

# 4. Minh chứng phản hồi của AI

## Bước 1 - Giải nghĩa Stack Trace

### Ngoại lệ

```text
JdbcSQLIntegrityConstraintViolationException
```

Đây là ngoại lệ xuất hiện khi dữ liệu vi phạm các ràng buộc toàn vẹn trong cơ sở dữ liệu.

---

### Dòng lỗi quan trọng

```text
FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)
```

Ý nghĩa:

Bảng transactions yêu cầu giá trị user_id phải tồn tại trong bảng users.

---

### Dòng code gây lỗi

```text
TransactionRepository.java:13
```

Tương ứng:

```java
ps.executeUpdate();
```

---

## Bước 2 - Root Cause

Root Cause:

```text
userId được truyền vào không tồn tại trong bảng Users.
```

Ví dụ:

```text
userId = 99
```

Nhưng bảng users không có:

```text
id = 99
```

Do đó Database từ chối INSERT.

---

## Bước 3 - Thuật toán sửa lỗi

```text
1. Nhận transactionId, userId, amount.

2. Kiểm tra userId trong bảng Users.

3. Nếu không tìm thấy:
   - Ném UserNotFoundException.

4. Nếu tìm thấy:
   - Thực hiện INSERT.

5. Trả kết quả thành công.
```

---

## Bước 4 - Mã nguồn đã sửa

### UserNotFoundException.java

```java
package com.securebank.exception;

public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User not found with id: " + userId);
    }
}
```

---

### TransactionRepository.java

```java
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private final Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount)
            throws Exception {

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String insertSql =
                "INSERT INTO transactions " +
                "(id, user_id, amount) " +
                "VALUES (?, ?, ?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(insertSql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId)
            throws Exception {

        String sql =
                "SELECT 1 FROM users WHERE id = ?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}
```

---

## Bước 5 - Giải thích cách hoạt động sau khi sửa

### Trước khi sửa

```text
saveTransaction()
    ↓
INSERT
    ↓
Database kiểm tra Foreign Key
    ↓
Lỗi
```

Ứng dụng phụ thuộc hoàn toàn vào Database để phát hiện lỗi.

---

### Sau khi sửa

```text
saveTransaction()
    ↓
userExists()
    ↓
User tồn tại ?
    ↓
YES → INSERT
NO  → UserNotFoundException
```

Ưu điểm:

- Phát hiện lỗi sớm tại tầng ứng dụng.
- Thông báo lỗi rõ ràng hơn.
- Tránh phụ thuộc vào lỗi từ Database.
- Dễ bảo trì và mở rộng.
- Phù hợp với các dự án Java Enterprise thực tế.

```

```
