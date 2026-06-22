# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

---

# Đáp án lựa chọn: Phương án B

---

# 1. Phân tích lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì áp dụng đúng kỹ thuật **Chain-of-thought Prompting (Prompt suy luận theo từng bước)** kết hợp với đầy đủ 5 thành phần của một Prompt hiệu quả:

- Role (Vai trò)
- Goal (Mục tiêu)
- Context (Ngữ cảnh)
- Constraint (Ràng buộc)
- Format (Định dạng)

Bài toán tính thuế thu nhập cá nhân là một bài toán có nhiều bước xử lý:

1. Tính tổng thu nhập.
2. Trừ các khoản giảm trừ.
3. Xác định thu nhập tính thuế.
4. Áp dụng từng bậc thuế lũy tiến.
5. Làm tròn và trả về kết quả.

Nếu chỉ yêu cầu AI viết code ngay, nguy cơ xảy ra:

- Sai công thức.
- Sai ranh giới giữa các bậc thuế.
- Sai kiểu dữ liệu tiền tệ.

Phương án B yêu cầu AI phân tích trước khi sinh code giúp giảm lỗi logic.

---

# 2. Phân tích 5 thành phần Prompt trong phương án B

## 1. Role (Vai trò)

Nội dung:

```text
Hãy đóng vai trò là một Java Developer chuyên nghiệp
kiêm chuyên gia tài chính.
```

Thành phần này giúp AI hiểu:

- Không chỉ cần viết code.
- Cần hiểu nghiệp vụ tài chính.
- Cần quan tâm độ chính xác của phép tính tiền.

Nếu thiếu Role, AI có thể tạo code chạy được nhưng không đúng nghiệp vụ thuế.

---

# 2. Goal (Mục tiêu)

Nội dung:

```text
Viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến
dựa trên thu nhập chịu thuế.
```

Mục tiêu rõ ràng giúp AI tập trung vào:

- Tính thuế.
- Xử lý giảm trừ.
- Áp dụng biểu thuế từng phần.

Không chỉ tạo một hàm tính toán đơn giản.

---

# 3. Context (Ngữ cảnh)

Prompt cung cấp:

```text
- Giảm trừ bản thân 11 triệu.
- Người phụ thuộc 4.4 triệu/người.
- Bảo hiểm 10.5%.
- Các bậc thuế từ 5% đến 35%.
```

Nhờ có ngữ cảnh, AI biết:

- Công thức cần áp dụng.
- Các mốc thuế.
- Cách tính thu nhập chịu thuế.

Nếu không có Context, AI có thể tự đoán biểu thuế gây sai lệch.

---

# 4. Constraint (Ràng buộc)

Các ràng buộc quan trọng:

```text
Sử dụng Java 17.
Dùng BigDecimal để tránh sai số.
```

Đây là phần rất quan trọng trong bài toán tài chính.

Không nên dùng:

```java
double
```

vì có thể xảy ra lỗi:

```text
0.1 + 0.2 = 0.30000000000000004
```

BigDecimal giúp:

- Chính xác số tiền.
- Kiểm soát làm tròn.
- An toàn trong hệ thống thực tế.

---

# 5. Format (Định dạng)

Prompt yêu cầu:

```text
Không viết code ngay.
Phân tích từng bước.
Dry-run ví dụ.
Sau đó sinh code Java.
```

Đây là kỹ thuật Chain-of-thought.

AI phải thực hiện:

1. Phân tích.
2. Kiểm tra công thức.
3. Chạy thử.
4. Viết code.

Giúp giảm lỗi hơn so với việc sinh code ngay.

---

# 3. Vì sao Chain-of-thought phù hợp với bài toán này?

Tính thuế là bài toán nhiều tầng.

Ví dụ:

Thu nhập:

```text
30.000.000 VND
```

Người phụ thuộc:

```text
1 người
```

Giảm trừ:

```text
11.000.000 + 4.400.000
= 15.400.000
```

Thu nhập chịu thuế:

```text
30.000.000 - 15.400.000
= 14.600.000
```

Sau đó phải chia theo từng bậc:

- 5 triệu đầu.
- Phần vượt 5 triệu.
- Phần vượt 10 triệu.

Việc yêu cầu AI suy luận từng bước giúp phát hiện sai sót trước khi sinh code.

---

# 4. Phân tích phương án A

Nội dung:

