# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Obsidian 기반의 프로젝트 관리(PM) vault. 소프트웨어 프로젝트의 요구사항, 기획서(PRD), 테크스펙을 체계적으로 관리한다.

## Repository Structure

- `context/` — 사용자 정보(`about-me.md`)와 작업 규칙(`rule.md`)
- `template/` — 프로젝트 문서 템플릿
  - `requirements.md` — 요구사항, 필요한 지식, 내부 정보 (frontmatter: `created`)
  - `PRD.md` — Confluence에서 가져온 기획서 원본 (빈 파일로 생성, 필요 시 채움)
  - `tech_spec.md` — 테크스펙 (frontmatter: `created`, `deadline`, `status`, `tags`). 과제명, 요약, 배경, 목표, 계획, 고려사항, 마일스톤 구조
- `projects/` — 활성 프로젝트 (`{yyyyMMdd}_{project name}/` 형식)
  - 각 프로젝트는 `requirements`, `PRD`, `tech_spec`으로 구성
- `outputs/` — 종료된 프로젝트 아카이브
- `reference/` — 참고 자료

## Skills (워크플로우)

- **pm-project**: 프로젝트 생성. requirements와 PRD를 빈 템플릿으로 자동 생성
- **pm-tech_spec**: requirements와 PRD를 참고하여 테크스펙 템플릿에 맞게 생성
- **pm-outputs**: 프로젝트 종료 시 outputs으로 이동 및 상태 처리

## Working Rules

- `pm-project` 스킬로 프로젝트를 생성한다
- PRD가 없는 경우도 존재한다
- PRD는 Confluence MCP를 통해 URL에서 md로 가져온다 (이미지 제외)
- 프로젝트 종료 시 `pm-outputs` 스킬로 아카이브한다

## MCP Integrations

- **Slack**: 커뮤니케이션
- **Confluence**: PRD 문서를 md 형태로 가져오기 (이미지는 깨지므로 제외)

## Conventions

- 응답 언어: **한국어**
- 프로젝트 디렉토리 네이밍: `{yyyyMMdd}_{project name}` (시작일 기준)
- 모든 문서는 Markdown 형식
- `.obsidian/` 디렉토리는 gitignore 대상
