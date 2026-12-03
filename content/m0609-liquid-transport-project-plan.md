---
title: "M0609 액체 운반·슬로싱 억제 프로젝트 기획 — 기간, 팀 구성, 준비물, 필요 지식"
category: Control
content_mode: original_qa
published: 2026-12-03
summary: "M0609로 액체 트레이를 운반하며 슬로싱을 줄이는 프로젝트를 수준별 기간(2~4주 ~ 6~12개월+), 12주 로드맵, 4인 역할 분담과 인터페이스 중심 협업, 준비물·추가 예산, 학습 분야, 비교 실험·KPI 설계까지 기획안으로 정리합니다(기간·예산은 답변의 추정)."
card_label: "M0609 · 프로젝트 기획"
tags: [M0609, ROS 2, 슬로싱, 프로젝트 기획, KPI]
keywords: "두산 doosan m0609 액체 운반 슬로싱 억제 프로젝트 기획 기간 로드맵 팀 구성 역할 분담 협업 인터페이스 준비물 예산 필요 지식 기구학 동역학 궤적 계획 s-curve input shaping 실험 설계 kpi ros2 humble dsr_controller2 realsense imu"
source_note: "ChatGPT 대화 공유 링크(2026-12-03 사용자 제공)의 5번째 문답에서 질문·답변 원문을 추출했습니다."
---

> [!PROMPT]
> 이런 프로젝트 평균기간은 보통 얼마쯤 잡지? 팀 구성 및 협업 단위, 준비물 및 필요지식 정리한번 해줘

> [!NOTE]
> ChatGPT 대화 공유 링크에서 가져온 원문입니다. 질문의 "이런 프로젝트"는 같은 대화 앞 문답 [트레이 수평 유지와 액체 슬로싱](m0609-tray-leveling-sloshing.html)에서 다룬 M0609 액체 트레이 운반입니다. 문장·표는 바꾸지 않았습니다. 1절 수준별 기간 카드, 3절 인터페이스 흐름, 4절 예산 카드, 6절 실험 조건 카드는 화면에 보이는 같은 글자를 레이아웃 태그로 다시 배치했습니다. 이 가운데 1절 기간(`2~4주`·`8~12주`·`4~6개월`·`6~12개월+`)과 4절 예산 금액(`약 13~40만 원`)은 원문에서 `#` 제목 줄이었는데, 카드 안 큰 글자로 옮겨 제목에서 뺐습니다(목차에 들어가지 않음). 6절 실험 조건은 원문에서 조건을 하나씩 고르고 "실험 조건 복사" 버튼으로 복사하는 화면 위젯이라, 고르는 기능과 복사 버튼은 옮기지 못하고 선택지를 배지로 나열했습니다. 2절 주차별 막대는 재구성 그림입니다(본문의 경고 표시 참고). 흐름 화살표는 원문 아이콘(ChatGPT 자체 아이콘 arrow-down)과 이름이 같은 lucide 아이콘이라 모양이 다를 수 있습니다. 문장 끝의 출처 표시(원문은 출처 이름 칩)는 같은 출처 이름과 주소를 링크로 옮겼습니다. 7절 카드 옆의 외부 이미지 3개(이미지 검색 결과)는 재사용 권한을 확인하지 못해 옮기지 않았습니다.

# M0609 기반 액체 운반 및 슬로싱 억제 프로젝트 기획안

협동로봇 제어 · 동역학 · ROS2 · 기구 설계 · 실험 검증

현재 논의한 프로젝트는 단순한 Pick &amp; Place보다 한 단계 높은 **동적 하중 대응 및 액체 운반 안정화 시스템**에 해당합니다.

M0609를 이미 보유하고 있고, ROS2 기반 로봇 제어 경험이 있는 팀이라는 전제라면 **3\~4인 팀, 8\~12주**를 가장 현실적인 1차 목표로 추천합니다. 단, 고속 운반과 능동 슬로싱 억제까지 구현하려면 기간이 더 필요합니다.

## 1\. 프로젝트 수준별 예상 개발 기간

