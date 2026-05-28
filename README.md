# feedme-clone

웹 페이지 URL을 붙여넣으면 본문을 Markdown으로 추출해 보여주는 도구입니다. 결과를 클립보드에 복사하거나 `.md` 파일로 다운로드하고, ChatGPT·Claude에 바로 넘길 수 있습니다.

## 주요 기능

- **URL → Markdown 변환** — URL 입력 후 버튼 클릭으로 본문 추출
- **결과 내보내기** — 클립보드 복사 / `.md` 파일 다운로드
- **LLM 연동** — 프롬프트 프리셋(요약·번역·설명) 또는 직접 입력 후 ChatGPT·Claude로 열기
- **다크모드** — 시스템 설정 자동 감지, 토글로 수동 전환

## 기술 스택

- **Framework**: Next.js 16 (App Router)
- **UI**: React 19, Tailwind CSS 4, shadcn/ui, Radix UI, Base UI
- **Icons**: Lucide React
- **Testing**: Vitest, Testing Library, Playwright
- **Lint**: ESLint
- **Package Manager**: Bun

## 시작하기

```bash
bun install
bun dev
```

[http://localhost:3000](http://localhost:3000)에서 결과를 확인할 수 있습니다.

E2E 테스트를 처음 실행하기 전에 Chromium을 설치합니다:

```bash
bunx playwright install chromium
```

## 스크립트

| 명령어 | 설명 |
|---|---|
| `bun dev` | 개발 서버 실행 |
| `bun run build` | 프로덕션 빌드 |
| `bun start` | 프로덕션 서버 실행 |
| `bun run lint` | ESLint 실행 |
| `bun run test` | Vitest 실행 |
| `bun run test:watch` | Vitest 워치 모드 |
| `bun run test:e2e` | Playwright E2E 실행 |

## Hooks

Claude Code hooks 기반 자동 품질 게이트 (`.claude/settings.json`)

| 단계 | 트리거 | 동작 |
|---|---|---|
| **WorktreeCreate** | 워크트리 생성 | `worktree-create.sh` — main 동기화, `.env` 복사, 의존성 설치 |
| **PostToolUse** | `Write\|Edit` | `lint-fix.sh` — ESLint auto-fix |

## 테스트 파일 컨벤션

| 파일 패턴 | 용도 |
|---|---|
| `*.test.tsx` / `*.test.ts` | 단위·통합·수용 기준 테스트 (Vitest, colocated) |
| `*.spec.ts` | E2E 테스트 (Playwright, `e2e/`) |

자세한 테스팅 원칙과 Stack은 [CLAUDE.md → Testing](./CLAUDE.md#testing)을 참조합니다.

## Claude Code 워크플로우

```mermaid
flowchart LR
    A["/idea-refine"] --> B["/write-spec"]
    B --> C["/sketch-wireframe"]
    C --> D["/draft-plan"]
    D --> E["/execute-plan"]
    E --> F["/compound"]
```

`artifacts/<feature>/spec.md`가 각 feature의 **단일 불변 계약**입니다. spec.md의 Success Criteria에서 테스트를 파생하고, 구현이 spec.md와 맞지 않으면 구현을 수정합니다.
