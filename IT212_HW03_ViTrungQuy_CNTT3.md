Chào bạn, đây là một bài tập thực tế rất điển hình trong quá trình Code Review. Đoạn code "chạy được ở nhánh Happy Path" của lập trình viên tập sự chứa đựng những rủi ro chết người có thể làm sập hoặc sai lệch dữ liệu của cả một hệ thống tài chính.

Dưới đây là phần phân tích chi tiết, thiết kế chuỗi Prompt cải tiến và mã nguồn tối ưu cuối cùng.

1. Phân tích các lỗ hổng nghiêm trọng của đoạn mã gốc
Đoạn code ban đầu mắc phải những lỗi chí mạng sau khi đưa lên môi trường Production:

Vấn đề Transaction (Tính nguyên tử - Atomicity): Hàm thiếu Annotation @Transactional. Nếu dòng accountRepository.save(from) thành công, nhưng dòng accountRepository.save(to) ném ra lỗi (ví dụ: mất kết nối DB, timeout), tiền của người gửi đã bị trừ nhưng người nhận không nhận được. Số tiền đó sẽ "bốc hơi" khỏi hệ thống, phá vỡ tính nhất quán dữ liệu.

Validation dữ liệu đầu vào:

Không kiểm tra số tiền amount: Người dùng có thể truyền số âm (ví dụ: chuyển -1000$). Lúc này logic from.getBalance() - (-1000) sẽ biến thành cộng tiền cho người gửi và trừ tiền người nhận. Đây là một lỗ hổng bảo mật tồi tệ.

Không kiểm tra số dư (Insufficient Balance): Người gửi có thể chuyển số tiền lớn hơn số dư họ đang có, dẫn đến việc tài khoản bị âm tiền vô lý.

Vấn đề Exception (Lỗi Null Pointer): Việc dùng .orElse(null) là một quả bom nổ chậm. Nếu fromAccountId không tồn tại, biến from sẽ là null. Khi gọi from.setBalance(), hệ thống sẽ lập tức văng lỗi NullPointerException (NPE) và gián đoạn luồng xử lý mà không có thông báo rõ ràng nào cho Client.

Vấn đề Logging: Không có bất kỳ dòng log nào. Trong hệ thống ngân hàng, việc tracking dấu vết (ai chuyển, chuyển bao nhiêu, thành công hay thất bại vì lý do gì) là bắt buộc để đối soát (reconciliation).

Vấn đề Kiểu dữ liệu (Bổ sung): Sử dụng double cho hệ thống tiền tệ là sai lầm cơ bản vì sẽ dẫn đến sai số làm tròn số thực. Cần phải sử dụng BigDecimal.

2. Thiết kế chuỗi Prompt Cải tiến đầu ra (3 Vòng)
Để hướng dẫn AI nâng cấp đoạn code này dần dần, đảm bảo AI hiểu rõ từng lớp kiến trúc, chúng ta sử dụng chuỗi 3 Prompt sau:

Vòng 1 (Robustness - Xử lý tính mạnh mẽ & Ràng buộc logic)

"Tôi có đoạn code Java chuyển tiền bị thiếu các bước kiểm tra an toàn. Hãy refactor lại hàm transfer này. Yêu cầu:

Thay đổi kiểu dữ liệu của amount và balance từ double sang BigDecimal để tránh sai số tiền tệ.

Kiểm tra fromAccountId và toAccountId có tồn tại không, nếu không ném ra AccountNotFoundException.

Kiểm tra số tiền chuyển amount phải lớn hơn 0, nếu không ném ra InvalidAmountException.

Kiểm tra số dư của tài khoản gửi có đủ để chuyển không, nếu không ném ra InsufficientBalanceException.
Chỉ cần viết logic kiểm tra và logic tính toán, chưa cần thêm Framework."

Vòng 2 (Maintainability/Clean Code - Đảm bảo ACID và Tracking)

"Rất tốt. Bây giờ hãy nâng cấp đoạn code từ Vòng 1 để tích hợp với Spring Boot và các tiêu chuẩn Clean Code:

Thêm annotation @Transactional vào phương thức để đảm bảo tính nguyên tử (Atomicity) của giao dịch DB.

Sử dụng thư viện Lombok (@Slf4j cho class và @RequiredArgsConstructor cho Dependency Injection thay vì @Autowired hay tiêm thủ công).

Thêm các dòng log chuyên nghiệp: Log info trước khi bắt đầu và sau khi hoàn thành giao dịch; log error nếu có Exception xảy ra. Không cần sinh code của các class Exception, chỉ tập trung vào AccountService."

Vòng 3 (Context-specific Tuning - Chuẩn hóa đầu ra và Unit Test)

