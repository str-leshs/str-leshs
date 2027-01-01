<p align="center">
  <img src="./assets/banner.svg" alt="Eunseo Lee, Backend Developer" width="100%">
</p>

<p align="center">
  <a href="mailto:0805eslee@gmail.com"><img src="https://img.shields.io/badge/GMAIL-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Gmail"></a>
  <a href="https://discord.com/users/947437366933602304"><img src="https://img.shields.io/badge/DISCORD-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Discord"></a>
  <a href="https://www.linkedin.com/in/eunseo-lee-7b5360407/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPkxpbmtlZEluPC90aXRsZT48cGF0aCBkPSJNMjAuNDQ3IDIwLjQ1MmgtMy41NTR2LTUuNTY5YzAtMS4zMjgtLjAyNy0zLjAzNy0xLjg1Mi0zLjAzNy0xLjg1MyAwLTIuMTM2IDEuNDQ1LTIuMTM2IDIuOTM5djUuNjY3SDkuMzUxVjloMy40MTR2MS41NjFoLjA0NmMuNDc3LS45IDEuNjM3LTEuODUgMy4zNy0xLjg1IDMuNjAxIDAgNC4yNjcgMi4zNyA0LjI2NyA1LjQ1NXY2LjI4NnpNNS4zMzcgNy40MzNjLTEuMTQ0IDAtMi4wNjMtLjkyNi0yLjA2My0yLjA2NSAwLTEuMTM4LjkyLTIuMDYzIDIuMDYzLTIuMDYzIDEuMTQgMCAyLjA2NC45MjUgMi4wNjQgMi4wNjMgMCAxLjEzOS0uOTI1IDIuMDY1LTIuMDY0IDIuMDY1em0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHYxMS40NTJ6TTIyLjIyNSAwSDEuNzcxQy43OTIgMCAwIC43NzQgMCAxLjcyOXYyMC41NDJDMCAyMy4yMjcuNzkyIDI0IDEuNzcxIDI0aDIwLjQ1MUMyMy4yIDI0IDI0IDIzLjIyNyAyNCAyMi4yNzFWMS43MjlDMjQgLjc3NCAyMy4yIDAgMjIuMjIyIDBoLjAwM3oiLz48L3N2Zz4%3D" alt="LinkedIn"></a>
</p>

**아이디어를 기능으로 풀고, 배포와 문서까지 챙기는 백엔드 개발자 이은서입니다.**

기능을 만들 때 요청이 반복되거나 실패했을 때 남는 상태까지 살핍니다.<br>
서로 다르게 이해한 부분을 문서로 맞추고, 결정한 이유를 기록합니다.<br>
낯선 기술은 구현 이유를 묻고 직접 실행하며 익힙니다.

## Projects

<table>
<tr>
<td width="50%" valign="top">

### MOA

**2025 카카오트랙** · 2026.01 – 2026.02<br>
`Java` `Spring Boot` `PostgreSQL` `Docker` `AWS EC2`

AI 작업 기록을 프로젝트별로 모으고 요약하는 서비스<br>
PM, 백엔드 · AI 추천과 요약 API, CI/CD 담당

- LLM 호출이 실패하면 규칙 기반 추천으로 대체하고, 같은 요약의 중복 요청은 차단
- GitHub Actions로 빌드부터 EC2 배포까지 자동화

[저장소 →](https://github.com/Synergy-kakaotrack/moa-be)

</td>
<td width="50%" valign="top">

### Thinkeep

**구잇톤 해커톤** · 2025.06 – 2025.07<br>
`Java` `Spring Boot` `JPA` `MySQL` `OpenAI API`

지난 일기로 회상 퀴즈를 만들어 주는 서비스<br>
백엔드 · 퀴즈와 뱃지 기능, GPT 연동 담당

- GPT 응답을 검사하고 보정해 풀 수 없는 퀴즈 방지
- 건너뛰기 제한과 재시도 순서를 서버에서 관리

[저장소 →](https://github.com/moonjun1/thinkeep_BE)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### AI-DreDaline

**🏆 한국사물인터넷학회 우수상** · 2025.11 – 2025.12<br>
`Java` `Spring Boot` `PostGIS` `Flask`

도형을 실제 도로 위 러닝 경로로 바꾸는 실험<br>
PM, 백엔드 · 경로 API 담당, 알고리즘 설계 참여

- 경로 생성 서버(Flask)와 Spring Boot 백엔드 연동
- 경로의 안내 지점별로 음성 파일 연결

[저장소 →](https://github.com/AI-DreDaline/AI-DreDaline_BE)

</td>
<td width="50%" valign="top">

### PICASSO

**AI-DreDaline 후속 앱** · 2026.07 시작<br>
`Python` `PostgreSQL` `GitHub Actions` `AWS RDS`

실험을 앱으로 옮겨 TestFlight에 올린 1차 빌드<br>
PM, 데이터 수집과 적재, RDS 운영 담당

- OSM 적재를 변경분만 동기화하도록 바꿔, 131분 후 실패하던 작업을 샌드박스에서 약 19분에 완료
- 편의점 수집 누락을 찾아 1,138건에서 52,679건으로 보완

</td>
</tr>
</table>

## Experience

- **AI Agent Challenge** @ Naver CONNECT × 서울대학교 `Jul 2026`
  - AI 에이전트로 프로젝트를 끌고 가는 방식을 여러 가지로 시도하고, 각자 알게 된 것을 공유하는 프로그램
- **백엔드 운영진** @ 멋쟁이사자처럼 대학 JNU 14기 `Feb 2026 – Dec 2026`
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

**Backend**<br>
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

**Database**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**DevOps**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Collaboration**<br>
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)

## Write

[![Tistory](https://img.shields.io/badge/TISTORY-000000?style=for-the-badge&logo=tistory&logoColor=white)](https://eungtori.tistory.com/)

## Education

- **제주대학교 컴퓨터공학과** `Mar 2022 – Feb 2027`
