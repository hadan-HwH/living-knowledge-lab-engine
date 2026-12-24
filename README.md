<p align="center">
  <img src="assets/logo.svg" width="96" alt="Living Knowledge Lab 로고">
</p>

<h1 align="center">Living Knowledge Lab Engine</h1>

<p align="center">
  기획 문서와 코드를 개념 단위로 연결하고,<br>
  변경의 근거와 영향 범위를 추적하는 지식 엔진
</p>

<p align="center">
  <a href="https://github.com/hadan-HwH/living-knowledge-lab-engine/actions/workflows/verify.yml"><img src="https://github.com/hadan-HwH/living-knowledge-lab-engine/actions/workflows/verify.yml/badge.svg" alt="자동 검증 상태"></a>
  <a href="https://github.com/hadan-HwH/product-planning-ir"><img src="https://img.shields.io/badge/%EC%9D%B4%EC%A0%84%20%EC%8B%A4%ED%97%98-PPIR-0F766E?style=flat-square" alt="이전 실험: PPIR"></a>
</p>

## 프로젝트 소개

기획 문서를 체계적으로 정리하기 위한 두 번째 실험입니다.

기획 문서와 실제 구현 코드는 같은 기능을 서로 다른 방식으로 설명합니다. 변경이 쌓이면 어느 설명이 최신인지, 특정 결정이 코드의 어디에 반영되어 있는지, 이전에는 왜 다르게 설계했는지 파악하기 어려워집니다.

Living Knowledge Lab(LKL)은 Markdown 문서와 Python, TypeScript 코드를 분석해 관련 정보를 개념 단위로 연결합니다. 문서를 새로 작성하는 대신, 이미 작성한 문서와 코드에서 필요한 맥락을 찾을 수 있게 하는 것이 목표입니다.

