###### **1. Phân tích các điểm vi phạm Clean Code**



If-else lồng nhau sâu: Có tới 5 cấp lồng nhau, khó đọc và khó bảo trì

Tên hàm không rõ nghĩa: calc() không mô tả rõ chức năng

Tên biến mơ hồ: list, a, total chưa thể hiện đầy đủ ý nghĩa nghiệp vụ

Null checking thủ công: Nhiều lớp kiểm tra null gây rối luồng xử lý

Không ghi log: Không theo dõi được quá trình tính toán

Chưa tận dụng Java 17: Vẫn dùng vòng lặp truyền thống

Khó mở rộng: Logic nghiệp vụ bị nhồi vào một phương thức lớn

Chưa phù hợp Spring Boot: Thiếu annotation giao dịch chỉ đọc



###### **2. Chuỗi Prompt Refinement Chain**



Vòng 1 - Robustness \& Clean Code



Bạn là Senior Java Developer và Clean Code Reviewer.



Hãy refactor đoạn code Java dưới đây.



Mục tiêu:



Loại bỏ toàn bộ if-else lồng nhau bằng Guard Clauses hoặc Return Early.

Đổi tên method và biến theo chuẩn Clean Code.

Giữ nguyên nghiệp vụ hiện tại.

Tách các điều kiện kiểm tra thành các biểu thức dễ đọc.

Không thay đổi kết quả đầu ra.



Đầu ra gồm:



Phân tích các vấn đề Clean Code.

Mã nguồn sau khi refactor.

Giải thích các thay đổi đã thực hiện.



Vòng 2 - Maintainability \& OOP



Tiếp tục cải tiến phiên bản code vừa refactor.



Yêu cầu:



Chuyển toàn bộ vòng lặp sang Java 17 Stream API.

Tối ưu khả năng đọc và bảo trì.

Nếu class hoạt động trong Spring Boot:

thêm @Service

thêm @Transactional(readOnly = true)

Tạo hằng số ACTIVE\_STATUS thay cho Magic String.

Giữ nguyên toàn bộ nghiệp vụ.



Đầu ra:



Giải thích lợi ích của Stream API.

Mã nguồn hoàn chỉnh sau khi cải tiến.



Vòng 3 - Logging \& Context Tuning



Tiếp tục cải tiến phiên bản hiện tại.



Yêu cầu:



Tích hợp Lombok @Slf4j.

Ghi log.info:

Số lượng account được duyệt.

Chi nhánh đang tính toán.

Giá trị activeOnly.

Tổng số dư cuối cùng.

Đảm bảo code đạt mức Production-ready.

Tuân thủ Java 17, Spring Boot và Clean Architecture.

Bổ sung comment ngắn cho các đoạn quan trọng.



Đầu ra:



Tóm tắt các thay đổi.

Mã nguồn cuối cùng hoàn chỉnh.



###### **3. Minh chứng phản hồi AI ở vòng cuối**

LedgerBalanceCalculator.java

package com.securebank.ledger.service;



import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



import java.util.List;

import java.util.Objects;



@Slf4j

@Service

@Transactional(readOnly = true)

public class LedgerBalanceCalculator {



&#x20;   private static final String ACTIVE\_STATUS = "ACTIVE";



&#x20;   /\*\*

&#x20;    \* Tính tổng số dư của các tài khoản thuộc chi nhánh.

&#x20;    \*/

&#x20;   public double calculateBranchBalance(

&#x20;           List<Account> accounts,

&#x20;           String branchName,

&#x20;           boolean activeOnly

&#x20;   ) {



&#x20;       if (accounts == null || accounts.isEmpty()) {



&#x20;           log.info(

&#x20;                   "No accounts found. Branch={}, activeOnly={}",

&#x20;                   branchName,

&#x20;                   activeOnly

&#x20;           );



&#x20;           return 0;

&#x20;       }



&#x20;       long processedAccounts = accounts.stream()

&#x20;               .filter(Objects::nonNull)

&#x20;               .count();



&#x20;       double totalBalance = accounts.stream()

&#x20;               .filter(Objects::nonNull)

&#x20;               .filter(account ->

&#x20;                       branchName.equals(account.getBranch()))

&#x20;               .filter(account ->

&#x20;                       !activeOnly ||

&#x20;                       ACTIVE\_STATUS.equals(account.getStatus()))

&#x20;               .filter(account ->

&#x20;                       account.getBalance() > 0)

&#x20;               .mapToDouble(Account::getBalance)

&#x20;               .sum();



&#x20;       log.info(

&#x20;               "Balance calculation completed. Branch={}, activeOnly={}, processedAccounts={}, totalBalance={}",

&#x20;               branchName,

&#x20;               activeOnly,

&#x20;               processedAccounts,

&#x20;               totalBalance

&#x20;       );



&#x20;       return totalBalance;

&#x20;   }

}

Kết quả sau 3 vòng Refinement

Vòng 1

Xóa if lồng nhau.

Đổi tên biến và method rõ nghĩa.

Áp dụng Guard Clauses.

Vòng 2

Chuyển sang Java 17 Stream API.

Bổ sung @Service.

Bổ sung @Transactional(readOnly = true).

Loại bỏ Magic String.

Vòng 3

Thêm @Slf4j.

Log số lượng tài khoản xử lý.

Log chi nhánh, trạng thái activeOnly.

Log tổng số dư.

Đạt mức Production-ready và dễ bảo trì hơn đáng kể.

