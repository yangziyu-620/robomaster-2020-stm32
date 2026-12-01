# RoboMaster 2020 STM32 Modules

RoboMaster 2020 season peripheral test projects for the STM32F427IIHx (DJI RoboMaster development board type A). Each folder is a standalone STM32CubeMX + Keil MDK-ARM project.

These projects were originally separate repositories and were merged here with `git subtree`, so each folder keeps its full commit history.

| Folder | Purpose | Peripherals (from `.ioc`) |
|---|---|---|
| [Chariots](Chariots) | Main chassis car, PWM motor and servo control | TIM2, TIM4, TIM5, TIM8 |
| [IMU](IMU) | Onboard IMU reading | SPI5, USART6 |
| [RemoteControl](RemoteControl) | DR16 remote receiver (DBUS) decoding | USART1 + DMA, USART6 |
| [RM_OLED](RM_OLED) | OLED display and ADC buttons | SPI1, ADC1 |
| [SDCard](SDCard) | SD card read and write with FatFs | SDIO, FATFS, USART6 |
| [USB](USB) | USB device (virtual COM) | USB_OTG_FS, USART6 + DMA |
| [UWB](UWB) | UWB positioning module over CAN | CAN1, CAN2, USART6 |

## Build

Open the `.ioc` file in STM32CubeMX to regenerate code, or open the project in `MDK-ARM/` with Keil uVision 5.

## Related

- [Infantry_NCEPUer](https://github.com/yangziyu-620/Infantry_NCEPUer): full infantry robot firmware (FreeRTOS)
- [cubemx_learn](https://github.com/yangziyu-620/cubemx_learn): STM32F407 CubeMX learning notes
