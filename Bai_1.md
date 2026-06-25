# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân Tích Các Trường Hợp Biên Khi Đọc Chuỗi JSON Từ Hệ Thống Cũ

Khi tích hợp với các hệ thống Core Banking cũ (Legacy Systems), dữ liệu JSON thô (Raw JSON string) thường không đồng bộ và dễ phát sinh các lỗi định dạng, dữ liệu không nhất quán. Dưới đây là phân tích chi tiết về các trường hợp biên và cách giải quyết:

| STT | Trường hợp biên (Edge Case) | Mô tả chi tiết | Hướng xử lý đề xuất |
|:---|:---|:---|:---|
| 1 | **Chuỗi JSON tổng thể bị lỗi cú pháp** | Chuỗi JSON bị cắt cụt, thiếu dấu đóng ngoặc `]`, `{}` hoặc sai định dạng JSON. | Bọc toàn bộ quá trình parse trong khối `try-catch` cấp độ root. Nếu lỗi root xảy ra, log lỗi ở mức độ `error` và trả về danh sách rỗng (không sập ứng dụng). |
| 2 | **ID giao dịch bị trống hoặc null** | Trường `"id": ""` (chuỗi rỗng), `"id": null`, hoặc không tồn tại thuộc tính `"id"`. | Bỏ qua dòng giao dịch này. ID là trường khóa chính/định danh duy nhất của giao dịch nên không thể bỏ trống. Log warning kèm vị trí lỗi. |
| 3 | **Amount không hợp lệ (Không phải số)** | Trường `"amount": "abc"` (chứa chữ), `"amount": "100.50$"` (chứa ký tự tiền tệ), hoặc `"amount": null`. | Trích xuất giá trị dưới dạng chuỗi, thực hiện loại bỏ ký tự đặc biệt (như `$`, `,`), chuyển đổi sang `BigDecimal`. Nếu lỗi định dạng số hoặc null, log warn và skip dòng đó. |
| 4 | **Amount không hợp lệ (Giá trị <= 0)** | Trường `"amount": -500` hoặc `"amount": 0`. Giao dịch ngân hàng bắt buộc phải có số tiền dương. | So sánh `amount` với `BigDecimal.ZERO`. Nếu `<= 0`, đánh dấu giao dịch không hợp lệ, log warn và bỏ qua dòng này. |
| 5 | **Status không hợp lệ** | Hệ thống cũ gửi các trạng thái khác ngoài `"SUCCESS"` hoặc `"FAILED"` (như `"PENDING"`, `"PROCESSING"`, `"success"` viết thường, hoặc `null`). | Chuẩn hóa chuỗi bằng cách trim khoảng trắng và chuyển sang chữ in hoa (`toUpperCase()`). Nếu giá trị sau chuẩn hóa không thuộc `{"SUCCESS", "FAILED"}`, log warn và skip dòng đó. |
| 6 | **Ngày giao dịch sai định dạng** | Định dạng ngày giờ khác nhau từ hệ thống cũ (ví dụ: `25/06/2026 14:00:00` thay vì chuẩn ISO-8601 `2026-06-25T14:00:00`), hoặc chứa chữ `"N/A"`. | Sử dụng một danh sách các `DateTimeFormatter` phổ biến để parse thử lần lượt. Nếu tất cả các formatter đều thất bại hoặc ngày trống, log warn và skip dòng đó. |
| 7 | **Dữ liệu dư thừa hoặc sai kiểu cấu trúc** | Một dòng giao dịch trong danh sách không phải là một Object JSON mà là một Array hoặc kiểu dữ liệu nguyên thủy (Primitive). | Sử dụng phương pháp đọc cây (`JsonNode`) của Jackson. Kiểm tra `node.isObject()`, nếu không phải object thì skip và log warn ngay lập tức. |

---

## 2. Nội Dung Prompt Tối Ưu Cho AI (System/Senior Developer Prompt)

Dưới đây là prompt tối ưu được thiết kế đầy đủ 4 cấu phần kỹ thuật (Context, Input/Output, Constraints, và Dry-run CoT) để yêu cầu AI sinh mã nguồn:

