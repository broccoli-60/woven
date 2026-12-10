<p align="center">
  <img src="docs/images/intro.png" width="100%" alt="WOVEN 시작 화면">
</p>

<h1 align="center">WOVEN · RailNet Designer</h1>

<p align="center">
  편성 구성만 정하면 IEC 61375 규칙대로 열차 네트워크(ETB · ECN)를 설계해 주는 웹 기반 설계 스튜디오
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18">
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite 5">
  <img src="https://img.shields.io/badge/Mantine-7-339AF0?logo=mantine&logoColor=white" alt="Mantine 7">
  <img src="https://img.shields.io/badge/Three.js-WebGL-000000?logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/Built%20with-Claude%20Code-191919?logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/tests-285-0E8A5F" alt="tests">
</p>

## 한눈에 보기

| | |
|---|---|
| **무엇을** | 철도 차량 네트워크 시스템(ETB 백본 · ECN 차량망)을 설계하는 도구. IP, 서브넷, VLAN, 포트, 링 이중화, 라우팅, 통신(ComId) 설계와 규격 준수 검증을 함께 지원 |
| **왜** | 열차 네트워크 설계를 외부 SI 업체에 맡기면 6개월 가까이 걸리고, 설계 근거와 노하우가 회사에 남지 않았음 |
| **어떻게** | IEC 61375-2-5 / 2-3 / 3-4의 비트 필드 규칙을 계산 엔진으로 구현하고, 모든 선택마다 "왜 그렇게 정해지는지"와 조항 근거를 함께 표시 |
| **성과** | 네트워크 설계 기간 약 6개월 → 약 1개월 (사내 AI 서포터즈 발표 기준, 대상 수상 과제의 Design Part) |
| **개발** | 2인 공동 개발 (팀 선임 TL), [역할 상세](#맡은-역할) |

## 화면

설정 마법사 움짤을 뺀 모든 화면은 기본 예제 설계(2량 × 2편성)로 캡처했고, 장치 이름은 `Sample #N`으로 바꿔 표시했습니다. IP는 예제 설계의 자동 할당값입니다.

### 1. 설정 마법사

몇 량 편성인지, 몇 편성까지 중련하는지부터 시작해 백본 · ECN · 스위치 · 포트 · 링 이중화 · 하부 장치를 6단계로 정합니다. 단계마다 고른 값으로 만들어질 결과를 바로 보여 줍니다. 아래 움짤은 3량 편성을 골라 `다음 →`으로 단계를 넘기며 포트 · 기본 장치 세트 · 링 복구 시간을 정하고, 마지막에 결선도가 만들어지는 과정입니다.

![설정 마법사](docs/images/wizard_flow.gif)

### 2. 포트 단위 결선도와 IP 계획

실물 스위치 사진 위에 포트 번호(X1~X12)와 결선을 그립니다. 하부 장치는 자기가 꽂힌 포트에서 선이 나오고, VLAN별 색으로 구분됩니다. 오른쪽 IP 계획 표는 ECN 주소와 열차(Train) 주소를 함께 계산해 보여 줍니다.

![결선도와 IP 계획](docs/images/canvas.png)

### 3. IP · VLAN · mroute 직접 수정

자동 계산된 값은 표에서 바로 고칠 수 있습니다. 아래 움짤은 장치 IP(`10.0.25.11 → 10.0.25.21`), VLAN 번호(`VLAN 10 → 20`), ETBN의 멀티캐스트 라우팅(mroute) 그룹 주소와 Out Ifs를 차례로 고치는 과정입니다. 고친 값은 결선도 · 범례 · 다른 표에 바로 반영되고, 형식이나 규칙에 어긋나면 입력 칸에서 바로 경고합니다.

![IP · VLAN · mroute 수정](docs/images/edit_flow.gif)

### 4. 네트워크 토폴로지 설계도

편성별 설계도를 자동으로 그립니다. ETB 스위치(master/backup), ECN 링, 장치별 IP와 포트, 남는 포트(Spares)까지 표시하고 draw.io 파일로 내보냅니다.

![네트워크 토폴로지](docs/images/topology.png)

### 5. NMS 모니터 · 패킷 흐름과 고장 시뮬레이션

설계한 망의 모든 장치를 펼쳐 띄우고, 설계에 정의한 통신이 실제로 지나가는 경로를 따라 패킷(흰 점)이 흐르는 모습을 보여 줍니다. 장치 꺼짐 · 링크 단절 · CRC 오류를 일부러 일으키면 끊긴 구간을 피해 경로를 다시 계산합니다. 아래 움짤 후반부는 ETBN 사이 링크를 끊은 상태(빨간 점선)입니다.

![NMS 모니터 패킷 흐름](docs/images/nms_flow.gif)

### 6. 사이버보안 평가 (IEC 62443 / EN 50159)

VLAN을 보안 존으로 묶어 목표 보안 등급(SL-T)을 정하고, 요구사항 충족 여부와 갭을 표로 정리합니다. 존 · 컨듀잇 다이어그램과 평가 리포트를 파일로 내보냅니다.

![사이버보안 평가](docs/images/security.png)

### 7. 규격 도우미 챗봇

규격 원문 1,123개 조항을 검색해 근거 조항을 밝히고, **지금 열려 있는 설계가 그 조항에 맞는지** 판정합니다.

![규격 도우미](docs/images/chatbot.png)

## 주요 기능

**설계**
- 편성 수 · 중련 구성 → ETB 서브넷, Subnet Id, ETBN Id, 대표(가상) IP, R-NAT 주소를 규격 비트 필드대로 자동 계산
- ECN 주소 체계 3종(고정 편성 구조형 / 단일 서브넷 / 기능별 VLAN) 지원, 규격 정의인지 실무 관례인지 표시
- ETB 백본 최대 4개(제어망 · 멀티미디어망 분리), 백본마다 주소 공간을 따로 계산
- 스위치 포트 배정: 업링크 · 링 포트 · ETBN 고정 포트(X5~X8)를 피해서 장치를 빈 포트에 자동 배정
- 링 이중화(MRP / RSTP)와 목표 복구 시간 검사, ECN 링 / 사다리 배치 선택
- 장치 간 통신 설계: 송신 → 수신 장치, 데이터 종류, 주기, 크기로 ComId와 멀티캐스트 경로 계산
- 마법사를 다시 열면 기존 설계를 읽어 와 바뀐 항목만 반영하고, 사라지는 항목은 미리 경고

**검증 · 산출물**
- 설계 규칙 검사 44개, 위반마다 IEC 조항 표시
- ETBN 유니캐스트 · 멀티캐스트 라우팅 표와 `ip mroute` 설정문 생성
- 스위치 설정(WeOS) · cstinfo.json · TRDP XML · CSV · draw.io · 보안 리포트 내보내기
- 한국어 / 영어 전환, 라이트 / 다크 모드

## 구조

```mermaid
flowchart LR
    subgraph UI["React UI"]
        WZ["설정 마법사"]
        CV["결선도 캔버스"]
        TP["토폴로지 설계도"]
        NMS["NMS 모니터"]
        CHAT["규격 도우미"]
    end
    subgraph ENGINE["IEC 계산 엔진"]
        ADDR["주소 계산<br/>ETB · ECN · R-NAT"]
        COM["ComId · 멀티캐스트"]
        RULE["설계 규칙 검사 44개"]
        SEC["62443 · EN 50159 평가"]
    end
    STORE[("설계 상태<br/>Zustand · 프로젝트 JSON")]
    KB[("규격 지식베이스<br/>조항 1,123개")]
    OUT["내보내기<br/>WeOS · draw.io · cstinfo · CSV"]

    WZ & CV --> STORE --> ADDR & COM --> RULE
    STORE --> SEC
    STORE --> TP & NMS
    CHAT --> KB
    CHAT --> STORE
    RULE & TP & SEC --> OUT
```

## 기술적으로 어려웠던 점

**1. 규격을 계산 엔진으로 옮기기**
IEC 61375-2-5의 열차 주소는 `00001010.1bbxssss.sshhhhhh.hhhhhhhh/18`처럼 비트 단위로 정의돼 있습니다. 백본 번호, Subnet Id, ETBN Id, 대표 IP, R-NAT 변환을 비트 필드 그대로 구현하고, 규격 본문과 Annex의 예시값을 테스트 데이터로 고정해 계산 결과가 규격 예제와 정확히 같은지 확인했습니다.

**2. 규격끼리 반대로 말하는 부분**
같은 "링 이중화"라도 ETB 백본은 STP/RSTP가 금지되고 Link Aggregation이 필수인 반면, ECN은 MRP를 쓸 수 있습니다. IGMP snooping도 ETB에서는 쓰면 안 되고 ECN 스위치는 반드시 지원해야 합니다. 이런 차이를 검사 규칙과 화면 설명에 조항 번호와 함께 넣어, 처음 설계하는 사람도 헷갈리지 않게 했습니다.

**3. 실물 장비와 규격 맞추기**
ETBN의 X5~X8 포트는 데이터시트상 정전 시 우회(Bypass) 릴레이로 배선이 고정돼 있어 역할을 바꿀 수 없습니다. 실제 장비 데이터시트와 규격(Dir1 · Dir2 × line A · B)을 대조해 포트 역할을 고정하고, 실물 사진 위에 포트 번호를 그대로 표시했습니다.

**4. 큰 설계에서의 화면 성능**
장치가 많은 설계에서 드래그할 때마다 저장하면 화면이 끊겼습니다. 끄는 동안에는 화면만 갱신하고 손을 뗄 때 한 번만 저장하도록 바꿔 해결했습니다.

## 맡은 역할

팀 선임(TL)과 2인이 공동 개발했습니다.

| | 팀 선임 (TL) | 전유경 |
|---|---|---|
| **기획 · 설계** | 초기 구조 설계, 기능 기획 | 세부 기능 설계, UI 구조 개편 |
| **구현** | NMS 모니터 시뮬레이션, 사이버보안(62443 · EN 50159) 평가와 실장비 SSH 감사, draw.io 내보내기, ECN 링 · 사다리 배치 | UI 전면 개편(Mantine), 포트 단위 결선도와 실물 장비 사진, 포트 설정 · 미러링, mroute 편집기, VLAN 색상표 · 포트 멤버십, 스위치 벤더 선택, 네트워크 토폴로지 뷰, WeOS 설정 내보내기, IP 계획 편집, cstinfo 패널, NMS 흐름 애니메이션 · VLAN 경로 · 고장 툴바, 규격 도우미 챗봇, 한/영 언어팩, 3D 시작 화면 |
| **검증 · 배포** | 코드와 결과 검토, 사용 문서 | 자동 테스트, Ver 1.00 릴리스, exe 빌드 · 배포 |

## 기술 스택

`React 18` · `Vite 5` · `Mantine 7` · `Zustand` · `Three.js` · `Node.js (ssh2)` · `Python (pypdf, 규격 지식베이스 생성)` · `node:test` · `Claude Code`
