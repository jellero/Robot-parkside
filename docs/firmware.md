# Firmware completamente custom

C/C++ applicativo proprietario del progetto, SDK nativi del chipset. Non usare ESPHome, OpenBeken, Tasmota o Tuya Cloud. Nessuna UART software. FreeRTOS soltanto come infrastruttura se necessaria allo stack Wi-Fi del produttore; non introdurre task applicativi inutili. Bare-metal completo non verificato.

## WBR3
SDK candidato: Realtek Ameba-Z2. Verificare pinmux UART hardware sui PA13/PA14 e console ROM separata PA15/PA16 sul target reale. Non affidarsi al numero di UART senza verifica.

Moduli previsti: uart_driver (ISR + ring buffer), wifi_manager, transport, frame_decoder, config_store, ota_manager, watchdog, safety_state. Macchina a stati non bloccante. Separare I/O UART da rete; contatori overflow, framing, checksum e tempi; niente replay dei movimenti.

v0.1: bridge diagnostico bidirezionale, ASCII/HEX, timestamp, baud configurabile, log, OTA, riavvio, accesso di emergenza. TX esplicito, modalità passiva di default. v0.2: parser Tuya con limiti di lunghezza, resync, timeout e checksum. v0.3: handshake e heartbeat locale. v0.4: telemetria. v0.5: controllo solo dopo verifica sperimentale.

## ESP32-S3 Vision
SDK ESP-IDF, firmware custom, camera driver nativo, PSRAM, streaming JPEG iniziale, gestione Wi-Fi AP+STA, collegamento autenticato WBR3, acquisizione frame con timestamp, rilevamento basilare ostacoli (modelli da valutare), watchdog, OTA. Niente SLAM completo a bordo nel primo prototipo.

## OTA
Due slot applicativi ove supportati da bootloader e flash layout effettivi. Immagini autenticate, controllo integrità, compatibilità hardware e versione, verifica prima di attivare, auto-test e ritorno al firmware valido in caso di avvio fallito. Non assumere rollback nativo WBR3: dimostrarlo o mantenere recovery fisico. Nessun aggiornamento mentre il robot può muoversi; prevedere comportamento sicuro su perdita alimentazione e rete. Non incorporare credenziali nel repo.

## Struttura prevista
firmware/wbr3/ e firmware/vision/ con src, include, test, configurazione build; tools/ per console, decoder e uploader. Nessun sorgente compilabile presente al momento: SDK, toolchain, pinmux e partizioni da verificare prima del codice specifico.
