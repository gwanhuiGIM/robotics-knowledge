---
title: "두산 M0609의 힘·토크 센싱 원리 — 관절 토크로 TCP 외력을 추정하는 방법"
category: Control
content_mode: original_qa
published: 2026-12-03
summary: "M0609는 엔드이펙터의 XYZ 힘을 직접 재지 않고 6개 관절 토크 센서 값과 동역학 모델 보상, 자코비안 역연산으로 TCP 6축 힘·모멘트를 추정한다는 원리와 기준 좌표계(BASE·WORLD·TOOL), 오차 요인, DRL 확인 명령을 정리합니다."
card_label: "M0609 · 힘 센싱"
tags: [M0609, 관절 토크, 자코비안, TCP, F/T]
keywords: "두산 doosan m0609 협동로봇 힘 센서 토크 센서 관절 토크 외력 추정 자코비안 jacobian wrench tcp 힘 모멘트 fx fy fz mx my mz get_tool_force get_joint_torque get_external_torque dr_base dr_tool 중력 보상 특이점 singularity"
source_note: "ChatGPT 대화 공유 링크(2026-12-03 사용자 제공)의 1번째 문답에서 질문·답변 원문을 추출했습니다."
---

> [!PROMPT]
> 협동로봇 두산 m0609의 센서값 질문. xyz축 방향 힘 감지를 하는 측정 기준이 엔드이펙터, 모멘트힘 측정 맞나? 어떤 원리로 부착 툴에 작용하는 힘의 xyz방향을 감지하는건지 원리 설명

