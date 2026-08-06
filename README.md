# Go2 + Reversed SO101 보행 강화학습

Unitree Go2에 reversed SO101 7관절 팔을 장착하고 진행한 **보행 강화학습 전용 기록**입니다.

## 현재 보존 모델

| 모델 | 결과 | 한 줄 설명 |
|---|---|---|
| **Model 7000** | 성공 | 평지에서 전진·후진·좌우 이동이 가능한 기본 보행 모델 |
| **Model A 10999** | **실패** | 전진은 가능하지만 멈췄을 때 다리가 계속 떨리고 뒤로 밀림 |

## 모델별 기록

1. [Model 7000 — 성공한 평지 보행 모델](docs/checkpoints/model-7000.md)
2. [Model A 10999 — 실패한 정지·보행 혼합 모델](docs/checkpoints/model-a-10999-failed.md)
3. [두 모델 비교표](docs/checkpoints/model-7000-and-model-a-10999.md)

## Model 7000 보행 영상

https://github.com/user-attachments/assets/c7619067-d4f5-4e39-b905-7e8a42913bc9
## Model A 10999 실패 영상

https://github.com/user-attachments/assets/b73831ca-4d64-4d4d-b075-c02437d0d937
## 중요한 결론

- 실제 보행에 사용할 기준 모델은 **Model 7000**입니다.
- **Model A 10999는 실패 모델**이며 성공 모델로 배포하지 않습니다.
- Model A 10999는 “어떤 학습 조건에서 정지 떨림이 생겼는지” 비교하기 위한 자료로만 보존합니다.
- 모델 파일은 GitHub에 올리지 않았으며 문서의 SHA-256 값으로 정확한 파일을 구분합니다.