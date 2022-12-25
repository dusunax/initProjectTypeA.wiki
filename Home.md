> Welcome to the initProjectTypeA wiki!  
> 프로젝트에 대한 상세 설명이 포함된 wiki 페이지입니다.

### Wiki를 통해서...
- Github에서 wiki를 사용하는 방법을 배웁니다.
- 해당 프로젝트에 대해서 기록합니다.

---

### 1. `DefaultLayout`이란

- 기본 레이아웃 컴포넌트입니다.

- 사이트의 header가 위치해있습니다.

- Page 컴포넌트에서 wrapper 형태로 사용합니다.

#### 코드

- `.\src\layouts\DefaultLayout.tsx`
```jsx
export const DefaultLayout = ({ children }: DefaultLayoutProps) => {
  return (
    <DefaultLayoutContainer>
      <Header />
      <DefaultLayoutContent>{children}</DefaultLayoutContent>
    </DefaultLayoutContainer>
  );
};
```
### 2. `Pages`란

- Page의 복수형을 Pages라고 합니다.

- `./pages`는 Page가 위치한 폴더입니다.

### 3. `Page`란

- Page는 각 route에서 연결되는 페이지를 의미하는 컴포넌트 입니다.

- Page에는 각 route의 기능을 제외한, 페이지의 구조가 위치해 있습니다.

- DefaultLayout과 HelmetComponent가 위치하고 있습니다.

- HelmetComponent에 SEO를 위한 정보가 담겨 있는 siteInfo 객체를 전달합니다.

- (마이그레이션을 고려) Next와 유사한 폴더 구조입니다.

#### 코드

- `.\src\pages\login\Index.tsx`
```jsx
function 페이지명() {
  return (
    <DefaultLayout>
      <컴포넌트 />
      <HelmetComponent siteInfo={siteInfo} />
    </DefaultLayout>
  );
}
```

```jsx
const siteInfo = {
  title: "로그인",
  description: "로그인 페이지",
  image: "이미지url",
  url: "http://배포주소/login",
};
```

#### 상세

- 각 Page는 Pages 폴더내에 위치한다. 
- 각 Page명은 url의 첫 번째 pathname이다. 이를 소문자 폴더명으로 한다.  
- 예를 들어 `주소\login`의 폴더는 `.\src\pages\login\`이다.
- 각 Page 폴더의 `Index.tsx`는 각 path에 접속했을 때 보이는 화면이다.  
  (컴포넌트이므로 대문자를 사용했습니다.)

### 3. `Error` 핸들링

- form에 사용하는 error를 다음과 같이 핸들링합니다.

#### fieldErrors
- fieldErrors는 `.\src\utils\form\formErrorList.ts`에 위치하고 있습니다.
- fieldErrors는 사용자에게 보여줄 에러들의 목록입니다.
- fieldErrors는 FieldErrors의 타입을 가집니다.

#### FieldErrors
- FieldErrors는 `.\src\models\form.ts`에 위치하고 있습니다.
- FieldErrors는 FieldError[]의 타입을 가집니다.

#### FieldError
- FieldError는 `field`, `type`, `message`, `show`의 하위 속성을 가지고 있습니다.


#### 코드
- fieldErrors : `.\src\utils\form\formErrorList.ts`
```jsx
import { FieldErrors } from "../../models/form";

export const fieldErrors: FieldErrors = {
  email: [
    {
      field: "email",
      type: "required",
      message: "이메일을 입력하세요.",
      show: true,
    },
  ],
  password: [
    {
      field: "password",
      type: "required",
      message: "비밀번호를 입력하세요.",
      show: true,
    },
  ],
};
```

25일 작업 정리할 사항
- InputBox 컴포넌트 분리
- vaildateUser (yup코드)는 `.\src\utils\form\vaildateUser.ts`에 있음
- inputFocus style 추가
- layout에 반응형 적용
- theme에 세부 내용 추가 (typography, FontSizes, FontWeights)
