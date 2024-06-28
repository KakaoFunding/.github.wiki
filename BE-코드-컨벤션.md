## 네이밍 컨벤션
---
### **변수, 메소드, 인스턴스**

변수, 메소드, 인스턴스를 작성할 때는 기본적으로 “Camel Case(카멜 케이스)”를 사용합니다.

```java
ex) camelCase
```

### **변수명 작성**

변수명을 작성할 때는 “lower CamelCase(소문자 카멜 케이스)”를 사용합니다. 

```java
Reservation reservation;
Queue<Integer> queue = new PriorityQueue<>();
```

메소드 블록 범위 이상의 생명 주기를 가지는 변수에는 1글자 이름을 사용하지 않습니다.

```java
Reservation r = new Reservation(); // (x)
Reservation reservation = new Reservation(); // (o)
```

반복문(`for` , `while`)의 인덱스나 람다 표현식의 파라미터 등의 짧은 범위의 임시 변수에는 관례적으로 1글자 변수명을 사용할 수 있습니다.

```java
int max = Arrays.stream(intArray).
						boxed().map(e -> 2 * e + 1).
						max(Integer::compareTo).
						get();

for (int e : intArray) {
    ...
}
```

### **메소드명 작성**

메소드명을 작성할 때는 동사 + 명사 형태로 구성합니다.

```java
void int getTotalAmount() { ... }
```

### **Class, Constructor**

Class, Constructor를 작성할 때는 “Pascal Case(=upper 카멜 케이스)”를 사용합니다.

```java
public class CamelCase { ... }
```

### **글자의 길이**

글자의 길이는 20자 이내로 제한합니다. 4단어 이상이 들어가거나, 부득이하게 20자 이상이 되는 경우 팀원과 상의를 거칩니다.

### **Flag로 사용되는 변수**

플래그(Flag)란 ‘깃발’이란 의미이지만, 프로그래밍에서는 ‘상태를 기록하고 처리 흐름을 제어하기 위한 `boolean` 변수’를 의미합니다.

이러한 변수는 조동사 + flag 종류로 구성됩니다.

```java
ex) isNum, hasNum
```

### **약칭의 사용**

약어는 가능하면 사용하지 않습니다. 길이 초과 등 부득이하게 약어가 필요한 상황에서는 팀원과의 상의를 거친 후 결정합니다.

```java
int idx; // (x)
int index; // (o)

int cnt; // (x)
int count; // (o)
```

### 추상체, 구현체의 작명

추상체(인터페이스)를 구현하는 구현체(구현 클래스)명은 `(인터페이스명) + Impl` 입니다. 이 경우엔 약칭의 사용을 허용합니다.

```java
public interface PaymentController {
   ...
}

public class PaymentControllerImpl implements PaymentController {
   ...
]
```

### Repository, Controller, Service 계층 작명

 `(엔티티명) + Repository/Controller/Service` 입니다. 이들은 절대로 약칭을 사용하지 않습니다.

```java
public class Payment {
   ...
}

public class PaymentRepository {
   ...
}

public class PaymentService {
   ...
}

public class PaymentController {
   ...
}
```

### DTO 작명

DTO가 요청/응답 중 어떤 상황에서 어떤 역할에서 사용되는지를 반드시 나타내야 합니다.  기본적으로 매핑에 사용되는 DTO인 경우 `(엔티티명) + (역할) + Request/Response/Dto`형태로 작명합니다.

```java
public class PaymentConfirmRequest {
   ...
}
```

**요청 DTO**

`(엔티티명) + (역할) + Request` 로 합니다.

e.g. 주문 조회 요청 DTO : `OrderHistoryRequest`

**Repository에서 사용되는 DTO**

`(엔티티명) + (역할) + Dto` 로 합니다.

e.g. 주문 조회 DTO : `OrderHistoryDto`

**응답 DTO**

`(엔티티명) + (역할) + Response` 로 합니다.

e.g. 주문 조회 응답 DTO : `OrderHistoryResponse`

특정 엔티티와 직접적으로 매핑되지 않는 DTO인 경우 이름에 `역할 + Request/Response/Dto`만 명시합니다. 만약, 엔티티 작명이 애매한 경우 팀원들과 논의 후 결정합니다.

```java
// 무이자 할부 정보 DTO
public class FreeInstallmentPlanDto {

    @ApiModelProperty(value = "할부를 적용할 카드사 코드")
    private String company;

    @ApiModelProperty(value = "무이자를 적용할 할부 개월 정보")
    private List<Integer> months;
}
```

### 이외의 엔티티 관련 객체 작명

엔티티와 관련된 열거체나 별도의 클래스명은 `(엔티티명) + 기능이름` 입니다. 기능이름을 통해 해당 클래스나 열거체가 어떤 역할을 하는지 알 수 있어야 합니다. 글자 수 제한등 필요에 따라 약어를 사용할 수 있습니다.
### **변수, 메소드, 인스턴스**

