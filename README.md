# PinProof

개발 중인 화면에서 AI 에이전트가 놓친 버그 · 데이터 불일치 · UI 디테일을 **증거와 함께 집어** 프로젝트 폴더(`.pinproof/`)에 쌓고, Claude Code가 `/pinproof`로 한 건씩 처리하게 하는 Chrome 확장프로그램입니다.

![PinProof 데모: 요소 · 영역 · 네트워크를 담고 프롬프트를 복사하는 흐름](docs/images/pinproof-demo.gif)

- **집기**: 요소(`↑↓←→`로 부모 · 자식 이동) · 텍스트 · 영역 · 지금 화면의 API 호출을 페이지 위 툴바로 담습니다
- **증거**: 스크린샷, selector, React 컴포넌트 이름과 소스 위치(`src/App.tsx:238`), API 응답 앞부분이 항목에 함께 기록됩니다
- **넘기기**: 카테고리별로 쌓인 항목을 `/pinproof 데이터 정합성`이나 **프롬프트 복사**로 에이전트에게 넘깁니다
- **보관**: 에이전트가 `status: 완료`를 남기면 패널이 항목을 보관함으로 옮깁니다
- **로컬 전용**: 모든 기록은 내 컴퓨터의 `.pinproof/`에만 저장되고 외부로 전송되지 않습니다

## 설치

Node.js 22.12 이상이 필요합니다.

```bash
npm install
npm run build:ext
```

1. Chrome에서 `chrome://extensions`를 열고 **개발자 모드**를 켭니다
2. **압축해제된 확장 프로그램 로드**를 눌러 `apps/extension/.output/chrome-mv3` 폴더를 고릅니다
3. 퍼즐 아이콘에서 PinProof를 고정합니다

## 빠른 시작

1. 개발 중인 앱(`http://localhost:포트`)에서 PinProof 아이콘(`Alt+Shift+B`)으로 사이드 패널을 엽니다
2. **프로젝트 폴더 연결**로 앱의 저장소 루트를 고릅니다. `.pinproof/`는 `.git/info/exclude`에 들어가 커밋되지 않습니다
3. 화면 아래 툴바에서 모드를 고르고 문제 지점을 집은 뒤, 한 줄 메모를 쓰고 `Enter`를 누릅니다

   | 모드 | 단축키 | 담기는 것 |
   |---|---|---|
   | 요소 | `Alt+Shift+E` | 고른 요소와 컴포넌트 · 소스 위치 |
   | 텍스트 | `Alt+Shift+T` | 드래그한 글자 |
   | 영역 | `Alt+Shift+R` | 사각형 안의 화면과 요소 목록 |
   | 네트워크 | `Alt+Shift+N` | 지금 화면의 API 호출(상태 · 크기 · 응답 앞 500자) |

4. Claude Code에서 처리합니다. 다른 에이전트에는 패널의 **프롬프트 복사**를 붙여 넣습니다

   ```text
   /pinproof                  # 대기 항목을 카테고리별로 보기
   /pinproof 데이터 정합성     # 그 카테고리의 대기 항목 처리
   /pinproof 13 14            # 13 · 14번 항목만 처리
   ```

   `/pinproof` 커맨드는 [한 번만 설치](docs/guide.md#pinproof-커맨드-설치-한-번만)하면 어느 프로젝트에서나 쓸 수 있습니다.

## 아카이브 스튜디오 (웹)

`apps/web`은 보관된 항목을 모아 보는 웹사이트입니다. 서버 없이 브라우저에서 `.pinproof/` 폴더를 직접 읽고, 폴더가 없어도 샘플 데이터로 둘러볼 수 있습니다.

```bash
npm run dev:web   # http://localhost:4420
```

![PinProof 소개 페이지](docs/images/web-onboarding.png)

![아카이브 스튜디오 대시보드](docs/images/web-archive-dashboard.png)

## 더 알아보기

- [사용 안내](docs/guide.md): 카테고리 관리, 배포 주소에서 쓰기, 데이터 정합성 점검 스킬, 저장 구조, 개발 · 테스트
- [설계 문서](todo/pinproof-design.md)

## 저장소 구성

| 경로 | 역할 |
|---|---|
| `apps/extension` | Chrome 확장프로그램 (WXT · React 19) |
| `apps/web` | 소개 페이지와 아카이브 스튜디오 (Vite · TanStack Router) |
| `packages/shared` | `.pinproof/` 타입, 마크다운 파서 · 렌더러, 디자인 토큰, 글꼴 |
