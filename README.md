<p align="center">
  <img src="assets/logo.svg" width="96" alt="Living Knowledge Lab 로고">
</p>

<h1 align="center">Living Knowledge Lab Engine</h1>

<p align="center">
  이미 써 둔 기획 문서와 코드에서 <b>같은 개념을 찾아 한곳에 연결</b>하는 지식 엔진입니다.<br>
  기획 문서를 정리하기 위한 두 번째 실험입니다.
</p>

<p align="center">
  <a href="https://github.com/hadan-HwH/living-knowledge-lab-engine/actions/workflows/verify.yml"><img src="https://github.com/hadan-HwH/living-knowledge-lab-engine/actions/workflows/verify.yml/badge.svg" alt="자동 검증 상태"></a>
  <img src="https://img.shields.io/badge/Research-Prototype-64748b?style=flat-square" alt="연구용 프로토타입">
  <a href="https://github.com/hadan-HwH/product-planning-ir"><img src="https://img.shields.io/badge/%EC%9D%B4%EC%A0%84%20%EC%8B%A4%ED%97%98-PPIR-0F766E?style=flat-square" alt="이전 실험: PPIR"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="정책 문서, 회의록, 코드에 흩어진 '주문 취소 가능 시간'을 개념 카드 하나로 모으고 지금 값, 출처, 이력, 어긋남 후보를 보여 주는 그림" width="100%">
</picture>

> 개인 연구 프로젝트입니다. 저장소에는 데모 데이터만 들어 있습니다.

## 요약

- 문서를 새로 쓰지 않고 이미 있는 기획 문서와 코드에서 개념을 뽑아 출처와 변경 이력을 붙입니다.
- AI는 개념 추출만 맡고 조립과 검증은 규칙으로 처리합니다. 다시 만들어도 결과가 바이트 단위로 같습니다.
- 데모에서는 문서와 코드의 1,482개 구간을 개념 297개와 관계 242개로 정리했습니다.
- 테스트 1,051개를 GitHub Actions에서 push마다 실행합니다.

## 배경

기획 문서와 코드는 같은 기능을 서로 다른 말로 설명합니다. 변경이 쌓이면 이런 질문에 답하기 어려워집니다.

- 어느 설명이 최신인가?
- 이 결정은 코드 어디에 반영되어 있나?
- 예전에는 왜 다르게 정했나?

