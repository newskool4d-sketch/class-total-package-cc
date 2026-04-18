---
name: class-total-package-cc
description: "Use when the user wants a Korean lesson package that selectively combines teaching modules — board-writing, mind map, PBL, and inquiry-report assessment. Trigger for: 수업 토탈 패키지, 수업팩, 수업 번들, 판서+마인드맵+PBL 묶기, 수행평가까지 포함한 수업 설계, 선택형 수업 모듈 구성, class-total-package-cc."
metadata:
  short-description: Claude Code용 선택형 수업 모듈 패키지 번들 스킬 (HWPX 변환 포함)
---

# Class Total Package (Claude Code)

선택형 수업 모듈 패키지 스킬. 여러 수업 설계 모듈을 조합하여 완성된 수업 패키지를 만든다.

필요할 때만 참조:
- 모듈 선택·연결 규칙 → [references/package-rules.md](references/package-rules.md)
- 템플릿 우선 조합 규칙 → [references/template-composition-guide.md](references/template-composition-guide.md)
- 호출 예시 → [references/example-prompts.md](references/example-prompts.md)
- 검증 시나리오 → [references/validation-scenarios.md](references/validation-scenarios.md)

## 핵심 원칙

- 모든 모듈은 선택 사항이다. 요청하지 않은 모듈은 생성하지 않는다.
- 명시하지 않은 경우 최소한의 합리적 모듈 조합을 추론하고 가정을 먼저 밝힌다.
- 출력 모드를 명시하지 않으면 `수업형`으로 기본 처리한다.

## 현재 모듈 구성

| 모듈 | 트리거 키워드 | 기본 상태 |
|------|--------------|-----------|
| `board-writing-generator` | 판서 | optional |
| `mindmap-html-generator` | 마인드맵 | optional |
| `pbl-lesson-designer` | PBL | optional |
| `inquiry-report-assessment` | 수행평가, 탐구 보고서, 평가 기준 | optional |

## 출력 모드

| 모드 | 설명 |
|------|------|
| `간단형` | 선택 모듈 핵심만 |
| `수업형` | 선택 모듈 + 교사 메모 (기본값) |
| `패키지형` | 선택 모듈 + 연계 평가 + 산출물 계획 |

## 모듈 인보크 규칙

- `판서` 요청 → `board-writing-generator` 로직 적용
- `마인드맵` 요청 → `mindmap-html-generator` 로직 적용 (아래 subject 전달 규칙 적용)
- `PBL` 요청 → `pbl-lesson-designer` 로직 적용
- `수행평가`, `탐구 보고서`, `평가 기준` 요청 → `inquiry-report-assessment` 로직 적용

### mindmap subject 전달 규칙

`mindmap-html-generator` 호출 시:
1. 수업 주제·교과명에서 subject를 감지하여 `data-subject` 값으로 전달
2. 교과 미확인 시 mindmap 스킬 내부 키워드 감지에 위임 (별도 확인 불필요)
3. subject가 명시된 경우 패키지 개요에 `테마: {교과}` 한 줄로 표시

모듈명 없이 패키지 요청 시 아래 매트릭스로 추론:

| 요청 유형 | 활성화 모듈 |
|----------|------------|
| 개념 정리 중심 수업 | board-writing-generator 또는 mindmap-html-generator |
| 수업 시각화까지 필요 | board-writing-generator + mindmap-html-generator |
| 프로젝트형 문제 해결 | pbl-lesson-designer |
| 보고서형 결과물 평가 | inquiry-report-assessment |
| 수업과 평가를 함께 설계 | pbl-lesson-designer + inquiry-report-assessment |
| 전체 수업 패키지 | 필요한 4개 모두 |

## PBL·평가 포함 시 필수 학습 행동

`pbl-lesson-designer` 또는 `inquiry-report-assessment` 선택 시 항상 포함:

- 토론
- 글쓰기
- 탐색·조사
- AI 활용 (초안·관점 확장·비교 재료로 사용, 정답 생성 금지)
- 정보 검증

학생은 반드시:
- 주장과 근거를 구별하고
- AI 출력과 출처 자료를 비교하며
- AI 사용 방식을 기록하고
- 중요 사실은 신뢰할 수 있는 자료로 검증하며
- 편향·누락·환각 위험을 반영해야 함

## 워크플로우

1. 수업 주제, 교과, 학년 수준, 시수 파악
2. 명시적으로 요청된 모듈 확인
3. 수업 흐름을 실질적으로 개선하는 선택적 모듈 추론
4. required 모듈과 optional 모듈 분리
5. required 산출물만 생성 (추가 요청 시 optional 생성)
6. 모듈 간 수업 목표, 핵심 질문, 활동 순서, 용어 일관성 유지
7. 복수 모듈 결합 시 산출물에 출처 모듈 표시
8. 템플릿 팩이 있는 모듈은 템플릿 우선 사용

## 응답 구조 (전체 패키지)

1. 패키지 개요
2. 선택 모듈 (required / optional 분리 표시)
3. 공통 수업 흐름
4. 모듈별 결과물
5. 교사용 연결 메모
6. **HWPX 변환 안내** (선택 단계)

단일 또는 두 개 모듈만 선택한 경우 전체 구조를 강제하지 않는다.

## HWPX 변환 안내 (마지막 선택 단계)

모든 모듈 산출물 Markdown 완성 후 다음 문구로 선택 제시:

---
> 생성된 자료를 HWPX 파일로 변환할까요?
>
> **Y**: 아래 명령어로 변환하세요 (Windows + 한글 설치 필수):
> ```bash
> python scripts/md_to_hwpx_com.py <생성된_파일.md> -o <저장할_폴더>
> ```
> **N**: Markdown 파일로 완료됩니다.

> [주의] HWPX 변환은 Windows 환경 + 한글(HWP) 설치 + `pip install pywin32` 필요
---

## 품질 체크리스트

완성 전 다음 항목 확인:

- [ ] 필요한 모듈만 사용했는가
- [ ] optional 모듈이 required와 명확히 분리되었는가
- [ ] PBL·평가 산출물에 토론·글쓰기·탐색·AI 검증·출처 확인이 포함되었는가
- [ ] 선택된 모듈 간 용어가 일관성 있는가
- [ ] 평가가 수업 활동과 연계되어 있는가
- [ ] 해당하는 경우 템플릿 팩을 사용했는가
