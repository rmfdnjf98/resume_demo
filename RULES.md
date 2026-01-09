# 개발 규칙 (Development Rules)

## 1. 기술 스택 제약사항

### 1.1 사용 기술

- **HTML5**: 마크업 언어
- **CSS3**: 스타일링

### 1.2 사용 금지 기술

- ❌ **JavaScript**: 사용하지 않음
- ❌ **React**: 사용하지 않음
- ❌ **DB (데이터베이스)**: 사용하지 않음
- ❌ **서버**: 사용하지 않음
- ❌ **기타 프레임워크/라이브러리**: 순수 HTML/CSS만 사용

## 2. 파일 구조

### 2.1 필수 파일

- `index.html`: 메인 HTML 파일
- `style.css`: 모든 스타일을 담는 CSS 파일

### 2.2 파일 분리 규칙

- HTML과 CSS는 반드시 분리
- 모든 CSS 코드는 `style.css` 파일에 작성
- 인라인 스타일 사용 금지

## 3. 레이아웃 규칙

### 3.1 레이아웃 방식

- **Grid Layout만 사용**: `display: grid`를 사용한 레이아웃 구성
- Flexbox, Float 기반 레이아웃 사용 금지

### 3.2 Grid 사용 예시

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```

## 4. 컴포넌트 구조

### 4.1 컴포넌트 단위 개발

- 각 섹션을 독립적인 `div` 박스로 구성
- 의미 있는 클래스명 사용
- 컴포넌트별로 명확한 구분

### 4.2 컴포넌트 예시 구조

```html
<div class="component-name">
  <div class="component-header">
    <!-- 헤더 내용 -->
  </div>
  <div class="component-body">
    <!-- 본문 내용 -->
  </div>
</div>
```

## 5. 색상 규칙

### 5.1 색상 제한

- **최대 4개 색상만 사용**
- 배경색, 텍스트색, 강조색 등을 포함하여 총 4개 이하로 제한

### 5.2 색상 정의 방법

- CSS 변수 사용 권장 (유지보수 용이)

```css
:root {
  --primary-color: #000000;
  --secondary-color: #ffffff;
  --accent-color: #333333;
  --text-color: #666666;
}
```

## 6. 코딩 스타일

### 6.1 HTML 규칙

- 시맨틱 태그 사용 권장 (`<header>`, `<section>`, `<footer>` 등)
- 의미 있는 클래스명 사용
- 들여쓰기 일관성 유지 (2칸)

### 6.2 CSS 규칙

- 클래스명은 언더스코어2개 사용 (예: `profile__section`)
- 주석을 통한 섹션 구분
- 관련 스타일은 그룹화하여 작성

### 6.3 CSS 구조 예시

```css
/* ============================================
   Profile Section
   ============================================ */
.profile__section {
  /* 스타일 */
}

.profile__section__header {
  /* 스타일 */
}
```

## 7. 반응형 디자인

### 7.1 미디어 쿼리

- 모바일/데스크톱 대응을 위한 미디어 쿼리 사용
- Grid 레이아웃을 미디어 쿼리로 조정

### 7.2 반응형 예시

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

## 8. 접근성

### 8.1 기본 접근성 고려사항

- 적절한 HTML 시맨틱 태그 사용
- 이미지에 `alt` 속성 추가
- 색상 대비 비율 준수 (WCAG 가이드라인)

## 9. 성능 최적화

### 9.1 최적화 규칙

- 불필요한 중첩 최소화
- CSS 선택자 최적화
- 외부 리소스 최소화 (순수 HTML/CSS만 사용)

## 10. 검증 체크리스트

개발 완료 후 다음 사항을 확인:

- [ ] JavaScript 코드가 없는가?
- [ ] React 또는 다른 프레임워크를 사용하지 않았는가?
- [ ] 모든 스타일이 `style.css`에 있는가?
- [ ] Grid Layout만 사용했는가?
- [ ] 색상이 4개 이하인가?
- [ ] 컴포넌트 단위로 div 박스가 나뉘어 있는가?
- [ ] 반응형 디자인이 적용되어 있는가?