<grid columns={2} gap={2}>
  <box border radius="lg" padding={3} gap={1}>
    <caption>Level 1 · 기본 구현</caption>
    <text size="xl" weight="semibold">2~4주</text>
    <caption>TCP 수평 유지 + 저속 트레이 운반</caption>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <caption>Level 2 · 실험형 프로젝트</caption>
    <text size="xl" weight="semibold">8~12주</text>
    <caption>궤적 최적화 + 슬로싱 실험 + 비교 분석</caption>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <caption>Level 3 · 고급 제어 연구</caption>
    <text size="xl" weight="semibold">4~6개월</text>
    <caption>액면 추정 + 능동 기울기 제어 + 적응 제어</caption>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <caption>Level 4 · 현장 적용 수준</caption>
    <text size="xl" weight="semibold">6~12개월+</text>
    <caption>안전성·신뢰성 검증, 다양한 용기·하중 대응</caption>
  </box>
</grid>

위 기간은 공개된 업계 평균 통계가 아니라, 장비 확보 및 기본 개발 환경 준비가 끝난 3\~4인 팀의 예상 공수입니다. Level 4는 실제 적용 환경과 인증 범위에 따라 크게 달라집니다.

프로젝트 목표에 따라 필요한 기술 범위도 달라집니다.

| 구현 기능 | 기본 | 실험형 | 고급 |
|--------|--------|--------|--------|
| M0609 제어 및 TCP 설정 | ✓ | ✓ | ✓ |
| 수평 자세 유지 | ✓ | ✓ | ✓ |
| 페이로드·무게중심 보정 | ✓ | ✓ | ✓ |
| 가속도·저크 제한 | ✓ | ✓ | ✓ |
| 액체 흔들림 데이터 수집 | — | ✓ | ✓ |
| 궤적별 성능 최적화 | — | ✓ | ✓ |
| 카메라 기반 액면 상태 추정 | — | 선택 | ✓ |
| 능동 기울기 보정 | — | 선택 | ✓ |
| 모델 예측 제어(MPC) | — | — | 선택 |

**추천 범위는 Level 2입니다.** 단순히 트레이가 수평으로 이동하는 데서 끝나지 않고, 로봇의 운동 조건에 따른 액체의 흔들림을 정량적으로 측정하고 개선할 수 있기 때문입니다.

---

## 2\. 12주 프로젝트 로드맵

> [!WARNING]
> 아래 막대 그림은 원문의 화면 위젯(주차별 막대)을 같은 공정 이름·주차로 다시 그린 재구성 시각자료입니다.

<box border radius="lg" padding={3} gap={2}>
  <row justify=between>
    <text weight="semibold">주차별 일정</text>
    <caption>12주 기준 · 4개 공정</caption>
  </row>

![12주 로드맵 막대: 환경 구축·기구 제작 1~3주, 자세 제어·기본 운반 3~6주, 슬로싱 관측·궤적 개선 6~10주, 통합 검증·결과 정리 10~12주](../assets/img/m0609-liquid-transport-project-plan/roadmap-12-weeks.svg)

</box>

---

1. **1\~3주\:** 로봇·통신 환경, TCP/툴 설정, 트레이 제작, 위험성 검토
2. **3\~6주\:** 수평 이동, 관절 토크 로깅, 가감속 프로파일, 기본 성능 확보
3. **6\~10주\:** 액체 흔들림 측정, 조건별 실험, 궤적 및 제어 전략 비교
4. **10\~12주\:** 반복 시험, 이상 동작 분석, 재현 가능한 데모와 기술 보고서 작성

초기에 반드시 확보해야 할 중간 결과는 **6주차까지 안전한 저속 액체 운반을 반복 수행하는 것**입니다. 이후 개선 알고리즘이 실패하더라도 기본 시스템과 정량적인 실험 결과는 남게 됩니다.

## 3\. 팀 구성과 협업 단위

권장 인원은 **4명**입니다. 3명으로도 가능하지만 기구 설계, 로봇 제어, 계측, 성능 분석을 병렬로 수행하기가 어려워집니다.

| 담당 | 주요 역할 | 산출물 |
|--------|--------|--------|
| ① 로봇 SW·통합 | ROS2, M0609 통신, FSM, 상태 로깅 | 제어 노드, 통합 시스템 |
| ② 제어 알고리즘 | 궤적 계획, 자코비안, 가속도 제한, 슬로싱 억제 | 경로 생성·최적화 코드 |
| ③ 기구·하드웨어 | 트레이 설계, TCP·CoM, 센서 고정, 배선 | CAD, 도면, 하드웨어 |
| ④ 센싱·시험평가 | 카메라/IMU, 액면 분석, 실험 프로토콜, 성능 비교 | 실험 데이터, 평가 보고서 |

