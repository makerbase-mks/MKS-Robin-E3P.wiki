# Motherboard connect
  - MKS TS35-E3 connect to MKS Robin E3P motherboard by EXP1,EXP2

# Marlin firmware setting
  - MKS UI
    - If you download [Mks-Robin-Nano-Marlin2.0-Firmware](https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware)

      - You only set default_envs = mks_robin_e3p and set #define MOTHERBOARD BOARD_MKS_ROBIN_E3P

    - If you download [marlin2.0.6](https://codeload.github.com/MarlinFirmware/Marlin/zip/2.0.6)

      - Configuration.h file : enable **#define TFT_LVGL_UI_SPI**

  - 128x64 Marlin UI
    - Configuration.h file : enable **#define SPI_GRAPHICAL_TFT**

    - Configuration.h file : enable **#define TOUCH_SCREEN**


  - Color Marlin UI
    - Configuration.h file : enable **#define TFT_480x320_SPI**

    - Configuration.h file : enable **#define TOUCH_SCREEN**

