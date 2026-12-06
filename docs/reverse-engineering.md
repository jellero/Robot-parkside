# Reverse engineering UART

## Ipotesi da dimostrare
La porta prevista per Tuya è attiva anche nel firmware non-smart. Non confondere il connettore diagnostico con la UART applicativa. La presenza dei pad non prova l'abilitazione del protocollo.

## Sequenza
- Identificare modello, IAN, codice PCB, MCU e revisione firmware.
- Foto di entrambe le facce; confronto con scheda smart, identificazione di componenti mancanti e continuità.
- Ascolto passivo tramite analizzatore logico/USB-TTL RX con massa comune. Non collegare TX fino alla verifica di tensioni e direzione.
- Test 9600 e 115200 baud, 8N1, senza flow control, registrando timestamp e byte grezzi. Nessuna risposta spontanea non implica UART inattiva.
- Robot immobilizzato, gruppo lame disabilitato in sicurezza prima dei test attivi.
- Inviare singole richieste informative; verificare checksum, risposta, tempi e direzione. Non provare comandi di movimento casuali.
- Se risponde, acquisire handshake, product info, stato e mappa datapoint. Confrontare con documentazione del modello.
- Verificare disponibilità di direzione, stop, feedback ruote e sensori. Non presumere che i comandi diagnostici interni siano accessibili via Tuya.

## Frame Tuya standard
Header 55 AA, versione (1 B), comando (1 B), lunghezza big-endian (2 B), payload, checksum (somma modulo 256 dei byte precedenti). Payload binario, non ASCII.

| Richiesta informativa | HEX |
|---|---|
| Heartbeat | 55 AA 00 00 00 00 FF |
| Product info | 55 AA 00 01 00 00 00 |
| Modalità | 55 AA 00 02 00 00 01 |
| Stato | 55 AA 00 08 00 00 07 |

Risposte heartbeat di esempio, non acquisite dal nostro robot: 55 AA 03 00 00 01 00 03 oppure 55 AA 03 00 00 01 01 04. Il DP 115 (MachineControlCmd) e DP 121 (Backward Blade Stop) sono riportati nel reverse engineering di riferimento; verificare modello, tipo, direzione e significato. Nessuna modifica alle protezioni o al comportamento delle lame.

## Log
Formato consigliato JSONL: ts_monotonic_ms, direction, baud, hex, frame_valid, checksum_valid, note. Conservare tracce prive di identificativi/credenziali. Acquisire eventi riproducibili, non alterare firmware originale.

## Gate
G1: almeno una risposta verificata. G2: telemetria riproducibile. G3: disponibilità del movimento direzionale e stop locale dimostrata. Se G3 fallisce, limitarsi alle funzioni operative documentate.