```text
Bạn đang đóng vai trò là một Senior Java Developer kiêm Lead Architect tại SecureBank. Chúng tôi đang thực hiện tích hợp dữ liệu giao dịch từ hệ thống Core Banking cũ sang hệ thống mới. Nhiệm vụ của bạn là viết một lớp parser có tên là `TransactionParser` để phân tích và chuẩn hóa danh sách giao dịch từ một chuỗi JSON thô.

Hãy thực hiện yêu cầu này theo các chi tiết và ràng buộc kỹ thuật dưới đây:

1. ĐẦU VÀO (INPUT):
- Một chuỗi JSON thô đại diện cho danh sách các giao dịch (JSON Array).
- Ví dụ chuỗi JSON thô có cài cắm các lỗi biên:
  """
  [
    {"id": "TXN001", "amount": 150.75, "status": "SUCCESS", "transactionDate": "2026-06-25T14:30:00"},
    {"id": "", "amount": 200.0, "status": "SUCCESS", "transactionDate": "2026-06-25T14:31:00"},
    {"id": "TXN002", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-06-25T14:32:00"},
    {"id": "TXN003", "amount": -50.0, "status": "SUCCESS", "transactionDate": "2026-06-25T14:33:00"},
    {"id": "TXN004", "amount": 300.5, "status": "PENDING", "transactionDate": "2026-06-25T14:34:00"},
    {"id": "TXN005", "amount": 500.0, "status": "FAILED", "transactionDate": "invalid-date"},
    {"id": "TXN006", "amount": 1000.0, "status": "FAILED", "transactionDate": "2026-06-25 14:35:00"}
  ]
  """

2. ĐẦU RA (OUTPUT):
- Trả về đối tượng `List<TransactionDTO>`. Trong đó, `TransactionDTO` phải là một Java record (Java 17) gồm các trường:
  - `id` (String)
  - `amount` (java.math.BigDecimal)
  - `status` (String)
  - `localDateTime` (java.time.LocalDateTime)

3. RÀNG BUỘC KỸ THUẬT:
- Sử dụng thư viện Jackson `ObjectMapper` của Spring Boot để parse JSON.
- Phải kiểm duyệt dữ liệu biên nghiêm ngặt:
  - `id` không được null hoặc rỗng.
  - Số tiền `amount` phải > 0. Nếu `amount` ở định dạng String hoặc chứa ký tự đặc biệt, hãy xử lý an toàn để trích xuất giá trị số.
  - `status` chỉ nhận "SUCCESS" hoặc "FAILED" (hãy chuyển thành chữ in hoa và trim khoảng trắng trước khi kiểm tra).
  - `transactionDate` phải được parse thành `LocalDateTime` thành công (hỗ trợ nhiều định dạng ngày giờ phổ biến như ISO-8601 hoặc yyyy-MM-dd HH:mm:ss).
- **Yêu cầu quan trọng về Chịu lỗi (Fault Tolerance)**: Nếu một dòng giao dịch cụ thể không hợp lệ hoặc lỗi, chương trình phải ghi nhận lỗi qua log (`log.error` hoặc `log.warn` sử dụng SLF4J), bỏ qua (skip) dòng giao dịch đó và tiếp tục parse các dòng khác trong danh sách, KHÔNG được làm sập (crash) toàn bộ tiến trình đọc.

4. YÊU CẦU DRY-RUN COT (CHAIN OF THOUGHT):
- Trình bày luồng suy luận từng bước (CoT) giải quyết bài toán: bạn sẽ cấu hình ObjectMapper thế nào, duyệt danh sách ra sao và bắt lỗi từng dòng thế nào.
- Phác thảo thuật toán chi tiết (bằng mã giả hoặc mô tả bước).
- Sau đó xuất mã nguồn Java 17 hoàn chỉnh cho `TransactionDTO` record và class `TransactionParser`. Đảm bảo code đạt tiêu chuẩn Clean Code, viết đúng package, sử dụng Lombok `@Slf4j` hoặc Logger của SLF4J.
```

---

## 3. Minh Chứng Chạy Thực Tế (Phản Hồi Của AI)

Dưới đây là toàn bộ text log phản hồi chi tiết từ AI (bao gồm phân tích thuật toán CoT và mã nguồn Java 17 hoàn chỉnh):

***

### [AI Response Log]

#### A. Luồng suy luận từng bước (Chain of Thought - CoT)
Để giải quyết yêu cầu xây dựng parser nhập giao dịch chịu lỗi cao từ Core Banking cũ, tôi sẽ tiếp cận qua các bước sau:

1. **Lựa chọn cơ chế parse**: Thay vì parse trực tiếp toàn bộ chuỗi JSON thành danh sách DTO (ví dụ: `objectMapper.readValue(rawJson, new TypeReference<List<TransactionDTO>>(){})`), phương pháp này sẽ làm sập toàn bộ tiến trình nếu chỉ cần một dòng bị lỗi định dạng (ví dụ `"amount": "abc"` làm Jackson ném ra `JsonParseException`).
2. **Giải pháp an toàn**:
   - Sử dụng `objectMapper.readTree(rawJson)` để đọc chuỗi JSON thành một cấu trúc cây `JsonNode` (đại diện cho mảng các object).
   - Duyệt qua từng `JsonNode` trong mảng đó bằng vòng lặp.
   - Với mỗi `JsonNode` (đại diện cho một dòng giao dịch), ta bọc trong một khối `try-catch` riêng biệt. Nếu có lỗi phát sinh khi kiểm duyệt dữ liệu biên của dòng này, ta sẽ ném ngoại lệ cục bộ, ghi log cảnh báo và tiếp tục lặp sang node tiếp theo.
