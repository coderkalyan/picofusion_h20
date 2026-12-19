# Firmware integration notes (picofusion H20 R2)

## U2 ICM-45686 (SPI2)

- Disable the AP_SDO (pin 1) internal pull-up while SPI is active:
  `pads_ap_sdo_pe_trim_d2a[0] = 0` (DS-000577 pin table).
- Disable the pin 9 internal pull-up; pin 9 is driven as FSYNC from PB10 (TIM2_CH3)
  (optional R12 pull-down, DNP): `pads_int2_pe_trim_d2a[0] = 0` (DS-000577 pin table).

## U4 BMP581 (I2C3, 0x47)

- INT is tied to GND: keep `INT_CONFIG.int_en = 0`, the reset default
  (BST-BMP581-DS004 section 6.2).

## U5 AT24CS64 (I2C3, 0x50)

- The factory 128-bit serial number is at I2C address 0x58, word address 0x0800:
  do a dummy write, then read all 16 bytes from the start of the block. The address
  pointer is shared with the array, so the next array read must start with a
  dummy write too (DS20006296 section 8.4).

## U1 STM32F413: HSE

- Y1 is a 16 MHz CMOS oscillator on PH0: set `RCC_CR.HSEBYP` before `HSEON`
  (RM0430 section 6.2.1). PH1 is unconnected.

## U1 STM32F413: PC13-PC15

- PC14 is DRDY (ICM-45686 INT) and PC15 is the ICM-45686 chip select: leave the
  LSE off (`RCC_BDCR.LSEON = 0`); run the RTC from LSI if it is needed.
- These pins sit behind the backup-domain power switch: outputs at most 2 MHz
  (DS11581 pin table note 4). The chip select is GPIO-driven, not SPI2 NSS.

## U1 STM32F413: USB VBUS detect (PA9)

- PA9 senses VBUS through a 10K/15K divider (3.0 V at 5 V VBUS), not the direct
  connection the OTG_FS VBUS sensing expects: it loads PA9 with about 200 µA
  when enabled (DS11581 USB OTG FS note). Keep `OTG_GCCFG.VBDEN = 0`, force
  B-session valid (`OTG_GOTGCTL.BVALOEN = BVALOVAL = 1`), and read PA9 as a
  GPIO for the connect state (DS11581 figure 82).

## U1 STM32F413: UART RX inputs

- Enable the internal pull-ups on PA10 (USART1 RX, GNSS) and PA3 (USART2 RX,
  telemetry); they float if the carrier leaves those castellations unconnected.

## U6 TJA1051TK/3 CAN transceiver

- S (CAN_SILENT, PC13) has a 100K pull-up: the transceiver is silent (receive
  only) until firmware drives PC13 low.

## D22/D23 status LEDs (PB12)

- One push-pull pin drives both LEDs: high lights D22 (blue), low lights D23
  (red), input (Hi-Z) turns both off. Showing both needs toggling.