"Hoàn hảo. Ở bước cuối cùng này, hãy chuẩn hóa đầu ra và viết Test. Yêu cầu:

Hàm transfer không trả về void nữa. Hãy tạo một record TransactionResult(boolean success, String message, String transactionId) và trả về đối tượng này khi giao dịch thành công.

Viết một Unit Test bằng JUnit 5 và Mockito (@ExtendWith(MockitoExtension.class)) cho class AccountService vừa tạo. Chỉ cần viết 1 test case duy nhất kiểm tra kịch bản: Giao dịch thất bại và ném ra InsufficientBalanceException do tài khoản nguồn không đủ số dư."

3. Mã nguồn Java và Test Case do AI sinh ra (Sau Vòng 3)
Dưới đây là mã nguồn hoàn chỉnh đã được thiết kế lại dựa trên chuỗi Prompt, đảm bảo sẵn sàng cho môi trường Production.

AccountService.java (Code chính)
Java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        String transactionId = UUID.randomUUID().toString();
        log.info("Starting transaction [{}]: Transfer {} from Account {} to Account {}", 
                 transactionId, amount, fromAccountId, toAccountId);

        // 1. Kiểm tra số tiền hợp lệ
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.error("Transaction [{}]: Invalid transfer amount: {}", transactionId, amount);
            throw new InvalidAmountException("Transfer amount must be greater than zero");
        }

        // 2. Lấy tài khoản và kiểm tra tồn tại (Chặn NullPointerException)
        Account fromAccount = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> {
                    log.error("Transaction [{}]: Source account {} not found", transactionId, fromAccountId);
                    return new AccountNotFoundException("Source account not found: " + fromAccountId);
                });

        Account toAccount = accountRepository.findById(toAccountId)
                .orElseThrow(() -> {
                    log.error("Transaction [{}]: Destination account {} not found", transactionId, toAccountId);
                    return new AccountNotFoundException("Destination account not found: " + toAccountId);
                });

        // 3. Kiểm tra số dư khả dụng
        if (fromAccount.getBalance().compareTo(amount) < 0) {
            log.error("Transaction [{}]: Insufficient balance in account {}. Current balance: {}, Transfer amount: {}", 
                      transactionId, fromAccountId, fromAccount.getBalance(), amount);
            throw new InsufficientBalanceException("Insufficient balance to complete the transfer");
        }

        // 4. Thực hiện trừ/cộng tiền (Sử dụng BigDecimal an toàn)
        fromAccount.setBalance(fromAccount.getBalance().subtract(amount));
        toAccount.setBalance(toAccount.getBalance().add(amount));

        // 5. Lưu xuống DB (Được bảo vệ bởi @Transactional)
        accountRepository.save(fromAccount);
        accountRepository.save(toAccount);

        log.info("Transaction [{}] completed successfully", transactionId);
        return new TransactionResult(true, "Transfer successful", transactionId);
    }
}

// Các class phụ trợ được định nghĩa nhanh để code không báo lỗi
record TransactionResult(boolean success, String message, String transactionId) {}
class AccountNotFoundException extends RuntimeException { public AccountNotFoundException(String msg) { super(msg); } }
class InvalidAmountException extends RuntimeException { public InvalidAmountException(String msg) { super(msg); } }
class InsufficientBalanceException extends RuntimeException { public InsufficientBalanceException(String msg) { super(msg); } }
AccountServiceTest.java (JUnit 5 Test)
Java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void testTransfer_ThrowsInsufficientBalanceException() {
        // Arrange
        Long fromAccountId = 1L;
        Long toAccountId = 2L;
        BigDecimal transferAmount = new BigDecimal("5000.00");

        Account mockFromAccount = new Account();
        mockFromAccount.setId(fromAccountId);
        mockFromAccount.setBalance(new BigDecimal("1000.00")); // Số dư chỉ có 1000, ít hơn 5000

        Account mockToAccount = new Account();
        mockToAccount.setId(toAccountId);
        mockToAccount.setBalance(new BigDecimal("2000.00"));

        // Mock repository behavior
        when(accountRepository.findById(fromAccountId)).thenReturn(Optional.of(mockFromAccount));
        when(accountRepository.findById(toAccountId)).thenReturn(Optional.of(mockToAccount));

        // Act & Assert
        InsufficientBalanceException exception = assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(fromAccountId, toAccountId, transferAmount)
        );

        // Verify exception message
        assertEquals("Insufficient balance to complete the transfer", exception.getMessage());

        // Verify that save was NEVER called (đảm bảo không có record nào bị ghi sai xuống DB)
        verify(accountRepository, never()).save(any(Account.class));
    }
}
