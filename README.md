<div align="center">

# RMP System (Risk Management Program)

[![시연 영상](https://img.youtube.com/vi/XCVWKAqvQ0w/hqdefault.jpg)](https://www.youtube.com/watch?v=XCVWKAqvQ0w)

**유해물질 취급 현장의 출입 보안과 자동 입출고를 통합 관리하는 스마트 안전 시스템 🛡️**

</div>

# 서비스 소개

산업 현장과 연구소에서 필수적으로 사용되는 유해물질(HF, HCl 등) 취급 과정의 안전사고를 예방하고, 인원 출입과 물품 반출·반납 이력을 체계적으로 관리하기 위해 기획했습니다.

단순 설비 자동화를 넘어 PLC에 센서·통신·3D 디지털 트윈·통합 관제 UI를 결합해 산업 보안 영역까지 확장하는 데 초점을 맞췄습니다. 바코드 사원증 인증, 라이트 커튼 기반 안전 인터록, MELSOFT Gemini 디지털 트윈, Genesis64 관제 시스템을 하나로 연결해 현장 상태를 실시간으로 통제하도록 설계했습니다.

전체 흐름은 작업자가 GOT 화면과 바코드 리더기로 출근 및 본인 인증을 완료하는 것에서 시작됩니다. 반출·반납할 물품을 선택하면 서보모터가 초기화(Homing) 후 자동 입출고를 수행하며, 이 과정의 모든 설비 동작과 인원별 이력은 3D 디지털 트윈과 관제 UI에 실시간으로 반영됩니다.

# 프로젝트 기간 및 개발 환경

- **진행 기간**: 2025.03 ~ 2025.08 (2025 KOREA MECA CUP 출품작)
- **제어기 및 HMI**: Mitsubishi PLC (Q 시리즈, R 시리즈), GOT
- **시뮬레이션 및 관제**: GX Works3, MELSOFT Gemini, ICONICS Genesis64 (GraphWorX64)
- **언어 및 통신**: Python, C#, Ethernet, RS232
- **하드웨어 및 안전 장치**: 서보모터(X·Z축), 리니어 모터, 라이트 커튼, 바코드 리더기, 비상 정지 스위치, 3색등·부저, 웹캠(CCTV)

# 주요 기능 소개

### 1. 기구 설계 및 안전 시스템

- 액추에이터를 제외한 기구 구성 요소 전체와 회로도 설계 및 배선 작업을 자체적으로 제작·구성했습니다.
- X축과 Z축에 서보모터를 적용해 정밀한 선형 기동을 구현하고, 축 간 직각도 오차를 0.1 미만으로 유지했습니다.
- 설비 작동 중 라이트 커튼이 물체나 작업자 접근을 감지하면 즉시 동작을 정지하도록 안전 인터록을 구성했습니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

### 2. PLC 제어 및 통신 연동

- Mitsubishi Q/R 시리즈 PLC와 GOT 간 이더넷 연동 및 바코드 리더기 RS232 통신 연동을 구현했습니다.
- 위치제어 M코드를 활용한 서보 순차제어와 DA 출력 기반 리니어 모터 제어를 GX Works3 래더 로직으로 작성했습니다.
- 비상 정지·안전 스위치 입력과 3색등·부저 출력을 연동해 현장 설비 상태를 직관적으로 알리도록 구성했습니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

### 3. MELSOFT Gemini 디지털 트윈

- Mitsubishi Q 시리즈와 R 시리즈 PLC를 통합해 MELSOFT Gemini 환경과의 실시간 통신을 구현했습니다.
- Python 스크립트로 서보모터의 파라미터를 실시간 수집해, 실제 기구의 움직임을 3D 시뮬레이션 화면에 동일하게 재현했습니다.
- 현장 설비 동작을 3D 디지털 트윈 형태로 동시 확인해 설비 상태 점검과 검증 효율을 높였습니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

### 4. Genesis64 통합 관제 UI

- 출근자 현황 실시간 모니터링, 인원별 활동 로그 추적, 유해물질(HF·HCl) 반납·반출 이력 데이터 기록 기능을 구현했습니다.
- 작업 진행 단계(시작–수거–반납–완료)와 진행률을 시각화하고, 웹캠(CH-1·CH-2)을 연동해 현장 영상을 실시간으로 확인할 수 있습니다.
- 비인가 접근이나 이상 상황이 발생하면 관제 화면에서 즉시 경고 알림을 표시해 현장 보안 대응력을 높였습니다.

<img width="220" height="305" alt="02b1ff4e3adda4a6c06698791de0a473 (1)" src="https://github.com/user-attachments/assets/9a3c1bfa-6212-42a2-9acc-0c2c5847ebad" />

# 동작 흐름

1. GOT 화면에서 `출근` 버튼을 누른 뒤 사원증을 바코드 리더기에 인식해 본인 확인 및 출근 등록
2. `물품 반납/반출` 버튼을 누르고 사원증을 재인식해 작업자 권한 검증
3. 자동 입출고 기구의 서보모터 초기화(Homing) 완료 대기
4. 반납·반출 대상 물품 및 항목을 선택해 자동 입출고 동작 실행
5. 작업 완료 후 Genesis64 관제 UI와 MELSOFT Gemini 시뮬레이션에 결과 및 이력 실시간 반영

# 시스템 아키텍처

<img width="447" height="447" alt="images" src="https://github.com/user-attachments/assets/85b2baf8-fc28-404c-b014-687192dd26d1" />

# 팀원 소개

| 담당 파트 | 이름 |
| :--- | :---: |
| 👑 팀장 | 김진환 |
| ⚙️ 기구 설계 | 이홍진 |
| 🖥️ 디지털 트윈 | 최민규 |
| 🛠️ PLC 제어·관제 UI | **이준혁** |
