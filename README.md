# Robot Parkside — AI Retrofit

Progetto DIY per trasformare un robot rasaerba Parkside in una piattaforma di navigazione visiva e ispezione intelligente a basso costo, mantenendo la centralina originale e le protezioni di fabbrica.

**Stato: specifiche iniziali / ricerca. Nessun firmware è ancora compilato o collaudato.** La scheda del robot dell'utente non è ancora identificata con certezza; la PCB con Wi-Fi analizzata finora è un riferimento, non la sua scheda.

## Architettura

```mermaid
flowchart TD
  C[PC / Cloud: mappa, navigazione, interpretazione IA] <-->|Wi-Fi domestico| V[Modulo Vision: ESP32-S3 + camera]
  V <-->|Wi-Fi locale autenticato| W[WBR3 interno: firmware custom]
  W <-->|UART hardware| P[Centralina originale Parkside]
  P --> M[Motori e protezioni originali]
```

- **Interno:** Tuya WBR3 / Realtek RTL8720CF, firmware C/C++ custom, UART nativa, diagnostica e OTA. Nessun Tuya Cloud, ESPHome, OpenBeken o Tasmota.
- **Esterno:** ESP32-S3 con camera e PSRAM (XIAO ESP32S3 Sense come candidato), firmware custom, contenitore removibile e alimentazione da definire dopo lo smontaggio. Nessun IMU, GPS o sensore aggiuntivo nel primo prototipo.
- **Server:** mappatura visiva persistente, localizzazione, pianificazione percorsi, ispezione e analisi semantica su richiesta.
- **Sicurezza:** la rete e l'IA non sono dispositivi di sicurezza; arresto locale verificabile, protezioni originali inalterate. Prove di movimento iniziali con lame disabilitate e area controllata.

## Obiettivi e prodotto

Kit retrofit con adattatore interno specifico per modello e modulo Vision esterno riutilizzabile. Tutorial di montaggio accessibile, valutazione di adattatore a contatti elastici senza saldatura. Mappatura una tantum; eventuale abbonamento per interpretazione IA continua e ispezioni in ambienti variabili. La navigazione ordinaria non deve dipendere da richieste a un modello generativo.

## Documentazione

- [Hardware, pinout, programmazione e montaggio](docs/hardware.md)
- [Reverse engineering e piano test UART](docs/reverse-engineering.md)
- [Firmware custom e OTA](docs/firmware.md)
- [Protocollo wireless](docs/protocol.md)
- [Visione, navigazione e mappatura](docs/vision-navigation.md)
- [Sicurezza e collaudo](docs/testing.md)
- [Prodotto, costi e roadmap](docs/roadmap.md)
- [Fonti tecniche e stato delle evidenze](docs/references.md)

## Prima milestone

Dimostrare il collegamento UART sulla centralina senza Wi-Fi, acquisire risposte reali e verificare se sono disponibili comando direzionale, arresto affidabile e telemetria di posizione/ruote. Solo dopo sviluppare il controllo del moto. Non assumere che la presenza del footprint implichi firmware Tuya attivo.

## Licenza

Da decidere prima della distribuzione. Non sono inclusi firmware originali, dump, credenziali o dati privati.
