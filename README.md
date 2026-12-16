# 안녕하세요.
저는 홍다훈입니다.

## About
- **관심 직무:** 반도체 디지털 설계 검증 (RTL 설계 · SystemVerilog/UVM 검증)
- **강점:** RTL 설계부터 UVM 검증, FPGA 보드에서 확인하는 단계까지 혼자 끝까지 진행해 봤습니다. 문제가 생기면 로그를 단계별로 따라가며 원인 구간을 좁히고, 해결하지 못한 부분은 한계로 정리합니다.

## 학력
- 고려대학교 (세종) 반도체물리학 졸업
- Ondevice AI 시스템반도체 설계 과정 2기 수료
- 팹리스 아카데미

## 기술
- **설계:** Verilog, SystemVerilog (FSM, Datapath, FIFO, RV32I Single-Cycle CPU)
- **검증:** UVM (Sequence/Driver/Monitor/Scoreboard/Coverage), Functional · Cross Coverage, Testbench 작성, 파형 디버깅
- **FPGA:** Xilinx Vivado, Basys3, MicroBlaze + AXI4-Lite Custom IP
- **인터페이스:** UART, SPI, I2C, CAN
- **임베디드:** C (STM32 bare-metal, FreeRTOS), Embedded Linux 보드
- **기타:** Python, Git

## 프로젝트

### [Zonal 아키텍처 기반 보행자 감지 경고 시스템](./교육/Fabless.md)
> 개인 프로젝트 · 2026.11 ~ 2026.12 · Telechips TOPST 보드 3종 · 저장소 비공개(요약만 기재)

- **구성:** AI-G(보행자 검출) → TCP → D3-G(위험 판단) → CAN → VCP-G(LED · 모터 경고)
- **내가 구현한 것:** D3-G 판단 게이트웨이(Python, 박스 높이 30%/60% 기준 3단계), AI-G 결과 전송 스크립트, IPC를 거치는 CAN 전송 경로, 대시보드 연동
- **결과:** SAFE → WARNING → DANGER 전환과 LED · 모터 반응을 2분 이상 연속 시연
- **문제 해결:** CAN 전송이 멈추는 오류를 전송 횟수 로그로 추적해 "전원 인가 후 약 128회" 한도로 원인 범위를 좁히고, 중복 전송 제거로 우회
- **한계:** 128회 한도의 근본 원인은 미해결, heartbeat · 부저 미구현, 녹화 영상 입력