> [!NOTE]
> ChatGPT 대화 공유 링크에서 가져온 원문입니다. 같은 대화의 후속 질문은 [자세에 따른 외력 추정 차이와 중력 보상 활용](m0609-posture-gravity-compensation.html)에 이어집니다. 문장·표·수식·코드는 바꾸지 않았습니다. 4절 좌표계 개념도는 공유 페이지에 들어 있던 SVG 원본을 파일로 옮겼습니다(어두운 배경에서 보이도록 원본의 `currentColor` 부분 — 바닥 기준선과 BASE·TOOL 글자 — 만 #C9D1D9로 바꿈). 2절 힘·모멘트 카드, 4절 그림 설명 상자, 정리의 흐름 카드는 화면에 보이는 같은 글자를 레이아웃 태그로 다시 배치했습니다. 흐름 화살표는 원문 아이콘(ChatGPT 자체 아이콘 arrow-down)과 이름이 같은 lucide 아이콘이라 모양이 다를 수 있습니다. 문장 끝의 출처 표시(원문은 출처 이름 칩)는 같은 출처 이름과 주소를 링크로 옮겼습니다(칩 하나에 출처가 둘이면 링크 둘). 원문의 외부 이미지 5개(이미지 검색 결과)는 재사용 권한을 확인하지 못해 옮기지 않았습니다.

# 두산 M0609의 힘·토크 센싱 원리

**핵심은 M0609가 엔드이펙터에 가해지는 XYZ 방향의 힘을 직접 측정하는 것이 아니라, 6개 관절에 내장된 토크 센서의 측정값을 바탕으로 TCP에 작용하는 힘과 모멘트를 추정한다는 것입니다.**

사용자가 이해한 방향은 대체로 맞지만, **힘(Force)과 모멘트(Moment), 실제 센서 위치와 측정 기준 좌표계**를 구분해야 합니다.

## 1\. M0609는 어떤 센서를 사용하는가?


두산로보틱스의 공식 제품 설명에 따르면 M0609는 6개 관절 각각에 고성능 토크 센서가 탑재되어 있습니다. <Link url="https://www.doosanrobotics.com/kr/product-solutions/product/m-series/m0609/?utm_source=chatgpt.com" title="Doosan Robotics"/> · <Link url="https://www.doosanrobotics.com/en/product-solutions/product/m-series/m0609/?utm_source=chatgpt.com" title="Doosan Robotics"/>

| 구분 | 실제 의미 |
|--------|--------|
| 센서 위치 | J1\~J6의 6개 관절 |
| 직접 측정하는 물리량 | 관절 축에 작용하는 토크(N·m) |
| 계산으로 얻는 값 | TCP 기준 3축 힘 + 3축 모멘트 |
| 힘 측정 | Fx, Fy, Fz (N) |
| 모멘트 측정 | Mx, My, Mz (N·m) |
| 기준 좌표계 | BASE, WORLD, TOOL 등 |

여기서 TCP(Tool Center Point)는 그리퍼나 작업 도구의 기준점입니다. 일반적으로 그리퍼 손가락 끝의 중심이나 공구 끝점으로 설정합니다.

즉, 로봇이 제공하는 외력 정보는 다음과 같은 6차원 벡터입니다.

\[
\mathbf{W}=
\begin{bmatrix}
F_x\\F_y\\F_z\\M_x\\M_y\\M_z
\end{bmatrix}
\]

이를 **6축 힘·모멘트(6-axis Force/Torque, F/T)** 또는 *Wrench*라고 부릅니다.

주의할 점은, 이 6개 값이 독립적인 힘 센서 6개로부터 직접 측정된 값은 아니라는 것입니다. M0609에서는 관절 토크 정보와 로봇 모델을 통해 계산됩니다. <Link url="https://doosanrobotics.github.io/doosan-robotics-api-manual/GL013304/mode/common/force_compliance/get_tool_force.html?utm_source=chatgpt.com" title="Doosan Robotics API Manual Guide v1.33.4"/> · <Link url="https://doosanrobotics.github.io/doosan-robotics-api-manual/GL013304/definitions/structure/rt_streams/rt_output_data_list.html?utm_source=chatgpt.com" title="Doosan Robotics API Manual Guide v1.33.4"/>

## 2\. 힘과 모멘트의 차이

<grid columns={2} gap={2}>
  <box border radius="lg" padding={3} gap={1}>
    <text weight="semibold">힘(Force)</text>
    <text>물체를 직선 방향으로 밀거나 당기는 힘. 단위 N</text>
  </box>
  <box border radius="lg" padding={3} gap={1}>
    <text weight="semibold">모멘트(Moment)</text>
    <text>물체를 특정 축을 중심으로 회전시키려는 효과. 단위 N·m</text>
  </box>
</grid>

예를 들어 로봇 그리퍼가 수직으로 작업물을 누를 때는 Z 방향 힘인 `Fz`가 발생합니다.

반면 그리퍼 끝에 길게 장착된 공구를 옆으로 밀면, 측면 힘뿐 아니라 관절이나 TCP에 회전시키려는 모멘트가 함께 발생할 수 있습니다.

모멘트는 다음과 같이 계산합니다.

\[
\boxed{\boldsymbol M=\boldsymbol r\times\boldsymbol F}
\]

- \(\boldsymbol r\)\: 모멘트 기준점에서 힘 작용점까지의 위치 벡터
- \(\boldsymbol F\)\: 작용하는 힘
- \(\boldsymbol M\)\: 그 힘이 발생시키는 모멘트

따라서 동일한 힘이라도 작용 위치가 달라지면 발생하는 모멘트가 달라집니다.

---

## 3\. 그럼 관절 토크만으로 XYZ 힘의 방향을 어떻게 알아낼까?

여기에 로봇공학에서 매우 중요한 **자코비안(Jacobian)** 이 등장합니다.

6개 관절에 작용하는 토크와 TCP의 외력 사이에는 다음 관계가 성립합니다.

\[
\boxed{\boldsymbol\tau_{\mathrm{ext}}=J(q)^T\boldsymbol W_{\mathrm{ext}}}
\]

여기서

- \(\boldsymbol\tau_{\mathrm{ext}}\)\: 6개 관절의 외력에 의한 토크
- \(J(q)\)\: 현재 관절 각도에 따라 결정되는 자코비안 행렬
- \(\boldsymbol W_{\mathrm{ext}}\)\: TCP에 작용하는 6축 힘·모멘트

핵심은 같은 방향으로 미는 힘이라도 로봇의 관절 자세에 따라 각 관절에 발생하는 토크가 다르다는 것입니다.

가령 팔을 앞으로 뻗은 상태에서 그리퍼 끝을 아래로 누르면 어깨와 팔꿈치 관절에 상당한 토크가 발생할 수 있습니다. 반대로 팔을 접어 몸 가까이 가져오면 같은 방향, 같은 크기의 힘이라도 토크 분포가 달라집니다.

로봇 제어기는 현재 관절 각도 \(q\)를 알고 있으므로 해당 자세의 자코비안을 계산할 수 있습니다.

그리고 센서 토크에서 중력, 로봇 자체의 동작에 필요한 토크 등을 보상한 뒤, 외력이 만들어낸 토크를 추정합니다.

\[
\boldsymbol\tau_{\mathrm{ext}}
\approx
\boldsymbol\tau_{\mathrm{measured}}
-
\boldsymbol\tau_{\mathrm{model}}
\]

로봇 자세가 적절하고 자코비안이 가역적이라면 다음 관계로 TCP 외력을 계산할 수 있습니다.

\[
\boldsymbol W_{\mathrm{ext}}
=(J^T)^{-1}\boldsymbol\tau_{\mathrm{ext}}
\]

실제 구현에서는 특이점, 노이즈, 모델 오차 등을 고려해 의사역행렬 또는 정규화된 추정 방법을 사용할 수 있습니다.

결론적으로, **XYZ 힘을 각각 측정한 후 합치는 것이 아니라, 관절별 토크의 분포와 로봇의 기구학적 구조를 활용해 어느 방향으로 얼마의 힘이 가해졌는지 역산하는 원리**입니다.

## 4\. XYZ 측정 방향은 엔드이펙터 기준인가?

**반드시 엔드이펙터 기준인 것은 아닙니다.** 선택한 기준 좌표계에 따라 XYZ 방향이 달라집니다.

<box border radius="lg" padding={3} gap={2}>

![BASE 좌표계와 TOOL 좌표계의 X·Y·Z 축 비교 개념도](../assets/img/m0609-joint-torque-force-sensing/base-vs-tool-frame.svg)

  <caption>개념도: BASE 좌표계는 로봇 베이스에 고정되고, TOOL 좌표계는 툴의 자세에 따라 회전합니다. 화살표 방향은 실제 M0609의 축 배치를 나타내는 것이 아닙니다.</caption>
</box>

두산 공식 API인 `get_tool_force(ref)`는 `DR_BASE`, `DR_WORLD`, `DR_TOOL` 기준 좌표계를 지원합니다. <Link url="https://manual.doosanrobotics.com/ko/programming-manual/3.5.0/publish/get_tool_force-ref?utm_source=chatgpt.com" title="V3-manual"/>

예를 들어 그리퍼를 90° 회전시키면 BASE 기준 X 방향 힘이 TOOL 좌표계에서는 Y 방향 힘으로 표현될 수도 있습니다. 물리적으로 같은 힘이지만 **어떤 좌표계에서 표현하는가**에 따라 수치가 달라지는 것입니다.

참고로 힘의 기준점이 툴 플랜지인지 TCP인지에 따라서도 모멘트 값이 달라질 수 있으므로, TCP 오프셋과 툴 설정이 중요합니다.

## 5\. M0609의 실제 센싱에서 주의할 점

관절 토크 기반 추정은 편리하지만 몇 가지 한계가 있습니다.

- **중력 보상\:** 장착한 그리퍼 및 작업물의 무게, 무게중심 정보가 부정확하면 외력 추정에 오차가 생길 수 있습니다.
- **동적 영향\:** 로봇이 빠르게 가속하거나 감속할 때 관성력과 마찰 모델의 오차가 영향을 줄 수 있습니다.
- **특이점(Singularity)\:** 특정 관절 자세에서는 자코비안의 랭크가 감소하거나 조건수가 나빠져 외력 추정이 불안정해질 수 있습니다.
- **접촉 위치\:** 로봇 팔 중간에 외력이 가해졌다면 그 토크를 모두 TCP 외력으로 해석하는 것이 정확하지 않을 수 있습니다.

두산의 실시간 출력 데이터 문서에서도 M0609의 관절 토크 기반 TCP 힘 추정값은 특이점 지표에 따른 유효성 확인이 필요하다고 설명합니다. <Link url="https://doosanrobotics.github.io/doosan-robotics-api-manual/GL013304/definitions/structure/rt_streams/rt_output_data_list.html?utm_source=chatgpt.com" title="Doosan Robotics API Manual Guide v1.33.4"/>

## 6\. 직접 확인할 수 있는 명령어

두산 로봇의 Python 기반 DRL 명령어에서는 다음과 같이 구분할 수 있습니다.



```python
# 관절 토크 센서값: J1 ~ J6
joint_torque = get_joint_torque()

# 외력에 의해 발생한 관절 토크
external_torque = get_external_torque()

# TCP 외력: Fx, Fy, Fz, Mx, My, Mz
tool_force = get_tool_force(DR_TOOL)
```



`get_tool_force()`는 `float[6]` 형식의 외력 정보를 반환합니다. <Link url="https://manual.doosanrobotics.com/ko/programming-manual/3.5.0/publish/get_tool_force-ref?utm_source=chatgpt.com" title="V3-manual"/> · <Link url="https://www.manualslib.com/manual/3740731/Doosan-Robot-M0609.html?utm_source=chatgpt.com" title="ManualsLib"/>

이 값들을 로봇의 자세 및 TCP 설정과 함께 기록하면 실제 외력 추정 원리를 분석하는 실험도 가능합니다.

---

## 정리

M0609의 센싱 과정을 한 줄로 표현하면 다음과 같습니다.

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="lg" padding={2} align=center>
    <text weight="semibold">6개 관절 토크 센서</text>
    <caption>각 관절에 작용하는 토크 측정</caption>
  </box>
  <row justify=center><icon name="arrow-down" size="sm"/></row>
  <box background="surface-secondary" radius="lg" padding={2} align=center>
    <text weight="semibold">로봇 동역학 모델 보상</text>
    <caption>중력·관성·마찰 등의 영향 보정</caption>
  </box>
  <row justify=center><icon name="arrow-down" size="sm"/></row>
  <box background="surface-secondary" radius="lg" padding={2} align=center>
    <text weight="semibold">자코비안 기반 외력 추정</text>
    <caption>관절 토크 → TCP 힘·모멘트</caption>
  </box>
  <row justify=center><icon name="arrow-down" size="sm"/></row>
  <box border="#4a7bc8" radius="lg" padding={2} align=center>
    <text weight="semibold">Fx, Fy, Fz, Mx, My, Mz</text>
    <caption>선택한 기준 좌표계의 6축 외력</caption>
  </box>
</box>

따라서 M0609의 기술적 특징은 **관절에 분산된 토크 센싱을 통해 별도의 엔드이펙터 F/T 센서 없이도 TCP의 힘과 모멘트를 추정하고 힘 제어에 활용할 수 있다는 점**입니다.

---

확신도: 검증됨(같은 턴 도구 출력으로 확인) — 센서 구성과 API 기능 / 추론 — 내부 수치 추정 알고리즘의 구체적 구현
내가 채워넣은 가정: 별도 6축 F/T 센서를 추가 장착하지 않은 기본 M0609 구성, TCP가 올바르게 설정된 상황
확인 요청: 없음
