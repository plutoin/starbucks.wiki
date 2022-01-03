## ✔️ 문제 발생

웹 페이지에서 swiper 동작은 제대로 실행되나 입력한 메뉴가 여러 줄로 뜨는 오류 발견  
<br/>
<img width="600px" src="https://user-images.githubusercontent.com/66389585/147904831-2ddcd45b-3d60-41c2-a589-a29e19ec441e.png">

<br/>

## ✔️ 오류 원인
Swiper의 버전 문제로 확인됨

<br/>

## ✔️ 해결 방법
라이브러리 코드 변경

- 변경 전

```html
  <link rel="stylesheet" href="https://unpkg.com/swiper/swiper-bundle.min.css" />
  <script src="https://unpkg.com/swiper/swiper-bundle.min.js"></script>
```

- 변경 후
```html
  <link rel="stylesheet" href="https://unpkg.com/swiper@6.8.4/swiper-bundle.min.css" />
  <script src="https://unpkg.com/swiper@6.8.4/swiper-bundle.min.js"></script>
```