3명 팀이라면 ①과 ②를 일부 통합하고, ④의 영상 분석 범위를 축소하는 편이 좋습니다.

### 협업은 기능별이 아니라 인터페이스 중심으로

다음처럼 각 모듈의 입력과 출력을 합의해두면 병렬 개발하기 쉬워집니다.

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="lg" padding={2} align=center>
    <text weight="semibold">Trajectory Planner</text>
    <caption>목표 위치 · TCP 목표 자세 · 이동 시간</caption>
  </box>
  <row justify=center><icon name="arrow-down" size="sm"/></row>
  <box background="surface-secondary" radius="lg" padding={2} align=center>
    <text weight="semibold">Motion Executor / Doosan Controller</text>
    <caption>검증된 궤적 실행 · 관절 상태 반환</caption>
  </box>
  <row justify=center><icon name="arrow-down" size="sm"/></row>
  <grid columns={2} gap={2}>
    <box border radius="lg" padding={2}>
      <text weight="semibold">Measurement Node</text>
      <caption>IMU · 카메라 · 액면 높이</caption>
    </box>
    <box border radius="lg" padding={2}>
      <text weight="semibold">Robot State Logger</text>
      <caption>Joint / TCP / Torque</caption>
    </box>
  </grid>
  <row justify=center><icon name="arrow-down" size="sm"/></row>
  <box background="surface-secondary" radius="lg" padding={2} align=center>
    <text weight="semibold">Experiment Analyzer</text>
    <caption>조건별 진동 크기 · 이동 시간 · 잔류 출렁임 비교</caption>
  </box>
</box>

초기에는 센서 노드가 직접 로봇에 실시간 명령을 보내는 구조보다, **궤적을 먼저 계산하고 로봇 제어기가 실행하며 측정 결과를 다음 궤적에 반영하는 구조**가 안전하고 구현도 쉽습니다.

두산 공식 ROS2 패키지에는 `dsr_controller2`, `dsr_msgs2`, `dsr_hardware2`, MoveIt2 관련 패키지가 제공됩니다. 기존 Humble 환경을 활용할 수 있습니다. <Link url="https://github.com/DoosanRobotics/doosan-robot2?utm_source=chatgpt.com" title="GitHub"/> · <Link url="https://doosanrobotics.github.io/doosan-robotics-ros-manual/humble/overview/package.html?utm_source=chatgpt.com" title="ROS2 Manual Guide v1.0"/>

다만 로봇 구동 제어 권한을 중복해서 획득하지 않도록 단일 실행 경로를 정해야 합니다.

---

## 4\. 준비물과 예상 추가 비용

M0609와 제어기, 개발 PC가 이미 확보되었다는 전제입니다.

필수 준비물

| 항목 | 용도 | 예상 추가 비용 |
|--------|--------|--------|
| 3D 프린팅 트레이 마운트, 브래킷 | 로봇 플랜지 연결 | 3\~10만 원 |
| 방수 트레이 및 투명 용기 | 액체 운반 실험 | 2\~7만 원 |
| 액체 및 계량 용품 | 반복 실험 및 충전량 관리 | 1\~3만 원 |
| 카메라 고정대 및 실험 마커 | 액면 관측 | 2\~5만 원 |
| 방수 커버·받침·흡수재 | 유출 피해 방지 | 3\~10만 원 |
| 전원·케이블·체결 부품 | 하드웨어 통합 | 2\~5만 원 |

추가 장비로는 이미 보유한 RealSense D435i와 일반 USB 카메라를 활용할 수 있습니다. 액면 관측에서는 측면에서 보는 RGB 영상이 깊이 센서보다 적합할 수도 있습니다.

선택 장비

- 6축 IMU: 독립적인 용기 기울기와 가속도 관측
- 로드셀: 실험 전후 질량 비교 및 유출량 평가
- 고속 카메라: 액면의 빠른 진동 분석
- 추가 6축 F/T 센서: 관절 기반 외력 추정과 독립적인 측정값 비교

