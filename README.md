<h1 align="center">Go2와 SO-101의 평지 보행 실험</h1>
<p align="center"><strong>Unitree Go2 · Reversed SO-101 · PPO</strong></p>

SO-101을 장착한 Go2가 걷다가 멈출 수 있도록 평지 보행 정책에 정지 훈련을 추가했습니다. 전진과 정지 명령을 각각 500스텝 동안 유지하면서 몸체의 이동 거리와 다리 움직임을 기록했습니다.

![Model 7000에서 정지 40%, 보행 60%로 4,000회 추가 학습한 Model A 10999의 정지 평가 결과](docs/figures/overview.svg)

[보행과 정지 비교 영상](#보행-및-정지-영상) · [Model 7000 원본](#model-7000의-평지-보행) · [Model A 10999 원본](#model-a-10999의-정지-실패)

## 보행 정책과 정지 성능

**Model 7000**을 기준으로 정지 40%, 보행 60%의 비율로 4,000회 더 학습한 모델이 **Model A 10999**입니다. 이 모델은 전진 명령에서 1.164 m 이동했습니다. 학습 환경에서 속도 명령을 `[0, 0, 0]`으로 고정한 시험에서도 다리가 떨리고 X축으로 0.72 m 이동해 정지 평가에 실패했습니다. 별도 시뮬레이션에서 측정한 X축 변위는 −0.259 m였습니다.

| 비교 항목 | [Model 7000](docs/checkpoints/model-7000.md) | [Model A 10999](docs/checkpoints/model-a-10999-failed.md) |
|---|---|---|
| 학습 시작점 | 처음부터 평지 보행 학습 | Model 7000에서 재개 |
| 학습 구성 | 보행 전용 | 정지와 보행 혼합 |
| 보행 결과 | 전진·후진·좌우 이동 확인 | 전진 가능, 다른 방향 명령 간 간섭 관측 |
| 정지 시험 | 보행 기준 모델 | 다리 떨림과 위치 변화 |
| 용도 | 후속 실험의 기준 | 실패 원인 비교 |

추가 학습에서는 전진 속도 추적 보상을 1.5에서 5.0으로 높이고 전진 명령 중 후진하면 −5.0의 페널티를 적용했습니다.

## 보행 및 정지 영상

[![Model 7000의 평지 보행과 Model A 10999의 정지 중 다리 떨림](docs/media/go2-walking-and-stop.webp)](https://www.youtube.com/watch?v=e-ggLn_MawE)

**[YouTube에서 보기 · 36초](https://www.youtube.com/watch?v=e-ggLn_MawE)** · [정지 실패 장면 · 0:22](https://www.youtube.com/watch?v=e-ggLn_MawE&t=22s) · [MP4 내려받기](https://github.com/yr99032536-hue/go2-so101-locomotion-rl/raw/refs/heads/main/docs/media/go2-walking-and-stop.mp4)

0:00부터는 Model 7000의 방향 전환, 0:22부터는 Model A 10999의 정지 시험입니다. 정지 명령을 유지하는 동안 발이 바닥 격자선을 따라 움직입니다.

### Model 7000의 평지 보행

수동 명령으로 전진, 후진, 좌우 이동을 차례로 확인했습니다.

https://github.com/user-attachments/assets/c7619067-d4f5-4e39-b905-7e8a42913bc9

### Model A 10999의 정지 실패

[원본 WebM](docs/assets/model-a-10999-standing-jitter.webm)

https://github.com/user-attachments/assets/b73831ca-4d64-4d4d-b075-c02437d0d937

## 체크포인트 기록

학습 조건과 평가 영상, 모델 파일의 SHA-256을 기록했습니다. [두 체크포인트의 상세 비교와 파일 지문](docs/checkpoints/model-7000-and-model-a-10999.md)에서 원본 모델을 구분할 수 있습니다.
