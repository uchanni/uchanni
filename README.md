<a id="top"></a>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:8EC5FC,100:E0C3FC&amp;height=170&amp;section=header&amp;text=Yuchan%20Jung&amp;fontSize=44&amp;fontColor=334155&amp;desc=AI%20Service%20Development&amp;descAlignY=66&amp;descSize=16" alt="Yuchan Jung · AI Service Development" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://img.shields.io/badge/AI%20Services%20%C2%B7%20Backend%20%C2%B7%20Financial%20IT-7961A8?style=flat-square">
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=21&amp;duration=3000&amp;pause=1800&amp;color=BDA9EA&amp;center=true&amp;vCenter=true&amp;width=500&amp;height=44&amp;lines=AI+Service+Development%3BBackend+Engineering%3BFinancial+IT&amp;repeat=true">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=21&amp;duration=3000&amp;pause=1800&amp;color=7961A8&amp;center=true&amp;vCenter=true&amp;width=500&amp;height=44&amp;lines=AI+Service+Development%3BBackend+Engineering%3BFinancial+IT&amp;repeat=true" width="500" alt="AI Service Development · Backend Engineering · Financial IT" />
  </picture>
</p>

<h3 align="center">정유찬 · Yuchan Jung</h3>

<p align="center">
  <b>AI 기능을 서비스에 연결하고, 사용자가 결과를 확인하는 과정까지 구현합니다.</b>
</p>

<p align="center">
  <a href="#projects"><img src="https://img.shields.io/badge/PROJECTS-VIEW-B9DDFC?style=for-the-badge&amp;labelColor=334155" alt="주요 프로젝트 보기" /></a>
  <a href="#awards"><img src="https://img.shields.io/badge/AWARDS-VIEW-D9C7F4?style=for-the-badge&amp;labelColor=334155" alt="수상 내역 보기" /></a>
  <a href="https://github.com/CAPSTONE-skydetect/skydetect-ai"><img src="https://img.shields.io/badge/GITHUB-SKYDETECT-C8D4F0?style=for-the-badge&amp;labelColor=334155" alt="SkyDetect GitHub 저장소 열기" /></a>
</p>

<p align="center"><sub>단국대학교 컴퓨터공학과 · 경영학 부전공 · 학부연구생</sub></p>

<br><br>

## About Me | 소개

단국대학교에서 컴퓨터공학을 전공하고 있는 정유찬입니다. 캡스톤 프로젝트 **SkyDetect**에서 영상 속 작은 비행체를 추적하는 모듈을 만들고, Spring Boot API와 Python 워커, Vue 화면을 연결했습니다. 운영자가 필요한 영상 구간을 열고 대상을 지정한 뒤, 웹에서 분석 결과를 확인할 수 있도록 구현했습니다.

AI 결과가 다음 기능에 어떻게 쓰이는지에 관심이 있습니다. SkyDetect에서는 모델 통합 전후에 같은 궤적을 입력해 판정과 응답 항목을 비교했고, 금융상품 검색 에이전트에서는 질문의 금액과 비교 조건을 코드로 처리해 SQL 조회에 반영했습니다.

<br><br>

<a id="projects"></a>

## Featured Projects | 주요 프로젝트

### SkyDetect · 스카이디텍트

**원거리 영상에서 비행 궤적으로 드론과 새를 구분하는 웹 서비스**  
2026.03 – 11 · 캡스톤디자인 팀 프로젝트

운영자가 영상에서 비행체를 지정하면 프레임마다 위치를 추적하고, 궤적의 움직임을 분석해 드론인지 새인지 판별합니다.

**추적·데이터 규격.** 약 20픽셀 크기의 대상에서 YOLO 검출이 자주 끊겨, 운영자가 첫 프레임에서 대상을 지정한 뒤 KLT로 추적하는 구조로 전환했습니다. 왕복 추적 검증과 카메라 흔들림 보정, 칼만 필터 기반 위치 예측·재탐색을 결합했습니다. Pydantic으로 모듈 간 데이터 규격을 정의하고, 실제 관측 좌표만 후속 분석에 전달하도록 구성했습니다.

