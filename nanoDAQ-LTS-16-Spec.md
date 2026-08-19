# nanoDAQ-LTS-16 스펙 요약

지금 테스트에 쓰고 있는 유닛(S/N 2605201, 16채널, Differential, Full Scale ±1 psi) 기준
정리입니다. 출처: Chell `nanoDAQ-LTS Data Sheet` (SL0100-1.9) + 이 유닛의 실제 설정값.

## 핵심 스펙

| 항목 | 값 |
|---|---|
| 모델 | nanoDAQ-LTS-16 (16채널) |
| 측정 타입 | Differential (차압) |
| **측정 범위 (Full Scale)** | **±1 psi (약 ±6.9 kPa)** |
| 출력 해상도 | 16비트 (0~65535 → -FS ~ +FS 선형 스케일링) |
| 시스템 내부 해상도 | 24비트 |
| 최대 데이터 취득 속도 | 채널당 200 Hz |

## 정확도 (±1 psi / 7 kPa 레인지 기준)

데이터시트의 "7 kPa (1 psi)" 행 기준:

| 항목 | 값 |
|---|---|
| 분해능 (Resolution) | 0.21 Pa (≈ 0.00003 psi) |
| 표준편차 (노이즈) | 5 Pa (≈ 0.0007 psi) |
| **측정 불확도 (오차)** | **±20 Pa ≈ ±0.003 psi (Full Scale의 0.3%)** |

→ 실사용 기준으로, **±0.003 psi보다 작은 변화는 노이즈로 봐야** 합니다.

## 안전 한계

| 항목 | 값 |
|---|---|
| Proof Pressure (파손 없이 견디는 압력) | 50 psig (64.5 psia) — ≤8 psid 레인지 기준 |

## 참고: Absolute 모드로 전환 시 (지금은 Differential로 사용 중)

웹 UI의 Advanced 탭에 `Absolute Output Scaling: 15000 ~ 115000`으로 설정되어 있는데,
이는 데이터시트의 "FS ≤ 5 psi" 절대압력 인코딩 구간과 일치합니다.

| 항목 | 값 |
|---|---|
| 절대압력 측정 범위 | 15 ~ 115 kPa (2.2 ~ 16.7 psia) |
| 절대압력 오차 | ±50 Pa (0.04% FS) |

## 환경/일반 스펙

| 항목 | 값 |
|---|---|
| 동작 온도 범위 | -40°C ~ +100°C |
| 보정(compensated) 온도 범위 | 20°C ~ 100°C (옵션: -20°C ~ 100°C) |
| 이 유닛의 실제 공장 온도보정 커버 범위 | 약 0.75°C ~ 88.68°C (웹 UI에서 실측 확인) |
| 밀폐 등급 | IP67 |
| 통신 | Ethernet (TCP/UDP, 포트 101), CAN |
| 전원 | 8~25V DC |

관련: [[Troubleshooting-and-Firmware-Quirks]]의 온도 관련 항목도 참고하세요.
