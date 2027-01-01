# 이은서 | Backend Developer

**LLM 연동 API 설계부터 AWS 배포 자동화까지 경험한 신입 백엔드 개발자입니다.**

한 번 막힌 문제를 들고 다닙니다. 풀지 못한 것이 다음에 무엇을 배울지 정해준다고 생각합니다.

## Contact

[![Gmail](https://img.shields.io/badge/GMAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:0805eslee@gmail.com)
[![Discord](https://img.shields.io/badge/DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/947437366933602304)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPkxpbmtlZEluPC90aXRsZT48cGF0aCBkPSJNMjAuNDQ3IDIwLjQ1MmgtMy41NTR2LTUuNTY5YzAtMS4zMjgtLjAyNy0zLjAzNy0xLjg1Mi0zLjAzNy0xLjg1MyAwLTIuMTM2IDEuNDQ1LTIuMTM2IDIuOTM5djUuNjY3SDkuMzUxVjloMy40MTR2MS41NjFoLjA0NmMuNDc3LS45IDEuNjM3LTEuODUgMy4zNy0xLjg1IDMuNjAxIDAgNC4yNjcgMi4zNyA0LjI2NyA1LjQ1NXY2LjI4NnpNNS4zMzcgNy40MzNjLTEuMTQ0IDAtMi4wNjMtLjkyNi0yLjA2My0yLjA2NSAwLTEuMTM4LjkyLTIuMDYzIDIuMDYzLTIuMDYzIDEuMTQgMCAyLjA2NC45MjUgMi4wNjQgMi4wNjMgMCAxLjEzOS0uOTI1IDIuMDY1LTIuMDY0IDIuMDY1em0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHYxMS40NTJ6TTIyLjIyNSAwSDEuNzcxQy43OTIgMCAwIC43NzQgMCAxLjcyOXYyMC41NDJDMCAyMy4yMjcuNzkyIDI0IDEuNzcxIDI0aDIwLjQ1MUMyMy4yIDI0IDI0IDIzLjIyNyAyNCAyMi4yNzFWMS43MjlDMjQgLjc3NCAyMy4yIDAgMjIuMjIyIDBoLjAwM3oiLz48L3N2Zz4%3D)](https://www.linkedin.com/in/eunseo-lee-7b5360407/)

## Projects

### [MOA](https://github.com/Synergy-kakaotrack/moa-be)

여러 AI 에이전트를 쓰며 흩어지는 작업 기록을 프로젝트별로 모으고 요약하는 서비스

- **기간** 2026.01 – 2026.02 · 2025 카카오트랙
- **역할** 4인 팀의 PM, 백엔드 · 스크랩 추천과 AI 요약 API, CI/CD 담당
- **구현**
  - LLM 호출이 실패하면 규칙 기반 추천으로 대체하고, 같은 요약의 중복 갱신 요청은 409로 차단
  - 요약 하나가 실패하면 나머지까지 멈추던 스케줄러 오류를 찾아 개선
  - GitHub Actions로 빌드부터 EC2 배포까지 자동화
- **기술** Java 21, Spring Boot, JPA, PostgreSQL, Gemini, Docker, AWS EC2

### [AI-DreDaline](https://github.com/AI-DreDaline/AI-DreDaline_BE) · 한국사물인터넷학회 우수상

사용자가 원하는 도형을 실제 도로 위의 러닝 경로로 만들어 주는 서비스

- **기간** 2025.11 – 2025.12
- **역할** PM, 백엔드 · 경로 생성과 저장, 음성 안내 API 담당, 경로 생성 알고리즘 설계 참여
- **구현** 경로 생성 알고리즘 서버(Flask)와 Spring Boot 백엔드를 연동하고, 안내 지점별 음성 파일을 연결
- **기술** Java 21, Spring Boot, PostgreSQL, PostGIS

### [MOYA](https://github.com/wang-bang-gang/moya-BE) · 호남IS 해커톤 장려상

내 주변 관광지를 찾고 오디오로 미리 들어보는 관광 서비스

- **기간** 2025.08 · 해커톤
- **역할** 백엔드 · 주변 관광지 조회 API 담당
- **구현** 사용자 위치에서 반경 안의 관광지를 거리순으로 조회하고, 1분 미리듣기를 함께 제공
- **기술** Java, Spring Boot, Flyway, AWS RDS

### [Rhymix](https://github.com/str-leshs/rhymix) · IN-Jeju Challenge 장려상

기분과 날씨에 맞는 음악으로 하루를 기록하는 블로깅 플랫폼

- **기간** 2025.04 – 2025.08
- **역할** 3인 팀 · 회원가입, 오늘의 추천곡, 플레이리스트 담당
- **구현** Spotify API로 곡을 검색해 기록하고, 월별·기분별·날씨별 플레이리스트를 생성
- **기술** Java 17, Spring Boot, Spring Security, MongoDB, Thymeleaf

## Experience

- **AI Agent Challenge** @ Naver CONNECT × 서울대학교 `Jul 2026 – Present`
  - AI 에이전트로 프로젝트를 끌고 가는 방식을 여러 가지로 시도하고, 각자 알게 된 것을 공유하는 프로그램
- **백엔드 운영진** @ 멋쟁이사자처럼 대학 JNU 14기 `Feb 2026 – Present`
  - 백엔드 파트 커리큘럼을 설계하고 Java와 Spring Boot 세션을 8회 진행
- **현장실습** @ 2025 카카오트랙 `Jan 2026 – Feb 2026`
  - 카카오 제주 본사에서 한 달간 현업 멘토링을 받으며 MOA를 개발하고 성과 공유회에서 발표
- **백엔드 파트장** @ 구름톤 유니브 4기 제주대학교 `Mar 2025 – Dec 2025`
  - 백엔드 스터디를 주도해 1학기 동안 8회 진행, 전국 연합 해커톤에서 처음 만난 팀과 개발

## Honors & Awards

- **2025 한국사물인터넷학회 종합 학술대회** 우수상 `2025`
  - 맵매칭 알고리즘을 역이용해 사용자가 그린 도형을 러닝 경로로 변환하는 방식, 학회 학술지 게재
- **2025 호남IS 해커톤** 장려상 `Aug 2025`
  - 관광 서비스 MOYA, 백엔드 개발
- **2025 IN-Jeju Challenge** 장려상 `2025`
  - 음악 블로깅 플랫폼 Rhymix, 캡스톤 디자인 사업단 선정 후 출전

## Tech Stack

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)

## Write

[![Tistory](https://img.shields.io/badge/TISTORY-000000?style=for-the-badge&logo=tistory&logoColor=white)](https://eungtori.tistory.com/)

## Education

- **제주대학교 컴퓨터공학과** `Mar 2022 – Feb 2027`