**서비스 연동.** Spring Boot에 영상 클립 생성·상태 조회·영상 제공 API를 구현했습니다. Python·FFmpeg 워커가 만든 클립을 Vue 화면에서 열어 대상 지정과 분석으로 이어지도록 연결했습니다.

**모델 통합 검증.** 두 분류 모델의 공통 코드를 통합하고 모델별 실행 환경은 Docker 이미지로 분리했습니다. 기준 궤적 7개로 통합 전후를 비교해 두 모델의 판정과 응답 항목이 유지되는지 확인하고, 확률값에 생긴 미세한 차이는 팀에 공유했습니다.

**추적 실험 결과** · 동일 영상에서 위치를 기록한 프레임 비율 **46% → 98%**. 직접 제작한 정답 좌표와 비교해 추적 정확도를 검증했습니다.  
**팀 성과** · 분류 모델 테스트 균형 정확도 **92.2%** · 단국대학교 2026 캡스톤 페스티벌 **우수상(109팀 중 5위)**

**AI·검증** · `Python` `OpenCV` `FastAPI` `Pydantic` `pytest`<br>
**서비스·실행** · `Java` `Spring Boot` `Vue` `FFmpeg` `Docker`

[![GitHub AI](https://img.shields.io/badge/GitHub-AI-0F766E?style=flat-square&logo=github&logoColor=white&labelColor=181717)](https://github.com/CAPSTONE-skydetect/skydetect-ai)
[![GitHub Backend](https://img.shields.io/badge/GitHub-Backend-EA580C?style=flat-square&logo=github&logoColor=white&labelColor=181717)](https://github.com/CAPSTONE-skydetect/skydetect-backend)
[![GitHub Frontend](https://img.shields.io/badge/GitHub-Frontend-2563EB?style=flat-square&logo=github&logoColor=white&labelColor=181717)](https://github.com/CAPSTONE-skydetect/skydetect-frontend)

<br>

### MindRouter · 마인드라우터

**감정을 별자리로 기록하고 가벼운 리액션을 주고받는 앱**  
2026.03 – 06 · 카카오 테크포임팩트 리빙랩 팀 프로젝트

감정을 글로 표현하기 부담스러운 2030 사용자가 오늘의 감정을 고르면 별자리로 기록하고, 다른 사람의 기록에는 정해진 리액션으로 마음을 전할 수 있습니다.

**사용자 조사·기획.** 익명 커뮤니티 5곳에서 게시글 100여 건과 사용자 행동을 살펴봤습니다. 감정을 표현할 때 느끼는 부담과 응답에 대한 기대를 기준으로 사용자 유형 4가지를 정리했습니다. 조사 결과를 바탕으로 사전 정의된 리액션과 LLM 검수를 거치는 펜팔을 팀과 함께 설계했습니다.

**개발 기여.** Flutter로 감정 선택과 별자리 탐색 화면을 구현하고, 감정 기록에서 리액션과 피드백으로 이어지는 사용 흐름을 기획했습니다.

**팀 성과** · 카카오 테크포임팩트 캠퍼스 **공감인기상**

`Flutter` `Supabase` `PostgreSQL`

<br>

### 금융상품 검색 에이전트

**자연어 질문으로 ETF·채권·펀드를 검색하는 에이전트**  
2026.09 – 10 · 미래에셋증권 AI Festival 출품 팀 프로젝트

“100억 원 이상 모인 국내 채권 ETF 중 수익률이 높은 순으로 보여줘”처럼 질문하면, 조건에 맞는 상품을 찾아 설명서의 근거 문장과 함께 보여줍니다.

**개발 기여.** HyperCLOVA X의 질문 해석과 상품 조회 조건 처리를 분리했습니다. 모델이 상품 유형과 질문 의도를 파악하면, 코드가 질문 원문에서 금액·단위·비교 조건을 추출해 DuckDB의 SQL 조회에 반영합니다. 일부 자료만으로 순위를 계산한 경우에는 답변에 조회 범위를 표시했습니다.

**팀 결과** · 금융상품 **43,030건** 검색 DB 구축 · 국내 ETF **217개** 상품의 보유 내역 연결 · BM25로 상품 설명서에서 근거 문장 검색

`HyperCLOVA X` `DuckDB` `SQL` `BM25`

<br>

### 단국 Launch

**교내 학생 팀을 위한 목표 달성형 크라우드펀딩 서비스**  
2026.09 – 진행 중 · 데이터베이스 설계 팀 프로젝트

단국대학교 학생 팀이 디지털 제품, 공연, 출판물, 교내 행사에 필요한 제작비를 모으는 서비스입니다. 목표 달성 여부에 따라 후원금을 정산하거나 환불하는 흐름을 설계했습니다.

**설계 기여.** 펀딩 마감·환불·정산·리워드 지급을 담당하고 응용프로그램 설계서를 작성했습니다. 거래 원장과 지갑 잔액이 일치하도록 데이터 구조를 설계하고, 중복 환불과 디지털 이용권 중복 발급을 방지하는 규칙을 정리했습니다.

`ERD` `관계형 데이터베이스` `트랜잭션` `멱등성`

<br><br>

<a id="awards"></a>

## Awards | 수상

| 일자 | 수상 | 프로젝트 | 주관 |
| :--- | :--- | :--- | :--- |
| 2026.11.27 | **2026 캡스톤 페스티벌 우수상** · 109팀 중 5위 | SkyDetect | 단국대학교 SW중심대학사업단 |
| 2026.06.05 | **카카오 테크포임팩트 캠퍼스 공감인기상** | MindRouter | 카카오임팩트 |

<br><br>

## More Projects | 그 밖의 프로젝트

### ComfyUI 한글 자연어 입력

**한글 문장을 이미지 생성 프롬프트로 변환하는 기능** · 2024.11 – 12 · 팀 프로젝트

오픈소스 이미지 생성 도구 ComfyUI에서 원하는 장면을 한글로 입력하면 영어 프롬프트로 변환하도록 구성했습니다. 한글 입력에서 핵심 키워드를 추출·저장하는 로직을 구현하고, 변환 방식별 생성 이미지를 비교해 요청한 대상과 장면이 얼마나 잘 반영되는지 확인했습니다.

`ComfyUI` `자연어 처리` `이미지 생성`

<br><br>

## Experience & Activities | 경험·활동

| 기간 | 소속·활동 | 주요 경험 |
| :--- | :--- | :--- |
| 2026.09 – 현재 | **단국대학교 김대원 교수 연구실** | 학부연구생 |
| 2025.09 – 12 | **단국대학교 영화예술연구회** | 회장으로 임원진 업무와 촬영 일정을 조율하고, 단편영화 제작 및 완성작 상영을 운영 |
| 2023.07 – 2024.12 | **단국대학교 경영학과 학술학회 파도** | 기업 연계 아이디어 공모전 기획·운영, 키움증권 ETF 상품 마케팅 제안 공모전 팀 3위 |

<br><br>

## Technical Skills | 기술 스택

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

### Web & App

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

### AI & Data

![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![HyperCLOVA X](https://img.shields.io/badge/HyperCLOVA_X-03C75A?style=flat-square)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

### Development Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)

<br><br>

## Education | 학력

**단국대학교 · 컴퓨터공학과** · 재학  
경영학 부전공

<br><br>

## Training | 교육 이수

**AWS Generative AI Essentials** · 2026.07  
**AWS Agentic AI Foundations** · 2026.07

<br>

<p align="center"><a href="#top">맨 위로 ↑</a></p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:8EC5FC,100:E0C3FC&amp;height=85&amp;section=footer" alt="하늘색과 라벤더 물결 장식" />
