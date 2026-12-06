# Riferimenti e qualità delle evidenze

Riferimenti raccolti durante la discussione progettuale. I link sono punti di partenza; non tutti sono stati nuovamente controllati in questa sessione. Le specifiche del modulo e del protocollo devono essere confrontate con la documentazione primaria e con misure sulla PCB effettiva.

## Hardware e SDK
- [Tuya WBR3 datasheet](https://developer.tuya.com/en/docs/iot/wbr3-module-datasheet?id=K9dujs2k5nriy)
- [Tuya WBR3 MCU serial communication](https://developer.tuya.com/en/docs/iot/wbr3-module-mcu-serial-communication-instructions?id=K9pfgdk62ae6g)
- [WBR3 LibreTiny board reference](https://docs.libretiny.eu/boards/wbr3/) — pinout/flash/recovery, non framework applicativo scelto.
- [Realtek Ameba-Z2 SDK](https://github.com/Ameba-AIoT/ameba-rtos-z2)
- [ltchiptool](https://github.com/libretiny-eu/ltchiptool)
- [XH-WB3S reference](https://docs.libretiny.eu/boards/xh-wb3s/) — alternativa, non target.
- [Seeed XIAO ESP32S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)
- [ESP-IDF](https://github.com/espressif/esp-idf)
- [esp32-camera](https://github.com/espressif/esp32-camera)
- [esp-webrtc-solution](https://github.com/espressif/esp-webrtc-solution)

## Parkside e protocollo
- [ParksideRobomower wiki](https://github.com/sven337/ParksideRobomower/wiki)
- [Tuya protocol reverse engineering](https://github.com/sven337/ParksideRobomower/wiki/Tuya-protocol)
- [Tuya universal serial protocol](https://developer.tuya.com/en/docs/iot/tuya-cloud-universal-serial-port-access-protocol?id=K9hhi0xxtn9cb)
- [PARKSIDE_PMRA](https://github.com/Nekraus/PARKSIDE_PMRA)
- [Discussione retrofit PAMR 500 A1](https://www.boards.ie/discussion/2058414308/adding-wi-fi-and-bt-to-lidl-parkside-20v-pamr-500-a1-robot-mower)

## Visione e navigazione
- [stella_vslam](https://github.com/stella-cv/stella_vslam)
- [Nav2](https://github.com/ros-navigation/navigation2)
- [Fields2Cover](https://github.com/Fields2Cover/Fields2Cover)
- [ESP-DL](https://github.com/espressif/esp-dl)
- [ESP-Detection](https://github.com/espressif/esp-detection)
- [OpenMower](https://github.com/ClemensElflein/OpenMower)
- [OpenCV](https://github.com/opencv/opencv)

## Stato evidenze
- Documentato su hardware di riferimento: WBR3 sul PAMRS 1000 A1; protocollo Tuya e funzioni operative.
- Da verificare sul target: esatto codice PCB, presenza alimentazione e componenti, pinout effettivo, UART attiva, direzione, arresto, odometria, sensori e OTA.
- Scelte progettuali: due moduli custom, niente sensori aggiuntivi MVP, marcia invertita come esperimento, elaborazione IA a eventi.
- Nessun risultato sperimentale proprio disponibile; non confondere riferimenti di terzi e misure del progetto.
