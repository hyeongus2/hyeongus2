# 심현성 | Hyeonseong Sim

KAIST 전기및전자공학부를 졸업했고(2026.08, 전산학부 부전공, 우수 등급 졸업 Cum Laude) 소프트웨어와 AI 응용을 개발합니다. Claude Code·Codex·ChatGPT 같은 AI 코딩 도구로 구현 속도를 높이고, 실행 결과를 근거로 채택 여부를 정합니다.

[hyeongus2@gmail.com](mailto:hyeongus2@gmail.com)

## 대표 프로젝트

| 프로젝트 | 구현과 역할 | 자료 |
|---|---|---|
| Task Vector Prediction | KAIRI 연구인턴(2025.07–10). 학습 초반 미세조정 궤적으로 최종 task vector를 예측하는 연구 방향을 제안하고, ViT·CLIP에서 full fine-tuning·LoRA 실험 파이프라인을 운영(W&B 실행 기록 217건) | [연구 코드](https://github.com/hyeongus2/task-vector-prediction) |
| Research Thread Agent | 논문·모델·코드 탐색 서비스. 4인 팀 maintainer로 외부 학술 API 수집·SQLite 캐시·Claude API 요약·MCP 서버를 Claude Code로 구현하고, 팀원 PR을 병합해 통합. KAIST 오픈소스×AI 해커톤 장려상 | [코드](https://github.com/hyeongus2/research-thread-agent) · [시연](https://drive.google.com/file/d/1TFFgb1VDcJbT204dVoVkLG_PdA8YUoxc/view) · [발표](https://drive.google.com/file/d/1rnlRtRcDcxSq5b78C56JX_pKCyjwn8p3/view) |
| SCPC 2026 AI Challenge · ShotFlow | 삼성전자 SCPC AI 부문 개인전 3등상. 1차는 정답이 있는 개발 데이터와 정답이 공개되지 않은 평가 데이터를 나누고 규칙 묶음 하나씩 제출해 비교, 점수가 떨어진 변경은 되돌림. 2차는 Codex가 만든 Android 앱 ShotFlow를 실기기에서 확인해 7일 안에 제출 | [본선 발표 · Drive](https://drive.google.com/file/d/1Co7qcFOtIZAo4XWs9AalQFEfgqphJTHN/view) |
| Raspberry Pi 음성·TinyML | 교과 실습(파트너와 데이터·코드 공유). 호출어 모델을 학습해 TFLite로 Pi에서 실행하고, 임계값을 0.6에서 0.8로 올려 비슷한 발음 20회 중 오탐을 7회에서 1회로 줄임(대가로 검출은 20회에서 17회). 같은 과목 별도 실습(sine 모델)에서는 INT8 양자화로 크기 48% 감소와 지연 증가를 함께 측정해 '양자화하면 빨라진다'는 가정을 확인 | [코드·실험](https://github.com/hyeongus2/raspberry-pi-audio-ml) |
| 언어 지시 기반 로봇 조작 | 팀 학기 프로젝트(ChatGPT 보조). 음성 지시·영상 인식·작업 계획을 ROS2 주행과 로봇팔 명령으로 잇는 통합 코드를 팀에서 만들었고, 저는 상태·행동 입출력 형식을 정하고 실제 장비에서 디버깅. 한 학기 실습을 통합해 종합 시연 | [코드](https://github.com/hyeongus2/language-guided-robot-manipulation) · [ArUco 실습](https://drive.google.com/file/d/1jFSeSVtTVsvS1iWjP8NCCWp-PvL8udkh/view) · [RL 실습](https://drive.google.com/file/d/1RbyEvCyg_KMFjWTKeGe2Cddf7d9G8XIx/view) |

각 프로젝트에서 생성형 AI가 코드 작성을 크게 도왔습니다. 저는 요구사항 전달, 실행·검증, 채택을 맡았고, 팀 프로젝트에서는 팀원 몫과 제 몫을 구분해 적었습니다.

## 대회·활동

- **현대자동차그룹 Softeer 부트캠프 9기 데이터 엔지니어링(기아):** 선발·입과(교육 2026.12.28~2027.02.26).
- **SK하이닉스 AI 해커톤 2026(개인):** 서류와 1·2차 예선을 거쳐 본선(200명)에 진출했습니다.
- **LOTTE AX CHALLENGE 2026:** 예선을 통과해 본선에 참가했습니다(SW 공급망 보안 점검 AI 에이전트 PoC).
- **제14회 빅콘테스트(AI데이터 분석 분야, 개인):** 시간대 강수와 카드 결제 자료로 비 피해 업종을 진단한 보고서와 코드를 제출했습니다.
- **BioRoute 협업 개발(2인, 2026.09–11):** 음식물류 폐기물 관리 웹서비스의 개발을 맡아 Claude Code로 구현했습니다. 코드는 협업 합의에 따라 공개하지 않습니다.
- **제6회 공군 창의·혁신 아이디어 공모 해커톤 AI 프로그램 부문(2024):** 알고리즘 사전평가와 예선(서울시 하수관 CCTV 이미지 결함 탐지)을 수행했습니다. 학습 데이터의 라벨 오류를 고치고 YOLO 학습 설정을 비교해 예선 14위로 발표했습니다.

## 연구·학업 경험

- **AdaHiP 졸업연구:** 기존 HiP 코드 위에 ChatGPT·Claude 보조로 만든, 엔트로피를 이용한 sparse attention 계산 예산 조절 프로토타입. [코드·논문](https://github.com/hyeongus2/adahip-attention)
- **Unix 셸 · 전자공학을 위한 프로그래밍 구조(EE209), 2019:** 명령 해석, 프로세스 실행, 파이프와 입출력 재지정. [구현 구조](https://github.com/hyeongus2/systems-algorithms-labs/blob/main/docs/c-unix.md)
- **자료구조·알고리즘, 2020:** BST/RBT와 테스트 코드. [구현 내용](https://github.com/hyeongus2/systems-algorithms-labs/blob/main/docs/algorithms.md)
- **ML·데이터 처리:** [회귀·군집·딥러닝·빅데이터 과제](https://github.com/hyeongus2/ml-data-labs) · [과목별 보고서](docs/reports/README.md), [EMRQA 의료 질의응답 실험](https://github.com/hyeongus2/emrqa-experiments).
- **DCASE 이상음 탐지(4인 팀 캡스톤):** CNN14+KNN·Noisy-ArcMix로 pump 데이터 증강 유무를 비교한 실험. [실험 설명·결과 그래프](docs/projects/dcase-pump.md)
- **공학 실험:** [Arduino·회로 측정·MATLAB 압축/채널 부호화](https://github.com/hyeongus2/engineering-labs) · [Arduino 시연](https://drive.google.com/file/d/11UY_fbOLHmjJ5oGViqylE3oVhj3N_lSz/view)

## 수상·발표·연구 참여

- **KAIST 학사과정 우수 등급(CUM LAUDE)** · 2026.08.30. [상장](docs/certificates/KAIST-Cum-Laude-2026.pdf)
- **SCPC 2026 AI Challenge 3등상** · 개인전 · 2026.08.28. [상장](docs/certificates/SCPC2026-third-prize.pdf)
- **KAIST Open Source × AI 해커톤 장려상(Bronze Prize, 5위)** · 4인 팀 코딩잉어단 · 2026.06.04. [수상 증빙](docs/certificates/KAIST-OpenSource-AI-award.pdf)
- **KAIRI MLILAB 연구 인턴** · 2025.07–2025.10. [참여확인서](docs/certificates/KAIRI-internship.pdf)
- **DAVIAN 스터디 발표:** [ML basics and optimization](https://drive.google.com/file/d/1ZTFMTkv5Y76HnsUXza6TCtlMtI51AG7O/view), 2026.01.15 · [Advanced RAG · 22쪽](https://drive.google.com/file/d/17qdYE9e-6-xaxiX4dnr62rwSx77kkR9c/view), 2026.01.27.

## 자격

SQLD(2026.12) · 프로그래밍기능사(2022.07)
