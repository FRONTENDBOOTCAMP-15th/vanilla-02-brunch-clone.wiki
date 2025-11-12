FrontEnd BootCamp 2조의 브런치스토리 Wiki에 오신걸 환영합니다.
## 프로젝트 구성원
김채희
방명규
박지섭
김여경

| 역할   | 이름   | GitHub 주소                                     |
| ------ | ------ | ----------------------------------------------- |
| 👑PM | 김채희 | [dduwalgi](https://github.com/dduwalgi) |
| 👤PL | 방명규 | [matthewb2](https://github.com/matthewb2)           |
| 👤발표 | 박지섭 | [Jisub24](https://github.com/Jisub24) |
| 👤서기 | 김여경 | [kyk9412](https://github.com/kyk9412)       |


## Team Rules

### Git & 협업 규칙

#### 커밋 메시지

- `feature:`, `fix:`, `docs:`, `style:`, ...
  ex ) 이슈 브랜치명 → [feature-이슈번호-기능설명]feature-01-home


### 코드 스타일(자동화)

- 포매터: Prettier

### 코딩 규칙 공통사항
- 모든 script에 type="module" 추가
- 이벤트는 html 태그에 인라인 방식으로 등록하지 말고 js 파일에서 addEventListener로 등록
- header, footer 같이 반복적으로 나오는 html 코드는 컴포넌트화 시켜서 하나만 작성하고 필요한 곳에서는 컴포넌트를 가져다 쓴다.
- ajax로 컴포넌트를 가져온 후 DOM API로 삽입해서 구현 또는 [Web Components](https://developer.mozilla.org/ko/docs/Web/API/Web_components) 이용해서 구현
ajax 호출하는 함수 공통으로 작성
- client-id, Authorization 헤더는 공통 함수에서 한번만 지정
- 토큰 만료시 처리할 작업 accessToken 만료로 인증 실패시 refreshToken으로 accessToken 교체하도록 구현하고 refreshToken도 만료되면 로그인 페이지로 이동 후 로그인 후에 원래 페이지로 돌아오기 구현 또는 accessToken 만료로 인증 실패시 로그인 페이지로 이동 후 로그인 후에 원래 페이지로 돌아오기 구현


> HTML, CSS, JavaScript(TypeScript) 기반 바닐라 프로젝트 코딩 컨벤션

---

## 프로젝트 구조

```text
/project-root
|
├── /public
|   |__/font
| 
|__ /src
|   |__/style
|        |__base.css
|        |__reset.css
|        
|   |__/common
|   |__/pages
├── index.html
```

## 파일 및 폴더 네이밍
노션 회의록 참조
---

## 10. 포맷팅 도구 기본 설정 예시

### .editorconfig
```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

### .prettierrc
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

---

## 11. 참고 문서

- MDN Web Docs: https://developer.mozilla.org/en-US/docs/Learn/HTML
- Google HTML/CSS Style Guide: https://google.github.io/styleguide/htmlcssguide.html
- Airbnb JavaScript Style Guide: https://github.com/airbnb/javascript
- TypeScript Coding Guidelines: https://github.com/microsoft/TypeScript/wiki/Coding-guidelines
