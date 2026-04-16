# Template Composition Guide

Use this reference when `class-total-package-cc` needs to assemble outputs from linked skill template packs.

## Core principle

Do not start from a blank page when a linked module already has a strong reusable template.

## Linked template packs

> **전제 조건:** 아래 템플릿 팩은 해당 스킬(`pbl-lesson-designer`, `inquiry-report-assessment`)이
> `~/.claude/plugins/`에 설치되어 있을 경우에만 적용 가능합니다.
> 미설치 시 템플릿 없이 자유 형식으로 생성합니다.

### PBL

From `pbl-lesson-designer` (설치된 경우에만 적용):

- `pbl-template-pack.md`

Recommended outputs:

- PBL 수업 개요
- 단계별 수업 흐름
- 팀 역할표
- 탐구 기록지
- AI 사용 및 검증 기록표
- 중간 점검표

### Inquiry-report assessment

From `inquiry-report-assessment` (설치된 경우에만 적용):

- `inquiry-report-template-pack.md`
- `inquiry-report-template-pack-middle.md`
- `inquiry-report-template-pack-high.md`
- `inquiry-report-template-pack-social.md`

Recommended outputs:

- 학생 과제 안내문
- 수행평가 기준표
- 개인/모둠 반영 방식
- AI 사용 및 검증 기록표
- 교사용 피드백 양식
- 기록용 메모

## Selection rules

- school level first
- subject next
- module purpose after that

### School level rule

- `중학교`, `중등 공통`, `기초형` → middle template
- `고등학교`, `심화`, `논리형`, `분석형` → high template

### Subject rule

- `사회`, `역사`, `지리`, `정치`, `경제`, `윤리`, `국제` → social studies template

## Composition rule

When several modules are selected:

- unify the objective
- unify the key question
- unify the final artifact
- unify the evaluation point wording

Then assemble the minimum useful output set.

## Minimum useful output sets

- `PBL only`
  - overview
  - phase plan
  - inquiry record
- `Assessment only`
  - task sheet
  - rubric
  - feedback form
- `PBL + Assessment`
  - overview
  - phase plan
  - task sheet
  - rubric
  - AI log if needed
  - teacher memo
