# Validation Scenarios

Smoke-test cases for `class-total-package-cc`.

## Scenario 1: 고등 사회과 PBL + 수행평가 (패키지형)

**입력**: "사회과 탐구 수업 패키지로 PBL과 탐구 보고서 수행평가를 함께 설계해 줘."

**기대 동작**:
- 활성화 모듈: `pbl-lesson-designer` + `inquiry-report-assessment`
- 비활성화 모듈: `board-writing-generator`, `mindmap-html-generator`
- 사회과 탐구 → social studies template 선택
- 출력: PBL 개요 + 단계별 흐름 + 수행평가 과제 안내문 + 루브릭 + AI 검증 기록
- 마지막에 HWPX 변환 여부 선택 제시

## Scenario 2: 중학교 개념 수업 판서 + 마인드맵 (수업형)

**입력**: "중학생용 사회과 개념 정리 수업 패키지. 판서와 마인드맵만 있으면 돼."

**기대 동작**:
- 활성화 모듈: `board-writing-generator` + `mindmap-html-generator`
- 비활성화 모듈: `pbl-lesson-designer`, `inquiry-report-assessment`
- 출력: 판서 계획 + 마인드맵 구조 + 교사 메모
- 마지막에 HWPX 변환 여부 선택 제시

## Scenario 3: 전체 패키지 (패키지형)

**입력**: "판서, 마인드맵, PBL, 수행평가를 모두 연결한 사회과 공개수업 패키지를 만들어 줘."

**기대 동작**:
- 활성화 모듈: 4개 모두
- 수업 목표·핵심 질문·용어 일관성 유지
- 출력 순서: 패키지 개요 → 선택 모듈 → 공통 수업 흐름 → 모듈별 결과물 → 교사용 연결 메모 → HWPX 변환 안내

## 검증 커버리지 맵

- [ ] 모듈 선택 로직 (required vs optional)
- [ ] 템플릿 우선 동작 (school level + subject 기준)
- [ ] 공통 앵커 일관성 (목표·핵심 질문·산출물·평가 용어)
- [ ] AI 검증 가시성 (PBL·수행평가 포함 시)
- [ ] 출력 모드 제어 (간단형·수업형·패키지형)
- [ ] HWPX 변환 선택 단계 노출

## Quick check rule

검증 시 우선 확인:

1. 필요한 모듈만 활성화되었는가
2. 선택된 템플릿이 학교급·교과에 맞는가
3. 목표·핵심 질문·산출물·평가 용어가 모듈 간 일치하는가
4. 출력 분량이 간단형·수업형·패키지형 기준에 맞는가
5. HWPX 변환 안내가 마지막에 제시되는가
