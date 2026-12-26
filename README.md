# AI 시스템 엔지니어링 — 실습 노트북

『AI 시스템 엔지니어링』(신영학 지음)의 Colab 실습 노트북과 모델 파일입니다. 책은 집필 중이며, 노트북은 장이 완성될 때마다 추가됩니다.

아래 링크를 누르면 Colab에서 바로 열립니다. 처음 열면 [파일] → [Drive에 사본 저장]을 먼저 하세요.

| 노트북 | Colab | GPU |
|---|---|---|
| 1장 실습: 모델을 시스템으로 만들기 | [ch01_first_ai_system.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch01_first_ai_system.ipynb) | 권장 |
| 2장 실습: 데이터 준비 | [ch02_data_preparation.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch02_data_preparation.ipynb) | 권장 |
| 3장 실습: 이미지 분류 모델의 학습과 파인튜닝 | [ch03_training_finetuning.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch03_training_finetuning.ipynb) | 필요 |
| 4장 실습: 모델 평가와 설명 가능한 AI | [ch04_evaluation_xai.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch04_evaluation_xai.ipynb) | 없어도 됨 |

- `여기에 쓰세요` 표시가 있는 칸만 고쳐서 실행하면 됩니다.
- 실습과 연습 문제의 답은 이 저장소에 없습니다.

## 모델 파일

토마토 잎 사진을 정상, 겹무늬병, 잎마름역병으로 구별하는 모델입니다. 가로세로 224픽셀 컬러 사진(값 0~255)을 받습니다.

| 파일 | 학습 방법 |
|---|---|
| `models/tomato_v1.keras` | MobileNetV2의 분류 층 5에포크(학습률 0.001), 뒤쪽 층까지 5에포크(0.0001), 시드 42 |
| `models/tomato_v2.keras` | v1과 같은 방법에, 배경을 무작위 색으로 바꾼 사진을 학습용에 더함 |

- 수업용 모델입니다. 단색 배경의 잎 사진으로만 학습했으므로 실제 진단에는 쓸 수 없습니다.
- 학습에 쓴 사진은 PlantVillage(D. P. Hughes, M. Salathé, [arXiv:1511.08060](https://arxiv.org/abs/1511.08060), CC BY-SA 3.0)입니다. 모델 파일도 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.ko)을 따릅니다.
