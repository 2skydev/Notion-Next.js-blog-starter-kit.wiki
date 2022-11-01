OG Image (social-image)와 댓글 기능은 Notion API를 사용합니다. 아래 단계를 통해 API 키 발급을 진행해주세요.

### 1. API 생성하기

[Notion Developers](https://www.notion.so/my-integrations) 페이지에서 새로운 API 통합을 눌러서 기능 권한 목록을 아래와 같이 설정한 후 생성합니다.

> Notion API의 `이름`, `로고`, `API 통합 유형`은 원하시는 값을 입력해주세요.

<img width="475" alt="image" src="https://user-images.githubusercontent.com/43225384/199187207-0e2ab7f2-0f0b-4970-8430-589911de381c.png">


### 2. API 토큰 환경 변수 설정하기

생성되면 `프라이빗 API 통합 토큰`을 복사하신 후 `.env` 파일을 만들어 `NOTION_API_KEY` 환경 변수로 설정해주세요.<br/>
`.env` 파일은 보안상 `.gitignore` 파일에 의해 깃에 커밋되지 않습니다. 실배포시 플랫폼별로 환경 변수를 따로 설정해주셔야합니다.

### 3. 블로그 노션 페이지에서 API 연결 추가하기

노션에서 사용하고 있는 블로그 페이지로 이동 후 우측 상단의 ···을 누른 후 하단의 연결 추가에서 생성한 API를 눌러서 연결해주세요.

<img width="489" alt="image" src="https://user-images.githubusercontent.com/43225384/199187860-33767e42-5114-4d08-9a27-f7ae7e46a5e0.png">

