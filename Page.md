### Page란

- Page는 각 route에서 연결되는 페이지를 의미하는 컴포넌트 입니다.

- Page에는 각 route의 기능을 제외한, 페이지의 구조가 위치해 있습니다.

- 기본 구조는 다음과 같습니다.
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

- DefaultLayout과 HelmetComponent가 위치하고 있습니다.

- SEO를 위한 정보가 담겨 있는 siteInfo 객체를 HelmetComponent에 전달합니다.

```jsx
const siteInfo = {
  title: "로그인",
  description: "로그인 페이지",
  image: "이미지url",
  url: "http://배포주소/login",
};
```