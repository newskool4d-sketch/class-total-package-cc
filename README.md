# class-total-package-cc

Claude Code용 선택형 수업 모듈 패키지 플러그인.  
판서·마인드맵·PBL·수행평가를 선택 조합하고, HWPX 문서 변환까지 병행하는 수업 설계 번들 스킬.

> Codex 버전: `class-total-package` (별도 저장소)

---

## 모듈 구성

| 모듈 | 트리거 | 설명 |
|------|--------|------|
| `board-writing-generator` | 판서 | 판서 계획·레이아웃 생성 |
| `mindmap-html-generator` | 마인드맵 | 개념 마인드맵 구조 생성 |
| `pbl-lesson-designer` | PBL | 프로젝트 기반 수업 설계 |
| `inquiry-report-assessment` | 수행평가, 탐구 보고서 | 탐구 보고서 평가 설계 |

## 설치

```bash
# Claude Code 플러그인 폴더에 클론
git clone https://github.com/Inspector_Hongssam/class-total-package-cc \
  ~/.claude/plugins/class-total-package-cc
```

Claude Code를 재시작하면 `class-total-package-cc` 스킬이 자동 로드됩니다.

## 사용법

Claude Code에서 다음 표현으로 호출:

```
수업 토탈 패키지에서 판서와 PBL만 묶어 줘.
고등학교 사회과 수업용 패키지 만들어 줘. PBL과 수행평가 포함.
중학생용 수업 패키지. 판서와 마인드맵만 있으면 돼.
단원 수업용 전체 패키지를 패키지형으로 만들어 줘.
```

## 출력 모드

| 모드 | 설명 |
|------|------|
| `간단형` | 선택 모듈 핵심만 |
| `수업형` | 선택 모듈 + 교사 메모 (기본값) |
| `패키지형` | 선택 모듈 + 연계 평가 + 산출물 계획 |

## HWPX 변환 (선택 기능)

수업 패키지 생성 완료 후, Claude가 HWPX 변환 여부를 묻습니다.  
변환하려면 아래 조건이 필요합니다:

**요구사항:**
- OS: Windows (필수)
- 한글(HWP) 설치
- Python 패키지: `pip install pywin32`

**실행:**
```bash
python scripts/md_to_hwpx_com.py 생성된파일.md -o 저장폴더/
```

비Windows 환경에서는 Markdown 출력만 사용 가능합니다.

## 파일 구조

```
class-total-package-cc/
├── .claude-plugin
├── README.md
├── skills/
│   └── class-total-package-cc/
│       ├── skill.md
│       └── references/
│           ├── package-rules.md
│           ├── template-composition-guide.md
│           ├── example-prompts.md
│           └── validation-scenarios.md
└── scripts/
    └── md_to_hwpx_com.py
```

## 라이선스

MIT
