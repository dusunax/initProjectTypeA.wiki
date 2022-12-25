### DefaultLayout란

- 기본 레이아웃 컴포넌트입니다.

- 사이트의 header가 위치해있습니다.

- Page 컴포넌트에서 wrapper 형태로 사용합니다.

### 코드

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