# Go2 + Reversed SO101 Locomotion RL

Unitree Go2에 reversed SO101 7DOF 팔을 장착한 구성의 보행 강화학습 기록 저장소입니다.

텔레오퍼레이션 코드와 분리하여 다음 내용을 관리합니다.

- 평지 보행 기준점 `model_7000.pt`
- standing/walking 혼합학습 실패 기준선 `Model A 10999`
- PPO 학습 조건과 보상 설정
- 체크포인트 SHA-256과 검증 결과
- 전진·후진·횡이동·yaw·zero-command 정지 QA 기준

## 체크포인트 문서

- [Model 7000 및 Model A 10999 상세 기록](docs/checkpoints/model-7000-and-model-a-10999.md)

## 체크포인트 상태

| 모델 | 상태 | 용도 |
|---|---|---|
| Model 7000 | 승인 | 평지 보행 배포 및 후속 warm-start 기준점 |
| Model A 10999 | 실패 (`FAILED_STANDING_STABILITY`) | 정지 떨림·드리프트 회귀시험 기준선 |

체크포인트 바이너리는 저장소에 포함하지 않습니다. 문서에 기록된 SHA-256을 모델 식별 기준으로 사용합니다.
