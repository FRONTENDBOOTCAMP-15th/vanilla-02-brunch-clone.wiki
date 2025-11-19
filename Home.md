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


> HTML, CSS, JavaScript(TypeScript) 기반 바닐라 프로젝트 코딩 컨벤션

---

## 프로젝트 구조

```text
/project-root
|
├── /public
|   |__/font
|   |__/assets
|        |__/icon
|        |__/img
| 
|__ /src
|   |__/style
|        |__base.css
|        |__reset.css
|        
|   |__/commons
|   |__/pages
├── index.html
```

## 파일 및 폴더 네이밍
- 노션 회의록 참조[바로가기](https://www.notion.so/2-2a773873401a80e19aa2fb633dff7a87)

## 배포
-[instance-brunch.netlify.app](https://instance-brunch.netlify.app/)

## 개발 가이드
-로그인 함수 호출방법
loginUser('이메일', '패스워드')

구현코드
```
 try {
    const result = await loginUser('w1@market.com', '11111111');
    if (result) {
      console.log('로그인 성공:', result.item.name);
      console.log('액세스 토큰:', result.item.token.accessToken);

      // 세션스토리지에 토큰 저장
      sessionStorage.setItem('accessToken', result.item.token.accessToken);
      sessionStorage.setItem('refreshToken', result.item.token.refreshToken);
      sessionStorage.setItem('userName', result.item.name);
      // 로컬스토리지에도 동일한 토큰 저장
      localStorage.setItem('accessToken', result.item.token.accessToken);
      localStorage.setItem('refreshToken', result.item.token.refreshToken);
      localStorage.setItem('userName', result.item.name);

    }
  } catch (e) {
    console.error(e);
  }
```
--- 로그인 함수를 호출한 다음에는 세션스토리지에 저장된 객체를 변수로 가져옴
예) const user = getUser();

구현코드
```
private getUser(): User | null {
    const name = sessionStorage.getItem('userName');
    const token = sessionStorage.getItem('accessToken');

    if (!name || !token) return null;

    return {
      name,
      avatarUrl: 'https://via.placeholder.com/50',
    };
  }
```