변수, 메소드, 인스턴스를 작성할 때는 기본적으로 “Camel Case(카멜 케이스)”를 사용합니다.

```java
ex) camelCase
```

### **변수명 작성**

변수명을 작성할 때는 “lower CamelCase(소문자 카멜 케이스)”를 사용합니다. 

```java
Reservation reservation;
Queue<Integer> queue = new PriorityQueue<>();
```

메소드 블록 범위 이상의 생명 주기를 가지는 변수에는 1글자 이름을 사용하지 않습니다.

```java
Reservation r = new Reservation(); // (x)
Reservation reservation = new Reservation(); // (o)
```

반복문(`for` , `while`)의 인덱스나 람다 표현식의 파라미터 등의 짧은 범위의 임시 변수에는 관례적으로 1글자 변수명을 사용할 수 있습니다.

```java
int max = Arrays.stream(intArray).
						boxed().map(e -> 2 * e + 1).
						max(Integer::compareTo).
						get();

for (int e : intArray) {
    ...
}
```

### **메소드명 작성**

메소드명을 작성할 때는 동사 + 명사 형태로 구성합니다.

```java
void int getTotalAmount() { ... }
```

### **Class, Constructor**

Class, Constructor를 작성할 때는 “Pascal Case(=upper 카멜 케이스)”를 사용합니다.

```java
public class CamelCase { ... }
```

### **글자의 길이**

글자의 길이는 20자 이내로 제한합니다. 4단어 이상이 들어가거나, 부득이하게 20자 이상이 되는 경우 팀원과 상의를 거칩니다.

### **Flag로 사용되는 변수**

플래그(Flag)란 ‘깃발’이란 의미이지만, 프로그래밍에서는 ‘상태를 기록하고 처리 흐름을 제어하기 위한 `boolean` 변수’를 의미합니다.

이러한 변수는 조동사 + flag 종류로 구성됩니다.

```java
ex) isNum, hasNum
```

### **약칭의 사용**

약어는 가능하면 사용하지 않습니다. 길이 초과 등 부득이하게 약어가 필요한 상황에서는 팀원과의 상의를 거친 후 결정합니다.

```java
int idx; // (x)
int index; // (o)

int cnt; // (x)
int count; // (o)
```

### 추상체, 구현체의 작명

추상체(인터페이스)를 구현하는 구현체(구현 클래스)명은 `(인터페이스명) + Impl` 입니다. 이 경우엔 약칭의 사용을 허용합니다.

```java
public interface PaymentController {
   ...
}

public class PaymentControllerImpl implements PaymentController {
   ...
]
```

### Repository, Controller, Service 계층 작명

 `(엔티티명) + Repository/Controller/Service` 입니다. 이들은 절대로 약칭을 사용하지 않습니다.

```java
public class Payment {
   ...
}

public class PaymentRepository {
   ...
}

public class PaymentService {
   ...
}

public class PaymentController {
   ...
}
```

### DTO 작명

DTO가 요청/응답 중 어떤 상황에서 어떤 역할에서 사용되는지를 반드시 나타내야 합니다.  기본적으로 매핑에 사용되는 DTO인 경우 `(엔티티명) + (역할) + Request/Response/Dto`형태로 작명합니다.

```java
public class PaymentConfirmRequest {
   ...
}
```

**요청 DTO**

`(엔티티명) + (역할) + Request` 로 합니다.

e.g. 주문 조회 요청 DTO : `OrderHistoryRequest`

**Repository에서 사용되는 DTO**

`(엔티티명) + (역할) + Dto` 로 합니다.

e.g. 주문 조회 DTO : `OrderHistoryDto`

**응답 DTO**

`(엔티티명) + (역할) + Response` 로 합니다.

e.g. 주문 조회 응답 DTO : `OrderHistoryResponse`

특정 엔티티와 직접적으로 매핑되지 않는 DTO인 경우 이름에 `역할 + Request/Response/Dto`만 명시합니다. 만약, 엔티티 작명이 애매한 경우 팀원들과 논의 후 결정합니다.

```java
// 무이자 할부 정보 DTO
public class FreeInstallmentPlanDto {

    @ApiModelProperty(value = "할부를 적용할 카드사 코드")
    private String company;

    @ApiModelProperty(value = "무이자를 적용할 할부 개월 정보")
    private List<Integer> months;
}
```

### 이외의 엔티티 관련 객체 작명

엔티티와 관련된 열거체나 별도의 클래스명은 `(엔티티명) + 기능이름` 입니다. 기능이름을 통해 해당 클래스나 열거체가 어떤 역할을 하는지 알 수 있어야 합니다. 글자 수 제한등 필요에 따라 약어를 사용할 수 있습니다.
### **변수, 메소드, 인스턴스**