이전 실험인 [PPIR](https://github.com/hadan-HwH/product-planning-ir)에서는 사람이 지식 구조를 직접 작성하고 유지해야 하는 부담이 컸습니다. LKL은 기존 자료에서 구조를 추출하도록 접근 방식을 바꿨습니다.

## 주요 기능

| 기능 | 설명 |
|---|---|
| 개념 중심 구조화 | 여러 문서와 코드에 흩어진 정보를 같은 개념 아래 연결합니다. |
| 출처 추적 | 정리한 내용을 원본 문서의 위치나 코드 심볼과 연결합니다. |
| 변경 이력 관리 | 현재 유효한 내용과 과거 기록을 구분해 결정의 변화를 확인합니다. |
| 영향 범위 탐색 | 문서, 코드, 개념을 변경할 때 함께 확인할 항목을 조회합니다. |
| 일관성 점검 | 관련 자료 사이의 값 불일치 후보를 제시해 검토를 돕습니다. |

## 사용 예시

'주문 취소 가능 시간'이 정책 문서, 회의록, 코드, 화면 문서에 각각 기록된 상황을 가정한 예시입니다. LKL은 네 자료를 하나의 개념으로 연결하고 현재 내용, 출처, 변경 이력, 값이 다른 자료를 함께 표시합니다.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" width="100%" alt="정책 문서, 회의록, 코드, 화면 문서에 흩어진 주문 취소 가능 시간을 하나의 개념으로 연결하고 현재 내용, 출처, 변경 이력, 불일치 후보를 표시한 예시">
</picture>
</p>

연결한 내용은 세 가지 질의로 조회합니다.

| 질의 | 조회 내용 |
|---|---|
| `how` | 개념의 현재 내용과 출처 |
| `recent` | 최근 변경되어 과거 기록으로 분류된 내용 |
| `impact` | 문서, 코드, 개념을 변경할 때 영향을 받는 항목 |

## 동작 방식

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img src="assets/flow-light.svg" width="100%" alt="처리 흐름. 자료 수집, 개념 추출, 원문 대조, 지식 구성, 조회와 점검 순서로 진행한다. 개념 추출에만 LLM을 사용하고 이후 단계는 규칙으로 처리해 같은 기록에서 같은 결과를 생성한다">
</picture>
</p>

- **LLM의 역할 제한**: 의미를 바탕으로 개념을 추출하고 관계를 판단하는 단계에만 LLM을 사용합니다. 결과를 구성하고 검증하는 단계는 규칙에 따라 처리합니다.
- **원문 기반 검증**: 추출한 문장이 원문에 실제로 존재하는지 대조하고 확인되지 않은 문장은 제외합니다.
- **재현 가능한 결과**: 저장된 추출 기록만으로 전체 결과를 다시 생성합니다. 같은 기록에서는 바이트 단위로 같은 결과가 나옵니다.
- **지식 구조 검증**: 출처, 참조, 이력 보존, 재현성에 관한 16개 규칙을 검사합니다. 전체 규칙은 [INVARIANTS.md](engine/INVARIANTS.md)에 있습니다.

## 저장소 구성

```
living-knowledge-lab-engine/
├── engine/
│   ├── structure_app.py        # 명령 진입점
│   ├── ingest.py, parsers.py   # 문서와 코드 수집
│   ├── subconcept.py           # 원문 대조
│   ├── depth_promote.py        # 개념 통합
│   ├── ask.py, brief.py        # 조회와 요약
│   ├── crosscheck.py           # 값 불일치 후보 탐색
│   ├── provenance_gate.py      # 문서 출처 검사
│   ├── viewer.py               # HTML 뷰어 생성
│   ├── regen.py                # 전체 결과 재생성
│   └── fixtures/               # 예시 데이터
└── scripts/regen.sh            # 재생성 실행
```

## 검증

변경 사항을 푸시할 때마다 GitHub Actions에서 아래 검증을 실행합니다.

| 단계 | 확인 내용 |
|---|---|
| 테스트 | 처리 단계와 검증 규칙에 대한 테스트 1,051개 |
| 재생성 | 저장된 추출 기록으로 전체 결과를 다시 생성 |
| 재현성 | 재생성한 결과가 저장된 결과와 바이트 단위로 일치하는지 확인 |

예시 데이터는 개인 프로젝트의 기획 문서와 앱 코드입니다. 문서와 코드의 1,482개 구간을 297개 개념과 242개 관계로 정리했습니다.

## 실행 방법

Python 3.9 이상이 필요합니다. 예시 데이터의 테스트, 재생성, 조회에는 LLM API가 필요하지 않습니다.

```bash
git clone https://github.com/hadan-HwH/living-knowledge-lab-engine.git
cd living-knowledge-lab-engine
pip install -r requirements.txt

cd engine
python -m pytest -q
```

예시 데이터의 재생성과 조회 명령은 [엔진 기술 문서](engine/README.md)에 있습니다.

## 한계와 후속 적용

- 저장된 추출 기록 이후의 처리는 재현할 수 있지만, LLM의 추출 결과는 실행할 때마다 달라질 수 있습니다.
- LLM을 호출하는 코드는 포함하지 않았습니다. 다른 문서에 적용하려면 추출 단계를 직접 구성해야 합니다.
- 표에 적힌 값의 차이만 확인합니다. 문장으로 적힌 값의 차이나 의미적 모순은 탐지하지 못합니다.
- 불일치 후보 가운데 어느 값이 올바른지는 사람이 판단해야 합니다.

두 실험에서 확인한 한계를 반영해, 이후 팀의 기획 문서는 사람이 직접 작성하고 관리하기 쉬운 구조로 정리했습니다. 제품별로 Spec, Rules, Screens 문서를 나누고 같은 내용은 한 문서에만 작성해 링크로 연결합니다. 결정에는 번호를 부여하고 PR 병합으로 승인 기록을 남깁니다.

## 기술 스택과 문서

Python, YAML, Markdown, TypeScript 파싱, LLM, pytest, GitHub Actions

- [Engine Documentation](engine/README.md): 파이프라인, 재생성, 조회, 검증 흐름
- [Invariants](engine/INVARIANTS.md): 16개 규칙과 설계 배경
