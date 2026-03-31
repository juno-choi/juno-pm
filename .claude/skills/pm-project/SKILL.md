---
name: pm-project
description: "Obsidian PM vault에서 새 프로젝트를 생성하는 스킬. 사용자가 '프로젝트 생성', '새 프로젝트', 'project 만들어', 'PM 프로젝트 시작' 등을 요청하거나, Confluence PRD를 가져와서 프로젝트를 세팅하고 싶다고 할 때 반드시 이 스킬을 사용한다. 프로젝트 관련 초기 세팅이나 디렉토리 구성 요청에도 트리거된다."
---

# pm-project: 프로젝트 생성

이 스킬은 PM vault의 `projects/` 디렉토리에 새 프로젝트를 생성한다.

## 워크플로우

### 1. 프로젝트 이름 확인

사용자에게 **프로젝트 이름**을 반드시 확인한다. 사용자가 이미 이름을 제시한 경우 그대로 사용한다.

### 2. 프로젝트 디렉토리 생성

`projects/{yyyyMMdd}_{project_name}/` 형식으로 디렉토리를 생성한다.
- `yyyyMMdd`는 **오늘 날짜** 기준
- `project_name`은 사용자가 지정한 이름 (영문 kebab-case 권장, 한글도 허용)

### 3. requirements.md 생성

`template/requirements.md`를 그대로 복사한다. frontmatter의 `created` 필드에 오늘 날짜(`yyyy-MM-dd`)를 채운다.

내용은 사용자가 직접 작성할 것이므로 템플릿 구조만 유지한다.

### 4. PRD.md 생성

빈 `PRD.md` 파일을 생성한다.

사용자가 Confluence URL을 함께 제공한 경우:
1. "해당 Confluence 페이지에서 PRD를 가져올까요?"라고 확인한다
2. 사용자가 동의하면 Confluence MCP(`getConfluencePage`)를 통해 페이지 내용을 가져온다
3. 이미지는 깨지므로 제외하고, 텍스트 내용만 markdown으로 변환하여 `PRD.md`에 작성한다

사용자가 URL을 제공하지 않은 경우 빈 파일로 둔다.

### 5. 완료 보고

생성된 프로젝트 구조를 사용자에게 보여준다:

```
projects/{yyyyMMdd}_{project_name}/
  ├── requirements.md  (템플릿 복사됨 - 내용 작성 필요)
  └── PRD.md           (빈 파일 / Confluence에서 가져옴)
```

tech_spec은 이 단계에서 생성하지 않는다. requirements와 PRD가 준비된 후 `pm-tech_spec` 스킬로 별도 생성한다.

## 주의사항

- 프로젝트 이름 없이 진행하지 않는다. 반드시 사용자에게 확인한다.
- requirements.md의 내용을 임의로 채우지 않는다. 템플릿만 복사한다.
- Confluence PRD를 가져올 때 사용자 동의 없이 진행하지 않는다.