앞선 실험 [PPIR](https://github.com/hadan-HwH/product-planning-ir)에서는 사람이 구조를 직접 써야 해서 오래 유지하기 어려웠습니다. LKL은 이미 있는 자료에서 구조를 뽑아 같은 개념끼리 연결합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/journey-dark.svg">
  <img src="assets/journey-light.svg" alt="문서 정리 과정: 흩어진 문서, 한곳에 모으기, PPIR, LKL, 팀 기획 문서 저장소" width="100%">
</picture>

## 주요 기능

| 기능 | 설명 |
|---|---|
| 개념으로 묶기 | 여러 문서와 코드에 흩어진 내용을 같은 개념 아래로 모읍니다. |
| 출처 연결 | 정리한 내용마다 원래 문서와 코드의 위치를 붙입니다. |
| 변경 이력 | 지금 유효한 내용과 지난 내용을 구분해 보여 줍니다. |
| 영향 범위 | 코드나 개념 하나를 바꾸면 무엇이 함께 걸리는지 찾습니다. |
| 어긋남 점검 | 같은 개념에 다른 값이 적힌 곳을 후보로 알려 줍니다. |

## 예시

'주문 취소 가능 시간'이 정책 문서, 회의록, 코드에 따로 적혀 있으면 셋을 같은 개념으로 묶어 카드 한 장으로 정리합니다.

| 항목 | 내용 |
|---|---|
| 지금 내용 | 결제 후 30분 안에 취소할 수 있음 |
| 출처 | 정책 문서의 절, 회의록의 줄, 코드의 상수 |
| 이력 | 1시간에서 30분으로 바뀐 기록과 근거 |
| 어긋남 후보 | 안내 문구에는 아직 '1시간'으로 남아 있음 |

정리한 뒤에는 세 가지를 조회합니다.

| 질문 | 명령 |
|---|---|
| 지금 기준이 무엇인가? | `brief` |
| 최근에 무엇이 바뀌었나? | `recent` |
| 이 코드를 고치면 어디에 영향이 있나? | `impact` |

## 동작 방식

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img src="assets/flow-light.svg" alt="처리 흐름: 문서와 코드, 개념 추출, 원문 대조, 정리, 조회와 점검. 개념 추출만 AI가 하고 그 뒤는 규칙으로 처리한다" width="100%">
</picture>

- **AI는 의미를 읽는 일만 합니다.** 개념을 뽑고 관계를 판단하는 일만 AI가 맡고 나머지는 규칙으로 처리합니다.
- **원문에 없는 말은 넣지 않습니다.** AI가 뽑은 인용이 원문에 실제로 있는지 하나씩 대조하고 없으면 거부합니다.
- **다시 돌려도 같은 결과가 나옵니다.** AI가 뽑은 결과를 기록으로 남기고 그 기록만으로 다시 만들어 비교합니다.
- **지켜야 할 규칙을 정해 둡니다.** 출처가 있는지, 참조가 끊기지 않았는지, 이력이 지워지지 않았는지 등 16개를 [INVARIANTS.md](engine/INVARIANTS.md)에 정리했습니다.

| 단계 | 처리 | 결과 |
|---|:---:|---|
| 수집 | 규칙 | 문서의 절과 코드의 함수, 상수 목록 |
| 개념 추출 | AI | 개념, 관계, 다른 이름 후보 |
| 원문 대조 | 규칙 | 원문에 없는 인용 거부 |
| 정리 | 규칙 | 개념별 지금 내용과 이력 |
| 조회와 점검 | 규칙 | 요약, 영향 범위, 어긋남 후보, 뷰어 |

## 저장소 구성

```
living-knowledge-lab-engine/
├── engine/
│   ├── structure_app.py        # 명령 진입점(수집, 정리, 조회)
│   ├── regen.py                # 다시 만들기 절차
│   ├── ingest.py, parsers.py   # 문서와 코드 수집
│   ├── subconcept.py           # 원문 대조
│   ├── canon_store.py          # 개념 목록 하나로 합치기
│   ├── queries.py, brief.py    # 조회와 요약
│   ├── crosscheck.py           # 어긋남 후보 찾기
│   ├── provenance_gate.py      # 내보내는 문서의 출처 검사
│   ├── viewer.py               # HTML 뷰어 생성
│   ├── INVARIANTS.md           # 지켜야 할 규칙 16개
│   └── fixtures/               # 데모 데이터
└── scripts/regen.sh            # 다시 만들기 실행
```

## 검증

GitHub Actions에서 push마다 아래를 실행합니다.

| 단계 | 확인 내용 |
|---|---|
| 테스트 | 단계별 동작과 검증 규칙(1,051개) |
| 다시 만들기 | 저장한 기록만으로 AI 없이 처음부터 다시 생성 |
| 재현성 | 다시 만든 결과가 저장소의 결과와 바이트 단위로 같은지 |

## 한계

- 표에 적힌 값의 차이는 찾아내지만 글과 글 사이의 뜻 차이는 찾지 못합니다.
- 값이 다른 곳을 알려 줄 뿐, 어느 쪽이 맞는지는 사람이 정해야 합니다.

## 실험 이후

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/team-dark.svg">
  <img src="assets/team-light.svg" alt="팀 기획 문서 구조: 제품 하나에 폴더 하나, 그 안에 Spec, Rules, Screens 세 문서. 결정은 번호를 붙여 기록하고 승인은 PR 병합으로 남기며 다른 팀에는 그 시점의 문서를 고정해 전달" width="100%">
</picture>

두 실험을 거쳐 팀의 기획 문서는 사람이 쓰고 읽기 쉬운 단순한 구조로 정리했습니다. 제품마다 문서를 셋으로 나누고, 같은 사실은 한 문서에만 쓰고 나머지는 링크로 연결합니다.

## 실행 방법

Python 3.9 이상이 필요합니다. 데모의 테스트, 다시 만들기, 조회에는 LLM API가 필요하지 않습니다.

```bash
git clone https://github.com/hadan-HwH/living-knowledge-lab-engine.git
cd living-knowledge-lab-engine
pip install -r requirements.txt

cd engine
python -m pytest -q
```

데모 데이터로 다시 만들고 조회하는 명령은 [엔진 기술 문서](engine/README.md)에 있습니다.

## 기술 스택과 문서

Python, YAML, Markdown, TypeScript 코드 분석, LLM 추출, pytest, GitHub Actions

- [Engine Documentation](engine/README.md): 파이프라인, 다시 만들기, 조회, 검증 흐름
- [Invariants](engine/INVARIANTS.md): 지켜야 할 규칙과 설계 배경
