## ① components, routes 폴더명

- 파스칼 케이스(Pascal Case) : 모든 단어의 첫 글자를 대문자로 표기
- 예시
    - `Login`
    - `Maps`
    - `MyPage`

```tsx
components/
└── Maps/
    ├── **index.tsx**
    └── maps**.module.css**
```

## ② 파일명

- tsx 파일 : 해당 폴더 안에 `index.tsx`
- css 파일 : `이름.module.css`

```tsx
routes/
└── Login/
    ├── **index.tsx**
    └── **login.module.css**
```

## ③ 클래스명

- 케밥 케이스(Kebab Case) : 띄어쓰기 대신 `-(하이픈)`을 사용하며, 모든 단어를 대체로 소문자를 사용한다.

   **-**  예시: `use-name`, `user-status`

- module.css를 사용하기 때문에 `styles` 를 앞에 붙인다.

```jsx
import styles from '@/routes/Login/login.module.css';

function Login() {
  <div className={ styles["container"] }> ... </div>
}
```

## ④ 변수이름

### 1. **카멜 케이스 (camelCase)**

- 대부분의 변수는 카멜 케이스로 작성합니다. 첫 글자는 소문자로 시작하며, 이어지는 단어의 첫 글자는 대문자로 작성합니다.
- **예시**:
    - `userName`
    - `isLoggedIn`
    - `productList`

### 2. **상수 (CONSTANT_CASE)**

- 상수는 보통 모든 글자를 대문자로 작성합니다.
- 스네이크 표기법(Snake Case)를 사용 : 단어 사이에 언더스코어(_)를 사용합니다.
- 상수로 선언된 값들은 변경되지 않는다는 의미를 담고 있습니다.
- **예시**:
    - `MAX_USER_COUNT`
    - `API_ENDPOINT_URL`
    - `DEFAULT_TIMEOUT`

### 3. **불리언 변수 (is, has, can 접두사 사용)**

- 불리언 값을 가지는 변수는 보통 `is`, `has`, `can` 같은 접두사를 붙여서 명확하게 표현합니다.
- **예시**:
    - `isAuthenticated`
    - `hasPermission`
    - `canEdit`

### 4. **배열 (복수형 사용)**

- 배열 변수는 복수형으로 작성하여 여러 개의 값을 담고 있음을 나타냅니다.
- **예시**:
    - `users`
    - `items`
    - `selectedOptions`

### 5. **함수 이름**

- 함수명은 보통 동사로 시작하며, 수행하는 동작을 나타냅니다.
- 이는 함수가 어떤 작업을 수행하는지 명확하게 이해할 수 있도록 합니다.
- **예시**:
    - `fetchData()`
    - `handleSubmit()`
    - `calculateTotal()`

### 6. **이벤트 핸들러 (handle, on 접두사)**

- 이벤트 핸들러 함수의 경우, `handle` 또는 `on` 접두사를 붙여서 이벤트와 관련된 함수임을 명확히 합니다.
- **예시**:
    - `handleClick()`
    - `onMouseEnter()`

### 7. **상태 변수 (React 상태 관리)**

- React의 상태 변수는 `useState` 훅을 사용할 때 변수명과 세터(setter) 이름을 함께 짝지어 명명합니다.
- **예시**:
    - `const [userName, setUserName] = useState('');`
    - `const [isLoading, setIsLoading] = useState(false);`

### 8. **프롭스 (Props)**

- 프롭스 이름도 카멜 케이스로 작성합니다.
- 부모 컴포넌트에서 전달받은 데이터임을 명확하게 표현합니다.
- **예시**:
    - `<UserProfile userName={userName} isOnline={isOnline} />`