3. **Các quy tắc kiểm duyệt dữ liệu biên trên mỗi node**:
   - **ID**: Đọc text của trường "id". Nếu trống, null hoặc chỉ chứa khoảng trắng -> log và skip.
   - **Amount**: Đọc text của trường "amount". Cần loại bỏ các ký tự đặc biệt (như kí hiệu tiền tệ hoặc dấu phẩy phân cách phần nghìn) rồi chuyển đổi sang `BigDecimal`. Kiểm tra xem giá trị có lớn hơn 0 không.
   - **Status**: Chuyển đổi trạng thái về chữ in hoa, loại bỏ khoảng trắng dư thừa. Kiểm tra xem có đúng bằng `"SUCCESS"` hoặc `"FAILED"` hay không.
   - **TransactionDate**: Hỗ trợ nhiều định dạng ngày giờ bằng cách sử dụng một mảng các `DateTimeFormatter`. Duyệt qua các định dạng để parse sang `LocalDateTime`. Nếu tất cả đều thất bại -> log và skip.

#### B. Phác thảo thuật toán
```text
Hàm parseTransactions(rawJson):
1. Khởi tạo một danh sách kết quả rỗng `validTransactions`.
2. Kiểm tra nếu rawJson rỗng hoặc null -> Log warn và trả về danh sách rỗng.
3. Thử parse `rawJson` thành `JsonNode rootNode` bằng `objectMapper.readTree()`.
   - Nếu lỗi xảy ra ở bước này -> Log error (JSON lỗi cú pháp tổng thể) và trả về danh sách rỗng.
4. Kiểm tra nếu `rootNode` không phải là ArrayNode -> Log error và trả về danh sách rỗng.
5. Duyệt qua từng `JsonNode node` tại chỉ số `index` từ `0` đến `size - 1`:
   Thực hiện trong khối Try-Catch:
     a. Lấy giá trị ID:
        - Nếu null hoặc rỗng -> Log warn và bỏ qua.
     b. Lấy giá trị Amount:
        - Nếu null hoặc rỗng -> Log warn và bỏ qua.
        - Chuyển thành String, xóa bỏ ký tự thừa (như $, ,). Chuyển sang BigDecimal.
        - Nếu BigDecimal <= 0 -> Log warn và bỏ qua.
     c. Lấy giá trị Status:
        - Nếu null hoặc rỗng -> Log warn và bỏ qua.
        - Chuẩn hóa thành chữ in hoa và trim khoảng trắng.
        - Nếu không thuộc {"SUCCESS", "FAILED"} -> Log warn và bỏ qua.
     d. Lấy giá trị TransactionDate:
        - Nếu null hoặc rỗng -> Log warn và bỏ qua.
        - Thử parse với các formatters: [ISO_LOCAL_DATE_TIME, "yyyy-MM-dd HH:mm:ss", "dd/MM/yyyy HH:mm:ss"].
        - Nếu không thành công -> Log warn và bỏ qua.
     e. Tạo đối tượng TransactionDTO và thêm vào danh sách `validTransactions`.
   Catch Exception:
     - Log error chi tiết lỗi tại dòng `index` và tiếp tục vòng lặp.
6. Trả về `validTransactions`.
```

#### C. Mã nguồn Java 17 Hoàn Chỉnh

##### 1. Record `TransactionDTO` (TransactionDTO.java)
```java
package com.securebank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

/**
 * Data Transfer Object đại diện cho một giao dịch hợp lệ sau khi được chuẩn hóa.
 * Sử dụng Java record (Java 17+) đảm bảo tính bất biến (Immutability).
 */
public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}
```