```text
Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến
theo biểu thuế Việt Nam hiện hành.
Hãy tối ưu nhất.
```

Phương án A chưa tốt vì thiếu nhiều thành phần.

---

## Thiếu Context

Không cung cấp:

- Mức giảm trừ.
- Các bậc thuế.
- Cách tính.

AI phải tự suy đoán.

Nguy cơ:

- Dùng sai biểu thuế.
- Sai nghiệp vụ.

---

## Thiếu Constraint

Không yêu cầu:

```text
BigDecimal
```

AI có thể dùng:

```java
double
```

gây sai số tiền tệ.

---

## Thiếu Format

Không yêu cầu:

- Phân tích trước.
- Dry-run.

AI có thể sinh code ngay và bỏ qua kiểm tra logic.

---

# 5. Phân tích phương án C

Nội dung:

```text
Dùng Java Stream API song song để tính toán cực nhanh.
```

Phương án C không phù hợp.

---

## Sai hướng giải quyết

Bài toán tính thuế là bài toán logic tuần tự.

Các bước:

- Trừ giảm trừ.
- Chia bậc thuế.
- Tính từng phần.

Không phù hợp với:

```text
Parallel Stream
```

---

## Không tập trung vào độ chính xác

Stream không giải quyết:

- Sai số tiền.
- Sai công thức.
- Sai ranh giới thuế.

---

## Thiếu ràng buộc tài chính

Không yêu cầu:

```text
BigDecimal
```

nên có nguy cơ sinh code không an toàn.

---

# 6. Mã nguồn Java hoàn chỉnh do AI sinh ra

```java
import java.math.BigDecimal;
import java.math.RoundingMode;


public class PersonalIncomeTaxCalculator {


    private static final BigDecimal SELF_DEDUCTION =
            new BigDecimal("11000000");


    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");


    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");



    public BigDecimal calculateTax(
            BigDecimal income,
            int dependents,
            boolean hasInsurance) {


        if (income == null ||
            income.compareTo(BigDecimal.ZERO) <= 0) {

            return BigDecimal.ZERO;
        }



        BigDecimal insurance =
                hasInsurance
                ? income.multiply(INSURANCE_RATE)
                : BigDecimal.ZERO;



        BigDecimal taxableIncome =
                income
                .subtract(SELF_DEDUCTION)
                .subtract(
                    DEPENDENT_DEDUCTION
                    .multiply(
                        BigDecimal.valueOf(dependents)
                    )
                )
                .subtract(insurance);



        if (taxableIncome.compareTo(
                BigDecimal.ZERO) <= 0) {

            return BigDecimal.ZERO;
        }



        return calculateProgressiveTax(
                taxableIncome
        );

    }




    private BigDecimal calculateProgressiveTax(
            BigDecimal income) {


        BigDecimal tax =
                BigDecimal.ZERO;



        BigDecimal remain = income;



        BigDecimal fiveMillion =
                new BigDecimal("5000000");


        BigDecimal tenMillion =
                new BigDecimal("10000000");


        BigDecimal eighteenMillion =
                new BigDecimal("18000000");



        if(remain.compareTo(fiveMillion) <= 0){

            return remain
                    .multiply(
                        new BigDecimal("0.05")
                    );

        }



        tax = tax.add(
                fiveMillion.multiply(
                    new BigDecimal("0.05")
                )
        );


        remain =
        remain.subtract(fiveMillion);



        if(remain.compareTo(tenMillion) <= 0){

            return tax.add(
                    remain.multiply(
                        new BigDecimal("0.10")
                    )
            );

        }



        tax = tax.add(
                tenMillion.subtract(fiveMillion)
                .multiply(
                    new BigDecimal("0.10")
                )
        );


        remain =
        remain.subtract(
                tenMillion.subtract(fiveMillion)
        );



        tax = tax.add(
                remain.multiply(
                    new BigDecimal("0.15")
                )
        );



        return tax.setScale(
                0,
                RoundingMode.HALF_UP
        );

    }

}
```

---

# 7. Kết luận

Phương án B là lựa chọn đúng vì:

- Có đầy đủ 5 thành phần Prompt.
- Áp dụng Chain-of-thought.
- Có phân tích trước khi code.
- Có kiểm tra bằng ví dụ.
- Có ràng buộc BigDecimal đảm bảo chính xác tài chính.

Các phương án A và C thiếu ngữ cảnh, thiếu ràng buộc và dễ tạo ra code sai nghiệp vụ.