변수, 메소드, 인스턴스를 작성할 때는 기본적으로 “Camel Case(카멜 케이스)”를 사용합니다.

```java
ex) camelCase
```

### **변수명 작성**

변수명을 작성할 때는 “lower CamelCase(소문자 카멜 케이스)”를 사용합니다. 

```java
Reservation reservation;
Queue<Integer> queue = new PriorityQueue<>();
```

메소드 블록 범위 이상의 생명 주기를 가지는 변수에는 1글자 이름을 사용하지 않습니다.

```java
Reservation r = new Reservation(); // (x)
Reservation reservation = new Reservation(); // (o)
```

반복문(`for` , `while`)의 인덱스나 람다 표현식의 파라미터 등의 짧은 범위의 임시 변수에는 관례적으로 1글자 변수명을 사용할 수 있습니다.

```java
int max = Arrays.stream(intArray).
						boxed().map(e -> 2 * e + 1).
						max(Integer::compareTo).
						get();

for (int e : intArray) {
    ...
}
```

### **메소드명 작성**

메소드명을 작성할 때는 동사 + 명사 형태로 구성합니다.

```java
void int getTotalAmount() { ... }
```

### **Class, Constructor**

Class, Constructor를 작성할 때는 “Pascal Case(=upper 카멜 케이스)”를 사용합니다.

```java
public class CamelCase { ... }
```

### **글자의 길이**

글자의 길이는 20자 이내로 제한합니다. 4단어 이상이 들어가거나, 부득이하게 20자 이상이 되는 경우 팀원과 상의를 거칩니다.

### **Flag로 사용되는 변수**

플래그(Flag)란 ‘깃발’이란 의미이지만, 프로그래밍에서는 ‘상태를 기록하고 처리 흐름을 제어하기 위한 `boolean` 변수’를 의미합니다.

이러한 변수는 조동사 + flag 종류로 구성됩니다.

```java
ex) isNum, hasNum
```

### **약칭의 사용**

약어는 가능하면 사용하지 않습니다. 길이 초과 등 부득이하게 약어가 필요한 상황에서는 팀원과의 상의를 거친 후 결정합니다.

```java
int idx; // (x)
int index; // (o)

int cnt; // (x)
int count; // (o)
```

### 추상체, 구현체의 작명

추상체(인터페이스)를 구현하는 구현체(구현 클래스)명은 `(인터페이스명) + Impl` 입니다. 이 경우엔 약칭의 사용을 허용합니다.

```java
public interface PaymentController {
   ...
}

public class PaymentControllerImpl implements PaymentController {
   ...
]
```

### Repository, Controller, Service 계층 작명

 `(엔티티명) + Repository/Controller/Service` 입니다. 이들은 절대로 약칭을 사용하지 않습니다.

```java
public class Payment {
   ...
}

public class PaymentRepository {
   ...
}

public class PaymentService {
   ...
}

public class PaymentController {
   ...
}
```

### DTO 작명

DTO가 요청/응답 중 어떤 상황에서 어떤 역할에서 사용되는지를 반드시 나타내야 합니다.  기본적으로 매핑에 사용되는 DTO인 경우 `(엔티티명) + (역할) + Request/Response/Dto`형태로 작명합니다.

```java
public class PaymentConfirmRequest {
   ...
}
```

**요청 DTO**

`(엔티티명) + (역할) + Request` 로 합니다.

e.g. 주문 조회 요청 DTO : `OrderHistoryRequest`

**Repository에서 사용되는 DTO**

`(엔티티명) + (역할) + Dto` 로 합니다.

e.g. 주문 조회 DTO : `OrderHistoryDto`

**응답 DTO**

`(엔티티명) + (역할) + Response` 로 합니다.

e.g. 주문 조회 응답 DTO : `OrderHistoryResponse`

특정 엔티티와 직접적으로 매핑되지 않는 DTO인 경우 이름에 `역할 + Request/Response/Dto`만 명시합니다. 만약, 엔티티 작명이 애매한 경우 팀원들과 논의 후 결정합니다.

```java
// 무이자 할부 정보 DTO
public class FreeInstallmentPlanDto {

    @ApiModelProperty(value = "할부를 적용할 카드사 코드")
    private String company;

    @ApiModelProperty(value = "무이자를 적용할 할부 개월 정보")
    private List<Integer> months;
}
```

### 이외의 엔티티 관련 객체 작명

엔티티와 관련된 열거체나 별도의 클래스명은 `(엔티티명) + 기능이름` 입니다. 기능이름을 통해 해당 클래스나 열거체가 어떤 역할을 하는지 알 수 있어야 합니다. 글자 수 제한등 필요에 따라 약어를 사용할 수 있습니다.
```java
// Payment 엔티티의 결제 수단에 사용되는 열거체
public enum PaymentMethod {
   ...
}

// Reservation 엔티티의 예약 상태에 사용되는 열거체
public enum ReservationStatus {
   ...
}
```