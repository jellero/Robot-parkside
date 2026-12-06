# Protocollo di comunicazione — bozza v0

ESP32-S3 Vision in modalità AP+STA; WBR3 client della rete privata, Vision client del Wi-Fi domestico. Verificare riconnessione e vincolo di canale AP+STA. ESP-NOW non scelto perché i chipset sono differenti. Alternativa da valutare: BLE se supportata e stabile.

## Messaggi
| Tipo | Direzione | Scopo |
|---|---|---|
| HELLO/CAPABILITIES | Entrambe | Versioni, capacità reali |
| HEARTBEAT | Entrambe | Stato link, non autorizza moto da solo |
| UART_RX | WBR3 -> client | Diagnostica grezza |
| UART_TX | Client -> WBR3 | Test esplicito in modalità banco |
| TELEMETRY | WBR3 -> Vision | Stato e feedback verificati |
| STOP | Vision -> WBR3 | Richiesta arresto, conferma dello stato reale |
| MOTION_REQUEST | Vision -> WBR3 | Solo futuro, disabilitato finché non validato |
| OTA_STATUS | Entrambe | Avanzamento aggiornamento |

Campi proposti: protocol_version, session_id, seq, type, timestamp, ttl, payload, authentication. Trasporto affidabile per configurazione e log; comandi temporanei, scadenza verificabile localmente, anti-replay, autenticazione e pairing. Separare video e controllo; evitare code che ritardino STOP. Non usare l'orologio remoto come unica fonte di scadenza. Nessun movimento automatico alla riconnessione.

Cloud: canale cifrato in uscita, autenticazione per dispositivo, accesso remoto senza porte di debug esposte. Il backend invia obiettivi e interpreta eventi, non deve sostituire i dispositivi locali di sicurezza. La validità del collegamento non dimostra l'effettivo arresto: feedback e interlock da collaudare.

Protocollo ancora da implementare, valori di timeout e velocità da ricavare da test, non da supposizioni.