##### 2. Class `TransactionParser` (TransactionParser.java)
```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.dto.TransactionDTO;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

/**
 * Lớp chịu trách nhiệm parse và chuẩn hóa danh sách giao dịch từ chuỗi JSON thô.
 * Đảm bảo tính chịu lỗi cao và kiểm duyệt biên chặt chẽ.
 */
@Slf4j
@Component
public class TransactionParser {

    private final ObjectMapper objectMapper;

    // Định nghĩa các định dạng ngày giờ phổ biến từ hệ thống cũ
    private static final List<DateTimeFormatter> DATE_FORMATTERS = List.of(
            DateTimeFormatter.ISO_LOCAL_DATE_TIME, // yyyy-MM-dd'T'HH:mm:ss
            DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"),
            DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss")
    );

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    /**
     * Parse chuỗi JSON thô thành danh sách các TransactionDTO hợp lệ.
     *
     * @param rawJson Chuỗi JSON thô đầu vào
     * @return Danh sách các giao dịch đã qua kiểm duyệt biên
     */
    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.strip().isEmpty()) {
            log.warn("Input raw JSON string is null or empty. Returning empty list.");
            return validTransactions;
        }

        try {
            // Bước 1: Parse toàn bộ JSON thành cây node
            JsonNode rootNode = objectMapper.readTree(rawJson);

            // Kiểm tra cấu trúc root phải là mảng JSON
            if (!rootNode.isArray()) {
                log.error("Invalid JSON structure: Root element is not a JSON Array.");
                return validTransactions;
            }

            // Bước 2: Duyệt từng phần tử giao dịch
            int index = 0;
            for (JsonNode transactionNode : rootNode) {
                try {
                    TransactionDTO dto = parseAndValidateNode(transactionNode, index);
                    if (dto != null) {
                        validTransactions.add(dto);
                    }
                } catch (Exception e) {
                    // Xử lý lỗi cục bộ cho từng dòng mà không dừng luồng chính
                    log.error("Unexpected error parsing transaction node at index {}: {}", index, e.getMessage());
                }
                index++;
            }

        } catch (Exception e) {
            // Lỗi cú pháp JSON tổng thể (ví dụ: chuỗi bị khuyết, lỗi ngoặc)
            log.error("Failed to parse the root JSON structure due to syntax error: {}", e.getMessage(), e);
        }

        log.info("Parsing completed. Total parsed: {}. Valid transactions: {}", rootNode != null && rootNode.isArray() ? rootNode.size() : 0, validTransactions.size());
        return validTransactions;
    }

    /**
     * Kiểm duyệt và parse một JsonNode đơn lẻ thành TransactionDTO.
     */
    private TransactionDTO parseAndValidateNode(JsonNode node, int index) {
        // 1. Kiểm tra cấu trúc Node
        if (node == null || node.isNull() || !node.isObject()) {
            log.warn("Skipping transaction at index {}: node is not a valid JSON Object.", index);
            return null;
        }

        // 2. Validate ID giao dịch
        JsonNode idNode = node.get("id");
        if (idNode == null || idNode.isNull() || idNode.asText().strip().isEmpty()) {
            log.warn("Skipping transaction at index {}: 'id' is missing, null, or empty.", index);
            return null;
        }
        String id = idNode.asText().strip();

        // 3. Validate Amount (Số tiền)
        JsonNode amountNode = node.get("amount");
        if (amountNode == null || amountNode.isNull()) {
            log.warn("Skipping transaction (ID: {}): 'amount' is missing or null.", id);
            return null;
        }
        
        BigDecimal amount;
        try {
            String amountStr = amountNode.asText().strip();
            // Xử lý loại bỏ ký tự tiền tệ đặc biệt hoặc dấu phẩy phân cách nếu có
            amountStr = amountStr.replace("$", "").replace(",", "");
            amount = new BigDecimal(amountStr);
        } catch (NumberFormatException e) {
            log.warn("Skipping transaction (ID: {}): 'amount' value '{}' is not a valid number.", id, amountNode.asText());
            return null;
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.warn("Skipping transaction (ID: {}): 'amount' must be greater than zero. Found: {}", id, amount);
            return null;
        }

        // 4. Validate Status (Trạng thái)
        JsonNode statusNode = node.get("status");
        if (statusNode == null || statusNode.isNull()) {
            log.warn("Skipping transaction (ID: {}): 'status' is missing or null.", id);
            return null;
        }
        String status = statusNode.asText().strip().toUpperCase();
        if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
            log.warn("Skipping transaction (ID: {}): invalid 'status' value '{}'. Only 'SUCCESS' or 'FAILED' is accepted.", id, statusNode.asText());
            return null;
        }

        // 5. Validate Transaction Date
        JsonNode dateNode = node.get("transactionDate");
        if (dateNode == null || dateNode.isNull() || dateNode.asText().strip().isEmpty()) {
            log.warn("Skipping transaction (ID: {}): 'transactionDate' is missing or null.", id);
            return null;
        }

        String dateStr = dateNode.asText().strip();
        LocalDateTime localDateTime = attemptParseDateTime(dateStr);
        if (localDateTime == null) {
            log.warn("Skipping transaction (ID: {}): unable to parse 'transactionDate' '{}' with available formatters.", id, dateStr);
            return null;
        }

        return new TransactionDTO(id, amount, status, localDateTime);
    }

    /**
     * Thử thách phân tích chuỗi ngày tháng bằng danh sách các Formatter định nghĩa trước.
     */
    private LocalDateTime attemptParseDateTime(String dateStr) {
        for (DateTimeFormatter formatter : DATE_FORMATTERS) {
            try {
                return LocalDateTime.parse(dateStr, formatter);
            } catch (DateTimeParseException ignored) {
                // Tiếp tục thử định dạng tiếp theo
            }
        }
        return null;
    }
}
```
***
