<h1 align="center">Go2와 SO-101의 평지 보행 실험</h1>
<p align="center"><strong>Unitree Go2 · Reversed SO-101 · PPO</strong></p>

로봇팔을 얹은 Go2가 잘 걷더라도 정지 명령에 제자리에서 멈출 수 있을까요? 평지 보행 모델에 정지 훈련을 추가한 뒤, 같은 로봇의 이동 성능과 정지 동작을 나눠 비교했습니다.

![Model 7000에서 정지 40%, 보행 60%로 4,000회 추가 학습한 Model A 10999의 정지 평가 결과](docs/figures/overview.svg)

[보행과 정지 비교 영상](#영상을-비교하는-방법) · [Model 7000 원본](#model-7000의-평지-보행) · [Model A 10999 원본](#model-a-10999의-정지-실패)

## 어떤 모델을 기준으로 삼았나

**평지 보행 기준은 Model 7000입니다.** Model A 10999는 전진했지만 속도 명령을 `[0, 0, 0]`으로 두어도 다리가 떨렸고, 500스텝 동안 약 0.72m 뒤로 밀렸습니다. 정지 성능이 기준에 미치지 못해 실패 사례로 분류했습니다.

| 비교 항목 | [Model 7000](docs/checkpoints/model-7000.md) | [Model A 10999](docs/checkpoints/model-a-10999-failed.md) |
|---|---|---|
| 학습 시작점 | 처음부터 평지 보행 학습 | Model 7000에서 재개 |
| 학습 구성 | 보행 전용 | 정지 40%, 보행 60% |
| 보행 결과 | 전진·후진·좌우 이동 확인 | 전진 가능, 다른 방향 명령 간 간섭 관측 |
| 정지 결과 | 혼합 정지 훈련 대상에서 제외 | 다리 떨림과 후방 이동 관측 |
| 용도 | 후속 실험의 기준 | 실패 원인 비교 |

추가 학습에서는 정지 환경의 비율과 보상 설정을 함께 바꿨습니다. 현재 기록만으로는 어느 변경이 떨림을 일으켰는지 분리하기 어렵습니다.

## 영상을 비교하는 방법

[![Model 7000의 평지 보행과 Model A 10999의 정지 중 다리 떨림](docs/media/go2-walking-and-stop.webp)](https://www.youtube.com/watch?v=e-ggLn_MawE)

**[YouTube에서 보기 · 36초](https://www.youtube.com/watch?v=e-ggLn_MawE)** · [정지 실패 장면 · 0:22](https://www.youtube.com/watch?v=e-ggLn_MawE&t=22s) · [MP4 내려받기](https://github.com/yr99032536-hue/go2-so101-locomotion-rl/raw/refs/heads/main/docs/media/go2-walking-and-stop.mp4)

처음 22초는 Model 7000에 방향 명령을 준 장면입니다. 이후에는 Model A 10999에 정지 명령을 줬습니다. 바닥의 격자선을 기준으로 발과 몸체가 계속 움직이는지 확인해 보세요.

### Model 7000의 평지 보행

수동 명령에 따라 이동 방향을 바꾸는 장면을 확인할 수 있습니다.

https://github.com/user-attachments/assets/c7619067-d4f5-4e39-b905-7e8a42913bc9

### Model A 10999의 정지 실패

이동 명령이 없을 때 발이 계속 움직이는지, 몸체가 바닥 기준으로 얼마나 이동하는지 살펴보세요. [원본 WebM](docs/assets/model-a-10999-standing-jitter.webm)도 저장소에 포함되어 있습니다.

https://github.com/user-attachments/assets/b73831ca-4d64-4d4d-b075-c02437d0d937

## 기록 범위

이 저장소에는 학습 조건, 검증 영상, 체크포인트 식별용 SHA-256을 보관합니다. 학습 코드와 가중치 파일은 포함하지 않습니다. [두 체크포인트의 상세 비교와 파일 지문](docs/checkpoints/model-7000-and-model-a-10999.md)에서 원본 모델을 구분할 수 있습니다.
