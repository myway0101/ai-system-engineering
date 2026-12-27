# AI 시스템 엔지니어링 — 실습 노트북

『AI 시스템 엔지니어링』(신영학 지음)의 Colab 실습 노트북과 모델 파일입니다. 책은 집필 중이며, 노트북은 장이 완성될 때마다 추가됩니다.

아래 링크를 누르면 Colab에서 바로 열립니다. 처음 열면 [파일] → [Drive에 사본 저장]을 먼저 하세요.

| 노트북 | Colab | GPU |
|---|---|---|
| 1장 실습: 모델을 시스템으로 만들기 | [ch01_first_ai_system.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch01_first_ai_system.ipynb) | 권장 |
| 2장 실습: 데이터 준비 | [ch02_data_preparation.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch02_data_preparation.ipynb) | 권장 |
| 3장 실습: 이미지 분류 모델의 학습과 파인튜닝 | [ch03_training_finetuning.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch03_training_finetuning.ipynb) | 필요 |
| 4장 실습: 모델 평가와 설명 가능한 AI | [ch04_evaluation_xai.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch04_evaluation_xai.ipynb) | 없어도 됨 |
| 5장 실습: 객체 검출 시스템 | [ch05_object_detection.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch05_object_detection.ipynb) | 없어도 됨 |
| 6장 실습: 웹 데모와 예측 API 만들기 | [ch06_deployment.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch06_deployment.ipynb) | 없어도 됨 |
| 7장 실습: 성능 저하를 알아채고 모델 고치기 | [ch07_model_update.ipynb](https://colab.research.google.com/github/myway0101/ai-system-engineering/blob/main/notebooks/ch07_model_update.ipynb) | 없어도 됨 |

- `여기에 쓰세요` 표시가 있는 칸만 고쳐서 실행하면 됩니다.
- 실습과 연습 문제의 답은 이 저장소에 없습니다.

## 모델 파일

`tomato_v1`, `tomato_v2`는 토마토 잎 사진을 정상, 겹무늬병, 잎마름역병으로 구별하는 모델입니다. 가로세로 224픽셀 컬러 사진(값 0~255)을 받습니다.

| 파일 | 학습 방법 |
|---|---|
| `models/tomato_v1.keras` | MobileNetV2의 분류 층 5에포크(학습률 0.001), 뒤쪽 층까지 5에포크(0.0001), 시드 42 |
| `models/tomato_v2.keras` | v1과 같은 방법에, 배경을 무작위 색으로 바꾼 사진을 학습용에 더함 |

- 수업용 모델입니다. 단색 배경의 잎 사진으로만 학습했으므로 실제 진단에는 쓸 수 없습니다.
- 학습에 쓴 사진은 PlantVillage(D. P. Hughes, M. Salathé, [arXiv:1511.08060](https://arxiv.org/abs/1511.08060), CC BY-SA 3.0)입니다. 이 두 모델 파일도 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.ko)을 따릅니다.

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