<box border radius="lg" padding={3} gap={1}>
  <caption>시제품 추가 예산 · 추정</caption>
  <text size="xl" weight="semibold">약 13~40만 원</text>
  <caption>기존 로봇·PC·카메라 활용, 제작 인건비와 고급 계측장비 제외. 실구매 견적은 미확인.</caption>
</box>

M0609는 공칭 가반하중 6kg, 작업반경 900mm이지만, 허용 하중은 무게중심 위치에 따라 달라집니다. 따라서 트레이와 액체의 총질량뿐 아니라 플랜지로부터 무게중심까지의 거리도 검토해야 합니다. <Link url="https://manual.doosanrobotics.com/en/user-manual/3.2.2/1-m-h-series/basic-specifications?utm_source=chatgpt.com" title="V3-manual"/> · <Link url="https://manual.doosanrobotics.com/en/user-manual/3.6.0/1-m-h-series/robot-specifications?utm_source=chatgpt.com" title="V3-manual"/>

---

## 5\. 프로젝트 수행에 필요한 지식

여기서는 모든 이론을 완벽히 학습한 뒤 개발하는 방식보다, 각 개발 단계에서 필요한 수준까지 학습하는 접근을 권장합니다.

| 분야 | 우선 학습 항목 | 활용 |
|--------|--------|--------|
| 로봇 기구학 | FK, IK, 좌표변환, TCP | 트레이 수평 자세 설정 |
| 로봇 동역학 | 관절 토크, 중력·관성 보상, CoM | 페이로드 및 외력 해석 |
| 제어공학 | PID, Feedforward, 피드백, 필터 | 자세 제어와 오차 처리 |
| 궤적 계획 | 3차·5차 다항식, S-curve, jerk | 급가속·급정지 억제 |
| 유체역학 | 자유표면, 슬로싱 고유진동수, 감쇠 | 액체 흔들림 원인 분석 |
| 계측·신호처리 | 샘플링, 시간 동기화, FFT | 진동 특성 정량화 |
| ROS2·Python | 노드, 메시지, Action, rosbag2 | 시스템 통합·실험 자동화 |
| 실험계획법 | 조건통제, 반복실험, 통계 | 개선 효과 검증 |

우선순위를 꼽으면 **로봇 기구학 → 궤적 계획 → 계측 및 데이터 분석 → 슬로싱 모델** 순서입니다. 처음부터 Navier–Stokes 방정식이나 고급 CFD 해석을 구현할 필요는 없습니다.

특히 기존 연구에서는 진자 모델과 Input Shaping을 이용해 액체 출렁임을 억제하는 접근이 제안되었고, 산업용 로봇 실험을 통한 검증 사례도 있습니다. <Link url="https://onlinelibrary.wiley.com/doi/10.1155/2015/279460?utm_source=chatgpt.com" title="Wiley Online Library"/> · <Link url="https://www.sciencedirect.com/science/article/pii/S0022460X24003055?utm_source=chatgpt.com" title="ScienceDirect"/>

## 6\. 최종 성능을 어떻게 평가할 것인가?

이 프로젝트는 로봇이 움직이는 영상만으로는 성능을 평가하기 어렵습니다. **기존 제어 방식 대비 얼마나 흔들림을 감소시켰는지**를 수치로 보여주는 것이 핵심입니다.

### 비교 실험 설계

다음 세 가지 방법을 동일한 이동 거리와 액체 충전량으로 비교할 것을 추천합니다.

- **Baseline A\:** 일정한 TCP 수평 자세 + 일반적인 가감속 궤적
- **Method B\:** 수평 유지 + 가속도·저크 제한 궤적
- **Method C\:** Method B에 슬로싱 억제 알고리즘 추가

<box border radius="lg" padding={3} gap={2}>
  <text weight="semibold">실험 조건 설계 예시</text>
  <caption>액체 충전율</caption>
  <row gap={2}><badge>30%</badge><badge>50%</badge><badge>70%</badge></row>
  <caption>이동 조건</caption>
  <row gap={2}><badge>저속 · 완만한 가감속</badge><badge>중속 · 일반적인 가감속</badge><badge>고속 · 큰 가감속</badge></row>
  <caption>이동 경로</caption>
  <row gap={2}><badge>직선</badge><badge>방향 전환</badge><badge>곡선</badge></row>
  <caption>선택한 조건으로 실험 시나리오를 구성할 수 있습니다. 고속 조건은 저속 검증 및 위험성 평가 이후에만 진행해야 합니다.</caption>
