<!-- GitHub Profile README | boostcode001/boostcode001 -->
<a id="top"></a>

<div align="center">

<img src="assets/header.svg" width="100%" alt="이동윤 Dongyoon Lee · Full-Stack Developer"/>

<sub>React · FastAPI · Django DRF · Celery/Redis · Docker</sub>

</div>

<br/>

<div align="center">

<a href="#-about"><img src="https://img.shields.io/badge/About-0E7490?style=for-the-badge" alt="About"/></a>
<a href="#-projects"><img src="https://img.shields.io/badge/Projects-0F766E?style=for-the-badge" alt="Projects"/></a>
<a href="#-tech-stack"><img src="https://img.shields.io/badge/Tech_Stack-0E7490?style=for-the-badge" alt="Tech Stack"/></a>
<a href="#-contact"><img src="https://img.shields.io/badge/Contact-0F766E?style=for-the-badge" alt="Contact"/></a>

</div>

<br/>

## 👋 About

> **[ 한 줄 슬로건 자리 — 직접 작성 예정 ]**

<table>
<tr>
<td width="33%" valign="top">

**🧩 화면부터 DB까지**

브라우저 → API → 작업 큐 → 워커 → DB로 이어지는 요청 흐름을 프로젝트마다 직접 연결했습니다.

</td>
<td width="33%" valign="top">

**🐳 한 번에 실행되는 구성**

Docker Compose로 서비스 5~6개를 묶어, 명령 한 줄로 전체가 뜨도록 만들었습니다.

</td>
<td width="33%" valign="top">

**📝 그림과 표로 남기기**

아키텍처 그림, 흐름표, ERD, 테스트 결과를 README에 정리해 다른 사람이 따라올 수 있게 합니다.

</td>
</tr>
</table>

<br/>

## 📊 At a Glance

<img src="assets/impact.svg" width="100%" alt="FastAPI API 15개 · Docker 컨테이너 6개 · 기능 테스트 10/10 통과 · Baseline Test mAP50 0.919"/>

<sub>※ 각 수치는 아래 프로젝트 저장소의 코드와 문서에서 확인한 값입니다. mAP50은 팀 프로젝트에서 본인이 학습한 초기(Baseline) 모델 기준입니다.</sub>

<br/>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

## 🚀 Projects

<sub>카드를 누르면 저장소로 이동합니다.</sub>

<a href="https://github.com/boostcode001/TnT"><img src="assets/project-01-tnt.svg" width="100%" alt="01 TnT: 영상 → 썸네일 후보 순위 추천 · 유튜브 제목 생성 웹 서비스"/></a>

<table>
<tr><td width="96" nowrap><b>문제</b></td><td>팀원이 만든 ML 엔진을 실제 웹 서비스로 연결해야 했습니다 — 영상 업로드, 오래 걸리는 분석의 비동기 처리, 결과 저장 · 조회, 로그인까지.</td></tr>
<tr><td width="96" nowrap><b>기간</b></td><td>[확인 필요] ~ 2026.06 (캡스톤 발표)</td></tr>
<tr><td width="96" nowrap><b>팀</b></td><td>4인 · <b>ML 엔진을 뺀 전 파트</b> 담당</td></tr>
<tr><td width="96" nowrap><b>백엔드</b></td><td>FastAPI API <b>15개</b> (인증 5 · 분석 5 · 프로젝트 CRUD 4 · 제목 생성 1), JWT 로그인</td></tr>
<tr><td width="96" nowrap><b>비동기</b></td><td>Celery + Redis로 분석 작업 처리 · 워커와 ML 엔진을 잇는 <code>tasks.py</code> 연결 계층</td></tr>
<tr><td width="96" nowrap><b>프론트</b></td><td>React 19 · Zustand · Tailwind로 랜딩 · 대시보드 · 결과 · 설정 · 도움말 화면, 다크 모드</td></tr>
<tr><td width="96" nowrap><b>인프라</b></td><td>Docker Compose <b>6개 컨테이너</b> (FastAPI · Celery · MongoDB · Redis · 프론트 빌드 · Nginx)</td></tr>
<tr><td width="96" nowrap><b>기술</b></td><td><code>React</code> <code>Vite</code> <code>FastAPI</code> <code>Celery</code> <code>Redis</code> <code>MongoDB</code> <code>Docker</code> <code>Nginx</code></td></tr>
</table>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<a href="https://github.com/boostcode001/subject10_final_project"><img src="assets/project-02-motion.svg" width="100%" alt="02 Vision AI 동작 추론 플랫폼: 운동 영상 속 사람별 동작 판정 웹 서비스"/></a>

