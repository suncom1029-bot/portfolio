# 개인 포트폴리오 웹사이트

모던한 디자인의 반응형 개인 포트폴리오 웹사이트입니다.

## 기능

- ✨ 모던하고 깔끔한 디자인
- 📱 완벽한 반응형 디자인 (PC, 태블릿, 모바일)
- 🎨 부드러운 애니메이션 효과
- 📧 폼 유효성 검사가 포함된 연락 폼
- 🚀 빠른 로딩 속도

## 구성 요소

1. **네비게이션 바**
   - 고정형 헤더
   - 모바일 햄버거 메뉴
   - 부드러운 스크롤 효과

2. **히어로 섹션**
   - 눈에 띄는 소개 문구
   - SVG 플레이스홀더 이미지
   - CTA 버튼

3. **프로젝트 섹션**
   - 3개의 프로젝트 카드
   - 호버 효과
   - 기술 스택 태그

4. **연락 폼**
   - 이름, 이메일, 메시지 입력
   - 실시간 유효성 검사
   - 성공 메시지 표시

5. **푸터**
   - 저작권 정보
   - 소셜 미디어 링크

## 사용 방법

1. `index.html` 파일을 브라우저에서 열기
2. 또는 로컬 서버를 실행:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js (http-server 설치 필요)
   npx http-server
   ```
3. 브라우저에서 `http://localhost:8000` 접속

## 커스터마이징

### 색상 변경
`style.css` 파일의 `:root` 변수를 수정하세요:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #818cf8;
    --accent-color: #10b981;
    /* ... */
}
```

### 내용 변경
`index.html` 파일에서 다음 내용을 수정하세요:
- 이름 및 소개 문구
- 프로젝트 정보
- 소셜 미디어 링크

### 이미지 추가
현재 SVG 플레이스홀더를 실제 이미지로 교체:
```html
<!-- 현재 -->
<div class="hero-placeholder">
    <svg>...</svg>
</div>

<!-- 변경 -->
<div class="hero-placeholder">
    <img src="your-image.jpg" alt="Hero Image">
</div>
```

## 기술 스택

- HTML5
- CSS3 (Flexbox, Grid, Animations)
- Vanilla JavaScript (ES6+)

## 브라우저 호환성

- Chrome (최신 버전)
- Firefox (최신 버전)
- Safari (최신 버전)
- Edge (최신 버전)

## 라이선스

개인 및 상업적 용도로 자유롭게 사용 가능합니다.