</box>

### 핵심 성능지표(KPI)

| 지표 | 측정 방법 | 목표 예시 |
|--------|--------|--------|
| 최대 액면 편차 | 카메라 기반 높이 추적 | Baseline 대비 30% 감소 |
| 잔류 진동 시간 | 정지 후 액면 진폭 관측 | Baseline 대비 30% 단축 |
| 유출량 | 전후 질량 측정 | 정해진 시험 조건에서 0g |
| 이송 시간 | 시작\~종료 타임스탬프 | Baseline 대비 증가 최소화 |
| TCP 자세 오차 | 로봇 자세 데이터 | 목표 대비 2° 이내 |
| 반복 재현성 | 조건별 반복 시험 | 평균·표준편차 보고 |

수치들은 확정된 산업 기준이 아니라 **개발팀이 처음 설정할 수 있는 가설적 목표**입니다. 특히 2° 허용치는 내용물의 유출 안전성을 보증하지 않습니다.

처음에는 각 조건당 최소 5회 반복 측정하고, 개선 효과가 관측되면 반복 횟수를 늘려 신뢰구간을 산출하는 방식을 권장합니다.

---

## 7\. 개발 범위별 추천 판단



**졸업작품·부트캠프형 (4\~6주)**

트레이 수평 유지와 가속도 프로파일 비교까지만 구현합니다. 로봇 제어, TCP 좌표계, 페이로드 모델, 정량 실험 경험을 확보하는 것이 핵심입니다.

---



**포트폴리오·실무형 (8\~12주)**

Input Shaping과 5차 다항식 또는 S-curve 기반 궤적을 비교하고, ROS2에서 데이터를 수집해 개선율을 검증합니다. 가장 추천하는 범위입니다.

---



**연구·논문형 (4\~6개월 이상)**

액면 상태 추정, 용기 기울기 보정, 모델 기반 제어와 MPC 등을 비교합니다. 일반적인 ROS2 패키지 개발을 넘어 제어이론 검증과 실시간 구현이 중요합니다.

### 참고할 만한 선행 연구 및 구현 자료

- <Link url="https://onlinelibrary.wiley.com/doi/10.1155/2015/279460?utm_source=chatgpt.com" title="Integrated Trajectory Planning and Sloshing Suppression (2015)"/> — 로봇 궤적 최적화와 Input Shaping 결합
- <Link url="https://www.sciencedirect.com/science/article/pii/S0022460X24003055?utm_source=chatgpt.com" title="Efficient Feedforward Sloshing Suppression Strategy (2024)"/> — 빠른 액체 운반을 위한 모델 기반 피드포워드 억제
- <Link url="https://github.com/DoosanRobotics/doosan-robot2?utm_source=chatgpt.com" title="Doosan Robotics ROS2 공식 저장소"/> — M0609 Humble 통합 및 예제

## 최종 추천

현재 목표가 **M0609를 활용한 실무형 로보틱스 역량 강화와 포트폴리오 확보**라면 다음 구성으로 시작하는 것이 가장 효율적입니다.

**프로젝트명\:** *ROS2 기반 협동로봇의 액체 운반 안정화를 위한 궤적 계획 및 슬로싱 억제 시스템*

**팀\:** 3\~4명 / **기간\:** 10주 내외 / **핵심 기술\:** ROS2 Humble, M0609, Python, 로봇 기구학·동역학, 궤적 최적화, 영상 기반 계측.

이 프로젝트의 성과는 단순히 물이 쏟아지지 않았다는 시연이 아니라, **동일한 이송 조건에서 기존 방법보다 진동과 잔류 흔들림을 얼마나 줄였는지 재현 가능한 데이터로 입증하는 것**입니다. 이 과정에서 제어 알고리즘 개발뿐 아니라 기계 설계, 계측, 시스템 통합, 실험 검증 역량을 함께 보여줄 수 있습니다.

---

확신도: 검증됨(같은 턴 도구 출력으로 확인) — M0609 사양·ROS2 개발 환경·관련 선행 연구 / 추론 — 예상 기간·팀 구성·예산·권장 개발 범위
내가 채워넣은 가정: M0609와 개발 PC 및 기본 카메라 보유, 3\~4인 팀, 주당 15\~25시간 참여
확인 요청: 없음
