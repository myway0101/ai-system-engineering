# AI 시스템 엔지니어링 — 실습 노트북

『AI 시스템 엔지니어링』(신영학 지음)의 Colab 실습 노트북과 모델 파일입니다. 1~11장의 노트북이 모두 있습니다.

아래 링크를 누르면 Colab에서 바로 열립니다. 처음 열면 [파일] → [Drive에 사본 저장]을 먼저 하세요.

| 노트북 | Colab | GPU |
|---|---|---|
| 1장 실습: 모델을 시스템으로 만들기 | [ch01_first_ai_system.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch01_first_ai_system.ipynb) | 권장 |
| 2장 실습: 데이터 준비 | [ch02_data_preparation.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch02_data_preparation.ipynb) | 없어도 됨 |
| 3장 실습: 이미지 분류 모델의 학습과 파인튜닝 | [ch03_training_finetuning.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch03_training_finetuning.ipynb) | 필요 |
| 4장 실습: 모델 평가와 설명 가능한 AI | [ch04_evaluation_xai.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch04_evaluation_xai.ipynb) | 없어도 됨 |
| 5장 실습: 객체 검출 시스템 | [ch05_object_detection.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch05_object_detection.ipynb) | 없어도 됨 |
| 6장 실습: 웹 데모와 예측 API 만들기 | [ch06_deployment.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch06_deployment.ipynb) | 없어도 됨 |
| 7장 실습: 성능 저하를 알아채고 모델 고치기 | [ch07_model_update.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch07_model_update.ipynb) | 없어도 됨 |
| 8장 실습: 오픈소스 LLM 실행하고 파인튜닝하기 | [ch08_open_llm.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch08_open_llm.ipynb) | 필요 |
| 9장 실습: 농장 문서로 답하는 RAG 시스템 만들기 | [ch09_rag.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch09_rag.ipynb) | 권장 |
| 10장 실습: 도구를 골라 쓰는 토마토 재배 도우미 | [ch10_agent.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch10_agent.ipynb) | 권장 |
| 11장 실습: 재배 도우미를 평가하고 안전하게 운영하기 | [ch11_evaluation_operation.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch11_evaluation_operation.ipynb) | 권장 |

- `여기에 쓰세요` 표시가 있는 칸만 고쳐서 실행하면 됩니다.
- 8~11장은 막히면 셀 바로 아래의 '막히면 열어 보기'를 눌러 힌트를 봅니다.
- 실습과 연습 문제의 풀이는 이 저장소에 없습니다.

## 이용 조건

파일마다 이용 조건이 다릅니다. 아래 각 표에 적은 조건을 따릅니다.

## 모델 파일

`tomato_v1`, `tomato_v2`, `tomato_v3`은 토마토 잎 사진을 정상, 겹무늬병, 잎마름역병으로 구별하는 모델입니다. 가로세로 224픽셀 컬러 사진(값 0~255)을 받습니다.

| 파일 | 학습 방법 |
|---|---|
| `models/tomato_v1.keras` | MobileNetV2의 분류 층 5에포크(학습률 0.001), 뒤쪽 층까지 5에포크(0.0001), 시드 42 |
| `models/tomato_v2.keras` | v1과 같은 방법에, 배경을 무작위 색으로 바꾼 사진을 학습용에 더함 |
| `models/tomato_v3.keras` | 7장 실습의 결과. v1의 분류 층을, 새 농장의 사진을 보탠 학습용으로 다시 학습함. 10장에서 씀 |

- 수업용 모델입니다. 단색 배경의 잎 사진으로만 학습했으므로 실제 진단에는 쓸 수 없습니다.
- 학습에 쓴 사진은 PlantVillage(D. P. Hughes, M. Salathé, [arXiv:1511.08060](https://arxiv.org/abs/1511.08060), CC BY-SA 3.0)입니다. 이 세 모델 파일도 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.ko)을 따릅니다.

### 토마토 열매 검출 모델

| 파일 | 학습 방법 |
|---|---|
| `models/tomato_detect_v1.pt` | YOLO26n, 밭 사진 327장, 480픽셀, 30에포크, 시드 42 |

- 범주는 덜 익음(green), 반쯤 익음(half), 다 익음(ripe)입니다. 수업용 모델이며, 한 지역의 밭 사진으로만 학습했습니다.
- [ultralytics](https://github.com/ultralytics/ultralytics)로 학습했습니다. 이 모델 파일과 5장 노트북은 [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)을 따릅니다.

## 실습용 사진

| 파일 | 내용 | 원본 |
|---|---|---|
| `data/tomato_train.zip` | 밭 사진 327장(학습용) | OpenField-BD-Tomato-Maturity-Detection, U. F. Rahim, M. M. Rahman, 2026, [doi:10.5281/zenodo.20176021](https://doi.org/10.5281/zenodo.20176021) |
| `data/tomato_test.zip` | 밭 사진 277장(검증용 72, 시험용 205), 온실 사진 54장 | 위와 같음. 온실 사진은 AerialYield-T2M, A. Azam 외, 2026, [doi:10.5281/zenodo.22071809](https://doi.org/10.5281/zenodo.22071809) |

- 두 원본 모두 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)이며, 이 축소본도 CC BY 4.0으로 배포합니다.
- 사진의 크기를 줄이고 촬영 위치를 지웠으며, 파일 이름과 라벨 번호를 바꾸고 찍은 때를 기준으로 다시 나눴습니다. 자세한 내용은 압축 파일 안의 README.md에 있습니다.

## 8장의 저장한 결과

`data/ch08_answers.json`은 8장 실습에서 평가용 문의 50개에 모델이 한 답입니다(Colab T4). GPU를 받지 못했을 때 씁니다. 실습 모델 Qwen3.5-4B와 Qwen3.5-2B(Qwen Team, Apache 2.0)는 노트북이 직접 내려받으며 이 저장소에는 없습니다.

## 9장의 농장 문서와 질문

| 파일 | 내용 |
|---|---|
| `data/farm_docs/` | 농장 안내 문서 15개(병 안내 9개, 농장 규칙 6개) |
| `data/ch09_questions.json` | 검색과 답변을 평가할 질문 36개 |
| `data/ch09_answers.json` | GPU를 받지 못했을 때 쓰는 저장한 답 |

- 문서는 수업을 위해 새로 쓴 것입니다. 농장 규칙은 지어낸 것이며 실제 농장과 관계없습니다. 병 안내는 농촌진흥청 등의 자료를 확인해 썼지만 실제 진단이나 방제에는 쓰지 마세요.
- 답변에는 Qwen3.5-4B(Apache 2.0), 임베딩에는 bge-m3(BAAI, MIT)를 씁니다. 노트북이 직접 내려받으며 이 저장소에는 없습니다.

## 10장의 사진과 과제

| 파일 | 내용 |
|---|---|
| `data/ch10_photos/` | 토마토 잎 사진 6장. D. P. Hughes, M. Salathé, PlantVillage, CC BY-SA 3.0 (파일 이름을 바꿈) |
| `data/ch10_tasks.json` | 에이전트를 평가할 과제 12개 |
| `data/ch10_runs.json` | GPU를 받지 못했을 때 쓰는 저장한 실행 기록 |

## 11장의 데이터

| 파일 | 내용 |
|---|---|
| `data/ch11_grades.json` | 9장에서 받은 답 60개와 사람의 채점 |
| `data/ch11_saved.json` | GPU를 받지 못했을 때 쓰는 저장한 결과 |
