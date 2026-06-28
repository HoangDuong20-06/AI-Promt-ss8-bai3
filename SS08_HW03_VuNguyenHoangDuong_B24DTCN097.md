BÀI 3: Thực hành Refactor Clean Code – Refinement Process
1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã LedgerBalanceCalculator tồn tại nhiều vấn đề về chất lượng mã nguồn:

1. Biến đặt tên không rõ nghĩa
calc() không mô tả rõ chức năng.
list nên đổi thành accounts.
a nên đổi thành account.
total có thể đổi thành totalBalance.

Việc đặt tên ngắn làm giảm khả năng đọc hiểu.

2. If-else lồng nhau quá sâu

Code có tới 6 cấp lồng nhau.

if(list != null){
    for(...){
        if(a != null){
            if(...){
                if(activeOnly){
                    if(...){
                        if(...){

Đây là dấu hiệu của Arrow Code (mũi tên sang phải), rất khó đọc và khó bảo trì.

3. Thiếu Guard Clause (Return Early)

Thay vì

if(list != null){
    ...
}

nên

if(accounts == null || accounts.isEmpty()){
    return 0;
}

Giúp giảm mức lồng.

4. Hard-code String
"ACTIVE"

Không nên hard-code.

Nên dùng

AccountStatus.ACTIVE

hoặc

private static final String ACTIVE_STATUS = "ACTIVE";
5. Không sử dụng Stream API

Java 17 khuyến khích dùng Stream để:

filter
map
sum

giúp code ngắn và rõ hơn.

6. Không có Logging

Nếu dữ liệu sai hoặc số lượng tài khoản lớn thì hoàn toàn không có log.

Khó theo dõi khi chạy Production.

7. Không có Annotation Spring

Nếu đây là Service trong Spring Boot thì nên có

@Transactional(readOnly = true)

để tối ưu transaction.

8. Không tách điều kiện

Các điều kiện

branch
status
balance

đều viết trực tiếp trong vòng lặp.

Nên chuyển thành các predicate hoặc stream filter.

2. Chuỗi Prompt Refinement (3 vòng)
Vòng 1 – Robustness & Clean Code
Bạn là Senior Java Software Engineer.

Hãy refactor class LedgerBalanceCalculator theo nguyên tắc Clean Code.

Yêu cầu:

- Loại bỏ toàn bộ if-else lồng nhau bằng Guard Clauses hoặc Return Early.
- Đổi tên biến theo đúng chuẩn Clean Code.
- Tách các điều kiện kiểm tra thành các biểu thức rõ ràng.
- Giữ nguyên nghiệp vụ.
- Không thay đổi kết quả tính toán.
- Mã nguồn phải dễ đọc và dễ bảo trì.
Vòng 2 – Maintainability & OOP
Tiếp tục cải tiến đoạn code đã refactor.

Yêu cầu:

- Chuyển toàn bộ vòng lặp sang Java 17 Stream API.
- Viết code ngắn gọn nhưng vẫn dễ đọc.
- Nếu class dùng trong Spring Boot hãy thêm:

@Transactional(readOnly = true)

- Không thay đổi business logic.
- Tuân thủ SOLID và Clean Code.
Vòng 3 – Logging & Context Tuning
Tiếp tục tối ưu đoạn code.

Yêu cầu:

- Thêm Lombok @Slf4j.
- Log số lượng Account được duyệt.
- Log tổng số dư sau khi tính.

Ví dụ:

log.info("Processed {} accounts", accountCount);

log.info("Total balance: {}", totalBalance);

- Chỉ dùng log.info().
- Trả về phiên bản Production-ready hoàn chỉnh.
3. Minh chứng chạy thực tế (Phản hồi cuối cùng của AI)
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Slf4j
@Service
@Transactional(readOnly = true)
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    public double calculateTotalBalance(
            List<Account> accounts,
            String branch,
            boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("Processed 0 accounts");
            log.info("Total balance: 0.0");
            return 0;
        }

        long accountCount = accounts.stream()
                .filter(account -> account != null)
                .count();

        double totalBalance = accounts.stream()
                .filter(account -> account != null)
                .filter(account -> branch.equals(account.getBranch()))
                .filter(account ->
                        !activeOnly ||
                        ACTIVE_STATUS.equals(account.getStatus()))
                .map(Account::getBalance)
                .filter(balance -> balance > 0)
                .mapToDouble(Double::doubleValue)
                .sum();

        log.info("Processed {} accounts", accountCount);
        log.info("Total balance: {}", totalBalance);

        return totalBalance;
    }
}
Kết quả sau khi Refactor
Tiêu chí	Trước	Sau
If lồng nhau	6 cấp	Không còn
Guard Clause	✗	✓
Clean Code Naming	✗	✓
Stream API Java 17	✗	✓
Spring @Transactional	✗	✓
Logging (@Slf4j)	✗	✓
Production-ready	Chưa	Đạt
Maintainability	Thấp	Cao
Readability	Khó đọc	Dễ đọc