<table>
<tr><td width="96" nowrap><b>문제</b></td><td>팀이 학습한 동작 인식 모델을, 사용자가 영상 업로드나 웹캠으로 바로 쓸 수 있는 서비스로 연결해야 했습니다.</td></tr>
<tr><td width="96" nowrap><b>기간</b></td><td>[확인 필요]</td></tr>
<tr><td width="96" nowrap><b>형태</b></td><td>KH 교과10 · <b>개인 버전</b> (모델은 팀이 학습한 Random Forest 사용)</td></tr>
<tr><td width="96" nowrap><b>흐름</b></td><td>영상 업로드 · IP Webcam 입력 → Django DRF → Celery 비동기 분석 → FastAPI AI 서버 → 사람별 결과 저장</td></tr>
<tr><td width="96" nowrap><b>DB</b></td><td>ERD 4테이블 (BCNF 기준, 집계용 <b>의도적 비정규화 2곳</b>)</td></tr>
<tr><td width="96" nowrap><b>결과</b></td><td>기능 테스트 T01~T10 <b>10개 모두 통과</b> · 관리자 대시보드 · Docker 서비스 5개</td></tr>
<tr><td width="96" nowrap><b>기술</b></td><td><code>Django</code> <code>DRF</code> <code>Celery</code> <code>Redis</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Docker</code></td></tr>
</table>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<a href="https://github.com/kimss5328-max/4_Vison"><img src="assets/project-03-kimchi.svg" width="100%" alt="03 조각김치 이물 검출: 라벨링 프로그램 · 데이터 분할 · Baseline 모델 · DRF 초기 구조"/></a>

<table>
<tr><td width="96" nowrap><b>문제</b></td><td>기업이 제공한 조각김치 이미지 900장의 라벨을 검수해 학습 데이터로 만들고, 이물 검출 모델과 서비스까지 이어야 했습니다.</td></tr>
<tr><td width="96" nowrap><b>기간</b></td><td>2026.10 ~ 2026.12</td></tr>
<tr><td width="96" nowrap><b>팀</b></td><td>[확인 필요]인 팀 · 본인 담당 파트만 기재</td></tr>
<tr><td width="96" nowrap><b>라벨링</b></td><td>Tkinter 라벨링 프로그램 모듈 구조 · 검수 단계 (1차 · 2차 · review · final) · manifest 기록 · 통계 화면</td></tr>
<tr><td width="96" nowrap><b>모델</b></td><td>학습 데이터 분할 도구 (600 / 100 / 100 / 100, Split Freeze) · YOLO11n Baseline 학습</td></tr>
<tr><td width="96" nowrap><b>결과</b></td><td>Baseline <b>Val mAP50 0.889 · Frozen Test mAP50 0.919</b> (900장)</td></tr>
<tr><td width="96" nowrap><b>서비스</b></td><td>Django DRF · AI 서버 초기 구조, JWT 로그인, 이미지 목록 페이지네이션 + 테스트 11개</td></tr>
<tr><td width="96" nowrap><b>현재 상태 (팀)</b></td><td>병해 · 갈변 클래스 개선 실험 <b>진행 중</b> — 본인 파트가 아니며 완료 성과로 표기하지 않음 [현황 문구 확인 필요]</td></tr>
<tr><td width="96" nowrap><b>기술</b></td><td><code>Python</code> <code>Tkinter</code> <code>YOLO11</code> <code>Django DRF</code> <code>JWT</code></td></tr>
</table>

<sub>※ 기업 제공 원본 이미지 · 라벨 · 학습 가중치는 NDA에 따라 저장소에서 제외되어 있으며, 수치와 문서만 공개합니다.</sub>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

### 📚 학습 기록

