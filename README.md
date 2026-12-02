# ADC–PWM 전압 추종기
PA0 전압을 ADC1로 1 kHz에 읽어 PA8 PWM의 듀티로 변환하고 USART2로 전송한다. 후보는 DMA와 GPIO다. DMA 완료 때 PB0를 토글하므로 측정 에지와 듀티 갱신이 같은 샘플에 대응한다.

## VS Code + PlatformIO
이 폴더(platformio.ini가 있는 폴더)를 열고 PlatformIO 확장을 사용한다. 터미널 명령:

```sh
pio run -e nucleo_f103rb
pio run -e nucleo_f103rb -t upload
pio device monitor -b 115200
pio run -e proteus_f103c8
```

RB는 8 MHz 외부 클럭 입력(HSE Bypass)을 가정한다. Nucleo의 보드 리비전과 ST-LINK MCO 연결 구성을 먼저 확인한다. 실제 8 MHz 크리스털을 장착한 보드라면 `RCC_HSE_ON`으로 바꾼다. C8 환경은 8 MHz 크리스털 설정이며, 모델이 외부 클럭을 요구하는 방식에 맞게 구성한다. 외부 8 MHz 디지털 클럭을 OSC_IN에 직접 넣는 구성이라면 해당 환경도 BYPASS로 바꾼다. Proteus에는 `.pio/build/proteus_f103c8/firmware.elf`를 지정한다. 별도 회로 프로젝트는 포함하지 않는다.

| 기능 | C8 LQFP48 | RB LQFP64 | 설정 |
|---|---|---|---|
| ADC1_IN0 | PA0, 10번 | PA0, 14번 | 1채널, 55.5 cycles, ADC clock 12 MHz, TIM3 TRGO |
| TIM1_CH1 | PA8, 29번 | PA8, 41번 | PWM1, PSC=0, ARR=3599, 20 kHz |
| GPIO | PB0, 18번 | PB0, 26번 | 출력 Push-Pull, 완료마다 토글 |
| USART2 | PA2/PA3, 12/13번 | PA2/PA3, 16/17번 | 115200 8N1, 100 ms마다 상태 송신 |
| TIM3 | 내부 | 내부 | PSC=71, ARR=999, TRGO=Update, 1 kHz |
| DMA1 CH1 | 내부 | 내부 | ADC1→메모리, halfword/halfword, Circular, 1칸, 전송 완료 IRQ |

SYSCLK/APB2=72 MHz, APB1=36 MHz, TIM3=72 MHz. AD2 GND와 보드 GND를 공통 연결하고 PA0에는 0~3.3 V 범위만 인가한다. Proteus 가상 터미널 RXD는 PA2에 연결한다. 실보드는 ST-LINK VCP 터미널 또는 PA2에 연결한 AD2로 확인한다. 입력 1.65 V 및 VDDA 3.3 V를 가정하면 `adc=2048,ccr=1800,duty=50.0%` 부근이 예상된다. PA8 주기 50 µs, PB0 인접 에지 1 ms(상승→상승 2 ms)가 목표다. 실제 측정 결과는 별도로 기록한다.

## 출처와 변경점
- [04_ADC_DMA_TimTrigger](https://github.com/sckim/Stm32NucleoF103RB/tree/main/Examples/03_ADC/04_ADC_DMA_TimTrigger): main/MSP/IRQ를 기반으로 64 MHz→72 MHz, 2채널 평균→1채널 개별 샘플, 1초 통계→100 ms 상태 출력으로 변경.
- [05_TIM_PWM](https://github.com/sckim/Stm32NucleoF103RB/tree/main/Examples/06_Timers_RTC/05_TIM_PWM): TIM1 초기화와 PWM 시작 방식 재사용. CH3 제거, CH1을 20 kHz로 설정.
- [01_USART_printf](https://github.com/sckim/Stm32NucleoF103RB/tree/main/Examples/02_USART/01_USART_printf): USART 실습 참고. printf 리다이렉션은 복사하지 않고 ADC 예제의 snprintf + HAL_UART_Transmit 패턴 사용.

이 프로젝트는 기존 예제의 생성 소스를 수정한 버전이며 CubeMX `.ioc`는 포함하지 않는다. CubeMX에서 위 설정으로 `.ioc`를 별도 생성할 때는 MSP의 TIM1/GPIO 초기화를 CubeMX에 맡기고, 사용자 로직만 해당 USER CODE 구간으로 옮긴다. `WHILE` 구간의 기본 루프를 중복 복사하지 않는다.

## 시연 동영상
촬영 후 YouTube 링크와 공개 방식(전체 공개 또는 비공개+공유)을 여기에 기입한다.
