<div align="center">

![header](https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,100:007396&height=140&section=header&text=JIHO%20%7C%20Backend%20Developer&fontSize=35&fontColor=ffffff&desc=Java%20%7C%20Spring%20Boot%20%7C%20REST%20API&descAlignY=72&descSize=15)

### 문제의 원인을 찾고 직접 검증하는 개발자

<a href="https://vanilalatte.tistory.com/">
  <img src="https://img.shields.io/badge/Tistory-000000?style=for-the-badge&logo=tistory&logoColor=white"/>
</a>
<a href="https://jh-second-brain.pages.dev/">
  <img src="https://img.shields.io/badge/Second_Brain-8B5CF6?style=for-the-badge&logo=readme&logoColor=white"/>
</a>
<a href="mailto:jiho4890@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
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
  "role": "Backend Developer",
  "interests": [
    "Backend Architecture",
    "Data Consistency",
    "Performance Optimization"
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
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logoColor=white"/>
</p>

```json
{
  "language": ["Java", "Python"],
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

<br/>

## `GET /api/v1/projects`

```http
HTTP/1.1 200 OK
Content-Type: text/markdown
```

### 01. 알밤메이트 | 보드게임 모임 매칭 서비스

4인 팀 프로젝트 / 팀장

- Transactional Outbox 기반 알림 처리 설계
- 부하 테스트를 통한 메시지 브로커 도입 필요성 검증
- 인증, 사용자 관리 및 모니터링 환경 구축

`Java` `Spring Boot` `PostgreSQL` `Redis` `WebSocket` `AWS` `k6`

[GitHub Repository](https://github.com/bamsongi-club/albam-mate)

---

### 02. 실시간 발표 질문 답변 시스템

실제 발표 현장의 질문 대응을 지원하기 위해 개발한 시스템

- 일반 답변과 상세 답변의 처리 분리
- 화면 수집과 API 요청 처리 분리
- 실제 발표 현장 적용 및 유상 유지보수 경험

`Python` `Claude API` `Multithreading` `Queue`

[Demo Video](https://youtu.be/tEbBtzBeTYI) | Source Code: Private

---

### 03. EC2 Payment System | 결제 시스템

주문부터 결제, 포인트, 환불까지 구현한 팀 프로젝트

- 결제 확정 API와 웹훅 간 동시성 제어
- 비관적 락을 활용한 결제 멱등성 처리
- Outbox 기반 환불 실패 재처리

`Java` `Spring Boot` `MySQL` `JPA` `PortOne API` `AWS`

[GitHub Repository](https://github.com/vanilalatte03/ec2-payment-system)

---

### 04. SmartCloset | 날씨 기반 옷차림 추천 서비스

개인 옷장과 날씨 데이터를 활용한 개인 프로젝트

- 규칙 기반 옷차림 추천 로직
- 외부 날씨 API 연동 및 장애 대응
- AI를 활용한 사진 기반 옷 등록 보조

`Java` `Spring Boot` `Spring AI` `MySQL` `Docker Compose`

[GitHub Repository](https://github.com/vanilalatte03/smart-closet)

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
