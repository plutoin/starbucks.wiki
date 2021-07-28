## ✔️ Libraries

### 1️. reset css
- css 설정 모두 초기화(뷰포트에 기본적으로 지정되어 있는 margin 값 등의 제거 위함)
- `reset.min.css`에서 html 코드 복사
- min 파일은 다량의 데이터를 압축한 것이므로 일반 `reset.css` 파일보다 주로 사용
- [reset-css CDN](https://www.jsdelivr.com/package/npm/reset-css)

### 2️. material icons
- 구글에서 제공하는 머터리얼 아이콘
- [Google Fonts](https://fonts.google.com/icons)

### 3️. GSAP & ScrollToPlugin
**GSAP**
- 자바스크립트로 제어하는 타임라인 기반의 애니메이션 라이브러리
- 애니메이션의 진행이 매끄럽도록 함
- [Docs](https://greensock.com/docs/v2/Easing)

**ScrollToPlugin**
- 스크롤 애니메이션을 지원하는 gsap 플러그인
- [gsap - Libraries](https://cdnjs.com/libraries/gsap)

```jsx
gsap.to(요소, 시간, 옵션)
// 또는
TweenMax.to(요소, 시간, 옵션)

gsap.to(window, .7, {
  scrollTo: 0
});
```

### 4️. Swiper
- 스와이퍼(슬라이드) 라이브러리
- css 파일과 js 파일 라이브러리 모두 필요
- [Getting Started with Swiper](https://swiperjs.com/get-started)
- [Swiper API](https://swiperjs.com/swiper-api)

```html
<link rel="stylesheet" href="https://unpkg.com/swiper/swiper-bundle.min.css" />
<script src="https://unpkg.com/swiper/swiper-bundle.min.js"></script>

<!-- in BODY -->
<div class="swiper-container">
  <div class="swiper-wrapper">
    <div class="swiper-slide">1</div>
    <div class="swiper-slide">2</div>
    <div class="swiper-slide">3</div>
  </div>
</div>
```

```jsx
// new Swiper(선택자, 옵션)
new Swiper('.notice-line .swiper-container', {
  direction: 'vertical',
  autoplay: true,  // 자동 재생 여부
  loop: true  // 반복 재생 여부
});
```

### 5️. Youtube API
- 유튜브 동영상 제어 가능 라이브러리
- `onYouTubePlayerAPIReady` 은 `Youtube IFrame Player API`에서 사용하는 이름이기 때문에 다르게 지정하면 동작하지 않음
- 함수는 전역 등록
- [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference?hl=ko)

```html
<!-- HEAD -->
<script defer src="./js/youtube.js"></script>

<!-- BODY -->
<div id="player"></div>

```
### 6. ScrollMagic
- [ScrollMagic - Libraries](https://cdnjs.com/libraries/ScrollMagic)
