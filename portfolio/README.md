# 김석희 · 개발 포트폴리오

<img src="../assets/profile.jpg" align="right" width="118" alt="김석희 프로필 사진">

**System SW · Embedded · Middleware**

데이터 흐름과 상태를 추적해 시스템의 근본 문제를 해결하는 SW 개발자입니다. 통신 계약과 데이터 관계를 먼저 정의하고, 실패 조건을 재현해 개선 전후를 비교합니다.

**[상세 PDF](portfolio-detail.pdf)** · **[슬라이드 PDF](portfolio-slides.pdf)** · [GitHub 프로필](https://github.com/pogery-foggy) · [기술 블로그](https://pogery.tistory.com/)

**[solved.ac Ruby V · 레이팅 2,717 · 1,738문제 해결](https://solved.ac/u/s2k616)**<br>
삼성 SW 역량테스트 B형 통과 · ACPC 2025 본선 진출 · [알고리즘 풀이 저장소](https://github.com/pogery-foggy/BOJ_study)

---

## vLog · SW 통합 검증 플랫폼

**2026.10–11 · 삼성전자 네트워크사업부 기업연계 · 6인 팀**<br>
**Python · python-pptx · AST**

분산된 검증 일정, 시험, 결함 관리를 통합하고 상품기획서에서 시험 문서 초안을 만드는 플랫폼입니다. 저는 상품기획서 PPT 파서의 설계부터 구현, 검증, 개선까지 단독으로 맡았습니다.

- 병합 셀의 값이 잘못된 항목에 연결되는 문제를 추적해 제목·하위 항목·표의 관계를 AST로 보존했습니다.
- PPT 객체와 서식을 읽어 취소선이나 덮개 도형으로 제외된 정보를 판별했습니다.
- 실패 사례와 기대 결과로 검증 기준 **215개**를 정의하고, AI로 조건을 변형한 입력을 만들어 **2,108회 백테스트**를 수행했습니다.
- 실패 사례 기반 더미 검증셋의 **F1 Error Rate를 19.2%에서 2.7%로** 낮췄습니다.

<img src="../assets/vlog-dashboard.jpg" width="680" alt="vLog 검증 일정과 시험 진행 현황 대시보드">

*팀 검증 대시보드 · 가상 데이터*

## Pintos KAIST · 교육용 운영체제

**2026.01–07 · 개인 프로젝트**<br>
**C · x86-64 · Linux · GDB · Docker**

Alarm Clock, Priority Scheduling과 Donation, Argument Passing, 시스템 콜 진입부를 구현했습니다. 사용자 메모리 접근을 검증해 잘못된 주소가 들어오면 해당 프로세스만 종료하도록 했습니다.

- GDB로 ELF 로딩 실패를 추적했습니다. 호스트 툴체인의 LOAD 세그먼트 배치가 페이지 정렬 후 같은 가상 페이지에 겹쳐 매핑이 거부되는 흐름을 확인했습니다.
- Docker에서 과제와 호환되는 툴체인으로 빌드 환경을 재현해 기존 커널 로더로 사용자 프로그램을 정상 로딩했습니다.
- 라이브러리 소스에서 우선순위 비교 기준을 확인해 세마포어와 조건 변수의 대기열에도 일관되게 적용했습니다.

[Pintos 회고](https://pogery.tistory.com/7) · [KAIST 과제 명세](https://casys-kaist.github.io/pintos-kaist/)

## OpenCV Document Scanner · 영상 문서 스캐너

**2024.09–2025.12 · 졸업작품 · 3인 팀 · PM 및 문서 인식 구현**<br>
**C++ · OpenCV**

핸드헬드 영상에서 문서 페이지를 검출하고 원근을 보정해 정면 이미지로 저장합니다.

- 손 떨림과 조명이 바뀔 때 문서 외곽 검출이 흔들리는 문제를 확인했습니다. Optical Flow로 특징점 이동과 추적 실패를 측정해 안정 구간을 선별했습니다.
- 안정 구간에서 중앙 프레임에 바로 접근해 대표 프레임 선택 연산을 **O(N)에서 O(1)**로 줄였습니다.
- 동일 영상 처리 시간은 **40초대에서 10초대 후반**으로 약 60% 줄었습니다.

<img src="../assets/opencv-scanner.jpg" width="680" alt="촬영한 원본 문서, 검출 격자, 원근을 보정한 정면 이미지">

*원본 촬영 · 격자 분석 · 보정 결과*

## VisionFleet · AGV 장애물 공유 미들웨어

**2026.05–07 · SSAFY 팀 프로젝트 · 미들웨어, 서버, GUI 담당**<br>
**Python · MQTT · PySide6**

다중 물류 AGV가 장애물 정보를 공유하고 차량별 경로를 재계산하는 관제 시스템입니다.

- 한 메시지에 결합돼 있던 차량 상태, 센싱, 장애물 이벤트, 경로 수신 응답을 `status`, `sensing`, `event`, `route_ack` 토픽으로 분리했습니다.
- 장애물 알림을 받으면 해당 간선을 차단하고 재계산한 경로를 차량에 전달했습니다. 차량의 `route_ack`를 확인하고 장애물 해제 시 간선을 복구하도록 구현했습니다.
- PySide6 지도에 차량 위치와 장애물 상태를 표시하는 관제 GUI를 개발했습니다.

<img src="../assets/visionfleet.jpg" width="575" alt="VisionFleet의 소형 AGV 두 대와 색상 노드가 놓인 주행 트랙">

*팀 시연 장비 및 주행 환경*

## 다태워 · 무인 자율주행 택시

**2026.07–08 · SSAFY 5인 팀 · PM, 통신 규약, HW 세팅 담당**<br>
**WebSocket · Jetson Orin Nano · Raspberry Pi 5**

고령자가 문자 링크로 차량을 호출하는 온디맨드 무인택시 프로토타입입니다.

- 호출·배정·이동·정지 시나리오를 기준으로 위치 시스템, 차량, 관제가 공유하는 메시지와 상태를 설계했습니다. 위치 10Hz, 차량 정보 5Hz, 보고 4종, 명령 3종, 운행 상태 5종과 재연결 동작을 정의했습니다.
- Jira 이슈와 Git PR을 연결하고 코드와 명세가 함께 바뀌도록 협업 절차를 운영했습니다. 보드 초기 구성을 담당했고 SD카드 손상 시 OS를 복구했습니다.
- 팀은 **2주 내 백엔드·시뮬레이터·사용자 및 관제 화면**을 통합했고, 자동 테스트 **234개**를 회귀 검증에 활용했습니다.

<img src="../assets/taxi-track.jpg" width="245" alt="차량 시연용 축소 교차로"> <img src="../assets/taxi-vision.jpg" width="435" alt="외부 카메라를 활용한 차량 위치 인식 시연 화면">

*팀 주행 환경 및 위치 인식 시연*

## 학력과 활동

- **광운대학교 소프트웨어학부 학사** · 2020.03–2026.02
- **삼성청년SW·AI아카데미 15기 임베디드 트랙** · 2026.01–현재 · 1학기 925시간 이수
- **알고리즘·CS 스터디 운영** · 복잡도 분석, 코드 리뷰, OS·네트워크·컴퓨터 구조 질의
- **용문고 SW Maestro 알고리즘 멘토링** · 2020–2024년 2·5·7기 참여 · Python·C++ 자료구조 및 알고리즘 강의
- **소원봉사단 코딩 교육 봉사** · 2023.09–2024.12 · 청소년센터와 원자력병원에서 아동·청소년 대상 블록코딩 지도

### 천운 · 국궁 동아리

**활동 기간 2023.03–2026.02**

- 교육부장으로 신입 회원에게 국궁 기본기를 지도했습니다.
- **2023년 제2회 전국 대학생 궁도 근사 대회 단체 2위** · 천운 팀을 이끌고 출전했습니다.
- **전통 활쏘기 대회 개인 1위**

<img src="../assets/cheonun-team.jpg" width="200" alt="전국 대학생 궁도 근사 대회 단체 2위 기념 사진"> <img src="../assets/cheonun-award.jpg" width="150" alt="전통 활쏘기 대회 개인 1위 수상 사진"> <img src="../assets/cheonun-archery.jpg" width="266" alt="국궁장에서 과녁을 향해 활을 쏘는 모습">

[이메일](mailto:s2k616@naver.com) · [GitHub](https://github.com/pogery-foggy) · [기술 블로그](https://pogery.tistory.com/)
