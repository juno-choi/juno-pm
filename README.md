# PM Vault

Obsidian + Claude Code 기반의 프로젝트 관리(PM) vault.
소프트웨어 프로젝트의 요구사항, 기획서(PRD), 테크스펙을 체계적으로 관리한다.

---

## 디렉토리 구조

```
pm/
├── context/          # 사용자 정보, 작업 규칙
├── template/         # 문서 템플릿 (requirements, PRD, tech_spec)
├── projects/         # 활성 프로젝트
│   └── {yyyyMMdd}_{project name}/
│       ├── requirements.md
│       ├── PRD.md
│       └── tech_spec.md
├── outputs/          # 종료된 프로젝트 아카이브
└── reference/        # 참고 자료
```

---

## 사용법

### 1. 프로젝트 생성

```
/pm-project
```

- Claude Code에서 `/pm-project` 스킬을 실행한다.
- `projects/{yyyyMMdd}_{project name}/` 디렉토리가 생성된다.
- `requirements.md`와 `PRD.md`가 빈 템플릿으로 자동 생성된다.

### 2. 요구사항 작성

`requirements.md`에 다음 항목을 채운다:

- **요구사항** — 프로젝트에서 구현해야 할 내용
- **진행시 필요한 지식** — 기술적 배경지식
- **필요한 내부 정보** — AI가 모르는 사내 정보 (API 스펙, DB 스키마 등)

### 3. PRD 가져오기 (선택)

PRD가 Confluence에 있는 경우:

```
Confluence URL을 알려주면 MCP를 통해 PRD.md로 가져옵니다.
```

- Confluence MCP를 통해 URL에서 마크다운으로 변환한다.
- 이미지는 깨지므로 제외된다.
- PRD가 없는 프로젝트도 존재한다.

### 4. 테크스펙 생성

```
/pm-tech_spec
```

- `requirements.md`와 `PRD.md`를 참고하여 `tech_spec.md`를 생성한다.
- 과제명, 요약, 배경, 목표, 계획, 고려사항, 마일스톤 구조로 작성된다.
- frontmatter에 `created`, `deadline`, `status`, `tags`가 포함된다.

### 5. 프로젝트 종료

```
/pm-outputs
```

- 완료된 프로젝트를 `projects/`에서 `outputs/`로 이동한다.
- 상태를 `done`으로 변경한다.

---

## 워크플로우 요약

```
/pm-project → requirements 작성 → (PRD 가져오기) → /pm-tech_spec → 개발 → /pm-outputs
```

---

## MCP 연동

| MCP | 용도 |
|-----|------|
| **Confluence** | PRD 문서를 마크다운으로 가져오기 |
| **Slack** | 커뮤니케이션 |

---

## 규칙

- 프로젝트 디렉토리명: `{yyyyMMdd}_{project name}` (시작일 기준)
- 모든 문서는 Markdown 형식
- `.obsidian/` 디렉토리는 gitignore 대상