| 저장소 | 내용 |
| :--- | :--- |
| [spring-boot-blog](https://github.com/boostcode001/spring-boot-blog) | Spring Boot · JPA · MySQL 게시글 CRUD REST API + Thymeleaf 화면 (2025-1 수업) |
| [smart03](https://github.com/boostcode001/smart03) | Java 기초 주차별 실습 — 제어문 · 상속 · 제네릭 · 스트림 · 람다 · 컬렉션 (2025-2 수업) |
| [subject11](https://github.com/boostcode001/subject11) | 이미지 증강 · VAE 실습 (KH 교과11) |

<br/>

## 🔄 How I Build

<img src="assets/architecture.svg" width="100%" alt="브라우저 → API 서버 → 작업 큐 → 워커 → AI 추론 → DB"/>

<br/>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>

<br/>

## 🛠 Tech Stack

<div align="center">

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/> <img src="https://img.shields.io/badge/Tailwind_CSS-0E7490?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django"/> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>

</div>

<details>
<summary><b>구현해 본 기술 — 어디서, 어디까지 (펼치기)</b></summary>


| 분야 | 기술 | 해 본 것 |
| :--- | :--- | :--- |
| 🖥️ Frontend | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="16" height="16" alt="React"/> <code>React</code> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" width="16" height="16" alt="Vite"/> <code>Vite</code> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/zustand/zustand-original.svg" width="16" height="16" alt="Zustand"/> <code>Zustand</code> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" width="16" height="16" alt="Tailwind"/> <code>Tailwind</code> | TnT 화면 5종, 로그인 상태 관리, 다크 모드 |
| ⚙️ Backend | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" width="16" height="16" alt="FastAPI"/> <code>FastAPI</code> | TnT API 15개, JWT 인증 |
| ⚙️ Backend | <img src="https://cdn.simpleicons.org/django/44B78B" width="16" height="16" alt="Django DRF"/> <code>Django DRF</code> | 동작 추론 플랫폼 분석 API · 조각김치 서비스 초기 구조, JWT |
| ⏱️ Async | <img src="https://cdn.simpleicons.org/celery/37814A" width="16" height="16" alt="Celery"/> <code>Celery</code> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="16" height="16" alt="Redis"/> <code>Redis</code> | 업로드 즉시 작업 번호를 돌려주고 뒤에서 분석하는 구조 (TnT · 동작 추론 플랫폼) |
| 🗄️ DB | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" width="16" height="16" alt="MongoDB"/> <code>MongoDB</code> &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="16" height="16" alt="PostgreSQL"/> <code>PostgreSQL</code> | TnT 사용자 · 프로젝트 저장 / 동작 추론 플랫폼 ERD 4테이블 |
| 🐳 Infra | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="16" height="16" alt="Docker Compose"/> <code>Docker Compose</code> &nbsp; <img src="https://cdn.simpleicons.org/nginx/009639" width="16" height="16" alt="Nginx"/> <code>Nginx</code> | 컨테이너 6개 (TnT) · 서비스 5개 (동작 추론 플랫폼) 구성 |
| 🤖 Desktop · AI | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="16" height="16" alt="Tkinter"/> <code>Tkinter</code> &nbsp; <img src="https://cdn.simpleicons.org/ultralytics/4C8DFF" width="16" height="16" alt="YOLO11"/> <code>YOLO11</code> | 라벨링 프로그램, Baseline 모델 학습 (조각김치) |

</details>

**배우는 중** &nbsp; <img src="https://img.shields.io/badge/Java-3A3F4B?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/> <img src="https://img.shields.io/badge/Spring_Boot-3A3F4B?style=flat-square&logo=springboot&logoColor=6DB33F" alt="Spring Boot"/> <img src="https://img.shields.io/badge/MySQL-3A3F4B?style=flat-square&logo=mysql&logoColor=4479A1" alt="MySQL"/> &nbsp; <sub>수업 실습으로 게시글 CRUD REST API까지</sub>

<br/>

## 📈 GitHub Stats

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=boostcode001&show_icons=true&theme=github_dark&hide_border=true&bg_color=0B1220" alt="GitHub Stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=boostcode001&layout=compact&theme=github_dark&hide_border=true&bg_color=0B1220" alt="Top Languages"/>
</div>

<br/>

## 🎓 Education · Certificates · Military

| 기간 | 내용 | |
| :--- | :--- | :---: |
| — | **세명대학교 스마트IT** | 🎓 |
| 2026.07 – 2027.02 | **KH정보교육원** 현장 데이터 기반 Vision AI & 산업분야 Vertical AI 융합 전문가 양성 과정 | 🌱 수강 중 |
| 2026 | **정보처리기사** 필기 합격 | ⏳ 실기 결과 대기 |
| 2019.07 | **정보처리기능사** | 📜 |
| 2021.10 – 2023.04 | **육군** 통신병 · 병장 전역 | 🎖️ |

<br/>

## 📬 Contact

<div align="center">

<a href="https://github.com/boostcode001"><img src="https://img.shields.io/badge/GitHub_boostcode001-0E7490?style=for-the-badge&logo=github&logoColor=white" alt="GitHub boostcode001"/></a>
<a href="mailto:9836dong14@gmail.com"><img src="https://img.shields.io/badge/Email_9836dong14@gmail.com-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email 9836dong14@gmail.com"/></a>

</div>

<br/>

<div align="right"><a href="#top"><sub><b>↑ 맨 위로</b></sub></a></div>
