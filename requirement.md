# 자율주행 3대 핵심 센서 (Radar · LiDAR · Camera) 3D 인터랙티브 웹 세미나 슬라이드 요구사항 명세서 (`requirement.md`)

> **문서 상태**: Draft v1.0 (`Act 0 ~ Act 4` 전 5막 31개 슬라이드 요구사항 작성 완료 · `Act 0 ~ Act 3` `#01~#28` HTML 구현 반영)  
> **최종 산출물 형태**: Three.js 기반 단일 HTML 파일 (`index.html` 또는 지정 파일명, 외부 빌드 없이 브라우저 단독 실행)  
> **기반 레퍼런스**:
> - Stanford University **EE259: Principles of Sensing for Autonomy** (Prof. Reza Nasiri Mahalati) [YouTube 강의 재생목록](https://youtube.com/playlist?list=PLoROMvodv4rOhE007XQu707Dy52qXiZGV) (연관 강의: Lec 1, Lec 10~20)
> - 강의 노트 PDF: [ee259_00_introduction.pdf](./ee259_00_introduction.pdf), [ee259_04_radar.pdf](./ee259_04_radar.pdf), [ee259_05_lidar.pdf](./ee259_05_lidar.pdf), [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf)

---

## 1. 세미나 목적 및 핵심 기획 방향

1. **비즈니스 연결성 강조**
   - 우리 회사의 직접적인 핵심 비즈니스 영역인 **Radar, LiDAR, Camera** 3대 센서를 중심 주제로 다룬다.
2. **`Black Box` 관점 탈피 — 원리부터 신호처리까지의 관통 이해**
   - 센서를 단순히 가공된 결과물(`point cloud`, `RGB image`)만 뱉어내는 `black box`로 취급하지 않는다.
   - **물리 법칙(Physics) → 하드웨어 및 검출 소자(Hardware & Transducer) → 신호처리 파이프라인(DSP / ISP) → 현실 도로의 한계 및 성능 `tradeoff`**까지 전 과정을 일관된 흐름으로 관통하여 이해하는 것을 목표로 한다.
3. **초보자도 깊이 있는 전공 내용을 직관적으로 이해하는 3D 시각화**
   - 입문자나 타 직군 엔지니어도 수식 장벽에 막히지 않도록, 모든 핵심 원리를 **Three.js 실시간 3D 물리/신호 시뮬레이션과 인터랙티브 컨트롤**로 먼저 체감하게 설계한다.
   - 스탠퍼드 원강의의 핵심 수식과 정량 파라미터는 접이식 보조 패널(`공학 디테일 · 수식 보기`)로 분리하는 **Dual-Layer 정보 구조**를 적용해 직관성과 기술적 깊이를 동시에 확보한다.

---

## 2. 용어 표기 및 문체 원칙 (Terminology Convention)

현업 엔지니어들에게 익숙한 기술 용어를 부자연스러운 한국어 번역어로 바꾸지 않고 **영문 원문 그대로 표기**한다. 초보자를 위한 개념 풀이는 자연스러운 한국어 서술과 3D 시각화로 제공한다.

### 2.1 필수 원문 유지 용어 (번역체 금지 예시)
| 사용 금지 번역체 (X) | 표준 표기 용어 (O) | 비고 |
|---|---|---|
| 점구름 | `point cloud` | sparse / dense `point cloud` 등으로 표기 |
| 유령차량, 유령표적, 다중경로 유령 | `multipath` (필요시 `multipath ghost`) | 가드레일·노면 반사 허상 설명 시 |
| 검은 상자 | `black box` | 센서 내부 원리를 모른 채 출력만 쓰는 관점 |
| 시야 절두체 | `camera frustum` / `FOV` | 3D 카메라 시야 볼륨 표현 시 |
| 맥놀이 주파수 | `beat frequency` (`IF frequency`) | FMCW mixer 출력 주파수 |
| 거리-속도 지형도 | `Range-Doppler map` | 2D FFT 결과 맵 |
| 데이터 큐브 | `Radar Data Cube` | Range × Doppler × Antenna 3차원 텐서 |
| 가상 배열 (단독 번역 지양) | `MIMO virtual array` | $N_{TX} \times N_{RX}$ 합성 배열 |
| 누설 신호 | `spillover` | TX → RX 직접 유입 성분 |
| 상호 간섭 (단독 번역 지양) | `mutual interference` | 차량 간 동종 센서 간섭 |
| 시준, 시준 렌즈 | `collimation`, `collimating lens` | 레이저 빔 발산 억제 광학계 |
| 빔 허리 | `beam waist` ($w_0$) | `Gaussian beam` 최소 반경 지점 |
| 미 산란 / 레일리 산란 | `Mie scattering` / `Rayleigh scattering` | 입자 크기 대비 파장 산란 영역 |
| 리딩 엣지 / 다중 반사 | `leading-edge detection` / `multi-echo` | Direct detection LiDAR 거리 추정 |
| 국부 발진기 / 밸런스드 광검출기 | `Local Oscillator (LO)` / `balanced photodiode` | Coherent detection LiDAR |
| 착란원 / 피사계 심도 | `Circle of Confusion (CoC)` / `Depth of Field (DoF)` | 첫 등장 시 국문 의미 병기 가능, 이후 영문 약어 병행 |
| 집광 효율 | `fill factor` | `microlens array` 역할 설명 시 |
| 디모자이킹, 모아레, 톤매핑 | `demosaicing`, `moiré`, `tone mapping`, `gamma correction` | `ISP` 파이프라인 단계 |
| 포화 (단독 모호 표현 지양) | `saturation` | 역광 픽셀 포화 및 수신기 포화 |

### 2.2 자연스러운 한국어 상용어 허용 범위 및 문체 기준
- 업계에서 자연스럽게 정착된 기본 물리·광학 용어(`파장`, `주파수`, `위상`, `대역폭`, `초점거리`, `조리개`, `노출`, `거리/속도/각도 해상도`, `신호처리`, `역바이어스` 등)는 한국어로 자연스럽게 서술하되, 수식 기호나 핵심 키워드에서는 영문(`wavelength`, `focal length`, `aperture` 등)을 필요에 따라 병기한다.
- 슬라이드 제목과 본문에서는 사내 기술 세미나 품격에 맞도록 과도한 구어체·속어·은유적 표현(`속살` 등)을 배제하고, 명확하고 정제된 공학 서술 톤을 유지한다.

---

## 3. 전체 5막(5-Act) 발표 구성 로드맵

1. **`Act 0. 프롤로그`** (`#01 ~ #03`) — **지도 질문 → 세 센서의 Mapping·Localization·Odometry 기여와 융합 → `Black Box` 한계 → `EM Spectrum` 비교** *(작성 및 초기 구현 완료)*
2. **`Act 1. 레이더 (Radar) — 77GHz RF 전자기파 물리부터 MIMO 4D 신호처리까지`** (`#04 ~ #11`) — **`① Physics` (`#04`: RF 전파·`RCS`·`Doppler`·`77GHz`) → `② Hardware & Transducer` (`#05~#06`: `Patch Antenna`·트랜시버·`Pulse/FMCW/PMCW`) → `③ DSP Pipeline` (`#07~#09`: `2D FFT`·`CFAR`·`MIMO DOA` 4D 완성) → `④ 현실 도로 한계 & 성능 Tradeoff` (`#10~#11`: 4대 성능 `tradeoff`·`multipath`·간섭)** *(상세 작성 및 초기 구현 완료)*
3. **`Act 2. 라이다 (LiDAR) — 레이저·가우시안 빔 광학부터 광검출·코히어런트 신호처리까지`** (`#12 ~ #20`) — **`① Physics` (`#12~#13`: `Stimulated Emission`·`905/1550nm`·`Gaussian Beam` 광학) → `② Hardware & Transducer` (`#14~#16`: `EEL/VCSEL`·빔 스캐너·`PIN/APD/SPAD`+`TIA`·`Direct/Coherent I/Q` 수신기) → `③ DSP Pipeline` (`#17~#18`: `Leading-Edge/Multi-Echo`·`Triangular FMCW`·기하 `DOA`) → `④ 현실 도로 한계 & 성능 Tradeoff` (`#19~#20`: `Collimation` 역설·파장/방식 `tradeoff`·안개 `Mie scattering`·고체형 `OPA`)** *(본 문서 상세 작성 완료)*
4. **`Act 3. 카메라 (Camera) — 기하광학 결상 물리부터 CMOS 픽셀·ISP 파이프라인까지`** (`#21 ~ #28`) — **`① Physics` (`#21~#22`: 수동 상 형성·`Exposure`·`Geometrical Optics` 가우스 렌즈 법칙) → `② Hardware & Transducer` (`#23~#24`: `f`/`f-number`·`Microlens`·`Bayer CFA`·`3T CMOS APS`) → `③ ISP Pipeline` (`#25~#26`: `Demosaicing`·`AWB`·`Tone Mapping`·`2D Convolution`) → `④ 현실 도로 한계 & 성능 Tradeoff` (`#27~#28`: `DoF/FOV/Motion Blur` `tradeoff`·역광/저조도 한계·`Stereo/Thermal/DVS/SCAMP`)** *(상세 작성 및 구현 완료)*
5. **`Act 4. 에필로그 — 3대 센서 물리 통합 비교와 Sensor Fusion 아키텍처`** (`#29 ~ #31`) — **환경 조건별(주간·안개·야간·역광) 멀티센서 상호보완 시뮬레이션(`#29`) → 물리 원리 인과관계 기반 3대 센서 종합 비교 매트릭스 및 `Sensor Fusion` 전략(`#30`) → 세미나 핵심 요약 및 Stanford EE259 강의 매핑 가이드(`#31`)** *(본 문서 상세 작성 완료)*

---

## 4. 공통 UI / UX 및 Three.js 구현 기본 원칙 (초안)

- **단일 HTML 완결성**: HTML, CSS, JavaScript 및 Three.js(안정적인 CDN ES Module import)를 하나의 `.html` 파일로 구성하며 별도 서버 빌드 없이 실행 가능해야 한다.
- **화면 레이아웃**:
  - 배경 전체를 채우는 고해상도 **Three.js 3D 인터랙티브 캔버스** (다크 네이비/차콜 엔지니어링 테마로 파동·레이저·`point cloud` 시인성 극대화).
  - 좌측 또는 상단: **핵심 스토리 & 개념 해설 카드** (반투명 글래스모피즘 패널, 필요시 접기/펼치기 가능해 3D 화면 전체 감상 지원).
  - 하단 또는 우측: 슬라이드별 **실시간 시뮬레이션 컨트롤 패널** (모드 전환 탭, 물리 파라미터 슬라이더, 재생/일시정지, 카메라 시점 리셋).
  - 선택형 토글 패널: **`[심화 원리 · 수식 보기]`** 클릭 시 원강의(Stanford EE259) 수식 및 정량 스펙 카드 표시.
- **슬라이드 네비게이션**: 상단 5막(`Act 0 ~ Act 4`) 진행 인디케이터, 이전/다음 버튼, 키보드 방향키(`←`/`→`) 이동, 슬라이드 목차 점프 드로어 지원.
- **전체 신호처리 파이프라인 위치 추적 바 (`DSP / ISP Pipeline Tracker`)**: 각 센서의 `Stage 3 · 신호처리 파이프라인(DSP / ISP)` 슬라이드(`Radar #07~#09`, `LiDAR #17~#18`, `Camera #25~#26`) 진입 시 화면 상단에 해당 센서의 **End-to-End 신호처리 전체 블록도**가 상시 표시되며, ① 이전 완료 단계(`✓`), ② **현재 슬라이드 및 선택된 세부 탭이 담당하는 처리 블록(`● 현재`)**, ③ 후속 단계를 시각적으로 하이라이트하고 각 블록 클릭 시 해당 단계로 즉시 이동·전환한다.
- **테마 토글 (`다크 모드` ↔ `흰 배경 라이트 테마`)**: 상단 바의 테마 토글 버튼(및 단축키 `T`)으로 전체 UI 패널, 3D WebGL 공간 배경(`#070b14` ↔ `#ffffff`), 바닥 그리드, 3D 파동/포인트 클라우드 대비 색상, 3D 플로팅 라벨 및 과학 차트/오실로스코프 보드를 즉시 전환하며 선택 상태를 `localStorage`에 유지한다.

---

## 5. `[Act 0. 프롤로그]` 슬라이드별 상세 요구사항

### Slide `#01` — 센서로 주변 지도를 어떻게 만들까?

- **원본 레퍼런스**: [Introduction p.6](./ee259_00_introduction.pdf#page=6), [p.8 센서별 역할](./ee259_00_introduction.pdf#page=8), [p.12–13 센싱·인지](./ee259_00_introduction.pdf#page=12), [Stanford 영상 4:34부터](https://www.youtube.com/watch?v=VvoKJ6xvssQ&t=274s).
- **발표 및 설명 패널 순서**:
  1. “지도란 무엇일까요?”로 시작한다. 지도는 무엇이 어디에 있는지를 같은 좌표 기준으로 표현한 것이며, Ground Truth는 모사 기준 장면이지 센서가 만든 지도가 아니다.
  2. **Mapping**: 내 주변에 무엇이 어디에 있는가? **Localization**: 지도에서 나는 어디에 있는가? **Odometry**: 방금 나는 얼마나 움직였는가?
  3. `Ground Truth → LiDAR → Camera → Radar + Tracking`(`1 → 3 → 4 → 2`)으로 전환해 기하, 영상 특징, 방사속도의 차이를 보여준다.
  4. 세 센서를 본 뒤 각 관측이 지도·위치·이동 추정에 어떻게 기여하는지 설명한다. 라이다·레이더의 거리와 방향은 정합에 쓸 기하 단서다. 카메라에서는 여러 시점의 차선·표지판 등의 특징을 대응시켜 구조를 복원하거나 자차 움직임을 추정할 수 있다.
- **원강의 p.8의 비교 (이 수업의 분류)**:

  | 센서 | Mapping | Localization | Odometry |
  |---|---|---|---|
  | Radar | 직접 기하 단서 | 직접 기하 단서 | 방식에 따라 직접 또는 간접 |
  | LiDAR | 직접 기하 단서 | 직접 기하 단서 | 방식에 따라 직접 또는 간접 |
  | Camera | 간접 | 간접 | 간접 |

  ‘직접’은 관측의 성격을 뜻한다. 지도 생성·지도 정합·절대 위치/자세 추정은 센서의 직접 출력이 아니라 시스템의 연산이다.
- **센싱과 인지의 연결**: 실무 예시로 동일 차량의 라이다 위치·카메라 특징·레이더 방사속도를 연결하는 융합, 여러 시점의 동일 차량을 잇는 추적을 설명한다. 화면에서는 지도 생성·융합·실제 트래커를 실행하지 않는다. 융합의 상세 내용은 3편 종합 비교에 둔다.
- **완료 기준**: 패널과 대본의 순서가 같고 심화 패널에는 센서별 기여가 정리되어 있다. #12~#31의 Coming Soon 표시와 기존 조작은 유지한다.
- **Three.js 3D 씬 구성 (`Shared 3D Driving Scene`)**:
  - **공통 3D 도로 환경 오브젝트**:
    - 다차선 아스팔트 도로 및 흰색/황색 차선 마킹, 횡단보도
    - 자차(`Ego Vehicle`): 전면 범퍼(`Radar`), 루프 중앙(`LiDAR`), 전면 윈드실드 상단(`Camera`) 장착 위치가 시각적 마커로 표시된 3D 차량 모델
    - 동적/정적 주변 객체: 전방 주행 승용차(일정 속도로 전진), 옆 차선 고속 추월 차량, 반대 차선 접근 차량, 횡단보도 앞 보행자, 삼색 신호등(적/황/녹 점등 상태), 도로 표지판, 도로 우측 금속 가드레일
    - **실시간 동적 동기화 필수**: 모든 뷰 모드(`Ground Truth`, `Radar + Tracking`, `LiDAR View`, `Camera View`)에서 동적 객체(주행 차량·보행자)의 위치 이동에 맞춰 해당 객체의 와이어프레임 실루엣, `Radar`/`LiDAR` `point cloud` 클러스터, 평면 이동 방향 예시 화살표 및 방사속도 3D 라벨이 **1:1로 실시간 동기화되어 함께 이동**해야 한다.
- **인터랙티브 뷰 전환 기능 (`4-Way View Mode Switcher`)**:
  - 사용자가 화면 하단/우측의 4개 모드 버튼을 클릭(또는 단축키 `1~4` 입력)하면 **동일한 3D 도로 공간이 부드러운 카메라 트윈 및 셰이더/오브젝트 전환과 함께 각 센서의 시각으로 즉시 변환**된다.
  1. **`[Ground Truth (실제 도로 환경)]`**
     - 자연광 조명, 차량/차선/신호등의 실제 색상과 입체 형상이 모두 온전히 보이는 기준 3D 주행 뷰.
  2. **`[Radar + Tracking]`**
     - 배경 도로 메쉬는 어두운 와이어프레임/실루엣으로 감쇠되고, 자차 범퍼에서 방사되는 반투명 청록색 RF 파동(`77GHz` wave cone)이 전방으로 퍼져 나간다.
     - 차량·보행자·가드레일 등 전파 반사체(`RCS`가 있는 지점) 중 **자차 `Radar` 센서를 마주 보는 근접 반사면(예: 선행/우측 추월 차량의 후면 범퍼 및 자차 방향 측면 모서리, 대향 차량의 전면 범퍼)**에 **비교적 성긴(sparse) 3D `point cloud`**가 생성되며, 표적별로 **Doppler vᵣ(시선 방향 상대속도의 스칼라)**와 **Track 방향 화살표·평면 속력 예시**를 분리한다. 시연의 Track은 장면 모델에서 가져오며 실제 추적 결과가 아니다.
     - **시각적 포인트**: 세부 외형 윤곽이나 신호등 색상은 알 수 없지만, 먼 거리 차량의 존재와 **시선 방향 상대속도(`Doppler`)**를 추정할 수 있다. 횡단 중에도 방사속도는 작을 수 있으며, 0.0은 반올림 표시일 수 있다.
  3. **`[LiDAR View]`**
     - 자차 루프 `LiDAR` 센서(`(0, 1.62, 10.9)`)에서 출발하는 360° 다채널 3D 레이저 광선 레이캐스팅(`first-hit raycasting`)을 수행하여, **차량·보행자·표지판·가드레일을 투과하지 않고 오직 `LiDAR` 센서를 마주 보는 가시 표면(전방/측면/상면)에만 고밀도 3D `point cloud`가 생성**되며 각 객체 뒤쪽 도로에는 실시간 가림 그림자(`occlusion shadow`)가 형성된다 (`Height/Range` 컬러맵과 반사 강도 기반 **`Intensity`** 뷰 지원).
     - **스캔 빔 통과 강조 및 잔상 감쇠(`Persistence Decay`)**: 회전하는 3D 레이저 스캔 빔이 지나가는 순간 해당 방위각의 `point cloud`가 **진하고 선명하게(`alpha = 1.0` + 파면 하이라이트)** 점등되고, 빔이 지나간 뒤에는 다음 스캔 주기가 돌아올 때까지 **서서히 흐릿·반투명해지는 잔상 효과**를 구현한다.
     - **시각적 포인트 (`Intensity`의 가능 범위와 한계 명확화)**:
       - 어두운 아스팔트 노면(낮은 근적외선 반사율) 위의 **차선 페인트나 재귀반사(retro-reflective) 표지판 판면은 높은 반사 `intensity` 차이로 밝게 구분**되어 차선 위치 인식이 가능함을 시각적으로 표현한다.
       - 반면 **실제 색상(`RGB` 파장) 구분은 불가능**하므로 **백색 차선과 황색 중앙선의 색상 차이**를 구별할 수 없고, 스스로 빛을 내는 광원(**신호등이 빨간불인지 초록불인지, 앞차 브레이크등/방향지시등 점등 여부**)이나 세밀한 시각 텍스트/의미(`semantic`) 정보는 알 수 없음을 정확히 대조한다.
  4. **`[Camera View]`**
     - 3D 뷰포트 시점이 자차 윈드실드 장착 위치로 부드럽게 이동하며 `camera frustum` 테두리와 함께 **2D 이미지 평면에 투영된 RGB 카메라 화면**을 보여준다.
     - **시각적 포인트**: LiDAR `intensity`만으로는 알 수 없는 **신호등 점등 색상(적/황/녹), 황색/백색 차선 구분, 브레이크등, 표지판 세부 텍스트** 등 풍부한 **시각적 의미(`RGB semantic`) 정보**가 선명히 보이지만, 3D 공간의 깊이(`depth`) 축이 2D 평면으로 압축되어 각 타겟까지의 정확한 거리(m)와 속도(m/s) 숫자는 화면만으로는 직접 알 수 없음을 보여준다.
- **동적 상태 요약 바**:
  - 현재 선택된 뷰에 맞춰 `감지 원리`, `직접 얻는 핵심 정보`, `소실되거나 취약한 정보` 3개 항목이 하단 요약 카드에 실시간 업데이트된다.

---

### Slide `#02` — 왜 센서의 동작 원리까지 알아야 할까: Moravec's Paradox와 `Black Box`의 함정

- **원본 레퍼런스**: [ee259_00_introduction.pdf](./ee259_00_introduction.pdf) p.4–5, p.9–14 / YouTube Lecture 1. 박쥐·드론 p.10, 카메라 HDR p.11, 센싱·인지 p.12–13, E2E p.14.
- **슬라이드 역할**: SW/알고리즘 중심 사고에서 흔히 빠지는 "`point cloud`나 `image` 결과만 받아 쓰면 된다"는 통념을 깨고, 물리·하드웨어·신호처리 통합 이해의 당위성을 확립
- **핵심 메시지 및 3단계 논리 구성**:
  1. **Moravec's Paradox ("가상 세계 AI는 쉬워도, 물리 세계 지각은 극도로 어렵다")**
     - 체스·언어 추론처럼 정제된 기호/텍스트를 다루는 일보다, 한 살배기 아이처럼 물리적 공간을 보고 움직이는 일이 훨씬 어려운 이유는 현실 세계의 신호가 **역광, 안개, 전자기 노이즈, 다중 반사**라는 거친 물리 현상 속에 파묻혀 있기 때문이다.
  2. **`Black Box` 접근법의 한계 — Drone vs Bat, 그리고 실무의 3가지 벽**
     - 스펙상 화려한 센서를 달고도 가공된 `image`·`point cloud` 요약본만 소비하는 드론(`black box` 방식)보다, 초음파 메아리의 미세한 물리 신호(`raw signal`) 특성을 뇌에서 온전히 활용하는 박쥐가 복잡한 숲속을 훨씬 정교하게 비행한다.
     - 자율주행 실무에서도 센서 출력단 뒤의 AI 모델만으로는 절대 해결할 수 없는 물리적 한계들이 존재한다:
       - **Camera 실무 사례 (`HDR`, Introduction p.11)**: 8비트 출력 255와 RAW 포화를 구분한다. 같은 RAW 노출에서 잃은 밝기 차이는 복원할 수 없으며, 다른 노출에 차이가 남았다면 HDR 합성에 활용할 수 있다. 화면은 합성 예시다.
       - **Radar 실무 사례 (`Multipath`)**: 금속 가드레일에 전파가 튕겨 빈 차선에 가짜 타겟이 찍히는 **`multipath` (`multipath ghost`)** 현상은 전파 경로와 배열 신호처리 원리를 알아야 걸러낼 수 있다.
       - **LiDAR 실무 사례 (`Scattering`)**: 안개 입자에 레이저가 산란되어 차량 코앞 허공에 가짜 장애물 `point cloud`가 생기는 **`Mie scattering`** 현상은 파장과 광검출(`multi-echo` 등) 원리를 알아야 다룰 수 있다.
  3. **결론 — 아키텍처가 진화해도 변하지 않는 기반**
     - 전통적인 모듈형 자율주행 스택(`Sensing → Perception → Planning → Control`)이든, 최신 `End-to-End` 학습 아키텍처든 상관없이, 자율주행의 난제를 푸는 열쇠는 **근본적인 센싱 물리 및 신호처리 원리(Foundational Principles of Sensing)**에 있다.
- **Three.js 3D 씬 구성 및 인터랙션 (`Black Box vs First-Principles Pipeline Simulator`)**:
  - **좌→중앙→우 일관된 공간 흐름 및 좌측 실제 환경 모사 방향 통일**:
    - 좌측(`Real-World Physical Input`) → 중앙(`Sensor System`) → 우측(`Downstream Perception AI`)으로 신호가 흐르므로, 3종 시나리오 모두 **센서(중앙)가 타겟 차량의 뒤쪽에서 전방(`-X`)을 바라보는 동일한 기준 방향(차량 전면 `-X`, 차량 후면 `+X` 센서 방향 = 기본 대비 반시계 90° 회전)**으로 통일한다.
    1. `시나리오 A: 터널 역광 (Camera Saturation)` — 좌측 끝(`-X`) 터널 출구 역광 → 터널 아치 → 반시계 90° 회전된 선행 차량(후면이 중앙 센서 방향) 순으로 일직선 배치.
    2. `시나리오 B: 금속 가드레일 반사 (Radar Multipath)` — 반시계 90° 회전된 타겟 차량과 차량 진행 방향의 오른쪽(`-Z`)에 나란히 놓인 금속 가드레일을 배치하고, 차량→센서 직달 경로(청록색 선) 및 차량→가드레일→센서 다중반사 경로(적색 선)를 연결.
    3. `시나리오 C: 짙은 안개 구간 (LiDAR Mie Scattering)` — 반시계 90° 회전된 타겟 차량과 중앙 센서 사이에 안개 입자 구름(`D ≈ 10–50µm`)을 배치.
  - **중앙 핵심 인터랙션 토글 (`[Black Box 관점]` ↔ `[원리 관통 (First-Principles) 관점]`)**:
    - **`[Black Box 관점]` 활성화 시**:
      - 3D 공간 중앙의 센서 모듈이 내부가 보이지 않는 검은 육면체(`BLACK BOX`)로 닫혀 있다.
      - 좌측 현실 세계에서 들어온 왜곡된 물리 신호(강한 역광 광선 / 가드레일 2차 반사 전파 / 안개 입자 후방 산란광)가 검은 상자를 그대로 통과해 우측 `Perception AI` 블록으로 손상된 출력(하얗게 날아간 이미지 / 옆 차선 허공의 붉은 `multipath ghost` 박스 / 전방 허공의 가짜 벽 `point cloud`)을 전달하고, 오검출·미검출 경고 표시가 점등된다.
    - **`[원리 관통 (First-Principles) 관점]` 활성화 시**:
      - 검은 상자 외벽이 투명하게 열리면서 내부가 **3개의 입체 스테이지(`① Physics [파동·광학]` → `② Hardware [안테나·검출 소자]` → `③ Signal Processing [FFT·ToF·ISP]`)**로 분해(Exploded View)된다.
      - 각 시나리오별로 내부에서 문제가 제어되는 원리(예: 단시간/장시간 다중 노출 합성 `HDR` & `tone mapping`, 전파 도달 경로/위상 분석 기반 `multipath` 억제, `multi-echo` 및 신호 파형 기반 안개 산란 분리)가 시각적으로 작동하며 우측 `Perception` 단계에 정상적인 객체 인식 결과가 도달한다.
  - **보조 정보 토글 (`[심화 보기: Drone vs Bat & Autonomy Stack 진화]`)**:
    - 원강의 p.10(Drone vs Bat 비교 포인트) 및 p.12–14(`Conventional Modular Stack` vs `Modern End-to-End Stack` 다이어그램)를 깔끔한 오버레이 카드로 확인할 수 있다.

---

### Slide `#03` — 전자기파 스펙트럼(`EM Spectrum`)과 물리 모델의 전환: Wave · Beam · Ray & Photon

- **원본 레퍼런스**: [ee259_00_introduction.pdf](./ee259_00_introduction.pdf) p.3, p.6–8 / [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.7–8 / [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.10, p.29, p.59 / [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.16, p.18, p.34
- **슬라이드 역할**: Act 1~3 개별 센서 심화로 들어가기 전, 세 센서를 하나의 `EM Spectrum` 위에 놓되 파장($\lambda$) 스케일에 따라 **지배적인 물리 법칙(파동성 vs 입자성)과 공학 해석 모델 자체가 어떻게 달라지는지** 명확한 통합 프레임워크 제공
- **핵심 메시지 및 텍스트 구성**:
  1. **#01과 역할 분리**: 센서별 Mapping·Localization·Odometry 기여는 #01에서 다룬다. #03은 파장, 입자·구경 크기, 그리고 수신 방식에 따른 차이에 집중한다.
  2. **`EM Spectrum` 위에서 파장($\lambda$)이 바꾸는 물리 모델과 검출 원리**:
     - Radar, LiDAR, Camera가 다루는 신호는 모두 동일한 전자기파 스펙트럼(`RF mmWave` · `NIR` · `Visible light`) 위에 놓여 있으며, 공간 전파와 매질 굴절의 뿌리는 맥스웰 방정식에 맞닿아 있다.
     - 그러나 **파장($\lambda$)이 `mm → µm → nm`로 약 1만 배 짧아지고 주파수가 수백 `THz`로 올라가면서, 지배적인 물리 현상과 실제 공학 해석 모델, 그리고 센서 검출 방식(고전 전자기장 vs 양자 광전효과)이 근본적으로 전환**된다:
       - **Radar ($\lambda \approx 3.9\text{mm}$, `77GHz`, `Active`) — `EM Wave` (맥스웰 파동) 영역**:
         - **전파·해석 모델**: 파장이 안테나 소자 크기와 비슷한 `mm` 단위이므로 맥스웰 방정식 기반의 **파동성(회절·간섭·`phase`)**이 지배적이다. 안개 입자($10\sim50\mu\text{m}$)보다 파장이 수백 배 길어 그대로 투과(`Rayleigh scattering`)하지만, 빔이 넓게 퍼지므로 `MIMO virtual array`와 `FFT`로 각도를 계산한다.
         - **검출 원리**: 안테나 도선의 전자가 전자기장 진동을 그대로 따라 흔들리며 파동의 **진폭과 위상(`phase`)**을 고전 전자기학적으로 직접 읽어낸다.
       - **LiDAR ($\lambda \approx 905\text{nm} \sim 1550\text{nm}$, 수백 `THz`, `Active`) — `Gaussian Beam + Photon` 경계 영역**:
         - **전파·해석 모델**: 파장이 Radar보다 약 **2,500배 짧아져** 작은 `collimating lens`만으로도 바늘처럼 좁은 파동 다발(**`Gaussian beam`**, 근축 파동 광학)을 형성해 압도적인 각도 해상도를 얻는다. 반면 파장이 안개 입자 스케일과 가까워져 `Mie scattering`에 민감해진다.
         - **검출 원리**: 수백 `THz`의 초고속 진동을 전자회로가 직접 따라갈 수 없어, 반도체 `photodiode`(`PIN`/`APD`/`SPAD`)에서 빛을 입자(**`photon`**, $E_p = hf$)로 흡수해 전류를 만드는 **내부 광전효과(양자역학)**로 검출한다 (단, `coherent LiDAR`는 `LO` 광 간섭을 결합해 위상·`Doppler` 정보까지 복원).
       - **Camera ($\lambda \approx 400\text{nm} \sim 700\text{nm}$, 수백 `THz`, `Passive`) — `Geometrical Ray + Photon` 영역**:
         - **전파·해석 모델**: 파장이 렌즈 크기(수 `mm~cm`)보다 수만 배 작고($\lambda \ll D$) 비간섭성(`incoherent`) 주변광을 받아들이므로, 맥스웰 파동 방정식의 회절·간섭을 생략한 근사 모델인 **기하광학(`Geometrical Optics`, 직진·굴절하는 `Ray` 모델)**으로 렌즈 결상을 설계한다.
         - **검출 원리**: 수백만 개의 `Bayer CMOS` 픽셀이 광전효과를 통해 위상 정보 없이 노출 시간 동안 들어온 **`photon` 에너지의 총합(`exposure`)**을 적분하여 `RGB semantic` 이미지를 만든다 (`Active ToF`가 아니므로 3D 깊이 정보는 2D 평면으로 압축됨).
- **Three.js 3D 씬 구성 및 인터랙션 (`Interactive 3D EM Spectrum & Physics Regime Explorer`)**:
  - **연속 로그 스케일 줌 슬라이더 (`Wavelength Scale Slider`: $10^{-2}\text{m}$ [mm] $\longleftrightarrow$ $10^{-7}\text{m}$ [nm])**:
    - 사용자가 슬라이더를 드래그하거나 `[Radar: ~3.9mm (EM Wave)]` / `[안개 입자: ~20µm]` / `[LiDAR: 905·1550nm (Gaussian Beam + Photon)]` / `[Camera: 400–700nm (Ray + Photon)]` 퀵 버튼을 누르면, 3D 기준 격자가 실시간 스케일 줌인/줌아웃된다.
    - **물리 모델 전환의 시각적 연출**: 파장 구간 이동에 따라 3D 에너지 표현 자체가 **연속 진동하는 `E/H` 전자기파(`Radar`) → 렌즈로 시준된 좁은 `Gaussian beam` 엔벨로프와 `photon` 펄스(`LiDAR`) → 렌즈에서 직선으로 굴절되는 기하학적 광선(`Ray`)과 `RGB photon` 입자 흐름(`Camera`)**으로 자연스럽게 전환되며, 기준 입자(빗방울 $\sim 1\text{mm}$, 안개 물방울 $10\sim50\mu\text{m}$)와의 실제 크기 비율도 함께 비교된다.
  - **우측/하단 연동 인포 카드**:
    - 선택된 구간에 맞춰 **`물리 영역(Regime)` / `공간 전파 모델` / `센서 검출 메커니즘(안테나 전자기 유도 vs 반도체 광전효과)` / `Active·Passive 여부`**가 요약 표시된다.
    - **자율주행 3대 기능 기여도 매트릭스** ([ee259_00_introduction.pdf](./ee259_00_introduction.pdf) p.8 기준):
      - `Radar`: Mapping (`direct`), Localization (`direct`), Odometry (`indirect or direct`)
      - `LiDAR`: Mapping (`direct`), Localization (`direct`), Odometry (`indirect or direct`)
      - `Camera`: Mapping (`indirect`), Localization (`indirect`), Odometry (`indirect`)
    - **예고 배너 (`Act 1 ~ Act 3 공통 4단계 해부 프레임워크`)**: 앞으로 세 센서(Radar · LiDAR · Camera) 모두 예외 없이 **`① 물리 법칙(Physics) → ② 하드웨어 및 검출 소자(Hardware & Transducer) → ③ 신호처리 파이프라인(DSP / ISP) → ④ 현실 도로의 한계 및 성능 Tradeoff`**의 동일한 4단계 흐름으로 통일해 전개한다는 로드맵 제시.

---

## 6. `[Act 1. 레이더 (Radar) — 77GHz RF 전자기파 물리부터 MIMO 4D 신호처리까지]` 슬라이드별 상세 요구사항

> **Act 1 구성 흐름 (전 센서 공통 4단계 프레임워크 엄격 적용)**:
> 1. **`Stage 1. 물리 법칙 (Physics)` [`#04`]**: RF 전자기파 전파(`Near/Far-field`), 타겟 산란(`RCS`)·왕복 `1/R⁴` 감쇠, `ToF`·`Doppler` 원리, 대기 감쇠와 `76–81GHz` 주파수 물리
> 2. **`Stage 2. 하드웨어 및 검출 소자 (Hardware & Transducer)` [`#05 ~ #06`]**: 전파↔전류 변환 소자인 `Microstrip Patch Antenna`(`#05`) + RF 트랜시버 프론트엔드 회로(`LO`, `Mixer`, `ADC`) 및 `Pulse`·`FMCW`·`PMCW` 송수신 하드웨어(`#06`)
> 3. **`Stage 3. 신호처리 파이프라인 (DSP Pipeline)` [`#07 ~ #09`]**: `ADC` 디지털 신호로부터 순서대로 `Range-Doppler 2D FFT` 거리·속도 추정(`#07`) → `CFAR` 적응형 표적 검출(`#08`) → `MIMO` 신호 분리(`TDM/FDM/CDM`)·`Virtual Array`·`3D Radar Data Cube` 각도(`DOA`) 추정으로 4D `point cloud` 완성(`#09`)
> 4. **`Stage 4. 현실 도로의 한계 및 성능 Tradeoff` [`#10 ~ #11`]**: 거리·속도·각도(`FOV`)·파형·다중화 간 핵심 성능 `Tradeoff` 및 단/중/장거리 파라미터 설계(`#10`) + 실제 도로의 `multipath`·`mutual interference`·`spillover`·잡음 한계와 차세대 4D `Imaging Radar` 방향(`#11`)

---

### Slide `#04` — `[Stage 1 · Physics]` RF 전자기파 전파 · 산란(`RCS`) · `Doppler` 물리와 `77GHz` 대역

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.3–17, p.21–24, p.35–37, p.48–49 / YouTube Lecture 10, 11, 12
- **슬라이드 역할 (`Stage 1 · 물리 법칙`)**: 하드웨어나 회로에 들어가기 앞서, Radar가 사용하는 RF 전자기파가 공간에서 어떻게 전파·감쇠·반사되며 어떤 물리량(`ToF`, `Doppler`, 위상차)에 타겟의 거리·속도·방향 정보가 담기는지 순수 물리 관점에서 정립
- **다룰 핵심 기술 내용**:
  1. **맥스웰 전자기파 방사와 공간 전파 (`Near-field` → `Far-field`)**:
     - 시변 전류 밀도 $\mathbf{J}(\mathbf{r}', t)$가 공간으로 퍼져 나가는 전기장 $\mathbf{E}$와 자기장 $\mathbf{H}$를 생성하며, 단위 면적당 평균 전력 흐름은 **`Poynting vector`** $\mathbf{S}_{\text{av}} = \frac{1}{2}\Re\{\mathbf{E} \times \mathbf{H}^*\}$ ($\text{W/m}^2$)로 주어진다.
     - 개구면 치수 $D$와 파장 $\lambda$에 대해 경계 거리 $2D^2/\lambda$ 바깥의 **`far-field`** 영역에서는 구면파가 국소적으로 **평면파(`plane wave`, $\mathbf{E} \perp \mathbf{H} \perp \hat{\mathbf{r}}$, 자유공간 임피던스 $\eta \approx 377\,\Omega$)**로 근사되며, 자율주행 Radar의 타겟은 이 `far-field` 영역에 놓인다.
  2. **거리(`ToF`), 속도(`Doppler` 반사 파장 압축·팽창 & `RX` 위상 기록), 산란(`RCS`)과 왕복 `1/R⁴` 물리 감쇠**:
     - **왕복 비행 시간(`ToF`)과 `RX` 수신 위상 기록**: `TX` 안테나에서 일정 파장 $\lambda_{TX}$로 방사된 전자기파가 거리 $R(t)$인 타겟에서 반사되어 돌아오면, `RX` 안테나에는 왕복 지연 $\tau(t) = 2R(t)/c$ 만큼 이전의 송신 위상이 그대로 찍힌다($\theta_{RX}(t) = \theta_{TX}(t - 2R(t)/c) = \theta_{TX}(t) - \frac{4\pi R(t)}{\lambda_{TX}}$).
     - **타겟 이동에 따른 반사 파장($\lambda_{RX}$) 압축·팽창 메커니즘**:
       - **접근($v_r < 0$)**: 뒤따라오는 `TX` 파동 마루가 앞선 마루보다 **더 가까워진 위치에서 일찍 반사**되어 돌아오므로 마루 간격인 반사 파장이 짧아지고($\lambda_{RX} < \lambda_{TX}$, $f_r = f_c + |f_d|$), `RX` 위상이 `TX`보다 빠르게 회전한다. (등속 접근 시 일정 비율로 압축된 짧은 파장 유지, 가속 접근 시 시간이 갈수록 파장이 점점 더 짧아짐)
       - **이탈($v_r > 0$)**: 뒤따라오는 `TX` 파동 마루가 멀어지는 타겟을 쫓아가 **더 먼 위치에서 늦게 반사**되어 돌아오므로 반사 파장이 길어지고($\lambda_{RX} > \lambda_{TX}$, $f_r = f_c - |f_d|$), `RX` 위상이 `TX`보다 느리게 뒤처진다. (등속 이탈 시 일정 비율로 늘어난 긴 파장 유지, 가속 이탈 시 시간이 갈수록 파장이 점점 더 길어짐)
     - **타겟 산란 단면적 `RCS` ($\sigma$)와 왕복 `1/R⁴` 감쇠**: 송신 파동이 거리 $R$까지 퍼질 때 구면 확산으로 전력 밀도가 $1/(4\pi R^2)$로 줄고, 타겟의 형상·재질·파장에 의해 결정되는 **`RCS` ($\sigma$, 단위 $\text{m}^2$; 성인 남성 평균 약 $1\,\text{m}^2$)** 만큼 전력을 재산란한 뒤, 다시 수신점까지 돌아오며 $1/(4\pi R^2)$로 한 번 더 확산되어 **수신 전력은 거리의 네제곱(`1/R⁴`)에 반비례**한다.
  3. **대기 중 RF 감쇠(`Atmospheric Attenuation`)와 `76–81GHz` (`W-band`) 대역 물리**:
     - 공기 중 수증기($\text{H}_2\text{O}$)와 산소($\text{O}_2$) 분자의 공명 흡수 피크를 피해 차량용 주파수 대역(`24–24.25GHz` `K-band`, **`76–81GHz` `W-band`**)이 지정되어 있다.
     - `76–81GHz`($\lambda \approx 3.9\text{mm}$)는 안개·비 입자보다 파장이 여전히 훨씬 길어 악천후 투과력을 유지하면서도, `24GHz`($\lambda \approx 12.5\text{mm}$) 대비 약 $1/3$ 짧은 파장, 최대 `4~5GHz`의 넓은 가용 대역폭, 더 높은 허용 송신 출력(`55 dBm` vs `20 dBm`)이라는 물리적·제도적 이점을 갖는다.
- **Three.js 3D 씬 구성 및 인터랙션 (2-뷰 탭 구조)**:
  - **`[뷰 1 · 기본] TX→타겟 반사→RX 위상 기록 & Doppler 파장 변화 시뮬레이터`**:
    - 상단 경로(`TX` 송신파, 일정 $\lambda_{TX}$)의 마루(`crest` 구슬 및 위상 추적 마커 `★`)가 이동 중인 차량 전면 반사판에 충돌하는 즉시 경계 위상 연속 조건($\theta_{RX}(x_m, t) = \theta_{TX}(x_m, t)$)으로 반사되어 하단 경로(`RX` 반사파, $\lambda_{RX}$)를 따라 `RX` 안테나로 되돌아간다.
    - 3D 공간 상·하단 파동 위에 실시간 **`|◀─ λ_TX ─▶|` vs `|◀─ λ_RX ─▶|` 파장 비교 캘리퍼**를 표시하고, 상단 **실시간 `RX` 위상 다이얼 & 오실로스코프 보드**에 `RX` 안테나에 도착하는 순간 위상($\theta_{RX}(t)$)과 파형이 찍히는 과정을 `[등속 접근]` · `[가속 접근]` · `[정지]` · `[등속 이탈]` · `[가속 이탈]` 5가지 모드로 비교한다.
  - **`[뷰 2] Far-Field E⊥H 평면파 & 77GHz 대기 흡수 스펙트럼`**:
    - 직교 $\mathbf{E} \perp \mathbf{H}$ 전자기파의 `near-field` → `far-field`(`2D²/λ`) 전이와 `[24 GHz]` ↔ `[77 GHz]` ↔ `[120–140 GHz]` 대기 감쇠 곡선(`O2`/`H2O` 흡수 피크) 동작 지점을 확인한다.
- **심화 원리 · 수식 레이어 (`[심화 원리 · 수식]` 드로어)**:
  - 맥스웰 방정식과 자기 벡터 퍼텐셜 파동 방정식($\nabla^2 \mathbf{A} + \|\mathbf{k}\|^2 \mathbf{A} = -\mu\mathbf{J}$), `Far-field` 전자기장 및 `Poynting vector` 식, `Doppler` 순시 주파수 미분 유도식 수록.

---

### Slide `#05` — `[Stage 2 · Hardware & Transducer ①]` `77GHz Microstrip Patch Antenna` 소자와 링크 방정식

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.18–20, p.25–38, p.43 / YouTube Lecture 11
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ①`)**: 자유공간의 RF 전자기파와 회로 기판의 고주파 전류를 양방향 변환하는 핵심 `Transducer`(변환·검출 소자)인 차량용 안테나의 물리적 구조와 성능 지표를 정의
- **다룰 핵심 기술 내용**:
  1. **전파↔전류 양방향 `Transducer`로서의 안테나와 `Microstrip Patch Antenna`**:
     - 안테나는 송신 시 고주파 전류를 공간 전자기파로 방사하고, 수신 시 타겟 에코 전자기파를 포집해 수신 회로 단자 전력으로 바꾸는 인터페이스 소자다.
     - 파라볼릭 반사판·혼(`horn`)·다이폴 안테나와 달리, 자율주행 Radar는 유전체 PCB 기판(예: Rogers 3003) 위에 구리 패치를 에칭하고 마이크로스트립 선로로 급전하는 **`microstrip patch antenna`**를 사용한다.
     - `77GHz`($\lambda \approx 3.9\text{mm}$)에서는 패치 하나가 수 $\text{mm}$ 크기에 불과해(`24GHz` 대비 동일 개구면 해상도 기준 **면적 1/9 소형화**), 단일 소형 PCB 위에 다수의 송수신 안테나 배열(`array`)을 저비용으로 집적할 수 있다.
  2. **안테나 소자 4대 성능 파라미터**:
     - **방사 패턴(`Radiation Intensity`, $U(\theta,\phi)$)**: 방향별 단위 입체각($\text{sr}$)당 방사 전력 ($\text{W/sr}$).
     - **지향성(`Directivity`, $D(\theta,\phi) = 4\pi U(\theta,\phi)/P_{\text{rad}}$)**: 등방성(`isotropic`) 안테나 대비 특정 방향으로 에너지를 집중시키는 정도.
     - **방사 효율($e_{\text{rad}} = P_{\text{rad}}/P_{\text{in}}$)과 이득(`Gain`, $G(\theta,\phi) = e_{\text{rad}}D(\theta,\phi)$)**: 안테나 입력 전력 $P_{\text{in}}$ 대비 방향별 실제 방사 집중도.
     - **수신 유효 개구 면적(`Effective Area`, $A_{\text{eff}} = \frac{\lambda^2}{4\pi}G(\theta,\phi)$)**: 입사 평면파 전력 밀도 $\mathbf{S}_{\text{in}}$으로부터 수신 회로에 전력 $P_s = A_{\text{eff}}\|\mathbf{S}_{\text{in}}\|$을 전달하는 포집 면적.
  3. **하드웨어 링크 버짓 — `Radar Range Equation`**:
     - 송신 출력 $P_{TX}$, 송수신 안테나 이득 $G(\theta_t,\phi_t)$, 수신 유효 면적 $A_{\text{eff}}$, 하드웨어/대기 손실 $L$, 수신기 최소 감지 가능 전력(`receiver sensitivity` $P_{RX,\min}$)을 결합하면 하드웨어가 감지할 수 있는 최대 거리 $R_{\max} = \left[\frac{P_{TX} G^2(\theta_t,\phi_t) \lambda^2 \sigma L}{(4\pi)^3 P_{RX,\min}}\right]^{1/4}$ 가 결정된다.
     - 네제곱근($1/4$승) 특성으로 인해 송신 증폭기(`PA`) 전력 $P_{TX}$만 2배로 늘려서는 최대 거리가 19%밖에 늘어나지 않으며, 안테나 이득 $G$($G^2$으로 기여)와 수신기 저잡음 감도($P_{RX,\min}$) 설계가 결정적임을 보여준다.
  4. **안테나 배치 구성 분류**:
     - `Monostatic`(송수신 안테나 공유 또는 동일 기판 인접 배치) vs `Bistatic`(송수신 분리 배치), `SISO`(단일 송수신 + 기계식 스캐닝 필요) vs **`MIMO` 배열**(다중 `TX`/`RX` 패치 배열로 가동부 없이 전자식 각도 추정).
- **Three.js 3D 씬 구성 및 인터랙션**:
  - **모드 연동 3D 안테나 `Transducer` 구조 & 방사 패턴(`U(θ,φ)`) 시뮬레이터**:
    - 하단 안테나 모드 전환에 따라 **실제 3D `Transducer` 소자 형상과 방사 패턴 로브가 1:1로 함께 전환**된다:
      1) **`Isotropic (0 dBi)`**: 기판이 없는 자유공간 **이상적 점 방사원(`Point Source`)** + 전방향 구형 등방 방사 패턴
      2) **`Single Patch (7 dBi)`**: 유전체 기판(`Rogers 3003`) 및 접지판 위에 에칭된 **단일 구리 패치 + 단일 급전선** + 반구형 광각 방사 로브
      3) **`Patch Array (16 dBi)`**: 유전체 기판 위의 **`4×4` 다중 구리 패치 배열 + 분기형 급전 네트워크**(`24GHz` 동일 해상도 9배 개구면 비교 프레임 포함) + 고이득 협각 주엽(`main lobe`) 및 부엽(`side lobe`)
    - 하단 슬라이더로 송신 출력 $P_{TX}$ 배율과 타겟 `RCS`를 조절하며 `Radar Range Equation` 기반 최대 도달 반경 $R_{\max}$ 변화를 실시간 비교한다.
- **심화 원리 · 수식 레이어**:
  - $U(\theta,\phi)$ 구면 적분식, $D(\theta,\phi)$ · $G(\theta,\phi)$ · $A_{\text{eff}}$ 관계식 및 `Radar Range Equation` 전체 유도식 수록.

---

### Slide `#06` — `[Stage 2 · Hardware & Transducer ②]` RF 트랜시버 회로 체인과 파형 하드웨어 (`Pulse` · `FMCW` · `PMCW`)

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.39–45, p.47, p.68 / YouTube Lecture 10, 12
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ②`)**: 안테나 뒤편의 RF 집적 회로(트랜시버 IC)가 어떻게 수십 GHz 초고주파 파형을 만들어 쏘고, 돌아온 미약한 에코를 아날로그 프론트엔드(`LNA`, `Mixer`, `LPF`)와 `ADC`를 거쳐 디지털 신호로 변환하는지 회로 아키텍처 해부
- **다룰 핵심 기술 내용**:
  1. **차량용 원칩 `MIMO` RF 트랜시버 하드웨어 체인**:
     - **송신(`TX`) 체인**: 디지털/아날로그 파형 생성기(`Waveform Generator` / 주파수 합성기) → 국부 발진기(`LO`) 상향 변환(`Upconverter`) → 전력 증폭기(`PA`) → `TX` 패치 안테나(단일 `Monostatic` 안테나 공유 시 `circulator`로 송수신 분리).
     - **수신(`RX`) 체인**: `RX` 패치 안테나 → 미약한 에코를 저잡음으로 키우는 **`LNA` (Low-Noise Amplifier)** → 기준 신호(`LO` 또는 송신 `chirp`)와 곱해 기저대역/중간주파수로 내리는 **`Mixer` (`I/Q Downconverter`)** → 고주파 성분을 제거하는 **`LPF` (Anti-aliasing Low-Pass Filter)** → 아날로그 전압을 이산 디지털 샘플로 바꾸는 **`ADC`**.
     - 현대 자율주행용 `76–81GHz` 원칩 트랜시버(예: `3 TX × 4 RX` 집적 CMOS RFIC)는 가동 부품 없이 `20~30W` 저전력으로 `~400m` 거리, `10~50Hz` 프레임 레이트 측정을 수행한다.
  2. **송신 파형 방식에 따른 3가지 트랜시버 하드웨어 구조**:
     - **`Pulse Radar` 하드웨어**: 주기(`PRI`)마다 짧은 고전력 RF 펄스를 스위칭 송신하고 포락선/정합 필터로 수신하는 초기 구조.
     - **`FMCW` 트랜시버 하드웨어 (상용 자율주행 주류)**: 선형 주파수 변조 `chirp` 생성기(`PLL`/신시사이저)의 출력을 `TX`로 내보내는 동시에 수신 `Mixer`의 `LO` 입력으로 직접 인가한다(**아날로그 `Dechirping`**). 덕분에 수 GHz 폭의 초광대역 `chirp`을 쏘더라도 `Mixer`+`LPF` 출력단(`IF` 신호)은 수~수십 MHz 저주파 신호로 압축되어 **저속·저전력·저비용 `ADC`만으로도 샘플링이 가능**하다.
     - **`PMCW` 트랜시버 하드웨어 (차세대 디지털 코드 구조)**: 고정 반송파 `LO`에 디지털 의사잡음 이진 코드(`MLS`, `Gold`, `Barker` 코드)를 `BPSK`($0^\circ / 180^\circ$ 위상 반전) 변조기로 실어 송신하고, 수신단에서 고정 `LO`로 하향 변환한 뒤 코드 칩 속도 전체를 그대로 담을 수 있는 **초고속 광대역 `ADC`**로 직결하여 모든 상관 처리를 디지털 `DSP`에 맡기는 구조다.
- **Three.js 3D 씬 구성 및 인터랙션**:
  - **3D RF 트랜시버 IC & 신호 흐름 블록 시뮬레이터**:
    - 상단 모드 버튼 `[Pulse Transceiver]` / `[FMCW Transceiver (Analog Dechirp)]` / `[PMCW Transceiver (Digital Code)]` 전환 시, 3D 기판 위의 `Waveform Gen / Synthesizer` → `LO` → `PA` → `TX/RX Antenna` → `LNA` → `I/Q Mixer` → `LPF` → `ADC` 블록을 따라 흐르는 각 지점의 실시간 파형(고주파 RF 파형 → `Mixer` 통과 직후 저주파 `IF` 정현파 또는 고속 `BPSK` 칩 열 → `ADC` 샘플링 점)이 입체 오실로스코프 프로브 형태로 시각화된다.
- **심화 원리 · 수식 레이어**:
  - 복소 `I/Q Downconverter` 기저대역 변환 수식, `76–81GHz` `3×4 MIMO` 트랜시버 IC 블록 구조도([ee259_04_radar.pdf](./ee259_04_radar.pdf) p.45, p.47, p.68) 수록.

---

### Slide `#07` — `[Stage 3 · DSP Pipeline ①]` 거리 및 속도 추정: `FMCW` `2D Range-Doppler FFT` (및 `PMCW` 상관 처리)

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.50–62, p.69–80 / YouTube Lecture 12 & Lecture 12 Extra
- **전체 `Radar DSP` 파이프라인 추적 바(`#07~#09` 공통 표시)**: `[HW 입력: Mixer·LPF·ADC (#06)] → [1D Range-FFT (#07)] → [2D Doppler-FFT (#07)] → [2D CA-CFAR 검출 (#08)] → [MIMO DOA Angle-FFT (#09)] → [4D Point Cloud 출력 (#09)]` 중 현재 슬라이드·세부 탭 위치를 상단 트래커에 실시간 하이라이트한다.
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ①`)**: `ADC`에서 출력된 2차원 원시 디지털 샘플 행렬 $s_{\text{IF}}[m, n]$으로부터 어떻게 **2번의 연속된 푸리에 변환(`Range-FFT` → `Doppler-FFT`)**만으로 다중 타겟의 거리와 상대 속도를 동시에 복원하는지 핵심 알고리즘 해부
- **다룰 핵심 기술 내용**:
  1. **Step 1 — 단일 `Chirp` 내 `Range-FFT`를 통한 다중 타겟 거리 추정**:
     - 송신 선형 `chirp` $s_t(t) = e^{j2\pi(f_c + bt/2)t}$ (기울기 `slew rate` $b = B/T$)와 왕복 지연 $\tau = 2R/c$된 수신 `chirp`을 `Mixer`에서 곱한 `IF` 신호는 $s_{\text{IF}}(t) = \mu\alpha e^{j(2\pi \Delta f t + \phi(\tau))}$ 가 된다.
     - 이때 **`beat frequency`** $\Delta f = f_t - f_d$ 에서 거리 항 $f_t = \frac{2bR}{c}$ (수 MHz)에 비해 `Doppler` 항 $f_d = -\frac{2v_r}{\lambda}$ (수십 kHz 수준일 수 있음)가 해당 장면의 거리 항보다 충분히 작을 때($|f_d| \ll f_t$), 단일 `chirp` 내에서는 $\Delta f \approx \frac{2bR}{c}$ 가 성립한다.
     - 한 `chirp` 동안 `ADC`가 수집한 `fast-time` 샘플 $s_{\text{IF}}[m, n]$ ($0 \le n < N$)에 **1차 1D `N-point FFT` (`Range-FFT`)**를 취하면 각 타겟 거리 $\hat{R}_i = \frac{\Delta\hat{f}_i c}{2b}$ 위치의 주파수 빈 $\hat{k}_i$에 피크가 형성된다.
  2. **Step 2 — 다중 `Chirp` 프레임 간 위상 회전과 `Doppler-FFT`를 통한 속도 추정**:
     - 연속된 `chirp`들(주기 $T$) 사이에서 이동 타겟의 미세 거리 변화 $\Delta R = v_r T$는 주파수 빈 $\hat{k}_i$를 옮기지는 못하지만, 파장 $\lambda \approx 3.9\text{mm}$ 스케일에서 `IF` 신호의 초기 위상 $\phi(\tau_m) \approx \phi_0 - 2\pi f_d m T$ 를 **`chirp`마다 $\Delta\phi = -2\pi f_d T = \frac{4\pi v_r T}{\lambda}$ 씩 일정하게 회전**시킨다.
     - 한 프레임($M$개 연속 `chirp`, `slow-time` 인덱스 $0 \le m < M$)의 `Range-FFT` 결과 행렬에서 고정된 거리 빈마다 $m$축 방향으로 **2차 1D `M-point FFT` (`Doppler-FFT`)**를 수행하면 $S_{\text{IF}}[l, k] = \text{FFT}_{m,n}\{s_{\text{IF}}[m, n]\}$ 인 **`Range-Doppler map`**이 완성되며, 피크 인덱스 $\hat{l}_i$로부터 상대 속도 $\hat{v}_{ri} = \frac{\lambda \hat{l}_i}{2 M T}$ 가 추정된다(TX × conj(RX), 이탈 속도 양수; 동일 거리에서 방사속도 차이가 실제 도플러 분해능에 비해 충분할 때 분리 가능; 방사속도 0이면 도플러 축만으로 정지 클러터와 구분되지 않음).
  3. *(비교 알고리즘)* **`PMCW`에서의 거리·속도 `DSP` 파이프라인**:
     - `Range-FFT` 대신 송신 코드 복제본 $s[n]$과의 **디지털 순환 상관(`cyclic correlation`, $R_{ss_{\text{IF}}}[n]$)** 피크 지연 인덱스로 거리를 구하고, 서브프레임 내 $L$개 코드워드 평균(`SNR` 향상) 후 $K$개 서브프레임 축으로 1D `Doppler-FFT`를 수행해 동일한 형태의 `Range-Doppler map`을 얻는다.
- **Three.js 3D 씬 구성 및 인터랙션 (`Interactive 2D Range-Doppler FFT Pipeline Lab`)**:
  - 피크와 축의 변화를 보여주는 **교육용 모식도**로 표시한다. 실제 IF 샘플로부터 계산된 FFT 출력이나 실측 데이터로 제시하지 않는다.
  - **좌측 (`Fast-Time` & `Slow-Time` 원시 신호 뷰)**: `TX/RX chirp` 시간-주파수 차이와 함께 $M \times N$ 원시 샘플 격자에서 각 행(`fast-time` 정현파 주파수 $\Delta f$)과 열(`slow-time` 복소 페이저 위상 회전 나선 `Phasor Helix`)이 동시에 움직인다.
  - **우측 (단계별 3D 행렬/스펙트럼 변환 뷰)**:
    - `[1. Raw IF (ADC Samples)]`: 시간 영역 `Fast-time(n) × Slow-time(m)` **2D `ADC Samples` 행렬** $s_{\text{IF}}[m, n]$ 표시.
    - `[2. 1D FFT → Range Profile]`: 가로축이 거리 빈(`Range`)으로 변환된 처프별 **`Range Profile` 행렬** $S_R[m, k]$ 표시.
    - `[3. 2D FFT → Range-Doppler Map]`: 세로축까지 속도 빈(`Velocity`)으로 변환되어 정지 물체($v_r=0$)와 이동 차량들의 봉우리가 분리된 **`Range-Doppler Map`** $S_{\text{IF}}[l, k]$ 표시(단계 전환 시 상단 타이틀 및 가로·세로 축 라벨이 함께 동적으로 변경됨).
- **심화 원리 · 수식 레이어**:
  - $s_{\text{IF}}[m, n] = \mu\sum_{i=1}^K \alpha_i e^{j2\pi\Delta f_i n T_s} e^{j\phi_{0i}} e^{-j2\pi f_{di} m T}$ 의 2차원 `FFT` 수식 전개 및 `PMCW` 순환 상관·서브프레임 `FFT` 블록 다이어그램([ee259_04_radar.pdf](./ee259_04_radar.pdf) p.62, p.80) 수록.

---

### Slide `#08` — `[Stage 3 · DSP Pipeline ②]` 적응형 표적 검출: `Fixed Threshold` vs `1D/2D CFAR`

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.84–90 / YouTube Lecture 13
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ②`)**: `2D FFT`로 생성된 `Range-Doppler map`에서 배경 열잡음(`noise`)과 지면·주변 산란(`clutter`)을 제거하고 실제 타겟 피크 좌표 $[\hat{l}_i, \hat{k}_i]$만 신뢰성 있게 추출하는 검출 `DSP` 단계 설명
- **다룰 핵심 기술 내용**:
  1. **`Range-Doppler Map` 상의 표적 검출(`Target Detection`) 문제**:
     - 스펙트럼 크기 $\|S_{\text{IF}}[l, k]\|$의 모든 셀 중에서 잡음·클러터에 의한 가짜 피크(`False Positive`)를 억제하면서 `RCS`가 작은 원거리 보행자까지 높은 검출률(`True Positive`)로 찾아내야 한다.
  2. **`Fixed Thresholding` (고정 임계값)의 근본적 한계**:
     - 맵 전체에 단일 상수 임계값 $P_{\text{fixed}}$를 적용하면, 실제 주행 중 거리별 감쇠·노면 상태·기상 변화로 배경 노이즈 바닥(`noise floor`)이 달라질 때 근거리 클러터에서 오경보가 다량 발생하거나 원거리 약신호 타겟이 임계값 아래로 묻힌다.
  3. **`CFAR (Constant False Alarm Rate)` 적응형 임계값 알고리즘**:
     - 사전 잡음 통계를 알 필요 없이, **검사 대상 셀(`CUT`: Cell Under Test)을 둘러싼 주변 Training Cell의 평균 전력으로부터 국소 배경 잡음 수준을 실시간 추정**하여 셀마다 적응형 임계값 $P_{\text{CFAR}}[l, k]$를 산출한다.
     - **윈도우 구조와 3대 파라미터**:
       - **`Guard Cells` ($n_G$)**: `CUT` 바로 인접한 상하좌우 완충 영역으로, 타겟 자체의 퍼진 피크 에너지가 잡음 평균에 유입되어 임계값을 부당하게 끌어올리는 현상(`self-masking`)을 막는다.
       - **`Training Cells` ($n_T$)**: `Guard Cells` 바깥 고리 영역으로, 순수 주변 잡음/클러터 에너지를 평균 내는 참조 셀들이다.
       - **스케일 계수 (`Threshold Gain` $\alpha$)**: 추정된 잡음 평균에 곱해 목표 오경보율을 설정하는 상수(이론적 오경보율은 배경 잡음 모델과 임계값 보정 조건이 맞을 때 적용; 이 예제는 이를 검증하지 않음).
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Range-Doppler Terrain & Sliding 2D CFAR Detector`)**:
  - 근거리 클러터 경사면, 강한 차량 피크, 원거리 약한 보행자 피크가 공존하는 3D `Range-Doppler` 진폭 지형 위에 반투명 임계값 표면이 렌더링된다.
  - **`[Fixed Threshold]` ↔ `[2D CA-CFAR]` 전환, Guard ON/OFF 및 `α` 조정**:
    - 기본 고정 문턱과 기본 적응형 문턱을 **합성 맵**에서 비교한다. 표적 영역 밖 문턱 초과 셀은 실차 오경보율이 아니다. 기본 α=1.75에서 Guard OFF를 보행자 미검출 사례로 사용하지 않는다.
    - `2D CFAR` 전환 시 적색 `CUT` · 황색 `Guard Ring` · 청록 `Training Window` 커널이 **좌측 상단(`1행 1열`)에서 우측 끝으로 이동 → 한 행 아래로 이동 후 좌측 끝으로 이동하는 지그재그(`Boustrophedon`) 스캔 경로로 전체 2D `Range-Doppler` 평면을 빠짐없이 통과**하며(`⏸ 스캔 정지` / `▶ 스캔 재개` 및 `↺ 좌상단부터 다시 스캔` 컨트롤 지원), 지나간 자리마다 국소 노이즈 굴곡을 따라가는 동적 임계값 곡면을 활성화하고 실제 타겟 피크를 검출 마커로 추출하는 과정을 시연한다.
- **심화 원리 · 수식 레이어**:
  - 가우시안/레일리 잡음 임계값 통계식 및 1D/2D `CFAR` 임계값 계산 수식 $P_{\text{CFAR}}[l,n] = \frac{\alpha}{(2(n_G+n_T)+1)^2 - (2n_G+1)^2}\sum_{[l',n']\in\text{Training}} |S_{\text{IF}}[l',n']|^2$ 수록.

---

### Slide `#09` — `[Stage 3 · DSP Pipeline ③]` `MIMO` 신호 분리(`TDM/FDM/CDM`), `Virtual Array`, `3D Radar Data Cube` 각도(`DOA`) 추정

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.91–110, p.113–134 / YouTube Lecture 13, 14
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ③ — 파이프라인 완성`)**: 다중 송신 안테나 신호를 직교 분리(`demultiplexing`)해 `MIMO Virtual Array`를 구성하고, `CFAR`로 검출된 타겟 셀에 대해 3번째 축 각도 추정(`DBF` / 초해상도)을 수행하여 최종 **4D `point cloud` $(R, v_r, \theta, \phi)$**를 출력하는 End-to-End `DSP` 파이프라인 완성
- **다룰 핵심 기술 내용**:
  1. **`MIMO` 채널 분리(`Demultiplexing`)와 `TDM` 이동 위상 보정**:
     - 수신 안테나에서 각 `TX` 안테나가 쏜 신호를 분리하기 위해 직교 파형을 사용한다: ① 시간 순번 교대 송신인 **`TDM`**(가장 단순하여 주류 채택), ② 반송파 주파수 오프셋 동시 송신인 **`FDM`**, ③ 하다마드 행렬(`Hadamard matrix` $H$, $H^T H = I$) 위상 부호나 직교 `Gold code`를 곱해 동시 송신 후 디지털 복원하는 **`CDM`**.
     - **필수 `DSP` 단계 — `TDM Phase Compensation`**: `TDM-MIMO`에서는 $k$번째 `TX`가 $(k-1)T$ 만큼 늦게 송신하는 동안 이동 타겟($f_d \ne 0$)과의 거리가 변해 추가 위상 오차 $e^{-j2\pi f_d(k-1)T}$ 가 섞인다. 이를 보정하지 않으면 각도 스펙트럼이 심하게 틀어지므로, `DOA` 추정 직전에 데이터 큐브의 각 셀에 **$e^{+j2\pi f_{dl}(k-1)T}$ 를 곱해 위상을 정렬**해야 한다.
  2. **`MIMO Virtual Array` 합성과 전자식 `Beamforming` (`TXBF` vs `DBF`)**:
     - $N_{TX}$개 송신 위치 $\mathbf{r}'_{TX,k}$와 $N_{RX}$개 수신 위치 $\mathbf{r}'_{RX,q}$ 조합이 만드는 위상차 $\Omega_{kq} = \frac{2\pi}{\lambda}\|\mathbf{r}'_{RX,q}+\mathbf{r}'_{TX,k}\|\sin\theta$ 는 합성 위치 **$\tilde{\mathbf{r}}'_{RX,p} = \mathbf{r}'_{TX,k}+\mathbf{r}'_{RX,q}$** 에 놓인 **$P = N_{TX} \times N_{RX}$개 가상 수신 배열(`MIMO virtual array`)**과 수학적으로 등가다(예: $3+4=7$개 물리 안테나로 $12$개 가상 소자 형성; 2D 평면 배열 $P_y \times P_z$로 방위각 $\theta$·고도각 $\phi$ 모두 추정).
     - 송신 위상 제어로 빔을 조향하는 `TXBF` 대비, 자율주행 Radar는 수신된 $P$개 가상 채널 신호를 디지털로 합성해 각도 공간을 탐색하는 **`DBF` (Digital Receiver Beamforming)**를 주류로 사용한다.
  3. **`3D Radar Data Cube`와 `Angle-FFT` / `Super-Resolution` `DOA` 추정**:
     - `Doppler(M) × Range(N) × Virtual Channel(P)` 3차원 텐서인 **`Radar Data Cube`**에서 `CFAR`로 검출된 타겟 셀 $[\hat{l}_i, \hat{k}_i]$의 안테나 축 벡터($1 \le p \le P$)에 **3차 1D/2D `FFT` (`Angle-FFT`)**를 수행하면 공간 주파수 피크로부터 방위각 $\hat{\theta}_i$와 고도각 $\hat{\phi}_i$가 도출된다(같은 거리·속도에 있는 두 차량도 각도로 분리!).
     - 기본 `FFT`(`DBF`)보다 더 예리한 각도 분해능이 필요할 때는 `Capon`, 부분공간 기법(`MUSIC`, `ESPRIT`), 압축 센싱(`IAA`, `OMP`) 등 **초해상도(`super-resolution`) 알고리즘**을 적용하여 최종 4D `point cloud`를 생성한다.
- **Three.js 3D 씬 구성 및 인터랙션 (`End-to-End 3D Radar Data Cube & Virtual Array Visualizer`)**:
  - **[뷰 1: `Virtual Array 합성 & 1D DOA 곡선`]** `3 TX + 4 RX` 물리 패치가 공간 벡터 합으로 `12 Virtual Elements`로 펼쳐지는 구조와 1D 각도 스펙트럼 곡선을 시연한다.
  - **[뷰 2: `Angle-FFT → Range-Angle Map`]** 가상 배열 채널 축에 대해 `Angle-FFT`(`DBF`) 또는 `MUSIC` 초해상도 추정을 수행해 얻어지는 전방 부채꼴 **3D Polar `Range-Angle Map`** 지형과 우측 **2D `Range-Angle` 조감도(`BEV`) 히트맵(`CFAR` 검출 피크 오버레이 포함)**을 시각화하며, `TDM` 위상 보정 OFF 시 방위각 피크가 옆 차선으로 왜곡되는 현상과 `DBF` 호 모양 로브 vs `MUSIC` 예리한 피크 차이를 실시간 비교한다.
  - **[뷰 3: `3D Radar Data Cube → 4D Point Cloud`]** 입체 `M × N × P Radar Data Cube`에서 `CFAR` 검출 복셀의 안테나 축 슬라이스 추출 → 최종 4D `point cloud` $(R, v_r, \theta, \phi)$ 출력을 완성한다.
- **심화 원리 · 수식 레이어**:
  - `MIMO Virtual Array` 위치 유도식, `TDM` 위상 보정식 $\hat{S}_{\text{IF}}[l,k,p] = S_{\text{IF}}[l,k,p]e^{j2\pi f_{dl}(k-1)T}$, `Hadamard CDM` 복원 행렬식($HH^T=I$), 2D `ULA` 방위각·고도각(`θ`, `φ`) 추정 수식 및 전체 End-to-End `DSP` 블록 다이어그램([ee259_04_radar.pdf](./ee259_04_radar.pdf) p.109) 수록.

---

### Slide `#10` — `[Stage 4 · Tradeoffs]` Radar 시스템 성능 `Tradeoff` 종합 설계 (거리 · 속도 · 각도/`FOV` · 파형)

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.55, p.63–66, p.73, p.81–83, p.111–112, p.123, p.135 / YouTube Lecture 12, 13, 14
- **슬라이드 역할 (`Stage 4 · 현실 도로의 한계 및 성능 Tradeoff ①`)**: 앞서 배운 물리·하드웨어·`DSP` 원리로부터 왜 거리·속도·각도 해상도와 최대 측정 범위(`R_max`, `v_r,max`, `FOV`)를 동시에 무한정 키울 수 없는지 **4대 핵심 공학적 `Tradeoff`**로 통합 정리하고 실무 주행 모드 설계와 연결
- **다룰 핵심 기술 내용**:
  1. **거리 `Tradeoff` — 거리 해상도($\Delta R_{\min}$) vs 최대 탐지 거리($R_{\max}$) 및 파형 선형성**:
     - 거리 해상도는 오직 `chirp` 대역폭 $B = bT$에 반비례(**$\Delta R_{\min} = \frac{c}{2B}$**)하는 반면, 최대 비모호 거리는 `ADC` 샘플링 속도 $f_s$와 기울기 $b$에 의해 **$R_{\max} = \frac{f_s c}{2b}$** 로 제한된다(실제 유효 사거리는 `Radar Range Equation`의 $R_{\max}$와 `FFT`의 $R_{\max}$ 중 작은 값!).
     - 고정된 `ADC` 속도 $f_s$에서 해상도를 높이려 기울기 $b$를 키우면 최대 탐지 거리 $R_{\max}$가 줄어든다. 또한 실제 하드웨어 `chirp` 양끝의 비선형 왜곡 구간을 피하기 위해 선형 구간에서만 `ADC`를 켜고 `chirp` 사이 **`idle time` ($T_{\text{id}}$)**을 두어야 한다($T_{\text{eff}} = T + T_{\text{id}}$).
  2. **속도 & `MIMO` 다중화 `Tradeoff` — 속도 해상도($v_{r,\min}$) vs 최대 비모호 속도($|v_{r,\max}|$)**:
     - 속도 해상도는 총 프레임 시간 $T_F$에 반비례(**$v_{r,\min} = \frac{\lambda}{2 T_F}$**)하지만, 최대 비모호 속도는 `slow-time` 샘플링 간격에 반비례한다.
     - 특히 `TDM-MIMO`(및 `Slow-time CDM`)에서는 $N_{TX}$개의 송신 안테나가 순번을 돌아야 하므로 **$|v_{r,\max}| = \frac{\lambda}{4 N_{TX} T_{\text{eff}}}$ 로 최대 측정 가능 속도가 $1/N_{TX}$배 급감**하는 치명적 `tradeoff`가 발생한다 → 각도 해상도를 높이려 $N_{TX}$를 늘릴수록 고속 주행 차량의 속도 모호성(`aliasing`)이 커지므로 중첩 가상 배열이나 가변 `chirp` 주기를 이용한 `Doppler unwrapping` 설계가 요구된다.
  3. **각도 `Tradeoff` — 각도 해상도($\Delta\theta$) vs 최대 비모호 시야각(`FOV`)**:
     - 각도 해상도는 **$\Delta\theta = \frac{\lambda}{P d \cos\theta}$**(가상 개구면 $A = Pd$가 클수록 우수, 측면 $\theta$로 갈수록 $1/\cos\theta$ 저하)인 반면, 모호성 없는 최대 시야각은 **`FOV` $= 2\arcsin\left(\frac{\lambda}{2d}\right)$** 로 결정된다.
     - 가상 소자 수 $P$가 고정된 상태에서 개구면을 키우려 소자 간격 $d$를 $\lambda/2$보다 넓히면 각도 해상도는 좋아지지만 `FOV`가 $180^\circ$ 미만으로 좁아지며 격자 로브(`grating lobe` 허상 각도)가 발생한다.
  4. **아키텍처(`FMCW` vs `PMCW`) 및 실무 주행 모드(`Long / Medium / Short Range`) 파라미터 설계**:
     - **`FMCW` vs `PMCW`**: 동일 성능 기준 `PMCW`는 10~100배 빠른 `ADC`와 많은 `DSP` 자원이 필요한 대신 아날로그 회로가 단순하고 간섭 내성·`Fast-time CDM` 확장에 유리하다.
     - **강의 자료의 77 GHz 모드 예시**([ee259_04_radar.pdf](./ee259_04_radar.pdf) p.65): Long 250 m, Medium 138 m, Short 62 m는 별도 파라미터 조합의 예시다. 아래 HTML의 고정 ramp·고정 IF 모델 수치와 동일하게 취급하지 않는다.
- **Three.js 3D 씬 구성 및 인터랙션 (`Interactive Radar Design Tradeoff Cockpit`)**:
  - 3D 차량 전방의 **탐지 부채꼴 볼륨(최대 거리 $R_{\max}$ × 시야각 `FOV` × 거리/각도 격자 셀 크기 $\Delta R, \Delta\theta$)**과 우측 **속도 측정 게이지($|v_{r,\max}|, v_{r,\min}$)**가 실시간 연결된 인터랙티브 설계 대시보드 구현.
  - HTML 프리셋은 대역폭 **300 / 540 / 750 MHz**만 바꾸는 예시다. 모델의 유효 IF 거리 상한 **250 / 139 / 100 m**와 이론적 거리 분해능을 표시하되, 실측 탐지 거리로 읽지 않는다. 발표에서는 Long에서 BW만 300 → 750 MHz로 바꾸고 TX 수와 소자 간격은 유지한다. TX 수와 소자 간격은 별도 조작으로 비교한다.
- **심화 원리 · 수식 레이어**:
  - 4대 `Tradeoff` 수식 요약표, [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.65(`FMCW` 단/중/장거리 15개 파라미터 표), p.82(`PMCW` 설정표), p.135(`TDM · FDM · Slow/Fast CDM` 복잡도 비교표) 수록.

---

### Slide `#11` — `[Stage 4 · Real-World Challenges]` 현실 도로의 물리적 한계(`Multipath` · `Interference` · `Spillover`)와 차세대 4D `Imaging Radar`

- **원본 레퍼런스**: [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.136–142 / YouTube Lecture 14
- **슬라이드 역할 (`Stage 4 · 현실 도로의 한계 및 성능 Tradeoff ②`)**: 이상적인 단일 반사 모델과 달리 복잡한 실제 도로 환경에서 발생하는 대표적 오류·간섭·잡음 메커니즘을 물리 원리로 규명하고, 이를 극복하는 차세대 자율주행 Radar 기술 방향 제시
- **다룰 핵심 기술 내용**:
  1. **`Multipath` (`Multipath Ghost` 허상 타겟)**:
     - RF 전자기파는 금속 가드레일, 터널 벽면, 다른 차량 차체, 도로 노면에서 거울처럼 반사되기 쉽다.
     - 직접 왕복(`direct-direct`) 경로 외에 `direct-indirect`, `indirect-direct`, `indirect-indirect` 다중 반사 경로로 들어온 신호는 더 긴 비행 시간과 꺾인 입사각을 가지므로, 레이더 이미지 상에서 **실제 물체가 전혀 없는 옆 차선이나 가드레일 너머 공간에 가짜 타겟(`multipath ghost`)**을 만들어낸다.
  2. **`Mutual Interference` (차량 간 상호 간섭)**:
     - 도로 위 수많은 자율주행·ADAS 차량들이 동일한 `76–81GHz` 대역에서 동시에 전파를 쏘며 마주 오거나 나란히 주행할 때 상대방 송신 신호가 내 수신기로 직접 유입된다.
     - 억제하지 않으면 수신 스펙트럼 전반의 **`noise floor`가 급격히 치솟아**, 트럭 같은 고-`RCS` 물체는 보여도 **보행자·자전거 같은 저-`RCS` 취약 도로 사용자가 잡음 속에 묻혀 미검출**되는 심각한 안전 문제를 유발한다(`PMCW` 직교 코드 활용 및 `FMCW` 시간-주파수 간섭 제거 알고리즘 연구 활발).
  3. **`TX-to-RX Spillover` (송수신 직접 누설) 및 시스템 잡음·클러터**:
     - **`Spillover`**: 같은 기판/범퍼 내 `TX` 안테나 신호가 공간을 거치지 않고 `RX` 안테나로 직접 결합·유입되는 현상으로, 수신기 증폭단/ADC의 **`dynamic range`를 크게 깎아먹고** 극근거리 거짓 타겟을 유발한다(PCB 설계 시 충분한 송수신 채널 격리 확보 및 근거리 `range gating`으로 제어).
     - **내부 회로 잡음 및 환경 `Clutter`**: `LO phase noise`(강한 표적 주변 위상 잡음 치마 형성), RF 증폭기·변환기 열잡음, `ADC` 양자화 잡음, 그리고 아스팔트 노면·맨홀·빗방울 등 원치 않는 배경 반사인 `clutter`.
  4. **자율주행 Radar의 미래 기술 방향 (`Future Directions`)**:
     - 악천후(안개·호우·눈·역광)에 흔들리지 않는 강인성과 저비용·저전력 이점을 살리면서 약점인 각도 해상도와 간섭 문제를 해결하는 **초고해상도 4D `(R, v_r, θ, φ)` `Imaging Radar`**로 진화하고 있다:
       - 더 큰 개구면의 대규모 `MIMO` 배열 + `super-resolution` `DOA` 알고리즘 결합
       - `multipath` 및 차량 간 `mutual interference`를 원천 완화하는 차세대 파형·`DSP` 설계
       - 수신 `dynamic range`·대역폭을 넓히는 고성능 RF 회로 및 **`120–140GHz` 이상 초고주파 대역** 확장
- **Three.js 3D 씬 구성 및 인터랙션 (`Real-World Road Interference & Ghost Simulator`)**:
  - 실제 주행 중인 다차선 도로(자차, 선행 차량, 보행자, 우측 금속 가드레일, 맞은편 대향 Radar 장착 차량) 3D 환경과 우측 실시간 `Range-Azimuth / Spectrum` 모니터가 연동된다.
  - 하단에서 3가지 현실 교란 요인을 개별 또는 복합 토글하여 원인과 영향을 실험한다:
    1) **`[Multipath 활성화]`**: 가드레일에 튕기는 2차 반사 붉은 전파 경로가 시각화되며 빈 옆 차선에 `multipath ghost` 포인트 클러스터가 생성됨.
    2) **`[Mutual Interference 활성화]`**: 맞은편 대향 차량에서 쏜 `77GHz` 간섭 파동이 유입되며 우측 `Range Spectrum`(거리순 `선행차(청)` · `Ghost` · `좌측 대향차(적)` · `원거리 보행자` 피크 표시)의 `noise floor`가 솟아올라, 고-`RCS` 두 차량 피크는 남지만 저-`RCS` 보행자 신호 피크가 `CFAR` 임계값 아래로 잠김.
    3) **`[TX-RX Spillover 활성화]`**: 자차 범퍼 모듈 내 `TX → RX` 직접 누설 아크와 함께 거리 `0m` 부근 거대 포화 피크 및 `range gating` 차단 구간이 표시됨.
- **심화 원리 · 수식 레이어**:
  - 직접/간접 다중경로 기하 모델, 상호 간섭에 의한 `SNR` 저하 메커니즘, `LO phase noise`·양자화 잡음·`clutter` 요약 및 4D `Imaging Radar` 발전 로드맵([ee259_04_radar.pdf](./ee259_04_radar.pdf) p.137–142) 수록.

---

## 7. `[Act 2. 라이다 (LiDAR) — 레이저·가우시안 빔 광학부터 광검출·코히어런트 신호처리까지]` 슬라이드별 상세 요구사항

> **Act 2 구성 흐름 (전 센서 공통 4단계 프레임워크 엄격 적용)**:
> 1. **`Stage 1. 물리 법칙 (Physics)` [`#12 ~ #13`]**: 근적외선 레이저 파장(`905nm`·`1550nm`) 및 유도 방출(`stimulated emission`) 공진 물리(`#12`) + 근축 파동 근사 기반 `Gaussian beam` 전파 광학과 `thin lens` 파면 변환 물리(`#13`)
> 2. **`Stage 2. 하드웨어 및 검출 소자 (Hardware & Transducer)` [`#14 ~ #16`]**: 반도체 레이저(`EEL/VCSEL`)와 조명·스캐닝 하드웨어(`Flash` / 기계식 / 고체형 `MEMS`·`OPA`)(`#14`) + 광자↔전류/전압 변환 소자인 `PIN`·`APD`·`SPAD` `photodiode`와 `TIA` 증폭 회로(`#15`) + `Direct Detection` vs `Coherent Detection`(`LO` + `Balanced PD` + `90° Optical Hybrid`) 수신 아키텍처(`#16`)
> 3. **`Stage 3. 신호처리 파이프라인 (DSP Pipeline)` [`#17 ~ #18`]**: `Direct` 방식의 `leading-edge`·`pulse fitting`·`multi-echo` 거리 추정 및 `Coherent FMCW` 방식의 삼각파 `chirp` 거리·속도 동시 추정(`#17`) + 기하학적 `DOA` 매핑을 통한 최종 3D/4D `point cloud` 생성(`#18`)
> 4. **`Stage 4. 현실 도로의 한계 및 성능 Tradeoff` [`#19 ~ #20`]**: `Gaussian beam` 시준(`collimation`) 역설, `905nm` vs `1550nm`, `Flash` vs `Scanning`, `Direct` vs `Coherent` 성능 `tradeoff` 종합(`#19`) + 악천후 안개 `Mie scattering` 오검출·태양광/상호 간섭 한계 및 완전 고체형 `Coherent LiDAR` 전망(`#20`)

---

### Slide `#12` — `[Stage 1 · Physics ①]` 근적외선 파장 물리(`905nm` · `1550nm`)와 레이저 유도 방출(`Stimulated Emission`)

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.3–21 / YouTube Lecture 15
- **슬라이드 역할 (`Stage 1 · 물리 법칙 ①`)**: 수백 `GHz` 전파에서 수백 `THz` 근적외선 광학 영역으로 올라오면서 얻게 되는 짧은 파장의 이점과, 일반 조명과 구별되는 레이저 광원의 결맞음(`coherence`) 생성 물리를 설명
- **다룰 핵심 기술 내용**:
  1. **LiDAR (`Light Detection and Ranging`)의 기본 동작 원리와 파장 영역**:
     - 원리는 Radar와 동일한 왕복 비행 시간 측정($R = c\tau / 2$)이나, 주파수가 수백 `THz`(파장 $\lambda \approx 905\,\text{nm}, 1550\,\text{nm}$)로 `77GHz` Radar($\lambda \approx 3.9\,\text{mm}$)보다 **파장이 약 2,500배 짧다**.
     - 짧은 파장 덕분에 작은 광학 렌즈만으로도 빛을 매우 좁은 빔으로 모을 수 있어 복잡한 배열 신호처리 없이도 `0.05°` 수준의 압도적 각도 분해능을 달성한다.
     - 대기 중 수증기·산소 흡수 창과 소자 성숙도에 따라 상용 차량용 LiDAR는 **`905nm`**와 **`1550nm`** 두 근적외선(`NIR`) 파장으로 수렴했다(`850nm`는 빠르게 퇴조).
  2. **레이저(`Laser`)의 3대 구성 요소와 유도 방출(`Stimulated Emission`) 물리**:
     - 레이저 발진을 위해서는 ① 양 끝 반사 거울로 피드백 공진을 만드는 **광 공진기(`optical cavity`)**, ② 빛을 증폭하는 **이득 매질(`gain medium`)**, ③ 에너지를 공급하는 전기적/광학적 **펌프(`pump`)**가 필요하다.
     - **3단계 원자 에너지 전이 과정**: 펌프 에너지 흡수로 전자가 들뜬 상태(`excited state`)로 올라간 뒤, 일부 전자가 무작위로 바닥 상태로 떨어지며 광자를 내는 **자연 방출(`spontaneous emission`)**이 일어나고, 이 광자가 다른 들뜬 전자를 자극해 **주파수·위상(`phase`)·진행 방향·편광이 원본 광자와 완벽히 동일한 쌍둥이 광자를 연쇄 방출하는 유도 방출(`stimulated emission`, 완전한 `coherence`)**을 일으킨다.
  3. **공진기 종모드(`Longitudinal Modes`)와 발진 임계 조건**:
     - 공진기 길이 $L$을 한 바퀴 왕복한 뒤 위상이 보강 간섭을 이루는 파장($L = k \lambda_{\text{eff}} / 2$)만 공진 모드로 살아남으며, 매질 광학 이득이 공진기 손실보다 큰 모드만 실제 레이저로 발진한다(이득 매질 대역 제어로 단일 종모드 구현).
     - 주입 전류가 임계값($I_{\text{th}}$, 온도에 따라 증가) 미만일 때는 일반 `LED`처럼 넓은 스펙트럼·넓은 퍼짐각을 내지만, **$I > I_{\text{th}}$를 넘는 순간 레이저 발진**이 일어나며 고효율·초협대역 스펙트럼·좁은 지향성 빔을 출력한다.
- **Three.js 3D 씬 구성 및 인터랙션**:
  - 양쪽 반사 거울(`HR 반사경` ~ `부분 반사경`)로 이루어진 3D 광 공진기(`optical cavity`) 내부에서 펌프 전류 슬라이더($I < I_{\text{th}}$ `LED 모드` ↔ $I > I_{\text{th}}$ `Lasing 모드`)를 올리면, 무질서하던 자연 방출 광자들이 위상·방향이 일치하는 정상파(`standing wave` 종모드 $L = k\lambda/2$)와 고지향성 레이저 빔으로 전이되며, 파장 선택(`905nm` vs `1550nm`) 시 실제 파장비에 맞춰 **`1550nm`는 더 긴 파장(낮은 종모드 수 $k$), `905nm`는 더 짧은 파장(높은 종모드 수 $k$)**으로 공진기 정상파가 렌더링된다.
- **심화 원리 · 수식 레이어 (`[심화 원리 · 수식]` 드로어)**:
  - 공진기 종모드 조건식 $L = k\lambda_{\text{eff}}/2$, 이득 프로파일 vs 공진기 손실 스펙트럼 다이어그램, `SLD` 광출력-전류($L$-$I$) 및 온도별 $I_{\text{th}}$ 특성 곡선 수록.

---

### Slide `#13` — `[Stage 1 · Physics ②]` `Gaussian Beam` 전파 광학과 `Thin Lens` 파면 변환 물리

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.27–44 / YouTube Lecture 16
- **슬라이드 역할 (`Stage 1 · 물리 법칙 ②`)**: 물리적으로 실재하는 레이저 빔이 왜 무한히 가는 직선 광선으로 유지되지 않고 수렴 후 발산하는지 **근축 파동 방정식(`Gaussian Beam`)**으로 규명하고, 렌즈를 통한 파면 곡률 변환 법칙 도출
- **다룰 핵심 기술 내용**:
  1. **근축 파동 근사(`Paraxial Wave Approximation`)와 기본 `Gaussian Beam`**:
     - 이상적인 무한 평면파는 물리적으로 실현 불가능하며, 실제 집속된 레이저 빔은 진행 축 $z$ 방향으로 천천히 변하는 복소 포락선 $u(x,y,z)$를 갖는 근축 파동 해인 **`Gaussian beam`**을 따른다.
     - 빔이 가장 잘록한 초점 지점($z=0$)의 반경을 **`beam waist` ($w_0$, 진폭이 축 중심의 $1/e$로 떨어지는 반경)**라 하며, 이 지점에서 파면(`phase front`)은 평평하고 단면 진폭 분포는 가우시안 함수를 따른다.
  2. **`Gaussian Beam`의 공간 전파 핵심 물리량 3가지**:
     - **거리 $z$에서의 빔 반경**: $w(z) = w_0 \sqrt{1 + \left(\frac{\lambda z}{\pi w_0^2}\right)^2}$ — 전파할수록 쌍곡선 형태로 폭이 넓어진다.
     - **초점 심도(`Confocal Parameter` / `Rayleigh Range`, $z_R$)**: 빔 단면적이 최소 면적의 2배($w(z_R) = \sqrt{2}w_0$) 이내로 유지되는 축 방향 거리 **$z_R = \frac{\pi w_0^2}{\lambda} = b$** ($w_0$의 제곱에 비례).
     - **원거리 빔 발산각(`Beam Divergence Angle`, $\theta_d$)**: $z \gg z_R$ 영역에서의 퍼짐 각도 **$\theta_d \approx \frac{\lambda}{\pi w_0}$** — **`beam waist` $w_0$와 발산각 $\theta_d$는 서로 반비례**하며, 기본 `Gaussian beam`은 물리적으로 가능한 최소의 $w_0 \cdot \theta_d$ 곱을 갖는다.
  3. **복소 `q-Parameter`와 `Thin Lens`에 의한 `Gaussian Beam` 변환**:
     - 거리와 레일리 길이를 하나로 묶은 복소 파라미터 $q = z + jb$ ($\frac{1}{q} = \frac{1}{R(z)} - j\frac{\lambda}{\pi w^2(z)}$)를 정의하면, 초점거리 $f$인 얇은 렌즈(`thin lens`, $\frac{1}{f} = (n-1)(\frac{1}{R_{L1}}-\frac{1}{R_{L2}})$) 통과 전후의 빔 변환은 단순한 대수식 **$\frac{1}{q_2} = \frac{1}{q_1} - \frac{1}{f}$** 로 완벽히 기술된다.
     - 입사 `beam waist` $w_{0,1}$을 렌즈의 앞쪽 초점면($d_1 = f$)에 정확히 일치시키면 출사 빔의 발산각이 최소화(**`collimation`**)되며, 변환된 새 `beam waist`는 $w_{0,2} = \frac{\lambda f}{\pi w_{0,1}}$ (즉 설계 초점거리 **$f = \frac{\pi w_{0,1} w_{0,2}}{\lambda}$**)로 결정된다.
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Gaussian Beam Wavefront & Lens Transformation Bench`)**:
  - 3D 광축($z$축)을 따라 수렴했다가 퍼져 나가는 반투명 `Gaussian beam` 쌍곡면 포락선($w(z)$), 내부의 3D 가우시안 세기 종 모양 프로파일, 그리고 위치마다 곡률이 변하는 등위상 파면(`curved phase fronts` $R(z)$)을 입체 시각화한다.
  - 광축 위에 얇은 렌즈를 배치하고 렌즈 위치 $d_1$ 및 초점거리 $f$ 슬라이더를 조절하면 $1/q_2 = 1/q_1 - 1/f$ 수식에 따라 렌즈 통과 후 빔 허리 $w_{0,2}$와 레일리 구간 $z_R$이 실시간 변환된다.
- **심화 원리 · 수식 레이어**:
  - 구면파 테일러 근사로부터의 `Gaussian beam` 유도식, $w(z)$ · $R(z)$ · $z_R$ · $\theta_d$ 전체 수식, `1550nm` 광섬유 레이저($w_{0,1}=5.2\,\mu\text{m} \rightarrow w_{0,2}=3.5\,\text{mm}$)용 $f = 36.9\,\text{mm}$ `collimating lens` 설계 계산 예제([ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.43) 수록.

---

### Slide `#14` — `[Stage 2 · Hardware & Transducer ①]` 반도체 레이저 광원(`EEL` · `VCSEL`)과 빔 조명·스캐닝 하드웨어

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.20, p.22–26, p.50–55 / YouTube Lecture 15, 16
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ①`)**: 전기 에너지를 레이저 광자로 바꾸는 반도체 송신 소자(`SLD`)와, 생성된 레이저를 3차원 주행 공간 전체로 배분·조향하는 조명 및 빔 스캐닝 하드웨어 구조 비교
- **다룰 핵심 기술 내용**:
  1. **차량용 반도체 레이저 다이오드(`SLD`: `EEL` vs `VCSEL`)**:
     - 근적외선 대역 이득 매질로 `InGaAsP` 등의 화합물 반도체를 주로 사용하며 두 가지 칩 구조로 나뉜다:
       - **`EEL` (Edge-Emitting Laser)**: 웨이퍼 수평 방향 공진기 측면으로 발광. 가격이 저렴하고 고출력 펄스에 널리 쓰여 왔으나 비대칭 타원 빔 프로파일과 온도 민감성이 있다.
       - **`VCSEL` (Vertical-Cavity Surface-Emitting Laser)**: 웨이퍼 표면에 수직으로 발광. `EEL`보다 비싸지만 **우수한 온도 안정성, 대칭적인 원형 출력 빔 프로파일, 웨이퍼 단위의 2차원 대량 어레이 집적·패키징 용이성** 덕분에 채택이 급증하고 있다.
  2. **장면 조명 아키텍처 (`Flash LiDAR` vs `Scanning LiDAR`)**:
     - **`Flash LiDAR`**: `VCSEL` 어레이 등으로 넓은 확산 레이저 빔을 한 번에 터뜨려 장면 전체를 동시에 비추고, 카메라처럼 2차원 광검출기 배열(`PD array`)로 픽셀별 `ToF`를 동시 수신한다.
     - **`Scanning LiDAR`**: 렌즈로 시준된 아주 좁은 레이저 빔을 스캐너로 공간상에서 순차 조향하며 단일(또는 소수 배열) 광검출기로 각 지점의 `ToF`를 측정한다(자율주행 차량의 주류).
  3. **빔 스캐닝 하드웨어 분류 (`Mechanical` vs `Solid-State`)**:
     - **기계식 스캐너(`Mechanical Beam Scanning` — 현재 양산 주류)**:
       - `Rotating Frame Multi-Beam Scanner`: 수직 적층된 다수의 레이저/검출기 쌍을 모터로 통째 회전시켜 **유일하게 수평 `360° FOV`**를 제공하나, 정밀 광축 정렬 비용이 매우 비싸다.
       - `Risley Prisms`: 서로 다른 속도로 회전하는 두 개의 쐐기형 프리즘 굴절을 이용해 꽃무늬(로제트) 스캔 패턴 형성(비균일 밀도 단점).
       - `Galvanometer` / `Polygon Mirror` / 정전식 미러 스캐너.
     - **고체형 스캐너(`Solid-State Beam Scanning` — 대형 가동 부품 제거, 차세대 핵심)**:
       - **`MEMS Mirror Array`**: 칩 위의 미세 거울을 롤·피치 2축 구동하여 반사각 조향.
       - **`Optical Phased Array (OPA)`**: Radar의 위상배열(`TXBF`)과 동일한 원리로 다수의 나노 광 도파로 위상을 전자적으로 제어해 거울 없이 빛을 조향하는 궁극의 완전 고체형 기술(액정 배열 `Liquid Crystal`, 전기광학 `Electro-Optical` 스캐너와 함께 활발히 개발 중).
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Illumination & Scanner Hardware Showcase`)**:
  - 4가지 대표 하드웨어 탭 **`[1. Flash LiDAR (VCSEL Array)]`** / **`[2. 360° Spinning Multi-Beam]`** / **`[3. Risley Dual Prisms]`** / **`[4. Solid-State MEMS & OPA]`** 전환 시, 각 스캐너의 3D 광기계/반도체 기구물이 동작하면서 전방 3D 타겟 벽면에 찍히는 고유한 실시간 레이저 주사 궤적(전체 동시 점등 / 수평 다채널 평행선 / 꽃무늬 로제트 곡선 / 라스터 및 전자식 위상 조향 패턴)을 시연한다.
- **심화 원리 · 수식 레이어**:
  - `EEL` vs `VCSEL` 적층 단면 구조 비교 및 기계식·고체형 스캐닝 기법별 특징 요약표 수록.

---

### Slide `#15` — `[Stage 2 · Hardware & Transducer ②]` 반도체 광검출 소자(`PIN` · `APD` · `SPAD`)와 `TIA` 프론트엔드 회로

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.56–77 / YouTube Lecture 17
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ②`)**: 돌아온 미약한 레이저 광자(`photon`)를 전류로 바꾸는 반도체 포토다이오드의 내부 물리와 3가지 역바이어스 증폭 모드, 그리고 속도와 선형성을 동시에 확보하는 `TIA` 아날로그 프론트엔드 회로를 해부
- **다룰 핵심 기술 내용**:
  1. **`PIN Semiconductor Photodiode` 동작 원리와 핵심 지표**:
     - `P`형과 `N`형 반도체 사이에 넓은 진성(`Intrinsic`) 공핍 영역을 둔 구조로, 밴드갭 에너지 이상의 광자($E_p = hf \ge \Delta E$)가 흡수되면 전자-정공 쌍이 생성되어 내부 전기장에 의해 광전류 $I_p$로 쓸려 나간다.
     - **양자 효율(`Quantum Efficiency`, $\eta_Q$)**: 입사 광자 수 대비 전류에 기여하는 전자 수 비율 $\eta_Q = (1-R)\xi(1 - e^{-\alpha d})$ (`InGaAsP`는 `905nm`/`1550nm` 모두 높은 흡수 계수 보유).
     - **응답도(`Responsivity`, $R$)**: 단위 광전력당 생성 광전류 $I_p = R P$, **$R = \eta_Q \frac{e}{hf} = \eta_Q \frac{\lambda[\mu\text{m}]}{1.24}$ ($\text{A/W}$)** → 광검출기는 전력이 아닌 '광자 개수'에 반응하므로 **파장 $\lambda$가 길수록 동일 광전력당 광자 수가 많아 응답도 $R$이 증가**한다.
     - **암전류(`Dark Current`, $I_s$)와 접합 커패시턴스($C$)**: 빛이 없어도 흐르는 열적 누설 전류 $I_s$가 최소 감지 광전력 $P_{\min} = I_s / R$을 제한한다. 소자에 **역바이어스($V_d < 0$)**를 걸면 공핍층 두께 $W$가 넓어져 기생 커패시턴스 $C = \epsilon_0 \epsilon_r \frac{A}{W}$ 가 감소하고 응답 대역폭($\text{BW} \sim \frac{1}{RC}$)이 향상된다(단, 과도한 초과 대역폭은 잡음을 키우므로 신호 대역폭에 맞춘 최적화가 중요).
  2. **포토다이오드 3대 역바이어스 동작 영역 비교**:
     - **`Photoconductive Regime` (일반 `PIN`)**: 중·저 역바이어스 영역. 응답도 $R \sim 1$, 입사 광전력 $P$에 완전히 **선형 비례**하는 전류 출력(`Coherent LiDAR` 등에 적합).
     - **`Nonlinear Regime` (`APD`: Avalanche Photodiode)**: 항복 전압($V_{\text{BD}}$) 직전의 고전압 역바이어스 인가. 가속된 전자가 연쇄 충돌 이온화(`impact ionization`)를 일으켜 **$R \sim 100$배 내부 이득** 달성.
     - **`Geiger-Mode Regime` (`SPAD`: Single-Photon Avalanche Diode)**: 항복 전압을 넘어선 극한 역바이어스 인가. **단 하나의 광자 흡수만으로도 거대한 눈사태 항복 방전이 트리거**되는 디지털 스위치형 초고감도 소자.
  3. **`TIA` (Trans-Impedance Amplifier) 프론트엔드 회로**:
     - 고이득 연산증폭기(`OpAmp`, 이득 $A$)와 귀환 저항 $R_F$로 구성되어 포토다이오드 양단을 이상적인 고정 역바이어스($V_{\text{bias}} < 0$)로 유지하면서 광전류를 선형 출력 전압 **$V_{\text{out}} = -I_d R_F = -R R_F P$** 로 변환한다.
     - **결정적 회로 이점**: 연산증폭기 부귀환 효과로 인해 입력단 유효 시정수가 줄어들어, 단순 저항 부하 방식 대비 **검출기 3-dB 대역폭이 $(A + 1)$배 넓어진다**($f_{3\text{dB}} = \frac{A+1}{2\pi R_F C}$; 실제 주파수 의존 이득 $A(\omega)$에서의 발진을 막기 위해 안정화 귀환 커패시터 $C_F$ 병렬 추가).
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Semiconductor Depletion Layer & TIA Circuit Lab`)**:
  - **좌측 3D 반도체 접합 단면 뷰**: 역바이어스 전압 슬라이더를 `[PIN 선형 영역]` → `[APD 눈사태 증배 영역]` → `[SPAD 단일광자 가이거 영역]`으로 높이면 공핍층 폭 $W$가 넓어지고, 입사된 단일/소수 광자가 만드는 전자-정공 증배(1배 → 수십 배 연쇄 눈사태 → 전면 항복 방전)와 `I-V` 특성 곡선 위 동작점이 실시간 변화한다.
  - **우측 `PD + TIA` 회로 및 주파수 응답 보드**: 귀환 저항 $R_F$ 조작에 따른 이득(감도) 변화와 `TIA` 적용 시 $(A+1)$배 확장되는 저역통과 주파수 응답 곡선 $|H(\omega)|$를 함께 표시한다.
- **심화 원리 · 수식 레이어**:
  - 포토다이오드 쇼클리 `I-V` 방정식 $I_d = I_s(e^{|e|V_d / k_B T} - 1) - I_p$, 소신호 교류 등가회로 기반 `TIA` 전달함수 $H(\omega) = \frac{V_{\text{out}}}{P}$ 및 안정화 커패시터 $C_F$ 포함 고차 전달함수 수록.

---

### Slide `#16` — `[Stage 2 · Hardware & Transducer ③]` 수신기 2대 패러다임: `Direct Detection` vs `Coherent Detection` (`Balanced I/Q`)

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.78–99 / YouTube Lecture 17
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ③`)**: *"200 THz로 너무 빠르게 진동하는 빛을 포토다이오드로 읽을 때, 왜 기존 1세대 LiDAR(`Direct Detection`)는 속도를 못 재고 대낮 햇빛에 약한데, 차세대 2세대 LiDAR(`Coherent Detection`)는 어떻게 미약한 반사광을 수백 배 증폭하면서 즉각 속도(`Doppler`)까지 살려내는가?"*라는 핵심 인과관계를 한눈에 직관적으로 대조
- **다룰 핵심 기술 내용**:
  1. **문제의 출발점 & `1세대 Direct Detection` (밝기 직접 검출)의 3가지 한계**:
     - 포토다이오드는 1초에 200조 번(`200 THz`) 흔들리는 빛의 전기장 진동을 직접 따라가지 못한다. 따라서 타겟 반사광 $E_{RX}$를 곧바로 단일 `APD`/`SPAD`에 넣는 `Direct Detection`(주로 `Bistatic`)은 오직 **순간 밝기 포락선($P(t) \propto \|E_{RX}\|^2$)** 만 전류 펄스로 바꾼다.
     - **직관적 한계 ① (위상·속도 증발)**: 제곱 검파 과정에서 반송파 위상과 차량 이동 `Doppler` 항($|e^{j2\pi f_d t}|^2 = 1$)이 완전히 사라져, 타겟이 다가오든 멀어지든 동일한 펄스 봉우리만 나오므로 **즉각 속도($v_r$)를 측정할 수 없다**.
     - **직관적 한계 ② (대낮 태양광·배경광 취약)**: 강한 외부 태양광이나 타 LiDAR 빛이 함께 들어오면 내 신호와 구분 없이 밝기가 합산되어 **노이즈 바닥이 치솟고 원거리 미약한 에코가 묻힌다**.
     - **직관적 한계 ③ (수신 전력 자체에만 의존)**: 신호 크기가 미약한 $P_{RX}$ 자체에만 비례하므로 고전압 눈사태 증배(`APD`/`SPAD`)에 의존해야 한다.
  2. **`2세대 Coherent Detection`의 돌파구 ① — 내부 기준 레이저(`LO`)와의 '맥놀이(`Beat`) 간섭 증폭'**:
     - 연속파(`FMCW`/`PMCW`) 레이저의 일부를 쪼개 만든 **강력한 내부 기준광 `Local Oscillator` ($E_{LO}$)** 와 미약한 타겟 반사광 $E_{RX}$를 광 커플러에서 먼저 합쳐 간섭시킨다(주로 `Monostatic`).
     - 두 빛이 합쳐져 제곱($|E_{RX} + E_{LO}|^2$)되면 **간섭 교차항 $2|E_{LO}||E_{RX}|\cos(2\pi f_{\text{beat}}t + \Delta\phi)$** 가 생겨 두 가지 마법이 일어난다:
       - **200 THz → MHz 하향 변환 & 위상·속도 부활**: 두 빛의 주파수 차이만큼 천천히 출렁이는 **맥놀이 정현파**가 되어 일반 전자회로(`ADC`)가 위상과 **`Doppler` 속도($v_r$)** 를 그대로 읽는다.
       - **무잡음 `LO` 광학 증폭(`Optical Gain`)**: 신호 진폭이 $|E_{RX}|^2$이 아니라 **$|E_{LO}| \cdot |E_{RX}|$** 에 비례하므로, 내부 기준광 $E_{LO}$ 출력만 키워도 열잡음 증가 없이 250m 밖 미약한 반사 에코가 잡음 바닥 위로 거대하게 증폭된다!
  3. **`2세대 Coherent Detection`의 돌파구 ② — `Balanced Photodiode` 차동 노이즈 상쇄 & `90° Optical Hybrid` `I/Q` 복원**:
     - **`Balanced Photodiode` (`PD+ ⊖ PD-` 차동 상쇄)**: $2\times 2$ 커플러의 두 출력 전류를 서로 빼면($I_+ - I_-$), 양쪽에 똑같이 들어온 **거대한 직류 성분($I_{DC}$)과 비간섭성 대낮 태양광 노이즈는 `0`으로 깨끗이 지워지고** 반대로 간섭한 순수 맥놀이 신호만 **2배**로 살아남는다.
     - **`90° Optical Hybrid` (`I/Q` 복소 수신기)**: $0^\circ$(`I`, $\cos$)와 $90^\circ$(`Q`, $\sin$) 두 쌍의 `Balanced PD`로 복소 신호 $s_{cr}(t) = I(t) + jQ(t) = \kappa s(t-\tau)e^{j2\pi f_d t}$ 를 합성하여, **타겟이 다가오는지(`+f_d`, 반시계 회전) 멀어지는지(`-f_d`, 시계 회전) 속도 부호까지 RF Radar와 100% 동일하게 복원**한다.
- **Three.js 3D 씬 구성 및 인터랙션 (`3-Stage Live Signal Scope + Connected 3D Optical Receiver Bench`)**:
  - **상단 3단계 실시간 신호 비교 오실로스코프 보드 (`① 입력 광신호` → `② 포토다이오드 물리 작용` → `③ 최종 ADC 입력 파형 & 획득 정보`)** 와 **하단 좌→우 연결형 3D 광학 벤치**를 상하 세트로 배치한다.
  - **인터랙티브 조작**:
    - **`[1. Direct Detection]` ↔ `[2. Coherent Balanced I/Q]` 전환**: 단일 렌즈+`APD` 밝기 검출 벤치와 `E_RX + E_LO` → `90° Optical Hybrid` → `Balanced PD (⊖ 차동 상쇄)` → `3D I+jQ 복소 맥놀이 나선` 벤치를 즉시 비교한다.
    - **`[☀ 대낮 태양광 노이즈 ON/OFF]`**: `Direct`에서는 태양광 광자가 유입되어 노이즈 바닥이 치솟고 약한 에코가 묻히는 반면, `Coherent`에서는 `Balanced PD (I_+ - I_-)` 차동 노드에서 태양광·DC 성분이 상쇄되어 깨끗한 정현파가 유지됨을 실시간 확인한다.
    - **`타겟 이동 속도 (`접근 +25m/s` / `정지 0m/s` / `이탈 -25m/s`)`**: `Direct`에서는 속도를 바꿔도 출력 펄스 파형이 전혀 변하지 않지만(`속도 소실`), `Coherent`에서는 `I/Q` 맥놀이 주파수와 3D 복소 나선·위상자의 회전 방향이 즉시 바뀜(`속도·방향 복원`)을 확인한다.
    - **`LO 기준광 증폭` 슬라이더**: `E_LO` 세기를 높일 때 미약한 반사 에코의 맥놀이 진폭이 `∝ |E_LO||E_RX|`로 커지는 무잡음 증폭 원리를 체험한다.
- **심화 원리 · 수식 레이어**:
  - 직접 검출 전력 적분식($\|E_{RX}\|^2$에서 $f_d$ 소거 증명), $|E_{RX} \pm E_{LO}|^2$ 전개 및 `Balanced PD` 차전류($I_+ - I_-$)에서의 $I_{DC}$·배경광 상쇄와 $2|E_{LO}||E_{RX}|$ 증폭 유도식, `90° Optical Hybrid` `I + jQ` 복소 신호 수식 및 최신 자율주행 LiDAR 대표 사양(`Monostatic` vs `Bistatic`, `~400m`, `0.05°`) 수록.

---

### Slide `#17` — `[Stage 3 · DSP Pipeline ①]` 거리 및 속도 추정: `Direct Leading-Edge / Multi-Echo` vs `Coherent Triangular FMCW`

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.100–119 / YouTube Lecture 18
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ①`)**: 앞선 두 수신 하드웨어로부터 `ADC`를 거쳐 들어온 디지털 파형에서 각각 어떻게 정밀 거리(`cm` 단위)와 다중 반사 에코, 그리고 초고속 광 `Doppler` 속도를 계산해내는지 핵심 `DSP` 알고리즘 비교
- **다룰 핵심 기술 내용**:
  1. **`Direct Detection LiDAR` 거리 추정 알고리즘 (`Leading-Edge` & `Multi-Echo`)**:
     - 눈 안전 한계(`MPE`) 아래에서 높은 첨두 전력을 갖는 수 나노초(`3~10ns`) 가우시안 펄스를 주기 `T_PRI`마다 송신하고 다음 펄스 전까지 대기하는 시간 분할(`TDM`) 방식으로 동작한다.
     - **`Leading-Edge Detection` 및 파형 피팅**: 진폭 변화에 둔감하도록 최대 세기의 절반 지점(`half-max`)을 펄스 앞전(`leading edge` $\tau_0, \tau_e$)으로 잡아 $R = c(\tau_e - \tau_0)/2$ 를 계산한다. `ADC` 샘플 간격 $T_s$에 의한 기본 분해능($c T_s / 2$)을 뛰어넘기 위해 `DSP`에서 알려진 송신 가우시안 펄스 모형을 이산 샘플 $s_{pd}[n]$에 **곡선 피팅(`pulse shape fitting`)**하여 서브 샘플 정밀도로 $\hat{\tau}_e$를 추정한다.
     - **`Multi-Echo` 검출**: 단일 레이저 빔이 반투명 유리창·안개 물방울을 일부 투과하거나 나뭇잎 가장자리에 반쯤 걸칠 때 하나의 발사 각도에서 **2~3개의 연속 반사 에코 펄스**가 들어오며, 이를 모두 검출해 전방 반투명 매질 너머의 실제 객체까지 함께 복원한다.
  2. **`Coherent FMCW LiDAR` 거리 · 속도 동시 추정 알고리즘 (`Triangular Chirp` Dual-FFT)**:
     - **Radar와의 결정적 차이 — 거대한 광학 `Doppler` 변이**: 파장 $\lambda = 1550\,\text{nm}$에서는 상대 속도 $v_r = 45\,\text{m/s}$ 일 때 `Doppler` 변이가 무려 **$f_d = -\frac{2v_r}{\lambda} \approx -58.06\,\text{MHz}$** (`77GHz` Radar의 `-23.1kHz` 대비 약 2,500배!)에 달한다. 따라서 Radar처럼 단일 `chirp`에서 $f_d$를 무시할 수 없으며 거리와 속도를 반드시 **결합 추정(`joint estimation`)**해야 한다(반면 빔이 매우 좁아 한 번의 `chirp`에는 보통 단일 타겟 에코만 들어옴).
     - **삼각파 `Chirp` (`Triangular Chirp`) 해법**: 전반부 상승 구간(`up-chirp`, $0 \le t < T/2$, 기울기 $+b$)과 후반부 하강 구간(`down-chirp`, $T/2 \le t < T$, 기울기 $-b$)으로 구성된 대칭 삼각파 주파수 변조를 사용하고, 송신 `chirp`을 그대로 `LO`로 인가한다.
     - 코히어런트 수신기 출력의 전반부 주파수 **$\Delta f_1 = f_d - b\tau$** 와 후반부 주파수 **$\Delta f_2 = f_d + b\tau$** 를 각각 **두 번의 1D `FFT`** 피크($\hat{k}_1, \hat{k}_2$)로 구한 뒤 연립 방정식을 풀면, **차이로부터 거리 $R = \frac{c(\Delta\hat{f}_2 - \Delta\hat{f}_1)}{4b}$**, **합으로부터 즉각 시선 속도 $v_r = \frac{\lambda(\Delta\hat{f}_2 + \Delta\hat{f}_1)}{4}$** 가 한 주기 안에 동시에 분리 산출된다!
     - *(연구 동향)* `PMCW Coherent LiDAR`는 `BPSK` `MLS` 코드 순환 상관과 GPS식 2차원 `Doppler` 주파수 탐색/특수 부호를 결합하는 방향으로 연구 중이다.
- **Three.js 3D 씬 구성 및 인터랙션**:
  - **[모드 1: `Direct Pulse Fitting & Multi-Echo`]** 3D 레이저 펄스가 유리창(1st echo)과 나뭇잎(2nd echo)을 지나 뒤쪽 차량(3rd echo)에 맞는 공간 뷰 + 수신 `ADC` 샘플 점 위에 가우시안 곡선 피팅으로 정밀 `leading edge` $\hat{\tau}_e$를 찾는 파형 창 연동.
  - **[모드 2: `Coherent Triangular FMCW Up/Down FFT`]** 타겟 거리 $R$과 속도 $v_r$ 슬라이더를 움직일 때 삼각파 `TX` vs `RX` 주파수 곡선이 시간($\tau$) 및 주파수($f_d$) 축으로 동시에 평행이동하며, `Up-Chirp FFT`($\Delta f_1$)와 `Down-Chirp FFT`($\Delta f_2$) 두 스펙트럼 피크의 합·차 연산으로 $(R, v_r)$이 즉시 복원되는 인터랙티브 실험실.
- **심화 원리 · 수식 레이어**:
  - `1550nm` vs `77GHz` `Doppler` 크기 정량 비교, 삼각파 `FMCW` 전반부/후반부 복소 위상 전개 및 $R, v_r$ 유도식, `PMCW` 상관 수식 수록.

---

### Slide `#18` — `[Stage 3 · DSP Pipeline ②]` 기하학적 도달 각도(`DOA`) 매핑과 End-to-End 3D/4D `Point Cloud` 생성

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.120–125 / YouTube Lecture 18
- **전체 `LiDAR DSP` 병렬 파이프라인 추적 바(`#17~#18` 공통 2-트랙 분기 블록도)**: `Direct ToF`와 `Coherent FMCW`를 순차적 직렬 단계로 오해하지 않도록 **`[NIR 레이저 수광] ⑂ (택 1 병렬 분기)`** 구조 — **상단 `방식 A (Direct ToF)`: `[#16A 단일 APD/SPAD·TIA] → [#17A Multi-Echo ToF 피팅(R)]`** 및 **하단 `방식 B (Coherent FMCW)`: `[#16B LO 간섭·Balanced I/Q] → [#17B 삼각파 FMCW Dual-FFT(R, v_r)]`** 가 **`⑃→ [#18 공통 광학 스캐너 기하 DOA 매핑] ⑂`** 을 거쳐 각각 **`[#18 출력 A: 3D Point Cloud]`** / **`[#18 출력 B: 4D Point Cloud]`** 로 나뉘는 병렬 블록도를 상단에 표시한다.
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ② — 파이프라인 완성`)**: 복잡한 배열 `FFT`가 필요했던 Radar와 달리 LiDAR에서는 왜 `DOA` 추정이 직관적인 광학·기구 기하 변환으로 해결되는지 세 가지 방식별로 정리하고 전체 `LiDAR DSP` 파이프라인을 완성
- **다룰 핵심 기술 내용**:
  1. **왜 LiDAR의 `DOA` 추정은 거의 별도의 신호처리가 필요 없는가**:
     - 나노미터급 파장을 렌즈로 시준한 `Gaussian beam` 자체가 이미 바늘처럼 좁은 단일 방향($0.05^\circ$)만 가리키거나 렌즈를 통해 픽셀과 1:1 매핑되므로, 수신 파형의 위상 배열 연산 없이 **광학/스캐너 기구 상태가 곧바로 타겟 방향 $(\theta, \phi)$**가 된다.
  2. **조명·스캐닝 구조별 `DOA` $(\theta, \phi)$ 산출 방식**:
     - **`Flash LiDAR`의 `DOA`**: 2차원 검출기 배열의 각 픽셀 $i$는 고유한 고정 방향 $(\theta_i, \phi_i)$에 대응한다(단순 렌즈에서는 픽셀 중심과 개구 중심을 잇는 주광선 `chief ray` 각도, 복합 렌즈계에서는 사전 광선 추적 `ray-tracing` 룩업 테이블 사용).
     - **다중 빔 회전식(`Spinning`) LiDAR의 `DOA`**: 수직으로 쌓인 레이저/검출기 쌍 각각의 렌즈 대비 높이가 고정 고도각 $\phi_i$를 결정하고, 회전 모터의 엔코더 각도가 실시간 수평 방위각 $\theta$(`0°~360°`)를 결정한다.
     - **일반 스캐닝(`MEMS` / `Risley` 등) LiDAR의 `DOA`**: 매 발사 시점의 스캐너 상태 변수(예: `MEMS` 평면 거울의 롤·피치 구동각, 이중 프리즘의 두 회전각)를 기구학적 반사·굴절 수학 모델에 대입하여 송신 빔 방향 $(\theta, \phi)$를 계산한다.
  3. **End-to-End `LiDAR DSP` 파이프라인 완성**:
     - `Direct Detection` 파이프라인: `ADC` 파형 → 노이즈 필터링 & 펄스 피팅 → 단일/다중 에코 `leading-edge` 거리 $R$ 및 반사 `intensity` 추출 → 스캐너/픽셀 $(\theta, \phi)$ 결합 → 3D `(x, y, z, intensity)` `point cloud` 출력.
     - `Coherent Detection` 파이프라인: `I/Q ADC` 복소 신호 → Up/Down 구간 분할 `FFT` & 피크 탐색 → 거리 $R$ 및 시선 속도 $v_r$ 동시 산출 → 스캐너 $(\theta, \phi)$ 결합 → **4D `(x, y, z, v_r)` 속도 포함 고밀도 `point cloud`** 출력.
- **Three.js 3D 씬 구성 및 인터랙션**:
  - 좌측에서 `[Flash Chief-Ray 매핑]` / `[Spinning Stack (θ 모터 + φ 수직 배열)]` / `[2축 MEMS 거울 법선 반사 모델]`을 선택해 광선 기하 각도 $(\theta, \phi)$가 정해지는 원리를 3D로 조작하고, 우측에서 `DSP` 블록을 거쳐 구면 좌표 $(R, \theta, \phi, [v_r])$가 실시간 3D/4D 차량·도로 `point cloud`로 조립되는 완성 파이프라인을 보여준다.
- **심화 원리 · 수식 레이어**:
  - 구면 좌표→직교 좌표 변환식 및 `Direct` vs `Coherent` End-to-End `LiDAR DSP` 파이프라인 전체 블록도([ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.125) 수록.

---

### Slide `#19` — `[Stage 4 · Tradeoffs]` LiDAR 핵심 설계 `Tradeoff` 종합: `Gaussian Beam` 시준 역설 · 파장(`905` vs `1550nm`) · 아키텍처

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.12–13, p.25–26, p.37, p.43, p.45, p.79–82, p.115 / YouTube Lecture 15, 16, 17, 18
- **슬라이드 역할 (`Stage 4 · 현실 도로의 한계 및 성능 Tradeoff ①`)**: LiDAR 광학·소자·파형 설계에서 엔지니어가 반드시 부딪히는 핵심 성능 상충 관계(`tradeoff`)들을 한자리에 모아 물리 수식과 직관으로 통합 해설
- **다룰 핵심 기술 내용**:
  1. **`Gaussian Beam` 시준(`Collimation`)의 역설 — 초기 빔 폭($w_0$) vs 장거리 공간 해상도**:
     - `point cloud`의 각도/공간 해상도는 타겟 거리에 맺히는 레이저 스팟 면적 $a = \pi w^2(z)$에 의해 결정된다.
     - 반도체 레이저나 광섬유에서 갓 나온 빔은 허리 반경이 수 $\mu\text{m}$로 매우 작지만, 발산각 $\theta_d = \frac{\lambda}{\pi w_0}$ 반비례 법칙 때문에 순식간에 퍼져버린다(예: `1550nm`, $w_0 = 5.2\,\mu\text{m}$ 빔은 불과 **`10m` 거리에서 지름 약 `1.9m`**로 거대하게 퍼져 스캐닝 불가능!).
     - **직관을 뒤집는 광학 결론**: `400m` 원거리에서 스팟 반경을 `50mm` 이하로 날카롭게 유지하려면, 오히려 송신부 `collimating lens`를 통해 **초기 출발 빔 반경 $w_0$를 `4mm` 이상으로 크게 넓혀서 쏴야 한다**(단, $w_0$를 키울수록 송수신 렌즈·스캐너 미러 구경도 함께 커져 소형화·고속 스캐닝 비용과 상충함!).
  2. **파장 선택 `Tradeoff` — `905nm` (현재 시장 주류) vs `1550nm` (고성능 차세대)**:
     - **눈 안전 한계(`MPE`: Maximum Permissible Exposure)와 최대 사거리**: `905nm` 근적외선은 안구 각막·수정체를 통과해 망막에 맺히므로 눈 안전 기준상 출력이 엄격히 제한되는 반면, **`1550nm`는 망막 도달 전 수분에 흡수되어 훨씬 높은 송신 출력이 허용**되므로 장거리 탐지에 압도적으로 유리하다.
     - **태양광 간섭 및 검출 효율**: 대기권 통과 태양 복사 에너지는 `1550nm` 대역에서 더 낮아 배경 광잡음이 적고, 광검출기 응답도($R \propto \lambda$) 역시 `1550nm`가 높다.
     - **비용 및 수분 흡수 단점**: `905nm`는 저가 실리콘(`Si`) 계열 검출기를 쓸 수 있고 물 흡수율이 낮아 우천/습기에 조금 더 유리한 반면, **`1550nm`는 고가의 `InGaAsP` 화합물 반도체 소자가 필수**이며 수분 흡수에 의한 감쇠가 더 크다.
  3. **조명(`Flash` vs `Scanning`) 및 검출(`Direct` vs `Coherent`) 아키텍처 `Tradeoff`**:
     - `Flash`(`~100fps` 고프레임률, 가동부 없음 ↔ 급격한 빔 에너지 분산으로 단거리 한계) vs `Scanning`(`100s of m` 장거리·고해상도 ↔ `<30fps` 낮은 프레임률, 스캐너 필요).
     - `Direct ToF`(단순·저비용 하드웨어, `T_PRI`가 $R_{\max}$와 초당 측정 횟수 $c/2R_{\max}$를 직접 제한 ↔ 속도 정보 부재) vs `Coherent FMCW`(즉각 4D 속도 측정, `LO` 증폭 고감도, 거리 해상도 $\Delta R_{\min} = \frac{c}{4B}$·속도 해상도 $v_{r,\min}=\frac{\lambda}{2T}$ ↔ 고복잡도 광학계·`DSP`, `ADC` 대역폭 $f_s/2$ 안에서 최대 거리와 최대 속도가 서로 결합 제한됨).
- **Three.js 3D 씬 구성 및 인터랙션 (`Gaussian Beam Collimation Paradox & 905/1550nm Tradeoff Lab`)**:
  - **상단 메인 실험 — `10m ~ 400m` 장거리 `Gaussian Beam` 스팟 비교기**: 사용자가 초기 `Beam Waist` $w_0$ 슬라이더(`5.2 µm [렌즈 없음]` ↔ `0.5 mm` ↔ `4.0 mm [최적 시준]`)를 조절하면, `400m` 끝 타겟 차량 위에 맺히는 3D 레이저 스팟 원 크기가 `수십 m 거대 블러`에서 `동전 크기 초정밀 스팟`으로 극적으로 줄어드는 역설을 실시간 확인한다.
  - **하단 비교 스위치 — `[905nm Direct ToF]` vs `[1550nm Coherent FMCW]`**: 안구 투과 경로(`MPE` 허용 전력 바), 태양광 배경 노이즈 레벨, 부품 비용, 사거리·속도 측정 유무 지표를 3D 인포그래픽으로 대조한다.
- **심화 원리 · 수식 레이어**:
  - 거리별 `w(z)` 비교 곡선([ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.45), `905nm` vs `1550nm` 6대 지표 비교표, `Coherent FMCW` 해상도 수식($\Delta R_{\min} = c/4B$, $v_{r,\min} = \lambda/2T$) 수록.

---

### Slide `#20` — `[Stage 4 · Real-World Challenges]` 현실 도로의 악천후 산란(`Mie Scattering`)·간섭 한계와 완전 고체형 LiDAR 전망

- **원본 레퍼런스**: [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.46–49, p.107, p.126–127 / YouTube Lecture 16, 18
- **슬라이드 역할 (`Stage 4 · 현실 도로의 한계 및 성능 Tradeoff ②`)**: 맑은 날 최고의 3D 매핑 성능을 내는 LiDAR가 왜 안개·비·눈·먼지와 직사광선 앞에서 취약해지는지 입자 산란 물리로 규명하고, 자율주행 상용화의 궁극적 목표인 고체형·코히어런트 통합 방향 제시
- **다룰 핵심 기술 내용**:
  1. **안개·강우·강설·먼지 속 대기 산란 물리 (`Rayleigh` vs `Mie` vs `Geometric Scattering`)**:
     - 대기 중 에어로졸·물방울 입자 직경 $D$와 센서 파장 $\lambda$의 비율에 따라 산란 거동이 나뉜다: ① $D \ll \lambda$: 약한 `Rayleigh scattering`(하늘의 푸른빛), ② **$D \sim \lambda$: 매우 강한 `Mie scattering`(구름·안개의 흰빛)**, ③ $D \gg \lambda$: `Geometric scattering`(무지개).
     - 실제 안개 입자 직경은 **$D \approx 10 \sim 50\,\mu\text{m}$** 이므로, `77GHz` Radar($\lambda = 3,900\,\mu\text{m} \gg D$)는 `Rayleigh` 영역에 놓여 안개를 거의 무시하고 투과하는 반면, **LiDAR($\lambda \approx 0.9 \sim 1.55\,\mu\text{m}$)는 정확히 `Mie scattering` 영역에 걸려 성능이 심각하게 저하**된다.
  2. **`Mie Scattering`이 유발하는 2중 성능 파괴 메커니즘**:
     - **① `SNR` 및 최대 탐지 거리 급감**: 진행하던 레이저 광자들이 안개 입자에 흡수·사방 산란되어 실제 전방 차량까지 도달했다가 돌아오는 광전력이 급격히 줄어든다.
     - **② 후방 산란에 의한 허상 오검출(`False Positive` Fog Clutter)**: 차량 바로 앞 안개 입자들에서 검출기 쪽으로 튕겨 돌아온 산란 광자들이 근거리 실제 장애물로 오인되어 센서 주변 허공에 짙은 거짓 `point cloud` 구름을 형성한다(`multi-echo` 및 고도화된 파형·필터링 알고리즘으로 제거해야 하나 난이도가 높음).
  3. **태양광/상호 간섭 · 스페클(`Speckle`) · 비용/내구성 한계와 미래 방향**:
     - 직접 검출 방식은 강한 태양광 배경 복사와 타 차량 LiDAR 펄스 간섭에 민감하며, 기계식 회전 구조는 높은 단가와 차량 진동/충격 내구성 한계를 안고 있다(코히어런트 방식에서는 거친 표면에 의한 광학 `speckle` 및 스캔 속도에 따른 정합 손실 관리 필요).
     - **LiDAR의 궁극적 진화 방향**: 실리콘 포토닉스 광 집적화(`Photonic Integration`)를 통한 저비용 **4D `Coherent (FMCW/PMCW) LiDAR`**(간섭 면역 + 악천후 신호처리 향상 + 속도 측정)와 **`Optical Phased Array (OPA)` 기반 완전 고체형(`Fully Solid-State`) LiDAR**의 결합.
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Fog Mie Scattering vs Radar Rayleigh Comparison & Solid-State Future`)**:
  - 3D 안개 도로 구간에서 안개 밀도 슬라이더(`맑음` → `박무` → `짙은 안개`)를 올리면, 미시 확대 인셋 뷰에서 $20\,\mu\text{m}$ 물방울에 부딪혀 사방으로 흩어지는 `1.55µm` 레이저 광자(`Mie scattering`)와 그대로 통과하는 `3.9mm` Radar 파동(`Rayleigh`)이 대비되고, 메인 도로 뷰에서는 전방 허공에 안개 오검출 `point cloud`가 생겨나는 실제 현상([ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.49 `VLP-32C` 사례 기반)과 `Multi-Echo / Coherent 필터링` 적용 효과를 시연한다.
- **심화 원리 · 수식 레이어**:
  - $D/\lambda$ 비율별 3대 산란 영역 분류, 안개 입자 대비 Radar vs LiDAR 정량 파장 비교, `Coherent` 감쇠 요인(`BPLO`·`speckle` 개념) 및 차세대 LiDAR 기술 로드맵 수록.

---

## 8. `[Act 3. 카메라 (Camera) — 기하광학 결상 물리부터 CMOS 픽셀·ISP 파이프라인까지]` 슬라이드별 상세 요구사항

> **Act 3 구성 흐름 (전 센서 공통 4단계 프레임워크 엄격 적용)**:
> 1. **`Stage 1. 물리 법칙 (Physics)` [`#21 ~ #22`]**: 수동형(`Passive`) 영상 형성 원리·무렌즈 블러 현상·노출(`Exposure` $H = E\cdot T$) 물리(`#21`) + 기하광학(`Geometrical Optics`)과 가우스 렌즈 결상 법칙($\frac{1}{s_i}+\frac{1}{s_o}=\frac{1}{f}$)(`#22`)
> 2. **`Stage 2. 하드웨어 및 검출 소자 (Hardware & Transducer)` [`#23 ~ #24`]**: 광학계 렌즈 하드웨어 변수(`focal length` $f$, `f-number` $N$)와 `CMOS` vs `CCD` 센서 아키텍처(`#23`) + `Microlens Array` · `Bayer RGGB CFA` · `3T CMOS APS` 픽셀 회로(`PIN PD` 커패시터 방전 + `MOSFET` + `ADC`)(`#24`)
> 3. **`Stage 3. 신호처리 파이프라인 (ISP Pipeline)` [`#25 ~ #26`]**: 원시 `Bayer mosaic`로부터 색상을 복원·보정하는 `Demosaicing` 및 `Auto White Balance (AWB)`(`#25`) + 다이나믹 레인지 압축(`Tone Mapping` · `Gamma Correction`) 및 `2D Convolution` 필터링(`Denoising` · `Sharpening`)(`#26`)
> 4. **`Stage 4. 현실 도로의 한계 및 성능 Tradeoff` [`#27 ~ #28`]**: 착란원(`CoC`)·피사계 심도(`DoF`) vs 조리개 밝기, `FOV` vs 배율, 저조도 `SNR` vs `Motion Blur` 광학 `tradeoff` 종합(`#27`) + 비전 전용 자율주행의 현실 한계(저조도·역광·악천후·`AWB`/`moiré` 오류·깊이 부재)와 특수 비전 센서(`Stereo` · `Thermal` · `DVS` · `SCAMP`)(`#28`)

---

### Slide `#21` — `[Stage 1 · Physics ①]` 수동형(`Passive`) 영상 형성 원리와 노출(`Exposure`)의 물리

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.2–12 / YouTube Lecture 19
- **슬라이드 역할 (`Stage 1 · 물리 법칙 ①`)**: 직접 에너지를 쏘지 않고 주변 빛으로부터 장면·관측자·매질 정보를 회수하는 이미징의 본질을 정의하고, 왜 렌즈 없이는 상이 맺힐 수 없는지 및 노출 에너지 법칙을 정립
- **다룰 핵심 기술 내용**:
  1. **수동형 비전 센싱(`Imaging`)이 담고 있는 정보**:
     - 카메라는 외부 광원(태양, 가로등, 전조등, 신호등)이 비추거나 방출한 빛으로부터 ① **장면 특성**(객체 정체·색상·반사율·움직임), ② **관측자(로봇/자차) 특성**(자기 이동 `ego-motion`, 자세 `orientation`), ③ **전파 매질 특성**(안개·비 산란 상태, 광원 종류)을 포착한다.
  2. **영상 형성의 제1원리 — "왜 렌즈 없이 이미지 센서만 두면 완전한 블러가 되는가"**:
     - 센서 앞에 광학계(렌즈)가 없으면, 피사체 표면의 모든 지점에서 사방으로 퍼져 나온 빛이 센서 위의 모든 픽셀에 무차별적으로 섞여 들어간다.
     - 결과적으로 모든 픽셀이 장면 전체 빛의 평균 적분값을 기록하여 형태를 전혀 알아볼 수 없는 균일한 단색 블러(`complete blur`)가 되며, 피사체 한 점의 광선들을 센서 평면의 대응되는 한 점으로 수렴시키는 광학계가 반드시 필요하다.
  3. **노출(`Exposure` $H$)의 물리 법칙**:
     - 이미지 센서 단위 면적에 도달하는 총 빛 에너지인 노출 **`Exposure` $H = E \cdot T$ ($\text{J/m}^2$)** 는 두 물리량의 곱으로 결정된다:
       - **조도(`Irradiance`, $E = \|\mathbf{S}_{\text{av}}\|$, 단위 $\text{W/m}^2$)**: 단위 시간·단위 면적당 광속 밀도로, 렌즈 **조리개(`aperture`) 크기**가 제어한다.
       - **노출 시간(`Exposure Duration`, $T$, 단위 $\text{s}$)**: 센서가 빛을 받아들이는 시간으로, **셔터 스피드(`shutter speed`)**가 제어한다.
     - 빛 에너지가 부족하면 암부 신호가 잡음에 묻히는 `underexposure`, 너무 많으면 픽셀 용량이 넘쳐 하얗게 날아가는 `overexposure`(`saturation`)가 발생한다.
- **Three.js 3D 씬 구성 및 인터랙션 (`Bare Sensor Blur vs Lens Focusing & Exposure Simulator`)**:
  - 3D 공간 좌측에 삼색 신호등·차량 피사체를, 우측에 2D 픽셀 센서 면과 실시간 결과 이미지 프리뷰를 배치한다.
  - **`[렌즈 제거 (Bare Sensor)]` ↔ `[렌즈 장착 (Focused Imaging)]` 토글**: 렌즈 제거 시 피사체 각 점(적·녹·청)에서 퍼진 수십 가닥의 3D 광선이 모든 픽셀에 뒤섞여 프리뷰가 회갈색 단색 블러로 변하고, 렌즈 장착 순간 광선 다발이 픽셀별로 정확히 수렴해 선명한 상이 맺히는 물리 현상을 직관적으로 보여준다.
  - 하단 `Irradiance (E)` · `Shutter Duration (T)` 슬라이더로 `Underexposure` / `Proper Exposure` / `Overexposure (Saturation)` 변화를 함께 체험한다.
- **심화 원리 · 수식 레이어**:
  - 초기 사진술(`Niépce` 역청 판, `Daguerreotype` 은염, `1975 Kodak` 디지털 카메라)부터 로보틱스 소형 비전 센서까지의 핵심 연표 및 노출 에너지 수식 $H = E \cdot T$ 수록.

---

### Slide `#22` — `[Stage 1 · Physics ②]` 기하광학(`Geometrical Optics`)과 가우스 얇은 렌즈 결상 법칙

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.13–23 / YouTube Lecture 19, 20
- **슬라이드 역할 (`Stage 1 · 물리 법칙 ②`)**: 굴절 매질 경계에서 빛이 꺾여 3차원 물체를 3차원 상 공간으로 사상(`mapping`)하는 기하광학 법칙과 가우스 렌즈 결상 방정식을 3D 광선 추적으로 명쾌히 정립
- **다룰 핵심 기술 내용**:
  1. **기하광학(`Geometrical Optics`)의 성립 조건과 기본 법칙**:
     - 빛의 파장 $\lambda$(수백 $\text{nm}$)가 렌즈 등 광학 부품 크기보다 매우 작을 때($\lambda \ll D$) 근축 파동 방정식에서 회절과 간섭을 무시한 근사 모델로, 균질 매질 내 직진 광선(`straight rays`)과 서로 다른 두 매질 경계면에서의 굴절로 빛의 전파를 정확히 기술한다.
     - 평행하게 입사한 광선들은 렌즈 뒤 **초점거리(`focal length` $f$)** 지점에 한 점으로 모이며, 렌즈의 광학 중심(`optical center`)을 통과하는 주광선은 꺾이지 않고 직진한다.
  2. **얇은 렌즈(`Thin Lens`) 방정식과 가우스 결상 공식(`Gaussian Lens Formula`)**:
     - 굴절률 $n = \sqrt{\mu_r \epsilon_r} = c/v$ 인 양볼록 렌즈(곡률 반경 $R_{L1} > 0, R_{L2} < 0$)의 초점거리는 **$\frac{1}{f} = (n - 1)\left(\frac{1}{R_{L1}} - \frac{1}{R_{L2}}\right)$** 로 주어진다(현대 카메라의 다중 복합 렌즈군 역시 몇 개의 주평면 파라미터를 갖는 등가 두꺼운 렌즈 `thick lens` 모델로 동일하게 광선 추적 가능).
     - 렌즈로부터 물체 평면까지의 거리 $s_o$와 선명한 상이 맺히는 상 평면까지의 거리 $s_i$는 **가우스 렌즈 공식 $\frac{1}{s_i} + \frac{1}{s_o} = \frac{1}{f}$** 을 만족하며, 상하 좌우가 반전되는 횡배율(`lateral magnification`)은 **$M_T = \frac{y_i}{y_o} = -\frac{s_i}{s_o}$** 이다.
  3. **3D 물체 → 3D 상 변환과 초점 조절(`Focusing`)의 물리**:
     - **핵심 통찰**: *"렌즈는 3차원 물체 공간을 3차원 상(Image) 공간으로 변환하며, 평면 이미지 센서는 그 3차원 상 공간에서 2차원 단면(`2D slice`) 한 장을 추출한다."*
     - 따라서 고정된 초점거리 $f$에서 센서 위치가 고정되어 있으면 오직 특정 거리 $s_o$에 있는 물체만 센서 면 위에 점으로 완벽히 결상되며, 다른 거리의 물체에 초점을 맞추려면 렌즈와 센서 사이의 간격 $s_i$를 물리적으로 이동시켜야 한다($s_o < f$ 인 물체는 실상으로 결상 불가).
- **Three.js 3D 씬 구성 및 인터랙션 (`Interactive 3D Gaussian Ray-Tracing Optical Bench`)**:
  - 3D 광학 벤치 위에 거리가 다른 피사체(`근거리 표지판` / `중거리 차량` / `원거리 신호등`), 볼록 렌즈(굴절률·초점거리 $f$), 반투명 이동형 2D 센서 평면을 배치하고 대표 작도 광선(축 평행광 → 초점 통과, 광학 중심 직진광, 전면 초점 통과 → 평행광)을 실시간 추적한다.
  - 사용자가 피사체 거리 $s_o$ 또는 센서 위치 $s_i$ 슬라이더를 움직이면 $\frac{1}{s_o} + \frac{1}{s_i} = \frac{1}{f}$ 수식에 따라 완벽히 초점이 맞는 평면과 도립 실상 배율($M_T$)이 실시간으로 변한다.
- **심화 원리 · 수식 레이어**:
  - 렌즈 제작자 공식 부호 규약, 가우스 렌즈 공식 및 횡배율 기하 유도, 복합 다매 렌즈군의 등가 두꺼운 렌즈(`thick lens`) 주평면 개념도 수록.

---

### Slide `#23` — `[Stage 2 · Hardware & Transducer ①]` 카메라 렌즈 하드웨어 파라미터(`f` · `f-number`)와 이미지 센서 개요

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.14–15, p.23–25, p.32–33 / YouTube Lecture 20
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ①`)**: 실제 차량용 카메라 모듈의 물리적 사양을 규정하는 두 핵심 광학 하드웨어 변수(초점거리 $f$, 조리개 `f-number` $N$)와 디지털 광검출 칩(`CMOS` vs `CCD`)의 구조적 특징 정리
- **다룰 핵심 기술 내용**:
  1. **렌즈 하드웨어의 2대 핵심 설계 파라미터**:
     - **초점거리 (`Focal Length` $f$)**: 렌즈가 빛을 꺾는 굴절력의 역수 척도로, 동일한 이미지 센서 크기에서 **시야각(`FOV`)과 상의 확대 배율**을 결정한다(단일 초점 `prime lens` vs 가변 초점 `zoom lens`; 자율주행 카메라는 내구성과 캘리브레이션 정밀도를 위해 주로 고정 초점 렌즈 사용).
     - **`f-number` ($N = \frac{f}{A}$)**: 렌즈 초점거리 $f$를 유효 조리개 개구 직경(`aperture diameter` $A$)으로 나눈 무차원 수다(예: `50mm` 렌즈에서 `f/2.0`은 조리개 직경 $A = 25\,\text{mm}$를 의미).
     - **`f-number`와 센서 수광 조도(`Irradiance` $E$)의 제곱 반비례 관계**: 센서 면에 도달하는 빛의 세기 $E$는 조리개 면적($\propto A^2$)에 비례하고 센서까지 거리 제곱($\propto f^2$)에 반비례하므로 **$E \propto \left(\frac{A}{f}\right)^2 = \frac{1}{N^2}$** 이 된다 → **`f-number` $N$을 $k$배 키우면(조리개를 조이면) 센서 도달 광 에너지는 $1/k^2$로 줄어든다** (기타 렌즈 사양: 최소 초점 거리, 능동 손떨림 보정 `OIS` 등).
  2. **디지털 이미지 센서 아키텍처 (`CMOS` vs `CCD`)**:
     - 광학 상을 이산적인 전기 신호 배열로 변환하는 반도체 칩으로 크게 `CCD (Charge-Coupled Device)`와 **`CMOS (Complementary Metal-Oxide Semiconductor)`** 두 아키텍처가 존재한다.
     - `CCD`와 `CMOS`는 잡음·읽기 속도·전력·집적도 면에서 상충점이 있으나, 현대 자율주행 및 로보틱스에서는 **고속 판독, 저전력, 저렴한 제조 단가, 픽셀/열 단위 증폭·`ADC` 온칩 집적 유연성**이 뛰어난 **`CMOS` 센서가 표준**으로 채택된다.
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Multi-Element Camera Lens Barrel & Iris Diaphragm`)**:
  - 다매 유리 렌즈군과 기계식 조리개 날개(`iris blades`), 후단 `CMOS` 센서 패키지로 구성된 카메라 모듈의 3D 단면(`cutaway`) 뷰를 제공한다.
  - `f-number` 슬라이더(`f/1.4` → `f/2.0` → `f/2.8` → `f/4.0` → `f/8.0`)를 조작하면 3D 조리개 개구 직경 $A = f/N$이 실제로 여닫히며 센서에 쏟아지는 광선 다발 밀도($E \propto 1/N^2$)가 단계별로 절반씩(1스톱씩) 변하는 과정을 직관적으로 보여준다.
- **심화 원리 · 수식 레이어**:
  - 조리개 직경 $A$·초점거리 $f$·입체각으로부터 센서 조도 $E \propto 1/N^2$ 비례 관계 유도 및 `CMOS` vs `CCD` 전하 전달 구조 요약 수록.

---

### Slide `#24` — `[Stage 2 · Hardware & Transducer ②]` 픽셀 하드웨어 해부: `Microlens Array` · `Bayer CFA` · `3T CMOS APS` 회로

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.34–40 / YouTube Lecture 20
- **슬라이드 역할 (`Stage 2 · 하드웨어 및 검출 소자 ②`)**: 수백만 화소 `CMOS` 센서 안의 **단 하나의 픽셀**을 수직 적층 단면과 등가 전자회로로 확대 해부하여, 빛 알갱이(`photon`)와 색상이 어떻게 디지털 숫자(`ADC` 입력 전압)로 바뀌는지 규명
- **다룰 핵심 기술 내용**:
  1. **`CMOS Active Pixel Sensor (APS)`와 `3T APS` 픽셀 회로 동작**:
     - 각 화소 내부에 광검출기뿐 아니라 능동 트랜지스터 회로가 들어 있어 `Active Pixel`이라 부르며, 가장 기본적인 **`3T CMOS APS`**는 역바이어스된 **`PIN photodiode`** 1개와 스위치 역할을 하는 **`MOSFET` 트랜지스터 3개**(리셋 `M_rst`, 소스 팔로워 증폭/버퍼 `M_sf`, 행 선택 `M_sel`, 문턱전압 $V_{\text{TH}} \approx 0.7\,\text{V}$ 기준 포화 영역 동작)로 구성된다.
     - **전하 방전 기반 선형 광전 변환**: 프레임 시작 시 리셋 스위치를 켜서 포토다이오드 기생 접합 커패시턴스 $C$를 기준 전압 $V_{\text{RST}}$로 충전한 뒤 스위치를 끊으면, 노출 시간 $T$ 동안 입사 광전력 $P$에 비례하는 광전류 $I_p = R P$ 가 커패시터를 방전시킨다:
       $$V_{\text{col}} = V_{\text{out}}(T) = V_{\text{RST}} - \Delta V, \quad \Delta V = \frac{1}{C}\int_0^T I_p\,dt = \frac{R P T}{C}$$
     - 전압 강하량 $\Delta V$가 입사 광전력 $P$와 노출 시간 $T$의 곱에 **정확히 선형 비례**하며, 이 아날로그 전압이 열(`column`) 라인을 통해 `ADC`로 전달되어 디지털 픽셀값으로 양자화된다.
  2. **`Microlens Array`를 통한 집광 효율(`Fill Factor`) 극대화**:
     - `APS` 픽셀 내부 면적 중 상당 부분은 `MOSFET` 트랜지스터와 금속 배선이 차지하므로 실제 빛을 감지하는 포토다이오드 수광 면적 비율(**`fill factor`**)이 제한된다.
     - 각 픽셀 맨 위층에 초미세 볼록 렌즈 배열(**`microlens array`**)을 씌워 회로 영역으로 떨어지던 빛까지 포토다이오드 수광부 안으로 꺾어 모아줌으로써 유효 감도를 크게 끌어올린다.
  3. **색상을 구별하는 하드웨어 — `Bayer Color Filter Array (CFA)`**:
     - 실리콘 `PIN photodiode` 자체는 광자의 파장(색상)을 구별하지 못하고 흡수된 총 광자 수만 전류로 바꾼다.
     - 색상을 감지하기 위해 `microlens`와 포토다이오드 사이에 파장 선택 필터 격자인 **`CFA`**를 배치하며, 인간 망막 원추세포가 **녹색(`Green`) 파장에 가장 민감한 생리적 특성**을 모방해 $2\times 2$ 타일당 **녹색 2개, 적색 1개, 청색 1개(`RGGB`)를 배치한 `Bayer CFA`**가 절대적 표준으로 쓰인다(따라서 센서 원시 출력 `RAW` 이미지는 픽셀마다 단 하나의 색상 값만 가진 모자이크 패턴이다; 대안으로 실리콘 침투 깊이 차이를 이용하는 `Foveon X3` 센서 존재).
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Exploded Pixel Stack & Live Capacitor Discharge Simulator`)**:
  - **$2 \times 2$ `RGGB` 픽셀 유닛의 3D 적층 분해도(`Exploded View`)**: 상단 `Microlens Array` → 중단 적·녹·녹·청 `Bayer CFA` 컬러 필터 → 하단 실리콘 기판 내 `PIN Photodiode` 수광 우물(`well`) 및 `3T MOSFET` 금속 배선 층이 입체적으로 분리되어 빛의 경로를 보여준다.
  - 우측에 연동된 **실시간 픽셀 전압 그래프($V_{\text{out}}(t) = V_{\text{RST}} - \frac{RPT}{C}$)**: 리셋 충전 → 노출 시간 $T$ 동안 `R/G/B` 광자 유입량에 비례해 커패시터 전압 수위가 선형 하강(광량 과다 시 바닥 `0V` 클리핑 `saturation` 발생!) → `ADC` 디지털 값 변환 과정을 실시간 애니메이션으로 시연한다.
- **심화 원리 · 수식 레이어**:
  - `MOSFET` 스위치 온/오프 동작 조건식($V_{GS} \gtrless V_{\text{TH}}$), `3T CMOS APS` 회로도 및 커패시터 적분 방전 수식([ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.35–36) 수록.

---

### Slide `#25` — `[Stage 3 · ISP Pipeline ①]` 색상 복원과 보정: `Demosaicing`과 `Auto White Balance (AWB)`

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.41–46 / YouTube Lecture 20
- **전체 `Camera ISP` 파이프라인 추적 바(`#25~#26` 공통 표시)**: `[HW 입력: Bayer CMOS·ADC (#24)] → [Demosaicing (#25)] → [Auto White Balance (#25)] → [Gamma Tone Mapping (#26)] → [2D Convolution 필터링 (#26)] → [RGB Output Image]` 중 현재 슬라이드·세부 단계 위치를 상단 트래커에 실시간 표시한다.
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ①`)**: `ADC`에서 나온 흑백급 단색 격자(`RAW Bayer mosaic`)가 우리가 보는 자연스러운 풀컬러 `RGB` 영상으로 재탄생하는 **`ISP (Image Signal Processor)`**의 전반부 핵심 알고리즘 해부
- **다룰 핵심 기술 내용**:
  1. **비전 센서 전체 시스템 블록과 `ISP`의 역할**:
     - 전체 체인: `Imaging Optics → CMOS Image Sensor → ADC → ISP (Demosaicing → White Balancing & Tone Mapping → Denoising & Sharpening → Compression) → Storage / Perception`.
     - 카메라마다 `ISP` 내부 블록 순서와 독자 알고리즘(대부분 비공개 상용 자산)이 다르며 최종 화질과 자율주행 인식 성능을 크게 좌우한다.
  2. **Step 1 — `Demosaicing` (색상 보간 알고리즘)**:
     - `Bayer CFA`를 거친 각 픽셀은 `R`, `G`, `B` 중 오직 1개 채널 값만 가지고 있고 나머지 **2/3의 색상 정보는 비어 있다**.
     - 가장 기본적인 **선형 보간(`linear interpolation`)**은 각 픽셀 주변의 같은 색 이웃 픽셀 2개 또는 4개의 평균값으로 빈 채널을 채워 넣는다 — 즉, **완성된 디지털 컬러 이미지의 2/3는 수학적 보간으로 추정해 만들어낸 값**이지만 자연스러운 풍경에서는 매우 사실적으로 보인다(최신 `ISP`는 경계 방향을 고려한 고급 적응형 보간 사용).
     - *(참고: 미세 흑백 격자에서 발생하는 `demosaicing` 색상 번짐 `moiré`와 미디언 필터 보정 원리 포함).*
  3. **Step 2 — `White Balancing` 및 `Auto White Balance (AWB)`**:
     - 한낮 태양광, 흐린 날, 백열등, 터널 조명 등 광원의 스펙트럼이 달라지면 같은 흰색 차선·표지판이라도 센서에 찍히는 `(R, G, B)` 비율이 크게 달라진다.
     - `White Balancing`은 실제 세상에서 흰색인 기준 영역의 측정값 $(R_w, G_w, B_w)$을 찾아 전체 이미지의 각 채널을 비례 스케일링하여 $(1, 1, 1)$ 백색으로 맞추는 과정이다.
     - 기준 백색지가 없는 실주행에서는 **`AWB` 휴리스틱**을 사용한다: ① 장면 전체의 평균 색상이 무채색 회색일 것이라 가정하는 **`Gray World` 기법**, ② 이미지에서 가장 밝은 픽셀을 흰색으로 간주하는 **`Brightest Pixel` 기법**.
- **Three.js 3D 씬 구성 및 인터랙션 (`3D RGB Layer Interpolation & AWB Illumination Lab`)**:
  - **좌측 3D `Bayer` 보간 복셀 뷰**: 단층 `RGGB` 체커보드 타일이 `R`·`G`·`B` 3개 층으로 분리된 뒤 이웃 화살표 가중 평균으로 빈칸이 채워져 완전한 풀컬러 픽셀 격자로 합성되는 3D 단계별 애니메이션을 보여준다.
  - **우측 `ISP OUTPUT` (`Act 0 #01` 동일 도로 주행 씬 기반 `Demosaicing` & `AWB` 시뮬레이터)**:
    - `Act 0`의 `Slide #01` 주행 도로 환경(다차선 아스팔트, 황색 중앙선/백색 차선, 횡단보도, 가드레일, `SPEED 60` 표지판, 초록불 신호등, 선행·추월·대향 차량 및 보행자)을 윈드실드 카메라 시점으로 캡처한 동일 장면 위에서 실제 픽셀 단위 `RAW Bayer RGGB Mosaic` → 쌍선형 `Demosaicing`(2/3 채널 보간) → 조명 색온도(`3000K` ↔ `5500K` ↔ `7500K`)별 `Auto White Balance` 보정 결과를 실시간 비교하며, `SPEED 60` 표지판 3D 좌표를 카메라 행렬로 정밀 투영한 노란 ROI 박스 및 `5× LOUPE` 확대 인셋으로 화소 변화를 검증한다.
- **심화 원리 · 수식 레이어**:
  - 전체 비전 센서 블록 다이어그램([ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.42), 쌍선형(`bilinear`) `R/G/B` 위치별 보간 커널 수식 및 `AWB` 대각 이득 행렬 수식 수록.

---

### Slide `#26` — `[Stage 3 · ISP Pipeline ②]` 다이나믹 레인지와 공간 필터링: `Tone Mapping`(`Gamma`) · `Denoising` · `Sharpening`

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.47–49 / YouTube Lecture 20
- **슬라이드 역할 (`Stage 3 · 신호처리 파이프라인 ② — 파이프라인 완성`)**: 색상이 복원된 영상의 명암 영역(`dynamic range`)을 압축·최적화하고 2차원 공간 합성곱(`2D convolution`)으로 잡음과 윤곽선을 다듬어 최종 영상을 완성하는 `ISP` 후반부 단계 설명
- **다룰 핵심 기술 내용**:
  1. **Step 3 — `Tone Mapping`과 `Gamma Correction`**:
     - `Dynamic range`는 센서가 포착 가능한 최대/최소 밝기 비율이며, `contrast`(대비)는 평균 밝기 대비 픽셀 간 밝기 차이다. `Tone mapping`은 높은 다이나믹 레인지 영상을 표준 출력 범위로 압축하고 대비를 개선한다(단, 오직 사람 눈에 예쁘게 보이기 위한 미관용 톤매핑은 자율주행 인지 알고리즘에 오히려 방해가 될 수 있음!).
     - **2가지 분류**: 모든 픽셀에 동일한 변환 곡선을 적용하는 **`Global Tone Mapping`** vs 주변 픽셀 영역에서 추출한 국소 밝기 특징에 따라 픽셀마다 다른 파라미터를 적용하는 **`Local Tone Mapping`**.
     - 가장 대표적인 글로벌 기법인 **`Gamma Correction` ($I_o = I_i^\gamma$)**: 입력 밝기 $I_i \in [0, 1]$에 거듭제곱 지수 $\gamma$(예: $\gamma = 0.5$)를 취해 어두운 그림자 영역의 계조를 끌어올리고 밝은 영역의 포화를 억제하여 넓은 다이나믹 레인지를 효과적으로 압축한다.
  2. **Step 4 — `2D Convolution` 기반 공간 필터링 (`Denoising` & `Sharpening`)**:
     - 픽셀 격자 위로 작은 가중치 행렬(`kernel`)을 슬라이딩하며 곱셈-누산하는 2차원 선형 필터링 연산을 수행한다:
       - **`Gaussian Blur Denoising Filter`**: 중심에서 멀어질수록 가우시안 가중치를 주어 주변 픽셀을 부드럽게 평균화함으로써 고주파 열잡음·샷노이즈를 억제한다(대신 미세 경계가 약간 흐려짐).
       - **`Sharpening Filter`**: 중심 픽셀에는 양(+)의 큰 가중치를, 인접 픽셀에는 음(-)의 가중치(예: 중심 `5`, 상하좌우 `-1` 커널)를 부여해 인접 밝기 차이(윤곽선·차선·표지판 텍스트 경계)를 날카롭게 강조한다.
- **Three.js 3D 씬 구성 및 인터랙션 (`Real-Image + 3D Heightmap 2D Convolution & HDR Tunnel Gamma Lab`)**:
  - **좌측 `2D Convolution` 상·하 통합 뷰**:
    - 하단에는 노이즈가 섞인 경계 픽셀들을 높이 기둥($z = I(x, y)$)으로 표현한 **3D 픽셀 밝기 지형(`Heightmap`)** 을 유지하고,
    - 상단에는 실제 주행 도로·차량·`SPEED 60` 표지판 이미지와 `3.6×` 확대 루프, 활성 `3×3` 커널 행렬을 함께 표시하여 **`[1. 원본 노이즈]`**(자글자글한 픽셀 잡음) → **`[2. Gaussian Blur]`**(노이즈 제거와 동시에 글자·차선 경계 스무딩) → **`[3. Sharpening]`**(고주파 단차 증폭으로 표지판·차선 경계 뚜렷화) 차이를 2D 실제 영상과 3D 지형에서 동시에 확인한다.
  - **우측 `Gamma Tone Mapping` (`HDR` 터널 내부 차량 vs 터널 밖 하늘·하얀 구름 뷰)**:
    - **어두운 터널 내부의 선행 자동차(암부)** 와 **밝은 터널 출구 밖 파란 하늘·하얀 구름(명부)** 이 공존하는 선형 `HDR` 주행 영상을 실시간으로 $I_o = I_i^\gamma$ 변환한다.
    - $\gamma$가 높을 때(`γ ≈ 1.4`) 터널 밖 하늘과 구름은 선명히 구분되나 터널 안 차량이 암부에 매몰되는 현상, $\gamma$가 과도하게 낮을 때(`γ ≈ 0.32`) 터널 안 차량은 잘 보이나 밝은 하늘과 하얀 구름이 함께 포화되어 경계가 흐려지는 현상, 그리고 적정 $\gamma \approx 0.58$에서의 균형을 실시간 실험한다.
- **심화 원리 · 수식 레이어**:
  - 감마 보정 수식 $I_o = I_i^\gamma$, 2D 이산 합성곱 정의식 및 $3\times 3$ / $5\times 5$ 가우시안 디노이징·샤프닝 커널 행렬([ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.49) 수록.

---

### Slide `#27` — `[Stage 4 · Tradeoffs]` 카메라 광학 · 노출 설계의 핵심 `Tradeoff` 종합 (`DoF` · `FOV` · `Motion Blur`)

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.11, p.22–31 / YouTube Lecture 19, 20
- **슬라이드 역할 (`Stage 4 · 현실 도로의 한계 및 성능 Tradeoff ①`)**: 차량용 카메라 렌즈와 노출 제어기를 설계할 때 물리 공식에 의해 서로 발목을 잡는 **피사계 심도(`DoF`), 수광 밝기, 시야각(`FOV`), 원거리 배율, `Motion Blur`** 간의 정량적 상충 관계 통합 정리
- **다룰 핵심 기술 내용**:
  1. **허용 착란원(`Circle of Confusion`, $C$)과 피사계 심도(`Depth of Field`, $D$) 유도**:
     - 기하광학적으로 정확히 초점면 거리 $U$에 있는 물체만 센서 위에 완벽한 점으로 맺히고, 그 앞뒤 거리의 물체 점들은 센서 위에 원형 번짐 스팟(`blur spot`)을 만든다.
     - 이 번짐 지름이 **허용 착란원 `Circle of Confusion` ($C$, 디지털 센서에서는 보통 `1 pixel` 크기, 예: `~6 µm`)** 이하이면 실용적으로 선명하게 초점이 맞은 것으로 간주하며, 이를 만족하는 최근접 거리와 최원접 거리 사이의 폭이 **`Depth of Field` ($D = D_1 + D_2$)** 다:
       $$D = \frac{2 N C U^2 f^2}{f^4 - N^2 C^2 U^2} \approx \frac{2 N C U^2}{f^2} \quad (\text{m})$$
  2. **카메라 광학·노출의 3대 핵심 `Tradeoff`**:
     - **Tradeoff ① — 수광 밝기(`Irradiance` $E \propto 1/N^2$) vs 피사계 심도(`DoF` $D \propto N$)**:
       - 야간·악천후에서 밝기와 `SNR`을 높이려고 조리개를 크게 열면(`f-number` $N$ 감소), $D$가 선형적으로 좁아져 초점 거리 $U$를 벗어난 근거리/원거리 물체가 흐려진다.
     - **Tradeoff ② — 초점거리 $f$ 변경에 따른 원거리 배율(`Magnification`) vs 시야각(`FOV`) 및 심도($D \propto 1/f^2$)**:
       - 고정된 센서 크기에서 멀리 있는 신호등·장애물을 크게 보려고 긴 초점거리 $f$(망원 렌즈)를 쓰면 **시야각(`FOV`)이 좁아져** 옆 차선 끼어들기나 교차로 보행자를 놓치게 되며, 동시에 피사계 심도 $D$가 **$1/f^2$(제곱 반비례)** 로 급격히 얕아진다(반면 초점 거리 $U$가 멀어질수록 심도는 $U^2$으로 급증 — 이 때문에 자율주행 차량은 광각·표준·협각 망원 멀티 카메라 구성을 필수적으로 채택함!).
     - **Tradeoff ③ — 셔터 스피드(노출 시간 $T$)에 따른 저조도 밝기($H = E\cdot T$) vs `Motion Blur`**:
       - 조리개를 더 열 수 없는 어두운 도로에서 노출 시간 $T$를 길게 늘리면, 고속 주행 중인 자차와 주변 객체의 이동으로 인해 영상이 번지는 **`motion blur`**가 발생해 차선·표지판·보행자 윤곽 인식이 무너진다.
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Circle of Confusion Cone & Depth-of-Field Tradeoff Simulator`)**:
  - 좌측 3D 도로 위에 자차 기준 **좌측 원거리 초록 표지판(`55m`) · 중앙 초점 기준 파란 차량(`U = 20m`) · 우측 근거리 노란 보행자(`7m`)** 와 선명 초점 구간(`DoF` 녹색 반투명 볼륨)을 배치하고, 우측 카메라 프리뷰 창에서도 **동일한 좌·중·우 객체 배치(좌측 초록 표지판 · 중앙 파란 차량 · 우측 노란 보행자)** 로 렌더링한다.
  - 조리개(`f/1.4` vs `f/5.6`), 초점거리(`24mm / 50mm / 85mm`), 셔터 노출 시간(`3ms` vs `40ms`)을 조절하면 우측 프리뷰 창에서 밝기, 근/원거리 `CoC` 심도 블러, 협각 망원 시 우측 보행자 `FOV` 잘림, 그리고 자차 전진 주행에 의한 **상·하·좌·우 전방향(방사형 포함) `Motion Blur`** 가 실시간 시뮬레이션된다.
- **심화 원리 · 수식 레이어**:
  - 전방/후방 심도 $D_1 = \frac{NCU^2}{f^2+NCU}$, $D_2 = \frac{NCU^2}{f^2-NCU}$ 기하 광선 유도 및 근사식 $D \approx \frac{2NCU^2}{f^2}$의 $N$·$f$·$U$ 의존성 그래프([ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.28–31) 수록.

---

### Slide `#28` — `[Stage 4 · Real-World Challenges]` 비전 전용 자율주행의 현실 한계와 특수·차세대 비전 센서(`Stereo` · `Thermal` · `DVS` · `SCAMP`)

- **원본 레퍼런스**: [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.44, p.46, p.50–52 / YouTube Lecture 20
- **슬라이드 역할 (`Stage 4 · 현실 도로의 한계 및 성능 Tradeoff ②`)**: 컴퓨터 비전 발전 덕분에 카메라가 자율주행 인지의 가장 핵심 센서가 되었음에도 왜 `Vision-Only`만으로는 무조건적 자율주행이 어려운지 물리·`ISP` 한계를 짚고, 이를 보완하는 특수 비전 센서와 차세대 인픽셀 연산 방향 제시
- **다룰 핵심 기술 내용**:
  1. **현실 자율주행 도로에서 일반 `RGB` 카메라가 겪는 구조적 한계**:
     - **직접적인 3D 거리·속도 측정 불가**: 3D 세상을 2D 평면으로 투영하므로 단일 프레임만으로는 정확한 미터(m) 단위 거리와 상대 속도를 직접 얻지 못한다(`indirect` 추정).
     - **극한 조명 조건 취약성 (`Low Light` & `Ultra-High Dynamic Range`)**: 칠흑 같은 비조명 야간 국도에서는 광자 수 부족으로 `SNR`이 무너지고, 터널 출구나 정면 태양 역광·야간 맞은편 상향등에서는 단일 노출 `CMOS`의 다이나믹 레인지 한계로 `saturation`이 발생한다.
     - **악천후 시정 저하(`Low Visibility`)**: 짙은 안개, 폭우, 폭설, 렌즈 오염 시 가시광선 산란·차단으로 인식 거리가 급감한다.
     - **`ISP` 알고리즘 휴리스틱의 실무 실패 사례**:
       - `Demosaicing` 오류: 촘촘한 흑백 줄무늬·펜스 경계에서 가짜 무지개 색 번짐(**`color fringes` / `moiré`**) 발생(색차 미디언 필터 등 추가 보정 필요).
       - `AWB` 실패: 석양 노을빛이나 터널 주황색 조명에서는 **`Gray World` 가정**이 깨져 신호등·차선 색상이 왜곡되고, 금속 차체 태양 반사광이나 포화 픽셀이 있으면 **`Brightest Pixel` 가정**이 실패한다.
  2. **한계를 확장하는 특수 비전 센서(`Specialized Vision Sensors`)**:
     - **`Stereo Camera`**: 일정 기선 길이(`baseline`)만큼 떨어진 두 카메라의 시차(`disparity`)를 이용해 근·중거리 3D 깊이를 측정한다(단, 거리가 멀어질수록 깊이 오차가 급증하는 한계).
     - **`Thermal Camera (LWIR)`**: 외부 조명 반사광 대신 물체 자체의 온도에 의해 방출되는 장파장 적외선(`Long-Wavelength IR`)을 감지하여 완전 암흑 야간이나 연기·박무 속 보행자·동물을 선명히 포착한다.
     - **`Dynamic Vision Sensor (DVS / Event Camera)`**: 고정 프레임 속도로 전체 화면을 찍는 대신, **각 픽셀이 독립적으로 밝기 변화(로그 휘도 변화량 임계 초과)가 일어난 순간에만 `(x, y, t, ±극성)` 이벤트를 마이크로초 단위로 비동기 출력**한다 → 초고속 이동에서 **`motion blur`가 전혀 없고 초고다이나믹 레인지(`>120dB`)와 초저지연**을 달성한다.
  3. **미래 비전 센서 아키텍처 (`Intelligent In-Pixel Processing`, 예: `SCAMP`)**:
     - 모든 원시 픽셀 데이터를 느린 버스로 밖으로 꺼낸 뒤 처리하는 병목을 넘어, **픽셀 회로 내부에 아날로그/디지털 연산기를 내장(`in-pixel signal processing`)**하여 센서 칩 위에서 즉시 특징 추출(`feature extraction`), 초고다이나믹 레인지 영상 합성, 초고속 타겟 추적을 수행하는 지능형 비전 센서로 진화 중이다.
- **Three.js 3D 씬 구성 및 인터랙션 (`RGB Frame Camera vs Thermal / Stereo / Event DVS Comparison`)**:
  - 야간 터널 출구 및 고속 횡단 객체가 있는 3D 도로 씬에서 4가지 비전 모드를 전환 비교한다:
    1) `Standard RGB Camera`: 야간 암부 노이즈·역광 포화 및 고속 객체 `motion blur` 발생
    2) `Stereo Depth View`: 근거리 시차 깊이 복원 및 원거리 오차 증가 시각화
    3) `Thermal LWIR View`: 조명·역광과 무관하게 보행자·차량 엔진 열원이 선명히 발광
    4) **`Event Camera (DVS) 3D Spatio-Temporal Stream`**: 정지 배경 데이터는 `0`으로 억제되고 움직이는 객체의 윤곽선만 시간 축($t$)을 따라 나선형 청/적(`ON/OFF` 극성) 3D 이벤트 점 흐름으로 지연 없이 포착되는 연출.
- **심화 원리 · 수식 레이어**:
  - `Demosaicing` 모아레 보정 전후 비교, `AWB` 실패 조건 정리, `Frame-based CMOS` vs `Event-based DVS` vs `In-Pixel Processor (SCAMP)` 비교 요약표 수록.

---

## 9. `[Act 4. 에필로그 — 3대 센서 물리 통합 비교와 Sensor Fusion 아키텍처]` 슬라이드별 상세 요구사항

> **Act 4 구성 흐름 (전 과정 통합 및 결론)**:
> - **`Slide #29` (환경별 상호보완 실증)**: 맑은 주간 · 짙은 안개 · 비조명 야간 · 터널 출구 역광 4대 도로 조건에서 왜 단일 센서만으로는 완전한 자율주행이 불가능하며 물리적으로 서로의 사각지대를 메우는지 3D 시뮬레이션으로 종합 실증
> - **`Slide #30` (인과관계 매트릭스 & `Sensor Fusion`)**: 4단계(`Physics → Hardware → DSP/ISP → Tradeoffs`) 원리로부터 필연적으로 유도되는 Radar · LiDAR · Camera 6대 성능 지표 매트릭스와 `Early / Feature / Late Fusion` 아키텍처 정리
> - **`Slide #31` (핵심 결론 & 학습 로드맵)**: `Black Box` 탈피라는 세미나 핵심 메시지 갈무리, 우리 비즈니스 경쟁력과의 연결, 그리고 슬라이드별 Stanford EE259 원본 강의(Lec 1, Lec 10~20) 및 PDF 매핑 레퍼런스 제공

---

### Slide `#29` — 환경 조건별 멀티센서 주행 시뮬레이션: 왜 단일 센서만으로는 완전할 수 없는가

- **원본 레퍼런스**: [ee259_00_introduction.pdf](./ee259_00_introduction.pdf) p.7–8, p.12–14 + [ee259_04_radar.pdf](./ee259_04_radar.pdf) p.142 + [ee259_05_lidar.pdf](./ee259_05_lidar.pdf) p.46–49, p.127 + [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf) p.51 통합
- **슬라이드 역할**: `Act 1 ~ Act 3`에서 개별적으로 학습한 파장·검출·신호처리 한계들이 실제 도로의 극한 주행 시나리오에서 어떻게 동시에 발현되고 상호 보완(`complementary sensing`)되는지 하나의 통합 3D 교차로 환경에서 검증
- **다룰 핵심 기술 내용**:
  1. **물리 법칙이 결정짓는 상호보완적 고장 모드(`Complementary Failure Modes`)**:
     - 완벽한 만능 단일 센서는 물리적으로 존재할 수 없다. 각 센서의 약점은 구현 미숙이 아니라 **사용하는 파장($\lambda$)과 에너지 검출 방식의 물리 법칙에서 비롯된 필연적 결과**이기 때문이다.
  2. **4대 주행 환경 시나리오별 센서 거동 비교**:
     - **시나리오 ① — 맑은 주간 교차로 (`Clear Daylight`)**:
       - `Camera`: 차선 색상(황/백), 신호등 점등 상태, 표지판 텍스트 등 풍부한 `RGB semantic` 확보(단, 정확한 거리·속도 직접 측정 불가).
       - `LiDAR`: `cm`급 거리 정밀도와 `0.05°` 각도 분해능으로 차량·보행자 3D 기하 형상을 완벽 복원.
       - `Radar`: 낮은 각도 분해능에도 불구하고 원거리 접근 차량의 즉각적인 `radial velocity`(`Doppler`) 제공.
     - **시나리오 ② — 짙은 안개 및 악천후 (`Dense Fog, D ≈ 10–50µm`)**:
       - `Camera`: 가시광선 산란으로 대비(`contrast`)가 무너지며 원거리 시정 상실.
       - `LiDAR`: 파장($0.9\sim1.55\,\mu\text{m}$)이 안개 입자 크기와 유사해 강한 **`Mie scattering`** 발생 → 실제 타겟 `SNR` 급감 + 전방 허공 후방 산란 오검출 발생.
       - **`Radar` (핵심 생존 센서)**: 파장($3.9\,\text{mm} \gg D$)이 `Rayleigh` 영역에 놓여 **안개를 감쇠 없이 그대로 투과**, 전방 차량의 거리와 상대 속도를 안정적으로 추적한다.
     - **시나리오 ③ — 비조명 암흑 야간 국도 (`Pitch-Black Night`)**:
       - `Camera`: 수동형(`Passive`) 센서의 한계로 전조등 밖 보행자·어두운 물체에서 광자 수 부족(`underexposure` 및 저조도 노이즈 급증).
       - **`LiDAR` & `Radar` (핵심 생존 센서)**: 직접 에너지를 방사하는 **능동형(`Active`) 센서**이므로 외부 조명 유무와 완전히 무관하게 낮과 동일한 3D `point cloud` 및 속도 측정 성능을 유지한다(보조적으로 `Thermal LWIR` 카메라 활용 가능).
     - **시나리오 ④ — 터널 출구 직사광선 역광 & 가드레일 구간 (`Extreme Backlight + Metallic Guardrail`)**:
       - `Camera`: 극단적 다이나믹 레인지로 단일 노출 시 픽셀 `saturation` 위험(`HDR` 및 `local tone mapping` 필수).
       - `Radar`: 금속 가드레일 다중 반사로 빈 차선에 `multipath ghost` 출현 가능.
       - **`LiDAR` + `Sensor Fusion`**: 좁게 시준된 레이저 빔이 빈 차선에 실제 물리적 장애물이 없음을 검증하여 Radar의 `multipath ghost`를 기각하고 Camera 역광 구간의 정확한 3D 객체 위치를 보완한다.
- **Three.js 3D 씬 구성 및 인터랙션 (`Multi-Sensor Adverse Environment & Fusion Simulator`)**:
  - **전방 차량과 보행자는 도로 위에 고정(정지)** 해 두고 **자차(`Ego`, 별도 초록 전진 화살표 없이 깔끔한 차체 표현)가 전방(`+X`)으로 전진 주행**하도록 구성한다.
  - 각 객체의 3D 바운딩 박스 및 상태 라벨 색상은 전체 융합 점수와 무관하게 **해당 객체 자체의 검출 상태(`✓ 검출/기각 완료` = 초록색 `emerald`, `△ 2D 시각만 인식/불안정` = 노란색 `amber`, `✗ 미검출/오검출` = 빨간색 `rose`)** 와 1:1로 일치시킨다(예: `1. 맑은 주간`에서 `Radar: ON` 단독 구동 시 전방 정지 차량·보행자는 정상 검출되므로 초록색으로 표시되고, 검증 센서가 없는 신호등 및 가드레일 `Ghost`만 경고색으로 표시됨).
  - 우측 금속 가드레일은 날씨·조명과 무관하게 도로변에 항상 존재하므로 **`Radar: ON`일 때 4대 주행 환경 모두에서 가드레일 다중 반사 `Multipath Ghost`가 생성**되며, 해당 환경에서 가드레일 너머 빈 공간을 검증할 수 있는 센서(`맑은 주간`: `LiDAR` 또는 `Camera` / `야간`·`터널 역광`: 능동 `LiDAR`)가 켜져 있을 때만 `Ghost`가 기각되고, 둘 다 무력화될 때(`짙은 안개` 또는 `Radar` 단독 구동) 오검출 경고가 활성화된다.
  - 자차가 전진함에 따라 **전방 정지 차량 · 고정 보행자 · 가드레일 `Radar Multipath Ghost` 세 객체의 시선 상대 속도(`radial velocity`, $v_r$) 화살표가 매 프레임 움직이는 자차 전면 범퍼의 `Radar` 센서 위치를 정확히 가리키도록 실시간 방향·크기가 업데이트**된다.
  - 상단 4분할 멀티센서 진단 & `Sensor Fusion` 보드(`Radar` / `LiDAR` / `Camera` / `Sensor Fusion`)와 하단 **`[1. 맑은 주간]`** / **`[2. 짙은 안개 (Rayleigh vs Mie)]`** / **`[3. 비조명 야간 (Active vs Passive)]`** / **`[4. 터널 출구 역광 (Glare)]`** 환경 버튼 및 센서 ON/OFF 스위치로 상호보완 원리를 실시간 실험한다.
- **심화 원리 · 수식 레이어**:
  - 환경 조건별 각 센서의 지배적 열화 수식 요약(`Mie/Rayleigh` 크기 파라미터 $x = \pi D / \lambda$, 노출 `SNR`, 다중반사 경로차) 수록.

---

### Slide `#30` — 물리 원리로 꿰뚫는 3대 센서 종합 비교 매트릭스와 `Sensor Fusion` 아키텍처

- **원본 레퍼런스**: [ee259_00_introduction.pdf](./ee259_00_introduction.pdf) p.8, p.12–14 + `Act 1 ~ Act 3` 전체 종합
- **슬라이드 역할**: 세 센서의 장단점을 단순 암기표로 나열하는 대신 **`파장(λ) · 능동/수동 · 변환 소자 · 신호처리`로부터 모든 성능 지표가 필연적으로 도출되는 인과관계 매트릭스**를 완성하고, 데이터를 결합하는 현대 `Sensor Fusion` 아키텍처의 진화를 조망
- **다룰 핵심 기술 내용**:
  1. **원리 기반 3대 센서 종합 비교 매트릭스**:
     - **사용 대역 및 파장**: `Radar` (`76–81GHz`, $\lambda \approx 3.9\,\text{mm}$, `Active`) vs `LiDAR` (`905/1550nm`, 수백 `THz`, `Active`) vs `Camera` (`400–700nm`, 수백 `THz`, `Passive`).
     - **지배 물리 및 검출 소자**: `EM Wave` + `Microstrip Patch Antenna` + RFIC vs `Gaussian Beam` + `PIN/APD/SPAD Photodiode` + `TIA` (및 `Coherent LO/Balanced PD`) vs `Geometrical Ray` + `Microlens / Bayer CFA / 3T CMOS APS`.
     - **핵심 신호처리 파이프라인**: `Range-Doppler 2D FFT → CFAR → MIMO Angle-FFT` vs `Leading-Edge / Multi-Echo` 또는 `Triangular FMCW Dual-FFT` + 기하 `DOA` vs `ISP (Demosaicing → AWB → Tone Mapping → 2D Convolution)`.
     - **6대 실무 성능 지표 대조**: ① 거리 정확도/해상도(`LiDAR ~5cm > Radar 10–50cm ≫ Camera indirect`), ② 즉각 속도(`Doppler`) 측정(`Radar` & `Coherent LiDAR` 직접 측정 vs `Direct LiDAR` / `Camera` 프레임 간 간접 추정), ③ 각도/공간 해상도(`Camera > LiDAR 0.05° > Imaging Radar 0.5–1°`), ④ 색상·시각 의미(`Camera RGB semantic` 독보적 vs `LiDAR intensity` 흑백 반사율 vs `Radar RCS`), ⑤ 악천후·조명 강인성(`Radar` 최강), ⑥ 하드웨어 비용 및 전력 효율(`Camera` 최우수, `Radar` 우수, `LiDAR` 고비용→고체형/광집적화로 절감 중).
  2. **`Sensor Fusion` 아키텍처의 진화 (`Black Box` 결합에서 원시·특징 수준 결합으로)**:
     - **`Late Fusion` (객체 수준 결합)**: 각 센서가 독립적으로 검출한 최종 바운딩 박스/트랙 결과만 칼만 필터 등으로 합치는 전통적 방식 — 구현이 모듈화되어 쉬우나 앞단 임계값(`CFAR`, `ISP` 등)에서 버려진 약신호 정보는 영구 소실된다.
     - **`Early / Deep Feature-Level Fusion` 및 `Modern End-to-End` 방향**: `Camera` 다중 시점 특징, `LiDAR` 3D 복셀/`point cloud` 특징, `Radar` 4D `(R, v_r, θ, φ)` 텐서 특징을 공통 3차원 공간(예: `BEV` Bird's-Eye-View 특징 공간)에서 직접 융합하여, 개별 센서의 물리적 원시 정보 손실을 최소화하고 상호 보완 효과를 극대화한다([ee259_00_introduction.pdf](./ee259_00_introduction.pdf) p.12–14의 철학과 직결).
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Multi-Axis Radar Capability Polygon & BEV Fusion Architecture`)**:
  - **좌측 3D 6축 성능 다면체(3D Radar Star Polygon)**: `[거리 정밀도 · 즉각 속도 · 각도 분해능 · RGB Semantic · 악천후/야간 내성 · 저비용/저전력]` 6개 축 위에서 `Radar`(청록), `LiDAR`(에메랄드), `Camera`(앰버) 각각의 입체 볼륨과 세 센서를 합쳤을 때 빈틈없이 채워지는 **`Sensor Fusion` 외곽 포락선**을 3D로 회전·비교한다.
  - **우측 3D `Late Fusion` vs `BEV Feature Fusion` 파이프라인**: 세 센서 스트림이 개별 박스 출력 후 합쳐지는 구조와 공통 3D `BEV` 특징 격자로 투영·융합되는 구조를 전환 시각화한다.
- **심화 원리 · 수식 레이어**:
  - 3대 센서 전체 파라미터·수식·장단점 한눈 요약 마스터 테이블 수록.

---

### Slide `#31` — 세미나 핵심 요약 및 Stanford EE259 심화 학습 로드맵

- **원본 레퍼런스**: Stanford EE259 전체 커리큘럼 (YouTube Lec 1, Lec 10~20 및 4개 강의노트 PDF 종합)
- **슬라이드 역할**: 전체 5막 여정을 마무리하며 실무 엔지니어가 가져가야 할 핵심 관점을 정리하고, 심화 자습을 원하는 참석자를 위해 슬라이드별 원본 강의 영상 및 PDF 참조 인덱스를 제공
- **다룰 핵심 기술 내용**:
  1. **세미나 3대 핵심 Takeaway**:
     - **Takeaway 1 (`Black Box`를 넘어 원리 관통으로)**: 자율주행의 까다로운 엣지 케이스(역광 `saturation`, 가드레일 `multipath`, 안개 `Mie scattering`, 고속 `TDM` 각도 왜곡 등)는 센서 출력단 뒤의 알고리즘만으로는 풀 수 없으며, **`Physics → Hardware & Transducer → Signal Processing → Tradeoffs`**를 관통해 이해할 때 근본적인 해법이 보인다.
     - **Takeaway 2 (하나의 스펙트럼, 필연적 역할 분담)**: 우리 회사의 핵심 비즈니스인 **Radar(`mmWave`), LiDAR(`NIR Laser`), Camera(`Visible Photon`)**는 파장 스케일과 검출 물리의 차이로 인해 각자 대체 불가능한 고유 영역을 담당하며, 고도화된 자율주행일수록 세 센서의 유기적 결합이 필수적이다.
     - **Takeaway 3 (차세대 센서 기술의 수렴 방향)**: **4D `Imaging Radar`**, **완전 고체형(`OPA`) 4D `Coherent LiDAR`**, **초고다이나믹·인픽셀 연산 지능형 비전 센서(`DVS`/`SCAMP`)** 모두 하드웨어 소자와 신호처리 알고리즘의 경계를 허물며 공동 설계(`co-design`)하는 방향으로 진화하고 있다.
  2. **Stanford EE259 원본 강의 & PDF 심화 학습 매핑 가이드**:
     - `Act 0` (`#01~#03`): Lecture 1 / [ee259_00_introduction.pdf](./ee259_00_introduction.pdf)
     - `Act 1 · Radar` (`#04~#11`): Lectures 10, 11, 12 (+ Extra), 13, 14 / [ee259_04_radar.pdf](./ee259_04_radar.pdf)
     - `Act 2 · LiDAR` (`#12~#20`): Lectures 15, 16, 17, 18 / [ee259_05_lidar.pdf](./ee259_05_lidar.pdf)
     - `Act 3 · Camera` (`#21~#28`): Lectures 19, 20 / [ee259_06_vision_sensors.pdf](./ee259_06_vision_sensors.pdf)
- **Three.js 3D 씬 구성 및 인터랙션 (`3D Unified Sensing Architecture Monument`)**:
  - 중앙에 자율주행 차량과 세 센서(`Radar · LiDAR · Camera`)의 `Physics → Hardware → DSP/ISP → Fusion Perception` 4계층 아키텍처 링이 조화롭게 회전하며 동작하는 클로징 3D 씬을 연출하고, 각 센서 노드를 클릭하면 해당 `Act`의 시작 슬라이드로 즉시 점프할 수 있는 인터랙티브 네비게이션 허브 역할을 수행한다.
- **심화 원리 · 수식 레이어**:
  - YouTube 재생목록 전체 강의 목록(Lec 1, Lec 10~20) 및 주제별 PDF 페이지 색인표 수록.

---

## 10. Three.js 기술 스택, 물리 일관성 및 단일 HTML 패키징 세부 규격

1. **단일 파일 무빌드 아키텍처 (`Zero-Build Single HTML`)**
   - 단일 파일명: `ee259_sensor_signal_processing_3d.html` (배포 시 지정된 웹 루트에 `index.html`로 배치).
   - ES Module `importmap`을 통해 `three@0.160.0` 코어와 `OrbitControls`, `CSS2DRenderer` 애드온을 로드하며 외부 번들러 없이 브라우저에서 단독 실행된다.
2. **물리적 운동 · 파동 방향 일관성 원칙 (`Strict Physical Consistency`)**
   - 동적 객체(주행 차량, 보행자, 이동 타겟)가 표시된 상대 속도 부호(`접근 v_r < 0`, `정지 v_r = 0`, `이탈 v_r > 0`)를 가질 때는 왕복 사인파 진동(`Math.sin`)을 금지하고 **반드시 속도 벡터·`Doppler` 부호와 일치하는 단방향 등속/루프 이동**으로 구현한다.
   - 주행 씬에서 객체가 이동할 때 실제 메쉬, 와이어프레임 실루엣, `Radar`/`LiDAR` `point cloud`, 속도 벡터 화살표, 3D 라벨이 **1:1로 동기화되어 함께 이동**해야 한다.
3. **뷰포트 비중첩 및 라벨 격리 (`Clean Viewport & Label Isolation`)**
   - 좌측 스토리 패널 열림 상태 및 우측 보조 카드 유무에 맞춰 `camera.setViewOffset`을 자동 계산해 3D 중심 피사체가 UI 패널 뒤에 가려지지 않도록 배치한다.
   - `animate()` 루프에서 매 프레임 조상 그룹(`parent.visible`) 체인을 검사해 현재 활성화된 슬라이드·모드에 속한 `CSS2DObject` 라벨만 화면에 표시되도록 보장한다.
4. **성능 및 반응성**
   - 슬라이드 전환 시 비활성 슬라이드 그룹(`group.visible = false`)의 렌더링 및 불필요한 캔버스 갱신을 건너뛰어 전체 30여 개 슬라이드가 단일 WebGL 컨텍스트 위에서 60fps로 매끄럽게 동작하도록 유지한다.

