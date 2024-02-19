## 👩‍💻JS 및 React 코드 컨벤션

코드 컨벤션은 [Airbnb Javascript Style Guide](https://github.com/airbnb/javascript)를 기본으로 하되 아래 규칙들을 우선적으로 적용한다.

### 기본 변수 네이밍

- 변수 이름은 의미를 가져야 한다.
  ```jsx
  // bad
  const value = 20;

  // good
  const age = 20;
  ```
- 변수 이름은 간결하게 짓고 줄여 쓰지 않는다.
  ```jsx
  // bad
  const delNum = 1;

  // good
  const deletedNumber = 1;
  ```
- 상수 이름은 대문자 스네이크 케이스로 작성한다. 단, 상수가 객체인 경우 키 이름은 카멜 케이스로 작성한다.
  ```jsx
  // bad
  const errorPrefix = "[오류]";
  const errorMessages = {
    INVALID_INPUT: '유효하지 않은 입력입니다.',
    NETWORK_ERROR: '네트워크 오류가 발생했습니다.',
  }

  // good
  const ERROR_PREFIX = "[오류]";
  const ERROR_MESSAGES = {
    invalidInput: '유효하지 않은 입력입니다.',
    networkError: '네트워크 오류가 발생했습니다.',
  }
  ```

### 파일 네이밍

- Components 파일 이름은 파스칼 케이스로 작성하고, 확장자는 “.tsx”를 사용한다.
  ```
  MainBanner.tsx
  ```
- Non-components 파일 이름은 카멜 케이스로 작성하고, 확장자는 “.ts”를 사용한다.
  ```
  myUtilityFile.ts
  ```
- 단위 테스트 파일 이름은 테스트 대상 파일 이름과 동일하게 작성한다.
  ```
  MainBanner.test.ts
  ```

### Booleans

- Boolean 타입 변수와 반환 값이 Boolean 타입인 함수의 이름은 동사나 형용사로 시작한다.
  ```jsx
  // bad
  const active = true;
  const editStatus = true;
  function valid() {};

  // good
  const isActive = true;
  const canEdit = true;
  function isValid() {};
  function validate() {};
  ```

### Arrays

- 배열의 이름은 복수형으로 표기한다.
  ```jsx
  // bad
  const fruit = ['apple', 'banana', 'cucumber'];

  // good
  const fruits = ['apple', 'banana', 'cucumber'];

  // better
  const fruitNames = ['apple', 'banana', 'cucumber'];
  const fruits = [
    { name: 'apple', genus: 'malus' },
    { name: 'banana', genus: 'musa' },
    { name: 'cucumber', genus: 'cucumis' },
  ];
  ```

### Blocks

- 이터러블 또는 객체 순회 시 배열의 요소를 가리키는 변수의 이름은 단수형으로 표기한다.
  ```jsx
  // good
  fruits.forEach((fruit) => {
  	console.log(fruit);
  });
  ```

### Functions

- 함수가 클래스의 메서드로 사용될 때는 함수 선언문을 사용하고, 그 외의 경우에는 모두 화살표 함수를 사용한다.
- API 함수의 이름은 다음 규칙에 따른다.
  - 데이터를 가져오는 경우 “get”으로 시작한다.
  - 데이터를 생성하는 경우 “create”으로 시작한다.
  - 데이터를 업데이트하는 경우 “update”으로 시작한다.
  - 데이터를 삭제하는 경우 “delete”으로 시작한다.

### React Hook

- Custom hook의 이름은 “use”으로 시작한다.

### React Component

- 컴포넌트는 함수형 컴포넌트로 작성한다.
  ```jsx
  // good
  const MyFunctionalComponent = () => {
    return <h1>함수형 컴포넌트입니다.</h1>;
  };
  ```
- 컴포넌트가 받는 이벤트 핸들러 props의 이름은 “on”으로 시작한다.
  ```jsx
  <MyComponent onClick={this.handleButtonClick} />
  ```
- 컴포넌트 내부에서 사용되는 이벤트 핸들러 함수의 이름은 “handle”으로 시작한다.
  ```jsx
  // not good
  const onSubmit = () => {
  	console.log('Submitted!');
  }

  // good
  const handleSubmit = () => {
    console.log('Submitted!');
  };
  ```

### 정규 표현식

- 정규 표현식의 변수 이름은 “r”으로 시작한다.
  ```jsx
  // not good
  const phoneNumberPattern = /\d{3}-\d{4}-\d{4}/;

  // good
  const rPhoneNumber = /\d{3}-\d{4}-\d{4}/;
  ```
- 정규 표현식은 인라인으로 사용하지 않고 변수로 만들어 사용한다.
  ```jsx
  // bad
  const phoneNumber = '010-1234-5678';
  /\d{3}-\d{4}-\d{4}/.test(phoneNumber);

  // good
  const phoneNumber = '010-1234-5678';
  const rPhoneNumber = /\d{3}-\d{4}-\d{4}/;
  rPhoneNumber.test(phoneNumber);
  ```

---

## ✨CSS 컨벤션

- `id`, `class` 이름은 케밥 케이스로 작성한다.

  ```scss
  // bad
  .modalButton {}
  .modal_button {}

  // good
  .modal-button {}
  ```

- 스타일이 하나만 있어도 개행으로 작성한다.

  ```scss
  // bad
  #modal-container { color: #ebe7ef; }

  // good
  #modal-container {
    color: #ebe7ef;
  }
  ```

- 태그 선택자 사용을 지양하고, `id`, `class` 선택자를 사용한다.

  ```scss
  // bad
  h1 {
    color: #ebe7ef;
  }

  // good
  .modal-title {
    color: #ebe7ef;
  }
  ```

- `id` 선택자는 아래 나열된 태그에만 사용한다. 꼭 필요한 경우 유동적으로 사용한다.
  - `header`
  - `nav`
  - `section`
  - `article`
  - `footer`
  - `div`

- `id` 이름은 `{feature}-container` 형식으로 작성한다.

  ```scss
  // good
  #modal-container {}
  #navbar-container {}
  ```

- `class` 이름은 `{feature}-{role}`로 작성한다.
  ```scss
  // good
  .modal-button {}
  .modal-title {}
  ```

- 선택자 중첩은 최대 3개로 제한한다.

- 가능한 축약표현을 사용한다.

  ```scss
  // bad
  .modal-button {
    padding-left: 10px;
    padding-right: 20px;
  }

  // good
  .modal-button {
    padding: 0 10px 20px;
  }
  ```

- 조건부 스타일링 시, `clsx` 라이브러리를 이용한다.

  ```jsx
  <div className={clsx(styles.title, styles.margin, styles.color)}>
  <div className={clsx(styles.bold, {
    [styles.red]: Boolean(red),
    [styles.blue]: !Boolean(red)
  })}>
  ```
