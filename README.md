<div align="center">

![header](https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,100:2563EB&height=150&section=header&text=JIHO%20%7C%20AI%20System%20Developer&fontSize=30&fontColor=ffffff&desc=Python%20%7C%20LLM%20Applications%20%7C%20Backend%20Systems&descAlignY=72&descSize=15)

### 백엔드 경험을 바탕으로 AI를 실제 업무에 연결합니다

Java·Spring 기반의 백엔드 개발 경험을 바탕으로,<br/>
LLM을 활용한 서비스와 업무 자동화를 만들어갑니다.

<a href="https://vanilalatte.tistory.com/">
  <img src="https://img.shields.io/badge/Tistory-000000?style=for-the-badge&logo=tistory&logoColor=white" alt="Tistory"/>
</a>
<a href="https://jh-second-brain.pages.dev/">
  <img src="https://img.shields.io/badge/Second_Brain-8B5CF6?style=for-the-badge&logo=readme&logoColor=white" alt="Second Brain"/>
</a>
<a href="mailto:jiho4890@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

</div>

<br/>

## `GET /api/v1/profile`

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "name": "Jiho",
  "role": "AI System Developer",
  "focus": [
    "LLM Applications",
    "Workflow Automation",
    "Backend Systems"
  ],
  "motto": "Move fast, verify deeply, learn faster."
}
```

<br/>

## `GET /api/v1/skills`

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude API"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logoColor=white" alt="AWS"/>
</p>

```json
{
  "language": ["Python", "Java"],
  "ai_integration": ["Claude API", "Spring AI"],
  "backend": [
    "Spring Boot", "JPA", "Spring Security",
    "REST API", "WebSocket"
  ],
  "database": ["MySQL", "PostgreSQL", "Redis"],
  "infrastructure": [
    "AWS EC2", "Docker", "Nginx",
    "Terraform", "Ansible"
  ],
  "testing": ["JUnit 5", "k6"],
  "monitoring": ["Micrometer"],
  "tools": ["Git", "GitHub"]
}
```

### Currently Learning

`LangChain` `LangGraph` `AI Agents` `RAG`

에이전트의 작업 흐름 설계와 검색 기반 응답을 학습하고 있습니다.

<br/>

## `GET /api/v1/projects`

```http
HTTP/1.1 200 OK
Content-Type: text/markdown
```

### 01. 실시간 발표 질문 답변 시스템

Claude API를 활용해 실제 발표 현장의 질문 대응을 지원한 시스템

- 일반 답변과 상세 답변의 처리 분리
- 화면 수집과 API 요청 처리를 분리해 병렬 처리
- 실제 발표 현장 적용 및 유상 유지보수 경험

`Python` `Claude API` `Multithreading` `Queue`

[Demo Video](https://youtu.be/tEbBtzBeTYI) | Source Code: Private

---

### 02. 알밤메이트 | 보드게임 모임 매칭 서비스

4인 팀 프로젝트 / 팀장

- Transactional Outbox 기반 알림 처리 설계
- 부하 테스트를 통한 메시지 브로커 도입 필요성 검증
- 인증, 사용자 관리 및 모니터링 환경 구축

`Java` `Spring Boot` `PostgreSQL` `Redis` `WebSocket` `AWS` `k6`

[GitHub Repository](https://github.com/bamsongi-club/albam-mate)

---

### 03. SmartCloset | 날씨 기반 옷차림 추천 서비스

개인 옷장과 날씨 데이터를 활용한 개인 프로젝트

- AI를 활용한 사진 기반 옷 등록 보조
- 규칙 기반 옷차림 추천 로직
- 외부 날씨 API 연동 및 장애 대응

`Java` `Spring Boot` `Spring AI` `MySQL` `Docker Compose`

[GitHub Repository](https://github.com/vanilalatte03/smart-closet)

---

### 04. EC2 Payment System | 결제 시스템

주문부터 결제, 포인트, 환불까지 구현한 팀 프로젝트

- 결제 확정 API와 웹훅 간 동시성 제어
- 비관적 락을 활용한 결제 멱등성 처리
- Outbox 기반 환불 실패 재처리

`Java` `Spring Boot` `MySQL` `JPA` `PortOne API` `AWS`

[GitHub Repository](https://github.com/vanilalatte03/ec2-payment-system)

<br/>

## `GET /api/v1/contributions`

```http
HTTP/1.1 200 OK
Content-Type: image/svg+xml
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vanilalatte03/vanilalatte03/output/github-contribution-grid-snake-dark.svg?v=3"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vanilalatte03/vanilalatte03/output/github-contribution-grid-snake.svg?v=3"/>
  <img alt="GitHub contribution activity" src="https://raw.githubusercontent.com/vanilalatte03/vanilalatte03/output/github-contribution-grid-snake.svg?v=3"/>
</picture>
