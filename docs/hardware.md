# Hardware e installazione

## Modulo interno

Riferimento documentato: Tuya WBR3, Realtek RTL8720CF, 2 MiB flash, alimentazione nominale 3,3 V. Riferimento Parkside: PAMRS 1000 A1 con modulo WBR3; non prova la compatibilità con ogni PMRA/PAMR. Il codice SF8B101_Main_V1.7 è una lettura provvisoria di una fotografia di riferimento, da verificare sulla PCB reale.

### Pin da verificare (numerazione del modulo, vista del produttore)
| Pad | Funzione WBR3 attesa | Impiego |
|---|---|---|
| 1 | NC | Non collegare senza verifica |
| 2 | GPIO A7 | Non richiesto dal bridge |
| 3 | EN | Reset/enable, da verificare |
| 4–7 | GPIO | Non richiesti dal bridge |
| 8 | VCC | 3,3 V |
| 9 | GND | Massa comune |
| 10 | GPIO | Non richiesto dal bridge |
| 11 | PA16 / LOG TX | Debug/programmazione |
| 12–14 | GPIO | Non richiesti dal bridge |
| 15 | PA13 / RX | Da TX MCU |
| 16 | PA14 / TX | Verso RX MCU |

Questa tabella è una base di lavoro da confrontare con datasheet e scheda fisica prima di collegare. Non garantisce che i pad non necessari siano scollegati sulla centralina. Non confondere UART diagnostica del robot e UART Wi-Fi. NiceMCU XH-WB3S/BK7238 è un'alternativa non equivalente: alimentazione e UART sembrano coincidere, reset e GPIO no. Non è il target iniziale.

### Programmazione da banco
- USB-TTL con livelli 3,3 V, alimentatore stabilizzato 3,3 V (500 mA minimo proposto, 1 A preferibile), massa comune; mai 5 V sui segnali.
- UART di download/log distinta da UART applicativa: PA15 (LOG RX, pad inferiore da identificare), PA16 (LOG TX), PA00 (strap boot), EN.
- Consultare la procedura di ingresso ROM del chipset e verificare la condizione dei pin prima del reset: non assumere che basti la UART applicativa.
- Usare ltchiptool come programmatore, non come firmware. Leggere e verificare due backup completi da 2 MiB prima di scrivere. Non pubblicare dump.
- Conservare l'accesso a recovery UART e boot/reset dopo il montaggio. Non saldare definitivamente prima di collaudare OTA.

### Centralina
Verificare continuità a scheda disalimentata, 3,3 V sotto carico, livelli logici, eventuali componenti SMD non popolati; non ponticellare componenti mancanti senza identificarli. PB10/PB11 sono riferimenti da discussioni di altre revisioni, non un pinout garantito per questa.

## Montaggio accessibile
1. Prototipo cablato e testato da banco.
2. Tutorial illustrato con orientamento, protezione ESD, disconnessione batteria, verifica ponti e continuità.
3. Valutare adattatore a contatti elastici (pogo pin), fissaggio con pressione controllata, resistenza di contatto, vibrazioni, umidità, ossidazione, cicli termici.
4. Adesivo conduttivo all'argento o lega a bassa temperatura sono alternative da validare, non una soluzione già approvata. Non usare comune colla isolante per il collegamento.
5. Non modificare la tenuta del robot o interferire con sensori, arresto, carica o parti mobili.

## Modulo esterno
Target candidato: Seeed XIAO ESP32S3 Sense, camera e PSRAM; verificare revisione e memoria effettiva all'acquisto. Solo questa scheda per MVP Vision, senza IMU/GPS/sensori aggiuntivi. Eventuali dati dai sensori originali preferibili. Contenitore compatto removibile con finestra ottica, protezione pioggia/condensa e fissaggio sicuro. Alimentazione e punto di prelievo da definire dopo disassemblaggio; dimensionare conversione, protezione, consumo e spegnimento senza compromettere batteria/BMS.

Possibile montaggio sul posteriore originale per marcia invertita, non ancora deciso. Mantenere visibilità e accesso ai comandi di emergenza.
