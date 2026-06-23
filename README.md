# 안녕하세요, 김환희입니다 👋

> **교사이자 풀스택 개발자** — 현장에서 만난 문제를 직접 서비스로 만듭니다.

중학교 교사로 일하면서 풀스택 개발을 병행하고 있습니다.
아이디어 기획부터 백엔드·프론트엔드 구현, AWS/GCP 배포, CI/CD까지 프로젝트 전체 라이프사이클을 직접 다룹니다.
**실제 사용자가 쓰는 서비스**를 만드는 데 관심이 많습니다. (JOYHILL은 청년부 200여 명이 운영 중)

---

## 🛠 기술 스택

| 구분 | 기술 |
|------|------|
| **Backend** | Java · Spring Boot · Spring Security · JPA / Python · FastAPI · SQLAlchemy |
| **Frontend** | React · Next.js · TypeScript · Tailwind CSS |
| **DB / AI** | PostgreSQL · pgvector(RAG) · Redis / sentence-transformers · LM Studio(Qwen2.5) |
| **Infra** | AWS EC2 · GCP Cloud Run · Docker · GitHub Actions(CI/CD) · MQTT |
| **기타** | SQLD · ESP32(IoT) · PWA |

---

## 🚀 Projects

### 🩺 CAPD — 복막투석 AI 기록 검토 시스템
복막투석(CAPD) 환자의 일일 기록을 검토하고, **KDIGO 가이드라인 기반 규칙 탐지 + RAG**로 환자별 맞춤 후속 질문을 생성하는 의료 지원 시스템.
- **Stack:** FastAPI · PostgreSQL + pgvector · sentence-transformers · LM Studio(Qwen2.5-3B) · Docker
- **특징:** 규칙 기반 1차 탐지 → 부족 시 RAG로 KDIGO 문서 검색 → LLM 질문 생성. GCP(Cloud Run + Gemini) 전환 설계 완료.
- 🔗 [Backend](https://github.com/KimDimension/backend) · [Frontend](https://github.com/KimDimension/frontend) · [AI](https://github.com/KimDimension/ai)

### ⛪ JOYHILL — 청년부 주보 서비스 `운영 중 · 약 200명`
교회 청년부의 출석·통계·공지·기도·설교를 관리하는 모바일 우선 PWA. 마을/팸/사역팀 조직 구조와 역할 기반 권한을 갖춘 실서비스.
- **Stack:** Java 21 · Spring Boot 4 · Spring Security · JWT · React(Vite) · PostgreSQL · GitHub Actions
- **특징:** 역할 기반 권한(member~admin), 출석률 통계, 보안 하드닝(CORS·rate limiting·refresh token 해싱), PWA.
- 🔗 [Live](https://joyhill.kro.kr) · [Backend](https://github.com/JOYHILLjubo/JOYHILL_BE) · [Frontend](https://github.com/JOYHILLjubo/JOYHILL_FE)

### 📍 FireSpot — 핫플 발견 서비스 `팀 프로젝트`
상승률 랭킹·검증 핫플·n번째 발견자 배지로 새로운 장소를 발견하는 위치 기반 서비스. *(기획/프론트엔드 리드 담당)*
- **Stack:** Next.js · Spring Boot · PostgreSQL · Redis · Docker · Kakao Maps · 소셜 로그인(Kakao/Google)
- **특징:** 카카오 지도 연동, PC 반응형 레이아웃, Docker Compose 배포.
- 🔗 [Live Demo](https://firespot.kro.kr) *(팀 프로젝트로 코드는 비공개)*

### 🦆 maru — IoT 스마트홈 웹 컨트롤러
ESP32와 AWS EC2 MQTT 브로커를 연동해, 인터넷만 있으면 어디서든 집 안 기기를 제어하는 풀스택 IoT 프로젝트.
- **Stack:** Next.js · TypeScript · MQTT over WebSocket · Aedes · AWS EC2 · ESP32(Arduino)
- **특징:** 웹 UI → WebSocket → MQTT 브로커 → ESP32 GPIO 실시간 제어, 양방향 상태 피드백.
- 🔗 [Repository](https://github.com/hwanhee123/maru-web)

### 📖 QTPot — 교회 QT 출석 트래커
큐티(QT) 인증과 출석을 기록하고 푸시 알림으로 독려하는 앱.
- **Stack:** Spring Boot · React · MySQL · Firebase FCM · AWS EC2 · GitHub Actions
- 🔗 [Backend](https://github.com/hwanhee123/QTPot-BE) · [Frontend](https://github.com/hwanhee123/QTPot-FE)

---

## 📫 Contact

- ✉️ Email: lhm2387@skuniv.ac.kr
<!-- 필요하면 블로그/링크드인 등 추가 -->
