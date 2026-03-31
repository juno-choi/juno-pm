---
name: pm-outputs
description: "완료된 프로젝트를 아카이브하는 스킬. '프로젝트 종료', '프로젝트 완료', '아카이브', 'outputs으로 이동', '프로젝트 마무리' 등을 요청할 때 이 스킬을 사용한다. 프로젝트를 projects/에서 outputs/로 이동하고 상태를 done으로 변경한다."
---

# pm-outputs: 프로젝트 아카이브

완료된 프로젝트를 `projects/`에서 `outputs/`로 이동하고 상태를 정리한다.

## 워크플로우

### 1. 대상 프로젝트 확인

`projects/` 디렉토리에서 아카이브할 프로젝트를 특정한다.
- 사용자가 프로젝트 이름을 지정하면 해당 프로젝트를 사용한다
- 프로젝트가 하나뿐이면 자동 선택하되 사용자에게 확인한다
- 여러 개인데 지정이 없으면 목록을 보여주고 선택하게 한다

### 2. 상태 업데이트

프로젝트의 `tech_spec.md`가 존재하면 frontmatter의 `status`를 `done`으로 변경한다.

tech_spec.md가 없는 경우에도 이동은 진행한다.

### 3. 프로젝트 이동

프로젝트 디렉토리를 통째로 `outputs/`로 이동한다.

```bash
mv projects/{yyyyMMdd}_{project_name} outputs/
```

### 4. 완료 보고

이동 결과를 사용자에게 보여준다:

```
projects/{yyyyMMdd}_{project_name}/  →  outputs/{yyyyMMdd}_{project_name}/
  ├── requirements.md
  ├── PRD.md
  └── tech_spec.md (status: done)
```

## 주의사항

- 이동 전 반드시 사용자에게 대상 프로젝트를 확인한다.
- `outputs/` 디렉토리에 동일 이름이 이미 존재하면 사용자에게 알리고 진행 여부를 확인한다.
