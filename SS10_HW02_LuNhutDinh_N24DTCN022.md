### Phân Tích Chi Tiết Các Lỗi & Lỗ Hổng

| Phân loại                             | Chi tiết lỗi                                                                                                                                                                  | Mức độ & Tác động                                                                                                                                                                                     |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bảo mật (Security)**                | **Hardcode API Credentials:** `publicKey` và `secretKey` bị gắn chết trong mã nguồn Java.                                                                                     | **Nghiêm trọng (Critical):** Khi commit lên Git/VCS, khóa bí mật bị lộ, hacker có thể giả mạo dữ liệu trace hoặc chiếm quyền tài khoản Langfuse.                                                      |
| **Bảo mật (Security / Compliance)**   | **Rò rỉ dữ liệu PII & Financial Data:** Ghi trực tiếp số tài khoản đích (`toAccount`), tên khách hàng (`user`) và số tiền giao dịch vào trường `input` và `output` của trace. | **Nghiêm trọng (Critical):** Vi phạm tiêu chuẩn an toàn thông tin ngành ngân hàng (PCI-DSS, GDPR). Dữ liệu nhạy cảm bị lưu trữ không mã hóa trên hệ thống logging/tracing bên thứ ba.                 |
| **Thiết kế LLMOps (Observability)**   | **Thiếu định danh `userId` và `sessionId`:** Trace được khởi tạo chung chung, không gán ID người dùng và ID phiên giao dịch vào metadata chuẩn của Langfuse.                  | **Cao (High):** Không thể gom nhóm các lượt hội thoại của cùng một khách hàng, gây khó khăn cho việc truy vết sự cố đa bước (multi-turn conversation) và tính toán tổng chi phí token theo từng user. |
| **Kiến trúc mã nguồn (Code Quality)** | **Dùng `System.out.println`:** Ghi log qua console tiêu chuẩn thay vì sử dụng Framework Logging (SLF4J/Logback).                                                              | **Trung bình (Medium):** Gây nghẽn luồng I/O đồng bộ (blocking I/O), không có timestamp, thread name, log level để thu thập qua ELK/Loki.                                                             |
| **Kiến trúc Spring (Best Practices)** | **Dùng `@Autowired` trên Field:** Khó viết Unit Test (cần Mockito injection thủ công) và vi phạm nguyên tắc Immutability.                                                     | **Thấp - Trung bình:** Cần chuyển sang **Constructor Injection**.                                                                                                                                     |

---

### Cấu Hình `application.yml` Chuẩn Bảo Mật

Tách biệt hoàn toàn credentials ra khỏi mã nguồn, ưu tiên đọc từ biến môi trường của hệ điều hành/container:

```yaml
server:
  port: 8080

langfuse:
  public-key: ${LANGFUSE_PUBLIC_KEY:pk-lf-local-placeholder}
  secret-key: ${LANGFUSE_SECRET_KEY:sk-lf-local-placeholder}
  host: ${LANGFUSE_HOST:http://localhost:3000}

logging:
  level:
    com.rikkeipay: INFO
    io.langfuse: WARN
```

---

### Mã Nguồn Java Sau Khi Refactor

**1. Class ánh xạ cấu hình `LangfuseProperties.java**`

```java
package com.rikkeipay.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;
import lombok.Getter;
import lombok.Setter;

@Configuration
@ConfigurationProperties(prefix = "langfuse")
@Getter
@Setter
public class LangfuseProperties {
    private String publicKey;
    private String secretKey;
    private String host;
}

```

**2. Class cấu hình `LangfuseConfig.java**`

```java
package com.rikkeipay.config;

import io.langfuse.client.LangfuseClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class LangfuseConfig {

    @Bean
    public LangfuseClient langfuseClient(LangfuseProperties properties) {
        return new LangfuseClient(
            properties.getPublicKey(),
            properties.getSecretKey(),
            properties.getHost()
        );
    }
}

```

**3. Class xử lý nghiệp vụ `TransferService.java**`

Bổ sung cơ chế **PII Masking**, gán metadata `userId`, `sessionId`, chuyển sang **SLF4J Logging** và **Constructor Injection**:

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Trace;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.util.Map;

@Slf4j
@Service
@RequiredArgsConstructor
public class TransferService {

    private final LangfuseClient langfuseClient;

    public void processTransfer(String sessionId, String userId, String toAccount, double amount) {
        String maskedAccount = maskAccountNumber(toAccount);
        log.info("Processing transfer for user: {} to account: {}, sessionId: {}", userId, maskedAccount, sessionId);

        // Khởi tạo Trace với định danh sessionId, userId và metadata an toàn
        Trace trace = langfuseClient.trace(new Trace()
            .name("bank-transfer-assistant")
            .userId(userId)
            .sessionId(sessionId)
            .tags(java.util.List.of("payment", "production"))
            .input(Map.of(
                "action", "TRANSFER_MONEY",
                "recipientAccount", maskedAccount,
                "amount", amount
            ))
            .metadata(Map.of(
                "environment", "prod",
                "channel", "mobile-banking"
            )));

        try {
            // Logic xử lý chuyển tiền lõi (Core Banking API...)
            boolean isSuccess = executeCoreBankingTransfer(userId, toAccount, amount);

            if (isSuccess) {
                trace.output(Map.of(
                    "status", "SUCCESS",
                    "recipientAccount", maskedAccount,
                    "message", "Giao dịch chuyển khoản thành công"
                ));
                log.info("Transfer completed successfully for session: {}", sessionId);
            }
        } catch (Exception ex) {
            log.error("Transfer failed for session: {}", sessionId, ex);
            trace.output(Map.of(
                "status", "FAILED",
                "error", ex.getMessage()
            ));
            throw ex;
        }
    }

    private boolean executeCoreBankingTransfer(String userId, String toAccount, double amount) {
        // Mô phỏng gọi Core Banking
        return true;
    }

    /**
     * Hàm che dấu thông tin tài khoản nhạy cảm (PII Masking)
     * Ví dụ: "1903456789012" -> "********9012"
     */
    private String maskAccountNumber(String accountNumber) {
        if (accountNumber == null || accountNumber.length() < 4) {
            return "****";
        }
        int visibleDigits = 4;
        String maskedPrefix = "*".repeat(accountNumber.length() - visibleDigits);
        return maskedPrefix + accountNumber.substring(accountNumber.length() - visibleDigits);
    }
}

```
