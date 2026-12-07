# 늘봄 (NuelBom)

**AI가 혼자 사는 어르신께 매일 안부 전화를 걸고, 보호자에게는 평소와 달라진 점을 알려 주는 서비스입니다.**

팀 공명 · [소개 페이지](https://poro832.github.io/Neulbom/) · [시연 영상](https://youtu.be/PaxMyy-Oqsw)

<a href="https://youtu.be/PaxMyy-Oqsw"><img src="https://img.youtube.com/vi/PaxMyy-Oqsw/maxresdefault.jpg" alt="늘봄 시연 영상 (YouTube, 3분 23초)" width="640"></a>

## 맡은 부분

팀 프로젝트입니다. 앱(Flutter) 화면을 뺀 나머지를 혼자 만들었습니다.

- 서버 (FastAPI): API, 전화·음성 처리, 점수 분석, AI 채팅
- 데이터베이스: PostgreSQL 스키마와 마이그레이션
- 배포: 서버 설치 스크립트 (Caddy, systemd)
- 서버 테스트

## 어떻게 동작하나요

1. 정해 둔 시각에 늘봄이 어르신 번호로 전화를 겁니다. 어르신은 앱 없이 전화만 받으면 됩니다.
2. 안부, 식사, 약 복용을 이야기합니다.
3. 통화가 끝나면 어르신 본인의 평소 통화와 비교해 점수를 냅니다.
4. 보호자 앱에서 점수, 통화 요약, 건강·기분 언급을 확인합니다.

```mermaid
flowchart LR
    S[스케줄러] --> T[ClawOps 전화망]
    T <--> E[어르신 전화]
    T <--> B[FastAPI 서버]
    B <--> AI["음성 인식 · 대화 생성 · 음성 합성<br/>CLOVA Speech · CLOVA Studio · Prosody"]
    B --> D[("PostgreSQL · S3")]
    B <--> A["Flutter 앱<br/>어르신 · 보호자"]
    B --> P[FCM 푸시]
    P --> A
```

## 주요 기능

| 어르신 | 보호자 |
|---|---|
| 매일 안부 전화 | 일간·상세 리포트와 통화 기록 |
| 앱 AI 채팅 | 어르신 여러 명 관리, 가족 함께 보기 |
| 긴급 연락(119, 가족), 글자 크기 조절 | 통화 시각 설정, 전화 요청, 푸시 알림 |

## 점수는 이렇게 계산합니다

0~100점의 **"평소와 다른 정도"** 입니다. 30점 미만 정상, 30점 이상 주의, 60점 이상 경고입니다.

| 지표 | 배점 |
|---|---|
| 말수 감소 | 35 |
| 대답 지연 | 25 |
| 부정적 표현 (통화 후 전사를 켠 경우) | 20 |
| 최근 예약 통화 미응답 | 20 |

같은 입력이면 같은 점수가 나오며, 점수 계산에 LLM은 쓰지 않습니다.

> **의학적 진단이 아닙니다.** 가중치와 기준값은 임상 검증을 거치지 않은 프로토타입 값입니다.

## 개인정보와 동의

- 어르신이 가입하고 동의한 뒤, 보호자가 연결 코드를 입력해야 전화가 시작됩니다.
- 대화 원문은 어르신이 공유에 동의한 경우에만 보호자에게 보입니다.
- 녹음은 30일이 지나면 삭제합니다.

## 폴더 구조

| 폴더 | 내용 |
|---|---|
| `app/` | 서버 (Python, FastAPI): API, 전화·음성 처리, 점수 분석, AI 채팅 |
| `client/` | 앱 (Flutter, Android) |
| `db/` | PostgreSQL 스키마와 마이그레이션 |
| `deploy/` | 서버 설치 스크립트 (Caddy, systemd) |
| `site/` | 소개 페이지 |
| `tests/` | 서버 테스트 |
| `docs/` | 설계 문서와 구현 계획 |

## 실행 방법

### 서버 (Python 3.11 이상)

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install . pytest
cp .env.example .env
uvicorn app.main:app --env-file .env
```

키를 하나도 넣지 않아도 서버는 뜹니다. 이때 전화는 실제로 걸리지 않고, 데이터는 서버를 끄면 사라집니다. 필요한 값은 [`.env.example`](.env.example)에 설명되어 있습니다. 앱 AI 채팅은 `LLM_GATEWAY_API_KEY`, `LLM_GATEWAY_BASE_URL`을 추가로 넣어야 켜집니다.

데이터를 남기려면 PostgreSQL에 스키마를 올리고 `DATABASE_URL`을 설정합니다.

```bash
psql "$DATABASE_URL" -f db/schema.sql
```

### 앱 (Flutter, Android)

```bash
cd client
cp lib/firebase_options.example.dart lib/firebase_options.dart   # Firebase 값 입력
flutter pub get
flutter run --dart-define=API_BASE_URL=<서버 주소>
```

`API_BASE_URL`을 생략하면 팀 운영 서버에 접속하므로, 개발할 때는 꼭 지정하세요.

### 테스트

```bash
pytest                 # 서버
cd client && flutter test   # 앱
```
