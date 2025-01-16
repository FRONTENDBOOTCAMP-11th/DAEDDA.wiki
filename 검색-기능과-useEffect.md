## 원하는 기능

유저가 검색창에 키워드를 입력 후 검색 버튼을 클릭하면 관련된 내용을 보여주려고 해요.

## 사용할 기술

### API

```
https://11.fesp.shop/products
```

상품 목록을 불러오는 API 주소에 요청을 보낼 때, keyword와 값을 params로 넣으면 관련 내용을 가진 상품을 응답하는 API를 사용할 거예요.

### useEffect

**Effect**

Effect란 


### TailwindCSS

스타일 적용을 위한 라이브러리로 TailwindCSS를 사용하여 `className` 값을 조정해 레이아웃을 디자인할거예요.

## 해결 방법

### 1. App.jsx에서 RouterProvider를 감싸는 div에 스타일 주기

div에 h-screen overflow-y-auto 클래스를 줍니다.

> overflow-auto 는 컨텐츠가 컨텐츠 박스를 넘어갈 때 스크롤 바를 추가합니다.

Header, Footer에 fixed, left, top, bottom 클래스를 주어 원하는 위치에 고정합니다.

> position: fixed 는 브라우저를 기준으로 요소를 위치시킵니다.

<img src="https://github.com/user-attachments/assets/3271723b-0cb9-40fa-be4a-865a30d95b73" width="200px" />

헤더와 푸터가 차지하던 공간이 사라졌으므로 컨텐츠에 마진을 추가해줍니다.

모든 컨텐츠에 적용되게 하기 위해 Outlet을 div로 감싼 후 마진을 추가합니다.

```jsx
export default function Layout() {
  return (
    <>
      <MainHeader />
      <main className="my-[80px]">
        <Outlet />
      </main>
      <Footer />
    </>
  );
}
```

마지막으로 fixed된 요소에 max-w-screen-sm, left-1/2, -translate-x-1/2 클래스를 주어 원하는 위치와 크기로 만듭니다.

### 2. layout/index.jsx의 Layout 컴포넌트에 flex 스타일 추가하기

Layout 자체를 flex로 만들어 헤더, 푸터를 제외한 영역을 컨텐츠가 차지하기 할 수도 있어요.

```jsx
export default function Layout() {
 return (
   <div className="h-screen flex flex-col">
     <MainHeader />
     <main className="flex-1 overflow-y-auto">
       <Outlet />
     </main>
     <Footer />
   </div>
 );
}
```

마찬가지로 헤더와 푸터 스타일의 조정이 필요하지만

fixed된 요소의 가운데 정렬이 불필요하다는 장점이 있습니다.

### 완성!

<img src="https://github.com/user-attachments/assets/9542dd3c-46f7-4e03-ad0e-c43c530730d6" width="200px" />