<p align="center">
  <img src="assets/hero.png" width="100%" alt="Living Knowledge Lab. 정책 문서, 회의록, 코드에 흩어진 주문 취소 가능 시간을 카드 하나로 모으고 지금 값, 출처, 이력, 어긋난 곳을 보여 주는 그림">
</p>

<h1 align="center">Living Knowledge Lab Engine</h1>

<p align="center">
  이미 써 둔 기획 문서와 코드에서 같은 개념을 찾아 출처, 변경 이력과 함께 연결하는 지식 엔진입니다.<br>
  기획 문서를 AI가 정확히 읽게 만드는 두 번째 실험입니다.
</p>

<p align="center">
  <a href="https://github.com/hadan-HwH/living-knowledge-lab-engine/actions/workflows/verify.yml"><img src="https://github.com/hadan-HwH/living-knowledge-lab-engine/actions/workflows/verify.yml/badge.svg" alt="자동 검증 상태"></a>
</p>

<p align="center">
  <a href="#배경">배경</a> |
  <a href="#예시">예시</a> |
  <a href="#기술적-과제와-해결">기술적 과제와 해결</a> |
  <a href="#아키텍처">아키텍처</a> |
  <a href="#실험-이후">실험 이후</a> |
  <a href="#실행-방법">실행 방법</a>
</p>

> 개인 연구 프로젝트입니다. 저장소에는 데모 데이터만 들어 있습니다.

## 요약

- 문서를 새로 쓰지 않고, 이미 있는 기획 문서와 코드에서 개념과 관계를 뽑아 연결합니다.
- 데모에서 문서와 코드의 1,482개 구간을 개념 297개와 관계 242개로 정리했습니다.
- AI는 개념을 뽑는 일만 하고 나머지는 규칙으로 처리합니다. 다시 만들어도 결과가 바이트 단위로 같습니다.
- 테스트 1,051개를 GitHub Actions에서 push마다 실행합니다.

## 배경

기획 문서와 코드는 같은 기능을 서로 다른 말로 설명합니다. 변경이 쌓이면 어느 설명이 최신인지, 결정이 코드 어디에 반영됐는지, 예전에는 왜 다르게 정했는지 답하기 어려워집니다.

앞선 실험 [PPIR](https://github.com/hadan-HwH/product-planning-ir)에서는 사람이 구조를 직접 써야 해서 오래 유지하기 어려웠습니다. 이번에는 이미 있는 자료에서 구조를 뽑아내는 방식으로 바꿨습니다.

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

## 기술적 과제와 해결

### 1. AI가 지어낸 문장을 원문 대조로 차단

- **어려움**: AI에 문서 정리를 맡기면 원문에 없는 문장이 섞입니다.
- **해결**: AI가 뽑은 인용이 원문에 실제로 있는 구간인지 하나씩 대조하고 없으면 거부합니다.
- **결과**: 정리된 내용마다 원문의 문서 위치와 코드 위치가 붙어 근거를 바로 확인할 수 있습니다.

### 2. 다시 만들어도 같은 결과

- **어려움**: AI는 같은 입력에도 다른 답을 냅니다. 결과가 매번 달라지면 변경 이력을 믿을 수 없습니다.
- **해결**: AI가 뽑은 결과를 기록으로 저장하고 그 뒤의 정리와 병합은 규칙으로만 처리합니다.
- **결과**: AI 없이 기록만으로 처음부터 다시 만들어도 바이트 단위로 같습니다. 이 비교를 push마다 실행합니다.

### 3. 서로 다른 값을 자동으로 발견

- **어려움**: 같은 규칙이 정책 문서와 안내 문구, 코드에 다른 값으로 남습니다.
- **해결**: 같은 개념에 모인 내용끼리 값을 비교해 다른 곳을 후보로 알려 줍니다([`crosscheck.py`](engine/crosscheck.py)).
- **결과**: 표에 적힌 값의 차이는 찾아냅니다. 글과 글 사이의 뜻 차이는 다음 과제입니다.

## 아키텍처

<p align="center">
  <img src="assets/flow.png" width="100%" alt="문서와 코드, 개념 추출, 원문 대조, 정리, 조회의 다섯 단계. 개념 추출만 AI가 하고 그 뒤는 규칙으로 처리한다">
</p>

| 단계 | 처리 | 결과 | 코드 |
|---|---|---|---|
| 수집 | 규칙 | 문서의 절과 코드의 함수, 상수 목록 | `ingest.py`, `parsers.py` |
| 개념 추출 | AI | 개념, 관계, 다른 이름 후보 | `structure_app.py` |
| 원문 대조 | 규칙 | 원문에 없는 인용 거부 | `subconcept.py` |
| 정리 | 규칙 | 개념별 지금 내용과 이력 | `canon_store.py` |
| 조회와 점검 | 규칙 | 요약, 영향 범위, 어긋남 후보 | `queries.py`, `brief.py`, `crosscheck.py` |

출처가 있는지, 참조가 끊기지 않았는지, 이력이 지워지지 않았는지 같은 규칙은 [INVARIANTS.md](engine/INVARIANTS.md)에 정리하고 다시 만들 때마다 검사합니다.

## 실험 이후

<p align="center">
  <img src="assets/team-docs.png" width="100%" alt="제품마다 기획, 규칙, 화면 세 문서를 두고 결정 기록, PR 승인, 인계로 관리하는 팀 문서 구조">
</p>

두 실험을 거쳐 팀의 기획 문서는 사람이 쓰고 읽기 쉬운 단순한 구조로 정리했습니다.

- 제품마다 문서를 셋으로 나눕니다. 무엇을 만드는지(Spec), 어떻게 동작하는지(Rules), 어떻게 보이는지(Screens)입니다.
- 같은 사실은 한 문서에만 쓰고 나머지는 링크로 연결합니다.
- 결정은 배경과 함께 번호를 붙여 기록하고 문서에 반영됐는지까지 확인합니다.
- 승인은 PR 병합으로 남기고 다른 팀에는 그 시점의 문서를 고정해 전달합니다.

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

## 기술 스택

Python, YAML, Markdown, TypeScript 코드 분석, LLM 추출, pytest, GitHub Actions
