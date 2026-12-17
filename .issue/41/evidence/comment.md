## 작업 요약

피드백 게시판 코드를 저장소에서 모두 지웠습니다. 봇 코드는 게시판을 쓰지 않아서 봇 기능에는 영향이 없습니다.
서버 정리(board.db 백업, web 컨테이너와 Caddy 블록 제거, `.env` 정리)는 머지한 뒤 배포할 때 진행합니다.

## 변경 전후

화면 변경이 아니라 삭제 작업이라, 캡처 대신 텍스트로 남겼습니다.

| 항목 | 전 | 후 |
| --- | --- | --- |
| 게시판 참조가 있는 파일 | 12개 (`src/web/*`, `tests/web.test.ts`, compose·문서·설정) | 없음 |
| 테스트 | 9개 파일 | 8개 파일, 76개 통과 |
| 서버 컨테이너 | bot, web | 배포 후 갱신 예정 |
| team-splitter.hwiii.com | `HTTP/2 401` (게시판 로그인) | 배포 후 갱신 예정 |

원본: `.issue/41/evidence/before/server.txt`, `.issue/41/evidence/after/repo.txt`

## 변경 파일

- `src/web/`, `tests/web.test.ts`: 삭제
- `compose.yml`: web 서비스와 proxy 네트워크 삭제
- `Dockerfile`: 게시판 로고용 이미지 복사 삭제
- `.env.example`, `package.json`(`dev:web`), `docs/deploy.md` 8절: 게시판 항목 삭제

## 검증

- `npm run typecheck`, `npm run build`, `npm test` 통과

## 남은 일

- 배포할 때 서버 정리: board.db 백업 → `docker compose up -d --build --remove-orphans` → Caddy 블록 제거·reload → `.env` 게시판 항목 제거
