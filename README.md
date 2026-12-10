# MyArduino UNO R3 (KiCad)

Arduino UNO R3의 공개 회로도를 참고하여 회로도 작성부터 PCB 배치·배선, 제조용 Gerber 출력까지 직접 진행한 KiCad 하드웨어 설계 프로젝트입니다.

단순히 기존 보드를 사용하는 데 그치지 않고, 전원 공급과 자동 전원 선택, USB 통신, 메인 마이크로컨트롤러 및 입출력 핀 구성을 회로 단위로 분석하고 실제 PCB로 구현하는 것을 목표로 제작했습니다.

## 주요 구성

- **메인 MCU:** ATmega328P-PU
- **USB-시리얼 인터페이스:** ATmega16U2
- **클록:** 16 MHz 크리스털
- **전원 입력:** USB Type-B 및 DC 배럴 잭
- **전원 회로:** 5 V / 3.3 V 레귤레이터와 자동 전원 선택 회로
- **보호 회로:** USB 폴리퓨즈 및 USB 데이터 라인 ESD 보호
- **사용자 인터페이스:** Reset 버튼, 전원·송수신·온보드 LED
- **확장 인터페이스:** Arduino UNO R3 형식의 디지털, 아날로그, 전원 헤더 및 ICSP 헤더
- **PCB 사양:** 2층, 두께 1.6 mm

## 설계 구조

회로도는 기능에 따라 세 개의 계층 시트로 나누었습니다.

| 시트 | 내용 |
| --- | --- |
| `Power.kicad_sch` | USB/DC 전원 입력, 5 V·3.3 V 생성, 전원 자동 선택 및 보호 회로 |
| `untitled.kicad_sch` | ATmega16U2 기반 USB 통신 및 TX/RX 표시 회로 |
| `ATmega328.kicad_sch` | ATmega328P, 클록·리셋 회로, 핀 헤더와 ICSP 인터페이스 |

최상위 시트인 `MyArduino.kicad_sch`에서 각 기능 블록을 연결합니다.

## 저장소 구성

```text
.
├── MyArduino.kicad_pro       # KiCad 프로젝트
├── MyArduino.kicad_sch       # 최상위 회로도
├── MyArduino.kicad_pcb       # PCB 레이아웃
├── Power.kicad_sch           # 전원부 회로도
├── ATmega328.kicad_sch       # 메인 MCU 회로도
├── untitled.kicad_sch        # USB 인터페이스 회로도
├── symbols/                  # 프로젝트 전용 심볼
├── footprints/               # 프로젝트 전용 풋프린트
├── 3dmodels/                 # 프로젝트 전용 3D 모델
└── Gerbers/                  # PCB 제조용 Gerber 및 드릴 파일
```

## 확인 방법

1. KiCad를 설치합니다.
2. 저장소를 내려받거나 압축을 해제합니다.
3. `MyArduino.kicad_pro`를 열어 회로도와 PCB를 확인합니다.
4. PCB Editor의 3D Viewer에서 보드의 조립 형상을 확인할 수 있습니다.

## 제작 파일

`Gerbers/` 폴더에는 동박, 솔더 마스크, 실크스크린, 보드 외곽선 및 드릴 파일이 포함되어 있습니다. PCB 제조를 의뢰하기 전에는 사용하려는 제조사의 규격에 맞게 다음 항목을 다시 확인해야 합니다.

- 보드 외곽선과 가공 홀
- 선폭, 간격, 비아 및 홀 크기
- 풋프린트의 치수와 부품 방향
- DRC/ERC 결과
- Gerber 및 드릴 파일의 레이어 정합

## 프로젝트를 통해 경험한 내용

- 데이터시트와 레퍼런스 회로를 바탕으로 한 회로 분석
- 기능별 계층 회로도 설계와 네트워크 연결
- 부품 선정, 심볼·풋프린트 및 3D 모델 적용
- 2층 PCB 부품 배치와 배선
- 제조용 Gerber·드릴 데이터 생성

## 주의사항

이 저장소는 개인 학습 및 포트폴리오 목적의 설계 결과물입니다. 실제 제작·사용 전에는 반드시 ERC/DRC, 전원 극성, 정격, 부품 재고와 풋프린트를 직접 검증해야 합니다. 또한 Arduino UNO R3와의 완전한 전기적·기계적 호환성을 보증하지 않습니다.

## 참고

- [자작 Arduino 제작 과정 블로그](https://littlebitodd-developer.tistory.com/category/Project/%EC%9E%90%EC%9E%91%20Ardunio%20%EC%A0%9C%EC%9E%91%28%EC%99%84%EB%A3%8C%29) — 회로 분석부터 설계와 제작까지, 이 프로젝트를 진행한 과정을 정리한 기록입니다.
- [Arduino UNO Rev3 하드웨어 문서](https://docs.arduino.cc/hardware/uno-rev3/)
- [KiCad 공식 문서](https://docs.kicad.org/)

## License

별도의 라이선스가 명시되어 있지 않으므로, 설계 파일의 복제·수정·배포가 필요한 경우 저장소 소유자에게 먼저 문의해 주세요.
