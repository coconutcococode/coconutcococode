## 안녕하세요, 백찬열입니다 👋

Spring Boot 백엔드를 중심으로 AWS 배포와 CI/CD까지 직접 다루고, Next.js 프론트엔드도 함께 만들며 풀스택 개발자를 목표로 하고 있습니다.

- 한성대학교 컴퓨터공학부 3학년
- UMC 10기 Spring Boot 트랙, 데모데이 FIT-BACK 시연
- 포트폴리오: [Notion](https://ultra-snap-b0d.notion.site/382edbbf759880c89d80f22a1970bb07)

## Tech Stack

| 분야 | 기술 |
|---|---|
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA, MySQL, Flyway |
| Frontend | JavaScript, React, Next.js, Tailwind CSS |
| Infra | AWS(EC2, RDS, S3, CloudFront, ECR, SSM), Docker, Nginx, GitHub Actions |
| 그 외 | Kotlin(Android), Python, k6 |

## Projects

### FIT-BACK · AI 패션 듀프 매칭 서비스 (UMC 10기 데모데이)
백엔드 개발과 AWS 배포, CI/CD 구축을 맡았습니다. · [FIT-BACK/backend](https://github.com/FIT-BACK/backend)

- GitHub Actions → ECR → SSM으로 EC2에 배포하고, 헬스체크가 실패하면 직전 버전으로 자동 롤백
- 추천 상품을 묶음 조회로 바꿔 응답 시간 4.97초 → 0.55초 (로컬 k6 측정)
- 부하 테스트로 DB 커넥션 교착을 찾아 수정: 동시 사용자 50명 기준 실패율 86% → 0%, 91.8 RPS · [측정 코드와 결과](https://github.com/coconutcococode/FITBACK_backend/tree/perf/hydrate-benchmark/perf)

### (주)현성사 회사 홈페이지 · Next.js 프론트엔드
[배포 사이트](https://hss-flame.vercel.app) (저장소는 비공개)

- 권한별 화면(공개·회원·파트너·관리자) 구성
- 단위·컴포넌트 테스트 212개, E2E 테스트 126개
- 폰트 서브셋으로 페이지당 폰트 용량 2,009KB → 432KB, axe 검사 기반 접근성 개선

### AnimalGuard · 유해동물 탐지·퇴치 시스템 (제13회 전국 ICT융합 AI 공모전)
백엔드와 시스템 연동을 맡았습니다. · [CB-ICT-contest](https://github.com/seongsoon1818/CB-ICT-contest)

- Spring Boot 백엔드에서 위험도를 판단해 MQTT로 라즈베리파이 장치 제어
- FastAPI AI 서버에 YOLO 모델 연결, 장치 없이 전체 흐름을 검증하는 Mock E2E 구성

### 그 외
- [F1 레이싱/타이핑 게임](https://github.com/coconutcococode/F1_Mini_Game_Public): Java Swing, GitHub Actions 빌드·릴리스 자동화
- [CRUD 게시판](https://github.com/coconutcococode/hobby-board): Spring Boot + Next.js, 프론트엔드 담당
