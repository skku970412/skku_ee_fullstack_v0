# YOLO-Charge v0 · 충전 예약과 차량 인증

사용자 예약, 번호판 인식, Firebase 신호, Arduino 구동을 하나의 시연 흐름으로 연결합니다. 각 구성 요소를 따로 확인할 수 있어 처음 연동하는 장치의 문제를 좁히기 좋습니다.

[통합 보고서](report-totalsystem/total-system-report.md) · [카메라 워커](camera-capture/main.py) · [Mega 제어 코드](mega_code/mega_code.ino)

## 1. 테스트 범위 정하기

| 확인할 기능 | 필요한 구성 |
| --- | --- |
| 예약과 취소 | FastAPI, SQLite, 사용자·관리자 웹 |
| 차량과 예약의 일치 여부 | 위 구성과 테스트용 차량 번호·촬영 시각 |
| 촬영부터 번호 인식까지 | 카메라, 워커, 인식 서비스 |
| 승인 후 장치 제어 | 시리얼 포트, [Arduino 스케치](total_system/total_system.ino), 센서와 구동 장치 |

디스플레이를 추가한 구현은 [v1 저장소](https://github.com/skku970412/skku_ee_fullstack_v1)에 있습니다.

## 2. 웹에서 테스트 예약 만들기

Python, Node.js, npm을 준비하고 저장소 루트에서 실행합니다. [설치 스크립트](setup.sh)가 Python 가상환경과 웹 의존성을 준비합니다. 데모 데이터는 별도 SQLite 파일에 저장합니다.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 접속 주소는 각 Vite 서버가 출력한 값을 사용하세요. 관리자 설정과 허용 주소는 [환경 설정](backend/app/config.py)에서 확인합니다.

| 구성 요소 | 확인 방법 |
| --- | --- |
| [FastAPI 서버](backend/app/main.py) | `http://localhost:8000/health`가 `ok`를 반환하는지 확인합니다. |
| [사용자 화면](user-front/) | 테스트 차량으로 빈 시간대를 예약합니다. |
| [관리자 화면](admin-front/) | 같은 세션, 차량, 시간대의 예약이 나타나는지 확인합니다. |

웹에서만 요청이 실패하면 `VITE_API_BASE`가 서버 주소를 가리키는지, 실제 Vite 포트가 `CORS_ORIGINS`에 들어 있는지 확인하세요.

## 3. 카메라 없이 승인 조건 검증하기

[매칭 API](backend/app/routers/reservations.py)의 입력은 [차량 번호와 시각](backend/app/schemas.py)입니다. 이미지 인식 단계를 생략하면 예약 로직을 독립적으로 검사할 수 있습니다.

아래 예시의 `plate`와 `timestamp`를 테스트 예약의 차량 번호와 시간으로 바꾸세요. 시각에 포함된 `+09:00`은 한국 시간임을 나타냅니다.

```sh
curl -H 'Content-Type: application/json' -d '{"plate":"12가3456","timestamp":"2026-06-01T14:15:00+09:00"}' http://localhost:8000/api/plates/match
```

[예약 조회 코드](backend/app/crud.py)는 차량 번호가 같고 `시작 시각 ≤ 촬영 시각 < 종료 시각`인 예약을 찾습니다. 예를 들어 같은 날 14:00부터 14:30까지 테스트 차량 한 대만 예약했다면 다음과 같이 판정합니다.

| 요청 | 예상 응답 | 이유 |
| --- | --- | --- |
| 같은 차량, 14:00 | `match=true` | 시작 시각을 포함합니다. |
| 같은 차량, 14:30 | `match=false` | 예약이 끝나는 시각입니다. |
| 다른 차량, 14:15 | `match=false` | 시간은 맞지만 차량 번호가 다릅니다. |

HTTP 200은 요청이 처리됐다는 뜻입니다. 차량 승인 여부는 응답의 `match`에서 확인합니다. [매칭 검증 기록](docs/plate-match-verification.md)에는 일치, 시간 불일치, 번호 불일치 사례가 있습니다.

## 4. 촬영과 보드 연동

[번호판 인식 라우터](backend/app/routers/plates.py)에 사용할 방식을 먼저 정합니다.

| 방식 | 서버 설정 | 데이터 흐름 |
| --- | --- | --- |
| GPT API | `PLATE_SERVICE_MODE=gptapi`, `OPENAI_API_KEY` | 이미지가 설정한 모델로 전송됩니다. `PLATE_OPENAI_MODEL`로 모델을 지정합니다. |
| 별도 HTTP 서비스 | `PLATE_SERVICE_MODE=http`, `PLATE_SERVICE_URL` | 업로드한 이미지를 [외부 인식 서비스](docs/plate-service.md)에 전달합니다. |

카메라 워커가 이미지를 보내는 주소와 예약 서버가 추론을 위임하는 주소를 구분하세요. 예를 들어 워커는 `http://localhost:8000/api/license-plates`를 호출하고, HTTP 모드의 서버는 `http://127.0.0.1:8001/v1/recognize`를 호출합니다. 예약 서버가 자기 자신을 다시 호출하지 않도록 서버의 `PLATE_SERVICE_URL`을 확인합니다.

[워커](camera-capture/README.md)는 Firebase 신호를 받아 프레임을 캡처합니다. `--list-cameras`로 장치를 확인하고 `--skip-firebase`로 신호 대기 단계만 생략할 수 있습니다. 촬영 및 전송 권한이 있는 테스트 이미지를 사용하고 인증 키와 서비스 계정 파일은 저장소 밖에 보관합니다.

[배터리 API](backend/app/routers/battery.py)의 `GET /api/battery/now`에서 `percent`, `voltage`, `timestamp`를 확인합니다. 값이 바뀌지 않으면 먼저 시각이 갱신되는지 확인한 뒤 `BATTERY_DATABASE_URL`, `BATTERY_DATABASE_PATH`, `BATTERY_DATABASE_AUTH`를 점검합니다.
